# Concurrency

This page covers `spawn`, which runs a call on another thread, the rules that keep concurrent code free of data races, and worker pools.

## `spawn`

Writing `spawn` before a function or method call runs the call on the
program's thread pool while the code after the call carries on. A symbol bound
to a spawned call holds the call's result once the call finishes, and reading
the symbol waits until then:

```zane
package hello;

import std.core$;

Int fib(n Int) {
	small Bool = if(n < 2) {
		return n;
	}
	return fib(n - 1) + fib(n - 2);
}

Unit main(console Console) {
	a Int = spawn fib(Int(25));
	b Int = spawn fib(Int(20));
	console!print(String(a) + " " + String(b));
	return Unit();
}
```

```output
75025 6765
```

There is no `async` or `await`, and a function's type is the same whether or
not a call to it is spawned: `spawn` marks the call, not the function.

## Spawned writes

A spawned `mut` method may change its subject when the subject is a value
type, and only one running spawn may write a given place at a time. The
scope that spawned the work stays alive until every spawn in it has
finished, so the objects the spawned calls use are never destroyed while those
calls run:

```zane
package hello;

import std.core$;

type Tally = struct {
	sum Int;
}
Tally() => init{ sum = Int(0); }

Unit addUpTo(this Tally, n Int) mut {
	loop(n) {
		(i);
		this.sum = this.sum + i;
	}
	return Unit();
}

Unit main(console Console) {
	left Tally();
	right Tally();
	do() {
		spawn left!addUpTo(Int(100));
		spawn right!addUpTo(Int(10));
	}
	console!print(String(left.sum) + " " + String(right.sum));
	return Unit();
}
```

```output
5050 55
```

The block given to `do` ends only once both spawns are done, so the line
after the block sees both sums. A lambda captures nothing, so a spawned call
can reach only what is passed to it.

Calls that use the console or another
[capability](effects.md#capabilities) need no lock. When two calls running at
once reach the same capability and at least one of them writes, they take
turns. The turn lasts for one call, so another call may print between two
`print` calls.

When `main` has a parameter `threads Threads`,
`threads!setThreads(Int(4)) ?? Unit();` sets the size of the thread pool.
`setThreads` aborts for a count below one, so the call needs a handler
([Errors](errors.md)).

Spawning a worker, as in `spawn subject!setInterval(…)`, runs the worker beside
the code after the call. A worker's wait holds back only that worker, and a
read of a spawned call's result holds back only the reader: every other
spawned call keeps running while the wait lasts. To follow this rule, the
compiler's runtime starts a stand-in thread for every wait it sees on a pool
thread. A pool thread that blocks in a [call into C](../guides/c-interop.md)
gets no stand-in, because the runtime cannot tell a C call that blocks from
one that computes, so queued work waits for another of the pool's threads
(compiler
[divergence 11](https://github.com/zane-lang/compiler/blob/main/docs/spec-divergences.md#11-a-blocking-call-into-c-holds-its-pool-thread)).

## Worker pools

A **worker pool** runs many workers at once, such as one for each network
connection. Each worker is an element, which the pool owns, and a step, which
the pool calls on the element until the step returns `false`. The workers may
share a state, which only the pool's **funnel** writes: a step publishes an
event, and the funnel, a function given to the pool when it is created,
applies the events to the state one at a time.

`finish(pool)` waits until every step has returned `false` and the funnel has
applied every event. It then ends the pool and returns the state. In this
program the two workers publish seven events, whose sum the funnel computes:

```zane
package hello;

import std.core$;

type Counter = struct {
	n Int;
	limit Int;
}
Counter(limit Int) => init{ n = Int(0); limit; }

type Total = struct {
	sum Int;
}
Total() => init{ sum = Int(0); }

Unit main(console Console) {
	pool ^WorkerPool[Counter, Total, Int] = WorkerPool(Counter, Total(), Unit(this Total, n Int) mut {
		this.sum = this.sum + n;
		return Unit();
	});
	count [Bool|this Counter, Total, [Unit|Int]] mut = Bool(this Counter, state Total, publish [Unit|Int]) mut {
		this.n = this.n + 1;
		publish(this.n);
		return this.n < this.limit;
	}
	pool!start(Counter(3), count);
	pool!start(Counter(4), count);
	total Total = finish(pool);
	console!print("sum " + String(total.sum));
	return Unit();
}
```

```output
sum 16
```

`finish` takes ownership of the pool, so `pool` is declared as a roaming
owner, `^WorkerPool` ([Memory](memory.md#settled-and-roaming-owners)). A pool
that a program never passes to `finish` ends with the scope that holds it,
which waits for the workers and the funnel in the same way.

The state may be a reference type, and may then hold a reference to a
capability. This funnel prints each event as it applies the event:

```zane
package hello;

import std.core$;

type Counter = struct {
	n Int;
	limit Int;
}
Counter(limit Int) => init{ n = Int(0); limit; }

type Log = #struct {
	_console &@capabilities$Console;
	lines Int;
}
Log(console &@capabilities$Console) => init{ _console = console; lines = Int(0); }

Unit write(this Log, n Int) mut {
	out Console(this._console);
	out!print("published " + String(n));
	this.lines = this.lines + 1;
	return Unit();
}

Unit main(console @capabilities$Console) {
	pool ^WorkerPool[Counter, Log, Int] = WorkerPool(Counter, Log(console), Unit(this Log, n Int) mut {
		this!write(n);
		return Unit();
	});
	count [Bool|this Counter, Log, [Unit|Int]] mut = Bool(this Counter, state Log, publish [Unit|Int]) mut {
		this.n = this.n + 1;
		publish(this.n);
		return this.n < this.limit;
	}
	pool!start(Counter(3), count);
	log Log = finish(pool);
	out Console(console);
	out!print(String(log.lines) + " lines");
	return Unit();
}
```

```output
published 1
published 2
published 3
3 lines
```

In this program, `main` declares its parameter with the compiler's type
`@capabilities$Console`, not with `core`'s `Console`. The state may refer to
the compiler's console, which exists as long as the program runs. A `core`
`Console` is an object that wraps the compiler's console. As a parameter of
`main`, the wrapper is a local of `main`, and a pool's state may not refer to a
local.

`pool!start(element, step)`, as in the example, calls the step again as soon
as the step returns `true`. `pool!start(element, sources, step)` adds a worker
whose step runs again only when one of `sources`, a `List[EventSource]`, is
ready or the funnel has changed the state. Between calls, that worker holds
no thread. The
[`std` worker pool page](https://github.com/zane-lang/std/blob/main/docs/core/workers.md)
lists every verb.

## In the spec

- [Concurrency](https://github.com/zane-lang/spec/blob/main/spec/concurrency.md):
  [`spawn`](https://github.com/zane-lang/spec/blob/main/spec/concurrency.md#3-spawn-and-explicit-concurrency),
  [safety rules](https://github.com/zane-lang/spec/blob/main/spec/concurrency.md#4-safety-rules-under-concurrency),
  [worker pools](https://github.com/zane-lang/spec/blob/main/spec/concurrency.md#6-worker-pools)
  and [`finish`](https://github.com/zane-lang/spec/blob/main/spec/concurrency.md#68-finish-ends-a-pool-and-returns-its-state)
- Where the compiler differs: divergence
  [11](https://github.com/zane-lang/compiler/blob/main/docs/spec-divergences.md#11-a-blocking-call-into-c-holds-its-pool-thread)
- The story behind it: [implicit parallelism without async coloring](https://github.com/zane-lang/spec/blob/main/stories/concurrency.md)
