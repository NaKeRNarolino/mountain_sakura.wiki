# Configuring MoSa
First, we'll install the `mountain_sakura` crate using `git`.

Then, in our `main.rs` we'll have this code.

```rust
use mountain_sakura::prelude::*; // This includes most of the stuff you'll use

fn main() {
    MoSaRunner::new("path/to/main.mosa") // replace this with the actual path
        .run().unwrap();
}
```

Running this will run our MoSa file! <br> Continue with [MoSa Basics](https://github.com/NaKeRNarolino/mountain_sakura/wiki/Mountain-Sakura-Basics)