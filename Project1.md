# 1. Brief explanations about how to implement and how it operates

이번 과제의 목표는 **C-Minus Scanner**를 구현하는 것입니다. 

구현의 목표는 C-Minus로 작성된 소스 코드를 읽어와서, **Lexical Analysis**를 통해 **Token**을 생성한 결과를 출력하는 것입니다.

C-Minus에는 아래의 6가지 **Reserved words (Keywords)**가 존재하며, (모두 lower-case)

```c
int void if else while return 
```

아래의 19가지 **Symbols**가 존재합니다.

```c
+ - * / < <= > >= == != = ; , ( ) [ ] { }
```

그리고 **Identifier**와 **number**의 Rule은 아래와 같습니다.

```
ID = letter(letter|digit)*
NUM = digit digit*
```

또한 **Whitespaces**는 **Token**들을 구분하는데 사용되며, 각 line의 첫 번째 또는 마지막에 오는 Whitespaces는 무시됩니다.

마지막으로 **Comments**는 C와 비슷하게 `/* */` 로 사용되지만 `//` 는 사용되지 않으며, 

Comments는 중첩(nested)될 수 없습니다.

그럼 이제 아래에서 두 가지 방법을 통해 구현한 C-Minus Scanner에 대해 설명하도록 하겠습니다.

## Method 1 : C Implementation

첫 번째 방법은 Custom C code를 통해 구현하는 방법입니다.

**DFA**를 통해 Token을 ****Recognize 하도록 구현하였고, 앞에서 설명한 C-Minus에 따라 Token을 생성하기 위해서 수정한 부분을 아래에서 설명하도록 하겠습니다.

페이지 수가 너무 초과되어 수정한 부분의 소스 코드는 따로 첨부하지 않았으니 양해부탁드립니다.

### `globals.h`

---

1.

Reserved words의 개수가 6개이므로, 기존 8개에서 6개로 `MAXRESERVED` 를 수정하였습니다.

---

2.

Token 종류를 저장하는 `enum TokenType` 을 수정하여, 위에서 설명한 Token들이 전부 포함되도록 하였습니다.

### `main.c`

---

1.

`NO_PARSE` 를 `FALSE`에서 `TRUE`로 바꿔서 Parse와 함께가 아닌 Scanner만 실행되도록 하였습니다.

---

2.

생성한 Token들을  `printToken` 함수를 통해 출력하기 위해, `TraceScan` 을 `TRUE`로 변경해주었습니다.

### `util.c`

생성한 Token들을 출력하는 `printToken` 함수의 내용을 수정하였습니다.

C-Minus에 맞지 않은 Reserved words, symbols는 삭제하고, C-Minus에서 빠진 Reserved words나 symbols를 추가하였습니다.

### `scan.c`

---

1.

DFA에서 State로 사용되는 `enum StateType` 을 수정하였습니다.

C-Minus에는 Assign이 `:=`가 아닌 `=` 이므로, 이와 같이 불필요한 `INASSIGN` state는 삭제해주었고,

`==`, `<=`와 같이, 다른 Token(`=`, `<`)과 중복될 수 있는 문자가 입력되는 경우를 처리하기 위해 `IN~` state를 추가하였습니다.

---

2.

`scan.c` 파일의 `getToken` 함수에서 생성한 **ID(identifier)**가 Reserved words인지 판단하는데 `reservedLookup` 함수가 호출됩니다.

C-Minus의 Reserved words는 기존 소스 코드와 다르기 때문에, `reservedLookup` 함수에서 참조하는 `reservedWords` struct 배열을 수정하였습니다.

기존 배열에서 C-Minus의 6개 Reserved words가 배열의 원소가 되도록 수정하였습니다.

---

3.

이번 C-Minus Scanner에서 DFA를 통해 Token들을 생성하는 가장 중요한 함수인 `getToken` 함수도 역시 수정하였습니다.

먼저, `getNextChar` 함수를 통해 읽어온 문자가 `=`, `<`, `>`, `!`, `/` 인 경우, 다른 Token들과 중복될 수 있기 때문에 각자에 맞는 `IN~` state로 변경해주었습니다.

참고로 `printToken` 함수에서 어쩌피 ID, NUM, ERROR가 아닌 경우에는 입력 받은 문자열을 출력해주지 않기 때문에, 

