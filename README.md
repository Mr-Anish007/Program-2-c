# Program-2-c
## C-Module 2
## EX_NO-02)c)-FUNCTIONS
### Date: 19-10-2025
### Name: Anish D
### Register Number:25010086
## AIM:
Write a C program to perform multiplication and division of two numbers using functions (With argument and without return type).
## ALGORITHM:
1. Start the program.
2. Declare two float variables to store the input numbers.
3. Read the two float numbers from the user using the scanf function.
4. Define a function to perform multiplication:

     a. Take two float arguments.

    b. Multiply the two numbers and store the result.

    c. Print the multiplication result.

6. Define a function to perform division:

    a. Take two float arguments.

    b. Divide the first number by the second and store the result.

    c. Print the division result with six decimal places.

8. In the main function, call the multiplication function with the input numbers.
9. Call the division function with the input numbers.
10. End the program.

## PROGRAM:
```
#include<stdio.h>
void mul(float a,float b){
    float c=a*b;
    printf("Multiplication: %.f",c);
}
void div(float a,float b)
{
    float c=a/b;
    printf("\nDivision: %.6f",c);
}
int main()
{
    float a,b;
    scanf("%f\n%f",&a,&b);
    mul(a,b);
    div(a,b);
}
```
## OUTPUT:
<img width="840" height="287" alt="Screenshot 2025-10-19 215710" src="https://github.com/user-attachments/assets/5da6f4f2-6fbb-4892-88e0-c59ba5f0b261" />

## RESULT:
Thus the program to perform multiplication and division of two numbers using functions (With argument and without return type) has been executed successfully
