# Projects

This guide covers the files `zane` keeps for a project, how a project starts from a template, how dependencies and their versions are recorded, how to release a project, and which compiler a project uses.

## The project's files

A project is a directory with a `zane.coda` at its root:

```text
zane.coda        the manifest: what the project wants
zane-lock.coda   the lock file: the exact commits the manifest resolves to
lib/             library packages, which other projects can import
bin/             program packages, each built into a program, and plugin
                 packages, each built into a dynamic library
test/            test packages
templates/       optional: project templates that your repository offers
out/             build output, ignored by Git
```

A package's directory holds its `.zn` files, and may also hold C code and a
`c.coda` with its C build settings ([Calling C](c-interop.md)).

Both `.coda` files are committed, and `zane` writes them for you: the
commands below change them together, so they never disagree. `zane` finds
the project from any directory inside it.

## Templates

`zane new <url> <dir>` creates a project in `dir` from a **template**: a
project that the repository at `url` holds in its `templates/` directory.
`std` offers two:

```sh
zane new https://github.com/zane-lang/std hello --template app    # a program
zane new https://github.com/zane-lang/std shapes --template lib   # a library
```

Another library's template starts a project that already depends on that
library. `zane new https://github.com/zane-lang/clap gain` starts an audio
plugin; that repository has only one template, so the command needs no
`--template`.

`zane new` copies the template of the newest release. In the copy, it names the
template's package after `dir`, or after `--name`, and pins the library at that
release.

To offer a template from your own library, make a project in
`templates/<name>/` of your repository. The project holds a package called
`<name>` in its `lib/` or `bin/`, and depends on your library by the path
`../..`. In that directory, `zane build` then builds a template with a program
or plugin, and `zane test` tests a template with a library, each with your
library's current code. When someone creates a project, `zane new` replaces the path with the release that
the template comes from.

## The manifest

A project created from a template of `std` depends on `std`, with this
`zane.coda`:

```text
zane-version v0.72
version-pattern v*.+

deps [
    key version from
    std v0.28 release
]
```

- `zane-version` is the compiler release that builds the project.
- `version-pattern` defines which versions of this project can replace one
  another (below). It is chosen when the project is created and stays fixed.
