<a></a>
<div style="border-radius: 10px; border: 1px solid #0F9CF5; background-color: #232323; white-space: nowrap;">
    <p style="margin-top: -10px; margin-bottom: 0px; margin-left: 10px; font-size: 1.15em; padding: 10px; overflow: hidden;">
        <span style="color: orange; font-size: 2em;">&#9432;  </span>
        Click the <span style="color: orange;">Run All</span> <img style="max-height: 1.5em; border: 1px solid orange;" src="../img/Controls/RunAll.png" /> button in the toolbar above to run the code in this notebook 
    </p>
</div>
<a></a>
<div style="border-radius: 10px; border: 1px solid #0F9CF5; background-color: #232323; white-space: nowrap;">
    <p style="margin-top: -10px; margin-bottom: 0px; margin-left: 10px; font-size: 1.15em; padding: 10px; overflow: hidden;">
        <span style="color: orange; font-size: 2em;">&#9432;  </span>
        Click the <span style="color: orange;">Run All</span> <img style="max-height: 1.5em; border: 1px solid orange;" src="../img/Controls/RunAll.png" /> button in the toolbar above to run the code in this notebook 
    </p>
</div>
By the end of this document, you will be able to:
1. Describe the different components of the BQuant Environment
1. Navigate some of the basic functions of the BQuant window
1. Understand the typical development flow of a BQuant project
1. Build and run your first project in just 20 lines of code!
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
---
<a id="component-intro"></a>
<h1>The Components of BQuant<br><span style="color: orange;">Introduction</span></h1>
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
