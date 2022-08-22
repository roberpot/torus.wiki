# Expressions

An expression is a sequence of operators and their operands, that specifies a computation.

Expression evaluation may produce a result (e.g., evaluation of 2 + 2 produces the result 4) and may generate side-effects (e.g. evaluation of sysmessage("Hello world!") prints the string "Hello world!" on client status).

## General

An expression has always a return value. Functions that does not return a value, returns 0.

Order of evaluation of arguments and subexpressions specify the order in which intermediate results are obtained.

## Conversions

A value of a specific type (see ...) can be casted to another type, but this not always success.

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