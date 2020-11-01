I began this assignment with adding all of the strings for pizza related things in the resource folder.

Heres the updated string variables:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc1.png)

Next I began modifying the submitOrder method of the MainActivity class so that it would change views using an explicit intent. I needed to create the new view once I got to this point because I realized the summary view did not exist. I also moved all of the getting data for the order summary message out of submitOrder and into createOrderSummary. Finally I added the buttons to the layout and set their onClick attributes to their corresponding methods.

Here is the submitOrder and createOrderSummary method:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc2.png)
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc3.png)

Here is the attributes for my buttons in the layout:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc4.png)
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc5.png)

Then I added two text fields and a button to the activity_summary view that I generated with the IDE. The second/middle text field was left blank so that I could populate it with the summary text and the onClick attribute for the goToOrder button was set to the goToOrder method in the SummaryActvivty class.

Here is the layout for activity_summary:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc6.png)

Finally I created an Intent within the sendEmail method in the MainActivity class which is set to the ACTION_SENDTO intent action because I believe this one, and not the ACTION_SEND, would allow the receiving email address to be populated as well as any forwards or copies. However this intent action has more boiler plate and involves Uri encoding. The Order button in activity_main has its onClick attribute mapped to this method. For the goToOrder button in activity_summary I just copied and pasted this method in that class, made the variable storing the summary message from the intent scoped to the whole class and mapped its onClick attribute to the new method.

Heres the sendEmail method for both classes:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc7.png)
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson2/Documentation/sc8.png)