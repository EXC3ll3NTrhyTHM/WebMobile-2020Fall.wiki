I began this project with creating an empty project in the android developer IDE. I added an email and username textbox to the main activity as well as a button. The button has an onClick attribute that calls the login() method in the MainActivity class. In this method I gather the email and password elements from the mobile page and compare what was entered to the username and password I defined. If they are correct a new activity is started, the home activity. if they are incorrect then I set the error attribute of the corresponding EditText element.

Heres the code:
sc1

Heres the mobile app
sc2
sc3
sc4

Next I worked on creating the Home screen. First I just made a button and had it start the main activity again when clicked. Then I added some text and images to make things not so bland. After I figured out how to start another activity I went back and changed how I was switching from the Main to Home; instead of using the setContentView method I just used the startActivity method for both time I navigate between the activities.

Heres the code:
sc5

Heres the mobile app:
sc3