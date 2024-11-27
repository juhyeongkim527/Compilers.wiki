# 1. Brief explanations about how to implement and how it operates

이번 과제의 목표는 **C-Minus Parser**를 구현하는 것입니다. 

[Project 1] 에서 구현한 Scanner를 통해, C-Minus source code에서 Token을 생성하고, 이를 Parsing하는 AST를 Print 하는 것이 구체적인 목표입니다.

아래는 Parser 구현을 위해 수정한 파일 내용입니다.

### `globals.h`

```c
typedef enum
{
   VarDeclK,
   ...
   ConstK,
} NodeKind;

/* NodeType is used for type checking */
typedef enum
{
   Int,
   Void,
   IntArray,
   VoidArray
} NodeType;

#define MAXCHILDREN 3

typedef struct treeNode
{
   struct treeNode *child[MAXCHILDREN];
   struct treeNode *sibling;
   int lineno;

   /* StmtKind, ExpKind를 NodeKind로 통합 */
   NodeKind nodekind;

   /* ExpType -> NodeType 통합 */
   NodeType type;

   /* union attr 멤버 그대로 사용 (Stmt, Exp 통합) */
   TokenType op;
   int val;
   char *name;

   /* 1. If Statement: <-> If-Else Statment:
    * 2. Non-value Return Statement <-> Return Statement:
    * 를 구분하기 위한 flag 변수 */
   int flag;
} TreeNode;
```

`util.c`에서 **StmtNode와 ExpNode를 구분하지 않고** 전부 `newTreeNode` 를 통해 `TreeNode`로 선언하기 위해서, 주석의 설명처럼 기존 구조체의 멤버들을 전부 통합하였습니다.

`flag` 변수는 주석의 설명처럼, 파싱 결과에 따라 Syntax tree 출력을 위해 Statement를 구분하는 변수입니다.

그리고 그에 따라서 `NodeKind`에 Stmt와 Exp를 구분하지 않고 모든 kind를 멤버로 등록해주었습니다.

`Nodetype`에는 과제 명세에 나온대로 4가지 타입을 멤버로 등록해주었습니다.

### `main.c`

```c
#define NO_PARSE FALSE // TRUE로 설정하면 Parser 이전까지만 실행
/* set NO_ANALYZE to TRUE to get a parser-only compiler */
#define NO_ANALYZE TRUE // TRUE로 설정하면 Analyzer 이전까지만 실행
...
int TraceScan = FALSE; // Parser를 위해 FALSE로 변경
int TraceParse = TRUE; // Parser를 위해 TRUE로 변경
...
fprintf(listing, "\nC-MINUS COMPILATION: %s\n", pgm);
```

1. Parser 까지만 실행
2. Parser 결과만 출력
3. 실행 결과의 제목을 **Tiny** → **C-MINUS**로 수정

하는 코드를 차례대로 구현하였습니다.

### `util.c`

```c
TreeNode *newTreeNode(NodeKind nodekind)
{
  TreeNode *t = (TreeNode *)malloc(sizeof(TreeNode));
  int i;
  if (t == NULL)
    fprintf(listing, "Out of memory error at line %d\n", lineno);
  else
  {
    for (i = 0; i < MAXCHILDREN; i++)
      t->child[i] = NULL;
    t->sibling = NULL;
    t->nodekind = nodekind; // parameter로 받은 nodeType에 따라 구분
    t->lineno = lineno;
    t->flag = FALSE;
  }
  return t;
}
```

`newStmtNode`, `newExpNode` 로 노드를 구분하지 않고 전부 `TreeNode`하나로 할당하기 위해서 `newTreeNode` 함수를 추가하였습니다.

이에 따라 `util.h`에도 기존의 `newStmtNode`, `newExpNode`는 주석처리하고, `TreeNode *newTreeNode(NodeKind);`함수를 선언해주었습니다.

그리고 `void printTree(TreeNode *tree)` 함수를 수정하였습니다.

`tree->nodekind`를 확인하며, 강의 자료에 맞게 Syntax tree의 node들의 출력을 알맞게 구현하였습니다.

여기서 `type`을 출력하는 경우, 4가지 `type` 중 어떤 타입을 출력할지 결정하기 위해서 `tree->type`을 통해 알맞은 `type`을 리턴해주는 `char *find_type(NodeType type)` 함수를 정의하였습니다.

### `cminus.y`

