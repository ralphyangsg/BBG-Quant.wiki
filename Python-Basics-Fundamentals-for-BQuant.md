By the end of this document, you will be able to:
1. Describe 5 of the most common Data Types used in Python programming
1. Declare a variable and manipulate it with an operator
1. Automate IF &rarr; THEN decisions with Conditionals
1. Automate iterative tasks with Loops
1. Define and deploy a Python function

### Contents
- [Introduction](#python-intro)
- [Data Types](#data-typ)
    - [Strings](#data-str)
    - [Number Types](#data-num)
    - [Booleans](#data-bool)
    - [Sequence Types](#data-seq)
    - [Dictionaries](#data-dict)
- [Variables & Operators](#variab-ops)
- [Conditional Statements](#conditionals)
- [Loops](#loops)
- [Functions](#func)
- [Code Comments](#comments)

<a href="1 Intro to BQuant.ipynb">&larr; Back to Intro to BQuant</a>&emsp; | &emsp;
<a href="3 BQL Basics.ipynb">Continue to Boot Camp: BQL Basics &rarr;</a>

---
<a id="python-intro"></a>
<h1>Python Programming Basics<br><span style="color: orange;">Introduction</span></h1>
Python is one of the world's most ubiquitous programming languages. Its openness and readable syntax has led to the language's widespread adoption in fields ranging from web development, robotics, game development, and data science. In BQuant, you will use Python to maniuplate data, create visualizations, automate tasks, and build amazing interactive dashboards. 

This notebook will guide you through the very basics of the language. Note that these are only your first steps; this guide is NOT a comprehensive overview of everything you'll need to know about Python. No single resource will provide you with solutions to every question you'll have or every problem you'll encounter. Any developer, regardless of experience level, needs to understand where to go when they get stuck. Here are some external resources that may help when your code produces unexpected errors.

   - [Python Language Documentation](https://docs.python.org/3/) - for general questions about the Python Language
   - [Stack Overflow](https://stackoverflow.com/questions/tagged/python) - for consulting with other developers that have encountered your problem in the past
   - Library Documentation - If you are having trouble with a particular Python library, check online for the library's documentation. For example, here is a link to the [pandas library documentation](https://pandas.pydata.org/docs/)
   - [Google](https://www.google.com) - when all else fails &#128578;
   
The key in learning to program is not to give up. Even the most experienced developers make silly mistakes sometimes. Find help when you get stuck, and stick with it! After you build your first app, you'll be amazed by how far you've come.

---
<a id="data-typ"></a>
<h1>Python Data Types<br><span style="color: orange;">Introduction</span></h1>

While programming in Python, you'll work with several different types of data. A person's name ( <span style="color: #FAD800;">"Jane Doe"</span> ) is a type of data, but not the same type as their age ( <span style="color: #7DCEA0">35</span> ). The person's age is a different type of data than their height ( <span style="color: #3DB1FE">1.6 meters</span> ), which is a different type than whether or not they hold a university degree ( <span style="color: #BB8FCE;">True/False</span>). All of these pieces of data may be necessary descriptors even though they fall into different classifications.

   - <code style="background-color: transparent; color: #FAD800;">strings</code> - text data &emsp;( name: <span style="color: #FAD800;">"Jane Doe"</span> )
   - <code style="background-color: transparent; color: #7DCEA0;">integers</code> - whole numbers &emsp;( age: <span style="color: #7DCEA0">35</span> )
   - <code style="background-color: transparent; color: #3DB1FE;">floats</code> - floating decimal points &emsp;( height: <span style="color: #3DB1FE">1.6 meters</span> )
   - <code style="background-color: transparent; color: #BB8FCE;">booleans</code> - binary &emsp;( degree: <span style="color: #BB8FCE;">True/False</span> )
   
The examples below will discuss these and more.

<a id="data-str"></a>
<h1><span style="color: orange;">Strings</span></h1>

Strings are textual data. Python allows you to declare strings using single or double quotes. Simply surround your string with either <span style="color: #FAD800;">' '</span> or <span style="color: #FAD800;">" "</span>. The ability to use both types allows you to include the other inside the string. This is especially useful when your string includes an apostrophe, for example.

```
# Run this cell with the Run button in the Jupyter toolbar
# string in single quotes
print('Single-quoted String')

# string in double-quotes
print("Double-quoted String")

# double quote string with a single quote inside
print("This string's got an apostrophe")

# single quote string with a double quote inside
print('Python says "hello!"')
```