# Lab 7 - Sensors and Feedback Control 

# By: Whitney Phelps, Cameron Magolan & Katie Ricciardi


# Summary
The goal of this lab was to use the two light sensors on our robot to follow a marked out path using an arduino. This path was constructed of black tape on white tile flooring. We were to constantly monitor the sensor values and adjust the robot's motors accordingly to keep the robot over the black line. Because the sensors' values are highly dependent on the strength of the batteries in the robot, we had to frequently adjust the threshold values for the robot's decision making. By the end of this lab, we had a robot that would follow the laid out path down-and-back twice without stopping or messing up. 


# Materials
* Line-following robot from Lab 2
* Black electrical tape


# Assembly Procedures
Using the robot we completed in lab 2, and continued testing in lab 6, we developed the following code. This code takes the sensor values and runs it through a loop. If both sensors read the line, the robot turns around. If the left sensor reads the line, the robot turns left. If the right sensor reads the line, the robot turns right. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab7/blob/master/linefollowerP1.PNG" align="center" height="475"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab7/blob/master/linefollowerP2.PNG" align="center" height="450"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab7/blob/master/linefollowerP3.PNG" align="center" height="250"  ></a>


# Test Equipment
* Arduino IDE
* Laptop


# Test Procedures
Because the battery levels of the robot greatly affect the sensor reading values, we used the below code to reread and debug our line follower code. We would hold the individual sensors over the black line and over the tile to figure out what our threshold value needed to be in our code. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab7/blob/master/readsensors.PNG" align="center" height="350"  ></a>

In addition to rechecking our sensors, we would constantly adjust the values in our line following code for the motor powers. We would place our robot over the black line and attempt to run our program. If we saw it only wanted to turn one way, we would double check our sensor readings. If we saw that it wasn't turning fast enough, we would increase the speed of one of the wheels. We also used printed statements at various times to determine what function our code thought it was trying to run. This helped us reorder the code to function faster and properly. 

# Test Results
By the end of this lab, we had a robot that could follow a "U-shaped" black line on the ground. It could complete the shape back-and-forth two times to show that it was truly the programming and not luck that made the robot succeed. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab7/blob/master/IMG_5825.JPG" align="center" height="400"  ></a>

# Discussion
The most difficult aspect of this lab was finding the proper threshold values to use in the code. We originally tried to have the threshold value as a word ("tapeThreshold") in our if-statements. This, however, was not allowing our robot to make the decisions properly throughout the code. Next, we reordered the decision making process for the robot. It originally was checking if it should turn left, then right, then spin. This was making the robot constantly try to turn left, right, then spin all in a very short period of time. We adjusted it to see if it needed to turn around before adjusting left or right. This was our ending order for our code as seen above. Lastly, we had the robot running at a fairly medium speed instead of full power to keep the robot moving and adjusting smoothly over the line instead of zigzagging.  

