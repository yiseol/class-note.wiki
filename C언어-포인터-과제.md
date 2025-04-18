* 포인터로 정수/주소 출력
```c
#include <stdio.h>
int main()
{
   int a = 10;
   int *b = &a;

   printf(“%d %p”, *b, b);
   return 0;
}
```
* 포인터를 사용해 정수값 1증가 후 출력
```c
#include <stdio.h>
int main()
{
   int d = 20;
   int *p = &d;

   *p = *p + 1;
   printf(“%d\n”, *p);
   return 0;
}
```
* 사용자가 입력한 세 개의 수 중 포인터를 이용해 짝수만 출력하기
```c
#include <stdio.h>
int main()
{
   int num1, num2, num3;
   int *p1 = &num1;
   int *p2 = &num2;
   int *p3 = &num3;
   
   printf(“세 개의 수를 입력하시오 : “);
   scanf_s(“%d %d %d”, p1,p2,p3);

   if(*p1 % 2 == 0)
      printf(“입력하신 수 중 %d는(은) 짝수입니다.\n”, *p1);
   if(*p2 % 2 == 0)
      printf(“입력하신 수 중 %d는(은) 짝수입니다.\n”, *p2);
   if(*p3 % 2 == 0)
      printf(“입력하신 수 중 %d는(은) 짝수입니다.\n”, *p3);
   else
      printf(“입력하신 수 모두 홀수입니다.\n”);
}
```