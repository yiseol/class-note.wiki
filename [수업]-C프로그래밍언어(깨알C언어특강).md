# 1강 | 프로그래밍이란
## 프로그램 동작 과정
* 1. 선언
* 2. 입력
* 3. 처리
* 4. 출력
```c
ex)

#include <stdio.h>
int main()
{
	int age1, age2, num; //선언
	printf("철수와 영희의 나이를 입력하세요 :");
	scanf_s("%d %d", &age1, &age2); //입력
	num = age1 + age2; //처리
	printf("나이의 합은 %d살입니다.\n", num); //출력
}
```

***

# 2강 | 컴파일러, 인터프리터
## 1. 컴파일이란?
> 인간이 만든 고급언어를 컴퓨터가 해석 할 수 있는 저급언어로 번역
## 2. C언어 컴파일 과정
* 1. 전처리기 `.i`
> 이미 만들어진 언어(#include <stdio.h>)와 내가 입력한 언어(void...)를 합쳐주는 과정
* 2. 컴파일러 `.s`
> 컴퓨터가 알아들을 수 있도록 번역하는 과정
* 3. 어셈블러 `.o`
> 완전히 기계어로 바꾸어주는 과정
* 4. 링커 `.exe`
> 여러 개의 오브젝트 파일을 합치거나 라이브러리를 합치는 과정
## 3. 컴파일러 
> 고급언어를 컴퓨터가 이해할 수 있는 언어로 번역\
> 번역 시간은 오래 걸리지만 번역한 후에는 다시 번역하지 않으므로 실행속도 빠름\
> 종류: C,C++,JAVA 등
## 4. 인터프리터
> 고급 언어로 작성된 프로그램을 한 줄씩 읽어 들여서 실행하는 프로그램\
> 번역과 실행이 동시에 이루어지므로 별도의 실행파일이 존재하지 않음\
> 종류: Ruby, php, javascript, Basic

***

# 3강 | 변수
## 1. 변수란
> 데이터를 저장할 수 있는 메모리의 기억공간
## 2. 데이터 타입(자료형)
| 자료형 분류 | 자료형  | 메모리 크기 | 데이터 범위                      |
|-------------|---------|--------------|----------------------------------|
| 문자형      | `char`  | 1 Byte       | -128 ~ +127                      |
| 정수형      | `short` | 2 Byte       | -32,768 ~ +32,767                |
|             | `int`   | 4 Byte       | -2,147,483,648 ~ +2,147,483,647  |
|             | `long`  | 4 Byte       | -2,147,483,648 ~ +2,147,483,647  |
| 실수형      | `float` | 4 Byte       | ~                                |
|             | `double`| 8 Byte       | ~                                |
## 3. 변수선언
* int 변수명;
* int 변수명 = 초기값;

***

# 4강 | 변수의 종류와 유효범위
## 변수의 종류
* 1. 지역변수 `{}`
> 함수/블록 안에서만 선언하고 사용하는 변수\
> 함수/블록의 종료와 함계 메모리상에서 소멸
* 2. 전역변수 `함수블록 밖에 있는 변수`
> 함수 블록 밖에서 선언하며 전체 함수에 영향을 끼침
* 3. 정적변수 `static`
> 선언된 블록 내에서만 사용 가능\
> 함수가 종료되어도 소멸되지 않고 값이 그대로 유지(프로그램이 종료될 때 소멸)
* 4. 동적변수
> Run time 시간에 메모리를 할당
> 무조건 포인터를 사용해야 함

***

# 5강 | 산술연산자
## 산술연산자 종류
구분|종류|예시|설명
--|--|--|--
이항 연산자|+ - * / %(나머지값)|3*3;|항이 두개
단항 연산자|++ --|4++;|뒤에 ++은 앞에 적힌 식을 계산 후 1증가/앞에 ++은 1증가 후 앞에 적힌 식을 계산
대입 연산자|= += -= *= /= %=|a+=3:|우선순위가 가장 낮다, a+=10 = a=a+10과 똑같고 줄여쓴 것

# 6강 | 연산자 우선순위
구분|종류|예시
--|--|--
|높음|()|괄호
|    |[]|괄호
|    |. ->|
|    |++ -- ~ !|단항
|    |* / %|산술
|    |+ -|산술
|    |<< >>|비트
|    |< <= > >=|비교
|    |== !=|관계
|    |& ^ |비트
|    |&&|논리
낮음 |= += -= *= /= %=|대입

***

# 7강 | 관계/논리연산자, 조건문
## 1. 관계연산자 종류
> 컴퓨터에서 진실은 `1`, 거짓은 `0`이다

|연산자|설명|예시|결과값|
|--|--|--|--|
|==|같음|10==9|0
|!=|같지 않음|3!=3|0
|>|크다|5>5|0
|>=|크거나 같음|5>=5|1
|<|작음|7<7|0
|<=|작거나 같음|7<=7|1
## 2. 논리연산자 종류

|연산자|설명|예시|결과값
|--|--|--|--
|!|부정|!9|0(값이 있는데 없다고 부정)
|&&|좌항,우항 다 참이여야 참|3>=3&&3>3|0(하나라도 다를 경우 0)
|OR|좌항,우항 중 하나라도 참이면 다 참|5>5OR5>=5|1(둘 다 거짓이여야 거짓)
## 3. 조건문
* 1. 단순 `if`문
> if(조건)을 만족할때의 처리
* 2. `if ~ else`문
> if(조건): 만족할 때의 처리\
> else: 조건이 아닐 때의 처리
* 다중 `if`문
> if(조건1): 조건1이 만족할 때의 처리\
> else if(조건2): 조건2가 만족할 때의 처리\
> else: 모든 조건이 아닐 때의 처리

***

# 8강 | 논리연산자, 증감연산
> 논리연산자, 증감연산(++, --) 복습

***

# 9강 | 산술연산자
> 산술연산자 복습

*** 

# 10강 | 출력형식
## 1. 출력 변환기호

기호|의미|데이터형식
--|--|--
%d|부호있는 10진수 출력|정수, 문자(ASCII code)
%f|고정 소수점으로 출력|정수, 실수
%c|문자 출력|문자 하나
%s|문자열 출력|문자열
%x|16진수 출력|정수
%o|8진수 출력|정수

* ASCII code: 문자를 숫자로 바꿔서 처리할 수 있는 문자 인코딩 표준 ex) A = 65
## 2. 정수형 자리수 지정
* ^ = 띄어쓰기
* 1) printf("값 : %d", 13);
* 2) printf("값 : %5d", 13);
> 13을 담을 공간 5개를 만듬 -> 13을 제외한 공간은 띄어쓰기
* 3) printf("값 : %05d", 13);
> 13을 담을 공간 5개를 만듬 -> ^^^13
## 3. 실수형 자리수 지정
* ^ = 띄어쓰기
* 1) printf("값 : %f", 3.26);
> 소수점 다음부터 6자리가 출력 -> 3.260000
* 2) printf("값 : %6.1f", 3.3);
> 6자리(6) 출력하는데 소수점 1개까지만 표시(.1) -> ^^^3.3
* 3) printf("값 : %-6.1f", 3.26);
> 6자리(6) 중 앞에서부터 채우고(-) 소수점 1개까지만 표시한다고 했으니 뒤는 반올림(.1) -> 3.3^^^
* 4) printf("값 : %-6.3f, 3.26);
> 6자리(6) 중 앞에서부터 채우고(-) 소수점 3개까지만 표시한다고 했으니 빈칸은 0 -> 3.260^^  

# 11강 | 진법변환, 비트연산
## 1. 진법변환
> C언어 8조 wiki 참조

## 2. 비트연산자 종류

|기호|의미|설명|예시
|--|--|--|--|
|&|비트 논리곱(AND)|두 개가 참일때만 참|5&3 = 1
|OR|비트 논리합(OR)|두 개 중 하나만 참이여도 참|5OR3 = 7
|^|비트 배타적 논리합(XOR)|두 개가 거짓일때만 참|5^3 = 6
|~|비트 NOT|양수일때 +1 후 -붙이기/음수일때 -1 후 +붙이기|~5 = -6
|>>|비트값을 우측으로 이동|우측으로 밀어 없애버림|5>>3
|<<|비트값을 좌측으로 이동|좌측으로 밀어 들어옴|5<<3

***

# 12강 | 매크로, 비트연산
## 1. 매크로란
> 반복적인 일들을 쉽게 하기 위한 것
```c
#define N 10
#define SQR(X) X*X

SQR(N); //10*10 = 100
SQR(N+2); //10+2*10+2 = 사칙연산에 의해 32
```
## 2. 시프트 연산
* `>>`
> ex) 10 >> 2 = 2\
> 설명: 10의 2진수는 1010, 2개를 우측으로 밀어 0010을 만들어주고 그 위에 8,4,2,1 모자를 씌워서 1이 있는 자리의 합이 답이 된다.
* `<<`
> ex) 10 << 2 = 40\
> 설명: 10의 2진수는 1010, 2개를 좌측으로 밀어 101000을 만들어주고 그 위에 32,16,8,4,2,1 모자를 씌워서 1이 있는 자리의 합이 답이 된다.

