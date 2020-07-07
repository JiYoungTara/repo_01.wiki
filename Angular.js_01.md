2020.07.07
## AngularJS | Angular의 차이점
- AngularJS :  초기버전 (1.xx 버전) | 컨트롤러, 스코프($scope) 개념
- Angualr :  현행버전(2.xx 버전) | 컴포넌트, 다이렉티브로 대체됨. 컴포넌트의 계층 사용

## AngularJS 특징 ( made by google)
- 오픈소스 자바스크립트 프레임워크
- 클라이언트 측 MVC 프레임 워크 -SPA(단일페이지 애플리케이션) 작성용이
- 템플릿 엔진 | 양방향 데이터바인딩 | 의존성 주입(dependency injection)
- 다이렉티브로 태그를 커스터마이즈 가능  (이게 뭔말?)
- 구조 자체의 단단함으로 인해 학슴이 필요한 부분 많지만 그 단단함으로 인해 
여러사람이 협업할 때 구조내에서 코딩을 하기 때문에 코드의 질이 보장됨. 
- 구조적인 틀이 제공되기 때문에 대규모 웹 어플리케이션을 개발할 때 유용

## AngularJS 로딩과정
1. dependency injection 을 위해 injector가 생성됨
2. injector 는 어플리에이션의 모델을 위한 컨테스트가 되는 rootscope(루트스코프)를 생성함
3. Angular는 이후에 ng-app의 루트 요소로부터 시작점을 삼아 하위요소들을 complie 한다. 

## HTML에서의 사용법. 아래의 값들은 HTML 태그 속성값으로 사용됨.
- ng-app : Angular script가 시작되면 이곳을 찾아서 실행하겟다!?
- ng-controller = "controllFunc"  : Controll script의 controlFunc 이름의 함수를 쓰겟다? 
- ng-repeat="ctrlss in controlls" : Controll script 안에 controlls함수안의 ctrlss배열을 찾는다. 
- ng-repeat="controllss in controlls | orderBy:orderProperty"  : ctrlss의 orderProperty라는 이름의 할당된 value값대로 정렬한다.
- ng-model="searchKeyword" : 여기에 입력된 내용은 searchKeyword 라는 모델에 자동으로 들어간다
- ng-repeat="ctrlss in controlls | filter : searchKeyword"  : fileter가 추가되었고 filter함수는 ng-repeat에 영향을 주게 된다.
