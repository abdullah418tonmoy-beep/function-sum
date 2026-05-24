#include<stdio.h>


int addnumbers(int a, int b)
{
    int result;
    result= a+b;
    return result;
}


int main()

{
    int n1, n2, sum;

    printf("Enter two number \n");
    scanf("%d %d",&n1,&n2);

    sum= addnumbers(n1, n2);
    printf("sum = %d",sum);


return 0;
}