***

# 13강 | 삼항 연산자
* 삼항연산자란
> 조건에 따라서 다른 명령을 수행하는 연산자\
> 구조: 조건?참:거짓
```c
int a = 10 > 5?10:5;
// 10은 5보다 큼으로 참이기에 a에는 10이 저장
printf(“%d”, a);
```

*** 

# 14강 | 제어문, if/switch문
## 1. `if`문
> 조건에 따라서 다른 명령어들을 수행
## 2. `swich`문
> 주어진 값에 맞는 명령어들을 수행

> [!Caution]
> `break`사용 시 주어진 값에 맞는 명령어만 수행\
> `break` 미 사용시 주어진 값에 맞는 명령 수행 후 다음 명령들도 수행

***

# 15-17강 | 반복문, for/while/do~while문
## 1. `for`문
* for 구조
```c
for(초기식[1]; 조건식[2]; 증감식[4];)
// 초기식은 단 한번만 수행, 2~4까지 조건이 완성될 때까지 수행
{
   수행하는 작업들[3]
}
```
## 2. `while`문
* while 구조
```c
while(조건[1])
// 1~2까지 조건이 완성될 때까지 수행
{
   수행하는 작업들[2]
}
```
## 3. `do~while`문
* do~while 구조
> 무조건 한번 수행 후 조건에 따라 수행
```c
do[1]
{
   수행하는 작업들[2]
}
while(조건[3])
// 1~2까지 무조건 수행하고 3번의 조건에 따라 2~3 수행

***

# 18강 | while, if문
```c
int a = 120, b = 45;
while(a != b)
{
   if(a > b) a = a-b;
   else b = b-a;
}
printf(“%d”, a);

