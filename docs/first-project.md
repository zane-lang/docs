# Your first project

This page shows how to create and run a program, change it, and then make a library with tests.

Before you start, install `zane` and a compiler ([Install Zane](install.md)).

## Create and run a program

```sh
zane init hello --yes
cd hello
zane run
```

`zane init` asks a few questions (the package name, library or application,
whether to start a Git repository); `--yes` accepts every default. It creates:

```text
hello/
  zane.coda          the manifest: compiler version and dependencies
  zane-lock.coda     the lock file: the exact commits of the compiler and dependencies
  bin/hello/main.zn  the program
  .gitignore         lists out/, where builds go
```

`zane run` builds the program and runs it, printing `hello world`.

The types you normally write with, such as `Int`, `String`, `List`, and even
`if`, come from the `core` package of the standard library,
[`std`](https://github.com/zane-lang/std). `zane init` makes the project
depend on the newest `std` release, so its packages are ready to import.

## Change the program

Replace `bin/hello/main.zn` with:

```zane
package hello;

import std.core$;

Unit main(console Console) {
	name String = String("Zane");
	console!print("Hello, \%name!");

	total Int = Int(0);
	loop(Int(10)) {
		(i);
		total = total + i;
	}
	console!print("1 + 2 + ... + 10 = " + String(total));
	return Unit();
}
```

```output
Hello, Zane!
1 + 2 + ... + 10 = 55
```

and run it again with `zane run`. The first line of every source file names
its package: here `hello`, the directory under `bin/`. `import std.core$;`
imports the package `core` of the dependency `std`, and makes the names that
`core` declares usable without a prefix. `main` is where the program starts.
Its parameter `console Console` receives the program's console. The language
has no global console, so code that `main` never gives the console to cannot
print ([Effects](tour/effects.md)). `"\%name"` inserts the value of `name`
into the string.

The [language tour](tour/README.md) explains each of these in turn.

## The commands you use most

| Command | Effect |
|---|---|
| `zane check` | Type-checks the project without building it: the fast loop while editing |
| `zane run` | Builds a program and runs it; arguments after `--` go to the program |
| `zane build` | Builds every program and plugin in `bin/`, optimized, into `out/host/` |
| `zane test` | Builds and runs every test package in `test/` |
| `zane clean` | Deletes `out/` |

Each command works from any directory inside the project. [The `zane`
command](reference/cli.md) lists every command.

## A library and its tests

A **library** keeps its code in `lib/` and its tests in `test/`:

```sh
zane init shapes --lib --yes
cd shapes
```

`zane init --lib` creates `lib/shapes/shapes.zn`, the library package
`shapes`, and `test/shapes/main.zn`, a test package for the library. Put this
in `lib/shapes/shapes.zn`:

```zane fragment
package shapes;

import std.core$;

/// A rectangle, by its width and height.
type Rect = struct {
	width Int;
	height Int;
}
Rect(width Int, height Int) => init{ width; height; }

Int area(this Rect) => this.width * this.height;

/// Whether the rectangle is a square.
Bool isSquare(this Rect) => this.width == this.height;
```

Every declaration is public unless its name starts with `_`. A test package
uses the library as any other user does, by importing it. Put this in
`test/shapes/main.zn`; the first line of a test package is always
`package test;`:

```zane fragment
package test;

import std.core$;
import shapes$;

/// Prints each check's result, and counts the checks that fail.
type Checks = #struct {
	_console &Console;
	_failed Int;
}
Checks(console &Console) => init{
	_console = console;
	_failed = Int(0);
}

Unit check(this Checks, name String, ok Bool) mut {
	passed Bool = if(ok) {
		this._console!print("ok   " + name);
	}
	passed:else() {
		this._failed = this._failed + 1;
		this._console!print("FAIL " + name);
	}
	return Unit();
}

/// Aborts with a message when any check failed.
Unit?@primitives$String finish(this Checks) {
	if(this._failed > 0) {
		abort @primitives$String(String(this._failed) + " of the checks failed");
	}
	return Unit();
}

Unit?@primitives$String main(console Console) {
	checks Checks(console);
	r Rect(Int(3), Int(4));
	checks!check("area", r:area() == 12);
	checks!check("not square", ~r:isSquare());
	checks:finish() ? report {
		abort report;
	}
	return Unit();
}
```

Then run the tests:

```text
$ zane test
Testing test/shapes/
ok   area
ok   not square
1 test package passed.
```

When a check fails, `finish` aborts, and `main` passes the abort on: the test
package writes `1 of the checks failed` to stderr and exits with 1, and
`zane test` reports the package as failed.

A project can hold library packages, programs and tests together: each
directory under `bin/` is a program, or a
[plugin](guides/plugins.md) when it declares no `main`. [Testing](guides/testing.md) covers test
packages in more depth, and [Projects](guides/projects.md) describes the files
`zane` keeps in a project.
