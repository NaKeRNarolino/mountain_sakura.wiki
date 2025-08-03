# If-Else statements
If statements in MoSa are pretty similar to Rust ones. `else` is also available.

```mosa
let a = 10;

if a > 7 { 
    :=a * 2;
} else {
    :=a - 2;
}

a // returns 20
```
MoSa has **no** `if { ... } else if { ... } else { ... }` construction support, although you can achieve the functionality of `else if` using `once` statements.

# Once statements
MoSa has `once` statements. They help to achieve functionality of `match`, `switch` and `else if`(`elif`) from other programming languages. Once statement contains of some amount of if statements, and can also have an else block. If there are *overlapping* statements, the interpreter will stop on the first that works.
If none of the conditions is satisfied, it'll jump to the `else` block.

```mosa
let b = 5;

let a = once {
    if b > 10 {
        1
    }
    if b > 15 {
        2
    }
    if b > 20 {
        3
    }
} else {
    100
};

a // returns 100
```
<br>
Continue with [Functions](https://github.com/NaKeRNarolino/mountain_sakura/wiki/Functions-&-DAS)