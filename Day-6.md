**1.  We looked at everyone's wikis for a show and tell**
*  We looked at the google color picker, but then looked at the materialize css palette since that's what we are building our website on
*  Access the google color picker [here](https://www.google.com/search?q=color+picker&rlz=1C5CHFA_enCA896CA896&oq=color+picker&aqs=chrome.0.0l8.1269j0j7&sourceid=chrome&ie=UTF-8)
*  In the materialize color picker, there are a bunch of base colors and lots of darkened/lightened shades of that color
*  Access the materialize color picker [here](https://materializecss.com/color.html)
*  Reminder - this came up a lot - make sure to turn on GitHub pages so that the source is the master branch to publish your website to the web
*  Reminder to self - make sure to upload the image to my repository or the image will not show up on my website 

**2.  Started working in brackets**
*  opened index.html in brackets
*  review on subsections for html files - head and body
*  we will learn about a new section named "script" 
```
    <script>
    
    </script>
```
*  Just like how CSS is in the style tags, javascript is in this script tag
```
  <script>
    alert("hi i'm a popup");
  </script>
```
*  We learned about the alert tag, which makes a popup in your browser when you open the website (code for js above)
```
  <script>
    alert("hi i'm a popup");
    alert("hi i'm a popup");
  </script>
```
*  When there are multiple alerts, there are multiple popups that come one to the next 
*  Javascript is sequential, meaning it goes one line to the next
```
    <script>
        name = "Denise";    
        alert("hi i'm a popup" + name);
    
    </script>
```
*  We then created a variable named "name" and called it Denise. So, when I wrote "name" in the alert, it displayed Denise.
*  We also added strings above, which is called string concatenation
*  See notes below for storing different types of information
```
    <script>
        name = "Denise";    
        alert("hi i'm a popup" + name);
    
        age = 15 // we are storing an integer in this variable
        pi = 3.14 // we are storing a float (fractional number) in this variable
        isOld = false; 
    </script>
```