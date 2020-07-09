## ng-

- ng-app : AngularJs 시작
- ng-controller : controller 설정
- ng-init : 변수 설정 및 변수 초기화
- ng-bind : init에 초기화 된 변수 사용. 어플리케이션 데이터를 HTML 뷰에 연결
- ng-model : 어플리케이션 데이터 제어 (``` <input>, <select>, <textarea ng-model="">``` 의 값들을 어플리케이션 데이터로 연결)
- ng-show : 해당 값이 true를 리턴할 때만 보임. 
``` <input type="email" name="myAddress" ng-model="text"> ```
```<span ng-show="myApp.myAddress.$error.email">Not a valid e-mail address</span>```
- ng-repeat="x in arrray"  : 배열만큼 반복. 주로 ```<li ng-repeat="x in names" > ```으로 사용  
- ng-repeat="x in array | filter:inputStr  | orderBy : scopeOrder"  : filter를 통해 해당되는 것만 array 해줌. orderBy를 통해 정렬함