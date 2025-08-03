# Functions

Functions in MoSa are also pretty similar to the Rust ones.

Here we'll write a function to calculate a factorial of a number.

```mosa
// Takes `num` as arg and returns `num` as a result
fn f(of: num) -> num {
    if of == 1 {
        1
    } else {
        of * f(of - 1)
    }
}

let a = f(5);
a // returns 120
```
If the function does not mean to return anything, it's return type should be `null`. Also, MoSa has the "implicit `null`" feature.
```mosa
// returns `null`, even though not explicitly defined
fn f() -> {
    ...
}
```

# Lambdas
Lambdas in MoSa are defined with `::`.
```mosa
// we'll assign a lambda to `x`
immut let x = ::() -> str {
    "hi"
};

x() // "hi"
```

<br>
Continue with [Custom Data Structures](https://github.com/NaKeRNarolino/mountain_sakura/wiki/Custom-Data-Structures)

# ~~DAS~~ (a deprecated feature)
## DAS Was deprecated on Jul 25, 2025.
## MoSa will have a |> operator with similar usage.

DAS, or double arrow signature in MoSa is a way of writing and calling one-argument functions. Here we'll make the function above using DAS.

```mosa
// The name of the arg is always `it`
fn f ->> num -> num { // It's called DAS for the ->> sign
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