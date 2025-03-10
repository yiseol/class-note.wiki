### 1. **기본 구조**
```c
#include <stdio.h>  // 헤더 파일 포함

int main() {
    // 프로그램 코드
    return 0;  // 종료 값 반환
}
```

### 2. **변수 선언과 초기화**
```c
int x = 10;   // 정수형 변수 x 선언 및 초기화
float y = 3.14;  // 실수형 변수 y 선언 및 초기화
char z = 'A';  // 문자형 변수 z 선언 및 초기화
```

### 3. **입력과 출력**
- **출력:** `printf()` 함수 사용
```c
printf("Hello, World!\n");  // 화면에 "Hello, World!" 출력
```

- **입력:** `scanf()` 함수 사용
```c
int x;
scanf("%d", &x);  // 정수형 변수 x에 입력 받기
```

### 4. **연산자**
- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
```c
int sum = 10 + 5;  // 덧셈
int product = 10 * 5;  // 곱셈
```

- **비교 연산자**: `==`, `!=`, `>`, `<`, `>=`, `<=`
```c
if (a == b) {  // a와 b가 같다면
    printf("a는 b와 같다");
}
```

- **논리 연산자**: `&&`, `||`, `!`
```c
if (a > 0 && b < 10) {  // a는 0보다 크고 b는 10보다 작다면
    printf("조건이 참");
}
```

- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`
```c
a = 5;  // a에 5를 대입
a += 3;  // a에 3을 더한 값 대입 (a = a + 3)
```

### 5. **조건문 (if, else, switch)**
- **if문**
```c
if (x > 0) {
    printf("x는 양수입니다");
} else {
    printf("x는 0 이하입니다");
}
```

- **switch문**
```c
switch (day) {
    case 1:
        printf("월요일");
        break;
    case 2:
        printf("화요일");
        break;
    default:
        printf("잘못된 입력");
}
```

### 6. **반복문 (for, while, do-while)**
- **for문**
```c
for (int i = 0; i < 10; i++) {
    printf("%d ", i);  // 0부터 9까지 출력
}
```

- **while문**
```c
int i = 0;
while (i < 10) {
    printf("%d ", i);  // 0부터 9까지 출력
    i++;
}
```

- **do-while문**
```c
int i = 0;
do {
    printf("%d ", i);  // 0부터 9까지 출력
    i++;
} while (i < 10);
```

### 7. **배열**
```c
int arr[5] = {1, 2, 3, 4, 5};  // 크기가 5인 정수형 배열 선언 및 초기화
printf("%d", arr[0]);  // 배열의 첫 번째 요소 출력
```

### 8. **함수**
- **함수 정의와 호출**
```c
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);  // 함수 호출
    printf("%d", result);  // 7 출력
    return 0;
}
```

- **함수 선언 (프로토타입)**
```c
int add(int, int);  // add 함수 선언

int main() {
    int result = add(3, 4);
    printf("%d", result);
    return 0;
}

int add(int a, int b) {
    return a + b;
}
```

### 9. **포인터**
```c
int a = 10;
int *ptr = &a;  // a의 주소를 ptr에 저장
printf("%d", *ptr);  // ptr이 가리키는 값 출력 (10)
```

### 10. **구조체 (struct)**
```c
struct Person {
    char name[50];
    int age;
};

struct Person p1 = {"John", 30};
printf("%s, %d", p1.name, p1.age);  // John, 30 출력
```

### 11. **파일 입출력**
- **파일 열기, 쓰기, 읽기**
```c
FILE *fp = fopen("file.txt", "w");  // 파일 열기
fprintf(fp, "Hello, file!");  // 파일에 텍스트 쓰기
fclose(fp);  // 파일 닫기

fp = fopen("file.txt", "r");  // 파일 읽기 모드로 열기
char str[100];
fgets(str, 100, fp);  // 파일에서 문자열 읽기
printf("%s", str);  // 파일에서 읽은 문자열 출력
fclose(fp);  // 파일 닫기
```

### 12. **메모리 동적 할당 (malloc, free)**
```c
int *arr = (int *)malloc(5 * sizeof(int));  // 동적 메모리 할당
arr[0] = 10;  // 배열의 첫 번째 요소에 값 할당
free(arr);  // 동적 메모리 해제
```

### 13. **헤더 파일**
- 표준 라이브러리 헤더 파일들을 포함할 때 사용:
```c
#include <stdio.h>   // 입출력 함수 사용
#include <stdlib.h>  // 동적 메모리 할당, 프로그램 종료 등의 함수
#include <string.h>  // 문자열 관련 함수들
```