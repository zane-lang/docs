# Wrong output

```zane
package demo;

import std.core$;

Unit main(console Console) {
	console!print("hi");
	return Unit();
}
```

```output
bye
```
