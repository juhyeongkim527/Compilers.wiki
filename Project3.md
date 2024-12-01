<p>이름 : 김주형</p>
<p>학번 : 2021093518</p>
<p>학과 : 컴퓨터소프트웨어학부</p>
<h1>1. Brief explanations about how to implement and how it operates</h1>
<p>이번 과제의 목표는 <strong>C-Minus Sematic Analyzer</strong>를 구현하는 것입니다.</p>
<p>먼저, Analysis 하고자 하는 C-MINUS source code를 지정해주면, [Project 1, 2] 에서 구현한 Scanner와 Parser를 통해 AST가 자동으로 생성됩니다.</p>
<p>그 다음으로는, 이번 프로젝트에서 구현한 Semantic Analyzer를 통해 처음 AST를 Traverse하며 <strong>Symbol table</strong>을 만들고, 해당 Symbol table과 함께 다시 AST를 Traversal하며 <strong>Type checking</strong>을 진행합니다.</p>
<p>이 과정에서 넣어준 C-MINUS source code의 <strong>Semantic errors</strong>를 찾는 것이 이번 과제의 주요 목표입니다</p>
<p>그럼 이번 과제의 구현을 위해 어떤 파일의 내용을 수정하였는지 언급하며 함께 구현에 대해 설명해보도록 하겠습니다.</p>
<h2><code>cminus.y</code></h2>
<p>과제 명세에 따라 Function / Variable Declararion, Expressions (+ assignments), Statment의 <code>lineno</code>를 맞추기 위해 [Project 2]에서 작성했던 <code>cminus.y</code> 파일의 <code>lineno</code> 부분을 수정하였습니다.</p>
<h2><code>global.h</code></h2>
<p><code>undetermined</code> 타입을 <code>NodeType</code>에 추가하였고, <code>struct treeNode</code> 에 Scope를 나타내기 위해서 <code>scope</code> 멤버를 추가하였습니다.</p>
<h2><code>main.c</code></h2>
<p>Semantic Analysis를 위해 <code>NO_ANALYZE</code>를 <code>FALSE</code>로 설정하고, <code>NO_CODE</code>를 <code>TRUE</code>로 설정하였습니다.</p>
<p>그리고 <code>TraceAnalyze</code>는 에러 결과만 확인하기 위해 <code>FALSE</code>로 두었습니다.</p>
<h2><code>symtab.h</code></h2>
<p>기존 <code>BucketListRec</code>에 심볼 정보를 추가하기 위해 <code>TreeNode *</code>를 멤버로 추가하였고, Scope를 나타내기 위해 <code>ScopeListRec</code> 구조체를 정의하였습니다.</p>
<p>그리고 <code>symtab.c</code>에서 Symbol Table을 구현하기 위해 정의한 여러 함수들을 선언해두었습니다.</p>
<h2><code>symtab.c</code></h2>
<p>Symbol Table을 구현하기 위해 여러 함수들을 정의하였습니다.</p>
<ol>
<li>
<p>전체 Scope와, 현재 Scope와 Location을 확인하기 위해 <code>scopeList</code>, <code>scopeStack</code>, <code>location</code> 배열을 선언하였습니다.</p>
</li>
<li>
<p>Symbol Table을 빌드하는 과정을 Stack 구조의 <code>ScopeStack</code>으로 진행하였기 때문에 <code>Stack</code> 관련 함수와 <code>create</code> 함수를 정의하였습니다.</p>
</li>
<li>
<p><code>st_insert</code> 함수를 수정하여, 현재 접근하는 Scope인 Stack의 Top Scope에서 Bucket을 가져와서 Scope와 BucketList에 <code>TreeNode</code>를 추가하도록 하였습니다.</p>
</li>
<li>
<p><code>VarDeclK</code>, <code>CallK</code>, <code>VarExpK</code> 에서 심볼이 이미 정의되어 있다면, 다시 심볼을 insert하지 않고 이를 참조하여 <code>lineno</code>만 새로 추가하기 위해 <code>st_insert_lineno</code> 함수를 구현하였습니다.</p>
</li>
<li>
<p><code>memloc</code> 대신 <code>BucketList</code>를 가져오기 위해 <code>st_lookup_return_bucket</code> 함수를 구현하였고, <code>st_lookup</code> 함수도 간단히 수정하였습니다. 그리고 Global Scope가 아닌, 현재 scope 내에서만 심볼을 찾기 위한 <code>st_lookup_current_scope</code> 도 추가하였습니다.</p>
</li>
<li>
<p>디버깅 용도로 <code>PrintSymTab</code> 함수도 명세와 유사한 출력 형식으로 구현하였습니다. 디버깅을 대부분 <code>analyze.c</code>의 <code>traverse</code> 함수와 <code>checkNode</code>, <code>insertNode</code> 함수에서 진행하여서 이외의 <code>print</code> 함수는 구현하지 않았습니다.</p>
</li>
</ol>
<h2><code>analyze.c</code></h2>
<ol>
<li>
<p>과제 명세에 나온 Error 핸들러 함수들을 차례대로 구현하였습니다.</p>
</li>
<li>
<p>Built-in function인 <code>int input (void)</code> 와 <code>void output (int value)</code> 함수를 Scope와 Symbol Table에 insert해주는 <code>push_built_in_functions</code> 함수를 구현하였습니다.</p>
</li>
<li>
<p><code>traverse</code> 함수의 <code>preProc</code>, <code>postProc</code> 함수를 각각 <code>preProcCheckNode</code>, <code>postProcInsertNode</code>로 정의하였습니다.</p>
</li>
</ol>
<p><code>preProcCheckNode</code>는 Compound Statement를 만나면 현재 <code>scope</code>를 <code>ScopeStack</code>에 push하여 현재 스코프 정보를 변경하고, Function Declaration 노드를 만나면 현재 함수의 이름을 저장하여 Return시 Type Error를 확인하는데 이용합니다.</p>
<p><code>postProcInsertNode</code>는 반대로 Compound Statement를 만나면 현재 Scope를 pop하여 이전 Scope로 돌아가는데 사용합니다.</p>
<ol start="4">
<li>
<p><code>buildSymtab</code> 함수를 수정하여, Global Scope를 생성해서 <code>ScopeStack</code>에 해당 Scope를 push하고 앞에서 정의해준 <code>push_built_in_functions</code>를 호출하여 <code>input</code>, <code>output</code> 함수도 Symbol Table과 Scope에 등록해주도록 하였습니다. 그리고, <code>traverse</code>를 통해 <code>insertNode</code> 함수를 호출하며 Symbol Table에 AST를 등록해주는 기능을 하도록 하였습니다.</p>
</li>
<li>
<p><code>insertNode</code>를 수정하여, AST의 각 심볼들을 Symbol Table에 Insert하면서 동시에 Undeclared Error와 Redefined Error를 찾을 수 있도록 구현하였습니다.
아래에 <code>traverse</code>를 통해 <code>insertNode</code>에서 다루는 <code>TreeNode</code>의 <code>nodekind</code>에 따른 수행을 표로 정리하였습니다.</p>
</li>
</ol>

