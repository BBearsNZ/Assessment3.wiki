Welcome to the assessment_three_sdv503_2022-BBearsNZ wiki!<br>

# C# Calculator<br>

## Brittany's Calculator
### Create a set of maths operators that calculate an answer using two inputs from a user.<br>

•	Addition (+)<br>
•	Subtraction (-)<br>
•	Multiplication (*)<br>
•	Division (/)<br>
•	remainder (%)<br>
•	power of (^)<br>
<br>
Declare the number variables by:<br>
int num1 = 0; int num2 = 0;<br>
and<br>
num1 = Convert.ToDouble(Console.ReadLine()); //ToDouble() method to convert a string to a float value instead of integer<br>
also do for num2.<br>

Next, a list of instructions are needed to inform the user on how to interact with the console app<br>
eg: "Enter first number", "Enter second number", "Choose the operation" "Choose the operation"<br>
These will need to be accompanied by a list of options marked with a key<br>

e.g:<br>
case "a"

or, I could use the symbols to represent the operation.<br>

case "+"<br>

Using switch cases as an efficient way to transfer the execution to different parts of the code based on the value of the expression.<br>
After the equation has been completed and output, an additional message to user is to be displayed "Close the calculator by pressing any key"<br>


### Changing colours:<br>

The background and foreground colours for each operation will be different.<br>
This can be achieved using:
Console.BackgroundColour = Console.colour.insertcolournamehere<br>
and<br>
Console.ForegroundColour = Console.Colour.insertcolournamehere<br>

