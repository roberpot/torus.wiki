> WARNING! This section is in develoment.

# Introduction

Torus has a DSL (domain specific language) called Torus Scripting Language (TSL). This language is based on Sphere Scripting Language. TSL is an imperative, 

# Data Types

TSP has following data types:
* INTEGER: this type is a signed 64 bits integer.
* STRING: this type is a NULL terminated string.
* VECTOR: this type is a sequence of data (of any type).

# Operators
## Operator precedence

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


## Operator full reference

Precedence | Associativity | Operand A | Operator | Operand B | Result | Example | 
--- | :---: | --- | :---: | --- | --- | --- |
1 | -> | *STRING* | ++ | | INVALID | N/A |
1 | -> | *INTEGER* | ++ | | Increment integer by 1. | 2++ = 3 |
1 | -> | *VECTOR* | ++ | | INVALID | N/A |
1 | -> | *STRING* | -- | | INVALID | N/A |
1 | -> | *INTEGER* | -- | | Decrement integer by 1. | 3-- = 2 |
1 | -> | *VECTOR* | -- | | INVALID | N/A |
2 | <- | | - | *STRING* | Reverses the string. | -"abc" = "cba" |
2 | <- | | - | *INTEGER* | Inverse the integer. | --5 = 5 |
2 | <- | | - | *VECTOR* | Reverses the vector. | -["a", "b", "c"] = ["c", "b", "a"] |
3 | <- | | ~ | *STRING* | Invert case of the string. | ~"AbC" = "aBc" |
3 | <- | | ~ | *INTEGER* | Bitwise not of the integer. | ~ 0xFFFFFFFFFFFFFFF0 = 0x000000000000000F |
3 | <- | | ~ | *VECTOR* | INVALID | N/A |
4 | <- | | ! | *STRING* | INVALID | N/A |
4 | <- | | ! | *INTEGER* | 0 if integer is not equal to 0, 1 if is equal to 0. | !4 = 0 |
4 | <- | | ! | *VECTOR* | INVALID | N/A |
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
5 | -> | *INTEGER* | % | *STRING* | Returns the N first elements of the string. | "abcd" % 2 = "ab" |
5 | -> | *INTEGER* | % | *INTEGER* | Normal integer MODULUS. | 5 % 2 = 1 |
5 | -> | *INTEGER* | % | *VECTOR* | Returns the N first elements of the vector. | 2 % ["a", "b", "c"] = ["a", "b"] |
5 | -> | *VECTOR* | % | *STRING* | INVALID | N/A |
5 | -> | *VECTOR* | % | *INTEGER* | Returns the N last elements of the vector. | ["a", "b", "c"] % 2 = ["b", "c"] |
5 | -> | *VECTOR* | % | *VECTOR* | INVALID | N/A |




Precedence | Associativity | Operand A | Operator | Operand B | Result | Example | 
--- | :---: | --- | :---: | --- | --- | --- |
5 | -> | *STRING* |  | *STRING* | INVALID | N/A |
5 | -> | *STRING* |  | *INTEGER* | INVALID | N/A |
5 | -> | *STRING* |  | *VECTOR* | INVALID | N/A |
5 | -> | *INTEGER* |  | *STRING* | INVALID | N/A |
5 | -> | *INTEGER* |  | *INTEGER* | INVALID | N/A |
5 | -> | *INTEGER* |  | *VECTOR* | INVALID | N/A |
5 | -> | *VECTOR* |  | *STRING* | INVALID | N/A |
5 | -> | *VECTOR* |  | *INTEGER* | INVALID | N/A |
5 | -> | *VECTOR* |  | *VECTOR* | INVALID | N/A |






