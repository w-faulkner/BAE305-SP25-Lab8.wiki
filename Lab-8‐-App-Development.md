# Lab 8 - There's an App for That: App Development 
***
### By: Will Faulkner and Lauren Lanham
### April 2, 2025
***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; This lab aimed to introduce students to the process of mobile app development by guiding them through the creation of a simple remote-control app for a SparkFun Robot car. The focus was on using the MIT App Inventor platform, a user-friendly tool for building Android apps without extensive coding knowledge. The app was designed to connect with the robot through Bluetooth, enabling control of the robot’s movements, including forward, backward, and turning at different speeds. Bluetooth technology, which operates on a 2.4 GHz frequency, provides a convenient and cost-effective communication method between the smartphone and the robot. The exercise combined both hardware and software, requiring students to assemble their robot, program it to communicate via serial communication, and then develop the corresponding app to control the robot remotely.

## Materials
* A Computer running Arduino IDE, and Chrome Browser.
* RedBoard
* Ultrasonic sensor
* Two motors
* Motor Driver
* Battery pack with 4 AA batteries
* An HC-05 Bluetooth UART Module

## Assembly Procedures
&nbsp;&nbsp;&nbsp;&nbsp; Assembly of the code for this lab can seem rather overwhelming, however, the MIT App Inventor is a user-friendly block design code program. In addition, if you are ever unsure about what a block does, you can hover over it with your mouse to see details about what the block does.

&nbsp;&nbsp;&nbsp;&nbsp; To begin this lab, you will need to make sure the code you previously wrote to make two DC motors spin a direction, distance, and speed has been loaded to an Arduino that will be used by the DC motors that power this car. This was developed in lab 6. After confirming that the code worked and making any necessary changes, like switching motor directions to get the desired driving direction, we started working on our app on MIT App Inventor. The first part is creating the layout that the user sees on the Android device. As seen in Figure 1, there are many options to use to create an app screen. Specifically for this lab, we wanted to move the car forward/backward, right/left, distance, and speed. Therefore, as seen in Figure 4, we used a list picker for our direction, a text box for the distance, and a slider for the speed. This allowed us to narrow the wants of the user to what our device could do. For example, the list picker only had directions that were possible, and the slider only slides to value our car is capable of based upon the duty cycle. To communicate with the Arduino, you will also need to add the serial communication objects found under the connectivity section and the clock object found under the sensor section. More about these to come in a future paragraph.

&nbsp;&nbsp;&nbsp;&nbsp; After setting our app layout we needed to work on how each of those objects worked when an interaction occurred with the user. This is where we switched from the designer tab to the block tab. Like the designer, you have a workspace to drag your code block. The blocks are all listed on the left-hand side of the block page, Figure 1. You will notice there are two main types of blocks, the built-in and the screen. In this lab, we used a bit of to make our code. To begin with your code, you will need to add the blocks that are needed to control the serial communication, Figure 2. The labeling of the features referenced in these blocks might be slightly different depending on how you name your variables. In addition, you also need to include the functioning of each of the objects the user can interact with. As seen in Figure 5, we used if/else if/else if/else logic to output the correct information to the Arduino that was controlling our car. An important note here which was an issue for us, the data you output to the serial port needs to match an input that your Arduino is expected to receive. What we mean is that if in Arduino IDE when checking the code you put “f 100 255” into the serial plotter to get your car to move forward 100 units at a speed of 255, that needs to be the format output from the app. As you can see from our if statements, we have it set up where it might have rewritten what the user selected to output the correct information. This wasn’t as important for distance and speed compared to the direction. The distance and speed were digital numbers the Arduino was expecting the see-through serial communication. However, where we had users selecting the entire word “forward” “backward” “turn left” and “turn right”, we needed to retype that to the shorthand language we used in the code script from Arduino IDE.

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/Screenshot%202025-04-02%20215518.png?raw=true" 
alt= "MIT User Interface” 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/Screenshot%202025-04-02%20215830.png?raw=true”
alt="MIT Blocks"> 
<figcaption> <h6> Figure 1. A screenshot of some of the different objects that can be put into the user<br\>interface when designing an app on the designer page (left) and the different<br\>blocks that can be used to create block code (right) using the MIT App Inventor. </figcaption> 
</figure> 
</p> 

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/ArduinoSerialComm.png?raw=true
alt= "Serial Communication for lab” 
<figcaption> <h6> Figure 2. An image provided from the lab manual of the serial communication blocks from the MIT App Inventor that needed to control serial communication. </figcaption> 
</figure> 
</p> 

## Testing Equipment
* A smartphone running an Android OS with the MIT AI2 Companion app installed.
* A cable/adaptor to connect the smartphone to the RedBoard.

## Testing Procedures
&nbsp;&nbsp;&nbsp;&nbsp; Testing for this lab was rather simple and short. For part 1, we needed to verify that after velcroing our DC motors to the bottom of the Arduino, the motors spun in the correct direction. Depending on how the motors were mounted this could have resulted in one or both motors spinning in reverse when wanting to move forward. In part 2, we were very dependent on the availability of a shared Android device to test our code. One bad part of the MIT App Inventor is its limited connectivity. This led us to have to share an Android device to test our code. This slowed us down during lab, which was a factor in why we did not finish.

