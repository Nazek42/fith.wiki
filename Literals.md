# Literals

Fith currently supports four types of literals: 
 - **integer**
 - **float**
 - **string**
 - **list**

There is also a special fifth kind: **function** literals.
There are also **comments**, but they don't quite count. We'll cover them first.

### Comments

Comments are started by `##` and ended by a new line.

    2 3 ## These words will not be executed
    + . ## Neither will these

### Integers

To push an integer to the stack, simply write its base-10 representation as a word:

    42 ## Pushes 42 to the stack

Support for binary, octal, and hex literals is planned.

### Floats

Floating-point numbers work the same way as integers; write its base-10 representation

    3.2 ## Pushes 3.2 to the stack

You may leave off one side of the decimal point, but not both:

    .1  ## This works
    0.  ## So does this

### Strings

There are two ways to write a string literal. The first is through the `'` word (pronounced "quote").
It tells Fith to interpret the next word it sees as a string.
E.g.:

    ' foo .   ## Prints "foo"
    ' Yay! .  ## Prints "Yay!"

Obviously, this only works for strings without spaces.
For strings with spaces, you can use double quotes (`"`).
E.g.:

    "Hello, world!" .  ## Prints "Hello, world!"

Double-quoted strings have another feature:
They support backslash escapes.
Backslash escapes are for when you want to type a character that might not be feasible to type on your keyboard,
or a character that would otherwise end the string.
Fith supports a standard set of escapes.
Here's the full list:

| Escape | Character | Description                                     |
|--------|-----------|-------------------------------------------------|
| `\a`   | BEL       | ASCII bell - play a short sound in the terminal |
| `\b`   | BS        | Backspace - erase the last character printed    |
| `\f`   | FF        | Form feed - page separator                      |
| `\n`   | NL/LF     | Newline/line feed - move to the next line       |
| `\q`   | "         | Double quote                                    |
| `\r`   | CR        | Carriage return - used before LF on Windows     |
| `\t`   | TAB       | Tab                                             |
| `\v`   | VT        | Vertical tab                                    |

There are also some special escapes which allow you to include *any* character in a string:

| Escape | Description                                                                   |
|--------|-------------------------------------------------------------------------------|
| `\xXX`       | Hex escape - represents the character with hexadecimal ASCII code XX    |
| `\uXXXX`     | Unicode escape - represents the character with Unicode codepoint U+XXXX |
| `\UXXXXXXXX` | Extended Unicode escape - does the same as `\uXXXX` but supports codepoints up to U+XXXXXXXX |

You can also put a backslash before any other character and it will print that character without the backslash.
This works for other backslashes too, so you can type `"\\"` and the string's contents will be a single backslash.

### Lists

Lists are surrounded by `[` and `]`.
These are words in themselves, so they must be separated from their neighbors by spaces.
Here's a simple example of a list literal:

    [ 1 2 3 "hello" ]

This pushes a list containing 1, 2, 3, and the string `hello` to the stack.

Lists are stacks in themselves, so you can do something like this:

    [ 3 1 4 / ]

The resulting list will contain 3 and 0.25.

With this in mind, it's easy to nest lists:

    [ 1 2 3 [ 4 5 6 ] ]

This can be taken as far as you like:

    [ 1 2 [ "foo" [ 7.22 8.63 [ 3.14 1.414 105 ] ] ] 42 ]

### Anonymous Functions

If you come from a Forth or Factor background, you might know these as "quotations."
If you're more familiar with functional programming, they might be better known as "lambdas."
In Fith, they are formally called "anonymous functions,"
but they're referred to colloquially as "lambdas" or "blocks".
What they are are little inline bits of code, to be executed later.
Here's a lambda that squares its argument:

    { 2 pow }

As you can see, lambdas are enclosed in `{` and `}`.
When this function is run,
it pushes 2 onto the stack
and then invokes the `pow` word.
It assumes that a number will be on top of the stack.
For more on the semantics of lambdas, see [[Functions]].