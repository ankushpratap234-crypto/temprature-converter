# temprature-converter program
#include<stdio.h>
int main()
{ 
    float a,b;
    printf("Enter the temprature in celsius: ");
    scanf("%f",&a);

    b = (a*9/5)+32;
    printf("the temprature in faherneit is: %.2f",b);
}
