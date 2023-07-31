# Basic Syntax

Mirrior has a 2D stack based coding syntax. All of the actions - except flow commands and static values (such as strings defined before runtime) - can be handled with functions, but some have special commands that are a single characters.

# Hello World

A simple 'Hello World' program can be accomplished as so:
```python
"Hello World" : ;
```

## Breakdown

Everything in Mirrior is a command, some are just multiple characters long. In this case, `"` opens a string and then `"` closes it. When a string is closed, it gets pushed to the top of the stack. The `:` command pops the top item from the stack and prints it to a screen, followed by a newline. Then the `;` command ends the current 'signal'. Every program must have at least one `;` command in it.

## The Stack

What the heck is the stack??  

The stack (in this context) is a very large list that is first-in last-out. When the program pushes something to the stack, it is added to the top of the stack. And when the program pops from the stack, it will grab the top item off the stack and uses that value.

### Reverse Stack Notation

Reverse Stack Notation or RSN is a way for function that need to grab more than one element of the stack to do so in the correct manner.  

Take for instance, this simple math problem `2 - 1 = 1`. If Mirrior used the normal way of using the stack this script `2 1 -` would not produce 1, it would produce -1. This is because in normal stack it would pop the first item off, then the second, and use those numbers *in that order* causing the math to be evaluated like `1 - 2 = -1`.  

Reverse Stack Notation allows most functions that use more than one argument to pop the first item off, then the second item, then reverses the order of those items. So `2 1 -` would evaluate to 1, allowing for more readable (and concise) programming.

# Types

Mirrior is a **not** type-safe language, meaning that the variables can change their value type whenever. In Mirrior there are two types, `number` and `string`.

## Number

The number type is semi-complex. Numbers can be added in different forms, such as `1`, `-1`, `-1.0`, `1.00`, `1e-1`, `1e100`. However all numbers will evaluate and print out what other languages call `floats`.

## String

Strings are simple, use `"` to open and `"` to close the string.

# User Input

Keeping the theme of slow starting, here is a simple program that takes user input and displays it back to the user:

```python
"Name? " : @in : ;
```

## Breakdown

The `"Name? "` and the `:` are known commands, but the `@` command is a new one.  

## Functions

The `@` command is a way to open a function capture. Any action - except flow based actions - can also be represented as a function. For instance, `@print` is the exact same as `:`. Functions are recorded until it reaches a non alphabet character (plus underscore), then it tries to execute that particular function.

The valid Mirrior functions are shown below:

| Function Name  | Alias| Parameters| Definition |
|----------------|------|-----------|------------|
| `@print`       | `:`  | `string`  | Pops the top item off the stack and  displays it to the user |
| `@out`         |      | `string`  | Displays the top item of the stack to the user with no newline **Does not pop item** |
| `@in`          |      |           | Gets user input, the preforms auto-type conversion to a `string`, `float` or `int` and pushes to stack |
| `@copy`        | `&`  | `string`  | Duplicates the top item in the stack, back to the stack |
| `@add`         | `+`  | `num or string`, `int or string`  | Pops the top 2 items from stack, adds them together using Python's `+`, then pushes the result |
| `@subtract`    | `-`  | `num`, `num`  | Pops the top 2 items from stack, subtracts them using Python's `-`, then pushes the result |
| `@multiply`    | `*`  | `num or string`, `num`  | Pops the top 2 items from stack, multiplies them together using Python's `*`, then pushes the result |
| `@divide`      | `%`  | `num`, `num`  | Pops the top 2 items from stack, divides them using Python's `/`, then pushes the result |
| `@mod`         |      | `num`, `num`  | Pops the top 2 items from stack, modulus them using Python's `%`, then pushes the result |
| `@shiftright`  | `)`  | `num`     | Will shift the top x items of the stack one element to the right (seem more later) |
| `@shiftleft`   | `(`  | `num`     | Will shift the top x items of the stack one element to the left (seem more later) |
| `@length`      |      |           | Will append the length of the stack (not counting the new value) to the stack |
| `@randint`     |      | `num`, `num`  | Pops the top 2 items from stack and generates a random number using the parameters for the upper and lower bounds |
| `@del`         |      | `any`  | Will delete the top element of the list |
| `@str`         | `$`  | `any`  | Will pop the top element of the list, turn it into a string and push it back to the stack |
| `@num`         |      | `any`  | Will pop the top element of the list, turn in into a number and push it back to the stack |