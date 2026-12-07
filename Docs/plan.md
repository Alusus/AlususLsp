# Plan: Restarter Library, Language Server Library, and Development Mode

The system-wide language server stays as it is: the `alusus-lsp` script and `alusus_lsp.alusus` start it on its own,
without execution. The new features are optional ways to run on top of it. In apps that can't support development mode,
developers fall back to the standalone language server.

## Ways to Run

| Mode | How it starts | Execution | Restarter mode | Purpose |
|---|---|---|---|---|
| Standalone language server | the `alusus-lsp` script, as now | off (the current filter) | `SERVICE_ONLY` | any project, configured once on the system |
| Language server as a library | the project's own script, e.g. `lsp.alusus` | off | `SERVICE_ONLY` | a server specific to the project, with no system-wide install |
| Development mode | the project's script, e.g. `start-dev.alusus` | on, with `ready()` | `APP_AND_SERVICE` | the app restarted on changes, and the language server from the same load |
| Restart only | the same script without the language server | on, with `ready()` | `APP_ONLY` | restarting the app on changes during development, without an editor |

## The Two Libraries

`Alusus/Restarter` is a generic library for restarting a program when its files change, and can be used without the
language server. Each restart starts the program from scratch, so its state isn't kept. The library moves opaque messages
between processes and reports what happens to those processes, but never looks inside the messages.
`Alusus/Lsp` holds everything that understands LSP, and plugs into Restarter through callbacks.

The front process stays between the editor and the workers, rather than letting a worker talk to the editor directly,
because the editor connection has to outlive every worker: handing a stream between workers at a message boundary is
fragile, a crashed worker can't answer its pending requests or report the failure, session state (the handshake, open
documents, queued requests) would have to be passed from worker to worker, and restart triggers arrive on that stream.
The extra hop costs microseconds per request.

| Restarter (generic) | Lsp (on top of Restarter) |
|---|---|
| forking, the load time limit, crash detection, graceful stop | the editor connection: stdio, the Unix socket, the bridge |
| channels to each process and their framing | parsing JSON-RPC and routing requests |
| the event loop, with outside file descriptors registered into it | open documents, `linePrefix`, the `initialize` and `shutdown` handshake |
| file watching, debouncing, the `SIGHUP` and API triggers | turning `didSave` and `alusus.reload` into `Restarter.requestRestart()` |
| the `ready()` handshake (`appReady`, `continue`) | queuing requests until a service is ready, and pending requests per service |
| preloading library files | the root execution filter, diagnostics, the index, the handlers |
| deciding which service process is active, and retiring the old one | "failed to load" diagnostics and error replies for a dead service |

### Terms

* **App process:** the process that runs the loaded program after `ready()`.
* **Service process:** whatever the client asked to run on the loaded project after `ready()`. For Lsp, it's the
  language server. Restart only mode registers no service.
* **Service channel:** the channel between the front process and a service process. It was called the analysis channel
  in earlier drafts.
