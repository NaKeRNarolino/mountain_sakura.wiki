# The Standard library
To benefit from some features that are not part of the interpreter, you can use the MoSa Standard(std) library.

# Installation
STD is considered an external library, so you, for now, need to install it for every project.

## Mosaic
MoSa has kind of a package manager, called `mosaic`. We do not provide binaries *yet*, but you can already build it.
I'll assume you use Mosaic (you can install it however you want).

Open the terminal in your project root and run
```shell
mosaic download std
```
This well download the library into the `mosaic_libs` folder.

Now, we need to configure it in our Rust entry-point.

## Rust-side configuration

We also need to get the `mosastd` crate from the repo `NaKeRNarolino/mosastd`.

```rust
use mountain_sakura::prelude::*;

fn main() {
    MoSaRunner::new("./src/main.mosa")
        .add_lib("std", "./mosaic_libs/std") // add the library
        .add_bindings(mosastd::bindings()) // this is required, as the STD library heavily relies on native functions.
        .run().unwrap();
}
```

## Usage
Now, we can use it as a regular library.
```mosa
use @std:io~>IO;

IO->printLn("Hello, world!");
```

For docs and contributions to the STD library, look at the aforementioned repo, `mosastd`.