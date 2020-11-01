I began this assignment with adding all of the strings for pizza related things in the resource folder.

Heres the updated string variables:
sc1

Next I began modifying the submitOrder method of the MainActivity class so that it would change views using an explicit intent. I needed to create the new view once I got to this point because I realized the summary view did not exist. I also moved all of the getting data for the order summary message out of submitOrder and into createOrderSummary. Finally I added the buttons to the layout and set their onClick attributes to their corresponding methods.

Here is the submitOrder and createOrderSummary method
sc2, sc3

Here is the attributes for my buttons in the layout:
sc4, sc5