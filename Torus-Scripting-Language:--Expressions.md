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

## Bool values

Torus has not bool values. A value is considered true when:

- If value is a STRING, will be considered true when string has length greater to 0.
- If value is an INTEGER, will be considered true when value is not equal to 0.
- If value is a VECTOR, will be considered true when string has size greater to 0.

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

Pre. | Assoc. | Left Op. | Operator | Righ Op. | Result | Example | 
--- | :---: | --- | :---: | --- | --- | --- |
1 | -> | *STRING* | ++ | | Changes case to upper case. | "abc"++ = "ABC" |
1 | -> | *INTEGER* | ++ | | Increment integer by 1. | 2++ = 3 |
1 | -> | *VECTOR* | ++ | | INVALID | N/A |
1 | -> | *STRING* | -- | | Changes case to lower case. | "ABC"-- = "abc" |
1 | -> | *INTEGER* | -- | | Decrement integer by 1. | 3-- = 2 |
1 | -> | *VECTOR* | -- | | INVALID | N/A |
2 | <- | | - | *STRING* | Reverses the string. | -"abc" = "cba" |
2 | <- | | - | *INTEGER* | Inverse the integer. | - - 5 = 5 |
2 | <- | | - | *VECTOR* | Reverses the vector. | -["a", "b", "c"] = ["c", "b", "a"] |
3 | <- | | ~ | *STRING* | Invert case of the string. | ~"AbC" = "aBc" |
3 | <- | | ~ | *INTEGER* | Bitwise not of the integer. | ~ 0xFFFFFFFFFFFFFFF0 = 0x000000000000000F |
3 | <- | | ~ | *VECTOR* | INVALID | N/A |
4 | <- | | ! | *STRING* | Returns the length of the string. | !"abc" = 3 |
4 | <- | | ! | *INTEGER* | 0 if integer is not equal to 0, 1 if is equal to 0. | !4 = 0 |
4 | <- | | ! | *VECTOR* | Returns the length of the vector | !["a", "b", "c"] = 3 |
5 | -> | *STRING* | * | *STRING* | INVALID | N/A |
5 | -> | *STRING* | * | *INTEGER* | Repeats the string N times. | "abc" * 3 = "abcabcabc" |
5 | -> | *STRING* | * | *VECTOR* | INVALID | N/A |
5 | -> | *INTEGER* | * | *STRING* | Repeats the string N times. | 3 * "abc" = "abcabcabc" |
5 | -> | *INTEGER* | * | *INTEGER* | Normal INTEGER multiplication. | 2 * 3 = 6 |
5 | -> | *INTEGER* | * | *VECTOR* | Repeats the VECTOR N times. | 2 * ["a", "b"] = ["a", "b", "a", "b"] |
5 | -> | *VECTOR* | * | *STRING* | INVALID | N/A |
5 | -> | *VECTOR* | * | *INTEGER* | Repeats the VECTOR N times. | ["a", "b"] * 2 = ["a", "b", "a", "b"] |
5 | -> | *VECTOR* | * | *VECTOR* | INVALID | N/A |
5 | -> | *STRING* | / | *STRING* | Split the string using the second one as separator. | "Hello world" / " " = ["Hello", "world"] |
5 | -> | *STRING* | / | *INTEGER* | Split the string into N segments. | "abcd" / 2 = ["ab", "cd"] |
5 | -> | *STRING* | / | *VECTOR* | INVALID | N/A |
5 | -> | *INTEGER* | / | *STRING* | INVALID | N/A |
5 | -> | *INTEGER* | / | *INTEGER* | Normal INTEGER division. | 4 / 2 = 2 |
5 | -> | *INTEGER* | / | *VECTOR* | INVALID | N/A |
5 | -> | *VECTOR* | / | *STRING* | INVALID | N/A |
5 | -> | *VECTOR* | / | *INTEGER* | INVALID | N/A |
5 | -> | *VECTOR* | / | *VECTOR* | INVALID | N/A |
5 | -> | *STRING* | % | *STRING* | INVALID | N/A |
5 | -> | *STRING* | % | *INTEGER* | Returns the N last elements of the string. | "abcd" % 2 = "cd" |
5 | -> | *STRING* | % | *VECTOR* | INVALID | N/A |
5 | -> | *INTEGER* | % | *STRING* | Returns the N first elements of the string. | 2 % "abcd" = "ab" |
5 | -> | *INTEGER* | % | *INTEGER* | Normal integer MODULUS. | 5 % 2 = 1 |
5 | -> | *INTEGER* | % | *VECTOR* | Returns the N first elements of the vector. | 2 % ["a", "b", "c"] = ["a", "b"] |
5 | -> | *VECTOR* | % | *STRING* | INVALID | N/A |
5 | -> | *VECTOR* | % | *INTEGER* | Returns the N last elements of the vector. | ["a", "b", "c"] % 2 = ["b", "c"] |
5 | -> | *VECTOR* | % | *VECTOR* | INVALID | N/A |
6 | -> | *STRING* | + | *STRING* | Append the second STRING to the first one. | "a" + "b" = "ab"
6 | -> | *STRING* | + | *INTEGER* | Transform the INTEGER into a STRING (base 10) and append it to the STRING. | "a" + 2 = "a2" |
6 | -> | *STRING* | + | *VECTOR* | Prepend the STRING into the VECTOR. | "a" + [1, "b"] = ["a", 1, "b"] |
6 | -> | *INTEGER* | + | *STRING* | Transform the INTEGER into a STRING (base 10) and is prepended to the STRING. | 2 + "a" = "2a" |
6 | -> | *INTEGER* | + | *INTEGER* | Normal INTEGER sum | 1 + 2 = 3 |
6 | -> | *INTEGER* | + | *VECTOR* | Prepend the INTEGER to the VECTOR. | 1 + [2, "a"] = [1, 2, "a"] |
6 | -> | *VECTOR* | + | *STRING* | Append the STRING to the VECTOR. | [1, "a"] + "b" = [1, "a", "b"] |
6 | -> | *VECTOR* | + | *INTEGER* | Append the INTEGER to the VECTOR. | [1, "a"] + 2 = [1, "a", 2] |
6 | -> | *VECTOR* | + | *VECTOR* | Append the second VECTOR at the end of the first one. | [1, "a"] + [2, "b"] = [1, "a", 2, "b"] |
6 | -> | *STRING* | - | *STRING* | Remove the second STRING appearances from the first one. | "babacaba" - "ba" = "ca" |
6 | -> | *STRING* | - | *INTEGER* | Removes the last N characters from the STRING. | "abcd" - 2 = "ab" |
6 | -> | *STRING* | - | *VECTOR* | Removes the appareances of the VECTOR items from the STRING. | "babacaba" - ["b", "a"] = "c" |
6 | -> | *INTEGER* | - | *STRING* | Removes the first N characters from the STRING. | 1 - "abcd" = "bcd" |
6 | -> | *INTEGER* | - | *INTEGER* | Normal INTEGER substraction. | 3 - 2 = 1 |
6 | -> | *INTEGER* | - | *VECTOR* | Removes the first N entries of the VECTOR. | 2 - ["a", "b", "c", "d"] = ["c", "d"] |
6 | -> | *VECTOR* | - | *STRING* | INVALID | N/A |
6 | -> | *VECTOR* | - | *INTEGER* | Removes the last N entries from the VECTOR. | ["a", "b", "c", "d"] - 2 = ["a", "b"] |
6 | -> | *VECTOR* | - | *VECTOR* | Remove the entries of the second VECTOR from the first one. | ["a", "b", "c", "d"] - ["a", "b"] = ["c", "d"] |
7 | -> | *STRING* | << | *STRING* | INVALID | N/A |
7 | -> | *STRING* | << | *INTEGER* | Shift left the string characters N times. | "abc" << 2 = "cab" |
7 | -> | *STRING* | << | *VECTOR* | INVALID | N/A |
7 | -> | *INTEGER* | << | *STRING* | INVALID | N/A |
7 | -> | *INTEGER* | << | *INTEGER* | Bitwise shift left the A integer B times. | 1 << 3 = 8 |
7 | -> | *INTEGER* | << | *VECTOR* | INVALID | N/A |
7 | -> | *VECTOR* | << | *STRING* | INVALID | N/A |
7 | -> | *VECTOR* | << | *INTEGER* | Shift left the vector elements N times. | ["a", "b", "c"] << 2 = ["c", "a", "b"]
7 | -> | *VECTOR* | << | *VECTOR* | INVALID | N/A |
7 | -> | *STRING* | >> | *STRING* | INVALID | N/A |
7 | -> | *STRING* | >> | *INTEGER* | Shift right the string characters N times. | "abc" >> 2 = "bca" |
7 | -> | *STRING* | >> | *VECTOR* | INVALID | N/A |
7 | -> | *INTEGER* | >> | *STRING* | INVALID | N/A |
7 | -> | *INTEGER* | >> | *INTEGER* | Bitwise shift right the A integer B times. | 8 >> 3 = 1 |
7 | -> | *INTEGER* | >> | *VECTOR* | INVALID | N/A |
7 | -> | *VECTOR* | >> | *STRING* | INVALID | N/A |
7 | -> | *VECTOR* | >> | *INTEGER* | Shift right the vector elements N times. | ["a", "b", "c"] >> 2 = ["b", "c", "a"]
7 | -> | *VECTOR* | >> | *VECTOR* | INVALID | N/A |
8 | -> | *STRING* | < | *STRING* | Returns 1 if A is lexicographically lesser than B.  | "a" < "b" = 1 |
8 | -> | *STRING* | < | *INTEGER* | Returns 1 if A is lexicographically lesser than B transformed to string.  | "1" < 2 = 1 |
8 | -> | *STRING* | < | *VECTOR* | INVALID | N/A |
8 | -> | *INTEGER* | < | *STRING* | Returns 1 if A transformed to string is lexicographically lesser than B.  | 1 < "2" = 1 |
8 | -> | *INTEGER* | < | *INTEGER* | Returns 1 if A is lesser than B. | 3 < 4 = 1 |
8 | -> | *INTEGER* | < | *VECTOR* | INVALID | N/A |
8 | -> | *VECTOR* | < | *STRING* | INVALID | N/A |
8 | -> | *VECTOR* | < | *INTEGER* | INVALID | N/A |
8 | -> | *VECTOR* | < | *VECTOR* | INVALID | N/A |
8 | -> | *STRING* | <= | *STRING* | Returns 1 if A is lexicographically lesser than or equal to B.  | "a" <= "a" = 1 |
8 | -> | *STRING* | <= | *INTEGER* | Returns 1 if A is lexicographically lesser than or equal to B transformed to string.  | "1" <= 1 = 1 |
8 | -> | *STRING* | <= | *VECTOR* | INVALID | N/A |
8 | -> | *INTEGER* | <= | *STRING* | Returns 1 if A transformed to string is lexicographically lesser than or equal to B.  | 1 <= "1" = 1 |
8 | -> | *INTEGER* | <= | *INTEGER* | Returns 1 if A is lesser than or equal to B. | 3 <= 3 = 1 |
8 | -> | *INTEGER* | <= | *VECTOR* | INVALID | N/A |
8 | -> | *VECTOR* | <= | *STRING* | INVALID | N/A |
8 | -> | *VECTOR* | <= | *INTEGER* | INVALID | N/A |
8 | -> | *VECTOR* | <= | *VECTOR* | INVALID | N/A |
8 | -> | *STRING* | > | *STRING* | Returns 1 if A is lexicographically greater than B.  | "a" > "b" = 0 |
8 | -> | *STRING* | > | *INTEGER* | Returns 1 if A is lexicographically greater than B transformed to string.  | "3" > 2 = 1 |
8 | -> | *STRING* | > | *VECTOR* | INVALID | N/A |
8 | -> | *INTEGER* | > | Returns 1 if A transformed to string is lexicographically greater than B.  | 3 > "2" = 1 |
8 | -> | *INTEGER* | > | *INTEGER* | Returns 1 if A is greater than B. | 3 > 4 = 0 |
8 | -> | *INTEGER* | > | *VECTOR* | INVALID | N/A |
8 | -> | *VECTOR* | > | *STRING* | INVALID | N/A |
8 | -> | *VECTOR* | > | *INTEGER* | INVALID | N/A |
8 | -> | *VECTOR* | > | *VECTOR* | INVALID | N/A |
8 | -> | *STRING* | >= | *STRING* | Returns 1 if A is lexicographically greater than or equal to B.  | "a" >= "a" = 1 |
8 | -> | *STRING* | >= | *INTEGER* | Returns 1 if A is lexicographically greater than or equal to B transformed to string.  | "3" >= 3 = 1 |
8 | -> | *STRING* | >= | *VECTOR* | INVALID | N/A |
8 | -> | *INTEGER* | >= | *STRING* | Returns 1 if A transformed to string is lexicographically greater than or equal to B.  | 3 >= "3" = 1 |
8 | -> | *INTEGER* | >= | *INTEGER* | Returns 1 if A is greater than or equal to B. | 3 >= 3 = 1 |
8 | -> | *INTEGER* | >= | *VECTOR* | INVALID | N/A |
8 | -> | *VECTOR* | >= | *STRING* | INVALID | N/A |
8 | -> | *VECTOR* | >= | *INTEGER* | INVALID | N/A |
8 | -> | *VECTOR* | >= | *VECTOR* | INVALID | N/A |
9 | -> | *STRING* | == | *STRING* | Returns 1 if A is lexicographically equal to B. | "abc" == "abc" = 1 |
9 | -> | *STRING* | == | *INTEGER* | Returns 1 if A is lexicographically equal to B transformed to string. | "1" == 1 = 1 |
9 | -> | *STRING* | == | *VECTOR* | INVALID | N/A |
9 | -> | *INTEGER* | == | *STRING* | Returns 1 if A transformed to string is lexicographically equal to B. | 1 == "1" = 1 |
9 | -> | *INTEGER* | == | *INTEGER* | Returns 1 if A is equal to B. | 1 == 1 = 1 |
9 | -> | *INTEGER* | == | *VECTOR* | INVALID | N/A |
9 | -> | *VECTOR* | == | *STRING* | INVALID | N/A |
9 | -> | *VECTOR* | == | *INTEGER* | INVALID | N/A |
9 | -> | *VECTOR* | == | *VECTOR* | Returns 1 if vector has the same length and elements are equal using "==" operator. | ["a", "b", "c"] == ["a", "b", "c"] = 1 |
9 | -> | *STRING* | != | *STRING* | Returns 1 if A is lexicographically not equal to B. | "abc" != "abc" = 0 |
9 | -> | *STRING* | != | *INTEGER* | Returns 1 if A is lexicographically not equal to B transformed to string. | "1" != 1 = 0 |
9 | -> | *STRING* | != | *VECTOR* | INVALID | N/A |
9 | -> | *INTEGER* | != | *STRING* | Returns 1 if A transformed to string is lexicographically not equal to B. | 1 != "1" = 0 |
9 | -> | *INTEGER* | != | *INTEGER* | Returns 1 if A is not equal to B. | 1 != 1 = 0 |
9 | -> | *INTEGER* | != | *VECTOR* | INVALID | N/A |
9 | -> | *VECTOR* | != | *STRING* | INVALID | N/A |
9 | -> | *VECTOR* | != | *INTEGER* | INVALID | N/A |
9 | -> | *VECTOR* | != | Returns 1 if vector has not the same length or at least one element is not equal using "==" operator. | ["a", "b", "c"] != ["a", "b", "c"] = 0 |
9 | -> | *STRING* | === | *STRING* | Returns 1 if A is lexicographically equal to B. | "abc" === "abc" = 1 |
9 | -> | *STRING* | === | *INTEGER* | Always 0. | "abc" === 1 = 0 |
9 | -> | *STRING* | === | *VECTOR* | Always 0. | "abc" === ["a", "b", "c"] = 0 |
9 | -> | *INTEGER* | === | *STRING* | Always 0. | 1 === "abc" = 0 |
9 | -> | *INTEGER* | === | *INTEGER* | Returns 1 if A is equal to B. | 1 === 1 = 1 |
9 | -> | *INTEGER* | === | *VECTOR* | Always 0. | 1 === ["a", "b", "c"] = 0 |
9 | -> | *VECTOR* | === | *STRING* | Always 0. | ["a", "b", "c"] === "abc" = 0 |
9 | -> | *VECTOR* | === | *INTEGER* | Always 0. | ["a", "b", "c"] === 1 = 0 |
9 | -> | *VECTOR* | === | *VECTOR* | Returns 1 if vector has the same length and elements are equal using "==" operator. | ["a", "b", "c"] === ["a", "b", "c"] = 1 |
9 | -> | *STRING* | !== | *STRING* | Returns 1 if A is lexicographically not equal to B. | "abc" !== "abc" = 0 |
9 | -> | *STRING* | !== | *INTEGER* | Always 1. | "abc" !== 1 = 1 |
9 | -> | *STRING* | !== | *VECTOR* | Always 1. | "abc" !== ["a", "b", "c"] = 1 |
9 | -> | *INTEGER* | !== | *STRING* | Always 1. | 1 !== "abc" = 1 |
9 | -> | *INTEGER* | !== | *INTEGER* | Returns 1 if A is not equal to B. | 1 !== 1 = 0 |
9 | -> | *INTEGER* | !== | *VECTOR* | Always 1. | 1 !== ["a", "b", "c"] = 1 |
9 | -> | *VECTOR* | !== | *STRING* | Always 1. | ["a", "b", "c"] !== "abc" = 1 |
9 | -> | *VECTOR* | !== | *INTEGER* | Always 1. | ["a", "b", "c"] !== 1 = 1 |
9 | -> | *VECTOR* | !== | *VECTOR* | Returns 1 if vector has not the same length or at least one element is not equal using "===" operator. | ["a", "b", "c"] !== ["a", "b", "c"] = 0 |
10 | -> | *STRING* | & | *STRING* | INVALID | N/A |
10 | -> | *STRING* | & | *INTEGER* | INVALID | N/A |
10 | -> | *STRING* | & | *VECTOR* | INVALID | N/A |
10 | -> | *INTEGER* | & | *STRING* | INVALID | N/A |
10 | -> | *INTEGER* | & | *INTEGER* | Bitwise AND between A and B. | 1 & 3 = 1 |
10 | -> | *INTEGER* | & | *VECTOR* | INVALID | N/A |
10 | -> | *VECTOR* | & | *STRING* | INVALID | N/A |
10 | -> | *VECTOR* | & | *INTEGER* | INVALID | N/A |
10 | -> | *VECTOR* | & | *VECTOR* | INVALID | N/A |
11 | -> | *STRING* | ^ | *STRING* | INVALID | N/A |
11 | -> | *STRING* | ^ | *INTEGER* | INVALID | N/A |
11 | -> | *STRING* | ^ | *VECTOR* | INVALID | N/A |
11 | -> | *INTEGER* | ^ | *STRING* | INVALID | N/A |
11 | -> | *INTEGER* | ^ | *INTEGER* | Bitwise XOR between A and B. | 1 ^ 3 = 0 |
11 | -> | *INTEGER* | ^ | *VECTOR* | INVALID | N/A |
11 | -> | *VECTOR* | ^ | *STRING* | INVALID | N/A |
11 | -> | *VECTOR* | ^ | *INTEGER* | INVALID | N/A |
11 | -> | *VECTOR* | ^ | *VECTOR* | INVALID | N/A |
12 | -> | *STRING* | \| | *STRING* | INVALID | N/A |
12 | -> | *STRING* | \| | *INTEGER* | INVALID | N/A |
12 | -> | *STRING* | \| | *VECTOR* | INVALID | N/A |
12 | -> | *INTEGER* | \| | *STRING* | INVALID | N/A |
12 | -> | *INTEGER* | \| | *INTEGER* | Bitwise OR between A and B. | 1 \| 3 = 4 |
12 | -> | *INTEGER* | \| | *VECTOR* | INVALID | N/A |
12 | -> | *VECTOR* | \| | *STRING* | INVALID | N/A |
12 | -> | *VECTOR* | \| | *INTEGER* | INVALID | N/A |
12 | -> | *VECTOR* | \| | *VECTOR* | INVALID | N/A |
13 | -> | *STRING* | && | *STRING* | 1 if A and B have length greater than 0. | "hello" && "world" = 1 |
13 | -> | *STRING* | && | *INTEGER* | 1 if A has length greater than 0 and B is not equal to 0. | "abc" && 24 = 1 |
13 | -> | *STRING* | && | *VECTOR* | 1 if A has length greater than 0 and B has size greater than 0. | "abc" && [1, 2, 3] = 1 |
13 | -> | *INTEGER* | && | *STRING* | 1 if A is not equal to 0 and B has length greater than 0. | 24 && "abc" = 1 |
13 | -> | *INTEGER* | && | *INTEGER* | 1 if A and B are not equal to 0. | 2 && 3 = 1 |
13 | -> | *INTEGER* | && | *VECTOR* | 1 if A is not equal to 0 and B has size greater than 0. | 24 && [1, 2, 3] = 1 |
13 | -> | *VECTOR* | && | *STRING* | 1 if A has size is greater than 0 and B has length greater than 0. | [1, 2, 3] && "abc" = 1 |
13 | -> | *VECTOR* | && | *INTEGER* | 1 if A has size is greater than 0 and B is not equal to 0 | [1, 2, 3] && 24 = 1 |
13 | -> | *VECTOR* | && | *VECTOR* | 1 if A and B have size greater than 0. | [1, 2, 3] && [1, 2, 3] = 1 |
14 | -> | *STRING* | \|\| | *STRING* | 1 if A or B have length greater than 0. | "hello" \|\| "" = 1 |
14 | -> | *STRING* | \|\| | *INTEGER* | 1 if A has length greater than 0 or B is not equal to 0. | "abc" \|\| 0 = 1 |
14 | -> | *STRING* | \|\| | *VECTOR* | 1 if A has length greater than 0 and B has size greater than 0. | "abc" \|\| [] = 1 |
14 | -> | *INTEGER* | \|\| | *STRING* | 1 if A is not equal to 0 or B has length greater than 0. | 24 \|\| "" = 1 |
14 | -> | *INTEGER* | \|\| | *INTEGER* | 1 if A or B are not equal to 0. | 2 \|\| 0 = 1 |
14 | -> | *INTEGER* | \|\| | *VECTOR* |  1 if A is not equal to 0 or B has size greater than 0. | 24 \|\| [] = 1 |
14 | -> | *VECTOR* | \|\| | *STRING* | 1 if A has size is greater than 0 or B has length greater than 0. | [1, 2, 3] \|\| "" = 1 |
14 | -> | *VECTOR* | \|\| | *INTEGER* | 1 if A has size is greater than 0 or B is not equal to 0 | [1, 2, 3] \|\| 0 = 1 |
14 | -> | *VECTOR* | \|\| | *VECTOR* | 1 if A or B have size greater than 0. | [1, 2, 3] \|\| [] = 1 |
15 | N/A | *STRING* | = | *STRING* | Assigns B to A. | N/A |
15 | N/A | *STRING* | = | *INTEGER* | Assigns B to A. | N/A |
15 | N/A | *STRING* | = | *VECTOR* | Assigns B to A. | N/A |
15 | N/A | *INTEGER* | = | *STRING* | Assigns B to A. | N/A |
15 | N/A | *INTEGER* | = | *INTEGER* | Assigns B to A. | N/A |
15 | N/A | *INTEGER* | = | *VECTOR* | Assigns B to A. | N/A |
15 | N/A | *VECTOR* | = | *STRING* | Assigns B to A. | N/A |
15 | N/A | *VECTOR* | = | *INTEGER* | Assigns B to A. | N/A |
15 | N/A | *VECTOR* | = | *VECTOR* | Assigns B to A. | N/A |
15 | N/A | *STRING* | += | *STRING* | Append the second STRING to the first one and stores it in A. | N/A |
15 | N/A | *STRING* | += | *INTEGER* | Transform the INTEGER into a STRING (base 10) and append it to the STRING, storing it in A. | N/A |
15 | N/A | *STRING* | += | *VECTOR* | Prepend the STRING into the VECTOR and stores it in A. | N/A |
15 | N/A | *INTEGER* | += | *STRING* | Transform the INTEGER into a STRING (base 10) and is prepended to the STRING storing it in A. | N/A |
15 | N/A | *INTEGER* | += | *INTEGER* | Normal INTEGER sum and stores it in A. | N/A |
15 | N/A | *INTEGER* | += | *VECTOR* | Prepend the INTEGER to the VECTOR and stores it in A. | N/A |
15 | N/A | *VECTOR* | += | *STRING* | Append the STRING to the VECTOR and stores it in A. | N/A |
15 | N/A | *VECTOR* | += | *INTEGER* | Append the INTEGER to the VECTOR and stores it in A. | N/A |
15 | N/A | *VECTOR* | += | *VECTOR* | Append the second VECTOR at the end of the first one and stores it in A. | N/A |
15 | N/A | *STRING* | -= | *STRING* | Remove the second STRING appearances from the first one and stores it in A. | N/A |
15 | N/A | *STRING* | -= | *INTEGER* | Removes the last N characters from the STRING and stores it in A. | N/A |
15 | N/A | *STRING* | -= | *VECTOR* | Removes the appareances of the VECTOR items from the STRING and stores it in A. | N/A |
15 | N/A | *INTEGER* | -= | *STRING* | Removes the first N characters from the STRING and stores it in A. | N/A |
15 | N/A | *INTEGER* | -= | *INTEGER* | Normal INTEGER substraction and stores it in A. | N/A |
15 | N/A | *INTEGER* | -= | *VECTOR* | Removes the first N entries of the VECTOR and stores it in A. | N/A |
15 | N/A | *VECTOR* | -= | *STRING* | INVALID | N/A |
15 | N/A | *VECTOR* | -= | *INTEGER* | Removes the last N entries from the VECTOR and stores it in A. | N/A |
15 | N/A | *VECTOR* | -= | *VECTOR* | Remove the entries of the second VECTOR from the first one and stores it in A. | N/A |
15 | N/A | *STRING* | *= | *STRING* | INVALID | N/A |
15 | N/A | *STRING* | *= | *INTEGER* | Repeats the string N times and stores it in A. | N/A |
15 | N/A | *STRING* | *= | *VECTOR* | INVALID | N/A |
15 | N/A | *INTEGER* | *= | *STRING* | Repeats the string N times and stores it in A. | N/A |
15 | N/A | *INTEGER* | *= | *INTEGER* | Normal INTEGER multiplication and stores it in A. | N/A |
15 | N/A | *INTEGER* | *= | *VECTOR* | Repeats the VECTOR N times and stores it in A. | N/A |
15 | N/A | *VECTOR* | *= | *STRING* | INVALID | N/A |
15 | N/A | *VECTOR* | *= | *INTEGER* | Repeats the VECTOR N times and stores it in A. | N/A |
15 | N/A | *VECTOR* | *= | *VECTOR* | INVALID | N/A |
15 | N/A | *STRING* | /= | *STRING* | Split the string using the second one as separator and stores it in A. | N/A |
15 | N/A | *STRING* | /= | *INTEGER* | Split the string into N segments and stores it in A. | N/A |
15 | N/A | *STRING* | /= | *VECTOR* | INVALID | N/A |
15 | N/A | *INTEGER* | /= | *STRING* | INVALID | N/A |
15 | N/A | *INTEGER* | /= | *INTEGER* | Normal INTEGER division and stores it in A. | N/A |
15 | N/A | *INTEGER* | /= | *VECTOR* | INVALID | N/A |
15 | N/A | *VECTOR* | /= | *STRING* | INVALID | N/A |
15 | N/A | *VECTOR* | /= | *INTEGER* | INVALID | N/A |
15 | N/A | *VECTOR* | /= | *VECTOR* | INVALID | N/A |
15 | N/A | *STRING* | %= | *STRING* | INVALID | N/A |
15 | N/A | *STRING* | %= | *INTEGER* | Returns the N last elements of the string and stores it in A. | N/A |
15 | N/A | *STRING* | %= | *VECTOR* | INVALID | N/A |
15 | N/A | *INTEGER* | %= | *STRING* | Returns the N first elements of the string and stores it in A. | N/A |
15 | N/A | *INTEGER* | %= | *INTEGER* | Normal integer MODULUS and stores it in A. | N/A |
15 | N/A | *INTEGER* | %= | *VECTOR* | Returns the N first elements of the vector and stores it in A. | N/A |
15 | N/A | *VECTOR* | %= | *STRING* | INVALID | N/A |
15 | N/A | *VECTOR* | %= | *INTEGER* | Returns the N last elements of the vector and stores it in A. | N/A |
15 | N/A | *VECTOR* | %= | *VECTOR* | INVALID | N/A |
15 | N/A | *STRING* | &= | *STRING* | INVALID | N/A |
15 | N/A | *STRING* | &= | *INTEGER* | INVALID | N/A |
15 | N/A | *STRING* | &= | *VECTOR* | INVALID | N/A |
15 | N/A | *INTEGER* | &= | *STRING* | INVALID | N/A |
15 | N/A | *INTEGER* | &= | *INTEGER* | Bitwise AND between A and B and stores it in A. | N/A |
15 | N/A | *INTEGER* | &= | *VECTOR* | INVALID | N/A |
15 | N/A | *VECTOR* | &= | *STRING* | INVALID | N/A |
15 | N/A | *VECTOR* | &= | *INTEGER* | INVALID | N/A |
15 | N/A | *VECTOR* | &= | *VECTOR* | INVALID | N/A |
15 | N/A | *STRING* | ^= | *STRING* | INVALID | N/A |
15 | N/A | *STRING* | ^= | *INTEGER* | INVALID | N/A |
15 | N/A | *STRING* | ^= | *VECTOR* | INVALID | N/A |
15 | N/A | *INTEGER* | ^= | *STRING* | INVALID | N/A |
15 | N/A | *INTEGER* | ^= | *INTEGER* | Bitwise XOR between A and B and stores it in A. | N/A |
15 | N/A | *INTEGER* | ^= | *VECTOR* | INVALID | N/A |
15 | N/A | *VECTOR* | ^= | *STRING* | INVALID | N/A |
15 | N/A | *VECTOR* | ^= | *INTEGER* | INVALID | N/A |
15 | N/A | *VECTOR* | ^= | *VECTOR* | INVALID | N/A |
15 | N/A | *STRING* | \|= | *STRING* | INVALID | N/A |
15 | N/A | *STRING* | \|= | *INTEGER* | INVALID | N/A |
15 | N/A | *STRING* | \|= | *VECTOR* | INVALID | N/A |
15 | N/A | *INTEGER* | \|= | *STRING* | INVALID | N/A |
15 | N/A | *INTEGER* | \|= | *INTEGER* | Bitwise OR between A and B and stores it in A. | N/A |
15 | N/A | *INTEGER* | \|= | *VECTOR* | INVALID | N/A |
15 | N/A | *VECTOR* | \|= | *STRING* | INVALID | N/A |
15 | N/A | *VECTOR* | \|= | *INTEGER* | INVALID | N/A |
15 | N/A | *VECTOR* | \|= | *VECTOR* | INVALID | N/A |
