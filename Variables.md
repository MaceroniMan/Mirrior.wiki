# Variables

Variables are an important part of any language, and Mirrior is no different.

## Setting

To set variables, use the `<name>=` command. Variables can be any length but can only be alphanumeric (including `_`). When the set command is run it will pop the top item of the stack and set that variable to that value.

Variables are also **not** type-safe, and can change types on the fly.

## Getting

To get variables, use the `<name>?` command. This will copy the value from the variable to the top of the stack.

## Example

Here is an example of a program that uses variables.

```python
5 10 foo= : foo? : ;
```

This program will print out a `5.0` and then it will print out a `10.0`. The `foo` variable will now always contain the value of `10.0` until otherwise changed, no matter how many times it is requested.

## Increment and Decrement

Variables in Mirrior can be incremented and decremented very easily, to increment a variable use `<name>+` and to decrement use `<name>-`.

Note: Only `number` types can be decremented and incremented.

```python
10 i= i- i? : ;
```
This snippet will print `9.0`.
```python
10 i= i+ i? : ;
```
While this snippet will print `11.0`.

