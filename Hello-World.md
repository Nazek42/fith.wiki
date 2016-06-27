# Hello World

"Hello World" is the quintessential program to test a language.
This is Fith's hello world program:

    "Hello, world!" .

There are two words in this program: `"Hello, world!"` and `.`.
Any characters surrounded by double quotes are automatically interpreted as a string.
(See [[Literals]] for more information on string literals.)
When a literal like this is invoked, it is pushed onto the stack.

The `.` word means "print."
The reason it's just a period is because Forth's print word is a period,
and Fith is intended to be a high-level, interpreted version of Forth.
What the `.` word actually does is pop the top value from the stack
and print it, followed by a linefeed to avoid messiness.
If you don't want the linefeed after your string, there's a `\.` word
that does the same thing without adding it.

To define your own words, see [[Functions]].