```
%token IF WHILE RETURN INT VOID
%nonassoc RPAREN
%nonassoc ELSE 
%token ID NUM EQ NE LT LE GT GE LPAREN LBRACE RBRACE LCURLY RCURLY SEMI COMMA ERROR 
%left PLUS MINUS 
%left TIMES OVER 
%right ASSIGN
```

수업에서 배웠던 것처럼 위와 같이 **Declarations Section**에, Shift-Reduce Conflict가 발생하지 않도록 Token들의 Precedence와 Associative를 구현하였습니다.

`IF`, `RPAREN`, `ELSE`의 Precedence를 지정하여, 가장 가까운 `if`가 아니라 Reduce를 통해 바깥쪽 `if`에 `else`가 매칭되지 않도록 Shift를 강제하여 Dangling Else Problem을 해결하였습니다.

**Rules Section**은 코드가 너무 길어서 첨부하지 않았지만, 과제 명세의 **Grammar for C-Minus**와 **AST Output Format-1, 2, 3**을 구현하도록 `TreeNode`와 `TreeNode->child`를 정확히 설정하였습니다.

# 2. Compilation enviroment and method

OS 환경은 `Ubuntu 20.04.6 LTS` 버전이며,  `gcc` 버전은 `9.4.0`입니다.  

제출한 압축 파일의 `Project2` 디렉토리 내에서 `Makefile`에 정의된 아래의 command를 쉘에 입력하여 구현한 cminus_parser 실행파일을 생성할 수 있습니다.

```bash
$ make cminus_parser
```

참고로, `Makefile`에 `yacc`을 실행하기 위해서는 사전에 아래와 같이 `bison`을 설치해야 합니다.

```bash
$ sudo apt install bison
```

그리고, `make`를 통해 생성한 `cminus_parser` 을 통해 Parsing할 C-Minus 소스 코드 파일 경로를 Command-line argument로 전달해주면 됩니다.

참고로, Token은 [Project 1]에서 구현한 Scanner를 통해 생성됩니다.

예를 들어 `Project2` 디렉토리 내에서, `Project2/example/test1.txt` 파일을 Parsing하기 위해서는 아래의 command를 쉘에 입력하면 됩니다.

```bash
$ ./cminus_parser example/test1.txt
```

그럼 뒤에서 `example` 디렉토리에 존재하는 여러 예시 소스 코드들에 대한 실행 결과를 분석해보도록 하겠습니다.

# 3. Result of some examples

모든 테스트케이스 파일들은 `example` 디렉토리에 존재합니다.

## `test1.txt`, `test2.txt`

먼저, 과제 명세와 함께 주어진 테스트케이스인 `test1.txt`, `test2.txt` 에 대한 실행 결과는 동일하게 나오는 것을 확인할 수 있었습니다.

아래의 두 커맨드를 사용해서 `result1.txt` 과 `result2.txt` 파일을 생성한 후, 과제 명세에 주어진 결과와 `diff`를 해봤을 때 파일 이름 외에 Syntax tree 내용은 아래와 같이 동일하게 나오는 것을 확인하였습니다.

```bash
$ ./cminus_parser example/test1.txt > example/result1.txt
$ ./cminus_parser example/test2.txt > example/result2.txt
 
$ diff example/result1.txt example/correct_result1.txt 
2c2
< C-MINUS COMPILATION: example/test1.txt
---
> C-MINUS COMPILATION: ./test.1.txt

$ diff example/result2.txt example/correct_result2.txt 
2c2
< C-MINUS COMPILATION: example/test2.txt
---
> C-MINUS COMPILATION: ./test.2.txt
```

## `test3.txt`

Dangling Else Problem이 잘 해결되었는지 확인하기 위해 아래와 같이 강의 자료에 나와있는 소스 코드를 `test3.txt` 파일에 저장하여 테스트해보았습니다.

```
void main(void) 
{ 
    if ( a < 0 ) 
        
        if ( a > 3 ) 
            a = 3; 
        
        else a = 4; 
}
```

실행을 위한 command는 아래와 같으며, `result3.txt` 파일에 실행 결과를 저장해두었습니다.

```bash
$ ./cminus_parser example/test3.txt > example/result3.txt 
```

페이지 수가 너무 많아지는 것을 염려하여 실행 결과는 첨부하지 않았지만, `result3.txt` 에서 실행 결과를 확인할 수 있습니다.

실행 결과 강의 자료에 나와있는 것과 동일하게 `else`가 가장 가까운 2번째 `if`에 잘 매칭되는 것을 확인할 수 있었습니다.

