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


### 노드로의 접근 
- 자바스크립트로 DOM 노드에 접근하는 방법 : getElemenmtByTagName()  메소드 이용 | 노드간의 관계를 이용

### 노드에 대한 정보
- nodeName :  노드 고유의 이름을 명시
- nodevalue : 노드의 값을 명시
- nodeType : 노드 고유의 타입을 명시



