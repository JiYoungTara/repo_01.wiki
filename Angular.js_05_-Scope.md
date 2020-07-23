## Scope
- View와 Controller를 연결하는 개념 | 양방향 데이터 바인딩의 핵심
- $scope 는 JavaScript Object 이며 AngularJS 엔진에 의해 연결된 DOM요소에서 Data와 Function이 사용되는 공간

### $rootScope
- AngularJs로 제작된 Application은 $rootScope를 갖고 있음
- ng-app 태크가 포함된 HTML  문서 최상단에 위치하는 $scope가 된다.
- 모든 $scope는 $rootScope를 상속하는 계층구조.
- $rootScope 만이 AngularJSApp 전체에서 유일한 Global Scope로 처리되기 때문에 Service,Factory 등이 $rootScope를 사용함
($scope 간 참조가 필요하다면 컨트롤러 간 데이터 공유해야 할 경우 Service를 이용함)

![](https://t1.daumcdn.net/cfile/tistory/99341C505BD9375A01)


***

-  참조문서 http://www.nextree.co.kr/p8890/