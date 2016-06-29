# Math

Fith includes a burgeoning math library.
Right now, it is mainly focused on number theory.
To load the math library, place `*math* load` at the beginning of your program.

<dl>
<dt><code>
factorial ( n -- n! )
</code></dt><dd>
Calculate the factorial of the top of the stack.
Requires a positive integer.
</dd><dt><code>
prime? ( n -- t/f )
</code></dt><dd>
Determine whether or not the top of the stack is prime.
Requires a positive integer.
</dd><dt><code>
gcd ( a b -- gcd )
</code></dt><dd>
Calculate the greatest common divisor of the top two stack elements using Euclid's algorithm.
Requires two positive integers.
</dd><dt><code>
coprime? ( a b -- t/f )
</code></dt><dd>
Determine whether or not the top two stack elements are coprime,
i.e., whether or not their GCD is 1.
Requires two positive integers.
</dd><dt><code>
totient ( n -- tot )
</code></dt><dd>
Calculates
<a href="https://en.wikipedia.org/wiki/Euler%27s_totient_function">
Euler's totient function</a>
for the top of the stack.
Requires a positive integer.
</dd></dl>