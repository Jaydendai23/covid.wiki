**1.  We looked at everyone's wikis for a show and tell**
*  We looked at the google color picker, but then looked at the materialize css palette since that's what we are building our website on
*  Access the google color picker [here](https://www.google.com/search?q=color+picker&rlz=1C5CHFA_enCA896CA896&oq=color+picker&aqs=chrome.0.0l8.1269j0j7&sourceid=chrome&ie=UTF-8)
*  In the materialize color picker, there are a bunch of base colors and lots of darkened/lightened shades of that color
*  Access the materialize color picker [here](https://materializecss.com/color.html)
*  Reminder - this came up a lot - make sure to turn on GitHub pages so that the source is the master branch to publish your website to the web
*  Reminder to self - make sure to upload the image to my repository or the image will not show up on my website 

**2.  Started learning javascript in brackets**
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

        age = 15 // we are storing an integer in this variable
        pi = 3.14 // we are storing a float (fractional number) in this variable
        isOld = false; // we are storing a boolean (a true or false) in this variable

    </script>
```
*  Interesting note - booleans were named after George Boule, a french mathematician
*  Next, we tried to do simple algebra using a program:
```
    <script>

        x =  (1/3)*10234 + (54664-2452)
        alert(x);

    </script>
```
*  Humans would never be able to do this calculation quickly in their minds, but browsers can do this in the blink of an eye
*  The calculations done by the program also follow the rules of BEDMAS (order of operations)
*  = means assigning a value to a variable, but remember that == means equalities
*  / means dividing, * means multiplication, and < > means smaller/larger than
*  Next, we tried to make an if/else if/else program to display different messages based on the calculation we just did
```
    <script>

        x =  (1/3)*10234 + (54664-2452)

        if (x>0){
            alert("gt");
        } else if (x<0){
            alert("lt");
        } else {
            alert("it is 0");
        }

    </script>
```
*  After that, we tried to make a "for" loop
```
            for (i=0;i<3;i++){
            alert("gt");    
            }
```
*  This makes the alert saying "gt" come up three times 

**3.  Creating a list in our website**
*  We created an id called mylist
```
 <div class="col s12 m3 l3 yellow" id="mylist"></div>
```
*  ids are used to name div tags 
*  Next, we made a function with the name makelist:
```
        function makelist() {
            
        }
```
*  When creating a function, make sure to have the () at the end of the function name
*  Just like other js elements, the function element is opened using a curly bracket and closed using a curly bracket
*  Next, we created a variable with the name "data" which stores city values for coronavirus in JSON format
```
        function makelist() {
            data = [{pname:"NYC",cname:"USA",conf:218000},{pname:"Moscow",cname:"Russia",conf:212000}, {pname:"Sao 
            Paulo",cname:"Brazil;",conf:100000}]
        }
```
*  We then grabbed the id from before:
```
        function makelist() {
            data = [{pname:"NYC",cname:"USA",conf:218000},{pname:"Moscow",cname:"Russia",conf:212000}, {pname:"Sao 
            Paulo",cname:"Brazil;",conf:100000}]
            
            mylist = document.getElementById("mylist");
        }
```
*  Finally, we wrote this code to finish off the process. This way, we made a list on the right hand of the screen with the data we made up before.
```
            myhtml = "<ul class='collection'>";
            for (i=0; i<data.length;i++) {
                myhtml = myhtml + "<li class='collection-item avatar'>";
                myhtml = myhtml + "<i class='material-icons circle'>folder</i>"
                myhtml = myhtml + "<b>" + data[i]['pname'] + "</b><br>";
                myhtml = myhtml + data[i]['conf'] + "</li>";
            }
            myhtml = myhtml + "</ul>";
            
            mylist.innerHTML = myhtml;
```