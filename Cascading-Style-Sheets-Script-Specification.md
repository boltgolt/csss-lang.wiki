This page defines all aspects of the Cascading Style Sheets Script language, abbreviated to CSSS. CSSS builds upon the CSS syntax with new elements to allow server-side rendering of HTML, complete with styling. 

## Control flow statements

Normally a script is executed from the top to the bottom, however control flow statements can alter the flow of execution of the script. In CSSS, all control flow statements start with an `@` symbol.

The `if`, `elif` and `else` blocks can also be used within elements, see below.

### `if` statement

`if` statements only execute the code contained in their block if the expression within their parentheses evaluates to true. Their syntax is as follows:

```css
@if (expression) {
    /* Some code */
}
```

The expression used has to return a boolean, but can otherwise be anything. For example:

```css
@if (8 > 7) {
    /* Code entered here never gets run */
}
```

In this case, the code within the `if` block is not executed, as `8 > 7` is false.

### `elif` statement

`elif` statement has to be declared directly after an `if` (or other `elif`) statement's code block has closed. Very similar to an `if` statement, it only executes the other code in its block when the expression within its parentheses evaluates to true, but with an added requirement: All previous `if` or `elif` statement's expression must have evaluated to false.

```css
@if (false) {
    /* Code that is never run */
}
@elif (true) {
    /* Code that is run */
}
```
 
### `else` statement

The `else` statement's block of code is run when all the previous `if` (or `elif`) statements did not execute. Therefore it has to be directly below a code block of either one. `else` should be the last statement in a `if`-`elif`-`else` chain and can not be followed by an `elif`.

```css
@if (false) {
    /* Code that is never run */
}
@else {
    /* Code that will run */
}
```

### `while` statement

A `while` statement is the only way in CSSS to loop code. While the expression within its parentheses evaluates to true, the code in the code block will be run over and over again. `while` statements look quite similar to an `if` statement:

```css
@while (true) {
    /* Code that will run forever, as the expression will always be true */
}
```

