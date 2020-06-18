**1. Review of Gameof5**
*  Find Gameof5 [Here](https://gameof5.com/d.html#!/?teacher=9KXHxUezF3PDUdZgoG4optm4p6V2&cname=SummerCovid)
*  In Gameof5 click on the bars of xp points to find what comments teachers have given

**2. Wiki check**
* Include lots of code snippets and details so that wikis are easier to follow

**3. Summary of what to do today**
*  Will learn about materialize CSS 
*  This will help us make websites that look like pieces of google software

**4.  Quiz**
*  Focused on elements of CSS and HTML
*  Received full score (8/8)
*  Find full results [here](https://docs.google.com/forms/d/e/1FAIpQLSfH_t_4oFrz7uU2QH-ljN7j1nlB1soXeApi23Ad6aIVQVwJxA/viewscore?sid=23880eb9e8b497d6&vc=0&c=0&w=1&token=qxC6yHIBAAA.WHsRCmqwzacrHM76eiFqOA.KjFiMGtu3smY1nFbMovNfA&viewscore=AE0zAgBwDt-F2oTQ7TMYHsCqiJilQ1sLt39igVAAnB1k)

**5.  Quiz Notes**
*  Usually try not to use inline CSS as it is a "quick and dirt" type of thing
*  Inline CSS makes your code ugly
*  there are practically infinite class names
*  Internal CSS is code placed within style tags (example provided below)
```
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
```
*  Use the class property within an HTML tag to affect the contents of the tag (example below)
```
<p class="container">This website will provide Covid19 Data</p>
```
*  To remember: img tags do NOT have a closing tag, just an opening tag
```
<img src="pikachu.jpg">
```
*  The anchor tag is used to introduce a hyperlink to your website
```
<a href="youtube.com" target="_blank">Click Here for Youtube</a>
```
*  Off topic note: http is a set of rules that allows information to be sent over the internet (When there is a "s" after the http, it means that the connection is secure and encrypted meaning your data is safer)
*  HTTP stands for hyper text transfer protocol

**6.  Google Material Design**
*  Gameof5 is built using google's material design, and so is gmail and a bunch of other google services
*  Google has a set of design rules that tells the employees how their software should look
*  Looks very simplistic, using lots of blocky colors in dynamic shapes
*  Colors fit very well with what the content is
*  All google websites use Roboto - it is google's font (it is sans serif and looks a bit like arial)
*  FABs are used across google services and increase functionality
*  Google design is made to have layers (for example buttons on top of a flat layer)
*  Google design is inspired by layered paper - there are flat shapes on top of other flat shapes and this creates depth
*  Our own webpages will be inspired by google material design
*  We will learn how to use materialize CSS to make ourselves more efficient in coding

**7.  Learning about how to use materialize CSS**
*  Visit [here](https://materializecss.com/) to access the homepage for materialize CSS
*  Then, open the index.html code we created last day in Brackets
*  Copy the content in the box labelled CDN [here](https://materializecss.com/getting-started.html)
*  CDN (content delivery network) is a web server that has all the files you need for Materialize
*  We copy the CDN into our code to access the needed CSS and Javascript for our website like so
```
<html>
    <head>
        <title>Covid19 Data</title>
        <link rel="stylesheet" 
         href="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/css/materialize.min.css">
        <script 
         src="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/js/materialize.min.js">
        </script> 
    </head>
    <body>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg">
    </body>
</html>
```
*  To overwrite the CSS from Materialize CSS, just make a style tag and add your own CSS code (example of style tags overwriting the CSS below)
```
<style>
            body{
                font-family: sans-serif;
</style>
```
*  There are lots of components you can add to your website - find them [here](https://materializecss.com/badges.html)
*  Add a nav bar by copying code from the website right into the index.html file's body tags (find the copied code [here](https://materializecss.com/navbar.html))
```
<html>
    <head>
        <title>Covid19 Data</title>
        <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/css/materialize.min.css">
        <script src="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/js/materialize.min.js"></script> 
    </head>
    <body>
        <nav>
            <div class="nav-wrapper">
              <a href="#" class="brand-logo">Logo</a>
              <ul id="nav-mobile" class="right hide-on-med-and-down">
                <li><a href="sass.html">Sass</a></li>
                <li><a href="badges.html">Components</a></li>
                <li><a href="collapsible.html">JavaScript</a></li>
              </ul>
            </div>
        </nav>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg">
    </body>
</html>
```
*  Since I found the logo component of the code to be too close to the left side of the screen, I added a padding to the left of the component
```
  <style>
            .nav-wrapper{
                padding-left: 20px;
            }
  </style>
```
*  We then tried to replace the logo text with an actual icon by copying another piece of code into our index.html code's head tags (find copied code [here](https://materializecss.com/icons.html))
```
 <head>
        <title>Covid19 Data</title>
        <link rel="stylesheet" 
        href="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/css/materialize.min.css">
        <script src="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/js/materialize.min.js"></script> 
        <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
 </head>
```
*  I had to replace the text with this code to create a logo instead of the text (In this case, the logo was an android logo)
```
<i class="large material-icons">android</i>
```
*  I then learned how to create my own custom logo by inserting an image src instead of the above code
```
 <body>
        <nav>
            <div class="nav-wrapper">
              <a href="#" class="brand-logo"><img src = "skull.svg" style="width:40px;"></a>
              <ul id="nav-mobile" class="right hide-on-med-and-down">
                <li><a href="sass.html">Sass</a></li>
                <li><a href="badges.html">Components</a></li>
                <li><a href="collapsible.html">JavaScript</a></li>
              </ul>
            </div>
        </nav>
        <h1>Covid-19 Dashboard</h1>
        <p>This website will provide Covid19 Data</p>
        <a href="youtube.com" target="_blank">Click Here for Youtube</a><br>
        <img src="pikachu.jpg">
 </body>
```