`save = FALSE;` 코드가 필요 없긴 하지만 의미를 위해 명시적으로 추가해주었습니다.

그리고 주의할 점이, `!`의 경우 뒤에 `=`가 나오지 않고 단독으로 사용된다면, `printToken`함수에 `ERROR`와 함께 입력 받은 문자인 `!`가 전달되어야 하기 때문에 `save = FALSE;` 코드를 추가해주지 않아야 합니다.

그리고 C-Minus symbols에 포함되지만 기존 소스 코드에서 빠져있던 `[`, `]`, `{`, `}`, `,`는,

다른 Token과 겹치지 않는 Token이기 때문에 바로 `state` 를 `DONE`으로 변경한 후 `currentToken`을 알맞게 설정하여 `printToken` 함수에서 출력해주도록 추가해주었습니다.

이제 아래에서 DFA state 내부에 존재하는 `INEQ`, `INLT` state 등을 처리하기 위해 코드를 추가하였습니다.

예를 들어 `<`문자 뒤에 연속하여 바로  `=` 가 들어와서, `LT`이 아닌 `LE`가 되는 것과 같이,

중복되는 Token에서 예상되는 문자가 입력되면 `state` 를 `DONE`으로 바꾼 후 `currentToken`을 Token에 알맞게 설정해주도록 하였습니다.

만약 예상되는 문자가 입력되지 않으면 단독 Token으로 처리하기 위해, 

추가로 입력 받은 문자를 `ungetNextChar` 함수로 제거하고 `state = DONE;` 으로 설정 후 `currentToken` 을 이전에 입력 받은 문자에 해당하는 Token에 알맞게 설정해주었습니다.

참고로 위에서 설명하였듯이, `INNE` state에서 연속적으로 `=`문자가 들어오지 않는 경우 `!`는 존재하지 않는 Token이기 때문에, `state = DONE;` 으로 설정 후 `currentToken = ERROR`로 설정해주었습니다.

그리고 `COMMENT` Token의 경우 `/*` 로 시작하기 때문에, `/`인 `OVER` Token과 겹칠 수 있기 때문에, `INOVER` state에서 시작해서 `*`가 입력되는 경우 `INCOMMENT` state로 변경해주었고,

이외의 경우 `ungetNextChar` 함수로 추가로 입력 받은 문자를 제거한 후 `state = DONE;` 으로 설정 후 `currentToken`을 `OVER`로 설정해주었습니다.

`INCOMMENT` state에서는 Comments를 닫는 `*/` 가 입력될 때 까지 모든 문자를 무시하도록 하였고, `EOF`가 오는 경우만 `state = DONE;` 으로 설정 후 `currentToken` 을 `ENDFILE`로 설정하여 `main.c`에서 `getToken` 함수를 호출하는 반복문이 종료되도록 하였습니다.

만약 `*`가 오면 `INCOMMENT_` state로 이동하여 `/`를 기다리도록 하였고,

`INCOMMENT_` state에서는 `/`가 오면, 주석을 끝내고 다시 입력을 받기 위해 `START` state로 변경해주도록 하였습니다.

`INCOMMENT_` state에서도 `EOF`는 `INCOMMENT` state와 동일하게 처리하였으며, `/`가 입력되지 않으면 다시 주석으로 들어가야 하기 때문에 `INCOMMENT` state로 변경해주었습니다.

마지막으로 C-Minus에서 ID는 위에서 설명했듯이 `letter` 뒤에 `digit`이 등장할 수 있기 때문에, 

`INID` state에서 `!isalpha(c)` 조건뿐만 아니라, `!isdigit(c)` 조건도 and로 참이 될 때만 ID의 state를 끝내도록 하였습니다.

---

Method  1의 구현 설명은 여기까지이며, Method 2의 구현에 대한 설명을 이어가도록 하겠습니다.

## Method 2 : Lex(Flex) Implementation

`tiny.l` 파일의 내용을 수정하여 C-Minus에 맞도록 `cminus.l` 파일을 생성하였습니다. 수정한 부분은 아래와 같습니다.

---

1.

```c
identifier  {letter}({letter}|{digit})*
```

C-Minus에는 identifier(ID)에 digit도 들어올 수 있기 때문에 위와 같이 identifier를 수정하였습니다.

---

2.

Reserved words와 symbols들을 C-Minus에 맞도록, 필요 없는 부분은 삭제하고 빠진 부분은 추가하였습니다.

