1. I began this ICP with the delete functionality as I thought that would be easier to implement first. In the `book.js` routes I added what I believed needed to be added in order to achieve the `DELETE` api call. Unfortunately I could not figure out why this document does not get removed when the API call is successful.

The `book.js` router code:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot1.png)

Here is the webpage:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot2.png)
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot3.png)

Here is the console log showing a successful `DELETE` call when the button is clicked:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot4.png)

2. Next I tried to implement the update functionality. For this part I updated the `book.js` route with the code I thought would work however I'm facing a similar issue as above where there is a successful `PUT` call but it does not actually update the document.

Here is the `book.js` routes for update book:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot5.png)

Here is the html for the book-edit component. It is copied from the html of book-create:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot6.png)

Here is the webpage with the book-edit component open:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot7.png)
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot8.png)

Here is the console log of the successful `PUT` call: 
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson7/Documentation/screenshot9.png)