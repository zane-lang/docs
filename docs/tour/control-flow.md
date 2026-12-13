# Control flow

This page covers branching, loops, early exits and workers, which in Zane are ordinary functions from `core` that take a block.

## Blocks

A call may end with a **block**, a run of statements in braces written after
its parentheses. The called function decides when the block runs, and how
many times.
`if`, `else`, the counting loop `loop` and the rest of this page are declared
that way in `core`'s
[`controlflow.zn`](https://github.com/zane-lang/std/blob/main/lib/core/controlflow.zn);
the language has no `if` or `while` keyword.

A block may use and change the symbols around it. A block is not a value: it
cannot be stored or returned, and it runs only during the call it is passed
to. A `return` written inside a block returns from the function in which the
block is written.

Each time the called function runs the block, it may hand the block one
value, such as the number of the current pass. The block names that value
with a **binder**, `(name);`, written as its first statement. A block that
does not need the value writes no binder.

## `if`, `elif` and `else`

`if` runs its block when the condition holds, and returns a `Bool` that
records whether the block ran. Keep that `Bool` to continue the chain with
`elif` and `else`, which are methods on `Bool`:

```zane
package hello;

import core$;

String classify(n Int) {
	small Bool = if(n < 10) {
		return String("small");
	}
	small!elif(n < 100) {
		return String("medium");
	}
	return String("large");
}

Unit main() {
	console Console(@program$console);
	console!print(classify(Int(5)) + " " + classify(Int(50)) + " " + classify(Int(500)));

	temperature Int(25);
	warm Bool = if(temperature > 30) {
		console!print("hot");
	}
	warm!elif(temperature > 20) {
		console!print("warm");
	}
	warm:else() {
		console!print("cold");
	}
	return Unit();
}
```

```output
small medium large
warm
```

`elif` is called with `!` because it updates the chain's `Bool` to record
that a branch ran; `else` only reads the `Bool`. When the result is not needed, an
`if` is written as a statement on its own.

## Counting with `loop`

`loop(count) { … }` runs its block `count` times and passes each run its
number, `1` through `count`. The block's binder names that number:

```zane
package hello;

import core$;

Unit main() {
	console Console(@program$console);
	total Int(0);
	loop(Int(4)) {
		(i);
		total = total + i;
		console!print("i = " + String(i) + ", total = " + String(total));
	}
	return Unit();
}
```

```output
i = 1, total = 1
i = 2, total = 3
i = 3, total = 6
i = 4, total = 10
```

`loop(start, end)` passes each number from `start` through `end` instead. The
binder is read-only and belongs to one run, so the block cannot change which
passes run. A binder introduces a new identifier, and Zane never lets one
identifier shadow another in scope: two nested loops give their binders
different identifiers, such as `row` and `column`.

## Visiting elements with `in`

`in(values) { … }` runs its block once for each element of a list or array,
first to last, and passes the element. The binder borrows each element, so
the call copies none:

```zane
package hello;

import core$;

Unit main() {
	console Console(@program$console);
	prices List[Int] = List(Int);
	prices!push(Int(3));
	prices!push(Int(8));
	prices!push(Int(12));
	total Int(0);
	in(prices) {
		(price);
		total = total + price;
	}
	console!print(String(total));
	return Unit();
}
```

```output
23
```

Positions in lists, arrays and strings start at 1: a list of `n` elements has
positions `1` to `n`. A block that needs each element's position loops over
the positions with `loop(values:size())` and reads `values[i]`.

Every loop runs a known number of times. A search that stops early returns
from inside the block:

```zane
package hello;

import core$;

Int firstAbove(values List[Int], limit Int) {
	loop(values:size()) {
		(i);
		if(limit < values[i]) {
			return i;
		}
	}
	return Int(0);
}

Unit main() {
	console Console(@program$console);
	values List[Int] = List(Int);
	values!push(Int(3));
	values!push(Int(8));
	values!push(Int(12));
	console!print(String(firstAbove(values, Int(5))));
	return Unit();
}
```

```output
2
```

## `guard` and `do`

`guard(condition)` ends the block it is called in when the condition holds.
In a loop, that skips the rest of the current pass. `guard(condition) { … }`
also takes a block, which runs first when the condition holds, so it can
record why the pass ends. `do` runs its block once, so a `guard` inside a
`do` block can end that block early:

```zane
package hello;

import core$;

Unit main() {
	console Console(@program$console);
	loop(Int(5)) {
		(i);
		guard(i == 3) {
			console!print("skip 3");
		}
		console!print(String(i));
	}

	ready Bool = Bool(false);
	do() {
		guard(~ready);
		console!print("not printed");
	}
	console!print("done");
	return Unit();
}
```

```output
1
2
skip 3
4
5
done
```

`guard` ends the run of the innermost block argument around its call, not the
whole function, so a call to `guard` is legal only inside a block argument
([spec §2.3](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#23-a-block-is-transparent-to-return-and-abort-and-an-exit-ends-its-run)).

## Workers: loops without a count

A **worker** repeats a step until the step reports that the work is
finished: `subject!work(step)` calls the function value `step` on the
subject again and again, for as long as `step` returns `true`. The step is a
lambda that takes the subject as `this`, so all of the worker's state is in
the subject's fields, in plain sight:

```zane
package hello;

import core$;

type Collatz = struct {
	n Int;
	steps Int;
}
Collatz(n Int) => init{ n; steps = Int(0); }

Unit main() {
	console Console(@program$console);
	c Collatz(Int(6));
	c!work(Bool(this Collatz) mut {
		half Int = this.n / 2;
		even Bool = if(half * 2 == this.n) {
			this.n = half;
		}
		even:else() {
			this.n = this.n * 3 + 1;
		}
		this.steps = this.steps + 1;
		return this.n ~= 1;
	});
	console!print("6 reaches 1 in " + String(c.steps) + " steps");
	return Unit();
}
```

```output
6 reaches 1 in 8 steps
```

A worker can also wait between steps. `subject!register(source, step)` calls
`step` at once, and then again each time `source`, an `EventSource`, is
ready. `EventSource.every(interval)` makes a timer that is ready each time
the `Duration` `interval` has passed since the timer was last ready.
`subject!setInterval(every, step)` is `register` on such a timer:

```zane
package hello;

import core$;

type Countdown = struct {
	left Int;
}
Countdown(left Int) => init{ left; }

Unit main() {
	console Console(@program$console);
	c Countdown(Int(3));
	c!setInterval(Duration.milliseconds(10), Bool(this Countdown) mut {
		this.left = this.left - 1;
		return this.left > 0;
	});
	console!print("liftoff");
	return Unit();
}
```

```output
liftoff
```

The timer counts each interval from the moment it was last ready, not from
the end of a step: with `every` at 10 ms, `setInterval` calls the step again
7 ms after a 3 ms step returns. When a step runs past several intervals, the
timer calls the step once more rather than once for each interval it missed
([spec §6.3](https://github.com/zane-lang/spec/blob/main/spec/concurrency.md#63-when-a-step-runs)).

A wait in `register` holds back only the caller of `register`: every spawned
call keeps running while the wait lasts. To run a worker beside the rest of
the program, spawn the call ([Concurrency](concurrency.md)).

## Writing your own

Control flow is ordinary code, so you can declare more of it. A parameter of
type `@concepts$Block[T]` takes a block that receives a `T` on each run, and
a function with no value to hand its block declares
`@concepts$Block[@primitives$Unit]`. The compiler's control-flow intrinsics
run blocks ([Intrinsics and concepts](intrinsics.md) explains the `@`
names): `@controlflow$repeat(n, step)` runs `step` `n` times and hands it the
pass number, and `@controlflow$branch(condition, body)` runs `body` when
`condition` holds. A block written inside the function passes the caller's
block on:

```zane
package hello;

import core$;

Unit times(this Int, body @concepts$Block[@primitives$Unit]) {
	@controlflow$repeat(this, {
		@controlflow$branch(true, body);
	});
	return Unit();
}

Unit main() {
	console Console(@program$console);
	Int(3):times() {
		console!print("hip hip");
	}
	console!print("hooray");
	return Unit();
}
```

```output
hip hip
hip hip
hip hip
hooray
```

The compiler expands a function that takes a block at each call site, so a
block costs nothing at run time.

## In the spec

- [Control flow](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md):
  [block arguments](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#2-block-arguments),
  [binders](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#25-a-binder-names-the-value-a-block-receives),
  [branching and repetition](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#3-branching-and-repetition),
  [`loop` and `in`](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#34-loop-passes-a-counter-and-in-passes-each-element),
  [`guard`](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#36-guard-ends-the-run-of-its-block),
  [workers](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#37-work-and-register-run-a-worker),
  [the intrinsics](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#4-control-flow-intrinsics)
  and [counting from 1](https://github.com/zane-lang/spec/blob/main/spec/control-flow.md#5-1-based-ordinal-counting)
- The story behind it: [how branching and repetition became library code](https://github.com/zane-lang/spec/blob/main/stories/control-flow.md)
