## Lesson 6
For this lesson we learned how to use node-red's features to make multiple items. 
We learned to use the switch to evaluate data. Along with the change node to change the data being sent. Then we used the range block to scale data to a certain range. We learned how to use the RBE block to block certain values. 
Finally we learned to use the HTTP to set up a url trigger and respond with JSON data. 

For the ICP we attempted to connect to a Sensor Tag via Bluetooth but came across many problems. First we encountered the problem of certain libraries not installed. Thus we couldn't get it to work. Once installing the Windows Build Tools the program still couldn't use the sensor tag and node red would crash. Since it was trying to connect to a USB bluetooth device it would crash. After this I couldn't use node red anymore. 
Here is a screen shot of the error. 
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson6/Error.PNG)