답은 15
```

***

# 19강 | for문, continue, break, if
## 반복문 옵션
* 1. continue
> 더 이상 아래 문장을 실행하지 않고 반복문 처음으로
* 2. break
> 반복문을 빠져나감
```c
int i, sum=0;
for(i=1; i<=10; i+=2)
{
   if(i%2&&i%3) cuntinue); //&&거짓일 경우 cuntinue 실행하지 않음
   sum += i;
}
printf(“%d”, sum);
```

***

# 20강 | 다중 for문, if문, continue, break
## 1) 다중 반복문
```c
for(i=0; i<2; i++)
{
   for(j=0; j<2;i++) //한번 돌고 나갔다가 다시 들어왔을때 메모리에 저장된 값은 리셋이 된다 ex) j=2였다가 j=0이 된다.
   {
      printf(“i:%d, j:%d”, i,j);
   }
}
```
## 2) cuntinue
> 전 값이 참이였을 때 반복문의 **위로**으로 돌아가고 거짓일 떄 cuntinue는 건너뛴다.
```c
for(i=0; i<3; i++)
{
   if(i==1) continue;
   sum++
}
```
## 3) break
> {} 블록을 완전히 **빠져나온다.**
```c
for(i=0; i<3; i++)
{
   if(i==1) break;
   sum++
}
```

## 4) 공식을 찾아내기
```c
int i, j, sum=0;
for(i=1; i<10, i++) //1~9 9번 반복
{
   for(j=1;, j<10; j++)
   {
      if(j%3==0) continue; //1~9 중 3,6,9를 제외한 6번 증가
      if(i%4==0) break; //1~9 중 4와 8을 제외한 7번 반복
      sum++
   }// 6*7=42
}
```

***

# 21~22강 | 배열
## 1. 배열이란
> **같은 자료형**의 변수를 연속적으로 묶어 놓은 저장공간
## 2. 배열의 선언
> 자료형 배열명 개수
```c
int a [5];
a[0] = 10;
a[2] = 20;
a[6] = 60; //오류발생
```
a[0]|a[1]|a[2]|a[3]|a[4]|a[5]
==|==|==|==|==|==
10|  |20|  |  |

## 3) 2차원 배열
> 같은 자료형의 변수를 **행과 열**의 연속적인 공간으로 묶어 놓은 것
```c
int a[2][3];
```
a[0][0]|a[0][1]|a[0][2]
--|--|--
a[1][0]|a[1][1]|a[1][2]

> 컴퓨터는 1차원 배열처럼 밑줄이 윗줄 오른편에 붙는다.
## 4) 공식 찾아보기
```c
char msg[50] = “Hello World! Good Luck!; //문자 하나가 들어갈 공간 생성
int i = 2, number = 0;
while(msg[i] != ‘!’) //i에 담긴 글자가 !와 같아질 때까지 9번 반복
{
   if(msg[i] == ‘a’||mag[i] == ‘e’|| msg[i] == ‘i’||msg[i] == ‘o’||msg[i[ == ‘u’)
      number++ //‘o’가 두번 있었기 때문에 n은 2
   i++ //9번 반복으로 2였던 i는 11
}
```
## 5) swap 알고리즘
> 두 변수의 값을 서로 바꾸는 과정
```c
void main()
{
   int i;
   char ch;
   char str[7] = “nation”;
   for(i=0; i<4, i++)
   {
      ch = str[5-i];
      str[5-i] = str[i];
      str[i] = ch;
   }
printf(“%s\n”, str);
return 0;
}
```
> 답은 notian

***

# 23강 | 포인터
> `*` 주소를 값으로 변환\
> `&` 값을 주소로 변환
## 1. 포인터란
> 메모리의 위치를 표현한 기호
## 2. 포인터 변수 선언
```c
int *a; //a는 포인터 변수
a* = 10;
printf(“%d”, a);
printf(“%d”, * int a [5];
```

***

# 24강 | scanf와 변수
# scanf란
> 사용자의 키보드로 입력받을 떄 사용하는 함수\
> 형식 ex) scanf("%d", &변수(변수의주소));

***

# 25~28강 | 배열과 포인터
> 기본상식: 배열과 포인터는 주소를 가지고 있다.
```c
#include <stdio.h>
int main()
{
	int i;
	int a[] = { 10,20,30,40,50,60,70,80,90,100 };
	int* ptr = a + 3;
	for (i = 0; i < 5; ++i)
		printf("%d", *(ptr + i) - 3);
}
```
* 배열과 포인터의 관계
> 주소를 가진 포인터에 배열을 사용해 값을 입력할 수 있다.\
> ex) int a[5]; / int* b = a; / a[2] = 10; / b[2] = 20;
```c
#include <stdio.h>
int main()
{
	int a[] = { 1,2,4,8 };
	int* p = a;
	p[1] = 3;
	a[1] = 4;
	p[2] = 5;
	printf("%d %d\n", a[1] + p[1], a[2] + p[2]);
}
```
* 포인터와 ++ 이용해 배열 값 입력
```c
#include <stdio.h>
int main()
{
	int a[4] = { 10,20,30 };
	int* p = a;
	p++;
	*p++ = 100;
	*++p = 200;
	printf("a[0]=%d, a[1]=%d, a[2]=%d, a[3]=%d", a[0], a[1], a[2], a[3]);
}
```
* 포인터와 +++ 이용해 배열 값 입력
```
#include <stdio.h>
int main()
{
	int num[4] = { 1,2,3,4 };
	int* pt = num;
	pt++;
	*pt++ = 5;
	*pt++ = 10;
	pt--;
	*pt++ += 20; //num[3]의 20을 더하고 pt++ 후연산을 하라는 뜻
	printf("%d %d %d %d", num[0], num[1], num[2], num[3]);
}
```

***

# 29~30강 | 2차원 배열과 포인터
* 2차원 배열이란
> [행]과 [열]로 구분한다.\
> 배열은 순서대로 주소를 배정받지만 행의 변수명은 달라서 변의 부여된 시작 주소는 각각 다르다.
```c
#include <stdio.h>
int main()
{
	int data[][3] = { 1,3,4,5,2,9,6,8,7 };
	int* p = data[1];
	int x, y;
	x = *p;
	y = *(p + 2);
	printf("x+%d, y=%d\n", x, y);
}
```


# 31~34강 | 포인터 배열
> 배열의 요소가 포인터(메모리주소)로 이루어진 것
```c
#include <stdio.h>
int main()
{
	static char* c[] = {"aaa","bbb","ccc"};
	printf("%s", *(c + 1));
}
//cpp가 아닌 c로 작업
```
* 띄어쓰기도 배열공간 차지
```c
#include <stdio.h>
int main()
{
	char* array1[2] = { "Good morning","C language" };
	printf("%s\n", array1[0] + 5);
	printf("%c\n", *(array1[1] + 6));
}
```
* 배열의 주소를 담은 변수를 담은 포인터
```c
#include <stdio.h>
int main()
{
	int a[2][3] = { {-3,14,5}, {1,-10,8} };
	int* b[] = { a[0],a[1] };
	int* p = b[1];
	printf("%d\n", *b[1]);
	printf("%d\n", *(++p)); //포인터가 담은 변수의 주소 연
	printf("%d\n", *(--p - 2)); //포인터가 담은 변수의 주소 연산
}
```
* 배열이 가진 값의 값 `**`
```c
#include <stdio.h>
int main()
{
	int* arr[3];
	int a = 12, b = 24, c = 36;
	arr[0] = &a;
	arr[1] = &b;
	arr[2] = &c;
	printf("%d\n", *arr[1] + **arr + 1);
}
```

***

# 35강 | 구조체, 포인터 이동
## 1) 구조체란
> 여러 변수들을 모아서 하나의 객체를 구성할 때 사용하는 사용자 정의 타입 객체
## 2) 구조체 구성 `struct`
> struct 구조체명{멤버변수1...};
## 3) 구조체 정의 및 사용
* 1) 기본적인 사용법 `.`
```c
#include <stdio.h>
int main()
{
	struct person //person 구조체 생성
	{
		char* name;
		int age; //변수 선언
	};
	struct person user1; //person 구조체의 user라는 변수 생성(name과 age를 담고 있다)
	user1.name = "h user";
	printf("%s", user1.name);
}
```
* 2) 간단한 구조체 변수 생성
```c
#include <stdio.h>
int main()
{
	struct person //구조체 생성
	{
		char* name;
		int age;
	} test; //간단하게 구조체의 변수 생성
	test.name = "h.user";
	test.age = 40;
	printf("%s:%d", test.name, test.age);
}
```
* 3) 구조체의 변수를 포인터로 생성 `->`
```c
#include <stdio.h>
int main()
{
	struct person
	{
		char* name;
		int age;
	};
	struct person* p; //구조체 변수를 포인터로 선언
	p->name = "test_2";
	p->age = 40; //-> 사용해 값을 담
	printf("%s:%d", p->name, p->age);
}
```
* 4) 실전 문제
```c
#include <stdio.h>
int main()
{
	struct list
	{
		int* fp;
	} data, * p;
	int x[] = { 100,200,300,400 };
	p = &data; //p에 있던 fp는 없다고 생각, data를 가르키고 있기 때문
	p->fp = x + 1; //x가 갖고 있던 주소값에 1을 더
	printf("%d", *(++p->fp)); //p->fp가 하나의 변수이기에 ++변수이다.
	return 0;
}
```

***

# 36강 | 배열포인터
* 배열포인터란
> 배열의 시작 주소값을 저장할 수 있는 포인터\
> ex) int (*in) [3]: int형 배열포인터 in 선언 후 들어오는 모든 값을 논리적으로 3으로 나눈다(값을 나눔x, 값의 자리를 나눔)
```c
#include <stdio.h>
#include <stdlib.h>
#define N 3
int main(void)
{
	int (*in)[N], * out, sum = 0;
	in = (int (*)[N]) malloc(N * N * sizeof(int)); //3*3 2차원 배열
	out = (int*)in;
	for (int i = 0; i < N * N; i++) out[i] = i;
	for (int i = 0; i < N; i++)
		sum += in[i][i];
	printf("%d", sum);
	return 0;
}
```
* malloc 이란
> 어떤 메모리를 할당해주는 것

***

# 37강 | 함수
* 함수란
> 반복적인 수행을 정의해 놓은 작은 프로그램 단위
* 함수구조
```c
반환타입 함수명(인자들...)
{
  수행할 작업1
  수행할 작업2
}
```
> return: 반환한다. void: 반환하지 않는다. 

```c
#include <stdio.h>
void swap(int a, int b) //반환을 하지 않는 타입이라서 아래 코드는 의미가 없다.
{
	int temp;
	temp = a;
	a = b;
	b = temp;
}
int main()
{
	int k, j;
	k = 3;
	j = 2;
	swap(k, j); //여기서 제어권은 위에 함수로 넘어간다.
	printf("k = %d, j = %d", k, j); //결과값은 함수 전후 동일하다.
}
```

***

# 38강 | 함수와 반복문
```c
#include <stdio.h>
int func(int n)
{
	if (n < 2)
		return n;
	else
	{
		int i, tmp, curent = 1, last = 0;
		for (i = 2; i <= n; i++)
		{
			tmp = curent;
			curent += last;
			last = tmp;
		}
		return curent;
	}
}
int main (void)
{
	int num;
	printf("%d\n", func(5)); //함수 선언으로 제어권은 위 함수로 옴겨진다.
	return 0;
}
```

***

# 39강 | 함수와 변수의 유효범위
```c
#include <stdio.h>
int a = 1, b = 2, c = 3; //전역변수
int f(void)
{
	int b, c;
	a = b = c = 4; //해당 함수 안에는 a가 없기에 전역변수인 a의 값을 변경
	return(a + b + c); //12 값이 리
};
int main(void)
{
	printf("%3d\n", f()); //%3d는 3칸 중 뒤부터 채우기, 함수로 제어권 넘어가기
	printf("%3d%3d%3d\n", a, b, c);
	return 0;
}
```

***

# 40~47강 | 함수에 주소전달
* 리턴 시 연산자 우선순위
```c
#include <stdio.h>
int f(int* i, int j)
{
	*i += 5;
	return(2 * *i + ++j); //연산자 우선순위로 j=21, 2 곱하기 15는 30으로, 51 값이 리턴된다.
}
int main (void)
{
	int x = 10, y = 20;
	printf("%d", f(&x, y));
	printf("%d %d\n", x, y);
}
```
* 함수 속 변수 확인
```c
#include <stdio.h>
int foo(int a, int *b)
{
	int c;
	*b = a + 1;
	c = a - 1;
	return c;
}
void main()
{
	int a = 5;
	int b = 3;
	int c = 0;
	b = foo(a, &c);
	c = foo(b, &a);
	printf("a=%d b=%d c=%d", a, b, c);
}
```
* 배열을 이용한 주소전달
```c
#include <stdio.h>
void swap(int a, int* b)
{
	int temp;
	temp = a;
	a = *b;
	*b = temp;
};
void main()
{
	int value = 3, list[4] = { 1,3,5,7 };
	int i;
	swap(value, &list[0]);
	swap(list[2], &list[3]);
	swap(value, &list[value]);
	for (i = 0; i < 4; i++)
		printf("%d", list[i]);
}
```
* 포인터 집중 문제
```c
#include <stdio.h>
void change(int* px, int* py, int pc, int pd)
{
	*px = *py + pd;
	*py = pc + pd;
	pc = *px + pd;
	pd = *px + *py;
}
void main(void)
{
	int a = 10, b = 20, c = 30, d = 40;
	change(&a, &b, c, d);
	printf("a=%d, b=%d, c=%d, d=%d", a, b, c, d);
}
```
* 배열 + 실수
```
#include <stdio.h>
double h(double* f, int d, double x)
{
	int i;
	double res = 0.0;
	for (i = d - 1; i >= 0; i--)
	{
		res = res * x + f[i];
	}
	return res;
}
int main()
{
	double f[] = { 1,2,3,4 };
	printf("%3.1f\n", h(f, 4, 2));
	return 0;
}
```
* 배열과 ++, -- 연산
```c
#include <stdio.h>
void func(int* a, int b, int* c)
{
	int x;
	x = *a;
	*a = x++;
	x = b;
	b = ++x;
	--(*c);
}
int main()
{
	int a, b, c[1];
	a = 20;
	b = 20;
	c[0] = 20;
	func(&a, b, c);
	printf("a=%d b=%d c=%d", a, b, c[0]);
	return 0;
}
```
* () 위치 중요
```c
#include <stdio.h>
void func(int* m, int* x, int y)
{
	int i = 0, n = 0;
	y = *x;
	n = *(m + 1) + (*m + 2); //주소 연산 + 주소가 가진 값에 연산
	*x = ++n;
}
int main()
{
	int num[3] = { 1,3,6 };
	int a = 10, b = 30;
	func(num, &a, b);
	printf("a=%d, b=%d\n", a, b);
	return 0;
}
```

***

# 48강 | 함수가 주소를 리턴
```c
#include <stdio.h>
int* func(int a, int* x)
{
	a = a + 10;
	x = x + 1; //주소 연산
	*x = *x * 2; //연산하여 주소의 값에 값을 넣기
	return x;
}
int main()
{
	int i;
	int x = 10;
	int* p;
	int a[100];
	for (i = 0; i < 100; i++)
		a[i] = i * 10;
	p = func(x, a);
	printf("sum=%d", x + a[0] + a[1] + p[0] + p[1]); //p의 시작주소는 a[1]이다.
}
```

***

# 49~52강 | STATIC 변수
* static 변수란
> 처음에만 초기, 그 이후로는 전역변수처럼 존재\
> 초기값이 지정이 안되면 자동으로 0이 대입

* 변수 초기값 구분 주의
```
#include <stdio.h>
void funCount()
{
	int num = 0;
	static int count;
	printf("num=%d, count=%d\n", ++num, count++);
}
int main()
{
	int num;
	for (num = 0;num < 2;num++)
		funCount();
	return 0;
}
```
* 반복문 + static 변수
```c
#include <stdio.h>
int fo(void)
{
	int var1 = 1;
	static int var2 = 1;
	return (var1++) + (var2++);
}
int main()
{
	int i = 0, sum = 0;
	while (i < 3)
	{
		sum = sum + fo();
		i++;
	}
	printf("sum=%d\n", sum);
}
```
* 구분 연습
```c
#include <stdio.h>
int funcA(int n)
{
	static int s = 1;
	s *= n;
	return s;
}
int funcB(int n)
{
	int s = 1;
	s *= n;
	return s;
}
int main()
{
	int s1, s2;
	s1 = funcA(2);
	printf("F1 = %d,", s1);
	s1 = funcA(3);
	printf("F2 = %d,", s1);
	s2 = funcB(2);
	printf("F3 = %d,", s2);
	s2 = funcB(3);
	printf("F4 = %d,", s2);
}
```
* 전역 변수와 static 변수
```c
#include <stdio.h>
int a = 10;
int b = 20;
int c = 30;
void func(void)
{
	static int a = 100;
	int b = 200;
	a++;
	b++;
	c = a;
}
void main()
{
	func();
	func();
	printf("a=%d, b=%d, c=%d\n", a, b, c);
}
```

***

# 53~57강 | 재귀함수
* 재귀함수란
> 함수 내에서 자기 함수를 다시 호출하는 함수\
> 박스라고 생각하고 밑에서부터 쌓아두었다가 일괄 처리\
> 함수 안에 함수가 있다면 재귀함수 

* 곱하기
```c
#include <stdio.h>
int func(int num)
{
	if (num == 1)
		return 1;
	else
		return num * func(num - 1); //num*f(num-1) 형태로 쌓고 상수가 나오면 위에서 아래로 계
} 
void main()
{
	int i;
	for (i = 5; i >= 0; i--)
	{
		if (i % 2 == 1)
			printf("func(%d) : % d\n", i, func(i));
	}
}
```
* 나눗셈의 나머지
```c
#include <stdio.h>
int f(int n)
{
	if (n > 0)
		return n % 10 + f(n / 10);
	else
		return 0;
}
void main()
{
	int result;
	result = f(123);
	printf("%d\n", result);
}
```
* 뺄셈과 덧셈
```c
#include <stdio.h>
int func(int n)
{
	if (n % 2 == 1)
		n = n - 1;
	if (n == 0)
		return 0;
	return(func(n - 2) + n);
}
int main()
{
	int result;
	result = func(19);
	printf("result = %d\n", result);
}
```
* 상자 필요없는 코
```c
#include <stdio.h>
int my(int i, int j)
{
	if (i < 3) i = j = 1;
	else
	{
		i = i - 1;
		j = j - i;
		printf("%d, %d, ", i, j);
		return my(i, j);
	}
}
void main()
{
	my(5, 14);
}
```
* 조건문
```c
#include <stdio.h>
int recursion(int n)
{
	if (n < 5) return 1;
	else if (n % 5 == 1)
		return n + recursion(n - 1);
	else recursion(n - 1);
}
void main()
{
	int n = recursion(16);
	printf("%d", n);
}
```

***

# 58~60강 | 중복 재귀함수
> 함수 내에서 자기 함수를 두번 호출하는 함수\
> 호출 함수를 두개로 나눠서 피라미드 형태로 아래로 계산하기

* 연습 문제(1)
```c 
#include <stdio.h>
int recur(int a, int b)
{
	if (a <= 1)
		return a * b;
	else
		return a * recur(a - 1, b + 1) + recur(a - 1, b);
}
void main()
{
	int a = 3, b = 2;
	printf("%d\n", recur(a, b));
}
```
* 연습문제(2)
```
#include <stdio.h>
int sub(int n)
{
	if (n == 0) return 0;
	if (n == 1) return 1;
	return (sub(n - 1) + sub(n - 2));
}
void main()
{
	int a = 0;
	a = sub(4);
	printf("%d", a);
}
```
* 연습문제(3)
```
#include <stdio.h>
int fib(int n)
{
	if (n == 0) return 0;
	if (n == 1) return 1;
	return(fib(n - 1) + fib(n - 2));
}
void main()
{
	int a;
	a = fib(5);
	printf("%d", a);
}
```
