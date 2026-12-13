# Effects and capabilities

This page covers what a call is allowed to change, and how a program reaches the console, the filesystem and other outside state through capabilities, and calls that run while the program is built.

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
So outside the root package, a function's signature alone shows what a call to
it can change, however deep the calls it makes go.

The root package, the package that declares `main`, is the exception: any
function or method in the root package may also write the program's console,
runtime and filesystem, which it reaches through `@program$`, and the foreign
capabilities that the root package's foreign variables provide
([Calling C](../guides/c-interop.md#outside-state-is-a-capability)). That is why
`main`, a function, can print. A parameter stays read-only even in the root
package, as the next example shows.

The compiler enforces these limits. A function that tries to write a parameter
is rejected:

```zane error
// error: is a parameter, which is read-only
package hello;

import core$;

Unit greet(console Console) {
	console!print("hi");
	return Unit();
}

Unit main() {
	console Console(@program$console);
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
Capabilities are never global. The program receives its console, runtime and
filesystem as `@program$console`, `@program$runtime` and
`@program$filesystem`, which only the program's own package (the package with
`main`) can name. All other code gets them only when
they are passed to it.

A component that needs to print keeps a reference to the console, and writes
through it from a `mut` method:

```zane
package hello;

import core$;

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

Unit main() {
	console Console(@program$console);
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
library package is never handed `@program$`, so a library you depend on can
only reach what you pass it.

## The runtime

`Runtime(@program$runtime)` provides the program's command-line arguments and
sets the size of the thread pool:

```zane
package hello;

import core$;

Unit main() {
	console Console(@program$console);
	runtime Runtime(@program$runtime);
	args List[String] = runtime:arguments();
	console!print(String(args:size()) + " arguments");
	in(args) {
		(arg);
		console!print(arg);
	}
	return Unit();
}
```

```output
0 arguments
```

`zane run -- one two` passes `one` and `two` to the program.

## The filesystem

`Filesystem(@program$filesystem)` reads and writes the program's files and
directories. Reading is a call with `:`, and writing, removing and renaming
are `mut` calls with `!`, so a function given a read-only `Filesystem` can
read files but not change them. Every operation that can fail aborts with a
`FileError` ([Errors](errors.md)):

```zane
package hello;

import core$;

Unit main() {
	console Console(@program$console);
	fs Filesystem(@program$filesystem);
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

import core$;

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

Unit main() {
	console Console(@program$console);
	console!print(String(table));
	return Unit();
}
```

```output
102334155
```

A marked call may read capabilities, and inside it each capability stands
for its counterpart on the machine that builds the program: the runtime's
`arguments` gives the values passed with `zane build --build-argument`, and
the filesystem reads the build machine's files. A marked call may never
write a capability, so a `comptime` call that can print or write a file,
even on a path it does not take, is a compile-time error. The compiler may
also run unmarked calls that read and write nothing at compile time on its
own; `comptime` makes it required.

## In the spec

- [Effects](https://github.com/zane-lang/spec/blob/main/spec/effects.md):
  [what each kind of verb may write](https://github.com/zane-lang/spec/blob/main/spec/effects.md#3-what-each-kind-of-verb-may-write),
  [enforcement](https://github.com/zane-lang/spec/blob/main/spec/effects.md#4-effect-enforcement),
  [capability wiring](https://github.com/zane-lang/spec/blob/main/spec/effects.md#6-capability-wiring-and-explicit-state-flow),
  [the program's console and runtime](https://github.com/zane-lang/spec/blob/main/spec/effects.md#66-the-programs-console-and-runtime),
  [the program's filesystem](https://github.com/zane-lang/spec/blob/main/spec/effects.md#67-the-programs-filesystem)
  and [compile-time calls](https://github.com/zane-lang/spec/blob/main/spec/effects.md#56-explicit-compile-time-evaluation)
- [The root package](https://github.com/zane-lang/spec/blob/main/spec/packages.md#6-the-root-package)
- The story behind it: [effects](https://github.com/zane-lang/spec/blob/main/stories/effects.md)