Case | 수행
-- | --
VarDeclK | - Void 또는 VoidArray 타입 선언 시 에러 발생


<h1>2. Compilation enviroment and method</h1>
<p>OS 환경은 <code>Ubuntu 20.04.6 LTS</code> 버전이며,  <code>gcc</code> 버전은 <code>9.4.0</code>입니다.</p>
<p>제출한 압축 파일의 <code>Project3</code> 디렉토리 내의 <code>Makefile</code>에 정의된 아래의 command를 쉘에 입력하여, 앞에서 구현한 <strong>cminus_semantic</strong> 실행 파일을 생성할 수 있습니다.</p>
<pre><code class="language-bash">$ make cminus_semantic 
</code></pre>
<p>그리고, <code>make</code>를 통해 생성한 cminus_semantic 파일을 통해, 분석할 C-Minus 소스 코드 파일 경로를 Command-line argument로 전달해주면 됩니다.</p>
<p>예를 들어 <code>Project3</code> 디렉토리 내에서, <code>Project3/example/test_1.cm</code> 파일을 분석하기 위해서는 아래의 command를 쉘에 입력하면 됩니다.</p>
<pre><code class="language-bash">$ ./cminus_semantic example/test_1.cm
</code></pre>
<p>그럼 뒤에서 <code>example</code> 디렉토리에 존재하는 여러 예시 소스 코드들에 대한 실행 결과를 분석해보도록 하겠습니다.</p>
<h1>3. Result of some examples</h1>
<p>모든 테스트케이스 파일들은 <code>example</code> 디렉토리에 존재합니다.</p>
<p>먼저, 과제 명세와 함께 주어진 <code>test_1~4.cm</code> 파일은 전부 테스트 후 결과가 동일하게 나오는 것을 확인하였습니다.</p>
<p>그리고, 더욱 많은 케이스에 대해 살펴보기 위해 과제 명세의 8페이지부터 19페이지 까지의 모든 예시 소스코드를 수행해본 후, 실행 결과를 저장해두었습니다.</p>
<p>실행 결과는 전부 과제 명세의 예시와 동일한 것을 확인하였고, 차례대로 <code>example/</code> 디렉토리 내의 <code>basic_output/</code>, <code>undeclared/</code>, <code>lineno/</code>,<code>invalid_operation/</code> 디렉토리에 소스 코드와 실행 결과를 저장해두었습니다.</p>
<p>예를 들어 <code>example/undeclared/undeclared_4.cm</code> 파일에 대한 Semantic Analysis 결과를 확인하기 위해서는,</p>
<p>제출한 <code>Project3/</code> 디렉토리 내에서 앞에서 설명했던 <code>make</code>로 생성한 <code>cminus_semantics</code> 실행 파일과 함께 아래의 command 중 하나를 실행하면 쉘 또는 파일으로 확인할 수 있습니다.</p>
<pre><code class="language-bash">$ ./cminus_semantic example/undeclared/undeclared_4.cm 
$ ./cminus_semantic example/undeclared/undeclared_4.cm &gt; example/undeclared/result_4.txt
</code></pre>
<h2><code>example/self_test/test.cm</code></h2>
<p>과제 명세의 테스트 케이스에서 다루지 않았거나 복잡한 여러 경우에 대해 확인하기 위해 <a href="http://test.cm"><code>test.cm</code></a> 테스트 파일을 작성하여 추가적으로 테스트를 해보았습니다.</p>
<p>파일의 내용과 실행 결과는 아래와 같습니다.</p>
<pre><code class="language-c">void main(void)
{
    {
        int x;
        int y;
    }
    x;
    x;
    y;

    k();
    k();
    
    z = x + y;
    
    return;
}

int arrayError(void){
    
    int x;
    int y[3];
    
    x[5] = 3;
    y[main()] = 3;
    
    return y;
}

void main(void)
{
}
</code></pre>
<pre><code class="language-bash">$ ./cminus_semantic example/self_test/test.cm &gt; example/self_test/result.txt 
</code></pre>
<pre><code>
C-MINUS COMPILATION: example/self_test/test.cm
Error: undeclared variable &quot;x&quot; is used at line 7
Error: undeclared variable &quot;y&quot; is used at line 9
Error: undeclared function &quot;k&quot; is called at line 11
Error: undeclared variable &quot;z&quot; is used at line 14
Error: Symbol &quot;main&quot; is redefined at line 30 (already defined at line 1 )
Error: Invalid function call at line 11 (name : &quot;k&quot;)
Error: Invalid function call at line 12 (name : &quot;k&quot;)
Error: invalid operation at line 14
Error: invalid assignment at line 14
Error: Invalid array indexing at line 24 (name : &quot;x&quot;). indexing can only allowed for int[] variables
Error: Invalid array indexing at line 25 (name : &quot;y&quot;). indicies should be integer
Error: Invalid return at line 27
</code></pre>
<p>먼저, <code>main</code> 함수 내부에서 <code>x</code> 와 <code>y</code>는 내부 Scope인 <code>main.0</code>에 선언되어 있기 때문에, line 7, 9 <code>main</code>에서 참조할 수 없는 것을 확인하였습니다.</p>
<p>그리고 line 14의 <code>z = x + y;</code> 또한 <code>x</code>와 <code>y</code>가 <code>undetermined</code> 타입이기 때문에 operation과 assignment 에러가 잘 나타나는 것을 확인할 수 있습니다.</p>
<p>그리고 <code>arrayError</code> 함수에서 line 24, 25의 Array indexing error도 잘 확인되는 것을 알 수 있고, 리턴 타입이 <code>int</code>  인데 <code>int[]</code> 타입인 <code>y</code>를 리턴했을 때인 line 27에서도 error를 잘 출력하는 것을 확인할 수 있었습니다.</p>
<p>그리고 마지막으로 <code>main</code> 함수의 redefined 에러도 line 30에서 잘 출력하는 것을 확인할 수 있었습니다.</p>
<p>그럼 여기까지 작성을 마치겠습니다. 감사합니다.</p>
<!-- notionvc: 058d956c-f810-48ee-b09c-762584b81dff -->이름 : 김주형

학번 : 2021093518

학과 : 컴퓨터소프트웨어학부

# 1. Brief explanations about how to implement and how it operates

이번 과제의 목표는 **C-Minus Sematic Analyzer**를 구현하는 것입니다. 

먼저, Analysis 하고자 하는 C-MINUS source code를 지정해주면, [Project 1, 2] 에서 구현한 Scanner와 Parser를 통해 AST가 자동으로 생성됩니다.

