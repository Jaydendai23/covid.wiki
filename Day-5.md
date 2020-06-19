**1.  Wiki Check**
*  Review on wiki contents on last day: Learning how to use materialize CSS to create websites that look like pieces of google software
*  Review on good wikis from last day
*  Maybe try to add headers under numbers, and add dividing lines (note to self)

**2.  Review on today's goal**
*  Today we will try to put our webpages onto github
*  This will help us access our websites through a URL

**3.  Quiz**
*  The quiz was focused on elements of CSS and how to link different pieces of code together
*  Received perfect score of 8

**4.  Quiz Notes**
*  Use the link tag to get external CSS
*  Use the script tag to link to external Javascript
```
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/css/materialize.min.css">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/materialize/1.0.0/js/materialize.min.js"></script> 
```
*  Material Design is Google's design guidelines
*  To define a class use . then the name of the class
```
 .nav-wrapper{
                padding-left: 20px;
 }
```
*  You can overwrite external CSS using inline or internal CSS (in the below example I changed the external CSS for the nav-wrapper class)
```
        <style>
            .nav-wrapper{
                padding-left: 20px;
            }
        </style>
        
    </head>
    <body>
        <nav>
            <div class="nav-wrapper">
              <a href="#" class="brand-logo"><i class="large material-icons">android</i></a>
              <ul id="nav-mobile" class="right hide-on-med-and-down">
                <li><a href="sass.html">Sass</a></li>
                <li><a href="badges.html">Components</a></li>
                <li><a href="collapsible.html">JavaScript</a></li>
              </ul>
            </div>
        </nav>
```
*  The materialize grid has 12 possible columns
*  The grid will change depending on screen size, which helps for versatility between devices
*  The grid allows you to specify how to layout your webpage
```
        <div class="row">
          <div class="col s12 m3 l3 red">6-columns (one-half)</div>
          <div class="col s12 m6 l6 orange">6-columns (one-half)</div>
          <div class="col s12 m3 l3 yellow">6-columns (one-half)</div>
        </div>
```
*  To use materialize icons, use the below code (the icon used below is the large android logo)
```
<i class="large material-icons">android</i>
```

**5.  Learning About Github Pages**
*  Github pages helps us share our repositories with the world
*  Start with going to the settings of your repository and scroll down to "Github Pages" (find the link [here](https://github.com/Jaydendai23/covid/settings))
*  Change "Source" to master branch and copy the link into a new tab - this is where the website will be found
*  I had an issue where the website would not be found at jaydendai23.github.io/covid/
*  This was solved by adding index.html/ at the end of the link 
*  Side-note: you can make sub-branches of your code for people to edit on together
*  Side-note: you can purchase domains and use Github to link your content to that domain

**1. Making a Nice List**
*  Visit the materializeCSS website [here](https://materializecss.com/)
*  Go to components then [collections](https://materializecss.com/collections.html)
*  Scroll down to the "avatar" content and copy the content
*  Paste the code into the "list" part of the grid instead of text
```
          <div class="col s12 m3 l3">
              <ul class="collection">
                <li class="collection-item avatar">
                  <img src="pikachu.jpg" alt="" class="circle">
                  <span class="title">Title</span>
                  <p>First Line <br>
                     Second Line
                  </p>
                  <a href="#!" class="secondary-content"><i class="material-icons">grade</i></a>
                </li>
                <li class="collection-item avatar">
                  <i class="material-icons circle">folder</i>
                  <span class="title">Title</span>
                  <p>First Line <br>
                     Second Line
                  </p>
                  <a href="#!" class="secondary-content"><i class="material-icons">grade</i></a>
                </li>
                <li class="collection-item avatar">
                  <i class="material-icons circle green">insert_chart</i>
                  <span class="title">Title</span>
                  <p>First Line <br>
                     Second Line
                  </p>
                  <a href="#!" class="secondary-content"><i class="material-icons">grade</i></a>
                </li>
                <li class="collection-item avatar">
                  <i class="material-icons circle red">play_arrow</i>
                  <span class="title">Title</span>
                  <p>First Line <br>
                     Second Line
                  </p>
                  <a href="#!" class="secondary-content"><i class="material-icons">grade</i></a>
                </li>
              </ul>
          </div>
```
