# Error fence that compiles

```zane error
// error: nothing
package demo;

import std.core$;

Unit main(console Console) {
	console!print("hi");
	return Unit();
}
```
