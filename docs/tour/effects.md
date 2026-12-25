# Effects and capabilities

This page covers what a call is allowed to change, how a program reaches the console, the filesystem and other outside state through capabilities, and calls that run while the program is built.

## What a call may write

Zane has one effect modifier, `mut`. What a function may write depends on
whether it is a `mut` method, a method without `mut`, or a plain function:

| Kind | Called with | May write |
|---|---|---|
| `mut` method | `subject!name(…)` | its subject, and anything reached through its subject |
| method without `mut` | `subject:name(…)` | nothing its caller can see |
| function | `name(…)` | nothing its caller can see |

Every function may change its own local symbols, but nothing outside them
except through a `mut` method's subject: parameters other than the subject are
read-only, there are no global variables, and a package holds constants only.
So a function's signature alone shows what a call to it can change, however
deep the calls it makes go.

The body of `main` is the exception. `main` is the program's **entry point**,
which the operating system calls, and its body may also write the console and
the other outside state that its parameters hold. That is why `main`, a
function, can print. The functions that a [plugin](../guides/plugins.md)
exports are entry points too, which a host program calls, and follow the same
rule. The exception covers only the body of the entry point itself, and not
the functions that the entry point calls.

The compiler enforces these limits. In a function that is not
an entry point, a write to a parameter is an error:

```zane error
// error: is a parameter, which is read-only
package hello;

import std.core$;

Unit greet(console Console) {
	console!print("hi");
	return Unit();
}

Unit main(console Console) {
	greet(console);
	return Unit();
}
```

A function that writes nothing may still read state outside the program; a
function that reads the program's arguments is one example. The compiler works
out which calls make such reads from each function's body and the calls the
function makes. A call that writes
nothing and reads nothing outside the program has no effect besides its
result, so the compiler is free to run it in parallel or ahead of time.

## Capabilities

Printing, like any interaction with the world outside the program, goes
through a **capability**: an object whose methods reach that outside state.
Capabilities are never global. An entry point, such as `main`, receives them as
its parameters, and all other code gets a capability only when a caller passes
it.

`core` declares a type for each capability of the compiler:

| Type | Gives access to |
|---|---|
| `Console` | the terminal the program prints to |
| `Arguments` | the program's command-line arguments |
| `Clock` | the system's clock, for measuring time |
| `Threads` | the size of the program's thread pool |
| `Filesystem` | files and directories |

`main` declares a parameter for each capability the program needs, in any
order, and the program's start-up code fills the parameters. Every parameter
of `main` must have such a type. Each capability is separate: code that
receives only a `Clock` cannot print.

A component that needs to print keeps a reference to the console, and writes
through it from a `mut` method:

```zane
package hello;

import std.core$;

type Logger = #struct {
	out &Console;
	prefix String;
}
Logger(out &Console, prefix String) => init{ out; prefix; }

Unit log(this Logger, message String) mut {
	this.out!print(this.prefix + message);
	return Unit();
}

Int compute(n Int) => n * n;

Unit main(console Console) {
	logger Logger(console, String("[app] "));
	logger!log("starting");
	result Int = compute(Int(12));
	logger!log("result " + String(result));
	return Unit();
}
```

```output
[app] starting
[app] result 144
```

`compute` is a plain function that was given no console, so it cannot print, and
`logger!log` can print only because the logger was given the console. A
library has no `main`, so a library you depend on can only reach what you pass
it.

### A capability type of your own

`core`'s capability types are ordinary types that wrap the compiler's
capabilities in `@capabilities$`. A parameter of `main` may have any type that
has exactly one **capability constructor**: a constructor without a name whose
parameters are all references to capabilities, and that cannot abort. The
start-up code calls the constructor, so `main` can receive a `Logger` that is
ready to use:

```zane
package hello;

import std.core$;

type Logger = #struct {
	_console &@capabilities$Console;
	_arguments &@capabilities$Arguments;
}
Logger(console &@capabilities$Console, arguments &@capabilities$Arguments) => init{
	_console = console;
	_arguments = arguments;
}

Unit log(this Logger, message String) mut {
	count Int = Arguments(this._arguments):arguments():size();
	out Console(this._console);
	out!print("[" + String(count) + "] " + message);
	return Unit();
}

Unit main(logger Logger, console Console) {
	logger!log("starting");
	console!print("done");
	return Unit();
}
```

```output
[0] starting
done
```

Several parameters may reach the same capability, as `logger` and `console`
both reach the console here.

## Arguments, clock and threads

`arguments:arguments()` returns the program's command-line arguments,
`clock:monotonicNanoseconds()` and `clock:since(start)` measure time, and
`threads!setThreads(n)` sets the size of the thread pool that
[`spawn`](concurrency.md) uses:

```zane
package hello;

import std.core$;

Unit main(console Console, arguments Arguments, clock Clock, threads Threads) {
	threads!setThreads(Int(4)) ?? Unit();
	start Int = clock:monotonicNanoseconds();
	args List[String] = arguments:arguments();
	console!print(String(args:size()) + " arguments");
	in(args) {
		(arg);
		console!print(arg);
	}
	spent Duration = clock:since(start);
	if(spent < Duration.seconds(10)) {
		console!print("done in under ten seconds");
	}
	return Unit();
}
```

```output
0 arguments
done in under ten seconds
```

`zane run -- one two` passes `one` and `two` to the program. `setThreads`
aborts when its argument is below one, so the call needs a handler
([Errors](errors.md)).

## The filesystem

A `Filesystem` reads and writes the program's files and
directories. Reading is a call with `:`, and writing, removing and renaming
are `mut` calls with `!`, so a function given a read-only `Filesystem` can
read files but not change them. Every operation that can fail aborts with a
`FileError` ([Errors](errors.md)):

```zane
package hello;

import std.core$;

Unit main(console Console, fs Filesystem) {
	dir String = String("zane-tour-notes");
	fs!makeDirectory(dir) ? e {
		console!print(dir + ": " + String(e) + "; this example leaves it alone");
		return Unit();
	}
	path String = dir + "/todo.txt";
	fs!write(path, "buy milk\nwrite docs\n") ? e {
		console!print("todo.txt: " + String(e));
		return Unit();
	}
	lines List[String] = fs:readLines(path) ?? List(String);
	in(lines) {
		(line);
		console!print("- " + line);
	}
	fs!remove(path) ? e {
		console!print("todo.txt: " + String(e));
		return Unit();
	}
	text String = fs:read(path) ? e {
		console!print("todo.txt: " + String(e));
		resolve String("");
	}
	fs!removeDirectory(dir) ?? Unit();
	return Unit();
}
```

```output
- buy milk
- write docs
todo.txt: not found
```

A relative path starts at the directory the program was started in. The
example makes a directory of its own there, `zane-tour-notes`, and works only
inside it: `makeDirectory` aborts with `exists` when that name is taken, and
the example then stops without touching anything. The
[`core` filesystem page](https://github.com/zane-lang/std/blob/main/docs/core/filesystem.md)
lists every operation.

## Compile-time calls

A call marked `comptime` runs while the program is built, and its result is
built into the program as a constant. It must be a function or method call
whose result is a value type, and the compiler must be able to compute its
arguments at compile time:

```zane
package hello;

import std.core$;

Int fib(n Int) {
	a Int(0);
	b Int(1);
	loop(n) {
		next Int = a + b;
		a = b;
		b = next;
	}
	return a;
}

table Int = comptime fib(Int(40));

Unit main(console Console) {
	console!print(String(table));
	return Unit();
}
```

```output
102334155
```

A marked call may read capabilities, and inside it each capability stands
for its counterpart on the machine that builds the program: an `Arguments`
gives the values passed with `zane build --build-argument`, a `Clock` reads
the build machine's clock, and a `Filesystem` reads the build machine's
files. A marked call may never
write a capability, so a `comptime` call that can print or write a file,
even on a path it does not take, is a compile-time error. The compiler may
also run unmarked calls that read and write nothing at compile time on its
own; `comptime` makes it required.

An argument of a marked call inside a loop may not depend on a local that is
declared outside that loop and written inside it, because each pass could give
the call another value:

```zane error
// error: is written again inside a block around the call
package hello;

import std.core$;

Int double(n Int) => n * 2;

Unit main(console Console) {
	size Int(0);
	loop(3) {
		size = Int(5);
		console!print(String(comptime double(size)));
	}
	return Unit();
}
```

A local declared inside the block is a new local on each pass, so an argument
may depend on it. When the value takes the whole loop to compute, put the loop
in a function and mark the call to that function, as `fib` does above.

## In the spec

- [Effects](https://github.com/zane-lang/spec/blob/main/spec/effects.md):
  [what each kind of verb may write](https://github.com/zane-lang/spec/blob/main/spec/effects.md#3-what-each-kind-of-verb-may-write),
  [enforcement](https://github.com/zane-lang/spec/blob/main/spec/effects.md#4-effect-enforcement),
  [capability wiring](https://github.com/zane-lang/spec/blob/main/spec/effects.md#6-capability-wiring-and-explicit-state-flow),
  [the compiler's capabilities](https://github.com/zane-lang/spec/blob/main/spec/effects.md#66-the-compilers-capabilities),
  [the program's filesystem](https://github.com/zane-lang/spec/blob/main/spec/effects.md#67-the-programs-filesystem)
  and [compile-time calls](https://github.com/zane-lang/spec/blob/main/spec/effects.md#56-explicit-compile-time-evaluation)
- [The root package](https://github.com/zane-lang/spec/blob/main/spec/packages.md#6-the-root-package)
- The story behind it: [effects](https://github.com/zane-lang/spec/blob/main/stories/effects.md)
