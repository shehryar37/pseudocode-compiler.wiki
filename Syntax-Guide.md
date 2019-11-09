The following covers all syntax knowledge required to write pseudocode as per CAIE standards.

## Legend

![#f03c15](https://placehold.it/15/f03c15/000000?text=+) To be implemented  
![#c5f015](https://placehold.it/15/c5f015/000000?text=+) Implemented but not tested

# 1. O Level/IGCSE

Programming is a very powerful tool that allows you to solve complex problems by breaking them down into smaller pieces. Moreover, your code can be run multiple times with different inputs, saving you time in the long run. Now let's get into it!

## 1.01 Data Types

Pseudo supports six(currently five) built-in data types:
- `INTEGER`
- `REAL`
- `STRING`
- `BOOLEAN`
- `CHAR`
- `DATE` ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)

## 1.02 Variables

### 1.02.1 Declaration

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
- all variables are case-sensitive
- variables cannot use program-reserved keywords (such as `DECLARE`)

### 1.02.2 Assignment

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

## 1.03 Constants

Constant declarations are written as:  
```python
CONSTANT <identifier> <- <expression>
```
For example:
```python
CONSTANT e <- 2.71
```

## 1.04 Arithmetic Operators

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

## 1.05 Input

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

## 1.06 Output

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

## 1.07 Comments
Use the `#` sign to write comments
- everything after `#` until the end of the line will be ignored by the program while compiling

## 1.08 Boolean Operations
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

## 1.09 Logical Operations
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
- be wary of rules of precedence: `NOT`, `AND` and `OR`, from highest to lowest 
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
- `<lower_bound>` must be smaller than `<upper_bound>`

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

## Appendix A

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

# 2. AS Level

## 2.01 2D Arrays ![#c5f015](https://placehold.it/15/c5f015/000000?text=+)

### 2.01.1 Declaring 2D Arrays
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
- `<lower_bound>` must be smaller than `<upper_bound>`
### 2.01.2 Assigning to 2D Arrays 
2D array declarations are written as:
```python
<identifier>[index_1, index_2] <- <expression>
```
For example:
```python
grid[5, 5] <- 20
```
- the data type of all indexes in one array **must** be the same

## 2.02 Text Files

- The text file being manipulated **must** be stored in the same folder as the code manipulating it

### 2.02.1 Writing To A Text File
Writing to text files is performed using the following code:
```python
OPENFILE <file_name> FOR WRITE    # Opens a file for writing
WRITEFILE <file_name>, <value>    # Inserts <value> into the <file_name>
CLOSEFILE <file_name>
```
- if `<file_name>` does not exist then a new empty file will be created
- if there already is data in the file then it will be overwritten (Use [append](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#2023-appending-to-a-text-file) instead)
- it is recommended to convert `<value>` into `STRING` before writing it to a file

### 2.02.2 Reading From A Text File
Reading from a file is performed using the following code
```python
OPENFILE <file_name> FOR READ         # Opens a file for reading
READFILE <file_name>, <identifier>    # Reads one line from <file_name>
CLOSEFILE <file_name>
```
- `<file_name>` must already exist
- `<identifier>` must be of type `STRING`

### 2.02.3 Appending To A Text File
Appending to a file is performed using the following code
```python
OPENFILE <file_name> FOR APPEND # Opens a file for appending
WRITEFILE <file_name>, <value>    # Inserts <value> into the <file_name>
CLOSEFILE <file_name>
```
- it is recommended to convert `<value>` into `STRING` before writing it to a file

### 2.02.4 The EOF Marker
- EOF stands for _end-of-file_
- returns `TRUE` when the file marker has reached the end of the file
For example:
```python
OPENFILE "file.txt" FOR READ
WHILE NOT EOF("file.txt")
  READFILE "file.txt", text
  OUTPUT text
ENDWHILE
```
- for more information about functions [click here](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide/#203-structured-programming) 
- for a practical example of file handling [click here](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide/#reading-and-writing-to-file) 

## 2.03 Structured Programming

- Functions and procedures **must** be defined before being called

### 2.03.1 Procedures
Procedures are written as follows:
```python
PROCEDURE <procedure_identifier>()
  <statement(s)>
ENDPROCEDURE
```
Procedures are called as follows:
```python
CALL <procedure_identifier>()
```
For example:
```python
PROCEDURE OutputSquare()
  INPUT number
  OUTPUT number ^ 2
ENDPROCEDURE

CALL OutputSquare()
```

### 2.03.2 Functions
Functions are written as follows:
```python
FUNCTION <procedure_identifier>() : <data_type>
  <statement(s)>
  RETURN <return_value>
ENDFUNCTION
```
Functions are called as follows:
```python
<return_value> <- CALL <procedure_identifier>()
```
For example:
```python
FUNCTION ReturnSquare() : INTEGER
  INPUT number
  RETURN number ^ 2
ENDFUNCTION

square <- CALL ReturnSquare()
```
- any code `<statements>` written after `<RETURN>` will not be executed

### 2.03.3 Parameters
There are two types of parameters:
- parameters by value `BYVAL`
- parameters by reference `BYREF`

Parameters are passed into procedures/functions as follows:
```python
PROCEDURE <procedure_identifier>(<parameter_type> <identifier> : <data_type>)
  <statement(s)>
ENDPROCEDURE
```
and
```python
FUNCTION <procedure_identifier>(<parameter_type> <identifier> : <data_type>) : <data_type>
  <statement(s)>
  RETURN <return_value>
ENDFUNCTION
```
For a practical implementation of both parameter types [click here](https://github.com/shehryar37/pseudocode-compiler/wiki/Syntax-Guide#byval-vs-byref)
- if the identifier used for a parameter name is already declared in a scope of higher order, then the identifier for the lowest order in the scope will be used

## 2.04 Built-in Functions
The following functions can be called directly:
```python
# CHR(1) returns '1'
CHR(x : INTEGER) RETURNS CHAR

# ASC(A) returns 65
ASC(ThisChar : CHAR) RETURNS INTEGER

# LENGTH("Hello World") returns 11
LENGTH(ThisString : STRING) RETURNS INTEGER

# LEFT("abcde", 3) returns "abc"
LEFT(ThisString : STRING, x : INTEGER) RETURNS STRING

# RIGHT("abcde", 3) returns "cde"
RIGHT(ThisString : STRING, x : INTEGER) RETURNS STRING

# MID("abcde", 3, 2) returns "cd"
MID(ThisString : STRING, x : INTEGER, y : INTEGER) RETURNS STRING

# CONCAT ("abc", "def", "ghi") returns "abcdefghi"
CONCAT(String1 : STRING, String2 : STRING [, String3 : STRING]) RETURNS STRING

# INT(5.04) returns 5
INT(x : REAL) RETURNS INTEGER

# LCASE("A") returns "a"
LCASE(x : CHAR) RETURNS CHAR

# UCASE("a") returns "A"
UCASE (x : CHAR) RETURNS CHAR

#TOSTRING(5.04) returns "5.04"
TOSTRING(ThisNumber : INTEGER or REAL) RETURNS STRING

# ONECHAR("abcde", 3) returns c
ONECHAR(ThisString : STRING, Position: INTEGER) RETURNS CHAR
```
- indexing of `CHAR` in `STRING` begins at 1 

## Appendix B

### Square Array
```python
DECLARE square : ARRAY[1:10] OF INTEGER
DECLARE i : INTEGER

FOR i <- 1 TO 5
  square[i] <- i ^ 2
ENDFOR

OUTPUT square # outputs {'[1]': 1, '[2]': 4, '[3]': 9, '[4]': 16, '[5]': 25}
```

### BYVAL vs BYREF
```python
FUNCTION add(BYVAL x : INTEGER, BYREF y : INTEGER) : INTEGER
  x <- 20
  y <- 20
  RETURN x + y
ENDFUNCTION

DECLARE x, y : INTEGER

x <- 10
y <- 10

OUTPUT CALL add(x, y)     # Outputs 40
OUTPUT x                  # Outputs 10
OUTPUT y                  # Outputs 20
```

### Reading and Writing to File
```python
OPENFILE "file.txt" FOR WRITE

DECLARE name : STRING
DECLARE i : INTEGER

FOR i <- 1 TO 3
  INPUT name
  WRITEFILE "file.txt", name
ENDFOR

CLOSEFILE "file.txt"

OPENFILE "file.txt" FOR READ

WHILE NOT EOF("file.txt")
  READFILE "file.txt", name
  OUTPUT name
ENDWHILE

CLOSEFILE "file.txt"
```
# 3. A Level

## 3.01 User-Defined Data Types

### 3.01.1 Declaring TYPE
TYPE declarations can be made as follows:
```python
TYPE <type_name>
  DECLARE <identifier1> : <data_type>
  DECLARE <identifier2> : <data_type>
ENDTYPE
```
For example:
```python
TYPE node
  DECLARE value : INTEGER
  DECLARE pointer : INTEGER
ENDTYPE
```

