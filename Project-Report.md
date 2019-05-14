## Overview 
* This project allows the user to see the recorded number of pull ups they've done. It also records and displays the time since the user started doing pull ups. A push button can be pressed to reset the pull up counter and time tracker. The max number of pull ups the user has done will be recorded and saved, even when the reset button is pressed. An LED will also light when the user has done a pull up. This will show the user when they've reached a full pull up and prevent them from doing pull ups that aren't high enough. This will promote proper form pull ups because it won't count pull ups that are not high enough.
* This project also monitors the users heart rate. It displays the users heart rate on an LCD display and if the user's heart rate goes too high, it will sound an alarm to warn the user. This should keep users safe from over-exertion. 
![pullupcounter (2)](https://user-images.githubusercontent.com/33844817/57731053-cfb58680-7667-11e9-88aa-33c2b6e2a848.JPG)
![heartrate (2)](https://user-images.githubusercontent.com/33844817/57731101-e956ce00-7667-11e9-9e89-cf31dd72d0bf.JPG)


### Components used 
* Arduino mega
* Arduino uno
* Ultrasonic sensor
* LEDs
* Resistors
* Push button
* Piezo 
* potentiometer 
* 2 LCD displays
* Heart rate sensor

### Design 
* For this project, 2 Arduinos were used. This is because the heart rate monitor needs to be constantly checking for a heart beat. The code for the pull up counting seemed to interfere with the heart rate monitor code. Given more time, this problem could have been solved to avoid needing 2 arduinos.
* For the pull up counter, the ultrasonic sensor is coded to detect when something is close in front of it. When it does this, it increments a pull up variable. The max pull up variable is updated anytime the pull up counter surpasses the current max. The push button resets the pull up counter but not the max. Time is also kept using the Arduino millis() function. When the reset push button is pressed, the current millis() time is recorded in a variable and then subtracted from the time. This solved the problem of resetting the time, since there is no way to reset the millis() function. All the values are displayed onto an LCD, and an LED lights when the ultrasonic sensor detects a pull up to alert the user that a pull up has been reached.
* The ultrasonic sensor would be positioned at the top of the pull up bar and angled so that it only triggers when the user's head reaches the correct height for a pull up

* The heart rate monitor circuit uses a pulse sensor and the pulse sensor Arduino library to keep track of the users BPM. When the users heart rate gets passed the alarm variable, an alarm will sound from the piezo. There is also an LED to show the user's live heart rate. This feature is intended to push for a more safe gym experience by making sure the user's heart rate stays at a safe level. The heart rate monitor would attach via Velcro to the user's finger (or earlobe) prior to beginning the pull up set. 
![IMG_9974](https://user-images.githubusercontent.com/33844817/57664817-94637b00-75c7-11e9-8a36-76d07bf4965e.jpg)

* The two code segments in this Github run on separate Arduinos. Together they allow for the full functionality of the project. 

###Problems Found 
* This project runs on 2 Arduinos because the pull up counter code seemed to interfere with the heart rate monitor code. This issue could have been solved given more time and research into implementing the required functions on the same Arduino.
* The ultrasonic sensor began to stay triggered after detecting motion in front of it. Even after switchng out the sensor, this problem would still occasionally and unpredictably occur. I was able to fix it by moving my hand in front of it from a farther distance (a distance that it detected as too far to be a pull up). Putting an object behind the sensor at a far distance seemed to solve this problem because the sensor would detect it as something too far away to be a pull up and reset itself. 
* The heart rate sensor sometimes threw very incorrect values, but it ususally stabled out after a minute or two. This is likely due to the relatively cheap nature of the sensor. 

###Cost 
* Arduino Uno: $5
* Arduino Mega: $13
* Ultrasonic sensor: $2
* resistors/LEDs/Piezo/potentiometer/push button: $2
* Heart beat sensor: $10
* Breadboards: $5
* LCD display(2): $14
* TOTAL: $51

###Possible Improvements
* Displaying the time in minutes and seconds rather than all seconds. Additionally, starting the time at the detection of the first pull up in a set. This could be achieved given more time by adding some code.
* Adding an alarm clock to go off at a specific time to motivate the user to do their workout. Could be done with a RTC module and additional code.
* Adding a feature to email or display workout trends. Could be done using a WiFI shield and additional code.
* Adding a wireless heart rate monitor or building the heart rate monitor into the pull up bar would be less cumbersome than wearing the finger sensor during workouts.
* Fixing the ultrasonic sensor to stop the problem of it getting stuck in the detected state. More research and experimentation could have solved this problem.
