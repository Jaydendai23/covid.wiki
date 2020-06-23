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
*  this helps the website load much more quickly since there is less data to load
*  Reminder on loops: there are three parts - 1) counter 2) loop condition 3 increment or decrement (this is my loop from my code)*
```
            for (i=0; i<5;i++) {
                myhtml = myhtml + "<li class='collection-item avatar'>";
                myhtml = myhtml + "<i class='material-icons circle'>folder</i>"
                myhtml = myhtml + "<b>" + data[i]['pname'] + "</b><br>";
                myhtml = myhtml + data[i]['confirmed'] + "</li>";
            }
```
*  Finally, I copied over an if statement into my code (so that if there is no city name then there will be the country name displayed)
```
                if (data[i]['pname'] == "") {
                    myhtml = myhtml + "<b>" + data[i]['cname'] + "</b><br>";
                } else {
                    myhtml = myhtml + "<b>" + data[i]['pname'] + ", " + data[i]['cname'] + "</b><br>";
                }
```

**4.  Learning to map**
*  We copied this code: from the [leaflet website](https://leafletjs.com/download.html)
```
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.6.0/dist/leaflet.css"
      integrity="sha512-xwE/Az9zrjBIphAcBb3F6JVqxf46+CDLwfLMHloNu6KEQCAWi6HcDUbeOfBIptF7tcCzusKFjFw2yuvEpDL9wQ=="
      crossorigin=""/>
    <script src="https://unpkg.com/leaflet@1.6.0/dist/leaflet.js"
      integrity="sha512-gZwIG9x3wUXg2hdXF6+rVkLF/0Vi9U8D2Ntg4Ga5I5BZpVkVxlJWbSQtXPSiUTtC0TjtGOmxa1AJPuV0CPthew=="
      crossorigin=""></script>
```
*  We then visited [this site](https://maptimeboston.github.io/leaflet-intro/) to copy this code into our body:
```
 <div id="map" style="height:500px;"></div>
```
*  Then, we visited [this site](https://maptimeboston.github.io/leaflet-intro/) and copied this script code:
```
<script>

  // initialize the map
  var map = L.map('map').setView([42.35, -71.08], 13);

  // load a tile layer
  L.tileLayer('http://tiles.mapc.org/basemap/{z}/{x}/{y}.png',
    {
      attribution: 'Tiles by <a href="http://mapc.org">MAPC</a>, Data by <a href="http://mass.gov/mgis">MassGIS</a>',
      maxZoom: 17,
      minZoom: 9
    }).addTo(map);

</script>
```
*   We then took a look of basemaps [here](https://carto.com/help/building-maps/basemap-list/), and copied [this url](https://{s}.basemaps.cartocdn.com/rastertiles/light_nolabels/{z}/{x}/{y}.png) into the the basemaps part of my code instead of the mass. basemap from before
```
L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/light_nolabels/{z}/{x}/{y}.png'
```