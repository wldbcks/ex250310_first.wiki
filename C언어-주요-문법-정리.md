C 언어는 절차적이고 구조적 언어로, 시스템 프로그래밍 및 다양한 소프트웨어 개발에 많이 사용됩니다. C 언어의 주요 문법을 아래와 같이 정리할 수 있습니다:

### 1. **주석 (Comments)**
   - **한 줄 주석**: `//` 뒤에 주석을 작성
     ```c
     // 이것은 한 줄 주석입니다.
     ```
   - **여러 줄 주석**: `/*`로 시작하고 `*/`로 끝나는 형태
     ```c
     /* 이것은
        여러 줄 주석입니다. */
     ```

### 2. **변수 선언 (Variable Declaration)**
   - 변수는 사용 전에 반드시 선언해야 합니다.
     ```c
     int a;        // 정수형 변수 a
     float b;      // 실수형 변수 b
     char c;       // 문자형 변수 c
     ```

### 3. **자료형 (Data Types)**
   - C 언어의 기본 자료형:
     - `int`: 정수형
     - `float`: 부동소수점형
     - `double`: 더 정밀한 부동소수점형
     - `char`: 문자형
   - `void`: 반환값이 없는 함수나 포인터를 나타낼 때 사용

### 4. **입력 및 출력 (Input/Output)**
   - **출력**: `printf()` 함수 사용
     ```c
     printf("Hello, World!\n");
     ```
   - **입력**: `scanf()` 함수 사용
     ```c
     int num;
     scanf("%d", &num);
     ```

### 5. **연산자 (Operators)**
   - **산술 연산자**: `+`, `-`, `*`, `/`, `%`
     ```c
     int sum = a + b;
     int mod = a % b;
     ```
   - **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
     ```c
     if (a > b) {
         // a가 b보다 크다
     }
     ```
   - **논리 연산자**: `&&`, `||`, `!`
     ```c
     if (a > 0 && b < 0) {
         // a는 양수이고 b는 음수
     }
     ```

### 6. **조건문 (Conditional Statements)**
   - `if`, `else if`, `else`
     ```c
     if (a > b) {
         // a가 b보다 크면
     } else if (a == b) {
         // a와 b가 같으면
     } else {
         // 그 외의 경우
     }
     ```

### 7. **반복문 (Loops)**
   - **for 문**:
     ```c
     for (int i = 0; i < 10; i++) {
         printf("%d\n", i);
     }
     ```
   - **while 문**:
     ```c
     int i = 0;
     while (i < 10) {
         printf("%d\n", i);
         i++;
     }
     ```
   - **do-while 문**:
     ```c
     int i = 0;
     do {
         printf("%d\n", i);
         i++;
     } while (i < 10);
     ```

### 8. **함수 (Functions)**
   - 함수 선언 및 정의:
     ```c
     int add(int a, int b) {
         return a + b;
     }
     ```
   - 함수 호출:
     ```c
     int result = add(5, 3);
     ```

### 9. **배열 (Arrays)**
   - 배열은 동일한 타입의 여러 값을 저장할 수 있는 자료구조입니다.
     ```c
     int arr[5];  // 정수형 배열 5개
     arr[0] = 10;
     arr[1] = 20;
     ```
   - 배열의 크기는 고정되어 있습니다.

### 10. **포인터 (Pointers)**
   - 포인터는 변수의 메모리 주소를 저장하는 변수입니다.
     ```c
     int a = 10;
     int *ptr = &a;  // a의 주소를 ptr에 저장
     printf("%d\n", *ptr);  // ptr이 가리키는 값(즉, a의 값)을 출력
     ```

### 11. **구조체 (Structures)**
   - 서로 다른 데이터 타입을 묶어 하나의 새로운 데이터 타입을 만들 수 있습니다.
     ```c
     struct Person {
         char name[50];
         int age;
     };

     struct Person p1;
     p1.age = 25;
     strcpy(p1.name, "John");
     ```

### 12. **매크로 (Macros)**
   - `#define`을 사용하여 상수를 정의하거나 코드 조각을 매크로로 정의
     ```c
     #define PI 3.14
     #define MAX(a, b) ((a) > (b) ? (a) : (b))

     int result = MAX(10, 20);  // 20
     ```

### 13. **헤더 파일 (Header Files)**
   - 표준 라이브러리나 사용자 정의 함수들이 포함된 파일로, `#include` 지시어로 포함할 수 있습니다.
     ```c
     #include <stdio.h>
     #include <stdlib.h>
     ```

### 14. **메모리 관리 (Memory Management)**
   - 동적 메모리 할당: `malloc()`, `calloc()`, `realloc()`
     ```c
     int *arr = (int*) malloc(sizeof(int) * 10);
     ```
   - 동적 메모리 해제: `free()`
     ```c
     free(arr);
     ```

### 15. **파일 입출력 (File I/O)**
   - 파일 열기: `fopen()`
   - 파일 읽기: `fscanf()`, `fgets()`, `fread()`
   - 파일 쓰기: `fprintf()`, `fputs()`, `fwrite()`
   - 파일 닫기: `fclose()`
     ```c
     FILE *fp = fopen("file.txt", "r");
     if (fp != NULL) {
         // 파일을 열고 처리
         fclose(fp);
     }
     ```

### 16. **종료 (Exit)**
   - 프로그램 종료: `exit()` 또는 `return`을 사용
     ```c
     return 0;  // main 함수에서 프로그램 종료
     exit(0);   // exit() 함수로 프로그램 종료
     ```

이 외에도 C 언어는 다양한 고급 기능과 라이브러리를 제공합니다. C 언어의 문법을 잘 이해하면, 효율적이고 강력한 프로그램을 작성할 수 있습니다.