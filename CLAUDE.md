# Notes for Working on This Repo

See README.md for the design. These are notes that don't belong in the official documentation.

## Temporary State

* The `Posix` and `Json` libraries are imported through apm, with `.apm/Alusus/Posix@0.1` and `.apm/Alusus/Json@0.3`
  symlinked to the local checkouts at `/سرمد/مشاريع/لـغة_الأسس/مـكتبات_خارجية/بـوسكس` and
  `/سرمد/مشاريع/لـغة_الأسس/مـكتبات_خارجية/جـيسون`. Posix isn't published yet, and Json has changes that aren't published
  yet. Apm looks for `.apm` in the current directory, so run the server from this repo's root.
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

## Testing the Server Over Stdio

There's no test of the front process in the repo. To check it, drive `alusus-lsp` with a small client that writes
`Content-Length` framed JSON-RPC messages to its stdin: `initialize`, `initialized`, a request, `didSave` to trigger a
reload, then `shutdown` and `exit`.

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
