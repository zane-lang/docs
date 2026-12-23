# Types

This page covers structs, their constructors, value semantics, constants and functions of a type, operators on your own types, operators that take a type, and type aliases.

## Structs

A `struct` groups named fields. The type body holds only fields; the type's
constructors and methods are declared next to the type, at package scope:

```zane
package hello;

import std.core$;

type Vec = struct {
	x Int;
	y Int;
}
Vec(x Int, y Int) => init{ x; y; }

String show(this Vec) {
	sx String = String(this.x);
	sy String = String(this.y);
	return String("(\%sx, \%sy)");
}

Unit main(console Console) {
	a Vec(Int(1), Int(2));
	a.y = a.y + 5;
	console!print(a:show());
	console!print(String(a.x));
	return Unit();
}
```

```output
(1, 7)
1
```

A **constructor** is a function named after its type. It returns the new
value with `init{ … }`, which sets every field: `init{ x = Int(0); }` sets `x`
to a value, and `init{ x; }` is short for `init{ x = x; }`, taking the
parameter of the same name. `a Vec(Int(1), Int(2));` declares `a` by calling
the constructor; `a Vec = Vec(Int(1), Int(2));` is an equivalent declaration.

A field whose name starts with `_` is private to the package that declares the
type.

## Values are copied

A plain `struct` is a **value type**: assigning it or storing it copies the
whole value, so two symbols never share a value.

```zane
package hello;

import std.core$;

type Vec = struct {
	x Int;
	y Int;
}
Vec(x Int, y Int) => init{ x; y; }

Unit main(console Console) {
	a Vec(Int(1), Int(2));
	b Vec = a;
	b.x = Int(10);
	console!print(String(a.x) + " " + String(b.x));
	return Unit();
}
```

```output
1 10
```

A value type may hold only other value types. A type that needs identity, so
that other code can refer to one particular instance, is declared with `#`:
`type Node = #struct { … }` is a **reference type**, which has one owner and
is moved rather than copied. [Memory](memory.md) covers reference types.

## More ways to construct

A type can have several constructors. A **field constructor** lists fields in
braces, optionally with defaults, and the call names the fields it sets. A
**named constructor** adds an identifier after the type:

```zane
package hello;

import std.core$;

type Weapon = struct {
	name String;
	damage Int;
	rate Float;
}
Weapon{
	name String("Pistol");
	damage Int(10);
	rate Float(1.0);
} {
	return init{ name; damage; rate; }
}
Weapon.fists() => init{ name = String("Fists"); damage = Int(1); rate = Float(2.0); }

Unit main(console Console) {
	pistol Weapon{}
	rifle Weapon{ name = String("Rifle"); damage = Int(40); }
	bare Weapon.fists();
	console!print(pistol.name + " " + String(pistol.damage));
	console!print(rifle.name + " " + String(rifle.damage));
	console!print(bare.name + " " + String(bare.rate));
	return Unit();
}
```

```output
Pistol 10
Rifle 40
Fists 2
```

A statement that ends in `}`, like `pistol Weapon{}`, is closed by that brace
and takes no `;`.

