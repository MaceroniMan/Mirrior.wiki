# Flow Control

The time has arrived for Flow Control! This is really how Mirrior differs from other stack-based languages.

## Flow Controllers

To control the flow of the program, use the characters `/`, `\`, `|`, `_`, `}`, `{`, `]`, `[`, `!`, and `;`.

### Reflection

The first four controllers; `/`, `\`, `|`, and `_` are the simplest to understand. They reflect in the direction that it would appear to reflect to. For example, this program will print out `Hello World`:

```c
\           / "Hello World" : \
            |                 \  ;
\           /
```

This is a good time to mention that spaces *do matter in the execution of the program.*  

Another note is that the `|` and `_` act as a blank space when the flow comes at them from the direction perpendicular to the way the mirror is reflecting. For example if the flow is going to the right, then `_` will act as a blank space.

### Merging

The next two flow controllers; `}` and `{` will take the signal coming from any direction and change it to direction right or left respectively.

### Splitting

Next there is the `]` and `[` controllers. These will pause the execution of the main flow and create a new one in the direction the character is facing. Because it create a new flow, that flow MUST end in a `;`(end sig) command before the execution will resume. This program prints out `Hello World` twice: 

```c
    \
    ] "Hello World" : ;
    ] "Hello World" : ;
    ;
```

Again, note the multiple `;` (end sig) commands ending each of the splits.

### Extra

The last few flow commands are easy, `!` and `;`. The `;` command ends the current flow/signal. The `!` command skips the next command, *sometimes*.  

To explain this further, it only skips **ONE** non-space character. What this means is that `! :` will not print, but `! @in` will raise an error. It raises an error because only the `@` is skipped, not the entire function call.

## For Loop Construct

There is no special syntax for `for` loops in Mirrior, but using flow control mechanics there is ways to create them.