그 다음으로는, 이번 프로젝트에서 구현한 Semantic Analyzer를 통해 처음 AST를 Traverse하며 **Symbol table**을 만들고, 해당 Symbol table과 함께 다시 AST를 Traversal하며 **Type checking**을 진행합니다.

이 과정에서 넣어준 C-MINUS source code의 **Semantic errors**를 찾는 것이 이번 과제의 주요 목표입니다 

그럼 이번 과제의 구현을 위해 어떤 파일의 내용을 수정하였는지 언급하며 함께 구현에 대해 설명해보도록 하겠습니다.

## `cminus.y`

과제 명세에 따라 Function / Variable Declararion, Expressions (+ assignments), Statment의 `lineno`를 맞추기 위해 [Project 2]에서 작성했던 `cminus.y` 파일의 `lineno` 부분을 수정하였습니다.

## `global.h`

`undetermined` 타입을 `NodeType`에 추가하였고, `struct treeNode` 에 Scope를 나타내기 위해서 `scope` 멤버를 추가하였습니다.

## `main.c`

Semantic Analysis를 위해 `NO_ANALYZE`를 `FALSE`로 설정하고, `NO_CODE`를 `TRUE`로 설정하였습니다.

그리고 `TraceAnalyze`는 에러 결과만 확인하기 위해 `FALSE`로 두었습니다.

## `symtab.h`

기존 `BucketListRec`에 심볼 정보를 추가하기 위해 `TreeNode *`를 멤버로 추가하였고, Scope를 나타내기 위해 `ScopeListRec` 구조체를 정의하였습니다.

그리고 `symtab.c`에서 Symbol Table을 구현하기 위해 정의한 여러 함수들을 선언해두었습니다.

## `symtab.c`

Symbol Table을 구현하기 위해 여러 함수들을 정의하였습니다.

1. 전체 Scope와, 현재 Scope와 Location을 확인하기 위해 `scopeList`, `scopeStack`, `location` 배열을 선언하였습니다.

2.  Symbol Table을 빌드하는 과정을 Stack 구조의 `ScopeStack`으로 진행하였기 때문에 `Stack` 관련 함수와 `create` 함수를 정의하였습니다.

3. `st_insert` 함수를 수정하여, 현재 접근하는 Scope인 Stack의 Top Scope에서 Bucket을 가져와서 Scope와 BucketList에 `TreeNode`를 추가하도록 하였습니다.

4. `VarDeclK`, `CallK`, `VarExpK` 에서 심볼이 이미 정의되어 있다면, 다시 심볼을 insert하지 않고 이를 참조하여 `lineno`만 새로 추가하기 위해 `st_insert_lineno` 함수를 구현하였습니다.

5. `memloc` 대신 `BucketList`를 가져오기 위해 `st_lookup_return_bucket` 함수를 구현하였고, `st_lookup` 함수도 간단히 수정하였습니다. 그리고 Global Scope가 아닌, 현재 scope 내에서만 심볼을 찾기 위한 `st_lookup_current_scope` 도 추가하였습니다.

6. 디버깅 용도로 `PrintSymTab` 함수도 명세와 유사한 출력 형식으로 구현하였습니다. 디버깅을 대부분 `analyze.c`의 `traverse` 함수와 `checkNode`, `insertNode` 함수에서 진행하여서 이외의 `print` 함수는 구현하지 않았습니다.

## `analyze.c`

1. 과제 명세에 나온 Error 핸들러 함수들을 차례대로 구현하였습니다.

2. Built-in function인 `int input (void)` 와 `void output (int value)` 함수를 Scope와 Symbol Table에 insert해주는 `push_built_in_functions` 함수를 구현하였습니다.

3. `traverse` 함수의 `preProc`, `postProc` 함수를 각각 `preProcCheckNode`, `postProcInsertNode`로 정의하였습니다. 

`preProcCheckNode`는 Compound Statement를 만나면 현재 `scope`를 `ScopeStack`에 push하여 현재 스코프 정보를 변경하고, Function Declaration 노드를 만나면 현재 함수의 이름을 저장하여 Return시 Type Error를 확인하는데 이용합니다.

`postProcInsertNode`는 반대로 Compound Statement를 만나면 현재 Scope를 pop하여 이전 Scope로 돌아가는데 사용합니다.

4. `buildSymtab` 함수를 수정하여, Global Scope를 생성해서 `ScopeStack`에 해당 Scope를 push하고 앞에서 정의해준 `push_built_in_functions`를 호출하여 `input`, `output` 함수도 Symbol Table과 Scope에 등록해주도록 하였습니다. 그리고, `traverse`를 통해 `insertNode` 함수를 호출하며 Symbol Table에 AST를 등록해주는 기능을 하도록 하였습니다.

5. `insertNode`를 수정하여, AST의 각 심볼들을 Symbol Table에 Insert하면서 동시에 Undeclared Error와 Redefined Error를 찾을 수 있도록 구현하였습니다.
아래에 `traverse`를 통해 `insertNode`에서 다루는 `TreeNode`의 `nodekind`에 따른 수행을 표로 정리하였습니다.

| Case | 수행 |
| --- | --- |
| **`VarDeclK`** | - `Void` 또는 `VoidArray` 타입 선언 시 에러 발생
- 배열로 선언된 경우 타입을 `IntArray`로 설정 
- 현재 스코프에 같은 이름의 변수가 있는지 확인: 있으면 `redefinedSymbolError` 발생, 없으면 심볼 테이블에 `st_insert` |
| **`FunDeclK`** | - 현재 스코프에 같은 이름의 함수가 있는지 확인: 있으면 `redefinedSymbolError` 발생, 없으면 심볼 테이블에 함수 삽입하며 새로운 함수 스코프를 `create_scope`하고 스택에 push |
| **`ParamK`** | - `Void` 타입이면 아무 것도 없이 넘어가면됨
- `VoidArray` 타입 선언 시 에러 발생
- 현재 스코프에 같은 이름의 매개변수가 있는지 확인: 있으면 `redefinedSymbolError` 발생,  없으면 심볼 테이블에 삽입
- 배열 매개변수는 타입을 `IntArray`로 설정. |
| **`CompStmtK`** | - 새로운 스코프가 이미 생성된 경우 플래그(`isFuncScopeCreated`)를 초기화
- 생성되지 않은 경우 현재 함수의 새로운 스코프를 생성(`create_scope`)하고 스택에 push
- `TreeNode`에 Scope 할당 : `t->scope` |
| **`CallK`** | - 호출하려는 함수 이름이 심볼 테이블에 없는 경우: 함수 선언을 가정한 새로운 노드를 생성(`FunDeclK`) 후 `Undetermined` 타입으로 설정, 동시에 심볼 테이블에 삽입(`st_insert`)하며 (`undeclaredFunctionError`) 발생
- 함수가 이미 존재하는 경우 `lineno` 를 심볼 테이블에 삽입(`st_insert_lineno`) |
| **`VarExpK`** | - 참조하려는 변수 이름이 심볼 테이블에 없는 경우: 새로운 `VarDelK` 생성 후 `Undetermined` 타입으로 설정하며 심볼 테이블에 삽입(`st_insert`) 후 `undeclaredVariableError` 발생 
- 변수가 이미 존재하는 경우 `lineno`를 심볼 테이블에 삽입(`st_insert_lineno`). |

