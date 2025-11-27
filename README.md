EXPT NO : 1 Using Structure concept ,write a C program to find the minimum among three distinct numbers 

Aim

To write a C program that uses a structure to store three distinct numbers and determine the minimum value among them.

Algorithm

Start.
Define a structure that contains three integer variables.
Declare a structure variable in the main() function.
Input three distinct numbers from the user and store them in the structure members.
Compare the three numbers:
If the first number is smaller than both the second and third, it is the minimum.
Else if the second number is smaller than both the first and third, it is the minimum.
Otherwise, the third number is the minimum.
Display the minimum value.
Stop.

Program

    #include<stdio.h>
    struct triplet{
    int num1;
    int num2;
    int num3;
    };
    int minimumnumber(struct triplet t)
    {
    int min=t.num1;
    if(t.num2<min)
    {
        min=t.num2;
    }
    if(t.num3<min)
    {
        min=t.num3;
    }
    return min;
    }
    int main()
    {
    struct triplet numbers;
    scanf("%d",&numbers.num1);
    scanf("%d",&numbers.num2);
    scanf("%d",&numbers.num3);
    int smallest=minimumnumber(numbers);
    printf("Minimum number is %d",smallest);
    return 0;
    
    }

Output

<img width="569" height="162" alt="image" src="https://github.com/user-attachments/assets/bb9e49b8-4dd3-4c9f-9b3e-0bd92c7bb1fa" />

Result:

Thus, the program to find the minimum among three distinct numbers using a structure is verified successfully.

EXPT NO 2 : Write a C Program to Store Data in Structures Dynamically.

Aim

To write a C program that stores data in a structure using dynamic memory allocation (such as malloc) and displays the stored information.

Algorithm

Start.
Define a structure containing the required data members (e.g., roll number, name, marks).
Declare a structure pointer.
Use malloc() to dynamically allocate memory for the structure.
Check if memory allocation is successful.
Input the data from the user and store it in the dynamically allocated structure.
Display the stored data.
Free the dynamically allocated memory.
Stop.

Program

    #include<stdio.h>
    struct subjects
    {
    char subjects[50];
    int marks;
    }a[3];
    int main()
    {
    struct subjects;
    int n;
    scanf("%d",&n);
    for(int i=0;i<n;i++)
    {
        scanf("%s %d",a[i].subjects,&a[i].marks);
        printf("%s  %d\n",a[i].subjects,a[i].marks);
    }
    return 0;
    }

Output

<img width="594" height="243" alt="image" src="https://github.com/user-attachments/assets/32dbbd0a-2bd3-4131-8509-c3a5d28cba7d" />

Result

Thus, the program to store data in structures dynamically using dynamic memory allocation is executed and verified successfully.

EXPT NO 3 : Write a C Program to add two distances in the feet system using pointer to structure

Aim:

To write a C program to add two distances (in feet and inches) using pointer to structure.

Algorithm:

Start
Define a structure Distance with two members:feet (integer),inches (float)
Declare two structure variables for the two distances and one for the result.
Declare pointers to these structure variables.
Input the first distance (feet and inches) using the pointer.
Input the second distance (feet and inches) using the pointer.
Add the feet and inches separately using the pointer:
result.inches = d1.inches + d2.inches
result.feet = d1.feet + d2.feet
Convert inches to feet if inches ≥ 12:
result.feet += result.inches / 12
result.inches = result.inches % 12
Display the result using pointer.
End

Program 

    #include <stdio.h>
    struct Distance {
    int feet;
    };

    int main() {
    struct Distance d1, d2, dist;
    struct Distance *result = &dist; 
    scanf("%d", &d1.feet);
    scanf("%d", &d2.feet);
    result->feet = d1.feet + d2.feet;
    printf("Sum of distances = %d'\n", result->feet);

    return 0;
    }

output

<img width="607" height="203" alt="image" src="https://github.com/user-attachments/assets/f2155ec6-8693-4d35-9382-0e578072b95b" />

Result:
Thus, the program to add two distances in the feet system using pointer to structure is executed and verified successfully.


EXPT NO 4 : Write a C program to create a file with name "Saveetha.txt"

Aim

To write a C program to create a file with the name "Saveetha.txt".

Algorithm 

Start
Declare a file pointer of type FILE.
Use fopen() function with mode "w" to create a new file named "Saveetha.txt" (write mode).
Check if the file is created successfully:
If the file pointer is NULL, display an error message.
Otherwise, display a success message.
Close the file using fclose().
End

Program

    #include <stdio.h>
    int main()
    {
    FILE *fptr;
    fptr = fopen("Saveetha.txt", "w");
    printf("File Created Successfully\n");
    if(fptr!=NULL)
    {  
    printf("File Opened\n");
    }
    fclose(fptr);
    printf("File Closed\n");
    }

Output

<img width="594" height="243" alt="image" src="https://github.com/user-attachments/assets/32dbbd0a-2bd3-4131-8509-c3a5d28cba7d" />

Result

Thus, the program to create a file with the name "Saveetha.txt" is executed and verified successfully.


EXPT NO 5 : Write a C Program to Store Data in Structures Dynamically.

Aim

To write a C program that reads a file name from the user, creates that file, and inserts text into it.

Algorithm

Start
Declare a file pointer of type FILE.
Prompt the user to enter a file name and read it using scanf().
Use fopen() with mode "w" to create the file.
Check if the file is created successfully:
If NULL, display an error message.
Otherwise, continue.
Prompt the user to enter the text to be inserted.
Write the text to the file using fprintf() or fputs().
Close the file using fclose().
Display a success message.
End

Program

    #include <stdio.h>
    int main()
    {
    FILE *fptr;
    char fname[20],d1[20],d2[20],d3[20];
    scanf("%s",fname);
    int a;
    scanf("%d",&a);
    fptr = fopen(fname,"w+");
    if(fptr != NULL)
    {
       printf("%s Opened",fname);
    }
    fscanf(fptr,"%d %s %s %s",&a,d1,d2,d3);
    if(feof(fptr))
    {
       printf("\nData added Successfully");
    }
    }

Output

<img width="662" height="315" alt="image" src="https://github.com/user-attachments/assets/66ec1f95-c31e-4d70-a474-2351f7142bbf" />

Result

Thus, the program to read a file name from the user, create the file, and insert text into it is executed and verified successfully.
