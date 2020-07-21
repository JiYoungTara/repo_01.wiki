2020.07.08

## Directive : HTML 속성을 확장시킴. | ng-를 사용. | AngularJS의 HTML compiler에 의해 해석된 특정한 행위의 기능을 가진 DOM Element
- AngularJS의 HTML Compiler가 HTML의 DOM을 돌면서 디렉티브 이름과 같은 DOM 엘리먼트를 찾아냄. 
-> 빌트인된, 또는 사용자가 새롭게 생성한 사용자 정의 디렉티브 사용가능.

#### HTML Compiler 절차
- compile 단계 : HTML 의 DOM 엘리먼트들을 돌면서 디렉티브를 찾는다. 결과로 link function을 리턴한다.
- link 단계 : 디렉티브와 HTML이 상호작용(동적인view) 할 수 있도록 디렉티브에 event listener를 등록하며 scope와 DOM 엘리먼트간에 2-way data binding을 위한 $watch를 설정한다. 

### 새로운 Directives 만들기 : 기존의 ng-로 시작되는 Directives 빌트인 이외에도 새롭게 만들 수 있다.
-만드는 방법 
- ``` app.directives("testDirectives", function(){ return { template : "testinggg!! "}}); ```
1. Element로 만듦 :``` <test-directives> </test-directives>  ```
2. Attribute 로 만듦 :``` <div test-directives> </div>  ```
3. Class로 만듦  :``` <div class="test-directives"> </div> ``` ( 이때는 반드시 restrict: C 로 줘야함)
4. Comment로 만듦 :``` <!-- directives : test-directives --> ```( 이때는 반드시 restrict: M 로 줘야함)  

- Restrict :  E | A | C | M  네가지가 있으나 E, A 는 default임


### Directive 의 scope 를 설정
- scope : false -> 새로운 scope 객체를 생성하지 않고 부모가 가진 scope객체를 공유
- scope : true  -> 새로운 scope 객체를 생성하고 부모 scope 객체를 상속
- **scope : {...} ** -> isolate scope 를 새롭게 생성
-> 재사용 가능한 컴포넌트를 만들 때 사용하는데 컴포넌트가 parent scope의 값을 read/write 못하게 하기 위함.
-> parent scope에 접근 하고 싶을 경우 Binding 전략( = , @, & ) 를 이용해야함.


```
var myModule = angular.module(...);  
myModule.directive('directiveName', function (injectables) {  
  return {
    restrict: 'A',
    template: '<div></div>',
    templateUrl: 'directive.html',
    replace: false,
    priority: 0,
    transclude: false,
    scope: {
        dData : '=parentData'
      }
    terminal: false,
    require: false,
    controller: function($scope, $element, $attrs, $transclude, otherInjectables) { ... },
    compile: function compile(tElement, tAttrs, transclude) {
      return {
        pre: function preLink(scope, iElement, iAttrs, controller) { ... },
        post: function postLink(scope, iElement, iAttrs, controller) { ... }
      }
    },
    link: function postLink(scope, iElement, iAttrs) { ... }
  };
});
```


