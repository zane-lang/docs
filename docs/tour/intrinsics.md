# Intrinsics and concepts

This page explains the names that start with `@`, which the compiler supplies: the storage types and operations that `core` is built on, the concept types of literals and blocks, the intrinsic kinds of type parameters, and the capabilities that `main` receives.

## What `@` marks

Every name that starts with `@` is an **intrinsic**: a type, a kind or an
operation that the compiler supplies rather than a package declares. The
`$` after the namespace separates it from the member, as it does after a
package name, so `@primitives$String` is the member `String` of the intrinsic
namespace `@primitives$`.

Zane keeps the language itself small. `Int`, `String`, `+`, `if` and the
loops are not built into the compiler: the `core` package declares them, in
ordinary Zane, on top of the intrinsics. So `core`'s
[`primitives.zn`](https://github.com/zane-lang/std/blob/main/lib/core/primitives.zn)
declares `Int` as a struct around a 64-bit machine integer:

```zane fragment
type Int = struct {
	_value @primitives$I64;
}

Int +(left Int, right Int) => Int(@operators$add(left._value, right._value));
```

The `@` makes the line between language and library visible in the source:
whatever has no `@` is declared in some package, and you can read its
declaration.

Each intrinsic namespace holds one kind of intrinsic:

| Namespace | Holds | Examples |
|---|---|---|
| `@primitives$` | storage types with a fixed machine layout | `I32`, `I64`, `F32`, `F64`, `Bool`, `String`, `Unit`, `Array[T, n]`, `List[T]` |
| `@concepts$` | the types of literals and blocks, which have no storage of their own | `Int`, `Float`, `String`, `Array[T, n]`, `Map[K, V]`, `Block[T]` |
| `@operators$` | machine operations on primitives | `add`, `multiply`, `lessThan`, `equal`, `not` |
| `@math$` | math functions on scalar primitives | square root, rounding, trigonometry, bit operations |
| `@controlflow$` | the operations that branch, repeat and exit | `branch`, `repeat`, `run`, `exitFromCall`, `work`, `register` |
| `@kinds$` | [kinds](generics.md#kinds) of type parameters | `Either`, `Equal` |
| `@capabilities$` | the types of the program's outside state | `Console`, `Arguments`, `Clock`, `Threads`, `Filesystem` |

Every package reaches every namespace without an import.

## Storage primitives

A **storage primitive** fixes exactly what the machine holds:
`@primitives$I64` is a 64-bit integer, `@primitives$F64` a 64-bit IEEE float,
and `@primitives$String` a string's bytes. A primitive has no operators, and
its few methods, such as `@primitives$String`'s `byteCount`, are intrinsics
too. A program can use primitives without `core`, calling the machine
operations directly. This program imports nothing, so it also builds in a
project without dependencies:

```zane
package hello;

alias I64 = @primitives$I64;

@primitives$Unit main(console @capabilities$Console) {
	sum I64 = @operators$add(I64(40), I64(2));
	console!print(@primitives$String(sum));
	return @primitives$Unit();
}
```

```output
42
```

`core` wraps each primitive in a type of its own: `Int` around
`@primitives$I64`, `Float` around `@primitives$F64`, `String` around
`@primitives$String`. A struct with one primitive field has that primitive's
layout, so an `Int` costs exactly what an `@primitives$I64` costs. The
wrapper is where operators, methods and conversions live, and it is library
code that you can read and that a new version of `std` can change without a
new compiler.

`core` also declares implicit conversions from its types to their
primitives, such as `implicit @primitives$I64(v Int)`, so an `Int` passes
wherever a function takes an `@primitives$I64`. The other direction is
implicit only for some types: `Int` and `Bool` convert from their primitives
implicitly, while `Float` and `String` need an explicit call such as
`Float(value)`. That is why a foreign verb, which uses primitive
types ([Calling C](../guides/c-interop.md)), accepts `core`'s types as
arguments.

## Concepts: what a literal is

In most languages the compiler gives a literal a type of the compiler's own
choosing: `42` is an `int` in C and Java, and Rust picks `i32` when no
other rule fixes the type. Zane's compiler picks no type. The literal `42` has the
**concept type** `@concepts$Int`, the type of an integer literal, and stays
one until a parameter declares its final type. `2.5` is a `@concepts$Float`
and `"text"` a `@concepts$String`.

A concept type stands only in a parameter, never in storage: a symbol, a field
or a list element cannot have one. A function that takes a literal declares a
concept-typed parameter, and a type that accepts literals declares an implicit
constructor from the concept. `core`'s `Int` has one:

```zane fragment
implicit Int(v @concepts$Int) => Int(@primitives$I64(v));
```

So passing `20` where a function takes an `Int` works because `core` declares
how `20` becomes an `Int`, not because the compiler knows about `Int`. An
operator's operands are passed as written, so `width * 2` works through a
separate overload, `Int *(left Int, right @concepts$Int)`, which `core`
declares for each operator. A type of your own that should take literals as
operands declares such overloads too. A declaration does not
convert on its own, so `width Int = 6;` is an error, and `width Int = Int(6);`
calls the constructor ([Basics](basics.md)). A concept cannot be stored:

```zane error
// error: is never storage
package hello;

import std.core$;

Unit main() {
	n @concepts$Int = 3;
	return Unit();
}
```

### What concepts buy

Because the compiler privileges no type, any package's type takes a literal on
exactly the terms `Int` does. A type for temperatures, money or big integers
declares a constructor from the concept and is then as easy to use as a
built-in type:

```zane
package hello;

import std.core$;

type Celsius = struct {
	degrees Float;
}

implicit Celsius(v @concepts$Float) => init{ degrees = Float(v); }

String describe(t Celsius) => String(t.degrees) + " degrees";

Unit main(console Console) {
	console!print(describe(21.5));
	return Unit();
}
```

```output
21.5 degrees
```

A function can also overload on concepts: `@concepts$Int` and
`@concepts$Float` are different types, so one overload can take an integer
literal and another a float literal ([Generics](generics.md)).

A number literal is known at compile time, so its conversion is checked at
compile time too. A number literal that its primitive cannot hold is a compile-time error
rather than a value that wraps when the program runs:

```zane error
// error: is out of range for `@primitives$I32`
package hello;

import std.core$;

Unit main() {
	big @primitives$I32 = @primitives$I32(99999999999);
	return Unit();
}
```

Go's untyped constants and Swift's literal protocols come closest to this: in
both, a literal waits for its context to give it a type. A Go constant becomes
only a type built on one of Go's numeric types, and Swift lets any type opt
in, as Zane's implicit constructors do. Zane has no numeric type built into the
compiler at all, so `core`'s `Int` takes literals through the same mechanism
as every other package's types.

### Concepts that are not literals

The same rule, a parameter type and never storage, covers the source
constructs that are not values:

- `@concepts$Block[T]` is the type of a block argument that receives a `T`
  on each run. A function that takes a block is expanded at each call site,
  so a block costs nothing at run time, and `if` and loops are ordinary
  functions ([Control flow](control-flow.md)).
- `@concepts$Int` marks a number parameter, as in `Array[T, n @concepts$Int]`,
  whose value is known at compile time ([Generics](generics.md)).
- `@concepts$Array[T, n]` and `@concepts$Map[K, V]` are the types of
  `[ ]` and `{ }` literals. An array literal carries its element type and
  length, which is how `Array([Int(1), Int(2)])` knows it holds two `Int`s. `core`
  declares implicit conversions from array literals to `List`, so an array
  literal can be passed for a `List` parameter
  ([Generics](generics.md#containers)).
- `@concepts$String` carries a string literal's text and its `\%name`
  interpolations.

## Operations and control flow

`@operators$` and `@math$` are the machine operations that a package's own
operators and math functions are written over, as `core`'s `+` on `Int` is
written over `@operators$add` above. An intrinsic is never an operator itself,
so every operator a program uses is declared in some package and can be read
there.

`@controlflow$` holds the six operations that every branch and loop is built
from. `core`'s `if` is three lines:

```zane fragment
Bool if(condition Bool, body @concepts$Block[@primitives$Unit]) {
	@controlflow$branch(condition, body);
	return condition;
}
```

No intrinsic's signature names a type that a package declares: intrinsics
take storage primitives, function values, and type parameters, such as the
subject of any type that the worker intrinsics take. That is what keeps
`core` an ordinary package: `@controlflow$branch` takes an
`@primitives$Bool`, `core`'s `Bool` reaches it through an implicit conversion
that `core` declares, and any other package can declare its own control flow
on exactly the same footing. A compiler release therefore fixes the
language without fixing any library, so `std` versions move independently of
the compiler ([Projects](../guides/projects.md)).

## Capabilities

The types in `@capabilities$` stand for the outside state that a program can
reach. No code can construct them: the program has one instance of each type,
and `main` receives an instance as a parameter of that type, as the example
under [Storage primitives](#storage-primitives) receives the console. `core`
wraps each type in one of its own, such as `Console`, whose methods take
`core`'s `String`, and `main` can receive the wrapper instead
([Effects and capabilities](effects.md#capabilities)).

## Where you write `@` yourself

Most code uses `core`'s types and never names an intrinsic. You write one:

- to declare a type of your own that `main` can receive, whose constructor
  takes a reference such as `&@capabilities$Console`;
- as `main`'s abort type, `@primitives$String`, because the program writes
  the abort message itself ([Testing](../guides/testing.md));
- to take a literal or a block in a parameter of your own:
  `@concepts$Int`, `@concepts$Float`, `@concepts$Block[T]`;
- to declare a number parameter: `n @concepts$Int`;
- in a foreign verb's signature, which uses primitives for its scalars and
  strings ([Calling C](../guides/c-interop.md));
- to write a type, operator or control-flow function of your own over the
  machine operations, as `core` does.

## In the spec

- [Syntax](https://github.com/zane-lang/spec/blob/main/spec/syntax.md):
  [intrinsic namespaces](https://github.com/zane-lang/spec/blob/main/spec/syntax.md#27-intrinsic-namespaces),
  [compiler concept types](https://github.com/zane-lang/spec/blob/main/spec/syntax.md#28-compiler-concept-types)
  and [the block-argument type](https://github.com/zane-lang/spec/blob/main/spec/syntax.md#212-the-block-argument-type)
- [The compiler's capabilities](https://github.com/zane-lang/spec/blob/main/spec/effects.md#66-the-compilers-capabilities)
- [Types](https://github.com/zane-lang/spec/blob/main/spec/types.md):
  [literals and their storage primitives](https://github.com/zane-lang/spec/blob/main/spec/types.md#27-literals-and-their-storage-primitives)
- [Operators](https://github.com/zane-lang/spec/blob/main/spec/operators.md),
  [math](https://github.com/zane-lang/spec/blob/main/spec/math.md) and
  [the control-flow intrinsics](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#4-control-flow-intrinsics)
- The stories behind it:
  [`intrinsic` names the whole `@` space](https://github.com/zane-lang/spec/blob/main/stories/syntax.md#intrinsic-names-the-whole--space),
  [how a literal lowers into primitive storage](https://github.com/zane-lang/spec/blob/main/stories/types.md#how-a-literal-lowers-into-primitive-storage)
  and [what the control-flow intrinsics are stated over](https://github.com/zane-lang/spec/blob/main/stories/control-flow.md#two-intrinsics-and-what-they-are-stated-over)
