This page defines all aspects of the Cascading Style Sheets Script language, abbreviated to CSSS. CSSS builds upon the CSS syntax with new elements to allow server-side rendering of HTML, complete with styling. 

#### Table of contents

* [Control flow statements](#1-control-flow-statements)
    * [`if` statement](#11-if-statement)
    * [`elif` statement](#12-elif-statement)
    * [`else` statement](#13-else-statement)
    * [`while` statement](#14-while-statement)
* [Variables](#2-variables)
	* [Writing/declaring a variable](#21-writingdeclaring-a-variable)
		* [Writing a number, CSS unit or string](#211-writing-a-number-css-unit-or-string)
		* [Writing an array](#212-writing-an-array)
	* [Reading from a variable](#22-reading-from-a-variable)

***


## 1 Control flow statements

Normally a script is executed from the top to the bottom, however control flow statements can alter the flow of execution of the script. In CSSS, all control flow statements start with an `@` symbol.

The `if`, `elif` and `else` blocks can also be used within elements, see below.

### 1.1 `if` statement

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

### 1.2 `elif` statement

`elif` statement has to be declared directly after an `if` (or other `elif`) statement's code block has closed. Very similar to an `if` statement, it only executes the other code in its block when the expression within its parentheses evaluates to true, but with an added requirement: All previous `if` or `elif` statement's expression must have evaluated to false.

```css
@if (false) {
    /* Code that is never run */
}
@elif (true) {
    /* Code that is run */
}
```
 
### 1.3 `else` statement

The `else` statement's block of code is run when all the previous `if` (or `elif`) statements did not execute. Therefore it has to be directly below a code block of either one. `else` should be the last statement in a `if`-`elif`-`else` chain and can not be followed by an `elif`.

```css
@if (false) {
    /* Code that is never run */
}
@else {
    /* Code that will run */
}
```

### 1.4 `while` statement

A `while` statement is the only way in CSSS to loop code. While the expression within its parentheses evaluates to true, the code in the code block will be run over and over again. `while` statements look quite similar to an `if` statement:

```css
@while (true) {
    /* Code that will run forever, as the expression will always be true */
}
```

## 2 Variables

Variables allow the script to store and retrieve information while running. All variable names should start with `--` (2 dashes) followed by alphanumeric characters or dashes, matching `[a-zA-Z0-9-]`. A valid name could be: `--var-name`

### 2.1 Writing/declaring a variable

Variables do not need to be declared in any way before being written to, they are always ready to go. Keep in mind that this isn't true for reading them. All writing statements should be closed with a semicolon.

#### 2.1.1 Writing a number, CSS unit or string

Writing a number or CSS unit can be written directly like a CSS property.

```
--var-name: 1px;
```

Strings need to be contained in either double quotes (`"content"`) or single quotes (`'content'`).

```
--var-name: "string contents";
```

#### 2.1.2 Writing an array

An array can be filled with any values (number, CSS unit or string) of any length. It has a syntax very similar to javascript. The values are separated by commas and the entire array is contained within square brackets (`[]`).

```
--var-name: [1, "string", 10vh];
```

Writing a value to a specific location in the array is also exactly the same as it is in javascript. The array index starts at 0, so accessing the first value will be done as such:

```
--var-name[0]: "new string";
```

To append a value to the end of the array, simply write to the `-1` index of the array.

```
--var-name[-1]: "appended string";
```

### 2.2 Reading from a variable

To read from a variable simply mention its name anywhere you would normally enter a static value:

```
--var-name
```

Reading from an array is also quite simple if you know how to write to an array:

```
--var-name[1]
```