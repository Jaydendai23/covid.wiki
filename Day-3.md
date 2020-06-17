**1. Discussion of Wikis and completion**
*  How to insert code into wiki? Put backwards single quotes around the code. 
```
<html>
<h1>Home Page</h1>
</html>
```
*  Example above
*  Look at leaders on Gameof5, and see what comments have been given to us [Click Here](https://gameof5.com/d.html#!/?teacher=9KXHxUezF3PDUdZgoG4optm4p6V2&cname=SummerCovid)

**2. Quiz**
*  I got the last question wrong, which was "Access 2nd element in a list using an index." I chose list[2], while the real answer was list[1]. 
*  The reason I got it wrong was because I forgot that indexes start at 0, but I will remember now
*  View quiz results [Here](https://docs.google.com/forms/d/e/1FAIpQLSfAgXG1FgG7nOAl7Zl1DdZCDLpjOA4geK5YjK8w60iAIAcMJA/viewscore?sid=7b1fab66fb2d322f&vc=0&c=0&w=1&token=LJSbw3IBAAA.WHsRCmqwzacrHM76eiFqOA.55sYxl4Uz8OOIZqoEJ3Bxw&viewscore=AE0zAgCV6BrnRPgGVD2itSfFbolE68dloUYahoPep6Op)

**3.  Download brackets or any other code editor such as Sublimetext**
*  Find the download link [here](http://brackets.io/)
*  We will use brackets to create our webpage

**4.  Begin using brackets**
*  Open work folder where we will be finding and saving our code
*  Immediately, the code pieces that we worked in the past few days will show up in the editor
*  Brackets = IDE, which is Integrated Development Environment
*  This gives us several benefits such as access to files, line numbering, and code completion (this means that it will give you suggestions for code elements when you type)
*  Alternatively, you can use textedit or notepad (for pc), and choose plain text for the format to write code

**5.  Watched video to learn about web programming**
*  Learned about HTML, CSS, and Javascript, and their role in the internet
*  All websites use the three types of code for a complete website
*  HTML is the builder (hypertext markup language) 
*  CSS is the artist (cascading style sheets)
*  Javascript is the wizard
*  HTML creates all the content and organization of the content (for example adding images and text with no styling)
*  CSS styles the content created in HTML so that the website looks visually appealing (adding things like backgrounds, centering text, fonts, and more)
*  Javascript adds functionality to a website so that the user can interact with your website (however, javascript is the programming language of the web so it can really only be effective online, giving it some limitations)
*  We then came together to talk about a summary of the information we learned about in the video

**6.  Creating new code files**
*  First, create an .html file that is saved in my work folder
*  HTML files are opened in web browsers as default (for example, when I open an HTML file, it opens in Chrome)
*  We named the .HTML file "index" because index usually means the home page of a website (we looked at examples on the cnn and cbc websites)
*  In HTML, always start with:
```
<html>

</html>
```
*  Next, add head and body tags which are also parts of an HTML website. We indent on the body and head tags to stay organised
```
<html>
    <head>
    </head>
    <body>
    </body>
</html>
```
*  After, we added the title tag which is what shows up on the tab in a web browser. We again indent to show that the title tag is part of the head tag.
```
<html>
    <head>
        <title>Covid19 Data</title>
    </head>
    <body>
    </body>
</html>
```
*  Then, we added an h1 tag in the body section which is a heading text on the website. 
```
<html>
    <head>
        <title>Covid19 Data</title>
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
    </body>
</html>
```
*  We then created a p tag which makes a paragraph
```
<html>
    <head>
        <title>Covid19 Data</title>
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
    </body>
</html>
```
*  Learned how to create a very important tag named the anchor tag, which helps link to other websites
```
<html>
    <head>
        <title>Covid19 Data</title>
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com">Click Here for Youtube</a>
    </body>
</html>
```
*  Then, we changed the target to _blank which means the link opens in a new tab
```
<html>
    <head>
        <title>Covid19 Data</title>
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a>
    </body>
</html>
```
*  We learned about the image tag which does not have a closing tag. This tag is used to get images from either the internet or from your local computer. In this example, the image is sourced from my computer.
```
<html>
    <head>
        <title>Covid19 Data</title>
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a>
        <img src="pikachu.jpg">
    </body>
</html>
```
*  the break tag helps to act as an "enter" button, so that there is a break between elements
```
<html>
    <head>
        <title>Covid19 Data</title>
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg">
    </body>
</html>
```
**7.  Creating CSS styling in out HTML document**
*  We created a style tag in the head of our HTML document
```
<html>
    <head>
        <title>Covid19 Data</title>
        
        <style>
        </style>
        
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg">
    </body>
</html>
```
*  We added font changes by using the font-family element
```
<html>
    <head>
        <title>Covid19 Data</title>
        
        <style>
            body{
                font-family: sans-serif;
            }
        </style>
        
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg">
    </body>
</html>
```
*  Changed the colors of the body using the color element
```
<html>
    <head>
        <title>Covid19 Data</title>
        
        <style>
            body{
                font-family: sans-serif;
                color: aquamarine;
            }
        </style>
        
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg">
    </body>
</html>
```
*  Changed the size of our image using inline styling
```
<html>
    <head>
        <title>Covid19 Data</title>
        
        <style>
            body{
                font-family: sans-serif;
                color: aquamarine;
            }
        </style>
        
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg" style="width:300px;">
    </body>
</html>
```
*  used the padding element to create spaces next to the image
```
<html>
    <head>
        <title>Covid19 Data</title>
        
        <style>
            body{
                font-family: sans-serif;
                color: aquamarine;
                margin: 40px;
            }
        </style>
        
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg" style="width:300px; padding:20px">
    </body>
</html>
```
*  Created a container class which can affect certain elements in HTML. In my case, I changed my p tag
```
<html>
    <head>
        <title>Covid19 Data</title>
        
        <style>
            body{
                font-family: sans-serif;
                color: aquamarine;
                margin: 40px;
            }
            .container{
                background-color: hotpink;
            }
        </style>
        
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p class="container">This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg" style="width:300px; padding:20px">
    </body>
</html>
```
