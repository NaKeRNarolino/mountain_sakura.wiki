# THIS IS A WIP FEATURE
# Imports and Exports
~~As of July 18, 2025, MoSa supports importing and exporting functions.~~
~~As of July 25, 2025, exports are temporarily disabled.~~
**As of July 26, 2025, exports have been enabled for both functions and layouts.**

Let's say you have the following hierarchy.

```
test/
    test.mosa
other.mosa
main.mosa
```
In `other.mosa`, we can define a function `hi`, that'll return a string.
The file can also return a value, we'll talk about it later. Now we'll make it return `10`.
```mosa
// other.mosa
// We use `exp` for exporting
exp fn hi() -> str {
    "hi"
}

// We'll return 10 from this file
10
```
Now, we'll make a similar function on `test.mosa` too.
```mosa
// test.mosa
exp fn x() -> num {
    12
}

"hello, world!" // we'll return this string here. Notice that it's not a requirement to return something.
```
We can now import this functions in `main.mosa`.
```mosa
// main.mosa
use other~>hi;
use test:test~>x;

hi(); // this will return "hi"
x(); // this will return 12
```

**Layout exports** are also defined using the `exp` keyword.

## What about the file returns?
The file returns allow you to make `use` statements return stuff.
If we consider the example above
```mosa
let h = use other~>hi;
let f = use test:test~>x;

hi(); // "hi", the functions are still being imported
x(); 12

h; // 10, it outputs the thing that the file returned.
f; // "hello, world!"
```
Yes, this does mean that MoSa **executes** the imported files.
Notice that every file runs **once**, and their output is cached, so if you import file `x` in `y` and `z`, `x` will run only once, and the value it returns is cached, and not recalculated.

# Libraries and raw-path imports
## Libraries
If you define Libraries using `add_lib` on MoSaRunner, you can import things for libraries.

```rust
MoSaRunner::new(...)
...
    .add_lib("libname", "path/to/lib")
...
```

You can now use the lib by using the `@` sign.
```mosa
use @libname:...~>...;
```
It's a good practice to name the entry point of the library `lib.mosa`.

## Raw-path imports
You can also use raw paths to import stuff with the `$` sign.
```mosa
use $"path/to/folder":filename~>...;
```
Continue with [Native Functions](https://github.com/NaKeRNarolino/mountain_sakura/wiki/Native-Functions) and [Mosa Code Style Guidelines](https://github.com/NaKeRNarolino/mountain_sakura/wiki/Mountain-Sakura-Code-Style-Guidelines)