**Goal: Use python to deal with big data**

1. Did quiz about last day's class
2. Visited John Hopkins database for Covid-19
*  The database is also stored in Github
*  Listed in chronological order with dates (month, day, year)
*  There is a search function to find all countries and most cities on earth
*  Off topic info: Longitude and Latitude are coordinates to find locations' distances from the prime meridian
*  We want to take this data using raw format [Raw Data Here](https://raw.githubusercontent.com/CSSEGISandData/COVID-19/master/csse_covid_19_data/csse_covid_19_daily_reports/06-15-2020.csv)
3. Copied some data into a test CSV file
*  CSV stands for comma seperated values
*  We want JSON as well, which is really good for moving different data sets around the web. It is also both machine and human readable which helps us out
*  JSON stands for Javascript Object Notation
4. Began a CSV format to JSON format code
*  Started with opening the CSV file
*  Read the CSV file using "r"
*  There are three options being "r" read, "w" write, and append
*  After reading the CSV file we closed it to save memory on our computer
*  We then created a loop to run through the read data and printed the data to make sure that it worked
*  We split the data at the commas since the values were comma separated
*  We then appended the empty list we created previously (conflist) so that there was the value of something, then the name of something following it (ex. "pname":pname)
*  Finally, we had to export the results into a new file with the entire day's data on it instead of the five lines we used for testing
   