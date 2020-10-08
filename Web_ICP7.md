1. I began this ICP with the delete functionality as I thought that would be easier to implement first. In the `book.js` routes I added what I believed needed to be added in order to achieve the `DELETE` api call. Unfortunately I could not figure out why this document does not get removed when the API call is successful.

The `book.js` router code:
sc1

Here is the webpage:
sc2
sc3

Here is the console log showing a successful `DELETE` call when the button is clicked:
sc4

2. Next I tried to implement the update functionality. For this part I updated the `book.js` route with the code I thought would work however I'm facing a similar issue as above where there is a successful `PUT` call but it creates a new document with the details instead of updating the original.

Here is the `book.js` routes for update book:
sc5 

Here is the html for the book-edit component. It is copied from the html of book-create:
sc6

Here is the webpage with the book-edit component open:
sc7
sc8

Here is the console log of the successful `PUT` call: 
sc9