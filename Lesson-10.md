# Lesson 10 

For lesson 10 we had to do three tasks
1. Connect any sensor with arduino.
2. Display the results in android app develop using MIT App inventor
3. Generate notification for example if you are using temperature sensor, if the temperature hikes above 80F it should generate a notification in the android app.

## In class
In class I was able to finish turning on/off the led with my android phone. Using app inventor to code the 

### App inventor layout
First I had to create the interface for the android using the MIT app Inventor. Which needed a button for Bluetooth connection, Led on, and Led off. Along with a label to display the data. I decided to use the list picker at first to display the label text and as the Bluetooth button. The result looked like this. 
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson%2010/Screenshot_20181026-175542.jpg)

### App inventor code
Next we had to do the code for the Arduino and the App. The arduino code was given to us along with the blocks needed in the mit app inventor. The resulting code looked like this.
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson%2010/mit.PNG)

### Notifications and difficulties
When we were told to do notifications we weren't sure how to do them or how to start with them. But we figured out that it was just a simple notify option within app inventor. We also had difficulty sending data back to the app from the Arduino through Bluetooth. But then we ran out of time. 

## After class
After class I took the arduino and Bluetooth module home and set it up to work with the humidity and temperature sensor. 
At first I struggled with sending data back through Bluetooth but I figured out that it could work by just delaying the messages. Once I figured that out I worked on getting the arduino code to send the data I want. 

### Arduino set up and app inventor code. 
To make it work I had to include the DHT22 code from an example project. Once doing this I got it to send the temperature value every time it checked for a value from the app. The code can be found in the source code. Next I used the blocks in the app inventor to check for Bluetooth messages and check if it's bigger than the 80 and display a pop up notification if it's bigger than 80. 

I also redesigned the layout to give it a nicer view. 

Here is the resulting code:
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson%2010/Mit2.PNG)


Here is a screen shot before the notification shows up:
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson%2010/Screenshot_20181026-173256.jpg)


Here is a screenshot of the notification showing up:
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson%2010/Screenshot_20181026-173319.jpg)