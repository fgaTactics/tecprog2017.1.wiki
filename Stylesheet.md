# Introduction
The style sheet is entirely based on PEP 8, which is a Python conventions document. Furthermore, we are using the Wing Python IDE, which checks the code to make sure that it is following the PEP 8 standards.

# 1. Code Layout

## 1.1. Identation

**1.1.1. Use 4 spaces per indentation level.**

_Wrong Example:_

```python
if (iterator > constant)
  do_something()
```

_Right Example:_

```python
if (iterator > constant)
    do_something()  
```
**1.1.2. Lines are limited to a maximum of 79 characters**

_Wrong Example:_
```python
total = ((number_of_items * base_price) + (taxes * dollar_quotation) - (sub_total - commercial_discount))  
```

_Right Example:_
```python
total = ((number_of_items * base_price) + (taxes * dollar_quotation)
         - (sub_total - commercial_discount))  
```

**1.1.3. Align operands with delimiter's opening.**

_Wrong Examples:_

```python
# Arguments on first line forbidden when not using vertical alignment.
foo = long_function_name(var_one, var_two,
    var_three, var_four)
```

```python
# Further indentation required as indentation is not distinguishable.
def long_function_name(
    var_one, var_two, var_three,
    var_four):
    print(var_one)
```

_Right Examples:_
```python
# Aligned with opening delimiter.
foo = long_function_name(var_one, var_two,
                         var_three, var_four)

# More indentation included to distinguish this from the rest.
def long_function_name(
        var_one, var_two, var_three,
        var_four):
    print(var_one)
```
**1.1.4. Closing brace/bracket/parenthesis may be lined up under the first character of the line that starts the multi-line construct.**

_Wrong Example:_

```python
my_vector = [
    1, 2, 3,
    4, 5, 6,
    7, 8, 9]
```

_Right Example:_
```python
my_vector = [
    1, 2, 3,
    4, 5, 6,
    7, 8, 9
]
```

**1.1.5. A line should break before a binary operator**

_Wrong Example:_
```python
income = (gross_wages +
          taxable_interest +
          (dividends - qualified_dividends) -
          ira_deduction -
          student_loan_interest)
```

_Right Example:_
```python
income = (gross_wages
          + taxable_interest
          + (dividends - qualified_dividends)
          - ira_deduction
          - student_loan_interest)
```
## 1.2. Blank Lines

**1.2.1. Surround top-level function and class definitions with two blank lines.**

**1.2.2. Method definitions inside a class are surrounded by a single blank line.**

**1.2.3. Blank lines may be used to separate groups of related functions. Blank lines may be omitted between a bunch of related one-liners.**

_Wrong Example:_
```python
var_1 = 0
var_2 = 2 ** 5
result = var_1 + var_2
string_1 = “Hello ”
string_2 = “World!”
phrase = string + string2
```

_Right Example:_
```python
var_1 = 0
var_2 = 2 ** 5
result = var_1 + var_2

string_1 = “Hello ”
string_2 = “World!”
phrase = string + string2
```

## 1.3. Imports
**1.3.1. Imports should be on separate lines**

_Wrong Example:_
```python
import sys, os
```

_Right Example:_
```python
import os
import sys
```

**1.3.2. Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants.**


# 2. Comments Structure


<br/><b>2.1 Comments should be complete sentences.</b>
<br/><b>2.2 All comments must have a blank line above before begins</b>
<br/><b>2.3 Comments must have a maximum of 75 characters per line</b>
<br/><b>2.4 Single line comments must be written with # (space) (comment)</b> 
<br/><b>2.5 All comments must be idented with the code</b>
<br/><b>2.6 All comments must begin with first letter capitalized</b> 
<br/><b>2.7 All comments must be written in English</b> 

_Wrong Example:_
```python
# Loop to iterate in the range of table
  for x in range(0, 3):
#Imprimindo a interação
    print(x)
```
_Right Example:_

```python
  # Loop to iterate in the range of table

  for x in range(0,3):

  # Printing the iterator

    print(x)
```
<br/><b>2.8 Multiple line comments must be writed with """ (space) (comment) (space) """ at the end</b> 
<br/><b>2.9 Lines bellow the first one must be allign with the line above</b>

