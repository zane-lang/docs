# Generics

This page covers types and functions that take type parameters or number parameters, kinds of type parameters and the operations they allow, and the containers and maps built on them.

## Generic types

A type can take parameters in `[ ]` after its name. The declaration of a type
parameter gives the parameter a **kind**, which determines the types that the
parameter accepts. `A Type` declares a parameter `A` of kind `Type`, which
accepts every value type:

```zane
package hello;

import std.core$;

type Pair[A Type, B Type] = struct {
	first A;
	second B;
}
Pair[A, B](first A Type, second B Type) => init{ first; second; }

B second(this Pair[A Type, B Type]) => this.second;

Unit main(console Console) {
	p Pair(String("answer"), Int(42));
	console!print(p.first + " = " + String(p:second()));
	q Pair[Int, Bool] = Pair(Int(1), Bool(true));
	console!print(String(q.first));
	return Unit();
}
```

```output
answer = 42
1
```

`Pair[String, Int]` and `Pair[Int, Bool]` are two separate concrete types,
each with its own fixed layout.

A function, method or constructor has no `[ ]` header of its own. Instead, a
type parameter is introduced where it first appears followed by a kind:
`first A Type` introduces `A`, and after that `A` is written bare. A call has
no `[ ]` either: `Pair(String("answer"), Int(42))` infers `A` and `B`
from the arguments. For a bare `42`, the compiler would infer the
literal's [concept type](intrinsics.md#concepts-what-a-literal-is), which a
field cannot store, so this call writes `Int(42)`.

The case of the identifier before a `[` determines what the brackets hold.
After a type, which starts upper-case, `[ ]` holds type arguments, as in
`List[Int]`; after a value, which starts lower-case, `[ ]` reads an element,
as in `values[2]`.

## Generic functions

The body of a generic function may use only the operations that the kind of
each type parameter requires. `Ordered`, a kind that `core` declares, requires
the operator `<`, so a function with a type parameter of kind `Ordered` may
compare two values of that type:

```zane
package hello;

import std.core$;

T largest(values List[T Ordered]) {
	best T = values[1];
	loop(2, values:size()) {
		(i);
		if(best < values[i]) {
			best = values[i];
		}
	}
	return best;
}

Unit main(console Console) {
	console!print(String(largest(List([4, 9, 2], Int))));
	console!print(String(largest(List([0.5, 1.5], Float))));
	return Unit();
}
```

```output
9
1.5
```

