Welcome to the BBG-Quant wiki!
Image
Introduction to BQuant
Take Your First Steps in the Environment
(25-min Read)
By the end of this document, you will be able to:

Describe the different components of the BQuant Environment
Navigate some of the basic functions of the BQuant window
Understand the typical development flow of a BQuant project
Build and run your first project in just 20 lines of code!
Contents
The Components of BQuant
The Jupyter Notebook
Python
Markdown & HTML
Bloomberg Query Language (BQL)
Python Libraries
BQuant Project Flow
Run Your First App
← Back to the Welcome Page  |   Continue to Boot Camp: Python Basics →


The Components of BQuant
Introduction
The BQuant Platform is composed of several technologies. Some are proprietary to Bloomberg, while others are "open-source," meaning that the project's source code is openly published and made freely available online. Each of these technological components serves an important function in the BQuant environment, and all are involved in building a successful project. You don't need to be an expert in all of BQuant's moving parts, but a general understanding of each component is crucial to developing on the platform.

There are 5 key components to the BQuant Platform listed in the table below. Click on their names or keep scrolling in this document to learn more about each one.


BQuant Component	Development	Purpose
1. Jupyter Notebook	Open-Source	The document that houses your BQuant project
2. Python	Open-Source	The programming language used to build BQuant projects
3. Markdown & HTML	Open-Source	Add descriptive text and structure to your project
4. Bloomberg Query Language (BQL)	Proprietary	Fetch and analyze data from Bloomberg
5. Python Libraries	Open-Source & Proprietary	Visualizations, analysis, etc.
Varies depending on the library
↑ Return to Top


The Jupyter Notebook
The heart of the BQuant Platform is the Jupyter Notebook, an open-source application that allows you to create and share your BQuant projects. The document you're reading right now is a Jupyter Notebook! These notebooks contain live code, visualizations, and narrative text, and are used heavily throughout the data science community. All Jupyter Notebooks have a ".ipynb" file extension.

Notebooks are divided into "cells," or blocks of code. As a developer, you can add or delete cells, rearrange their order, and change the type of code that appears in each cell. The text you're reading right now is in what's known as a "Markdown" cell, meaning that it contains descriptive text. Cells that aren't Markdown will be "Code" cells containing Python code to be run as part of your BQuant application.

✎ Try it out
Add and remove your first Jupyter Notebook cell by doing the following:

Click once on this text to select this Jupyter cell
Click the Image button in the toolbar to add a new Jupyter cell below this one
Delete the cell by right-clicking and selecting "Delete Cells"

Image
☞ To find out more:
You can find out more about Project Jupyter and the Jupyter Notebook at jupyter.org.

Fun fact: When gravitational waves were first detected in 2015, the research was published in a Jupyter Notebook! You can find a copy of the research here.

↑ Return to Top


Python
Python is a popular programming language with applications ranging from web development, robotics, and data analysis. Python's syntax is relatively simple, making it much more readable and beginner-friendly than some other languages you may be familiar with.

In the context of the BQuant platform, Python is used to perform complex analyses, create visualizations, and build interactive applications. All the cells in your Jupyter Notebook will either contain Markdown/HTML for descriptive text, or Python code for everything else. If you're new to Python, don't worry! It's one of the easiest languages to learn, and Bloomberg has many resources to help get you started. This guide will cover the basic Python code you'll need to get your first apps off the ground.

print("hello")
hello
✎ Try it out
Add your first Python cell and write your first line of code by doing the following:

Click once on this text to select this Jupyter cell
Click the Image button in the toolbar to add a new Jupyter cell below this one
The cell type should automatically be assigned to "Code," but if not, change the type to "Code" in the dropdown
Type print('Hello World!') in the cell. This is a simple "print" statement in Python that will output text to the screen
Use the Image button in the toolbar to run the cell and view your new creation!
Delete the cell if you want by right-clicking and selecting "Delete Cells"
Note that unlike Markdown cells, the Python code stays visible after you run the cell. This is one of the key features of Jupyter Notebooks: the ability to see both the code and the results simultaneously.

Image
☞ To find out more:
Python is a HUGE topic. Developers can spend their whole careers in the language and still not know everything about it. The good news is that you don't need to be an expert in the langauge to use BQuant effectively. This training will give you an overview of the basics to get you started.

