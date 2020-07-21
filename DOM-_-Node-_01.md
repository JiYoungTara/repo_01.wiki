2020.07.21
 
## DOM (Document Object Model) : 문서 객체 모델
- html, xml 문서에 접근하기 위한 일종의 인터페이스
- 문서 내의 모든 요소의 목적과 특징을 정의하고, 각각의 요소에 접근하는 방법을 제공


### DOM 요소의 선택방법 및 내용변경
-  태그 이름 | 아이디 | 클래스 | CSS선택자 | HTML 객체 집합 을 이용한 선택가능
-  innerHTML 프로퍼티를 이용해서 속성값 및 내용변경 가능
![](http://tcpschool.com/lectures/img_js_htmldom.png)


## Node
- DOM 은 node라고 불리는 계층적 단위에 정보를 저장하고 있음
- DOM 은 이러한 노드들을 정의하고, 그들 사이의 관계를 설명
- 문서의 정보는 노트 트리(노드들의 집합)  라고 불리는 계층적 구조에 저장됨.
![](http://tcpschool.com/lectures/img_js_htmldom.png)

- 노드 트리의 가장 상위에는 root node 가 존재
- 루트 노드를 제외한 모든 노드는 단 하나의 부모 노드만 가짐
![](http://tcpschool.com/lectures/img_js_node_relationship.png)

### Node 종류
- document node : HTML 문서 전체를 나타내는 노드
- element node : 모든 html 요소는 요소 노드, 속성노드를 가질 수 있는 유일한 노드
- attribute node : 속성노드
- text node : HTML 문서의 모든 텍스트는 텍스트 노드
- comment node : 주석 노드

### Node 로의 접근 : node에 대한 정보로 접근 
- nodeName :  document.childeNodes[1].nodeName 
- nodeValue : document.getElementById('test').firstChild.nodeValue = document.getElementById('test1').firstChild.nodeValue
- nodeType :  document.getElementById('test').firstChild.nodeType // 해당노드의 숫자를 반환 1,2,3,8,9
-> 노드 고유의 타입을 명시 ( 1: 요소노드 | 2: 속성노드 | 3 :텍스트노드 | 8: 주석노드 | 9: 문서노드 )

### Node 로의 접근 : 노드 리스트로 접근
- childNodes : document.getElementById("list").childNodes 

### Node 추가
- appendChild()
- insertBefore()
- insertData()
- createNode() | createAttribute()
- removeChild() | removeAttribute()
- cloneNode()