Left Operand | Operator | Righ Operator | Result | Example
--- | :---: | --- | --- | ---
*STRING* | + | *STRING* | Append the second STRING to the first one. | "a" + "b" = "ab"
*STRING* | + | *INTEGER* | Transform the INTEGER into a STRING and append it to the STRING. | "a" + 2 = "a2" |
*STRING* | + | *VECTOR* | Prepend the STRING into the VECTOR. | "a" + [1, "b"] = ["a", 1, "b"] |
*INTEGER* | + | *STRING* | The INTEGER gets transformed into a STRING and is prepended to the STRING. | 2 + "a" = "2a" |
*INTEGER* | + | *INTEGER* | Both INTEGER are sum and the result is returned. | 1 + 2 = 3 |
*INTEGER* | + | *VECTOR* | Prepend the INTEGER to the VECTOR. | 1 + [2, "a"] = [1, 2, "a"] |
*VECTOR* | + | *STRING* | Append the STRING to the VECTOR. | [1, "a"] + "b" = [1, "a", "b"] |
*VECTOR* | + | *INTEGER* | Append the INTEGER to the VECTOR. | [1, "a"] + 2 = [1, "a", 2] |
*VECTOR* | + | *VECTOR* | Append the second VECTOR at the end of the first one. | [1, "a"] + [2, "b"] = [1, "a", 2, "b"] |
*STRING* | - | *STRING* | Remove the characters of the second STRING from the first one. | "babaca" - "bc" = "aaa" |
*STRING* | - | *INTEGER* | Removes the last N characters from the STRING. | "abcd" - 2 = "ab" |
*STRING* | - | *VECTOR* | INVALID | N/A |
*INTEGER* | - | *STRING* | Removes the first N characters from the STRING. | 1 - "abcd" = "bcd" |
*INTEGER* | - | *INTEGER* | Normal INTEGER substraction. | 3 - 2 = 1 |
*INTEGER* | - | *VECTOR* | Removes the first N entries of the VECTOR. | 2 - ["a", "b", "c", "d"] = ["c", "d"] |
*VECTOR* | - | *STRING* | INVALID | N/A |
*VECTOR* | - | *INTEGER* | Removes the last N entries from the VECTOR. | ["a", "b", "c", "d"] - 2 = ["a", "b"] |
*VECTOR* | - | *VECTOR* | Remove the entries of the second VECTOR from the first one. | ["a", "b", "c", "d"] - ["a", "b"] = ["c", "d"] |