## `test4.txt`

약간 더 복잡한 Dangling Else에서도 Ambiguity가 잘 해결되는지 확인하기 위해, 아래와 같은 소스 코드를 `test4.txt` 파일에 저장하여 테스트해보았습니다.

```
void main(void) 
{ 
    int abcPos;
    int abPos;
    int aPos;
    int aNeg;
    if (a > 0)
        if (b > 0)
            if (c > 0)
                return abcPos;
            else
                return abPos;
        else
            return aPos; 
    else
        return aNeg;
}
```

실행을 위한 command는 아래와 같으며, `result4.txt` 파일에 실행 결과를 저장해두었습니다.

```bash
$ ./cminus_parser example/test4.txt > example/result4.txt 
```

아래와 같이 실행 결과를 분해해서 차례대로 분석해보면, 첫 번째로 제일 안쪽의 If-Else Statement가 매핑 된 것을 확인할 수 있습니다.

```
if (c > 0)
    return abcPos;
else
    return abPos;
    
-----------------------

If-Else Statement:
  Op: >
    Variable: name = c
    Const: 0
  Return Statement:
    Variable: name = abcPos
  Return Statement:
    Variable: name = abPos
```

그리고 두 번째로, 바로 바깥의 If-Else Statement가 매핑 된 것을 확인할 수 있습니다.

```
if (b > 0)
...
else
    return aPos; 
  
-----------------------

If-Else Statement:
  Op: >
    Variable: name = b
    Const: 0
	...
  Return Statement:
    Variable: name = aPos
```

마지막으로, 제일 바깥의 If-Else Statement가 매핑 된 것을 확인할 수 있습니다.

```
if (a > 0)
...
else
    return aNeg;
  
-----------------------

If-Else Statement:
  Op: >
    Variable: name = a
    Const: 0
	...
  Return Statement:
    Variable: name = aNeg
```

## `test5.txt`

1. `foo` 함수를 통해 Void Parameter와 Array Variable Declaration이 잘 되는지 확인
2. `bar` 함수를 통해, Array Indexing Expression이 잘되는지 확인
3. `main` 함수 내에서 Call과 Non-value Return Statement이 잘 되는지 확인

하기 위해서 아래의 소스 코드를 `test5.txt` 파일에 저장하여 테스트해보았습니다.

```
int global;

int foo(void){
    int arr[5];
    int var;
    var = 0;
    var = arr[var];
    return var;
}

int bar(int param){
    int arr[5];
    int ret;

    ret = arr[param * 2];
    return ret;
} 

void main(void){
    int fooRet;
    int barRet;
    
    fooRet = foo();
    barRet = bar(2);
    
    return;
}
```

실행을 위한 command와 결과는 아래와 같으며, `result5.txt` 파일에 실행 결과를 저장해두었습니다.

```bash
$ ./cminus_parser example/test5.txt > example/result5.txt
```

```

C-MINUS COMPILATION: example/test5.txt

Syntax tree:
  Variable Declaration: name = global, type = int
  Function Declaration: name = foo, return type = int
    Void Parameter
    Compound Statement:
      Variable Declaration: name = arr, type = int[]
        Const: 5
      Variable Declaration: name = var, type = int
      Assign:
        Variable: name = var
        Const: 0
      Assign:
        Variable: name = var
        Variable: name = arr
          Variable: name = var
      Return Statement:
        Variable: name = var
  Function Declaration: name = bar, return type = int
    Parameter: name = param, type = int
    Compound Statement:
      Variable Declaration: name = arr, type = int[]
        Const: 5
      Variable Declaration: name = ret, type = int
      Assign:
        Variable: name = ret
        Variable: name = arr
          Op: *
            Variable: name = param
            Const: 2
      Return Statement:
        Variable: name = ret
  Function Declaration: name = main, return type = void
    Void Parameter
    Compound Statement:
      Variable Declaration: name = fooRet, type = int
      Variable Declaration: name = barRet, type = int
      Assign:
        Variable: name = fooRet
        Call: function name = foo
      Assign:
        Variable: name = barRet
        Call: function name = bar
          Const: 2
      Non-value Return Statement
```

위에서 확인하고 싶었던 3가지 내용이 전부 정상적으로 파싱되었음을 확인할 수 있었습니다.

그럼 여기까지 작성을 마치겠습니다. 감사합니다.