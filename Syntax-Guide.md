The following covers all syntax knowledge required to write pseudocode as per CAIE standards.

## Legend

- ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) To be implemented
- ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Implemented but not tested

# O Level/IGCSE

Programming is a very powerful tool that allows you to solve complex problems by breaking them down into smaller pieces. Moreover, your code can be run multiple times with different inputs, saving you time in the long run. Now let's get into it!

## Data Types

Pseudo supports four built-in data types:
- `INTEGER`
- `FLOAT`
- `STRING`
- `BOOLEAN`
- `CHAR` ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)
- `DATE` ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

## Variables

### Declaration

Variable declarations are written as:  
```
DECLARE <identifier> : <dataType>
```
For example:  
```
DECLARE number : INTEGER
DECLARE word : STRING
```

### Assignment

Variable assignments are written as:
```
<identifier> <- <expression>
```
For example:
```
number <- 10
word <- "Hello"
```
*Warning:* _it is not possible to declare a variable and assign to it on the same line_  
*Note:* _enclose expressions of variables of data type `STRING` and `CHAR` within double quotes_

## Constants ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

## Arithmetic Operators

|Operation|Pseudocode|
|:--------|:--------:|
|Addition|`+`|
|Subtraction|`-`|
|Multiplication|`*`|
|Division|`/`|
|Exponent ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)|`^`|
|Integer Division|`DIV`|
|Modulus|`MOD`|

*Note:* _Be wary of rules of precedence. For example_:  
```
a <- 4 - 5 * 2    # a is equal to -6 and not -2
```