# Leap Year Checker (C Program)

## Objective
To check whether a given year is a leap year or not.

## Description
This program checks:
- Divisible by 400 → Leap Year
- Divisible by 100 → Not Leap Year
- Divisible by 4 → Leap Year
- Otherwise → Not Leap Year

## Code
#include<stdio.h>
int main()
{
    int year;
    printf("Enter a year: ");
    scanf("%d", &year);

    if ((year % 4 == 0 && year % 100 != 0) || year % 400 == 0)
        printf("Leap Year");
    else
        printf("Not Leap Year");

    return 0;
}
