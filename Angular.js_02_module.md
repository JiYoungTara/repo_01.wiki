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

#### 모듈 생성과 로딩 : 한 페이지에 모듈은 하나만 지정가능. (두개 이상 지정할 경우 - 가장 상단에 지정된 모듈로 정상동작함)
- 모듈 생성 : angular.module("myApp",[]);
- 생성한 모듈 로딩 : var app = angular.module("myApp");
- 모듈에 컨트롤러 정의 : app.controller("MyController", function(){});
- 모듈에 컨트롤러 정의 : app.service("MyService", function(){});
- 모듈에 컨트롤러 정의 : app.directive("MyDirective", function(){});
- 이렇게 생성한 모듈을 HTML 특정 Element에 지정하면 그 Element의 하위요소들은 AngularJS 응용프로그램으로 동작하게됨
- ng-app 지시자를 통해 해당 앱이 사용할 모듈이름을 지정함 ex) <div ng-app="myApp"></div>

![](https://t1.daumcdn.net/cfile/tistory/27139A465784652E2D?download)
(출처-https://t1.daumcdn.net/cfile/tistory/27139A465784652E2D?download)


#### 모듈의 로딩 : 설정단계와 실행단계를 거치며 각 단계를 위한 코딩블럭이 제공된다
1. 설정블럭 - Configuration blocks
- 모듈 로딩의 첫 단계. 모든 프로바이더를 연결하고 등록한다. (오직 프로바이더와 상수만이 설정블록에 주입가능)

2. 실행블럭 - Run blocks
- Injector가 생성된 후에 실행. 응용프로그램을 시동하는데 사용. (인스턴스와 상수만 주입)

angular.module('myApp', []).
  config(function(injectables){
  }).
    run(function(injectables){
    });


