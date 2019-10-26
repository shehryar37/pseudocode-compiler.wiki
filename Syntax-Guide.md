The following covers all syntax knowledge required to write pseudocode as per CAIE standards.

## Legend

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) To be implemented  
![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Implemented but not tested

## Map
- [1. O Level/IGCSE](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#1-o-leveligcse)
  - [1.1 Data Types](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#11-data-types)
  - [1.2 Variables](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#12-variables)
    - [1.2.1 Declaration](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#121-declaration)
    - [1.2.2 Assignment](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#122-assignment)
  - [1.3 Constants](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#13-constants)
  - [1.4 Arithmetic Operators](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#14-arithmetic-operators)
  - [1.5 Input](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#15-input)
  - [1.6 Output](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#16-output)
  - [1.7 Concatination](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#17-concatenation)
  - [1.8 Boolean Operations](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#18-boolean-operations)
  - [1.9 Logical Operations](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#19-logical-operations)
  - [1.10 Selection](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#110-selection)
    - [1.10.1 IF Statements](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#1101-if-statements)
    - [1.10.2 CASE Statements](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#1102-case-statements)
  - [1.11 Iteration](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#iteration)
    - [1.11.1 Count-Controlled Loops](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#1111-count-controlled-loops)
    - [1.11.2 Pre-Condition Loops](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#1112-pre-condition-loops)
    - [1.11.3 Post-Condition Loops](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#1113-post-condition-loops)
  - [1.12 Arrays](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#arrays)
    - [1.12.1 Declaring Arrays](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#112-declaring-arrays)
    - [1.12.2 Assigning to Arrays](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#1122-assigning-to-arrays)
  - [Appendix A: O Level/IGCSE Sample Programs](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#appendix-a-o-leveligcse-sample-programs)
 
- [AS Level](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#as-level)
  - [2D Arrays](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#2d-arrays)
     - [Creating 2D Arrays](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#creating-2d-arrays)
     - [Accessing 2D Arrays](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#accessing-2d-arrays)
   - [Text Files](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#text-files)
   - [Writing to Text Files](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#text-files)
   - [Built-in Functions](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#built-in-functions)
     - [String Manipulation Functions](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#string-manipulation-functions)

# 1. O Level/IGCSE

Programming is a very powerful tool that allows you to solve complex problems by breaking them down into smaller pieces. Moreover, your code can be run multiple times with different inputs, saving you time in the long run. Now let's get into it!

## 1.1 Data Types

Pseudo supports six(currently four) built-in data types:
- `INTEGER`
- `REAL`
- `STRING`
- `BOOLEAN`
- `CHAR` ![#f03c15](https://placehold.it/15/c5f015/000000?text=+)
- `DATE` ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

## 1.2 Variables

### 1.2.1 Declaration

Variable declarations are written as:  
```python
DECLARE <identifier> : <dataType>
```
For example:  
```python
DECLARE number : INTEGER
DECLARE word : STRING
```
- multiple variables can be declared on the same line by separating the `<identifier>`s by a comma. For example:
  ```python
  DECLARE i, j, k : INTEGER
  ```

### 1.2.2 Assignment

Variable assignments are written as:
```python
<identifier> <- <expression>
```
For example:
```python
number <- 10
word <- "Hello"
```
- it is not possible to declare a variable and assign to it on the same line  
- enclose expressions of data type `STRING` and `CHAR` within double quotes

## 1.3 Constants ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

Constant declarations are written as:  
```python
CONSTANT <identifier> <- <expression>
```
For example:
```python
CONSTANT e <- 2.71
```

## 1.4 Arithmetic Operators

|Operator|Pseudocode|
|:--------|:--------:|
|Addition|`+`|
|Subtraction|`-`|
|Multiplication|`*`|
|Division|`/`|
|Exponent ![#f03c15](https://placehold.it/15/c5f015/000000?text=+)|`^`|
|Integer Division|`DIV`|
|Modulus|`MOD`|
- be wary of rules of precedence. For example:    
  ```python
  a <- 4 - 5 * 2    # a is equal to -6 and not -2
  ```
- `DIV` and `MOD` have the highest precedence

## 1.5 Input

Input statements are written as:  
```python
INPUT <variable>
INPUT [<message>] <variable>
```
For example:
```python
INPUT number
INPUT "Enter a word: " word
```
- Code within `[` and `]` is optional
- `<message>` **must** be of type `STRING`
- if the variable already had a value assigned to it, it will be overwritten
- The translator automatically handles the conversion of user input into the appropriate data type

## 1.6 Output

Output statements are written as:
```python
OUTPUT <expression>
```
For example:  
```python
OUTPUT "Hello World!"
```
- the output from an `OUTPUT` statement always begins from the next line
### Concatenation

Use the `+` sign to combine two or more strings. For example:
```python
first <- "Hello"
second <- "World"

OUTPUT first + " " + second    # Outputs 'Hello World'
```

## 1.7 Comments
Use the `#` sign to write comments
- everything after `#` until the end of the line will be ignored by the program while compiling

## 1.8 Boolean Operations
|Operation|Pseudocode|
|:--------|:--------:|
|Equal|`=`|
|Not equal|`<>`|
|Greater than|`>`|
|Less than|`<`|
|Greater than or equal to|`>=`|
|Less than or equal to|`<=`|
- `=>` and `=<` can be used interchangeably with `>=` and `<=` respectively
- boolean expressions will result in `BOOLEAN` values: `TRUE` and `FALSE`

## 1.9 Logical Operations
|Pseudocode|Description|
|:--------|:---------|
|`AND`|Returns `TRUE` if both conditions return `TRUE`|
|`OR`|Returns `TRUE` if either condition returns `TRUE`|
|`NOT`|Returns `TRUE` if condition returns `FALSE` and `FALSE` if the condition returns `TRUE`|
For example
```python
1 = 1 AND "HELLO" = "hello"      # TRUE AND FALSE returns FALSE
1 = 1 OR "HELLO" = "hello"       # TRUE OR FALSE returns TRUE
NOT(1 = 1 OR "HELLO" = "hello")  # TRUE OR FALSE is TRUE. NOT TRUE returns FALSE  
```
For a more practical example, view [this program](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#leap-year) 

## 1.10 Selection

### 1.10.1 IF Statements
Selection statements are written as:  
```python
IF <boolean expression> THEN
  <statement(s)>
[ELSE IF <boolean expression> THEN
  <statement(s)>
ELSE
  <statement(s)>
]
ENDIF
```
For example:
```python
IF number > 0 THEN
  OUTPUT "The number is positive"
ELSEIF number < 0 THEN
  OUTPUT "The number is negative"
ELSE
  OUTPUT "The number is zero"
ENDIF
```
- Code within `[` and `]` is optional
- `<statement(s)>` will be executed only if its respective `<boolean expression>` returns `TRUE` and if no other `<boolean expression>` in the selection before it returned `TRUE`
-  if no `<boolean expression`> returns true, `<statement(s)` in the `ELSE` block will be executed

### 1.10.2 CASE Statements
Case statements are written as:  
```python
CASE OF <expression>
  <value> : <statement(s)>
  <value1> , <value2> : <statement(s)>             # Checks <expression> against all values
  <value_start> .. <value_end> : <statement(s)>    # Checks <expression> against the range  
                                                   # <value_start> to <value_end>
  [OTHERWISE <statement(s)]
ENDCASE
```
For example:
```python
CASE OF number
  10 : OUTPUT "Number is 10"
  2, 4, 6, 8, 10 : OUTPUT "Number is even but less than 10"
  11 .. 20 : OUTPUT "Number is between 11 and 20"
  
  OTHERWISE OUTPUT "Number is not in range"
ENDCASE
```
- Code within `[` and `]` is optional
- `<statement(s)>` will be executed only if its respective `<value>` satisfies `<expression>` and if no other `<value>` in the selection before it satisfied it
- if no `<value>` satisfies `<expression>` then the `<statement(s)` in the `OTHERWISE` block (if any) will be executed
- `<range_start>` and `<range_end>` values can only be of type `INTEGER`, `BOOLEAN` and `REAL` ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)
- `<range_start> .. <range_end>` includes values from `<range_start>` to `<range_end>` **inclusive** 

## 1.11 Iteration

### 1.11.1 Count-Controlled Loops
Controlled loops are written as follows:
```python
FOR <variable> <- <start> TO <end> [STEP <i>]
  <statement(s)>
ENDFOR
```
For example:
```python
FOR i <- 1 TO 10 STEP 2
  OUTPUT i ^ 2             # Outputs 1, 9, 25, 49, 81
ENDFOR
```
- `<variable>` **must** be declared before being used as a control variable
- `<variable>` **can** be manipulated within `<statement(s)>`
- the loop will run until `<variable>` is greater than or equal to `<end>` **before** being incremented or decremented by `<step>`

### 1.11.2 Pre-Condition Loops
Pre-condition loops are written as follows:
```python
WHILE <boolean expression>
  <statement(s)>
ENDWHILE
```
For example:
```python
WHILE userInput = "Y"
  # Keep doing something
ENDWHILE
```
- will continue looping **while** `<boolean expression>` is `TRUE`
- any variables used within `<boolean expression`> must be declared and assigned before the program reaches that condition

### 1.11.3 Post-Condition Loops
Post-condition loops are written as follows:
```python
REPEAT 
  <statement(s)>
UNTIL <boolean expression>
```
For example:
```python
REPEAT 
  # Keep doing something
UNTIL userInput = "N"
```
- will continue looping **until** `<boolean expression>` is `TRUE`
- the loop will run at least once
- any variables used within `<boolean expression`> must be declared and assigned before the program reaches that condition

## 1.12 Arrays ![#c5f015](https://placehold.it/15/c5f015/000000?text=+)

### 1.12.1 Declaring Arrays 
1D array declarations are written as:
```python
DECLARE <arrayIdentifier> : ARRAY[<lower_bound> : <upper_bound>] OF <data_type>
```
For example:
```python
DECLARE numbers : ARRAY[1:10] OF INTEGER
DECLARE vowels : ARRAY[1:5] OF CHAR
```
- indexes that can be used include all indexes between `<lower_bound>` and `<upper_bound>` **inclusive**
- `<lower_bound> must be smaller than `<upper_bound>`

### 1.12.2 Assigning To Arrays
A 1D array declaration is written as:
```python
<array_name>[<index>] <- <expression>
```
or
```python
<array_name> <- [<array>]
```
For example:
```python
numbers[3] <- 10
vowels <- ["a", "e", "i", "o", "u"]
```
- the data type of all indexes in one array **must** be the same
For a more practical example view [this program](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#fibonacci-sequence) 

## Appendix A: Sample Programs  

### Leap year
```python
DECLARE year : INTEGER

INPUT "Enter a year: " year

# A year is a leap year if it is divisible by 4 or 2000 but not by 100

IF (year MOD 4 = 0 AND year MOD 100 <> 0) OR year MOD 2000 = 0 THEN
  OUTPUT "Leap year"
ELSE
  OUTPUT "Not a leap year"
ENDIF
```

### Prime Numbers
```python
DECLARE i, j : INTEGER
DECLARE flag : BOOLEAN

FOR i <- 1 TO 100
  flag <- TRUE
  FOR j <- 2 TO i / 2
    IF i MOD j = 0 THEN
      flag <- FALSE
    ENDIF
  ENDFOR

  IF flag = TRUE THEN
    OUTPUT i
  ENDIF
ENDFOR
```

### Fibonacci Sequence
```python
DECLARE numbers : ARRAY[1:10] OF INTEGER
DECLARE i : INTEGER

numbers[1] <- 0
numbers[2] <- 1

# Each number is the sum of the previous two numbers in the sequence

FOR i <- 3 TO 10
  numbers[i] <- numbers[i - 1] + numbers[i - 2]
ENDFOR

FOR i <- 1 TO 10
  OUTPUT numbers[i]
ENDFOR
```

# AS Level

## 2D Arrays

### Declaring 2D Arrays
2D array declarations are written as:
```python
DECLARE <identifier> : ARRAY[<lower_bound_1 : <upper_bound_1>, <lower_bound_2> : <upper_bound_2>]
  OF <data_type>
```
For example:
```python
DECLARE grid : ARRAY[1:10, 1:10] OF INTEGER
```
- indexes that can be used include all indexes between `<lower_bound>` and `<upper_bound>` **inclusive**
- `<lower_bound> must be smaller than `<upper_bound>`
### Assigning to 2D Arrays 
2D array declarations are written as:
```python
<identifier>[index_1, index_2] <- <expression>
```
For example:
```python
grid[5, 5] <- 20
```
- the data type of all indexes in one array **must** be the same

## Text Files

## Built-in Functions

### String Manipulation Functions
### Miscellaneous Functions 
