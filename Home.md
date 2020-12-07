**Division with the number**

/     - Is used to divide a number and give the result with decimals
        For eg:    10 /  3 = 3.33

//    - Is  used to divide a number and give the result without decimals
        For eg:    10 // 3 = 3

%     - Is used for the reminder. 
        For eg:    10 % 3 = 1


**Strings**

> Both “ “ & ‘ ‘ are used to denote the strings
> We can use either of them like
    String1 = “Hello World”
    String2 = ‘Hello World’
Here both the strings give the same output
> If we are using “ “ as string denotation, we can use ‘ ‘ in the sentence
    For eg: String3 = ‘ He said “You are a good man” to me’
        String4 = “ His wished me ‘Good Night’ before leaving.”
> We can add two strings together
    For eg: String5 = “Rahul”
        String6 = “My name is ”
    print(String6 + String5)
        >>> My name is Rahul
> We can’t add an integer to the sting 
    Integer1 = 54
    String7 = “ My age is “
    print(String7 + Integer1)
    >>> ERROR
    ------
To add them we need to convert the integer to the string
    Integer2 = 78
    Int_to_str = str(Integer2)    -OR-    int_to str = “72”
    print(String7 + Int_to_str)
    >>>My age is 78
> To write the multi line string OR to add comments we can use
    “””
    My name is Raj.
    I Love Simran.
    Palat Palat Palat
    “””

