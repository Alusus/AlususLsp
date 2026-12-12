# Notes for Working on This Repo

See README.md for the design. These are notes that don't belong in the official documentation.

## Temporary State

* The `Restarter`, `Posix` and `Json` libraries are imported through apm, with `.apm/Alusus/Restarter@0.1`,
  `.apm/Alusus/Posix@0.1` and `.apm/Alusus/Json@0.3` symlinked to the local checkouts at
  `/سرمد/مشاريع/لـغة_الأسس/مـكتبات_خارجية/مـعيد_تشغيل`, `/سرمد/مشاريع/لـغة_الأسس/مـكتبات_خارجية/بـوسكس` and
  `/سرمد/مشاريع/لـغة_الأسس/مـكتبات_خارجية/جـيسون`. Restarter and Posix aren't published yet, and Json has changes that
  aren't published yet. Apm looks for `.apm` in the current directory, so run the server and the tests from this repo's
  root.
* This repo is the `Alusus/LanguageServer` library. It's outside `مـكتبات_خارجية`, where the other libraries are, for
  now.
* The compiler APIs the server needs aren't in a released Alusus yet, so the server has to run against a development
  build of the compiler from the Alusus repo (`/سرمد/مشاريع/لـغة_الأسس/الـأسس`).

## Running Against a Development Build

The debug build of the compiler isn't installed with everything it needs, so set the same environment ctest uses:

```
A=/سرمد/مشاريع/لـغة_الأسس/الـأسس
I=$A/AlususBuild/Intermediate/x64-linux-debug
export LD_LIBRARY_PATH=$I/Core:$I/Spp:$A/AlususBuild/Install/x64-linux-debug/Lib
export ALUSUS_LIBS=$A/AlususBuild/Install/x64-linux-debug/Lib:$A/Sources/Srt:$I/Spp
LANG=en_US.UTF-8 $I/Core/alusus.dbg --opt jitCompileThread=0 Tests/lsp_analysis_test.alusus
```

`LANG=en_US.UTF-8` keeps the notices in English, matching the expected output.

## Testing the Front Process

`Tests/lsp_server_test.alusus` drives the server over stdio, as an editor would. It starts the server with `alusus`
from `PATH`, so put a link named `alusus` to the debug build's `alusus.dbg` first in `PATH` when running it against a
development build.

Alusus compiles functions when they're first used, so code that no test runs can have compile errors that only show
up when it runs.

When killing leftover servers with `pkill -f`, use a pattern that doesn't match the shell running the command, e.g.
`pkill -f "[a]lusus_lsp.alusus"`, or `pkill` kills the shell too.

## Alusus Pitfalls Hit in This Code

* `if cond ++x;` parses `++` as a postfix on the condition. Use braces for such bodies.
* `func` and `function` can't be used as parameter names.
* `buf~cnt(i)~ptr` needs `~cast[CharsPtr]` where a `CharsPtr` is expected.
* `def x: T = v` isn't valid; use `var`.
* `StringBuilder[]` (empty template brackets) crashes the compiler; use `StringBuilder`.
* When walking the AST, only follow children whose `owner` is the node being walked, or traversal runs into cycles.
* `Spp.astMgr.computeResultType` needs `result~no_deref` on a ref initialized with `nullRef[Node]`.
* A `def x: T` member has the type reference itself as its subject until code generation; `var` creates a `Variable`.
* Compare enum members by value, as in `x.value == BracketType.SQUARE.value`.
* `String ==` only takes a `CharsPtr`, so compare two strings with `a == b.buf`.
* The seeker follows aliases, so `findElements` gives the alias's target, not the alias definition.
* `findElements` can return the same element more than once, e.g. six copies of each `String.replace` overload.
* A node cloned into a template instance has a location record for each level of instantiation, from the outermost
  (the code that instantiated the template) to the innermost (its position in the template body).
* Output is buffered, so a crash loses the last lines printed. Run with `stdbuf -o0` to see how far it got.
* Don't start the server from a root variable's initializer, as in `var code: Int = main();`. Workers are forked inside
  that call, and building code in a worker runs the unfinished initializer again, so the worker starts a second
  server. Call it as a statement, as in `main();`.
* A class stored in an `Array`, or assigned, needs `handler this~init(ref[this_type])` and `handler this =
  ref[this_type]`. They aren't generated.
* `def X: A | B;` isn't accepted for a constant. Compute such values in a `var`.
* Inside `module Restarter`, a class named `Process` would hide the global `Process` (`Process.args`,
  `Process.platform`), which is why the class is `ManagedProcess`.
* In Arabic code, `و` is the `and` keyword, so it can't be a variable name.
* A root statement that fails to build is skipped, and the next statements still run. If the statement that calls
  `Restarter.start` doesn't build, the statements after it, meant for workers, run in the front process.
* A forked process shares the positions of its parent's open files. The compiler reads a source file as it runs its
  statements, which is why Restarter's workers reopen the launcher's files (see `Sources/Launcher.alusus` in
  Restarter).
