Assignment: Write a program to read through a file containing data about fuel economy of different vehicles and output the results above a certain combined fuel economy threshold the user gives to another file. (ex. If the user wants to see all vehicles with a combined mpg greater than 50, then the program will output that information to the file of their choosing.)

![Source_1](https://github.com/pathosofthings/CS101L/blob/main/Assignment_7/Screenshots/Code_1.png)
![Source_2](https://github.com/pathosofthings/CS101L/blob/main/Assignment_7/Screenshots/Code_2.png)

Main program calls a function to get the minimum miles per gallon threshold from the user. Fuel economy must be greater than 0 and less than or equal to 100. Function will loop until proper input is given. Function also outputs an error to the user if they enter anything other than a number here. Main program then calls a function asking the user for the input file they want to read from. This step has error handling and will inform the user if the file they specify is not found and will also loop until proper input is given. Main program then calls a function asking the user to specify an output file. This step will inform the user of an error if they give an incorrect file name and will also loop until proper input is given. The program then stores each line of the input file in a list (removing the first line which contains the file header) and iterates through the list. Each piece of information in each line (separated by tabs) is stripped and stored in a temporary list container for easy indexing. The main function checks if the mpg for value is greater than or equal to the threshold given by the user. If so, the program writes the year, the make, the model, and the combined mpg of the vehicle to the output file specified. This step also has error handling, and will inform the user if the value of combined mpg for a vehicle is of incorrect type for conversion to float.

![Output_1](https://github.com/pathosofthings/CS101L/blob/main/Assignment_7/Screenshots/Output_1.png)

Example output

![Output_2](https://github.com/pathosofthings/CS101L/blob/main/Assignment_7/Screenshots/Output_2.png)

Example of output file. (File goes on; this is just the first 50 vehicles or so)