If you want to read more about the language, python.org is always a good place to start. While coding, if you run into an error message that you don't recognize, try Googling it! There's a good chance another developer out there has had the same issue and may have even answered your question on StackOverflow.

Fun fact: NASA's Jet Propulsion Laboratory uses Python code to control the Mars rovers!

↑ Return to Top


Markdown & HTML
HTML is an acronym standing for "Hyper Text Markup Language" and is the standard language for creating Web pages. HTML is ubiquitous on the Web - every website you've ever visited has rendered HTML to your browser. Markdown is a lightweight markup language with user-friendly syntax. For BQuant purposes, you can think of Markdown as a kind-of simplified version of HTML.

As you develop your Jupyter Notebooks, Markdown and HTML are handy tools for adding descriptive text and documenting your code. If you're already familiar with HTML, feel free to use it in your Markdown cells. You can even use in-line CSS styling to further customize the look and layout of your projects.

Markdown cells are typically followed by the Python cells that they describe, as in the example screenshot below.

Markdown & Python Example
Image
✎ Try it out
Add and edit your first Markdown cell by doing the following:

Click once on this text to select this Jupyter cell
Click the Image button in the toolbar to add a new Jupyter cell below this one
Use the dropdown box in the tool bar to change the cell type to "Markdown"
Type # Hello World! in the cell. This will create a large heading in Markdown
Use the Image button in the toolbar or press Shift + Enter to run the cell and view your new creation!
Double click the cell to resume editing. Below your Markdown code, use HTML to produce the same heading by typing <h1>Hello World!</h1> and run the cell again.
Delete the cell if you want by right-clicking and selecting "Delete Cells"

Image
hello
☞ To find out more:
Markdown features a user-friendly syntax and is incredibly easy to learn! Bookmark the basic syntax guide in your browser for future reference. Try experimenting with Markdown by adding some cells below this one. You can also double-click on any cell in this notebook to see the underlying HTML/Markdown that generates what appears on your screen.

↑ Return to Top


Bloomberg Query Language (BQL)
You can't do data science without data. Enjoyable as they may be, Markdown and Python print statements can only get you so far in the BQuant environment. Every project you build will need data, and the Bloomberg Query Language ("BQL" for short) is the best way to retrieve, manipulate, and analyze data in BQuant. You can think of BQL as your access point to Bloomberg's wealth of information. Inside the BQuant environment, you will use BQL to send requests for information to Bloomberg servers and receive a packet of data in return.

BQL is analogous to a waiter in a restaurant. As a restaurant patron, you place an order with a waiter who then relays that order to the kitchen. The kitchen prepares your order, and when your meal is ready, the kitchen notifies the waiter who will then return to your table with the completed order in hand. Similarly, when you make a request in BQL, BQL will relay that request to Bloomberg servers that store the data. If there are no errors, the server will process your request and BQL will return the data to you.

Image
BQL offers a few key advantages to developers.

First, all the calculation and data processing is done at the server, meaning that you don't have to rely on the limited resources of your local computer to perform complex analyses.

Second, BQL handles several data munging processes that normally cause headaches for developers. For example, consider a scenario in which you need to analyze time series data for two datasets reported at different intervals - one set of data is reported on a daily basis while the other is reported weekly. Without BQL, you would need to write code to synchronize the timestamps before you could visualize the data. Thankfully, BQL handles discrepancies like these with minimal instruction from the user.

✎ Try it out
Click on the Python cell below and use the Image button to run it. The code will allow you to access BQL and retrieve the last 5 days of FTSE 100 prices.

For extra practice, add a new Python cell below this one and type the code you see below.

# Start up the BQL service
import bql
bq = bql.Service()   # <-- create BQL service object
​
# Establish the universe and data to request
universe = 'UKX Index'
prices = bq.data.px_last('-6D', '-0D').dropna()
​
# create the request object and execute
request = bql.Request(universe, {'Price': prices})
response = bq.execute(request)
​
# parse the response as a DataFrame and output to the screen
response[0].df()
DATE	CURRENCY	Price
ID			
UKX Index	2021-09-16	GBP	7027.48
UKX Index	2021-09-17	GBP	6963.64
UKX Index	2021-09-20	GBP	6903.91
UKX Index	2021-09-21	GBP	6980.98
UKX Index	2021-09-22	GBP	7061.91
☞ To find out more:
BQL is an important tool to leverage as you develop in the BQuant environment, but its syntax can be complex. The more you use BQL, the more familiar it will become, so don't be shy! For more example code snippets see our BQL Function & Universe Guide in the "BQL Resources" section of the Example Projects.

