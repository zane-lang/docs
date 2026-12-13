# Generics

This page covers types and functions that take type parameters or number parameters, the limits on a veiled value, and the containers and maps built on them.

## Generic types

A type can take parameters in `[ ]` after its name. `Type` marks a parameter
that ranges over types:

```zane
package hello;

import core$;

type Pair[A Type, B Type] = struct {
	first A;
	second B;
}
Pair[A, B](first A Type, second B Type) => init{ first; second; }

B second(this Pair[A Type, B Type]) => this.second;

Unit main() {
	console Console(@program$console);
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
type parameter is introduced where it first appears with its concept:
`first A Type` introduces `A`, and after that `A` is written bare. A call has
no `[ ]` either: `Pair(String("answer"), Int(42))` infers `A` and `B`
from the arguments.

The case of the identifier before a `[` determines what the brackets hold.
After a type, which starts upper-case, `[ ]` holds type arguments, as in
`List[Int]`; after a value, which starts lower-case, `[ ]` reads an element,
as in `values[2]`.

## Generic functions

The compiler checks a generic function separately for each type it is called
with, so the function's body can use any operation that those types have:

```zane
package hello;

import core$;

T largest(values List[T Type]) {
	best T = values[Int(1)];
	loop(Int(2), values:size()) {
		(i);
		if(best < values[i]) {
			best = values[i];
		}
	}
	return best;
}

Unit main() {
	console Console(@program$console);
	ints List[Int] = List(Int);
	ints!push(Int(4));
	ints!push(Int(9));
	ints!push(Int(2));
	console!print(String(largest(ints)));

	floats List[Float] = List(Float);
	floats!push(Float(0.5));
	floats!push(Float(1.5));
	console!print(String(largest(floats)));
	return Unit();
}
```

```output
9
1.5
```

Calling `largest` with a list whose element type has no `<` is a
compile-time error, and the error message names both the missing `<` and the
call that needs it.

The body may call a `T`'s methods, operators and constructors, read it with
a subscript such as `value[i]`, pass it on, and store it, and nothing else. A value whose type is
a type parameter is **veiled**, so the body may not read its fields, `match`
on it or name one of its members, because the type that fills `T` may have
none. The compiler checks this once where the generic function is declared,
whether or not anything calls it.

## Passing a type as an argument

A parameter of type `Type` takes a type as an ordinary argument. That is how
an empty container is made: `List(Int)` is an empty `List[Int]`, because an
empty list has no elements from which the constructor could infer the element
type.

```zane
package hello;

import core$;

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

Unit main() {
	console Console(@program$console);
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

import core$;

Int total(values Array[Int, n @concepts$Int]) {
	sum Int(0);
	in(values) {
		(value);
		sum = sum + value;
	}
	return sum;
}

Unit main() {
	console Console(@program$console);
	three Array[Int, 3] = Array([Int(1), Int(2), Int(3)]);
	five Array[Int, 5] = Array([Int(1), Int(1), Int(1), Int(1), Int(1)]);
	console!print(String(total(three)) + " " + String(total(five)));
	return Unit();
}
```

```output
6 5
```

## Containers

`core` has four containers, all generic over their element type, and two
maps, generic over their key and value types:

| Type | Size | Holds |
|---|---|---|
| `Array[T, n]` | fixed, `n` | values, copied with the array |
| `List[T]` | grows | values, copied with the list |
| `ArrayRef[T, n]` | fixed, `n` | elements that stay in place; the container is a reference type |
| `ListRef[T]` | grows | owners, moved in and out, or references |
| `Map[K, V]` | grows | values under keys, copied with the map |
| `MapRef[K, V]` | grows | owners under keys; the map is a reference type |

`List`, `Array` and `Map` are value types themselves: assigning a list copies
it with its elements. `ListRef` holds owners of reference types, which
[Memory](memory.md) explains.

Besides starting empty, as `List(Int)` does, any container can be built
from an array literal, and a map from a map literal, `{ key, value; … }`. A literal of bare literals such as `[3, 8]`
gives no element type, so its constructor takes the element type, or the key
and value types, after it, and converts each element:

```zane
package hello;

import core$;

Unit main() {
	console Console(@program$console);
	scores List[Int] = List([Int(7), Int(3), Int(9)]);
	sizes Array[Int, 3] = Array([1, 2, 4], Int);
	ages Map[String, Int] = Map({ "ada", 36; "alan", 41; }, String, Int);
	ages!set("grace", Int(85));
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

A map finds a key through the key type's `hash` and `==`, which `core`
declares for `Int`, `I32`, `U8`, `Bool` and `String`. The `core` pages on
[containers](https://github.com/zane-lang/std/blob/main/docs/core/containers.md)
and [maps](https://github.com/zane-lang/std/blob/main/docs/core/map.md) list
their methods.

## In the spec

- [Generics](https://github.com/zane-lang/spec/blob/main/spec/generics.md):
  [types as templated functions](https://github.com/zane-lang/spec/blob/main/spec/generics.md#2-types-as-templated-functions),
  [the parameter model](https://github.com/zane-lang/spec/blob/main/spec/generics.md#3-the-parameter-model),
  [veiled values](https://github.com/zane-lang/spec/blob/main/spec/generics.md#38-a-veiled-value-is-reached-only-through-verbs-and-subscripts),
  [calls](https://github.com/zane-lang/spec/blob/main/spec/generics.md#5-constructor-and-function-calls-)
  [container primitives](https://github.com/zane-lang/spec/blob/main/spec/generics.md#8-container-storage-primitives)
  and [map literals](https://github.com/zane-lang/spec/blob/main/spec/generics.md#87-a-map-literals-entries-are-read-into-lists)
- The story behind it: [generics](https://github.com/zane-lang/spec/blob/main/stories/generics.md)