1. `typeCheck`과정에서 호출되는 `checkNode`를 수정하여, Symbol Table을 만들어준 이후 1번에서 명시한 Error 핸들러의 조건에 속하는 심볼들을 찾아서 Error를 출력하도록 구현하였습니다.

| **케이스** | **주요 동작** |
| --- | --- |
| **`CompStmtK`** | - 스코프를 pop하여 종료 |
| **`SelectStmtK`, `IterStmtK`** | - 조건식이 `Int` 타입이 아니면 `invalidConditionError` 발생 |
| **`RetStmtK`** | - 함수의 반환 타입에 따라 반환값이 맞는지 확인하고, 맞지 않으면 `invalidReturnError` 발생. |
| **`AssignK`** | - Assign에서 타입이 일치하지 않거나 `Void` 타입인 경우 `invalidAssignmentError` 발생. |
| **`OpK`** | - 두 피연산자가 `Int` 타입이 아니면 `invalidOperationError` 발생, 타입을 `Undetermined`로 설정. |
| **`CallK`** | - 함수 호출 시 매개변수 타입이 일치하는지 확인하고, 일치하지 않으면 `invalidFunctionCallError` 발생. |
| **`VarExpK`** | - 참조된 변수가 선언되지 않았거나 타입이 잘못된 경우 `undeclaredVariableError` 또는 `invalidArrayIndexingIntError` 또는 `invalidArrayIndexingNotArrayError` 발생. |
| **`ConstK`** | - `Int` 타입으로 설정. |

# 2. Compilation enviroment and method

OS 환경은 `Ubuntu 20.04.6 LTS` 버전이며,  `gcc` 버전은 `9.4.0`입니다.  

제출한 압축 파일의 `Project3` 디렉토리 내의 `Makefile`에 정의된 아래의 command를 쉘에 입력하여, 앞에서 구현한 **cminus_semantic** 실행 파일을 생성할 수 있습니다.

```bash
$ make cminus_semantic 
```

그리고, `make`를 통해 생성한 cminus_semantic 파일을 통해, 분석할 C-Minus 소스 코드 파일 경로를 Command-line argument로 전달해주면 됩니다.

예를 들어 `Project3` 디렉토리 내에서, `Project3/example/test_1.cm` 파일을 분석하기 위해서는 아래의 command를 쉘에 입력하면 됩니다.

```bash
$ ./cminus_semantic example/test_1.cm
```

그럼 뒤에서 `example` 디렉토리에 존재하는 여러 예시 소스 코드들에 대한 실행 결과를 분석해보도록 하겠습니다.

# 3. Result of some examples

모든 테스트케이스 파일들은 `example` 디렉토리에 존재합니다.

먼저, 과제 명세와 함께 주어진 `test_1~4.cm` 파일은 전부 테스트 후 결과가 동일하게 나오는 것을 확인하였습니다.

그리고, 더욱 많은 케이스에 대해 살펴보기 위해 과제 명세의 8페이지부터 19페이지 까지의 모든 예시 소스코드를 수행해본 후, 실행 결과를 저장해두었습니다.

실행 결과는 전부 과제 명세의 예시와 동일한 것을 확인하였고, 차례대로 `example/` 디렉토리 내의 `basic_output/`, `undeclared/`, `lineno/`,`invalid_operation/` 디렉토리에 소스 코드와 실행 결과를 저장해두었습니다.

예를 들어 `example/undeclared/undeclared_4.cm` 파일에 대한 Semantic Analysis 결과를 확인하기 위해서는, 

제출한 `Project3/` 디렉토리 내에서 앞에서 설명했던 `make`로 생성한 `cminus_semantics` 실행 파일과 함께 아래의 command 중 하나를 실행하면 쉘 또는 파일으로 확인할 수 있습니다.

```bash
$ ./cminus_semantic example/undeclared/undeclared_4.cm 
$ ./cminus_semantic example/undeclared/undeclared_4.cm > example/undeclared/result_4.txt
```

## `example/self_test/[test.cm](http://test.cm/)`

