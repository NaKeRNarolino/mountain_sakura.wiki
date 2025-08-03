In MoSa, variables are declared with the `let` keyword.

```mosa
let a;
// you can also initialize it
let a = 10;
// to define a variable with a type, add the type name after a colon. If not specified, will be automatically set from value. 
let a: num = 10;
```
MoSa is a strictly typed programming language, so if a variable is defined with type X, you won't be able to assign to it a value of type Y later.

### Modifying a variable and the self-assign `:=` operator
To modify a variable, we can use an equal sign.
```mosa
let a = 10;
a = 20;
a // returns 20
```
If you're familiar with other programming languages, you might want to use operators like `+=` or `*=`, but MoSa has no operator of that kind. Instead, MoSa offers the all-in-one `:=` self-assign operator.
```mosa
let a = 10;
:=a * 2; // an important thing is to have the variable name be the token right after the operator, so e.g. :=2 * a won't work
a // returns 20
```
#### `immut let`
MoSa has no constants, hence, to create a variable that cannot be modified you can use `immut let`.
`immut` variables are usually just called immutables.
```mosa
immut let a = 10;
:=a - 2; // error: cannot reassign an immutable variable 
```

#### `typeof` keyword
Using `typeof <Expression>` syntax you can get the type identifier as a string.
```mosa
immut let a = "Hello, world!";
typeof a // returns "str"
```
<br>
Continue with [Repeat Keyword, Code blocks, Iterables and Loops](https://github.com/NaKeRNarolino/mountain_sakura/wiki/Repeat-Keyword,-Code-Blocks,-Iterables-and-Loops)