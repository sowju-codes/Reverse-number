# Reverse-number
//My first c program on reverse the digits of given number


#include <stdio.h>
int main() 
{
 int n, rem, sum=0;
 
 printf("Enter a Number : ");
scanf("%d",&n);
 
 while (n > 0) 
 {
 rem = n%10;
 sum = sum* 10 + rem;
 n = n / 10;
 }
 printf("Reversed Number : %d",sum);
 
 return 0;
}