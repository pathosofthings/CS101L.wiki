Assignment Description: Create a Grades program with functions that return the total, average, and median of a list of grades. Create a test module and import Grades for unit testing each function. 

Grades:

![Source_Grades](https://github.com/pathosofthings/CS101L/blob/main/Assignment_13/Screenshots/Source_Grades.png)

Unit testing:

![Source_UnitTesting](https://github.com/pathosofthings/CS101L/blob/main/Assignment_13/Screenshots/Source_UnitTest.png)

Grades.py has three functions: total, average, and median. Each takes a list of grade values as an argument. Total just returns the sum of the list (converted to a float). Average checks that a list is not empty (to avoid a division by zero error), then divides the sum of the values by the length of the list and returns this value as a float. Median sorts the values, checks the list is not empty, then checks if the list is even or odd. If odd, median returns the value of the list at the middle index (this is found by subtracting one from the length of values, to get an even number, and dividing by 2); if the list is even, the function finds the index for the middle two values (using the same logic), finds the values as these indices and returns the average of these two values (using the average function). If the list passed to median is empty, the function returns a value error. 
The unit testing module just runs a few tests for each function. The first two check that total is returning the value using the assertEqual method, the next two check average using AlmostEqual (since floats can be less accurate to compare), the fifth test checks that average will return math.nan if the list passed is empty, the next two lists check that median will return the correct single value if the list passed has an odd length, or the correct average if the list passed is even, using assertEqual and assertAlmostEqual, respectively. Finally the testing module just checks that median will raise a value error if the list passed is empty.

Output:

![Output](https://github.com/pathosofthings/CS101L/blob/main/Assignment_13/Screenshots/Output.png)


