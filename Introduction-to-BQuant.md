Take Your First Steps in the Environment
(25-min Read)
By the end of this document, you will be able to:
### Contents
- [The Components of BQuant](#component-intro)
    - [The Jupyter Notebook](#intro-1-1)
    - [Python](#intro-1-2)
    - [Markdown & HTML](#intro-1-3)
    - [Bloomberg Query Language (BQL)](#intro-1-4)
    - [Python Libraries](#intro-1-5)
- [BQuant Project Flow](#project-flow)
- [Run Your First App](#first-app)

<a href="../Welcome.ipynb#welcome-top">&larr; Back to the Welcome Page</a>&emsp; | &emsp;
<a href="2 Python Basics.ipynb">Continue to Boot Camp: Python Basics &rarr;</a>

Describe the different components of the BQuant Environment
Navigate some of the basic functions of the BQuant window
Understand the typical development flow of a BQuant project
Build and run your first project in just 20 lines of code!

The Components of BQuant
Introduction
The BQuant Platform is composed of several technologies. Some are proprietary to Bloomberg, while others are "open-source," meaning that the project's source code is openly published and made freely available online. Each of these technological components serves an important function in the BQuant environment, and all are involved in building a successful project. You don't need to be an expert in all of BQuant's moving parts, but a general understanding of each component is crucial to developing on the platform.

There are 5 key components to the BQuant Platform listed in the table below. Click on their names or keep scrolling in this document to learn more about each one.

<br>
<table style="float: left;">
    <tr style="border-bottom: 1px solid #A4A5A4;">
        <th style="font-size: x-large; text-align: left; padding-left: 0px;">BQuant Component</th>
        <th style="font-size: x-large; border-left: 1px solid #A4A5A4; border-right: 1px solid #A4A5A4;">Development</th>
        <th style="font-size: x-large;">Purpose</th>
    </tr>
    <tr>
        <td><a href="#intro-1-1" style="color: orange; font-size: large;">1. Jupyter Notebook</a></td>
        <td style="font-size: large; text-align: center; border-left: 1px solid #A4A5A4; border-right: 1px solid #A4A5A4;">Open-Source</td>
        <td style="font-size: large; text-align: center;">The document that houses your BQuant project</td>
    </tr>
    <tr>
        <td><a href="#intro-1-2" style="color: orange; font-size: large;">2. Python</a></td>
        <td style="font-size: large; text-align: center; border-left: 1px solid #A4A5A4; border-right: 1px solid #A4A5A4;">Open-Source</td>
        <td style="font-size: large; text-align: center;">The programming language used to build BQuant projects</td>
    </tr>
    <tr>
        <td><a href="#intro-1-3" style="color: orange; font-size: large;">3. Markdown & HTML</a></td>
        <td style="font-size: large; text-align: center; border-left: 1px solid #A4A5A4; border-right: 1px solid #A4A5A4;">Open-Source</td>
        <td style="font-size: large; text-align: center;">Add descriptive text and structure to your project</td>
    </tr>
    <tr>
        <td><a href="#intro-1-4" style="color: orange; font-size: large;">4. Bloomberg Query Language (BQL)</a></td>
        <td style="font-size: large; text-align: center; border-left: 1px solid #A4A5A4; border-right: 1px solid #A4A5A4;">Proprietary</td>
        <td style="font-size: large; text-align: center;">Fetch and analyze data from Bloomberg</td>
    </tr>
    <tr>
        <td><a href="#intro-1-5" style="color: orange; font-size: large;">5. Python Libraries</a></td>
        <td style="font-size: large; text-align: center; border-left: 1px solid #A4A5A4; border-right: 1px solid #A4A5A4;">Open-Source & Proprietary</td>
        <td style="font-size: large; text-align: center;">Visualizations, analysis, etc.<br> Varies depending on the library</td>
    </tr>
</table>

<a id="intro-1-1"></a>
<h1><span style="color: orange;">The Jupyter Notebook</span></h1>
The heart of the BQuant Platform is the Jupyter Notebook, an open-source application that allows you to create and share your BQuant projects. The document you're reading right now is a Jupyter Notebook! These notebooks contain live code, visualizations, and narrative text, and are used heavily throughout the data science community. All Jupyter Notebooks have a ".ipynb" file extension.

Notebooks are divided into "cells," or blocks of code. As a developer, you can add or delete cells, rearrange their order, and change the type of code that appears in each cell. The text you're reading right now is in what's known as a "Markdown" cell, meaning that it contains descriptive text. Cells that aren't Markdown will be "Code" cells containing Python code to be run as part of your BQuant application.

To find out more:

You can find out more about Project Jupyter and the Jupyter Notebook at [jupyter.org](https://jupyter.org).

Fun fact: When gravitational waves were first detected in 2015, the research was published in a Jupyter Notebook! You can find a copy of the research [here](https://colab.research.google.com/github/losc-tutorial/Data_Guide/blob/master/Guide_Notebook.ipynb).

<a id="intro-1-2"></a>
<h1><span style="color: orange;">Python</span></h1>
Python is a popular programming language with applications ranging from web development, robotics, and data analysis. Python's syntax is relatively simple, making it much more readable and beginner-friendly than some other languages you may be familiar with.

In the context of the BQuant platform, Python is used to perform complex analyses, create visualizations, and build interactive applications. All the cells in your Jupyter Notebook will either contain Markdown/HTML for descriptive text, or Python code for everything else. If you're new to Python, don't worry! It's one of the easiest languages to learn, and Bloomberg has many resources to help get you started. This guide will cover the basic Python code you'll need to get your first apps off the ground.

To find out more:

Python is a HUGE topic. Developers can spend their whole careers in the language and still not know everything about it. The good news is that you don't need to be an expert in the langauge to use BQuant effectively. This training will give you an overview of the basics to get you started.

If you want to read more about the language, [python.org](https://python.org) is always a good place to start. While coding, if you run into an error message that you don't recognize, try Googling it! There's a good chance another developer out there has had the same issue and may have even answered your question on [StackOverflow](https://stackoverflow.com/questions/tagged/python).

Fun fact: NASA's Jet Propulsion Laboratory uses Python code to control the Mars rovers!

<a id="intro-1-3"></a>
<h1><span style="color: orange;">Markdown & HTML</span></h1>
HTML is an acronym standing for "Hyper Text Markup Language" and is the standard language for creating Web pages. HTML is ubiquitous on the Web - every website you've ever visited has rendered HTML to your browser. Markdown is a lightweight markup language with user-friendly syntax. For BQuant purposes, you can think of Markdown as a kind-of simplified version of HTML.

As you develop your Jupyter Notebooks, Markdown and HTML are handy tools for adding descriptive text and documenting your code. If you're already familiar with HTML, feel free to use it in your Markdown cells. You can even use in-line CSS styling to further customize the look and layout of your projects.

Markdown cells are typically followed by the Python cells that they describe, as in the example screenshot below.
<h4 style="color: orange;">Markdown & Python Example</h4>
<img src="https://i.postimg.cc/hP3Y4pLY/Capture.png">
To find out more:

Markdown features a user-friendly syntax and is incredibly easy to learn! Bookmark the [basic syntax guide](https://www.markdownguide.org/basic-syntax/) in your browser for future reference. Try experimenting with Markdown by adding some cells below this one. You can also double-click on any cell in this notebook to see the underlying HTML/Markdown that generates what appears on your screen.

<a id="intro-1-4"></a>
<h1><span style="color: orange;">Bloomberg Query Language (BQL)</span></h1>
You can't do data science without data. Enjoyable as they may be, Markdown and Python print statements can only get you so far in the BQuant environment. Every project you build will need data, and the Bloomberg Query Language ("BQL" for short) is the best way to retrieve, manipulate, and analyze data in BQuant. You can think of BQL as your access point to Bloomberg's wealth of information. Inside the BQuant environment, you will use BQL to send requests for information to Bloomberg servers and receive a packet of data in return.

BQL is analogous to a waiter in a restaurant. As a restaurant patron, you place an order with a waiter who then relays that order to the kitchen. The kitchen prepares your order, and when your meal is ready, the kitchen notifies the waiter who will then return to your table with the completed order in hand. Similarly, when you make a request in BQL, BQL will relay that request to Bloomberg servers that store the data. If there are no errors, the server will process your request and BQL will return the data to you.

<img style="margin: auto; max-width: 40%; height: auto;" src="https://i.postimg.cc/TPxJTD4S/BQL.png">

BQL offers a few key advantages to developers.

First, all the calculation and data processing is done at the server, meaning that you don't have to rely on the limited resources of your local computer to perform complex analyses.

Second, BQL handles several data munging processes that normally cause headaches for developers. For example, consider a scenario in which you need to analyze time series data for two datasets reported at different intervals - one set of data is reported on a daily basis while the other is reported weekly. Without BQL, you would need to write code to synchronize the timestamps before you could visualize the data. Thankfully, BQL handles discrepancies like these with minimal instruction from the user.

<img style="margin: auto; max-width: 40%; height: auto;" src="https://i.postimg.cc/YS1GqDWf/CODE1.png">

To find out more:

BQL is an important tool to leverage as you develop in the BQuant environment, but its syntax can be complex. The more you use BQL, the more familiar it will become, so don't be shy! For more example code snippets see our <a href="../exampleroot/1a54e18169d24618afc2226346108fb4/0 Welcome.ipynb">BQL Function & Universe Guide</a> in the "BQL Resources" section of the Example Projects.
<a id="intro-1-5"></a>
<h1><span style="color: orange;">Python Libraries</span></h1>
Python libraries are simply pre-written, reusable chunks of code stored in a separate file. You can write your own libraries if you wish, but more often you'll want to access libraries written by others to save yourself a lot of work. In the context of BQuant, you will use pre-built Python libraries for BQL requests, data analysis, visualizations, and more.

To access a Python library, simply write `import <insert library name>`. When starting a new project, it's good to get into the habit of importing all the libraries you'll need for the entire project in your first Python cell.

To find out more:

Most open-source libraries will have documentation available online. The most common libraries you'll use in BQuant may include:
   - <a href="../exampleroot/1a54e18169d24618afc2226346108fb4/0 Welcome.ipynb">bql</a> for retrieving data from Bloomberg
   - [pandas](https://pandas.pydata.org/docs/) for manipulating DataFrames, spreadsheet-like data structures with rows and columns
   - <a href="../exampleroot/341a99ff336b400695ccdd2b7212917d/0 Intro to ipydatagrid.ipynb">ipydatagrid</a> for displaying interactive tables in your apps
   - [ipywidgets](https://ipywidgets.readthedocs.io/en/latest/) for creating interactive buttons, dropdowns, and other widgets
   - <a href="../exampleroot/2f85317198594ff0a9f8bf6cb8898c3d/BQViz Basics.ipynb">bqviz</a> or a similar charting library to create stunning visualizations

---
<a id="project-flow"></a>
<h1>BQuant Project Flow<br><span style="color: orange;">5-Step Process for Developing Your Projects</span></h1>

Every project you develop in BQuant will follow the same basic 5-step process. Understanding the steps involved in development will help you build good programming habits and prevent you from getting lost in a sea of code as your projects become progressivly complex.

### 1. Setup Environment
First, import all the necessary libraries and create the BQL service object by calling `bq = bql.Service()`. While it's not required to import libraries at the top of the document, doing so will prevent you from trying to use a library before it's imported. Most Python developers import libraries at the top, so developing this habit will also make your code easier for others to understand. Avoid importing libraries you won't use. If you discover you need to import an additional library, simply add it to the first cell. Re-run this first cell if you add new libraries.

### 2. Get Data from Bloomberg using BQL
Once you have all the libraries your project needs, use BQL to fetch data from Bloomberg. This data will feed your analysis and populate any visualizations you create.

### 3. Additional Data Munging (if necessary)
Step 3 is not always necessary. It may be that the results of your BQL request are all that's needed to continue development. Occasionally, however, you may need to manipulate the DataFrame returned by BQL to reformat it before visualization or perform some additional analysis.

### 4. User Interface & Visualizations
A User Interface (UI) is what the end-user of your app will see. For some projects, the UI is just the Jupyter Notebook itself. For others, you may want the user to see a graphical display with charts, buttons, or other widgets while hiding the underlying code.

### 5. Simplify, Document, & Publish
Refactor any unnecessarily complex code. Finalize your project with code comments and Markdown cells to help others understand your project. Publish your app to your Terminal Launchpad or share with others at your firm.

---
<a id="first-app"></a>
<h1>Run Your First App!<br><span style="color: orange;">Build & Run a Simple Dashboard</span></h1>

<img style="margin: auto; max-width: 40%; height: auto;" src="https://i.postimg.cc/sDd2143T/CODE2.png">

<img style="margin: auto; max-width: 40%; height: auto;" src="https://i.postimg.cc/7P7HvJS0/CODE3.png">