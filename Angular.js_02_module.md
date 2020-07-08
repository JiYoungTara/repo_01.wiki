2020/07/08
## AngularJS

### init | bind
- ng-init : 변수값들 초기화
- ng-bind : init의 초기화 된 값을 사용

### module 
-평범한 HTML 페이지를 AngularJS 응용프로그램으로 확장시키기 위한 진입점
-AngularJS는 Module을 통해 controller, service, filter, directive 등을 추가하는 방식으로 동작함
-모듈이라는 객체를 만들어, 그 안에 컨트롤러라는 것을 만든다.
-관련된 기능을 하나로 묶어 재사용성을 높임 
-Angular library 모듈의 종류 : 지시자, 파이프, 장식자, 클래스, 인터페이스, Enum, 타입 별칭

#### module 생성과 로딩 : 한 페이지에 모듈은 하나만 지정가능. (두개 이상 지정할 경우 - 가장 상단에 지정된 모듈로 정상동작함)
- 모듈 생성 : angular.module("myApp",[]);
- 생성한 모듈 로딩 : var app = angular.module("myApp");
- 이렇게 생성한 모듈을 HTML 특정 Element에 지정하면 그 Element의 하위요소들은 AngularJS 응용프로그램으로 동작하게됨
- ng-app 지시자를 통해 해당 앱이 사용할 모듈이름을 지정함 ex) <div ng-app="myApp"></div>

https://t1.daumcdn.net/cfile/tistory/27139A465784652E2D?download
