Assignment: The Linda Hall library wants to come up with a new library card numbering system for students.  The card number’s first 5characters are A-Z, which will normally be the first five characters of the student’s name.  The next character at index 5is a string value either 1, 2, or 3 which represents the different schools; SCE, School of Law, or College of arts and Sciences.  The character at index 6is either 1, 2, 3, or 4.  These are the grade levels; Freshman, Sophomore, Junior, and Senior. The next 2 characters are 0-9, and the last character at index 9 is the check digit to verify the previous values.  The last character is also 0-9.

![Source_code_1](https://github.com/pathosofthings/CS101L/blob/main/Assignment_5/Screenshots/Code_1.png)
![Source_code_2](https://github.com/pathosofthings/CS101L/blob/main/Assignment_5/Screenshots/Code_2.png)
![Source_code_3](https://github.com/pathosofthings/CS101L/blob/main/Assignment_5/Screenshots/Code_3.png)

Program starts by asking for input from user. User can enter library card or Enter to exit. If user enters a library card, a function is called which checks the following conditions: 1.) That the length of the input is 10 characters. 2.) That the first 5 characters are letters A-Z. 3.) that the last 3 characters are digits 0-9. 4.) That the 6th character is a digit 1, 2, or 3 - these correspond with schools. 5.) that the 7th character is a digit 1, 2, 3, or 4 - these correspond with grade levels. 6.) That the last character/check digit matches the value calculated by the check digit function. If the input passes all of these checks the program verifies that the card is valid and outputs the school and grade of the cardholder. Otherwise, the program informs the user that the card is invalid and gives an error explaining why. 

![Output_1](https://github.com/pathosofthings/CS101L/blob/main/Assignment_5/Screenshots/Output_1.png)

Sample output