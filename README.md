# Program-4D
C module 4
EX NO-4)D)a C program to accept a line from user and count number of white or blank spaces from the line .
DATE:19/10/25
NAME:JADE ADRINA J
REF NO:25017000
AIM:TO Write a C program to accept a line from user and count number of white or blank spaces from the line .
ALGORITHM:
1)Take a string as input from user.2) iterate the string using for loop.3)add 1 to count for each space in the string.4) print the output using printf() function.
PROGRAM:
```
#include<stdio.h>
#include<string.h>
#include<ctype.h>
int main()
    {
     char word[100];
     int count=0;
     scanf("%[^\n]",word);
     for(int i=0;word[i]!='\0';i++)
     {
        if(word[i]==' ')
        count++;
     }
     printf("White spaces: %d",count);
    }
```
OUTPUT:
<img width="729" height="224" alt="Screenshot 2025-10-19 233128" src="https://github.com/user-attachments/assets/bcc3719e-01f1-4086-84f1-6c908cbf5353" />
RESULT:
Thus,a C program to accept a line from user and count number of white or blank spaces from the line has been successfully executed.

