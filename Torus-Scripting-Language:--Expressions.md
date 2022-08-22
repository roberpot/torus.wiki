# Expressions

An expression is a sequence of operators and their operands, that specifies a computation.

Expression evaluation may produce a result (e.g., evaluation of 2 + 2 produces the result 4) and may generate side-effects (e.g. evaluation of sysmessage("Hello world!") prints the string "Hello world!" on client status).

## General

An expression has always a return value. Functions that does not return a value, returns 0.

Order of evaluation of arguments and subexpressions specify the order in which intermediate results are obtained.

## Conversions

A value of a specific type (see [Data Types](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Data-Types)) can be casted to another type, but this not always success.

- f_int(STRING) tries to parse the STRING for an integer. Discards leading whitespaces and take as many characters as possible to form a valid base 10 integer. If can not parse an int, 0 is returned. Examples:
  - f_int("") = 0
  - f_int("    1") = 1
  - f_int("121asfa") = 121
  - f_int("0121" = 121
- f_oct_int(STRING) tries to parse the STRING for an integer. Discards leading whitespaces and take as many characters as possible to form a valid base 8 integer. A valid base 8 integer starts with 0.
- f_hex_int(STRING) tries to parse the STRING for an integer. Discards leading whitespaces and take as many characters as possible to form a valid base 16 integer. A valid base 8 integer starts with 0x.
- f_string(INTEGER) makes a string with an integer in base 10. e.g. f_string(10) = "10".
- f_oct_string(INTEGER) makes a string with an integer in base 8. e.g. f_oct_string(10) = "012".
- f_hex_string(INTEGER) makes a string with an integer in base 16. e.g. f_hex_string(10) = "0xa".
- [ STRING ] makes a vector with a single value (the STRING).
- [ INTEGER ] makes a vector with a single value (the INTEGER).

## Operators

Operator evaluation depends on the type of operands. INTEGER + INTEGER is not equal to STRING + INTEGER. See [Operator full reference](#operator-full-reference).

### Operator precedence

Precedence | Operator | Description | Associativity
:---: | --- | --- | :---: |
1 | a ++ | unary increment | left to right -> |
1 | a -- | unary decrement |  |
2 | - a | unary minus | right to left <- |
3 | ~ a | bitwise not | |
4 | ! a | logical not | |
5 | a * b | multiplication | left to right -> |
5 | a / b | division | |
5 | a % b | remainder | |
6 | a + b | addition | |
6 | a - b | substraction | |
7 | a << b | bitwise left shift | | 
7 | a >> b | bitwise right shift | |
8 | a < b | less than | |
8 | a <= b | less than or equal to | |
8 | a > b | greater than | |
8 | a >= b | greater than or equal to | |
9 | a == b | equal to | |
9 | a != b | not equal to | | 
9 | a === b | strict equal to | | 
9 | a !== b | strict not equal to | | 
10 | a & b | bitwise and | |
11 | a ^ b | bitwise xor | |
12 | a \| b | bitwise or | |
13 | a && b | logical and | |
14 | a \|\| b | logical or | | 
15 | a = b | assignment operator | N/A |
15 | a += b | Compound assignment by sum | N/A |
15 | a -= b | Compound assignment by sub | N/A |
15 | a *= b | Compound assignment by mul | N/A |
15 | a /= b | Compound assignment by div | N/A |
15 | a %= b | Compound assignment by remainder | N/A |
15 | a &= b | Compound assignment by bitwise and | N/A |
15 | a ^= b | Compound assignment by bitwise xor | N/A |
15 | a \|= b | Compound assignment by bitwise or | N/A |

### Operator full reference