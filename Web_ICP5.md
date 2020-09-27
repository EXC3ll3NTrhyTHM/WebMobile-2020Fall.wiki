1. The requirement for the first part of the ICP was to create a To Do list like the one in the image provided. So first thing I did was grab the template for the assignment that the professor kindly provides to us. Then after analyzing the code and trying to interpret what did what and where to start, I attempted to create an angular form that would dynamically add items to the to do list as li elements by passing the user input to a typescript function using event binding and reference variables. I achieved a basic version of this. The problem I found is that dynamically creating elements like how I do doesnt place them in the same scope as the angular objects and I was spending too much time on this part and had to move on. Given more time I believe I could have solved this though.

Here is the HTML:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot1.png)

Here is the typescript function:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot2.png)

Heres the part of the web page that achieves this:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot3.png)

2. While working on the above part I had created a static list of to do list items that I made sure were of the class I found with a nice styling created for in the css file and also added buttons to the these static list items that had event bound functionality which removed that list item once the button was click. I also added event bound functionality on the entire list item so that when clicked the text turns green and is striked-through to signify it has been completed. This part was the most straight-forward.

Here is the HTML:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot4.png)

Here is the typescript:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot5.png)

Here is the web page(note that list item 9 is missing. It was deleted button the trash can button.):

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot6.png)

3. The second requirement for the ICP was to create a countdown timer. Not much was specified about it except that we could make it apart of the To do list application. So I researched and found the ngx-countdown library, imported it and fiddled with its versioning and the version of angular.core in the package.json until I found a version that didn't conflict with the already defined dependencies of my project and that achieved my intended functionality. If I had created the project from scratch this would have probably been easier because I could have used the latest version of everything. I plan on possibly adding the functionality of the list items disappearing at the end of the countdown.

Here is the html:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot7.png)

Heres the webpage:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Web/Web_Lesson5/Documentation/screenshot8.png)