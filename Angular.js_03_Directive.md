2020.07.08

## Directive : AngularJS의 HTML compiler에 의해 해석된 특정한 행위의 기능을 가진 DOM Element
- AngularJS의 HTML Compiler가 HTML의 DOM을 돌면서 디렉티브 이름과 같은 DOM 엘리먼트를 찾아냄. 
-> 빌트인된, 또는 사용자가 새롭게 생성한 사용자 정의 디렉티브 사용가능.

#### HTML Compiler 절차
- compile 단계 : HTML 의 DOM 엘리먼트들을 돌면서 디렉티브를 찾는다. 결과로 link function을 리턴한다.
- link 단계 : 디렉티브와 HTML이 상호작용(동적인view) 할 수 있도록 디렉티브에 event listener를 등록하며 scope와 DOM 엘리먼트간에 2-way data binding을 위한 $watch를 설정한다. 