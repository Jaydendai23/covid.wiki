**1. Review of lesson plan**
*  Create a wiki together - focused on javascript
*  Review the makelist function created last class
*  Try to use leaflet to make free maps
*  Play with base-maps

**2.  Review day 6**

**Notes:**
*  First off, I already made a day 6 wiki that can be found [here](https://github.com/Jaydendai23/covid/wiki/Day-6)
*  However, the general notes from the class made wiki are below:

**Review in class:**
*  Javascript is only used in a browser, and only within the <script></script> tags
*  Javascript is a programming language for the world wide web
*  Below are examples of data types in javascript
```
name = "Daniel" // this is a string because it is between the quotes
age = "13" // this is also a string

age = 13 // this is an integer which is a whole number

pi = 3.14 // this is a float or a fraction

isOld = false; // this is a boolean because it says true or false

data = ['joe','bob','jack']; // this is an array data type which is a collection of different elements
data [0] // index values start at 0, so jack is data[2] even though there are three elements
```
*  you can use conditions to evaluate situations to change the flow of programs
*  In the below program, if the variable x is larger than 0, then there will be a message in the console saying "gt"
*  If the variable is less, there will be a message in the console saying less than
```
x=5
if(x>0){
  console.log("gt");
} else if (x<0){
  console.log("lt");
}
```
*  To create a function, use this code:
```
function functionname() {code}
``` 
**3. Starting to code**
*  we linked the javascript data we made before using this code:
```
    <script src = "06-15-2020.js"></script>
```
*  The data was in a JSON format so that it can be processed in our code
*  Since the data was in a variable named "data", it was put into my website instead of the short data we had from before
*  Then, I changed the looping condition from the full length to just 5
```
    <script>
        
        makelist();
        
        function makelist() {
            
            //data = [{pname:"NYC",cname:"USA",conf:218000},{pname:"Moscow",cname:"Russia",conf:212000},{pname:"Sao 
            Paulo",cname:"Brazil",conf:100000}];
            
            mylist = document.getElementById("mylist");
            
            myhtml = "<ul class='collection'>";
            for (i=0; i<data.length;i++) {
                myhtml = myhtml + "<li class='collection-item avatar'>";
                myhtml = myhtml + "<i class='material-icons circle'>folder</i>"
                myhtml = myhtml + "<b>" + data[i]['pname'] + "</b><br>";
                myhtml = myhtml + data[i]['confirmed'] + "</li>";
            }
            myhtml = myhtml + "</ul>";
            
            mylist.innerHTML = myhtml;
            
        }
        
    </script>
```
```
    <script>
        
        makelist();
        
        function makelist() {
            
            //data = [{pname:"NYC",cname:"USA",conf:218000},{pname:"Moscow",cname:"Russia",conf:212000},{pname:"Sao 
            Paulo",cname:"Brazil",conf:100000}];
            
            mylist = document.getElementById("mylist");
            
            myhtml = "<ul class='collection'>";
            for (i=0; i<5;i++) {
                myhtml = myhtml + "<li class='collection-item avatar'>";
                myhtml = myhtml + "<i class='material-icons circle'>folder</i>"
                myhtml = myhtml + "<b>" + data[i]['pname'] + "</b><br>";
                myhtml = myhtml + data[i]['confirmed'] + "</li>";
            }
            myhtml = myhtml + "</ul>";
            
            mylist.innerHTML = myhtml;
            
        }
        
    </script>
```