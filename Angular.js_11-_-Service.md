### 서비스
- AngularJs 특징중 하나는, 공통적으로 활용할 수 있는 서비스를 만들 수 있고, 만들어 둔 서비스를 Inject받을 수 있음
- 서비스는 javascript 객체로서 Object, function, array 등 어떤것도 가능
- 서비스 만드는 법 :  .provider() |  .service()  |  .factory  | value | constant


###  컨트롤러와 서비스 차이
- 컨트롤러는 $scope 상의 모델을 조작하거나 UI와 밀접하게 여러 기능들을 수행
- 서비스는 서비스 자체가 싱글톤이라는 특성을 이용해서 컨트롤러간의 통신을 제어하거나,      
&nbsp;&nbsp; 리소스 접근 권한을 가진 객체를 리턴해서 컨트롤러에서 이 객체로CRUD를 수행하거나 하는 방식으로 사용
- 서비스는 여러코드에서 반복적으로 사용되는 코드를 분리할 때 사용하는 기능.
- 해당서비스가 필요한 곳에의존성을 주입해 활용가능.

### 서비스와 팩토리 차이
- .service() :  생성자 함수와 같이 동작함. new 키워드를 사용해 인스턴스를 초기화 한다.
 &nbsp;&nbsp; 퍼블릭 메소드와 변수를 위해 사용함
```
function SomeService (){
   this.someMethod = function(){}
}

angualr.module('myApp').service('SomeService', SomeService);
```

- .factory() : 비즈니스 로직 또는 모듈 제공자로 사용한다. 객체나 클로저를 반환
 &nbsp;&nbsp; 노출식 모듈 패턴(초기값 변경할 수 없음)  대신 호스트 객체 형태로 반환.
```
function AnotherService(){
   var AnotherService = {};
   AnotherService.someValue = '';
   AnotherService.someMethod  = function (){}
 
   return AnotherService;
}

angular.module('myApp').factory('AnoterService', AnotherService);
```

## .service() : 서비스 추가 방법
