# The `zane` command

This page lists every command of `zane` v0.29, with its flags, and the environment variables it reads.

`zane help` prints a short version of the same list. The
[design document](https://github.com/zane-lang/zane/blob/main/docs/design/cli.md)
explains the reasons behind each command.
Every project command works from any directory inside the project: `zane`
looks for `zane.coda` there and in each directory above.

## Project commands

### `zane new <url> <dir>`

Creates a project in `dir`, where `.` is the current directory, from a template
that the repository at `url` offers ([Projects](../guides/projects.md#templates)).
`std` has the templates `app`, a program, and `lib`, a library with a test
package:

```sh
zane new https://github.com/zane-lang/std hello --template app
```

The directory must be empty apart from the files a new repository holds
(`.git/`, `.github/`, `README*`, `LICENSE*`, `COPYING*`, `.gitignore` and
`.gitattributes`). Without network access, `zane new` uses the newest version of
the repository in the package cache. In a terminal, `zane new` asks for the
settings that no flag gives; outside a terminal, or with `--yes`, it uses the
defaults.

| Flag | Sets | Default |
|---|---|---|
| `--template <name>` | the template to copy | the repository's only template; one of several must be named |
| `--tag <tag>` | the release to take the template from | the newest |
| `--name <name>` | the name of the template's main package in the new project | the directory's name, in camelCase |
| `--version-pattern <pattern>` | the project's version pattern | the template's, `v*.+` in those of `std` |
| `--zane-version <tag>` | the compiler to pin, of the same major as the template's compiler and no older | the newest such compiler installed, else the template's |
| `--no-git` | skips `git init` | a repository, unless already inside one |
| `--yes`, `-y` | accepts every default | |

### `zane check`

Type-checks the project's packages without building them. When a package
holds C code ([Calling C](../guides/c-interop.md)), it also writes
`compile_commands.json` for clangd.

### `zane build [program]`

Builds every program and [plugin](../guides/plugins.md) in `bin/`, or only the
program or plugin you name, with optimizations. `zane` writes a program to
`out/<target>/<name>` (`out/host/<name>` for the host), and a plugin to the
same place with the ending of the target's dynamic libraries: `.so`, `.dylib`
or `.dll`. The compiler compiles the program or plugin from source as one unit
with all its dependencies, so it can optimize across packages
([Projects](../guides/projects.md#prebuilt-objects-and-source)).

| Flag | Effect |
|---|---|
| `--target <triple>` | builds for another system, such as `x86_64-windows-gnu`, `x86_64-linux-gnu` or `aarch64-macos` |
| `-o <file>` | names the output file, when one program or plugin is built |
| `--build-argument <arg>` | adds `arg` to the arguments that a call marked `comptime` reads; repeatable |

`zane run`, `zane test` and `zane inspect` take `--build-argument` too, and
pass it to every compiler run of the build. When a `comptime` call in a
dependency reads build arguments, `zane` compiles that dependency from source
with yours instead of linking its prebuilt objects. A `comptime` call in any
dependency can read every build argument, so pass no secret in one.

### `zane run [program] [-- args]`

Builds a program for the host, runs it with `args`, and exits with the
program's status. In a project with several programs, name the program to run.
`zane run` refuses a plugin, which has no `main`.
The program first runs from a quick unoptimized build, and switches to
optimized code as soon as the optimized build is ready. While no file that the
program was built from has changed, `zane run` starts the last build again
without running the compiler. `zane run` and `zane test` link the prebuilt
objects of dependencies that fit the project's compiler, and compile the other
dependencies from source.

### `zane test [test] [-- args]`

Builds and runs every test package in `test/`, or only the test package you
name by its path under `test/` (such as `shapes` or `gui/opengl`). It exits
with 1 when any test package failed; when it runs a single package, it exits
with that package's status. See [Testing](../guides/testing.md).

### `zane clean`

Deletes `out/`.

### `zane pack`

Compiles the project's library packages for one target, the host unless
`--target <triple>` names another, and packs the objects into
`out/pack/<target>.tar.gz`, the archive that a release publishes for other
projects to link. It prints the archive's SHA-256. `zane pack` requires the
exact compiler that the project pins, and refuses to run while `ZANE_COMPILER`
is set or a row of `deps` has a local path.
[Projects](../guides/projects.md#releasing-a-project) shows how to release a
library.

### `zane inspect <view> [program]`

Prints one of the compiler's views of a program or plugin: `cst` and `sst` (the syntax
trees of each source file), `decls` (the program's declarations), `tst` (the
typed tree), `cgt` and `ll` (the generated code). `decls`, `tst`, `cgt` and
`ll` take `--optimize`, `--target <triple>` and `--build-argument <arg>` to
show the code that `zane build` produces.

### `zane builds`

Prints the builds that `zane check` checks, as one JSON object on standard
output, without checking them. It may first download the C archives that
those builds need. Each build has the label `zane check` shows for
it and the flags `zane check` passes the compiler. The language server runs
`zane builds` in each project an editor opens, so the editor shows the
problems `zane check` reports.

### `zane lsp`

Runs the language server that an editor starts for Zane files: the
compiler's own server, on standard input and output. Inside a project,
`zane lsp` runs the project's pinned compiler; anywhere else, it runs the
compiler `ZANE_COMPILER` names, then the newest installed toolchain, then
`zanec` on `PATH`. The compiler's
[`language-server.md`](https://github.com/zane-lang/compiler/blob/main/docs/design/language-server.md)
describes the server's editor features.

## Dependency commands

Besides `zane new`, which creates them, the commands in this section and
`zane toolchain update` are the only commands that write `zane.coda` and `zane-lock.coda`, and they always write
both files together. See
[Projects](../guides/projects.md).

### `zane add <url> [tag]`

Depends on the library at `url`, at the library's newest tag or at the tag you
name, and prints the `import` lines for the library's shelves. The library's
release must publish prebuilt objects, unless you pass `--from-source`.

| Flag | Effect |
|---|---|
| `--as <key>` | records the dependency under `key`, which its imports start with, instead of the last part of the URL |
| `--from-source` | always compiles the library in the project, and never links its prebuilt objects; for a library that is already a dependency, switches that dependency to compiling from source |
| `--test` | adds the library to `test-deps`, which only the test packages use |

### `zane remove <key>`

Stops depending on `key`, and warns about each `import` and `export` line that
still starts with `key`.

### `zane update [key [tag]]`

Moves `key`, or every dependency, to its newest tag or to the tag you name.
`--accept-tag-move` accepts a tag that now points to a different commit than
the lock file records.

### `zane dev <key> <path>` and `zane dev off <key>`

`zane dev` compiles `key` from the local project at `path`; `zane dev off`
uses `key`'s release again.

### `zane remap <url>` and `zane unremap <url>`

`zane remap` links a single version in place of all the versions of the
package at `url` that its version pattern marks as interchangeable;
`zane unremap` links those versions side by side again.

### `zane fetch`

Fetches and prepares everything a build needs, the C archives that packages
name by URL included, so a later build runs offline. `--target <triple>`
fetches what `zane build` for that system needs. `--build-argument <arg>` prepares
the dependencies for builds that take `arg`. Both may be repeated.

### `zane tree`

Prints the resolved dependency graph, with each library's version, shelves and
URL. `--test` prints the test build's graph,
with `test-deps` marked.

### `zane cache list|path|clean`

`list` shows the package cache, with each cached version's size and the
builds it is prepared for, and the C archives that packages name by URL;
`path` prints the package cache's directory; `clean` empties the cache and
removes the C archives. `clean --stale` removes only what interrupted downloads and
builds left behind.

## Toolchains and `zane` itself

### `zane toolchain install [version]`

Installs the latest compiler release, or the version you name, under
`~/.zane/toolchains/`. It works outside a project and doesn't change any
project.

### `zane toolchain update [version]`

Installs the version you name, or the newest release of the project's major
version, and pins the project to that version. `--accept-tag-move` accepts a release
tag that moved.

### `zane self update [version]`

Replaces this `zane` with the latest release, or with the version you name,
then puts the newest `std` in the package cache, as `zane self install-std`
does. A version is a tag of the form `vMAJOR.MINOR`. A `zane` installed by Nix or Homebrew is updated by that package
manager instead.

### `zane self install-std`

Puts the newest release of `std` in the package cache, so `zane new` can use
`std`'s templates without network access. The installers run it. It works outside a
project and changes no project.

### `zane help`, `zane version`

`zane help` prints the command list, and `zane version` prints the version of
`zane`. `--help` and `-h` do the same as `zane help`, and `--version` the same
as `zane version`.

## Environment variables

| Variable | Effect |
|---|---|
| `ZANE_COMPILER` | path of a compiler to use instead of the project's pinned one |
| `ZANE_HOME` | where `zane` keeps toolchains, the package cache and C archives; `~/.zane` when unset |
| `NO_COLOR` | when set, progress output has no color |
| `TERM` | `dumb` turns off the live progress display |
| `COLUMNS` | the width that progress output is fitted to |
| `ZANE_INSTALL_DIR` | read by `install.sh`: where to put `zane`; `~/.local/bin` when unset |

When the pinned compiler is not installed and `ZANE_COMPILER` is unset,
`zane` runs the `zanec` on `PATH`.