## Test Results 
&nbsp;&nbsp;&nbsp;&nbsp; For this lab, we were only able to complete parts 1 and part 2 of this lab. In part one, we assembled our RC car by using the breadboard, brushed D.C. motors, a battery pack, and Velcro. In this part, we also tested to determine what the slowest speed to motors would move when attached and verified our wheels spinning in the correct direction based upon user inputs. In lab 6, we determined that our motors could spin at a minimum input of 25. In this case, the motors were under no loads. When we put a load onto the motor and determined the tires would no longer spin if the input was below 95. 

&nbsp;&nbsp;&nbsp;&nbsp; For part 2 of this lab, we built an app to control our RC car with an app on an Android device. This is the furthest that we got in this lab. During testing of our app, our car never responded correctly to the command selected by the user of the app. After several test attempts our RC would respond to some commands but not to others. We worked to try to make the commands that did not work on the next attempt, but some issues were more difficult to address. More about what caused us to stall out on this part can be found in the discussion section. 

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/Screenshot%202025-04-02%20230429.png?raw=true 
alt= "Arduino IDE code” 
<figcaption> <h6> Figure 3. An image of the code we had to alter from Lab 6, to get our RC car to move correctly.</figcaption> 
</figure> 
</p> 

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/MIT%20App.png?raw=true
alt= "Faulkner and Lanham designed app” 
<figcaption> <h6> Figure 4. An image of the screen displayed when using our app. </figcaption> 
</figure> 
</p> 

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/Screenshot%202025-04-02%20205614.png?raw=true"
alt= "Initialize blocks” 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/Screenshot%202025-04-02%20205724.png?raw=true”
alt="Initialize button block"> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab8/blob/main/Screenshot%202025-04-02%20205744.png?raw=true”
alt="logic block"> 
<figcaption> <h6> Figure 5. A screenshot of the code that we used to receive input from<br\>our app and output those commands to our RC car. </figcaption> 
</figure> 
</p> 

## Discussions
### Circuit 1: Assembling our robot
&nbsp;&nbsp;&nbsp;&nbsp; Circuit one was all about assembling our robots for this lab and future labs. We also wanted to investigate the minimum speed that a user of our app could input to get the car to move. As seen in Figure 3, we altered our code in Arduino to show users that the user input speed had to be between 95 and 255, as these were the minimum and maximum speeds the motors would operate under. This is the minimum duty cycle of our motors that allows our tires to turn. Unlike the previous lab, this minimum due cycle is significantly higher due to the low torque the brushed DC motors offer before stalling. Besides altering the applicable duty cycle, we also had to alter the input to the motors to drive in the correct directions, Figure 3. This was based on how we mounted the motors to our breadboard. Depending on the surfaces the DC motor was Velcro to, both motors or just one may rotate the opposite of the desired direction. To account for this the signs of the input to the Arduino were flipped in our code to enable the motors to spin in the opposite direction. Therefore, when replicating this lab, be sure to verify the motor direction before progressing into the app building.

### Circuit 2: Develop the App
&nbsp;&nbsp;&nbsp;&nbsp; Now that we had built our RC car and determined the minimum duty cycle the car would drive, we worked to create an app using MIT App Inventor to control our cars from an Android device hooked to our Arduino. This took up nearly all class. While the app inventor is fairly user friendly it is hard to understand how each block inside the MIT App Inventor works. Neither of us has ever used a block design code format like this before, so trying to understand the functions took time. In addition, before working with the blocks, we had to work with the designer to create items for a user interface in the app. This also took time to understand what items that could be used on the user interface were necessary or applicable. For this lab specifically, we needed to have a button to initialize serial port communications with our Arduino and have interface objects to move the car forward and backward, left and right, and move at a minimum of three different speeds. There are many ways to achieve these task goals, which makes it hard for us to determine the correct ones. As seen in Figure 4, we elected to use a button to establish serial communication, a list picker for users to choose direction, a textbox for a distance input, and a slider for the vehicle speed. Besides the required functions, we added a label that tells users the system is ready. This label is hidden when the app is first opened and when users establish serial communication the label appears to let users know the system is ready for inputs. Once the screen had been created, we now began working in the blocks section to build our code for the app. As seen in FIGURE, this code was not the longest, but it took us a while to understand everything that needed to occur. This style of coding is similar in some respects to what we have done in the past. As seen in Figure 5, we still need to initialize our global variables. In addition, we still use if/else/else if and if/else logic functions as we would do in Arduino IDE. What is different is how spelled out each section is in terms of how the logic progresses. In programs we might write these if statements, however, the contents inside the statements might require comments to fully understand how the logic progresses. For example, our main if loop begins with the user selecting a direction for the car to move. From here we have a series of statements that take place based upon what is selected. These selections are written out to the serial port which is how the Arduino knows what to do based on our base code from Arduino IDE. In this app, it is clearer exactly what happens based on a component. This part took us more time to understand than anticipated. We had several errors caused because we did not know exactly what we were doing nor how the blocks would affect our RC Car. In addition, this app is strictly Android-based. Most groups didn’t have an Android device to constantly check their code, so the waiting process to check codes cost us time. All in all, this all contributed to us not having time to get to part 3 of the lab. 

## Conclusion
&nbsp;&nbsp;&nbsp;&nbsp; This lab successfully demonstrated the fundamentals of app development and robotic control. We unfortunately were not able to work with part 3 where we would have been controlling the RC car via Bluetooth because of issues with completing part 2. However, by creating a remote-control app for the SparkFun Robot, we gained hands-on experience with both software development and hardware interfacing. The use of the MIT App Inventor made the process accessible even to those without prior coding experience. This experience not only reinforced concepts from previous labs but also provided valuable skills in mobile app development and electronics, offering a foundation for future projects involving robotics and app integration.
