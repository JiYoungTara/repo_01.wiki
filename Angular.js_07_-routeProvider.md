## AngularJS - Route
- AngularJS 는 URL 기반 경로탐색을 지원하는 라우트(Route) 모듈을 제공한다.
- 개별 사용자 화면을 서로 다른 HTML 파일로 만들고, url 주소에 따라 특정화면으로 이동시켜주는 기능(다수의 사용자 화면을 가질 때 유용)
- SPA (Single Page Application)환경에서의 페이지 교체는 새로고침 없이 단일 페이지에서 HTML Element의 교체로 이뤄저야 하는데 AngularJS 는 route 모듈과 ng-view directives 의 조합으로 가능하다.
- 라우팅 조건에 맞는 URL 요청 -> ngRoute 모듈을 통해 이에 대응하는 리소스 html을 불러옴 ->  ng-view에 동적으로 삽입시킴. (SPA 구현이 가능)

## 사용방법
1. <script src= 'angular-route.js'>  : 스크립트 참조 추가한다.
2. angular.module('myApp', ['ngRoute']) : 모듈에 ngRoute 서브 모듈을 주입한다. 
3. module.config() :  이 함수 안에 function($routeProvider){}) 내장함수로 라우팅 기능을 추가한다. 
4. $routeProvider : AngularJS 에서 라우팅 기능을 위해 기본적으로 제공하는 서비스이며, URL 조건과 이에 대응하는 리소스 경로는 $routeProvider.when() 여기에 라우팅 설정 객체를 정의하는 방식으로 구현한다. 
5. ngRoute 모듈을 이용한 라우팅은 ng-view 디렉티브와 연결된다. 
6. URL 링크는 <a href = **'#login'**>  과 같은 형태로, 해시(#) 기호를 이용한다. 
```
<script src="//ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular-route.js"></script>
<script>
var app = angular.module('myApp', ['ngRoute']); 
app.config(function ($routeProvider){
    $routeProvider
      .when('/login', {templateUrl : 'login.htm'})
      .when('/home', {templateUrl : 'home.htm', controller : 'homeController'})
      .otherwise( {redirectTo : '/login' })
 }
</script>

<body>
    <a href = '#login'> 로그인</a>
    <a href = '#home'> 홈 </a>
    <div ng-view> 이곳에 위의 login.html이나 home.html 페이지가 나타남 </div> 
</body> 
```

## What is the Route ?
- 