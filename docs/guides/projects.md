# Projects

This guide covers the files `zane` keeps for a project, how dependencies and their versions are recorded, and which compiler a project uses.

## The project's files

A project is a directory with a `zane.coda` at its root:

```text
zane.coda        the manifest: what the project wants
zane-lock.coda   the lock file: the exact commits the manifest resolves to
lib/             library packages, which other projects can import
bin/             program packages, each built into a program, and plugin
                 packages, each built into a dynamic library
test/            test packages
out/             build output, ignored by Git
```

A package's directory holds its `.zn` files, and may also hold C code and a
`c.coda` with its C build settings ([Calling C](c-interop.md)).

Both `.coda` files are committed, and `zane` writes them for you: the
commands below change them together, so they never disagree. `zane` finds
the project from any directory inside it.

## The manifest

`zane init` creates a project that depends on `std`, with this `zane.coda`:

```text
zane-version v0.68
version-pattern v*.+.++

deps [
    key version from
    std v0.23 source
]
```

- `zane-version` is the compiler release that builds the project.
- `version-pattern` defines which versions of this project can replace one
  another (below). It is chosen when the project is created and stays fixed.
- `deps` lists the dependencies, each under a **key**: the name that the
  project's `import` lines and `zane` commands use for the dependency.
  `version` is the tag the dependency is
  pinned to, and `from` gives the source of its code: `release` for the prebuilt archive the library publishes,
  `source` to compile it in your project, or a local path such as
  `../geometry`.

A `test-deps` table, with the same columns, holds dependencies that only the
test packages use. `fixed-region` and `spawned-fixed-region` (such as
`fixed-region 1GiB`) set how much memory a program's nested scopes may take,
and how much each spawned call's nested scopes may take.

## The lock file

```text
zane-commit b69de883fee9184bab23ff44d635c17c8fea89d3

resolutions [
    key url commit
    std https://github.com/zane-lang/std 9ac6a86af5e22da3083559ca4290d37da2ee22c5
]
```

The lock file records each pinned tag with the commit that the tag pointed to
when the dependency was added, and `zane-commit` records the compiler's commit
the same way. A tag that later points
at another commit is refused as a security error, unless you accept the move
with `--accept-tag-move`. The repository URL identifies a dependency, and two
projects may give the same dependency different keys.

## Working with dependencies

| Command | Effect |
|---|---|
| `zane add <url> [tag]` | Depends on a library at its newest tag or at the tag you name, and prints the `import` lines for the library's shelves |
| `zane add <url> --as <key>` | Adds the library under `key` instead of the last part of the URL |
| `zane add <url> --from-source` | Adds the library the same way, but compiles it in your project instead of linking it from a release |
| `zane add <url> --test` | Adds the library to `test-deps` |
| `zane update [key [tag]]` | Moves one dependency, or all of them, to the newest tag or to the tag you name |
| `zane remove <key>` | Drops a dependency, and warns about imports that still use it |
| `zane dev <key> <path>` | Compiles the dependency from a local checkout while you work on both |
| `zane dev off <key>` | Switches the dependency back to its release |
| `zane tree` | Shows the resolved dependency graph |
| `zane fetch` | Downloads everything a build needs, so the next build works offline |

`zane tree` for the project above prints:

```text
hello
└── std v0.23 (core, encoding, env, hash, io, json, math, path, process, random, regex, time), https://github.com/zane-lang/std, from source
```

The names in parentheses are the library's **shelves**: the packages directly
in its `lib/`. Code imports a shelf by the dependency's key and the shelf's
name, such as `import std.math;`. A project imports only the shelves of the
libraries in its own `deps`, not those of its dependencies' dependencies. Two
libraries may have shelves of the same name, because their keys differ
([Packages](../tour/packages.md#imports)).

Every dependency's own dependencies are fetched as releases, at the versions
that dependency pinned. Two versions of the same library can be linked into
one program side by side; `zane remap <url>` instead links a single version in
place of all the versions that the library's `version-pattern` marks as
interchangeable.

## Versions

A release is a Git tag such as `v0.23`. The version pattern `v*.+.++` reads
"the first number must match (`*`); among the matches, take the highest
second number (`+`), then the highest third (`++`)". The pattern lets `zane remap`
pick one version for every project that depends on the library.

`zane` keeps the packages it fetches in a cache shared by all projects, under
`~/.zane/packages`, and the C archives that packages name by URL
([Calling C](c-interop.md#build-settings-ccoda)) under `~/.zane/archives`.
When the environment variable `ZANE_HOME` is set, it names the directory that
`zane` uses instead of `~/.zane`. `zane cache list` shows the contents of both
caches, and `zane cache clean` empties both.

## The compiler a project uses

Each project pins its compiler, so projects on different compilers build side
by side. Installing a newer compiler (`zane toolchain install`) doesn't change
any project. To move a project to another compiler:

```sh
zane toolchain update          # the newest release of the project's major version
zane toolchain update v0.68    # or the release you name
```

`zane toolchain update` checks the dependency graph against the new compiler
before changing `zane-version` and `zane-commit`.

To build with a compiler you built yourself, set `ZANE_COMPILER` to that
compiler's path; `zane` then uses it instead of the pinned compiler. When
`ZANE_COMPILER` is unset and the pinned compiler is not installed, `zane` uses
a `zanec` on your `PATH`. `zane` checks neither compiler against the pin.

## In the spec

- [Dependencies](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md):
  [the manifest](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#21-manifest-zanecoda),
  [the lock file](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#22-lock-file-zane-lockcoda),
  [importing a dependency's shelves](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#8-importing-a-dependencys-shelves)
  and [version patterns](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#15-compatibility-patterns-and-remapping)
- [Project layout](https://github.com/zane-lang/spec/blob/main/spec/packages.md#2-projects-and-packages)
- [The `zane` command's design](https://github.com/zane-lang/zane/blob/main/docs/design/cli.md#3-dependency-commands)
