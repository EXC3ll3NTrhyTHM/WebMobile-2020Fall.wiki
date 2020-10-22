I began this project with creating an empty project in the android developer IDE. I added an email and username textbox to the main activity as well as a button. The button has an onClick attribute that calls the login() method in the MainActivity class. In this method I gather the email and password elements from the mobile page and compare what was entered to the username and password I defined. If they are correct a new activity is started, the home activity. if they are incorrect then I set the error attribute of the corresponding EditText element.

Heres the code:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson1/Documentation/sc1.png)

Heres the mobile app

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson1/Documentation/sc2.png)

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson1/Documentation/sc3.png)

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson1/Documentation/sc4.png)

Next I worked on creating the Home screen. First I just made a button and had it start the main activity again when clicked. Then I added some text and images to make things not so bland. After I figured out how to start another activity I went back and changed how I was switching from the Main to Home; instead of using the setContentView method I just used the startActivity method for both time I navigate between the activities.

Heres the code:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson1/Documentation/sc5.png)

Heres the mobile app:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson1/Documentation/sc3.png)