`List([4, 9, 2], Int)` builds a list from an array literal, and its last argument
is the element type ([Containers](#containers)).

The compiler checks the body once, where the function is declared, whether or
not anything calls it. `Type` requires no operation, so a body that
compares two values of a `T Type` is an error:

```zane error
// error: its kind `Type` requires no operator `<`
package hello;

import std.core$;

T larger(a T Type, b T) {
	if(a < b) {
		return b;
	}
	return a;
}

Unit main() {
	return Unit();
}
```

A value whose type is a type parameter is **veiled**. The body may store a
veiled value, pass it on, and use the operations that the kind of `T`
requires. The body may not
read the value's fields or `match` on it, because the type that fills `T` may
have no such field or case.

At a call, the compiler checks that the type that fills a parameter
satisfies the kind of the parameter. Calling `largest` with a list whose element type has no
`<` is an error at that call.

## Kinds

`Type`, `#Type` and `Either` require no operation. `Equal`, `Ordered` and
`Key` each require one or more:

| Kind | Accepts |
|---|---|
| `Type` | value types and concept types |
| `#Type` | reference types |
| `Either` | both |
| `Equal` | types with the operator `==` |
| `Ordered` | types with the operator `<` |
| `Key` | types with `==` and the method `hash`, which the keys of a map need |

`Type` and `#Type` are part of the language. `core` declares the other names:
`Either` and `Equal` stand for the compiler's `@kinds$Either` and
`@kinds$Equal`, and `core` declares `Ordered` and `Key` as any package can
declare a kind.

`kind Shape = Type;` declares a kind `Shape` that accepts only types that
`Type` accepts. The declarations that write `Shape` in place of a type, and
have no body, are the **requirements** of `Shape`. A requirement can be a
method, a function, an operator, a constructor, or a constant or function that
belongs to the type itself ([Types](types.md#constants-and-functions-of-a-type)):

```zane
package hello;

import std.core$;

kind Shape = Type;
Float area(this Shape);
Shape.label String;

type Square = struct {
	side Float;
}
Square(side Float) => init{ side; }
Float area(this Square) => this.side * this.side;
Square.label String("square");

type Circle = struct {
	radius Float;
}
Circle(radius Float) => init{ radius; }
Float area(this Circle) => this.radius * this.radius * 3.0;
Circle.label String("circle");

String describe(shape S Shape) => S.label + " of area " + String(shape:area());

Unit main(console Console) {
	console!print(describe(Square(2.0)));
	console!print(describe(Circle(1.0)));
	return Unit();
}
```

```output
square of area 4
circle of area 3
```

A type satisfies a kind by declaring a match for each requirement, normally in
the package that declares the type. Neither `Square` nor `Circle` mentions
`Shape`, so a type can satisfy a kind that was written after the type. A call
with a type that lacks a match is an error:

```zane error
// error: does not satisfy its kind
package hello;

import std.core$;

kind Shape = Type;
Float area(this Shape);

Float twice(shape S Shape) => shape:area() * 2.0;

Unit main() {
	twice(Int(3));
	return Unit();
}
```

The words `and` and `or` join kinds, but only on the right of a `kind`
declaration: `kind Sortable = Equal and Ordered;` accepts the types that
satisfy both kinds.

A reference type can fill a parameter declared as `T #Type` or `T Either`. For
such a parameter, `^T` is an owner when `T` is a reference type, and a
copied value when `T` is a value type ([Memory](memory.md)):

```zane
package hello;

import std.core$;

type Box[T Either] = #struct {
	value T;
}
Box[T](value ^T Either) => init{ value; }

type Account = #struct {
	balance Int;
}
Account(balance Int) => init{ balance; }

Unit main(console Console) {
	number Box(Int(3));
	account Box(Account(7));
	console!print(String(number.value) + " " + String(account.value.balance));
	return Unit();
}
```

```output
3 7
```

## Passing a type as an argument

A parameter whose type is a kind, such as `T Type`, takes a type as an
ordinary argument. That is how
an empty container is made: `List(Int)` is an empty `List[Int]`, because an
empty list has no elements from which the constructor could infer the element
type.

```zane
package hello;

import std.core$;

type Stack[T Type] = struct {
	items List[T];
}
Stack[T](T Type) => init{ items = List(T); }

Unit push(this Stack[T Type], item T) mut {
	this.items!push(item);
	return Unit();
}
T pop(this Stack[T Type]) mut => this.items!remove(this.items:size());
Int size(this Stack[T Type]) => this.items:size();

Unit main(console Console) {
	s Stack(String);
	s!push("first");
	s!push("second");
	top String = s!pop();
	console!print(top + ", " + String(s:size()) + " left");
	return Unit();
}
```

```output
second, 1 left
```

## Number parameters

A parameter written `n @concepts$Int` ranges over whole numbers known at
compile time. `@concepts$Int` is the type of an integer literal
([Intrinsics and concepts](intrinsics.md)). `Array[T, n]` uses a number parameter for its length, so the
length is part of the array's type:

```zane
package hello;

import std.core$;

Int total(values Array[Int, n @concepts$Int]) {
	sum Int(0);
	in(values) {
		(value);
		sum = sum + value;
	}
	return sum;
}

Unit main(console Console) {
	three Array[Int, 3] = Array([1, 2, 3], Int);
	five Array[Int, 5] = Array([1, 1, 1, 1, 1], Int);
	console!print(String(total(three)) + " " + String(total(five)));
	return Unit();
}
```

```output
6 5
```

## Containers

`core` declares these containers:

| Type | Size | Holds |
|---|---|---|
| `Array[T, n]` | fixed, `n` | values, copied with the array |
| `List[T]` | grows | values, copied with the list |
| `ArrayRef[T, n]` | fixed, `n` | elements that stay in place; the container is a reference type |
| `ListRef[^T]` | grows | owners, moved in and out; the list is a reference type |
| `ListRef[&T]` | grows | references; the list is a reference type |
| `ListRef[V]` | grows | values of a value type `V`; the list is a reference type |
| `Map[K, V]` | grows | values under keys, copied with the map |
| `MapRef[K, ^V]` | grows | owners under keys; the map is a reference type |
| `MapRef[K, &V]` | grows | references under keys; the map is a reference type |
| `MapRef[K, V]` | grows | values of a value type `V` under keys; the map is a reference type |
| `Set[K]` | grows | distinct values, copied with the set |
| `Optional[T]` | none or one | a value that may be absent |

`List`, `Array` and `Map` are value types themselves: assigning a list copies
it with its elements. The type argument of a `ListRef` or a `MapRef` determines
what the container holds: `ListRef[^Account]` holds owners,
`ListRef[&Account]` holds references, and `ListRef[Int]` holds copied values.
[Memory](memory.md) explains owners and references.

Besides starting empty, as `List(Int)` does, a list, an array or a set can be
built from an array literal, and a map from a map literal,
`{ key, value; … }`. A literal of bare literals such as `[3, 8]` gives no
element type, so its constructor takes the element type, or the key
and value types, after it, and converts each element:

```zane
package hello;

import std.core$;

Unit main(console Console) {
	scores List[Int] = List([7, 3, 9], Int);
	sizes Array[Int, 3] = Array([1, 2, 4], Int);
	ages Map[String, Int] = Map({ "ada", 36; "alan", 41; }, String, Int);
	ages!set("grace", 85);
	console!print(String(scores:size()) + " " + String(sizes[3]) + " " + String(ages["alan"]));
	in(ages:keys()) {
		(name);
		console!print(name + " " + String(ages[name]));
	}
	return Unit();
}
```

```output
3 4 41
ada 36
alan 41
grace 85
```

An array literal is also converted to a `List` when it is passed for a
parameter of type `List[T]`, without writing `List(…)`. The elements either have
the type `T` already, or are bare literals for a list of `Int`, `Float`,
`String` or `Bool`:

```zane
package hello;

import std.core$;

Int total(values List[Int]) {
	sum Int(0);
	in(values) {
		(value);
		sum = sum + value;
	}
	return sum;
}

Unit main(console Console) {
	apples Int(4);
	console!print(String(total([1, 2, 3])));
	console!print(String(total([apples, apples * 2])));
	return Unit();
}
```

```output
6
12
```

The conversion applies only to arguments, so a declaration writes
`values List[Int] = List([1, 2, 3], Int);`. It also needs an element type that
the function fixes: `in(values)` accepts a list of any element type, so it takes
no bare literal.

A map finds a key through the key type's `hash` and `==`, which `Key`
requires. `core` declares both for `Int`, `I32`, `U8`, `Bool` and `String`,
and a type of your own becomes a key type when you declare them for it. Two
keys that are equal by `==` must have the same `hash`, or the map may not find
a key that it holds. `combineHash` joins the hashes of several fields:

```zane
package hello;

import std.core$;

type Point = struct {
	x Int;
	y Int;
}
Point(x Int, y Int) => init{ x; y; }
Bool ==(left Point, right Point) => left.x == right.x and left.y == right.y;
Int hash(this Point) => combineHash(this.x:hash(), this.y:hash());

Unit main(console Console) {
	names Map[Point, String] = Map(Point, String);
	names!set(Point(0, 0), "origin");
	console!print(names[Point(0, 0)]);
	return Unit();
}
```

```output
origin
```

A list whose elements satisfy `Ordered` has the method `sort`, and `sortWith`
sorts any list by a comparison that you pass:

```zane
package hello;

import std.core$;

type Person = struct {
	name String;
	phone Optional[String];
}
Person(name String, phone Optional[String]) => init{ name; phone; }

Unit main(console Console) {
	people List[Person] = List([Person("Bo", Optional(String)), Person("Ada", Optional.some(String("555")))]);
	people!sortWith(Bool(a Person, b Person) => a.name < b.name);
	in(people) {
		(person);
		console!print(person.name + ": " + person.phone:getOr("no phone"));
	}
	seen Set[Int] = Set([3, 5, 3], Int);
	console!print(String(seen:size()));
	return Unit();
}
```

```output
Ada: 555
Bo: no phone
2
```

The `core` pages on
[containers](https://github.com/zane-lang/std/blob/main/docs/core/containers.md)
and [maps](https://github.com/zane-lang/std/blob/main/docs/core/map.md) list
their methods.

## In the spec

- [Generics](https://github.com/zane-lang/spec/blob/main/spec/generics.md):
  [types as templated functions](https://github.com/zane-lang/spec/blob/main/spec/generics.md#2-types-as-templated-functions),
  [the parameter model](https://github.com/zane-lang/spec/blob/main/spec/generics.md#3-the-parameter-model),
  [kinds](https://github.com/zane-lang/spec/blob/main/spec/generics.md#33-a-type-parameters-concept-is-a-kind),
  [veiled values](https://github.com/zane-lang/spec/blob/main/spec/generics.md#38-a-generic-body-reaches-a-veiled-value-only-through-the-requirements-of-the-kind-of-its-type),
  [requirements](https://github.com/zane-lang/spec/blob/main/spec/generics.md#311-a-kinds-requirements-are-declarations-without-a-body),
  [satisfying a kind](https://github.com/zane-lang/spec/blob/main/spec/generics.md#312-a-type-satisfies-a-kind-by-declaring-a-match-for-each-requirement),
  [calls](https://github.com/zane-lang/spec/blob/main/spec/generics.md#5-constructor-and-function-calls-)
  [container primitives](https://github.com/zane-lang/spec/blob/main/spec/generics.md#8-container-storage-primitives)
  and [map literals](https://github.com/zane-lang/spec/blob/main/spec/generics.md#87-a-map-literals-entries-are-read-into-lists)
- The story behind it: [generics](https://github.com/zane-lang/spec/blob/main/stories/generics.md)
