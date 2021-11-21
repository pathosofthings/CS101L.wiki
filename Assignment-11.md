Assignment Description: Create a clock program that tracks hours, minutes, and seconds. Program asks user for current time and then outputs the time in 12-hour format. Clock updates each second and continues to output infinitely.

![Source_1](https://github.com/pathosofthings/CS101L/blob/main/Assignment_11/Screenshots/Source_1.png)

Program calls main function which gets user input for the current hour, minute, and second. These input values are passed to a new instance of the Clock class which initializes with these values. (The new Clock instance is also set to clocktype 1, meaning a 12-hour clock rather than 24.) A while loop is called which prints the clock instance, calls the tick method within the Clock class, sleeps for one second using the time module, then repeats. The clock is printed by overloading the __str__ method in the Clock class. I made a choice here to format any hour above 12 differently than what was shown in the assignment example. It just made more sense to me that if the user entered 13 as the hour the clock would read 1:00:00 PM rather than 13:00:00 PM. (Basically hour 0 is outputted as 12 AM, anything less than 12 is unchanged and AM, hour 12 is 12 PM, and anything above 12 is the hour - 12 PM.) The tick method simply increments the sec attribute for the instance by one and increments minutes and hours if needed. I didn't make any break from the while loop so the program loops (keeping time) infinitely. The assignment description/example didn't say anything about this so I assumed it was fine.

(I also didn't do any error handling, for example if the user gave invalid input for the clock values, but the assignment didn't mention this.)

Example output:

![Output](https://github.com/pathosofthings/CS101L/blob/main/Assignment_11/Screenshots/Output_1.png)