---

3.

Comments의 경우, C-Minus는 Tiny와 달리 `{ }`가 아닌 `/* */`를 사용하기 때문에 수정하였습니다.

`/*` 안에 들어온 경우 주석 안에 들어왔기 때문에 입력을 받으며 계속 무시해주고, 

주석에서 빠져나가는 조건은 `prevChar` 변수를 추가하여, 현재 입력 받은 문자가 `/` 인데 바로 이전에 입력 받은 문자가 `*` 인 경우 주석에서 빠져나오도록 하였습니다.

매번 위 조건을 검사하며, 조건에 맞지 않는 경우 `prevChar = currentChar;` 로 업데이트하여 다음 입력에서 이전 입력을 사용할 수 있도록 하였습니다.

---

그럼 이제, 컴파일 환경과 C-Minus 예시 코드와 함께 실행 결과에 대해 분석해보도록 하겠습니다.

# 2. Compilation enviroment and method

OS 환경은 `Ubuntu 20.04.6 LTS` 버전이며,  `gcc` 버전은 `9.4.0`입니다.  

제출한 압축 파일의 `Project1` 디렉토리 내에서 `Makefile`을 통한 아래의 두 command를 쉘에 입력하여,

구현한 소스 코드를 컴파일한 실행파일을 생성할 수 있습니다.

```bash
$ make cminus_cimpl # Method 1 : C Implementation
$ make cminus_lex   # Method 2 : Lex(Flex) Implementation
```

참고로, **Method 2** **방법**을 사용하기 위해서는 `flex`를 설치해야하는데, 아래의 명령어를 통해 `flex`를 설치한 후, 위의 두 번째 `make` 커맨드를 쉘에 입력하면 컴파일이 가능합니다.

```bash
$ sudo apt-get install flex
```

생성한 실행 파일을 실행하는 방법은, command line argument로 소스 코드가 적힌 파일의 경로를 전달하면 됩니다.

command line argument로 전달한 파일 내에는 **Lexical Analysis**를 통해 분석할 C-Minus소스 코드가 작성되어 있어야 하며, 실행 결과를 통해 생성된 **Token**들은 `stdout`에 출력되게 됩니다.

예를 들어 `Project1` 디렉토리 내에서, `Project1/example/test1.txt` 파일을 **Method 1**의 실행 파일로 **Lexical Analysis**을 통해 분석한 결과를 확인하기 위해서는, 쉘에 아래의 command를 입력하면 됩니다.

```bash
$ ./cminus_cimpl example/test1.txt
```

그럼 마지막으로 Method 1과 Method 2로 구현한 실행 파일과 함께,

`example` 디렉토리에 존재하는 여러 예시 소스 코드들에 대한 실행 결과를 분석해보도록 하겠습니다.

# 3. Result of some examples

Method 1과 Method 2는 동일한 기능을 하는 C-Minus Scanner를 구현하였기 때문에,

테스트하였을 때, 두 방법으로 구현한 실행 파일의 실행 결과는 동일하였습니다.

따라서, 여기서는 Method 1로 구현한 `cminus_cimpl` 파일을 실행한 결과로 설명할 것이지만 Method 2로 구현한 `cminus_lex` 파일을 실행한 결과도 당연히 동일합니다.

먼저, 과제에서 예시로 주어진 두 test 파일의 실행 결과는 result 파일의 내용과 동일하게 잘 실행되는 것을 확인할 수 있었습니다.

구현할 때 약간 복잡했던 Comments가 잘 구현되었는지 확인하기 위해, 

새로 생성해본  `Project1/example/test3.txt` 파일을 실행해보겠습니다.

### `test3.txt`

해당 파일의 내용은 아래와 같습니다.

```
/* test3.txt /* nested comments*/*/

// int a; int b; int c; 

/ * A */

/* * / B **/

/* C

```

실행 결과는 아래와 같으며, `result3.txt` 파일에 실행 결과를 저장해두었습니다.

```bash
juhyeongkim@cs:~/compilers/Project1$ ./cminus_cimpl example/test3.txt

TINY COMPILATION: example/test3.txt
        1: *
        1: /
        3: /
        3: /
        3: reserved word: int
        3: ID, name= a
        3: ;
        3: reserved word: int
        3: ID, name= b
        3: ;
        3: reserved word: int
        3: ID, name= c
        3: ;
        5: /
        5: *
        5: ID, name= A
        5: *
        5: /
        10: EOF
```

