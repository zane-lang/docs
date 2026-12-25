# Packages

This page covers how code is split into packages, how one package imports another, what a package keeps private, and packages that take parameters.

## A package is a directory

Every `.zn` file starts by naming its package, and each package is one
directory of files. All files of a package form one unit: their declarations
can refer to each other in any order, with no imports between them.

A project keeps its packages in three directories:

```text
lib/geometry/        a library package, `geometry`, that others can import
lib/geometry/shapes/ a subpackage of `geometry`, which only `geometry` imports
bin/viewer/          a program package: it declares `main` and builds a program
bin/reader/          a plugin package: it declares no `main` and builds a dynamic library
test/geometry/       a test package for `geometry`; its files start with `package test;`
```

The library packages under `lib/` form the project's **library**, and each
package directly in `lib/` is a **shelf** of the library: `geometry` is a
shelf, and `shapes` is a subpackage of that shelf. Only `geometry` and the test
packages can import `shapes`.

A program, plugin or test package is the root package of its build, and the
library packages it imports are compiled into it. Only a root package declares
`main`. [Plugins](../guides/plugins.md) covers plugin packages.

## Imports

A package of the same project is imported by its name, as in
`import geometry;`. A shelf of a dependency is imported by the dependency's
**key**, a `.` and the shelf's name, as in `import std.math;`. The key is the
name that the project's `zane.coda` gives the dependency
([Projects](../guides/projects.md#the-manifest)).

Each import applies to one file, and the import's form determines how that file
writes the imported names:

| Import | Names are written |
|---|---|
| `import std.math;` | `math$sqrt` |
| `import std.math as m;` | `m$sqrt` |
| `import std.math$sqrt;` | `sqrt` |
| `import std.math$sqrt as root;` | `root` |
| `import std.math$[sqrt, pow];` | `sqrt`, `pow` |
| `import std.math$;` | every public name, unqualified |
| `import std.math$ hide [max];` | every public name except `max`, unqualified |

The key appears only in the import, never where the name is used. When two
dependencies each have a shelf `math`, a file that imports both gives one of
them another name with `as`: `import impostor.math as fakeMath;`.

`$` separates a package from its member everywhere, including the compiler's
own names such as `@primitives$String`
([Intrinsics and concepts](intrinsics.md)). Keeping the package prefix shows which
package declares an identifier:

```zane
package hello;

import std.core$;
import std.math;

Unit main(console Console) {
	console!print(String(math$sqrt(Float(16.0))));
	console!print(String(math$max(Int(3), Int(7))));
	return Unit();
}
```

```output
4
7
```

and listing members imports only those members:

```zane
package hello;

import std.core$;
import std.math$[sqrt, max];

Unit main(console Console) {
	console!print(String(sqrt(Float(16.0))));
	console!print(String(max(Int(3), Int(7))));
	return Unit();
}
```

```output
4
7
```

`hide` leaves out names that the file declares itself or imports from another
package:

```zane
package hello;

import std.core$;
import std.math$ hide [max];

Int max(a Int, b Int, c Int) {
	most Int = a;
	if(most < b) {
		most = b;
	}
	if(most < c) {
		most = c;
	}
	return most;
}

Unit main(console Console) {
	console!print(String(max(Int(3), Int(7), Int(5))) + " " + String(min(Int(3), Int(7))));
	return Unit();
}
```

```output
7 3
```

Each imported name has one spelling in a file, so `import std.math;` and
`import std.math$sqrt;` together are an error, and two imports that bring in
the same bare name are an error at the import. An import only adds names: an
operator such as `+` is always declared in the package of one of its operand
types, so no import can change the meaning of an expression.

## Privacy

A declaration whose name starts with `_` is private to its package, and so is
a field whose name starts with `_`: code in the same package can use the
private name, and code in other packages cannot. Everything else is public. A
shelf whose own name starts with `_` can be imported only inside its project.

```zane fragment
package geometry;

import std.core$;

type Circle = struct {
	_radius Float;
}
Circle(radius Float) => init{ _radius = radius; }

Float area(this Circle) => _square(this._radius) * 3.14159;

Float _square(x Float) => x * x;
```

Another package can build a `Circle` and call `area` on it, but not read
`_radius` or call `_square`.

## Dependencies

A project can import the shelves of another project's library once it depends
on that library. `zane add <url>` records the dependency in `zane.coda` and
prints the `import` lines for the library's shelves.
[Projects](../guides/projects.md) covers the manifest and versions.

## Packages that take parameters

A library package can take type and number parameters, as a type can. The
parameters follow the name in the `package` line. This library takes the type
of an app, and reads the app's name and version from the constants of the type
([Types](types.md#constants-and-functions-of-a-type)):

```zane fragment
package banner[App AppKind];

import std.core$;

kind AppKind = Type;
AppKind.name String;
AppKind.version Int;

String title() => App.name + " v" + String(App.version);
```

The app's package declares a type that satisfies the kind `AppKind`
([Generics](generics.md#kinds)):

```zane fragment
package chess;

import std.core$;

type Chess = struct {
	_level Int;
}
Chess(level Int) => init{ _level = level; }

Chess.name String("Chess");
Chess.version Int(3);
```

An import of `banner` states the arguments. `banner[chess$Chess]` is the full
name of one package, as `List[Int]` is the full name of one type. The file also
imports `chess`, because the argument names a type of that package:

```zane fragment
package hello;

import std.core$;
import banner[chess$Chess] as chessBanner;
import chess;

Unit main(console Console) {
	console!print(chessBanner$title());   // prints `Chess v3`
	return Unit();
}
```

Two argument lists give two separate packages, whose types are distinct.

The compiler checks `banner` where it is declared, even when no package imports
it. As in a generic function, the package may use only what the kind of a
parameter requires: `App.name` is allowed because `AppKind` requires `name`, and
reading a constant that `AppKind` does not require is an error in `banner`
itself.

## In the spec

- [Packages](https://github.com/zane-lang/spec/blob/main/spec/packages.md):
  [projects and packages](https://github.com/zane-lang/spec/blob/main/spec/packages.md#2-projects-and-packages),
  [imports](https://github.com/zane-lang/spec/blob/main/spec/packages.md#3-imports-and-member-access),
  [packages with parameters](https://github.com/zane-lang/spec/blob/main/spec/packages.md#26-a-library-package-may-take-type-and-number-parameters),
  [visibility](https://github.com/zane-lang/spec/blob/main/spec/packages.md#4-package-visibility)
  and [test packages](https://github.com/zane-lang/spec/blob/main/spec/packages.md#7-test-packages)
- [Dependencies](https://github.com/zane-lang/spec/blob/main/spec/dependencies.md)
- The story behind it: [packages](https://github.com/zane-lang/spec/blob/main/stories/packages.md)