과제 명세의 테스트 케이스에서 다루지 않았거나 복잡한 여러 경우에 대해 확인하기 위해 [`test.cm`](http://test.cm) 테스트 파일을 작성하여 추가적으로 테스트를 해보았습니다. 

파일의 내용과 실행 결과는 아래와 같습니다.

```c
void main(void)
{
    {
        int x;
        int y;
    }
    x;
    x;
    y;

    k();
    k();
    
    z = x + y;
    
    return;
}

int arrayError(void){
    
    int x;
    int y[3];
    
    x[5] = 3;
    y[main()] = 3;
    
    return y;
}

void main(void)
{
}
```

```bash
$ ./cminus_semantic example/self_test/test.cm > example/self_test/result.txt 
```

```

C-MINUS COMPILATION: example/self_test/test.cm
Error: undeclared variable "x" is used at line 7
Error: undeclared variable "y" is used at line 9
Error: undeclared function "k" is called at line 11
Error: undeclared variable "z" is used at line 14
Error: Symbol "main" is redefined at line 30 (already defined at line 1 )
Error: Invalid function call at line 11 (name : "k")
Error: Invalid function call at line 12 (name : "k")
Error: invalid operation at line 14
Error: invalid assignment at line 14
Error: Invalid array indexing at line 24 (name : "x"). indexing can only allowed for int[] variables
Error: Invalid array indexing at line 25 (name : "y"). indicies should be integer
Error: Invalid return at line 27
```

먼저, `main` 함수 내부에서 `x` 와 `y`는 내부 Scope인 `main.0`에 선언되어 있기 때문에, line 7, 9 `main`에서 참조할 수 없는 것을 확인하였습니다.

그리고 line 14의 `z = x + y;` 또한 `x`와 `y`가 `undetermined` 타입이기 때문에 operation과 assignment 에러가 잘 나타나는 것을 확인할 수 있습니다.

그리고 `arrayError` 함수에서 line 24, 25의 Array indexing error도 잘 확인되는 것을 알 수 있고, 리턴 타입이 `int`  인데 `int[]` 타입인 `y`를 리턴했을 때인 line 27에서도 error를 잘 출력하는 것을 확인할 수 있었습니다.

그리고 마지막으로 `main` 함수의 redefined 에러도 line 30에서 잘 출력하는 것을 확인할 수 있었습니다.

그럼 여기까지 작성을 마치겠습니다. 감사합니다.<p>이름 : 김주형</p>
<p>학번 : 2021093518</p>
<p>학과 : 컴퓨터소프트웨어학부</p>
<h1>1. Brief explanations about how to implement and how it operates</h1>
<p>이번 과제의 목표는 <strong>C-Minus Sematic Analyzer</strong>를 구현하는 것입니다.</p>
<p>먼저, Analysis 하고자 하는 C-MINUS source code를 지정해주면, [Project 1, 2] 에서 구현한 Scanner와 Parser를 통해 AST가 자동으로 생성됩니다.</p>
<p>그 다음으로는, 이번 프로젝트에서 구현한 Semantic Analyzer를 통해 처음 AST를 Traverse하며 <strong>Symbol table</strong>을 만들고, 해당 Symbol table과 함께 다시 AST를 Traversal하며 <strong>Type checking</strong>을 진행합니다.</p>
<p>이 과정에서 넣어준 C-MINUS source code의 <strong>Semantic errors</strong>를 찾는 것이 이번 과제의 주요 목표입니다</p>
<p>그럼 이번 과제의 구현을 위해 어떤 파일의 내용을 수정하였는지 언급하며 함께 구현에 대해 설명해보도록 하겠습니다.</p>
<h2><code>cminus.y</code></h2>
<p>과제 명세에 따라 Function / Variable Declararion, Expressions (+ assignments), Statment의 <code>lineno</code>를 맞추기 위해 [Project 2]에서 작성했던 <code>cminus.y</code> 파일의 <code>lineno</code> 부분을 수정하였습니다.</p>
<h2><code>global.h</code></h2>
<p><code>undetermined</code> 타입을 <code>NodeType</code>에 추가하였고, <code>struct treeNode</code> 에 Scope를 나타내기 위해서 <code>scope</code> 멤버를 추가하였습니다.</p>
<h2><code>main.c</code></h2>
<p>Semantic Analysis를 위해 <code>NO_ANALYZE</code>를 <code>FALSE</code>로 설정하고, <code>NO_CODE</code>를 <code>TRUE</code>로 설정하였습니다.</p>
<p>그리고 <code>TraceAnalyze</code>는 에러 결과만 확인하기 위해 <code>FALSE</code>로 두었습니다.</p>
<h2><code>symtab.h</code></h2>
<p>기존 <code>BucketListRec</code>에 심볼 정보를 추가하기 위해 <code>TreeNode *</code>를 멤버로 추가하였고, Scope를 나타내기 위해 <code>ScopeListRec</code> 구조체를 정의하였습니다.</p>
<p>그리고 <code>symtab.c</code>에서 Symbol Table을 구현하기 위해 정의한 여러 함수들을 선언해두었습니다.</p>
<h2><code>symtab.c</code></h2>
<p>Symbol Table을 구현하기 위해 여러 함수들을 정의하였습니다.</p>
<ol>
<li>
<p>전체 Scope와, 현재 Scope와 Location을 확인하기 위해 <code>scopeList</code>, <code>scopeStack</code>, <code>location</code> 배열을 선언하였습니다.</p>
</li>
<li>
<p>Symbol Table을 빌드하는 과정을 Stack 구조의 <code>ScopeStack</code>으로 진행하였기 때문에 <code>Stack</code> 관련 함수와 <code>create</code> 함수를 정의하였습니다.</p>
</li>
<li>
<p><code>st_insert</code> 함수를 수정하여, 현재 접근하는 Scope인 Stack의 Top Scope에서 Bucket을 가져와서 Scope와 BucketList에 <code>TreeNode</code>를 추가하도록 하였습니다.</p>
</li>
<li>
<p><code>VarDeclK</code>, <code>CallK</code>, <code>VarExpK</code> 에서 심볼이 이미 정의되어 있다면, 다시 심볼을 insert하지 않고 이를 참조하여 <code>lineno</code>만 새로 추가하기 위해 <code>st_insert_lineno</code> 함수를 구현하였습니다.</p>
</li>
<li>
<p><code>memloc</code> 대신 <code>BucketList</code>를 가져오기 위해 <code>st_lookup_return_bucket</code> 함수를 구현하였고, <code>st_lookup</code> 함수도 간단히 수정하였습니다. 그리고 Global Scope가 아닌, 현재 scope 내에서만 심볼을 찾기 위한 <code>st_lookup_current_scope</code> 도 추가하였습니다.</p>
</li>
<li>
<p>디버깅 용도로 <code>PrintSymTab</code> 함수도 명세와 유사한 출력 형식으로 구현하였습니다. 디버깅을 대부분 <code>analyze.c</code>의 <code>traverse</code> 함수와 <code>checkNode</code>, <code>insertNode</code> 함수에서 진행하여서 이외의 <code>print</code> 함수는 구현하지 않았습니다.</p>
</li>
</ol>
<h2><code>analyze.c</code></h2>
<ol>
<li>
<p>과제 명세에 나온 Error 핸들러 함수들을 차례대로 구현하였습니다.</p>
</li>
<li>
<p>Built-in function인 <code>int input (void)</code> 와 <code>void output (int value)</code> 함수를 Scope와 Symbol Table에 insert해주는 <code>push_built_in_functions</code> 함수를 구현하였습니다.</p>
</li>
<li>
<p><code>traverse</code> 함수의 <code>preProc</code>, <code>postProc</code> 함수를 각각 <code>preProcCheckNode</code>, <code>postProcInsertNode</code>로 정의하였습니다.</p>
</li>
</ol>
<p><code>preProcCheckNode</code>는 Compound Statement를 만나면 현재 <code>scope</code>를 <code>ScopeStack</code>에 push하여 현재 스코프 정보를 변경하고, Function Declaration 노드를 만나면 현재 함수의 이름을 저장하여 Return시 Type Error를 확인하는데 이용합니다.</p>
<p><code>postProcInsertNode</code>는 반대로 Compound Statement를 만나면 현재 Scope를 pop하여 이전 Scope로 돌아가는데 사용합니다.</p>
<ol start="4">
<li>
<p><code>buildSymtab</code> 함수를 수정하여, Global Scope를 생성해서 <code>ScopeStack</code>에 해당 Scope를 push하고 앞에서 정의해준 <code>push_built_in_functions</code>를 호출하여 <code>input</code>, <code>output</code> 함수도 Symbol Table과 Scope에 등록해주도록 하였습니다. 그리고, <code>traverse</code>를 통해 <code>insertNode</code> 함수를 호출하며 Symbol Table에 AST를 등록해주는 기능을 하도록 하였습니다.</p>
</li>
<li>
<p><code>insertNode</code>를 수정하여, AST의 각 심볼들을 Symbol Table에 Insert하면서 동시에 Undeclared Error와 Redefined Error를 찾을 수 있도록 구현하였습니다.
아래에 <code>traverse</code>를 통해 <code>insertNode</code>에서 다루는 <code>TreeNode</code>의 <code>nodekind</code>에 따른 수행을 표로 정리하였습니다.</p>
</li>
</ol>

Case | 수행
-- | --
VarDeclK | - Void 또는 VoidArray 타입 선언 시 에러 발생


<h1>2. Compilation enviroment and method</h1>
<p>OS 환경은 <code>Ubuntu 20.04.6 LTS</code> 버전이며,  <code>gcc</code> 버전은 <code>9.4.0</code>입니다.</p>
<p>제출한 압축 파일의 <code>Project3</code> 디렉토리 내의 <code>Makefile</code>에 정의된 아래의 command를 쉘에 입력하여, 앞에서 구현한 <strong>cminus_semantic</strong> 실행 파일을 생성할 수 있습니다.</p>
<pre><code class="language-bash">$ make cminus_semantic 
</code></pre>
<p>그리고, <code>make</code>를 통해 생성한 cminus_semantic 파일을 통해, 분석할 C-Minus 소스 코드 파일 경로를 Command-line argument로 전달해주면 됩니다.</p>
<p>예를 들어 <code>Project3</code> 디렉토리 내에서, <code>Project3/example/test_1.cm</code> 파일을 분석하기 위해서는 아래의 command를 쉘에 입력하면 됩니다.</p>
<pre><code class="language-bash">$ ./cminus_semantic example/test_1.cm
</code></pre>
<p>그럼 뒤에서 <code>example</code> 디렉토리에 존재하는 여러 예시 소스 코드들에 대한 실행 결과를 분석해보도록 하겠습니다.</p>
<h1>3. Result of some examples</h1>
<p>모든 테스트케이스 파일들은 <code>example</code> 디렉토리에 존재합니다.</p>
<p>먼저, 과제 명세와 함께 주어진 <code>test_1~4.cm</code> 파일은 전부 테스트 후 결과가 동일하게 나오는 것을 확인하였습니다.</p>
<p>그리고, 더욱 많은 케이스에 대해 살펴보기 위해 과제 명세의 8페이지부터 19페이지 까지의 모든 예시 소스코드를 수행해본 후, 실행 결과를 저장해두었습니다.</p>
<p>실행 결과는 전부 과제 명세의 예시와 동일한 것을 확인하였고, 차례대로 <code>example/</code> 디렉토리 내의 <code>basic_output/</code>, <code>undeclared/</code>, <code>lineno/</code>,<code>invalid_operation/</code> 디렉토리에 소스 코드와 실행 결과를 저장해두었습니다.</p>
<p>예를 들어 <code>example/undeclared/undeclared_4.cm</code> 파일에 대한 Semantic Analysis 결과를 확인하기 위해서는,</p>
<p>제출한 <code>Project3/</code> 디렉토리 내에서 앞에서 설명했던 <code>make</code>로 생성한 <code>cminus_semantics</code> 실행 파일과 함께 아래의 command 중 하나를 실행하면 쉘 또는 파일으로 확인할 수 있습니다.</p>
<pre><code class="language-bash">$ ./cminus_semantic example/undeclared/undeclared_4.cm 
$ ./cminus_semantic example/undeclared/undeclared_4.cm &gt; example/undeclared/result_4.txt
</code></pre>
<h2><code>example/self_test/test.cm</code></h2>
<p>과제 명세의 테스트 케이스에서 다루지 않았거나 복잡한 여러 경우에 대해 확인하기 위해 <a href="http://test.cm"><code>test.cm</code></a> 테스트 파일을 작성하여 추가적으로 테스트를 해보았습니다.</p>
<p>파일의 내용과 실행 결과는 아래와 같습니다.</p>
<pre><code class="language-c">void main(void)
{
    {
        int x;
        int y;
    }
    x;
    x;
    y;

    k();
    k();
    
    z = x + y;
    
    return;
}

int arrayError(void){
    
    int x;
    int y[3];
    
    x[5] = 3;
    y[main()] = 3;
    
    return y;
}

void main(void)
{
}
</code></pre>
<pre><code class="language-bash">$ ./cminus_semantic example/self_test/test.cm &gt; example/self_test/result.txt 
</code></pre>
<pre><code>
C-MINUS COMPILATION: example/self_test/test.cm
Error: undeclared variable &quot;x&quot; is used at line 7
Error: undeclared variable &quot;y&quot; is used at line 9
Error: undeclared function &quot;k&quot; is called at line 11
Error: undeclared variable &quot;z&quot; is used at line 14
Error: Symbol &quot;main&quot; is redefined at line 30 (already defined at line 1 )
Error: Invalid function call at line 11 (name : &quot;k&quot;)
Error: Invalid function call at line 12 (name : &quot;k&quot;)
Error: invalid operation at line 14
Error: invalid assignment at line 14
Error: Invalid array indexing at line 24 (name : &quot;x&quot;). indexing can only allowed for int[] variables
Error: Invalid array indexing at line 25 (name : &quot;y&quot;). indicies should be integer
Error: Invalid return at line 27
</code></pre>
<p>먼저, <code>main</code> 함수 내부에서 <code>x</code> 와 <code>y</code>는 내부 Scope인 <code>main.0</code>에 선언되어 있기 때문에, line 7, 9 <code>main</code>에서 참조할 수 없는 것을 확인하였습니다.</p>
<p>그리고 line 14의 <code>z = x + y;</code> 또한 <code>x</code>와 <code>y</code>가 <code>undetermined</code> 타입이기 때문에 operation과 assignment 에러가 잘 나타나는 것을 확인할 수 있습니다.</p>
<p>그리고 <code>arrayError</code> 함수에서 line 24, 25의 Array indexing error도 잘 확인되는 것을 알 수 있고, 리턴 타입이 <code>int</code>  인데 <code>int[]</code> 타입인 <code>y</code>를 리턴했을 때인 line 27에서도 error를 잘 출력하는 것을 확인할 수 있었습니다.</p>
<p>그리고 마지막으로 <code>main</code> 함수의 redefined 에러도 line 30에서 잘 출력하는 것을 확인할 수 있었습니다.</p>
<p>그럼 여기까지 작성을 마치겠습니다. 감사합니다.</p>
<!-- notionvc: 058d956c-f810-48ee-b09c-762584b81dff -->이름 : 김주형

학번 : 2021093518

학과 : 컴퓨터소프트웨어학부

# 1. Brief explanations about how to implement and how it operates

이번 과제의 목표는 **C-Minus Sematic Analyzer**를 구현하는 것입니다. 

먼저, Analysis 하고자 하는 C-MINUS source code를 지정해주면, [Project 1, 2] 에서 구현한 Scanner와 Parser를 통해 AST가 자동으로 생성됩니다.

그 다음으로는, 이번 프로젝트에서 구현한 Semantic Analyzer를 통해 처음 AST를 Traverse하며 **Symbol table**을 만들고, 해당 Symbol table과 함께 다시 AST를 Traversal하며 **Type checking**을 진행합니다.

이 과정에서 넣어준 C-MINUS source code의 **Semantic errors**를 찾는 것이 이번 과제의 주요 목표입니다 

그럼 이번 과제의 구현을 위해 어떤 파일의 내용을 수정하였는지 언급하며 함께 구현에 대해 설명해보도록 하겠습니다.

## `cminus.y`

과제 명세에 따라 Function / Variable Declararion, Expressions (+ assignments), Statment의 `lineno`를 맞추기 위해 [Project 2]에서 작성했던 `cminus.y` 파일의 `lineno` 부분을 수정하였습니다.

## `global.h`

`undetermined` 타입을 `NodeType`에 추가하였고, `struct treeNode` 에 Scope를 나타내기 위해서 `scope` 멤버를 추가하였습니다.

## `main.c`

Semantic Analysis를 위해 `NO_ANALYZE`를 `FALSE`로 설정하고, `NO_CODE`를 `TRUE`로 설정하였습니다.

그리고 `TraceAnalyze`는 에러 결과만 확인하기 위해 `FALSE`로 두었습니다.

## `symtab.h`

기존 `BucketListRec`에 심볼 정보를 추가하기 위해 `TreeNode *`를 멤버로 추가하였고, Scope를 나타내기 위해 `ScopeListRec` 구조체를 정의하였습니다.

그리고 `symtab.c`에서 Symbol Table을 구현하기 위해 정의한 여러 함수들을 선언해두었습니다.

## `symtab.c`

Symbol Table을 구현하기 위해 여러 함수들을 정의하였습니다.

1. 전체 Scope와, 현재 Scope와 Location을 확인하기 위해 `scopeList`, `scopeStack`, `location` 배열을 선언하였습니다.

2.  Symbol Table을 빌드하는 과정을 Stack 구조의 `ScopeStack`으로 진행하였기 때문에 `Stack` 관련 함수와 `create` 함수를 정의하였습니다.

3. `st_insert` 함수를 수정하여, 현재 접근하는 Scope인 Stack의 Top Scope에서 Bucket을 가져와서 Scope와 BucketList에 `TreeNode`를 추가하도록 하였습니다.

4. `VarDeclK`, `CallK`, `VarExpK` 에서 심볼이 이미 정의되어 있다면, 다시 심볼을 insert하지 않고 이를 참조하여 `lineno`만 새로 추가하기 위해 `st_insert_lineno` 함수를 구현하였습니다.

5. `memloc` 대신 `BucketList`를 가져오기 위해 `st_lookup_return_bucket` 함수를 구현하였고, `st_lookup` 함수도 간단히 수정하였습니다. 그리고 Global Scope가 아닌, 현재 scope 내에서만 심볼을 찾기 위한 `st_lookup_current_scope` 도 추가하였습니다.

6. 디버깅 용도로 `PrintSymTab` 함수도 명세와 유사한 출력 형식으로 구현하였습니다. 디버깅을 대부분 `analyze.c`의 `traverse` 함수와 `checkNode`, `insertNode` 함수에서 진행하여서 이외의 `print` 함수는 구현하지 않았습니다.

## `analyze.c`

1. 과제 명세에 나온 Error 핸들러 함수들을 차례대로 구현하였습니다.

2. Built-in function인 `int input (void)` 와 `void output (int value)` 함수를 Scope와 Symbol Table에 insert해주는 `push_built_in_functions` 함수를 구현하였습니다.

3. `traverse` 함수의 `preProc`, `postProc` 함수를 각각 `preProcCheckNode`, `postProcInsertNode`로 정의하였습니다. 

`preProcCheckNode`는 Compound Statement를 만나면 현재 `scope`를 `ScopeStack`에 push하여 현재 스코프 정보를 변경하고, Function Declaration 노드를 만나면 현재 함수의 이름을 저장하여 Return시 Type Error를 확인하는데 이용합니다.

`postProcInsertNode`는 반대로 Compound Statement를 만나면 현재 Scope를 pop하여 이전 Scope로 돌아가는데 사용합니다.

4. `buildSymtab` 함수를 수정하여, Global Scope를 생성해서 `ScopeStack`에 해당 Scope를 push하고 앞에서 정의해준 `push_built_in_functions`를 호출하여 `input`, `output` 함수도 Symbol Table과 Scope에 등록해주도록 하였습니다. 그리고, `traverse`를 통해 `insertNode` 함수를 호출하며 Symbol Table에 AST를 등록해주는 기능을 하도록 하였습니다.

5. `insertNode`를 수정하여, AST의 각 심볼들을 Symbol Table에 Insert하면서 동시에 Undeclared Error와 Redefined Error를 찾을 수 있도록 구현하였습니다.
아래에 `traverse`를 통해 `insertNode`에서 다루는 `TreeNode`의 `nodekind`에 따른 수행을 표로 정리하였습니다.

| Case | 수행 |
| --- | --- |
| **`VarDeclK`** | - `Void` 또는 `VoidArray` 타입 선언 시 에러 발생
- 배열로 선언된 경우 타입을 `IntArray`로 설정 
- 현재 스코프에 같은 이름의 변수가 있는지 확인: 있으면 `redefinedSymbolError` 발생, 없으면 심볼 테이블에 `st_insert` |
| **`FunDeclK`** | - 현재 스코프에 같은 이름의 함수가 있는지 확인: 있으면 `redefinedSymbolError` 발생, 없으면 심볼 테이블에 함수 삽입하며 새로운 함수 스코프를 `create_scope`하고 스택에 push |
| **`ParamK`** | - `Void` 타입이면 아무 것도 없이 넘어가면됨
- `VoidArray` 타입 선언 시 에러 발생
- 현재 스코프에 같은 이름의 매개변수가 있는지 확인: 있으면 `redefinedSymbolError` 발생,  없으면 심볼 테이블에 삽입
- 배열 매개변수는 타입을 `IntArray`로 설정. |
| **`CompStmtK`** | - 새로운 스코프가 이미 생성된 경우 플래그(`isFuncScopeCreated`)를 초기화
- 생성되지 않은 경우 현재 함수의 새로운 스코프를 생성(`create_scope`)하고 스택에 push
- `TreeNode`에 Scope 할당 : `t->scope` |
| **`CallK`** | - 호출하려는 함수 이름이 심볼 테이블에 없는 경우: 함수 선언을 가정한 새로운 노드를 생성(`FunDeclK`) 후 `Undetermined` 타입으로 설정, 동시에 심볼 테이블에 삽입(`st_insert`)하며 (`undeclaredFunctionError`) 발생
- 함수가 이미 존재하는 경우 `lineno` 를 심볼 테이블에 삽입(`st_insert_lineno`) |
| **`VarExpK`** | - 참조하려는 변수 이름이 심볼 테이블에 없는 경우: 새로운 `VarDelK` 생성 후 `Undetermined` 타입으로 설정하며 심볼 테이블에 삽입(`st_insert`) 후 `undeclaredVariableError` 발생 
- 변수가 이미 존재하는 경우 `lineno`를 심볼 테이블에 삽입(`st_insert_lineno`). |

1. `typeCheck`과정에서 호출되는 `checkNode`를 수정하여, Symbol Table을 만들어준 이후 1번에서 명시한 Error 핸들러의 조건에 속하는 심볼들을 찾아서 Error를 출력하도록 구현하였습니다.

| **케이스** | **주요 동작** |
| --- | --- |
| **`CompStmtK`** | - 스코프를 pop하여 종료 |
| **`SelectStmtK`, `IterStmtK`** | - 조건식이 `Int` 타입이 아니면 `invalidConditionError` 발생 |
| **`RetStmtK`** | - 함수의 반환 타입에 따라 반환값이 맞는지 확인하고, 맞지 않으면 `invalidReturnError` 발생. |
| **`AssignK`** | - Assign에서 타입이 일치하지 않거나 `Void` 타입인 경우 `invalidAssignmentError` 발생. |
| **`OpK`** | - 두 피연산자가 `Int` 타입이 아니면 `invalidOperationError` 발생, 타입을 `Undetermined`로 설정. |
| **`CallK`** | - 함수 호출 시 매개변수 타입이 일치하는지 확인하고, 일치하지 않으면 `invalidFunctionCallError` 발생. |
| **`VarExpK`** | - 참조된 변수가 선언되지 않았거나 타입이 잘못된 경우 `undeclaredVariableError` 또는 `invalidArrayIndexingIntError` 또는 `invalidArrayIndexingNotArrayError` 발생. |
| **`ConstK`** | - `Int` 타입으로 설정. |

# 2. Compilation enviroment and method

OS 환경은 `Ubuntu 20.04.6 LTS` 버전이며,  `gcc` 버전은 `9.4.0`입니다.  

제출한 압축 파일의 `Project3` 디렉토리 내의 `Makefile`에 정의된 아래의 command를 쉘에 입력하여, 앞에서 구현한 **cminus_semantic** 실행 파일을 생성할 수 있습니다.

```bash
$ make cminus_semantic 
```

그리고, `make`를 통해 생성한 cminus_semantic 파일을 통해, 분석할 C-Minus 소스 코드 파일 경로를 Command-line argument로 전달해주면 됩니다.

예를 들어 `Project3` 디렉토리 내에서, `Project3/example/test_1.cm` 파일을 분석하기 위해서는 아래의 command를 쉘에 입력하면 됩니다.

```bash
$ ./cminus_semantic example/test_1.cm
```

그럼 뒤에서 `example` 디렉토리에 존재하는 여러 예시 소스 코드들에 대한 실행 결과를 분석해보도록 하겠습니다.

# 3. Result of some examples

모든 테스트케이스 파일들은 `example` 디렉토리에 존재합니다.

먼저, 과제 명세와 함께 주어진 `test_1~4.cm` 파일은 전부 테스트 후 결과가 동일하게 나오는 것을 확인하였습니다.

그리고, 더욱 많은 케이스에 대해 살펴보기 위해 과제 명세의 8페이지부터 19페이지 까지의 모든 예시 소스코드를 수행해본 후, 실행 결과를 저장해두었습니다.

실행 결과는 전부 과제 명세의 예시와 동일한 것을 확인하였고, 차례대로 `example/` 디렉토리 내의 `basic_output/`, `undeclared/`, `lineno/`,`invalid_operation/` 디렉토리에 소스 코드와 실행 결과를 저장해두었습니다.

예를 들어 `example/undeclared/undeclared_4.cm` 파일에 대한 Semantic Analysis 결과를 확인하기 위해서는, 

제출한 `Project3/` 디렉토리 내에서 앞에서 설명했던 `make`로 생성한 `cminus_semantics` 실행 파일과 함께 아래의 command 중 하나를 실행하면 쉘 또는 파일으로 확인할 수 있습니다.

```bash
$ ./cminus_semantic example/undeclared/undeclared_4.cm 
$ ./cminus_semantic example/undeclared/undeclared_4.cm > example/undeclared/result_4.txt
```

## `example/self_test/[test.cm](http://test.cm/)`

과제 명세의 테스트 케이스에서 다루지 않았거나 복잡한 여러 경우에 대해 확인하기 위해 [`test.cm`](http://test.cm) 테스트 파일을 작성하여 추가적으로 테스트를 해보았습니다. 

파일의 내용과 실행 결과는 아래와 같습니다.

```c
void main(void)
{
    {
        int x;
        int y;
    }
    x;
    x;
    y;

    k();
    k();
    
    z = x + y;
    
    return;
}

int arrayError(void){
    
    int x;
    int y[3];
    
    x[5] = 3;
    y[main()] = 3;
    
    return y;
}

void main(void)
{
}
```

```bash
$ ./cminus_semantic example/self_test/test.cm > example/self_test/result.txt 
```

```

C-MINUS COMPILATION: example/self_test/test.cm
Error: undeclared variable "x" is used at line 7
Error: undeclared variable "y" is used at line 9
Error: undeclared function "k" is called at line 11
Error: undeclared variable "z" is used at line 14
Error: Symbol "main" is redefined at line 30 (already defined at line 1 )
Error: Invalid function call at line 11 (name : "k")
Error: Invalid function call at line 12 (name : "k")
Error: invalid operation at line 14
Error: invalid assignment at line 14
Error: Invalid array indexing at line 24 (name : "x"). indexing can only allowed for int[] variables
Error: Invalid array indexing at line 25 (name : "y"). indicies should be integer
Error: Invalid return at line 27
```

먼저, `main` 함수 내부에서 `x` 와 `y`는 내부 Scope인 `main.0`에 선언되어 있기 때문에, line 7, 9 `main`에서 참조할 수 없는 것을 확인하였습니다.

그리고 line 14의 `z = x + y;` 또한 `x`와 `y`가 `undetermined` 타입이기 때문에 operation과 assignment 에러가 잘 나타나는 것을 확인할 수 있습니다.

그리고 `arrayError` 함수에서 line 24, 25의 Array indexing error도 잘 확인되는 것을 알 수 있고, 리턴 타입이 `int`  인데 `int[]` 타입인 `y`를 리턴했을 때인 line 27에서도 error를 잘 출력하는 것을 확인할 수 있었습니다.

그리고 마지막으로 `main` 함수의 redefined 에러도 line 30에서 잘 출력하는 것을 확인할 수 있었습니다.

그럼 여기까지 작성을 마치겠습니다. 감사합니다.