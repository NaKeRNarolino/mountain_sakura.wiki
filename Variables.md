In MoSa, variables are declared with the `let` keyword.

```mosa
let a;
// you can also initialize it
let a = 10;
```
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
```mosa
immut let a = 10;
:=a - 2; // error: cannot reassign an immutable variable 
```