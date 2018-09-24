# Lesson 6
## In Class
For this lesson we learned how to use node-red's features to make multiple items. 
We learned to use the Switch to evaluate data. Followed with the Change node to change the data being sent. Then we used the Range node to scale data to a certain range. We learned how to use the RBE node to block certain values. 
Finally we learned to use the HTTP node to set up a url trigger and respond with JSON data. 

## ICP (In Class)
For the ICP we attempted to connect to a SensorTag via Bluetooth but the whole class came across many problems. First we encountered the problem of certain libraries that we had to install but we couldn't get it to work. Once installing the Windows Build Tools the program still couldn't use the SensorTag and Node-Red started to crash on my computer. Since it was trying to connect to a USB bluetooth device it would crash. After this I couldn't use Node-Red anymore. 
Here is a screen shot of the error. 
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson6/Error.PNG)

## ICP (After Class)
After class I decided to just use my Raspberry Pi I had laying around. Since the issue was due to Windows 10 not being compatible with the Node-Red libraries and Raspberry Pi runs linux which should be compatible. So I set up my Raspberry Pi and installed Node-Red and added the Dashboard and SensorTag Libraries and it worked as expected. 
Next, I had to go through the data and display it in the UI, so I made it output the data and figured out that the data was sent as {Sensor: "SensorName", Payload: {JSON_Data: object}}. With this information I decided to make a function to take the JSON_Data and set it as the msg.payload. Next, I created a function for each sensor that would take the individual sensor data and extract just that information. Since the assignment had Temperature, Pressure, Humidity, and Light I created a function for each one extracting the data. I then added the dashboard items for each sensor, Temperature and Humidity had charts and Humidity and Light had Gauges. Once I ran it and checked the UI the Light sensor didn't pick up any data. So I decided to change that out with the Accelerometer. Which required three charts and functions to extract and display the data. Here is the result of the code. 
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson6/IMG_20180923_175749.jpg)

And here is the dashboard.
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson6/IMG_20180923_175734.jpg)