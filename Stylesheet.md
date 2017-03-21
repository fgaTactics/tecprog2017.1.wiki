# Introduction
The style sheet is entirely based on PEP 8, which is a Python conventions document. Furthermore, we are using the Wing Python IDE, which checks the code to make sure that it is following the PEP 8 standards.

# Code Layout
## 1. Identation

**1.1. Use 4 spaces per indentation level.**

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

**1.2. Align operands with delimiter's opening.**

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
**1.3. Closing brace/bracket/parenthesis may be lined up under the first character of the line that starts the multi-line construct.**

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
## Organizing control structures

*  Use '(' in paraghaphs decision structures

_Wrong Example:_

if age >= 18:<br />
print (maior de idade)<br />

_Right Example:_
if (age >= 18):<br />
print (maior de idade)<br />

* In a Big conditions put space between they 
_Wrong Example:_

if((name=='Carlos'and age==10)or(name=='Ana'and age == 8)):

_Right Example:_

if((name == 'Carlos' and age == 10) or (name == 'Ana' and age == 8)):

* Put white lines between paraghaphs

_Wrong Example:_

name = input ('digite seu nome')<br /> 
age = input ('digite sua idade')<br /> 
people = People(name , age) <br />
print(people.getName()) <br />
print(people.getAge()) <br />

_Right Example:_

name = input ('digite seu nome')<br /> 
age = input ('digite sua idade') <br />

people = People(name,age) <br />

print(people.getName()) <br />
print(people.getAge()) <br />

## Indentation of control structures

* When a structure is subordinated to another, it should be indented under that structure.

_Right Example:_

    if (var_1 > 100): 
        do_this( )
    else:
        do_that( )

_Wrong Example:_

    if (var_1 > 100): 
        do_this( )
        else:
        do_that( )


(Wrong because the _else_ instruction is indented under the _for_ instruction, but is not subordinated to it)

* Blank lines between “paragraphs”

You should group related statements as in a paragraph of a text. Also, separate them from the other instructions with blank lines.

_Right Example:_

    var_1 = 0
    var_2 = 2 ** 5
    result = var_1 + var_2

    string_1 = “Hello ”
    string_2 = “World!”
    phrase = string + string2

_Wrong Example 1:_

    var_1 = 0
    var_2 = 2 ** 5
    result = var_1 + var_2
    string_1 = “Hello ”
    string_2 = “World!”
    phrase = string + string2

_Wrong Example 2:_

    var_1 = 0
    string_1 = “Hello ”
    string_2 = “World!”
    var_2 = 2 ** 5
    phrase = string + string2
    result = var_1 + var_2

* Complicated expressions

In overly complicated instructions you should write each condition in a line, aligned with the condition's open character.

_Right Example:_

    if (((var_1 > var_2) && (var_1 > var_3)) ||
   	   ((var_1 > 1) && (var_2 < 10)) ||
       (var_3 = 0)):
        do_this( )
    else:
        do_that( )

_Wrong Example 1:_

	if (((var_1 > var_2) && (var_1 > var_3)) ||
   	((var_1 > 1) && (var_2 < 10)) || 
    (var_3 = 0)):
        do_this( )
    else:
        do_that( )

_Wrong Example 2:_

	if (((var_1 > var_2) && (var_1 > var_3)) || ((var_1 > 1) && (var_2 < 10)) || (var_3 = 0)):
        do_this( )
    else:
        do_that( )

## Comments Structure
* All comments must have a blank line above before begins <br/>
* Comments must have a maximum of 75 characters per line <br/>
* Single line comments must be written with # (space) (comment) <br/>
* All comments must be idented with the code <br/>
* All comments must begin with first letter capitalized <br/>
* All comments must be written in English <br/>

<br/><b>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Right Example:</b> <br/>
<br/>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp;`# Loop to iterate in the range of table`
<br/>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; `for x in range(0, 3):`<br/>
 <br/>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `# Printing the iterator iterator iterator iterator iterator iterator iterator`
<br/>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `print(x)`<br/>
<br/><b> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Wrong Example:</b> <br/>
<br/>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `# Loop to iterate in the range of table`
<br/>  &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; `for x in range(0, 3):`<br/>
 <br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp;`#Printing the iterator iterator iterator iterator iterator iterator iterator iterator iterator iterator iterator`
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `print(x)` <br/>  <br/> 

* Multiple line comments must be writed with """ (space) (comment) (space) """ at the end <br/>
* Lines bellow the first one must be allign with the line above <br/>

<br/><b> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Right Example:</b> <br/>
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; `""" Loop to iterate in the range of table`
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `of students """`
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; `for x in range(0, 3):`<br/>
 <br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `# Printing the iterator iterator iterator iterator`
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; `print(x)`<br/>
<br/><b> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; Wrong Example:</b> <br/>
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; `# Loop to iterate in the range of table bla bla bla bla bla bla`
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; `# Bla bla bla bla bla bla bla`
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; `for x in range(0, 3):`<br/>
 <br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp;`#Printing the iterator iterator iterator iterator iterator iterator iterator iterator`
<br/> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; &nbsp; &nbsp; `print(x)`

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