A constructor marked `implicit` and taking one argument is a conversion: when
an argument has the constructor's parameter type and the function expects the
constructor's type, the compiler calls the constructor for you. That is how
`core` turns the literal `"text"`, whose type is the concept
`@concepts$String`, into a `String` when you pass it
([Intrinsics and concepts](intrinsics.md#concepts-what-a-literal-is)), and
implicit constructors work the same way for your own types:

```zane
package hello;

import std.core$;

type Meters = struct {
	value Float;
}
implicit Meters(value Float) => init{ value; }

Meters twice(m Meters) => Meters(m.value * 2.0);

Unit main(console Console) {
	d Meters = twice(Float(1.25));
	console!print(String(d.value));
	return Unit();
}
```

```output
2.5
```

Conversions happen only at arguments, never at a declaration, an assignment
or a `return`, and never more than one at a time.

A constructor is normally declared in the package that declares the type. It
may also be declared in the package that declares the type of one of its
parameters. So a package can declare how its own types convert to a type of
another package: the example in the next section declares a `String`
constructor that takes a `Celsius`. Such a constructor builds its result by
calling the type's other constructors, because only the package that declares
a type may use `init{ … }` for it.

## Constants and functions of a type

A constant, a function or a type alias can belong to a type. The declaration
puts the type's name and a `.` before the member's name, and code that uses
the member writes it the same way:

```zane
package hello;

import std.core$;

type Celsius = struct {
	degrees Float;
}
Celsius(degrees Float) => init{ degrees; }

Celsius.symbol String("C");
Float Celsius.toKelvin(degrees Float) => degrees + 273.15;
alias Celsius.Scalar = Float;

String(value Celsius) => String(value.degrees) + " " + Celsius.symbol;

Unit main(console Console) {
	mild Celsius(Float(21.5));
	console!print(String(mild));
	console!print(String(Celsius.toKelvin(Float(0.0))));
	zero Celsius.Scalar = Float(0.0);
	console!print(String(zero));
	return Unit();
}
```

```output
21.5 C
273.15
0
```

These members are **associated members** of `Celsius`. `Celsius.symbol` is a
constant, so no code can assign to it. `Celsius.toKelvin` is a function
without a subject: it belongs to the type, not to one `Celsius` value.
`Celsius.Scalar` is an alias for `Float`. The package that declares a type
also declares the type's associated constants and aliases.

`main` calls `String(mild)` like any constructor of `String`. A constructor
needs no import of its own, wherever it is declared.

## Operators

Operators are functions whose name is the operator. Declaring `+`, `~`, `==`
and `<` for a type also gives it `-`, `~=`, `>`, `<=` and `>=`, which are
derived from them:

```zane
package hello;

import std.core$;

type Vec = struct {
	x Int;
	y Int;
}
Vec(x Int, y Int) => init{ x; y; }

Vec +(left Vec, right Vec) => Vec(left.x + right.x, left.y + right.y);
Vec ~(v Vec) => Vec(~v.x, ~v.y);
Bool ==(left Vec, right Vec) => left.x == right.x and left.y == right.y;

Unit main(console Console) {
	a Vec(Int(1), Int(2));
	b Vec(Int(10), Int(20));
	c Vec = b - a;
	console!print(String(c.x) + " " + String(c.y));
	same Bool = if(a + c == b) {
		console!print("a + c == b");
	}
	return Unit();
}
```

```output
9 18
a + c == b
```

The operators are a fixed set (`~`, `*`, `/`, `+`, `==`, `<`, `and`, `or`,
and the operators derived from them), with fixed precedence. An operator is
declared in the package of one of its operand types, so importing a package
never changes the meaning of `a + b`.

An operand may also be a type. An operator accepts one through a parameter
of the kind `Type` ([Generics](generics.md#kinds)), whose identifier starts upper-case because it names a type,
and it is declared in the package of its other operand's type:

```zane
package hello;

import std.core$;

type Column[T Type] = struct {
	name String;
	values List[T];
}
Column[T](name String, T Type) => init{ name; values = List(T); }

type Label = struct {
	text String;
}
Label(text String) => init{ text; }

Column[T] *(label Label, T Type) => Column(label.text, T);

Unit main(console Console) {
	ages Column[Int] = Label("age") * Int;
	ages.values!push(Int(30));
	console!print(ages.name + ": " + String(ages.values:size()) + " value");
	return Unit();
}
```

```output
age: 1 value
```

`~` never takes a type, so `label - Int` finds no operator, while
`label * Int` and `label + Int` work wherever `*` or `+` is declared.

## `type` and `alias`

`type` declares a new, distinct type: a `Meters` is not a `Float`, even
though a `Meters` holds a `Float`. `alias` gives another name to an existing type, and the two
names are interchangeable:

```zane
package hello;

import std.core$;

alias Score = Int;

Score bonus(s Score) => s + 10;

Unit main(console Console) {
	points Int(5);
	console!print(String(bonus(points)));
	return Unit();
}
```

```output
15
```

## In the spec

- [Types](https://github.com/zane-lang/spec/blob/main/spec/types.md):
  [value and reference types](https://github.com/zane-lang/spec/blob/main/spec/types.md#2-value-and-reference-types),
  [constructors](https://github.com/zane-lang/spec/blob/main/spec/types.md#3-constructors-and-initialization),
  [associated members](https://github.com/zane-lang/spec/blob/main/spec/types.md#34-associated-members),
  [where a constructor may be declared](https://github.com/zane-lang/spec/blob/main/spec/types.md#311-a-constructor-may-live-in-the-home-package-of-a-parameters-type),
  [implicit constructors](https://github.com/zane-lang/spec/blob/main/spec/types.md#4-implicit-constructors)
  and [`type` and `alias`](https://github.com/zane-lang/spec/blob/main/spec/types.md#5-type-definitions-and-aliases)
- [Operators](https://github.com/zane-lang/spec/blob/main/spec/operators.md):
  [types as operands](https://github.com/zane-lang/spec/blob/main/spec/operators.md#28-an-operand-may-be-a-type)
- The stories behind them: [types](https://github.com/zane-lang/spec/blob/main/stories/types.md)
  and [operators](https://github.com/zane-lang/spec/blob/main/stories/operators.md)
