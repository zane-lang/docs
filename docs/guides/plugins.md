# Plugins

This guide shows how to build a dynamic library from a Zane package, so that a program written in C or another language can load the library and call its functions.

A **plugin package** is a package in `bin/` that declares no `main`.
`zane build` builds the package as a dynamic library: a `.so`, `.dylib` or
`.dll` file. The program that loads the file and calls its functions is the
**host**. Audio programs, editors and Python all load dynamic libraries this
way.

To make an audio plugin in the CLAP format, start from the template of the
[`clap`](https://github.com/zane-lang/clap) library, which implements the
format: `zane new https://github.com/zane-lang/clap gain`. This guide covers
what the language itself provides for a plugin of any kind.

## A first plugin

This plugin is a volume control for an audio program. The file is
`bin/gain/main.zn` of a project that depends on `std`:

```zane fragment
package gain;

import std.core$;

/// A volume control that a host creates, uses and gives back.
type Gain = #struct {
	factor Float;
}
Gain(factor Float) => init{ factor; }

create ^Gain(factor @primitives$F64) => Gain(Float(factor)) export "gain_create";

apply @primitives$F64(this Gain, sample @primitives$F64) {
	louder Float = this.factor * Float(sample);
	return @primitives$F64(louder);
} export "gain_apply";

setFactor @primitives$Unit(this Gain, factor @primitives$F64) mut {
	this.factor = Float(factor);
	return @primitives$Unit();
} export "gain_set_factor";

report @primitives$Unit(this Gain, console Console) {
	console!print("factor " + String(this.factor));
	return @primitives$Unit();
} export "gain_report";

destroy @primitives$Unit(gain ^Gain) {
	return @primitives$Unit();
} export "gain_destroy";
```

Each function that a host can call is an **exported lambda**: a constant that
holds a lambda, followed by `export` and a C name. `create` becomes the C
function `gain_create`, and the host never uses the name `create`. The
declaration ends with `;` after the C name.

`zane build` writes the dynamic library for the system you build on, here
`gain.so` on Linux:

```text
$ zane build
Built out/host/gain.so
```

`zane run` refuses the package, because a plugin has no `main`.

This C host for Linux loads the library, finds each function by its C name, and
calls it:

```c
#include <dlfcn.h>
#include <stdio.h>

int main(void) {
	void *lib = dlopen("out/host/gain.so", RTLD_NOW);
	if (lib == NULL) {
		fprintf(stderr, "%s\n", dlerror());
		return 1;
	}
	void *(*create)(double) = dlsym(lib, "gain_create");
	double (*apply)(const void *, double) = dlsym(lib, "gain_apply");
	void (*set_factor)(void *, double) = dlsym(lib, "gain_set_factor");
	void (*report)(const void *) = dlsym(lib, "gain_report");
	void (*destroy)(void *) = dlsym(lib, "gain_destroy");

	void *gain = create(0.5);
	printf("%g\n", apply(gain, 3.0));
	fflush(stdout);
	set_factor(gain, 2.0);
	report(gain);
	destroy(gain);
	return 0;
}
```

```text
$ cc host.c -ldl -o host
$ ./host
1.5
factor 2
```

## What an exported lambda takes and returns

An exported lambda uses the same types as a C callback does
([Types that cross](c-interop.md#types-that-cross)): scalars such as
`@primitives$F64`, `@primitives$Bool`, strings, lists, and structs that match a
C `struct`. A lambda without a meaningful result returns `@primitives$Unit`,
which is `void` in C. `core`'s `Float` and `Unit` do not cross, so the example
converts with `Float(factor)` and `@primitives$F64(louder)`.

An exported lambda has no abort type, because C has no handler for an abort. A
lambda that calls an abortable function handles the abort itself
([Errors](../tour/errors.md)).

## Objects that the host holds

The host can keep a Zane object of a reference type and pass it back to later
calls. In C the object is a `void *`, and the signature of each lambda
determines whether a call creates, reads, changes or ends the object:

| In the signature | Effect of the call |
|---|---|
| result `^Gain` | the host receives a new object |
| `this Gain` | the call reads the host's object |
| `this Gain mut`, written `mut` after the parameters | the call may change the host's object |
| parameter `^Gain` | the call takes the object back, and destroys it before the call returns |

The host never reads the memory behind the pointer. After the call that takes
the object back, such as `gain_destroy`, the host must not use the pointer. An
object that the host never gives back is never destroyed.

The host may call exported lambdas from several threads at once, with two
limits: only one running call at a time may change a given object, and no other
call may use an object while a call takes it back.

## Capabilities

An exported lambda is an entry point, as `main` is, so it may declare
capability parameters such as `console Console`
([Effects and capabilities](../tour/effects.md#capabilities)). The host does
not pass them: the C function `gain_report` takes only the object, and the
plugin fills in the console.

A host passes no command-line arguments, so a plugin's `Arguments` holds an
empty list.

## Exporting a library

Exported lambdas can also be declared in a library package, so that tests and
several plugins share them. The plugin package then names the library in an
`export` line:

```zane fragment
package gainplugin;

export gain;
```

The dynamic library offers the exported lambdas of the plugin package and of
each library that an `export` line names. An `export` line names a dependency's
shelf by its key, such as `export audio.gain;`, and a
[package with parameters](../tour/packages.md#packages-that-take-parameters)
with its arguments, such as `export bridge[synth$Synth];`.

The same packages also keep the C names that their own C code defines. A host
that looks up a fixed C symbol therefore finds it when a package's C sources
define the symbol ([Calling C](c-interop.md)). In any other build, an exported
lambda is an ordinary Zane constant without a C name.

## In the spec

- [Plugin packages and exports](https://github.com/zane-lang/spec/blob/main/spec/packages.md#8-plugin-packages-and-exports):
  [plugin packages](https://github.com/zane-lang/spec/blob/main/spec/packages.md#81-a-plugin-package-builds-a-dynamic-library),
  [exported lambdas](https://github.com/zane-lang/spec/blob/main/spec/packages.md#82-an-exported-lambda-is-a-c-function),
  [`export` lines](https://github.com/zane-lang/spec/blob/main/spec/packages.md#83-export-lines-select-a-builds-exports)
  and [objects that C holds](https://github.com/zane-lang/spec/blob/main/spec/packages.md#85-c-holds-an-object-in-a-scope-of-its-own)
- [Calls from a host](https://github.com/zane-lang/spec/blob/main/spec/concurrency.md#47-a-host-may-call-exports-at-once)
- The story behind it: [a dynamic library is a package without `main`](https://github.com/zane-lang/spec/blob/main/stories/packages.md#a-dynamic-library-is-a-package-without-main)
