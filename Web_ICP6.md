1. The first part I worked on was the recipes portion as it was the first section in the code that needed to be modified. For this I used the jsonp function from the http angular library to perform the api call to edamam which gathers the recipes for the users given search phrase. I placed the returned recipes into a temporary array then set recipe list object equal to that array to allow for the list to refresh when a new call is made as oppose to appending new items directly to the recipe list object. The changes I made to the html file were nominal and I felt not necessary to add here.

here are my additions to the ts file:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/screenshot1.png)

here is what it looks like in the web page:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/screenshot2.png)

2. The second part I worked on was the restaurants portion. Here I employed the same use of the jsonp function for the api call and use of a temporary array for populating the venue list object. However I wanted to make use of the location derived from the web browser as well instead of just the "Places" textbox so I updated the logic in the getVenues function to search by those coordinates when no search phrase is given in the "Places" text box.

here are my additions to the ts file:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/screenshot3.png)

here is what it looks like in the web page(this is taken after the user has granted the browser permission to use their location):

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/screenshot4.png)

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/screenshot5.png)

3. Finally I wanted to be able to press enter in the "Recipe Names" textbox and trigger the api call so I added that an event handler to that element to achieve this.

Here is the html:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson6/Documentation/screenshot6.png)
