I began this ICP with making the TTS engine repeat back whatever I had said to it so I could figure out how get it speak after I had finished speaking. This required constructing a new `TextToSpeech` object, which I added to the code.

Here is that object construction:

![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson6/Documentation/sc1.png)

Once I could get it to say what I said back I created a `switch` statement inside the `onActivityResult` method so that it would react differently to different things I said as required by the assignment.

Here is the switch statement:
![](https://github.com/EXC3ll3NTrhyTHM/WebMobile-2020Fall/blob/master/2020Fall-Mobile/Mobile_Lesson6/Documentation/sc2.png)

I was not able to figure out how to store certain words in the amount of time I had to work on this, so the functionality where the app repeats the users name back to them is not implemented.

I didnt modify the UI at all except for changing voice assistant hint to say "Hello" instead of "How may I help you?"

To hear the working functionality visit the demo for this ICP.