결과가 위와 같이 나오는 이유를 하나씩 분석해보겠습니다.

**먼저 line 1에서,** C-Minus에는 Nested comments가 허용되지 않기 때문에, 

```bash
/* test3.txt /* nested comments*/
```

까지 Comments로 해석되고 뒤의 `*/` 부분은 `TIMES`와 `OVER` Token으로 해석되어 출력됩니다.

그리고 **line 3에서** C와 달리 C-Minus는 `//` 가 주석으로 사용되지 않기 때문에, 

`//` 또한 2개의 `OVER` Token으로 해석되어 각각 출력되고, line 3의 나머지 Token들도 정상적으로 해석되어 출력되게 됩니다.

**또한 line 5에서** Comments을 열고 닫는 `/*`와 `/*`에서 **Whitespaces**가 끼어 있으면 Comments로 해석되지 않습니다.

따라서, line 3처럼 각 Token으로 해석되어 출력되게 됩니다.

**line 7**도 line 5와 동일하게 Comments를 여는 부분의 `/*` 뿐만 아니라 `*/`도 WhiteSpaces가 끼어 있으면 Comments로 해석되지 않기 때문에 중간의 `* /`가 Comments를 닫지 않고 마지막의 `*/`가 Comments를 닫아서 line 7은 출력되지 않습니다.

그리고 `**/` 으로 `*`가 중복된 경우도 잘 처리되는지 확인하였습니다.

**마지막으로 line 9에서**, C-Minus에서 닫는 Comments인 `*/`가 오지 않아도 `/*` 뒤의 모든 부분은 Comments로 처리하고 EOF를 만났을 때, 에러 없이 EOF를 출력하고 종료하면 되기 때문에 **line 9**는 출력되지 않습니다.

### `test4.txt`

1. **Reserved words**를 잘 구분하는지
2. **ID**와 **NUM**을 잘 구분하는지
3. `!`만 입력된 경우 ERROR를 잘 처리하는지

확인하기 위해 `test4.txt` 파일을 만들어서 테스트해보았습니다.

해당 파일의 내용은 아래와 같습니다.

```
int ab;

int a13b;

int 123abc;

while

return

if

else

for

! 

!=

\

{

```

실행 결과는 아래와 같으며, `result4.txt` 파일에 실행 결과를 저장해두었습니다.

```bash
juhyeongkim@cs:~/compilers/Project1$ ./cminus_cimpl example/test4.txt 

TINY COMPILATION: example/test4.txt
        1: reserved word: int
        1: ID, name= ab
        1: ;
        3: reserved word: int
        3: ID, name= a13b
        3: ;
        5: reserved word: int
        5: NUM, val= 123
        5: ID, name= abc
        5: ;
        7: reserved word: while
        9: reserved word: return
        11: reserved word: if
        13: reserved word: else
        15: ID, name= for
        17: ERROR: !
        19: !=
        21: ERROR: \
        23: {
        24: EOF
```

먼저, **line 1**와 **line 3**에서 **ID** Token을 잘 생성하는 것을 확인할 수 있습니다.

ID는 첫 번째 문자가 letter인 경우 뒤에 letter뿐만 아니라 digit가 와도 되기 때문에 `a13b` 가 가능한 것을 알 수 있습니다.

그리고 **line 5**를 보면, ID Token은 digit로 시작할 수 없기 때문에, NUM과 ID로 분할되어 Token이 생성되는 것을 확인할 수 있습니다.

**line 7, 9, 11, 13**에서는 지정해준 Reserved words가 Token으로 잘 해석되는 것을 확인할 수 있고,

**line 15**의 `for`는 Reserved words로 등록해주지 않았기 때문에 ID로 해석되는 것을 알 수 있습니다.

또한, **line 17**에서 `!` 뒤에 `=`가 오지 않아서 `NE` Token이 만들어지지 않는 경우 ERROR를 생성하는 것을 알 수 있고, **line 19, 23**에서 `NE`와 `LCURLY` Token이 잘 생성되는 것을 확인할 수 있습니다.

**line 21**에서는 정의하지 않은 symbols인 `\`가 입력된 경우 ERROR를 잘 출력하는 것도 확인할 수 있습니다.

그럼 여기까지 작성을 마치겠습니다. 감사합니다.