_Wrong Example:_ 
```python
# Loop to iterate in the range of table bla bla bla bla bla bla 
# Bla bla bla bla bla bla bla 
for x in range(0, 3):

#Printing the iterator
print(x)
```
_Right Example:_ 
```python

""" Loop to iterate in the range of table 
      of students """
                   
for x in range(0, 3):

      # Printing the iterator iterator iterator iterator 

      print(x)
```
## 3. Organizing control structures

<br/><b>3.1 Use '(' in paraghaphs decision structures </b>

_Wrong Example:_
```python
if age >= 18:
print (maior de idade)
```
_Right Example:_
```python
if (age >= 18):
   print (maior de idade)
```
<br/><b>3.1 In a Big conditions put space between they</b> 
<br/>_Wrong Example:_
```python
if((name=='Carlos'and age==10)or(name=='Ana'and age == 8)):
```
_Right Example:_
```python
if((name == 'Carlos' and age == 10) or (name == 'Ana' and age == 8)):
```
<br/><b>3.1 Put white lines between paraghaphs</b>

_Wrong Example:_
```python
name = input ('digite seu nome')<br /> 
age = input ('digite sua idade')<br /> 
people = People(name , age) <br />
print(people.getName()) <br />
print(people.getAge()) <br />
```
_Right Example:_
```python
name = input ('digite seu nome')<br /> 
age = input ('digite sua idade') <br />

people = People(name,age) <br />

print(people.getName()) <br />
print(people.getAge()) <br />
```
## 4. Indentation of control structures

<br/><b>4.1 When a structure is subordinated to another, it should be indented under that structure.</b>

_Right Example:_

```python

if (var_1 > 100): 
    do_this( )
else:
    do_that( )

```
_Wrong Example:_

```python

if (var_1 > 100): 
    do_this( )
    else:
    do_that( )

```
(Wrong because the _else_ instruction is indented under the _for_ instruction, but is not subordinated to it)

<br/><b>4.2 Blank lines between “paragraphs” </b>

You should group related statements as in a paragraph of a text. Also, separate them from the other instructions with blank lines.

_Right Example:_
```python
var_1 = 0
var_2 = 2 ** 5
result = var_1 + var_2

string_1 = “Hello ”
string_2 = “World!”
phrase = string + string2
```
_Wrong Example 1:_
```python
var_1 = 0
var_2 = 2 ** 5
result = var_1 + var_2
string_1 = “Hello ”
string_2 = “World!”
phrase = string + string2
```
_Wrong Example 2:_
```python
var_1 = 0
string_1 = “Hello ”
string_2 = “World!”
var_2 = 2 ** 5
phrase = string + string2
result = var_1 + var_2
```
<br/><b>4.3 Complicated expressions</b>

In overly complicated instructions you should write each condition in a line, aligned with the condition's open character.

_Right Example:_
```python
if (((var_1 > var_2) && (var_1 > var_3)) ||
   ((var_1 > 1) && (var_2 < 10)) || 
    (var_3 = 0)):
        do_this( )
else:
   do_that( )
```
_Wrong Example 1:_
```python
if (((var_1 > var_2) && (var_1 > var_3)) ||
    ((var_1 > 1) && (var_2 < 10)) || 
     (var_3 = 0)):
        do_this( )
    else:
        do_that( )
```
_Wrong Example 2:_
```python
if (((var_1 > var_2) && (var_1 > var_3)) || ((var_1 > 1) && (var_2 < 10)) || (var_3 = 0)):
    do_this( )
else:
    do_that( )
```

## Routines

* Use blank lines to separate parts of the routine.

<br/><b>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Right example: </b> <br/> 

def showAccount(accountNumber):

	....

#blank line here

def retrieveAccount(accountNumber):

	....

<br/><b>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Wrong example: </b> <br/> 

def showAccount(accountNumber):

	....

#this is not a blank line

def retrieveAccount(accountNumber):

       ....

* Use standart identation on the parameters of the routine

<br/><b>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Right example: </b> <br/> 

def setBalance (
	<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;id ,
	<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;balance,
	<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;date,
	<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user
<br/>):

<br/><b>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Wrong example: </b> <br/> 

def setBalance (id, balance, date,
	user):

        ....