*STRING* | << | *STRING* | INVALID | N/A |
*STRING* | << | *INTEGER* | INVALID | N/A |
*STRING* | << | *VECTOR* | INVALID | N/A |
*INTEGER* | << | *STRING* | INVALID | N/A |
*INTEGER* | << | *INTEGER* | INVALID | N/A |
*INTEGER* | << | *VECTOR* | INVALID | N/A |
*VECTOR* | << | *STRING* | INVALID | N/A |
*VECTOR* | << | *INTEGER* | INVALID | N/A |
*VECTOR* | << | *VECTOR* | INVALID | N/A |
*STRING* | >> | *STRING* | INVALID | N/A |
*STRING* | >> | *INTEGER* | INVALID | N/A |
*STRING* | >> | *VECTOR* | INVALID | N/A |
*INTEGER* | >> | *STRING* | INVALID | N/A |
*INTEGER* | >> | *INTEGER* | INVALID | N/A |
*INTEGER* | >> | *VECTOR* | INVALID | N/A |
*VECTOR* | >> | *STRING* | INVALID | N/A |
*VECTOR* | >> | *INTEGER* | INVALID | N/A |
*VECTOR* | >> | *VECTOR* | INVALID | N/A |
*STRING* | < | *STRING* | INVALID | N/A |
*STRING* | < | *INTEGER* | INVALID | N/A |
*STRING* | < | *VECTOR* | INVALID | N/A |
*INTEGER* | < | *STRING* | INVALID | N/A |
*INTEGER* | < | *INTEGER* | INVALID | N/A |
*INTEGER* | < | *VECTOR* | INVALID | N/A |
*VECTOR* | < | *STRING* | INVALID | N/A |
*VECTOR* | < | *INTEGER* | INVALID | N/A |
*VECTOR* | < | *VECTOR* | INVALID | N/A |
*STRING* | <= | *STRING* | INVALID | N/A |
*STRING* | <= | *INTEGER* | INVALID | N/A |
*STRING* | <= | *VECTOR* | INVALID | N/A |
*INTEGER* | <= | *STRING* | INVALID | N/A |
*INTEGER* | <= | *INTEGER* | INVALID | N/A |
*INTEGER* | <= | *VECTOR* | INVALID | N/A |
*VECTOR* | <= | *STRING* | INVALID | N/A |
*VECTOR* | <= | *INTEGER* | INVALID | N/A |
*VECTOR* | <= | *VECTOR* | INVALID | N/A |
*STRING* | > | *STRING* | INVALID | N/A |
*STRING* | > | *INTEGER* | INVALID | N/A |
*STRING* | > | *VECTOR* | INVALID | N/A |
*INTEGER* | > | *STRING* | INVALID | N/A |
*INTEGER* | > | *INTEGER* | INVALID | N/A |
*INTEGER* | > | *VECTOR* | INVALID | N/A |
*VECTOR* | > | *STRING* | INVALID | N/A |
*VECTOR* | > | *INTEGER* | INVALID | N/A |
*VECTOR* | > | *VECTOR* | INVALID | N/A |
*STRING* | >= | *STRING* | INVALID | N/A |
*STRING* | >= | *INTEGER* | INVALID | N/A |
*STRING* | >= | *VECTOR* | INVALID | N/A |
*INTEGER* | >= | *STRING* | INVALID | N/A |
*INTEGER* | >= | *INTEGER* | INVALID | N/A |
*INTEGER* | >= | *VECTOR* | INVALID | N/A |
*VECTOR* | >= | *STRING* | INVALID | N/A |
*VECTOR* | >= | *INTEGER* | INVALID | N/A |
*VECTOR* | >= | *VECTOR* | INVALID | N/A |
*STRING* | == | *STRING* | INVALID | N/A |
*STRING* | == | *INTEGER* | INVALID | N/A |
*STRING* | == | *VECTOR* | INVALID | N/A |
*INTEGER* | == | *STRING* | INVALID | N/A |
*INTEGER* | == | *INTEGER* | INVALID | N/A |
*INTEGER* | == | *VECTOR* | INVALID | N/A |
*VECTOR* | == | *STRING* | INVALID | N/A |
*VECTOR* | == | *INTEGER* | INVALID | N/A |
*VECTOR* | == | *VECTOR* | INVALID | N/A |
*STRING* | != | *STRING* | INVALID | N/A |
*STRING* | != | *INTEGER* | INVALID | N/A |
*STRING* | != | *VECTOR* | INVALID | N/A |
*INTEGER* | != | *STRING* | INVALID | N/A |
*INTEGER* | != | *INTEGER* | INVALID | N/A |
*INTEGER* | != | *VECTOR* | INVALID | N/A |
*VECTOR* | != | *STRING* | INVALID | N/A |
*VECTOR* | != | *INTEGER* | INVALID | N/A |
*VECTOR* | != | *VECTOR* | INVALID | N/A |
*STRING* | === | *STRING* | INVALID | N/A |
*STRING* | === | *INTEGER* | INVALID | N/A |
*STRING* | === | *VECTOR* | INVALID | N/A |
*INTEGER* | === | *STRING* | INVALID | N/A |
*INTEGER* | === | *INTEGER* | INVALID | N/A |
*INTEGER* | === | *VECTOR* | INVALID | N/A |
*VECTOR* | === | *STRING* | INVALID | N/A |
*VECTOR* | === | *INTEGER* | INVALID | N/A |
*VECTOR* | === | *VECTOR* | INVALID | N/A |
*STRING* | !== | *STRING* | INVALID | N/A |
*STRING* | !== | *INTEGER* | INVALID | N/A |
*STRING* | !== | *VECTOR* | INVALID | N/A |
*INTEGER* | !== | *STRING* | INVALID | N/A |
*INTEGER* | !== | *INTEGER* | INVALID | N/A |
*INTEGER* | !== | *VECTOR* | INVALID | N/A |
*VECTOR* | !== | *STRING* | INVALID | N/A |
*VECTOR* | !== | *INTEGER* | INVALID | N/A |
*VECTOR* | !== | *VECTOR* | INVALID | N/A |
*STRING* |  | *STRING* | INVALID | N/A |
*STRING* |  | *INTEGER* | INVALID | N/A |
*STRING* |  | *VECTOR* | INVALID | N/A |
*INTEGER* |  | *STRING* | INVALID | N/A |
*INTEGER* |  | *INTEGER* | INVALID | N/A |
*INTEGER* |  | *VECTOR* | INVALID | N/A |
*VECTOR* |  | *STRING* | INVALID | N/A |
*VECTOR* |  | *INTEGER* | INVALID | N/A |
*VECTOR* |  | *VECTOR* | INVALID | N/A |
*STRING* |  | *STRING* | INVALID | N/A |
*STRING* |  | *INTEGER* | INVALID | N/A |
*STRING* |  | *VECTOR* | INVALID | N/A |
*INTEGER* |  | *STRING* | INVALID | N/A |
*INTEGER* |  | *INTEGER* | INVALID | N/A |
*INTEGER* |  | *VECTOR* | INVALID | N/A |
*VECTOR* |  | *STRING* | INVALID | N/A |
*VECTOR* |  | *INTEGER* | INVALID | N/A |
*VECTOR* |  | *VECTOR* | INVALID | N/A |
*STRING* |  | *STRING* | INVALID | N/A |
*STRING* |  | *INTEGER* | INVALID | N/A |
*STRING* |  | *VECTOR* | INVALID | N/A |
*INTEGER* |  | *STRING* | INVALID | N/A |
*INTEGER* |  | *INTEGER* | INVALID | N/A |
*INTEGER* |  | *VECTOR* | INVALID | N/A |
*VECTOR* |  | *STRING* | INVALID | N/A |
*VECTOR* |  | *INTEGER* | INVALID | N/A |
*VECTOR* |  | *VECTOR* | INVALID | N/A |
*STRING* |  | *STRING* | INVALID | N/A |
*STRING* |  | *INTEGER* | INVALID | N/A |
*STRING* |  | *VECTOR* | INVALID | N/A |
*INTEGER* |  | *STRING* | INVALID | N/A |
*INTEGER* |  | *INTEGER* | INVALID | N/A |
*INTEGER* |  | *VECTOR* | INVALID | N/A |
*VECTOR* |  | *STRING* | INVALID | N/A |
*VECTOR* |  | *INTEGER* | INVALID | N/A |
*VECTOR* |  | *VECTOR* | INVALID | N/A |
*STRING* |  | *STRING* | INVALID | N/A |
*STRING* |  | *INTEGER* | INVALID | N/A |
*STRING* |  | *VECTOR* | INVALID | N/A |
*INTEGER* |  | *STRING* | INVALID | N/A |
*INTEGER* |  | *INTEGER* | INVALID | N/A |
*INTEGER* |  | *VECTOR* | INVALID | N/A |
*VECTOR* |  | *STRING* | INVALID | N/A |
*VECTOR* |  | *INTEGER* | INVALID | N/A |
*VECTOR* |  | *VECTOR* | INVALID | N/A |
*STRING* |  | *STRING* | INVALID | N/A |
*STRING* |  | *INTEGER* | INVALID | N/A |
*STRING* |  | *VECTOR* | INVALID | N/A |
*INTEGER* |  | *STRING* | INVALID | N/A |
*INTEGER* |  | *INTEGER* | INVALID | N/A |
*INTEGER* |  | *VECTOR* | INVALID | N/A |
*VECTOR* |  | *STRING* | INVALID | N/A |
*VECTOR* |  | *INTEGER* | INVALID | N/A |
*VECTOR* |  | *VECTOR* | INVALID | N/A |
*STRING* |  | *STRING* | INVALID | N/A |
*STRING* |  | *INTEGER* | INVALID | N/A |
*STRING* |  | *VECTOR* | INVALID | N/A |
*INTEGER* |  | *STRING* | INVALID | N/A |
*INTEGER* |  | *INTEGER* | INVALID | N/A |
*INTEGER* |  | *VECTOR* | INVALID | N/A |
*VECTOR* |  | *STRING* | INVALID | N/A |
*VECTOR* |  | *INTEGER* | INVALID | N/A |
*VECTOR* |  | *VECTOR* | INVALID | N/A |
