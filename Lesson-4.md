In this lesson we learned to use Node-RED to get data from an API and post it on twitter and send an email. 

First, we learned how to install Node-RED and install the necessary blocks for the weather data from the API. 
Then we learned how to use Node-RED to receive the data and check if we got it. 

For the actual in class project we had to connect it to twitter. 
Since I also did the email portion I will show the code for both.   
In the image first we get the timestamp and send it to the weather api block. Then we take the timestamp and the result from the weather api and add a topic to the "msg". Finally, we use two different functions to extract a formatted and the weather description. Followed by joining the data into the payload. Once joined we extract this into a string and submit it to the email and twitter. 

## Code:
![](https://raw.githubusercontent.com/ocampossoto/CS490Iot/master/lesson4/code.PNG)

## Twitter: 
![](https://raw.githubusercontent.com/ocampossoto/CS490Iot/master/lesson4/twitter.PNG)

## Email Screenshot: 
![](https://raw.githubusercontent.com/ocampossoto/CS490Iot/master/lesson4/email.PNG)

