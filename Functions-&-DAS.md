# Functions

Functions in MoSa are also pretty similar to the Rust ones.

Here we'll write a function to calculate a factorial of a number.


```mosa
// Takes `Num` as arg and returns `Num` as a result
fn f(of: Num) -> Num {
    if of == 1 {
        1
    } else {
        of * f(of - 1)
    }
}

let a = f(5);
a // returns 120
```

# DAS
DAS, or double arrow signature in MoSa is a way of writing and calling one-argument functions. Here we'll make the function above using DAS.

```mosa
// The name of the arg is always `it`
fn f ->> Num -> Num { // It's called DAS for the ->> sign
    if it == 1 {
        1
    } else {
        f(it - 1) * it
    }
}

let a = 5 ->> f; // this is how you call a function using DAS. It's worth mentioning, that currently you can pass using DAS only primary expressions (variables, numbers, strings, etc.)
a // returns 120
```
DAS functions and regular functions are the same for the interpreter, so you can call regular functions with the ->> sign and call DAS functions as regular ones with parentheses.