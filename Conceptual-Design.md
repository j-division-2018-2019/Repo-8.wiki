## PROBLEM DEFINITION:
Design a sorting machine to be used by various tailors ,designers etc that can sort buttons of different colors and sizes  which is versatile, portable,rugged and have attractive aesthetics. The cost and weight of machine should not exceed Rs. 4000 and 3 kgs respectively and it should be built within 2 months in such a way that it may sort buttons continuously for 3 hours and place them in different containers. It must sort 15-20 buttons in 1 minute and it should also count the total number of buttons in the container and notify after completion of task.  


## BLACK BOX REPRESENTATION:
## MAIN FUNCTIONS:
|LIST OF MAIN FUNCTIONS|
|-|
|1. User input|
|2. Sort according to color|
|3. Sort according to size|
|4. Output|

***
## USER INTERACTION SYSTEM BEHAVIOUR TABLE:
User|System
-|-
Switch on the system|Gets activated
Input buttons|Accept buttons
-|Store the buttons
Command|Accept command
-|Detect color/size of buttons
-|Separate the buttons according to their color/size
Collect|Dispense the sorted buttons
Accept the notification|Notify the user after all the input buttons are sorted
Accept the total count|Display the total count


## MORPHOLOGICAL CHART
Functions|Mean 1|Mean 2|Mean 3
-|-|-|-
Power input|AC supply|DC supply|Solar supply
Storage|Funnel|Cylindrical tube|Robotic Arm
Size sorting|Ultrasonic sensor HC-SR04|Ultrasonic sensor HY-SRF05|-
Color sorting|IR TCS3400|IR TCS3200|IR TCS34715
Movements|Conveyor Belt|Robotic arm|rotatable disc
Collection|Boxes|Glasses|Bowls
Notification|Buzzer|LED|Cloud messaging