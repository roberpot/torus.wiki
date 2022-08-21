> WARNING! This section is in develoment.

# Introduction

Torus has a DSL (domain specific language) called Torus Scripting Language (TSL). This language is based on Sphere Scripting Language. TSL is an imperative, weakly typed language.

# Topics

- [Basic concepts](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Basic-concepts)
- [Key words](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Key-words)
- [Data Types](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Data-Types)
- [Expressions](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Expressions)
- [Declarations](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Declarations)
- [Statements](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Statements)
- [Functions](https://github.com/roberpot/torus/wiki/Torus-Scripting-Language:--Functions)
- TODO: Artifact declarations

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
6 | -> | *STRING* | + | *INTEGER* | Transform the INTEGER into a STRING and append it to the STRING. | "a" + 2 = "a2" |
6 | -> | *STRING* | + | *VECTOR* | Prepend the STRING into the VECTOR. | "a" + [1, "b"] = ["a", 1, "b"] |
6 | -> | *INTEGER* | + | *STRING* | Transform the INTEGER into a STRING and is prepended to the STRING. | 2 + "a" = "2a" |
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
12 | -> | *INTEGER* | \| | *INTEGER* | Bitwise OR between A and B. | 1 | 3 = 4 |
12 | -> | *INTEGER* | \| | *VECTOR* | INVALID | N/A |
12 | -> | *VECTOR* | \| | *STRING* | INVALID | N/A |
12 | -> | *VECTOR* | \| | *INTEGER* | INVALID | N/A |
12 | -> | *VECTOR* | \| | *VECTOR* | INVALID | N/A |
13 | -> | *STRING* | && | *STRING* | INVALID | N/A |
13 | -> | *STRING* | && | *INTEGER* | INVALID | N/A |
13 | -> | *STRING* | && | *VECTOR* | INVALID | N/A |
13 | -> | *INTEGER* | && | *STRING* | INVALID | N/A |
13 | -> | *INTEGER* | && | *INTEGER* | 1 if A and B are not equal to 0. | 2 && 3 = 1 |
13 | -> | *INTEGER* | && | *VECTOR* | INVALID | N/A |
13 | -> | *VECTOR* | && | *STRING* | INVALID | N/A |
13 | -> | *VECTOR* | && | *INTEGER* | INVALID | N/A |
13 | -> | *VECTOR* | && | *VECTOR* | INVALID | N/A |

Precedence | Associativity | Operand A | Operator | Operand B | Result | Example | 
--- | :---: | --- | :---: | --- | --- | --- |
 | -> | *STRING* |  | *STRING* | INVALID | N/A |
 | -> | *STRING* |  | *INTEGER* | INVALID | N/A |
 | -> | *STRING* |  | *VECTOR* | INVALID | N/A |
 | -> | *INTEGER* |  | *STRING* | INVALID | N/A |
 | -> | *INTEGER* |  | *INTEGER* | INVALID | N/A |
 | -> | *INTEGER* |  | *VECTOR* | INVALID | N/A |
 | -> | *VECTOR* |  | *STRING* | INVALID | N/A |
 | -> | *VECTOR* |  | *INTEGER* | INVALID | N/A |
 | -> | *VECTOR* |  | *VECTOR* | INVALID | N/A |