- `deps` lists the dependencies, each under a **key**: the name that the
  project's `import` lines and `zane` commands use for the dependency.
  `version` is the tag the dependency is
  pinned to, and `from` gives the source of its code: `release` for the
  library's release, whose prebuilt objects `zane` links where they fit
  ([below](#prebuilt-objects-and-source)), `source` to always compile the library
  in your project, or a local path such as `../geometry`.

A `test-deps` table, with the same columns, holds dependencies that only the
test packages use. `fixed-region` and `spawned-fixed-region` (such as
`fixed-region 1GiB`) set how much memory a program's nested scopes may take,
and how much each spawned call's nested scopes may take.

## The lock file

```text
zane-commit 08ca35783d34c5397dd4fa73ca593022460c97af

resolutions [
    key url commit
    std https://github.com/zane-lang/std fe7530f96d34bf4bfbeaa9f53b7aaa18a1cb9896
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
| `zane add <url> --from-source` | Adds the library the same way, but always compiles it in your project; a release without prebuilt objects needs this flag |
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
└── std v0.28 (core, encoding, env, hash, io, json, math, path, process, random, regex, time), https://github.com/zane-lang/std, prebuilt
```

The names in parentheses are the library's **shelves**: the packages directly
in its `lib/`. Code imports a shelf by the dependency's key and the shelf's
name, such as `import std.math;`. A project imports only the shelves of the
libraries in its own `deps`, not those of its dependencies' dependencies. Two
libraries may have shelves of the same name, because their keys differ
([Packages](../tour/packages.md#imports)).

Every dependency's own dependencies count as `release`, at the versions that
dependency pinned. Two versions of the same library can be linked into
one program side by side; `zane remap <url>` instead links a single version in
place of all the versions that the library's `version-pattern` marks as
interchangeable.

## Prebuilt objects and source

A library's release may include **prebuilt objects**: the library, already
compiled for each target the release lists. The command determines whether a
build uses them:

- `zane run` and `zane test` link the prebuilt objects of a `release`
  dependency, so a program starts sooner.
- `zane build` compiles the program and all its dependencies from source,
  together, whatever their `from` is. The compiler then sees the whole program
  and can optimize across packages. `zane build` can therefore build for a target
  that a release has no objects for.

While Zane's major version is zero, prebuilt objects fit only a project that
pins the same compiler as the library's release. When the pins differ,
`zane run` and `zane test` compile the library from source, and keep the result
in the package cache for later builds. The program behaves the same either way.

## Versions

A release is a Git tag of the form `vMAJOR.MINOR`, such as `v0.28`. The version
pattern `v*.+` reads "the first number must match (`*`); among the matches,
take the highest second number (`+`)". The pattern lets `zane remap` pick one
version for every project that depends on the library. A project whose tags have
a third number can use a longer pattern, such as `v*.+.++`.

`zane` keeps the packages it fetches in a cache shared by all projects, under
`~/.zane/packages`, and the C archives that packages name by URL
([Calling C](c-interop.md#build-settings-ccoda)) under `~/.zane/archives`.
When the environment variable `ZANE_HOME` is set, it names the directory that
`zane` uses instead of `~/.zane`. `zane cache list` shows the contents of both
caches, and `zane cache clean` empties both.

## Releasing a project

`zane pack` compiles a library's packages for one target and packs the objects
into `out/pack/<target>.tar.gz`, the archive that other projects link. A
release needs such an archive for each target, uploaded to GitHub, and a
`zane-artifacts.coda` at the root of the repository that lists each archive's
address and SHA-256.

For a repository on GitHub, two workflows in the `zane` repository do all of
that. Your own workflow calls one of them:

```yaml
name: Release minor

on:
  workflow_dispatch:

permissions: {}

jobs:
  release:
    permissions:
      contents: write
    uses: zane-lang/zane/.github/workflows/library-release.yml@main
    with:
      bump: minor
```

Saved as `.github/workflows/release-minor.yml`, the workflow runs when you start
it from the repository's **Actions** page. It runs the tests on Linux, macOS
and Windows, packs the objects, and publishes the release under the next tag,
such as `v0.10` after `v0.9`. `program-release.yml` in place of
`library-release.yml` releases the programs and plugins in `bin/` as downloads
for the three systems.

`@main` gives your repository every later change to the workflow, and lets that
code write to your repository's releases. To review each change first, write the
full hash of a commit of the `zane` repository in place of `main`.
[Releasing a Zane project on GitHub](https://github.com/zane-lang/zane/blob/main/docs/project-releases.md)
covers major releases and every input of the workflows.

A tag that you create by hand has no prebuilt objects, so other projects can
add that version only with `--from-source`.

## The compiler a project uses

Each project pins its compiler, so projects on different compilers build side
by side. Installing a newer compiler (`zane toolchain install`) doesn't change
any project. To move a project to another compiler:

```sh
zane toolchain update          # the newest release of the project's major version
zane toolchain update v0.72    # or the release you name
```

`zane toolchain update` checks the dependency graph against the new compiler
before changing `zane-version` and `zane-commit`. The command refuses a compiler older
than one that a dependency pins, because one compiler builds the whole program.

To build with a compiler you built yourself, set `ZANE_COMPILER` to that
compiler's path; `zane` then uses it instead of the pinned compiler. When
`ZANE_COMPILER` is unset and the pinned compiler is not installed, `zane` uses
a `zanec` on your `PATH`. `zane` checks neither compiler
against the pin. Only [`zane pack`](../reference/cli.md#zane-pack) requires the
pinned compiler itself.

## In the spec

- [Dependencies](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md):
  [the manifest](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#21-manifest-zanecoda),
  [the lock file](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#22-lock-file-zane-lockcoda),
  [importing a dependency's shelves](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#8-importing-a-dependencys-shelves)
  [project templates](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#33-project-templates),
  [prebuilt objects and source](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#12-platform-artifacts)
  and [version patterns](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md#15-compatibility-patterns-and-remapping)
- [Project layout](https://github.com/zane-lang/spec/blob/main/spec/packages.md#2-projects-and-packages)
- [The `zane` command's design](https://github.com/zane-lang/zane/blob/main/docs/design/cli.md#3-dependency-commands)