↑ Return to Top


Python Libraries
Python libraries are simply pre-written, reusable chunks of code stored in a separate file. You can write your own libraries if you wish, but more often you'll want to access libraries written by others to save yourself a lot of work. In the context of BQuant, you will use pre-built Python libraries for BQL requests, data analysis, visualizations, and more.

To access a Python library, simply write import <insert library name>. When starting a new project, it's good to get into the habit of importing all the libraries you'll need for the entire project in your first Python cell.

✎ Try it out
Click the Python cell below and use the Image button to run it. This code will access a library called "example_lib" and will run a function from that library called test_function. You can see the underlying Python code for this library here.

# import the library for use in this project
import example_lib
​
# run a function from the imported library
example_lib.test_function()

This text came from a library!

This text came from a library!

This text came from a library!

This text came from a library!

This text came from a library!
☞ To find out more:
Most open-source libraries will have documentation available online. The most common libraries you'll use in BQuant may include:

bql for retrieving data from Bloomberg
pandas for manipulating DataFrames, spreadsheet-like data structures with rows and columns
ipydatagrid for displaying interactive tables in your apps
ipywidgets for creating interactive buttons, dropdowns, and other widgets
bqviz or a similar charting library to create stunning visualizations
↑ Return to Top


BQuant Project Flow
5-Step Process for Developing Your Projects
Every project you develop in BQuant will follow the same basic 5-step process. Understanding the steps involved in development will help you build good programming habits and prevent you from getting lost in a sea of code as your projects become progressivly complex.

1. Setup Environment
First, import all the necessary libraries and create the BQL service object by calling bq = bql.Service(). While it's not required to import libraries at the top of the document, doing so will prevent you from trying to use a library before it's imported. Most Python developers import libraries at the top, so developing this habit will also make your code easier for others to understand. Avoid importing libraries you won't use. If you discover you need to import an additional library, simply add it to the first cell. Re-run this first cell if you add new libraries.

2. Get Data from Bloomberg using BQL
Once you have all the libraries your project needs, use BQL to fetch data from Bloomberg. This data will feed your analysis and populate any visualizations you create.

3. Additional Data Munging (if necessary)
Step 3 is not always necessary. It may be that the results of your BQL request are all that's needed to continue development. Occasionally, however, you may need to manipulate the DataFrame returned by BQL to reformat it before visualization or perform some additional analysis.

4. User Interface & Visualizations
A User Interface (UI) is what the end-user of your app will see. For some projects, the UI is just the Jupyter Notebook itself. For others, you may want the user to see a graphical display with charts, buttons, or other widgets while hiding the underlying code.

5. Simplify, Document, & Publish
Refactor any unnecessarily complex code. Finalize your project with code comments and Markdown cells to help others understand your project. Publish your app to your Terminal Launchpad or share with others at your firm.

↑ Return to Top


Run Your First App!
Build & Run a Simple Dashboard
Click on the cell below and use the Image button in the toolbar to run your first app! Once the chart is displayed, the user can hover over or click on the legend to filter to plot.

# Step 1: Setup Environment
# import the necessary Python libraries and setup the BQL service object
import bql
import bqviz
bq = bql.Service()    # <-- BQL service object
​
# Step 2: Get Data From Bloomberg using BQL
indices = ['US Index', 'DE Index', 'JP Index', 'GB Index', 'SG Index']
price_one_year_ago = bq.data.px_last('-1Y', '-1Y', fill='PREV')
ttm_prices = bq.data.px_last('-1Y', '0D', fill='PREV')
cumulative_rtn = ttm_prices / price_one_year_ago - 1
request = bql.Request(indices, {'Cumulative Return': cumulative_rtn})
response = bq.execute(request)
dataframe = response[0].df()
dataframe[0:10]
# Step 3: Additional Data Munging
# pivot the dataframe to get each index in its own column
dataframe = dataframe.reset_index().pivot(index='DATE', columns='ID', values='Cumulative Return')
​
# Step 4: User Interface & Visualizations
chart = bqviz.LinePlot(df=dataframe, title='TTM World Equity Markets')
chart.set_style()
chart.show()
​
Error displaying widget: model not found