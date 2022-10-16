# Week 2 : Simple Input , Simple Output, Output Formatting

**Input**

> To take a value given by the user, the input() method is used in Python.

<br>For example : 
<br> a = input()
<br> print(a)

<br>Syntax:
*starts with small "i"
*the input statement goes inside ()
*by default the data type of input is string type

>Input Prompt : To give a prompt while taking user input we use a string inside input() to tell the user what kind of input is asked for.

<br>For Example :
<br> a = input("Please write a number")
<br> print(a)

>Default data type of input(): String type. Therefore to work with numbers , suppose, we need to convert the data type to integer.
<br>For Example:
<br> a = input("Please write a number")
<br> print(a+100)

<br> TypeError: must be str, not int
<br> Correct : 
<br> a = int(input("Please write a number"))
<br> print(a+100)

**Output**
> To display any result the print() method is used.
<br> Syntax:
*the value to be printed should be inside ()
*the method name starts with small letter p

<br>For Example:
<br> first_name = "Winston" #assigning the value of the variable 'first_name' as "Winston"
<br> last_name = "Smith" #assigning the value of the variable 'last_name' as "Smith"
<br> print("Name:", first_name, last_name) #printing the assigned variables

> Concatenation : To join two strings we can use "+" operator to display a joined result of two or more strings. 
<br>For Example:
<br> first_name = "Winston"
<br> last_name = "Smith"
<br> print(first_name + last_name)

<br>Note: Concatenation can be done only on strings. To display different data type in same print method we have to use ',' comma.
<br>For Example:
<br> first_name = "Winston"
<br> print(first_name + 23)
<br> TypeError: can only concatenate str (not "int") to str
<br> Correct :  print(first_name , 23)

> New Line : To print new line inside print statements we can use '\n' 
<br>For Example:
<br> print("Hello\nWorld")

**Output Formatting**