* **`serviceReady`:** sent by Restarter when a service is ready. It has a generic part (the list of library files to
  preload) and an opaque payload (for Lsp, the project's diagnostics). It replaces `alusus/workerReady`.

### Channels and Framing

Each process has one channel to the front process, and every message on it is framed with a kind header:

* **`control`:** Restarter's own messages (`appReady`, `continue`, `stop`, `serviceReady`).
* **`data`:** opaque bytes, handed to the client as they are.

The front process creates two pipe pairs before forking a worker. The worker holds both until `ready()`; at the fork,
the app keeps one and the service keeps the other, and each carries both kinds of messages. Restarter never parses
`data`, so it needs headers only and doesn't depend on Json.

### API Sketch

The shape of the API, not final syntax:

```
// Front process
Restarter.start(options) where options has:
    mainFile, projectDir, excludedDirs, watch (folders to ignore and add, debounce), loadTimeout, stopTimeout, preload
    mode: APP_AND_SERVICE | SERVICE_ONLY | APP_ONLY
    // Worker hooks, inherited by the fork
    beforeLoad: closure ()                        // Lsp: sets the root execution filter and the notice listener
    runService: closure (channel: ref[Channel])   // Lsp: builds the index, sends the payload, serves until EOF
    // Front process events
    onServiceReady: closure (service: ref[Service], payload: ref[Buffer])
    onServiceExited: closure (service: ref[Service], reason: ExitReason)
    onLoadFailed: closure (reason: LoadFailure)   // crash, timeout, or main file missing
    onData: closure (service: ref[Service], message: ref[Buffer])

Restarter.addFd(fd, closure (fd: Int))   // Lsp registers the editor's stdin or the socket
Restarter.send(service, message)
Restarter.requestRestart()
Restarter.run()                          // the poll loop

// App
Restarter.ready()
```

How the modes use it:

* **`SERVICE_ONLY`:** the worker loads (with Lsp's filter set in `beforeLoad`), then becomes the service itself, without
  forking. This is how the server works today.
* **`APP_AND_SERVICE`:** `ready()` forks. The child runs `runService`, and the parent goes through the `appReady` and
  `continue` handshake.
* **`APP_ONLY`:** `ready()` only does the handshake.

What the Lsp front process does with the events:

* **`onServiceReady`:** makes the service active, publishes the diagnostics from the payload, and sends the queued
  requests. Restarter then retires the old service.
* **`onServiceExited` and `onLoadFailed`:** replies with errors to that service's pending requests, and publishes the
  failure diagnostic.
* **Editor messages:** requests go to the active service through `Restarter.send`, `didSave` becomes `requestRestart()`,
  and document changes are stored in the front process.
* **`onData`:** sends the service's responses back to the editor.

### Points to Settle While Implementing

* **When the old service is retired:** replies to requests already sent to the old service can arrive after the new one
  is active. Restarter should wait for a short grace period, or for an Lsp callback that says nothing is pending, before
  killing it.
* **What counts as a user file:** Restarter needs it to decide what to preload, and Lsp needs it for the filter. Define
  it once, as Restarter's `projectDir` and `excludedDirs` options (`.apm` is always excluded), and have Lsp read them.
* **Closures in the options:** check that Alusus closures can be stored in a struct of options and called after a fork.
  If they can't, use plain function pointers with a context pointer.

## Phase 0: Prerequisites (Outside This Repo)

* A released compiler that includes the APIs the server uses, including the updated `checkElements`.
* A published Posix library, and the Json changes published.

## Phase 1: Restarter Library (`Alusus/Restarter`)

Move the generic process management out of `Server.alusus` (see [The Two Libraries](#the-two-libraries) for the
split):

* starting with `jitCompileThread=0`
* preloading library files in the front process
* forking a worker for each load
* handling a worker that crashes or exceeds the load time limit; make the limit configurable, since apps may take longer
  to load
* the event loop, with outside file descriptors registered into it

New in the library:

* **Channels with `control` and `data` messages,** replacing the current Json messages between the front process and
  workers.
* **The events and hooks** in the [API sketch](#api-sketch). At this point only `SERVICE_ONLY` is needed.
* **Graceful stop:** a `stop` message or `SIGTERM`, with a configurable wait before `SIGKILL`.
* **Don't swap in a failed load.** A worker whose main file wasn't found doesn't replace a working one. Today it does.

The current server is rebuilt on the library in this phase, and is the test that nothing was lost.

## Phase 2: When to Restart

* **Automatic:** watch the project folder, with folders to ignore, extra folders to watch (including ones outside the
  project), and a short delay that groups several changes into one restart.
* **Manual:**
  * `SIGHUP` to the front process
  * `Restarter.requestRestart()`, which the app or a client library can call
* **Editor triggers (in Lsp):** `didSave`, watched file changes, and `workspace/executeCommand` with `alusus.reload`
  call `requestRestart()`. The save and file change triggers can each be turned off.

## Phase 3: Language Server as a Library (`Alusus/Lsp`)

* `AlususLsp.start(options)`, with options for:
  * the main file
  * the project folder
  * the transport
  * the restart policy
  * preloading
  * the mode (analysis only, or development)

  It fills in Restarter's options and hooks, and registers the editor connection with `Restarter.addFd`.
* Everything in the Lsp column of [The Two Libraries](#the-two-libraries) moves here from `Server.alusus`, `Worker.alusus`
  and `Analysis.alusus`.
* `alusus_lsp.alusus` becomes a thin script that reads the command-line arguments into these options. The system-wide
  server keeps working as it does today.
* **The launcher file:** in analysis-only mode, files imported before `start` was called, such as the launcher script
  itself, are excluded from the filter and aren't treated as project files.

## Phase 4: Development Mode with `Restarter.ready()`

**Each restart:**

1. A change starts a new worker, which loads the project with execution enabled. The old app and old service keep
   running. Lsp's `beforeLoad` registers the notice listener before loading, so the build errors that happen during
   execution show up as diagnostics too.
2. The app calls `Restarter.ready()` just before starting its server. The worker forks:
   * **The child becomes the service.** It keeps the service channel and closes the app channel, then runs `runService`.
     For Lsp, that builds the index and diagnostics, sends `serviceReady`, and answers requests.
   * **The parent stays the app.** It keeps the app channel and closes the service channel, then sends `appReady` and
     waits.
3. On `appReady`, the front process stops the old app gracefully, then sends `continue`. `ready()` returns, and the app
   starts its server.
4. On `serviceReady` from the new service, the front process calls `onServiceReady`, and the old service is retired.
   This step is independent of step 3.

**Special cases:**

* **The load ends without a `ready()` call:** for example, a script, or an app that doesn't use the library. The worker
  calls `ready()` itself at the end of the load.
* **A crash before `ready()`:** the new worker is discarded, the old app and service keep working, and `onLoadFailed`
  is called (Lsp shows the error in the editor).
* **A crash after `continue`:** the error is logged and reported through `onLoadFailed`. The new service keeps working,
  and the next change starts a new load.
* **A change during a load:** the loading worker is killed and a new one starts, as now.

**The process tree:** the service process is a child of the app process (a grandchild of the front process). That has
two consequences:

* **It must not die when the app does.** Otherwise, stopping the old app would kill the old service before the new one
  is ready. So the child cancels `PR_SET_PDEATHSIG`, and instead exits when its channel closes, which happens if the
  front process dies.
* **The front process can't reap it.** On Linux, the front process makes itself a subreaper with
  `PR_SET_CHILD_SUBREAPER`, so it can wait for the grandchildren and kill them. On macOS, they're adopted by `init`, and
  the closed pipe is enough to end them.

**Developer documentation:**

* Where to call `ready()`: after every definition and import, and just before starting the server.
* Anything that needs exclusive access goes after `ready()`. That includes ports, database locks, migrations, timers and
  background jobs.
* Don't start threads before `ready()`, because the fork takes only one thread.
* Open the server's port with `SO_REUSEADDR`.
* Code loaded after `ready()` doesn't appear in the language server.
* Every restart starts the app from scratch, so its state is lost.
* If an app can't fit this setup, the fallback is the standalone language server.

## Phase 5: Socket and Bridge (in Lsp)

* The development process listens on a Unix socket, for example `<project>/.alusus/lsp.sock`, registered with
  `Restarter.addFd`.
* The bridge (`alusus-lsp --attach`) is the command the editor starts. It connects the editor's stdin and stdout to the
  socket.
* When the editor disconnects, the app keeps running, and a later connection starts over with a new `initialize`. Only
  one editor connection at a time to start with.
* In stdio mode, when the editor starts the script directly:
  * the app's output goes to stderr, as the server does today
  * the app can't read stdin, because the editor owns it

## Phase 6: Tests and Documentation

* **Tests for Restarter, without Lsp:** a small client that echoes `data` messages, covering restarting, a crash before
  and after `ready()`, a load that takes too long, a change in the middle of a load, graceful stop, the order of
  `appReady` and `serviceReady`, and retiring the old service.
* **Tests for development mode:** use a small test app that opens a port, to check that there's no port conflict and
  that the app is only offline for a short time.
* **Documentation:** a README for each library, with Restarter documented on its own terms.
* **Samples:** a sample `start-dev.alusus`, a restart only sample, and editor settings for each mode.

## Potential Blockers

1. **Unpublished dependencies:** the compiler release, Posix, and Json (Phase 0).
2. **File watching:** there are no `inotify` or `kqueue` bindings in the Posix library. Either add them, or check
   modification times periodically.
3. **New Posix additions:**
   * `PR_SET_CHILD_SUBREAPER`
   * waiting for any child
   * a way to send a signal other than `SIGKILL`; the library only defines `SIGKILL` and `SIGPIPE` today
4. **Library side effects during preloading:** in every mode, preloaded libraries run their top-level statements in the
   front process, and every worker inherits the result. A library that starts threads or opens resources when it's
   imported breaks in forked processes. `--no-preload` (or a per-library exclusion option) is the fallback.
5. **Connecting to a running server isn't universal across editors.** The bridge solves this.
6. **No Windows support,** because everything depends on `fork`.
7. **Closures after a fork:** if Alusus closures can't be stored in options and called in a forked process, the hooks
   fall back to function pointers with a context pointer.

## Order of Work

Phases 1, 2 and 3, then 4 and 5, then 6. Phases 1 and 2 only reorganize existing code, and the current language server
is a good test for them before the new modes are added.
