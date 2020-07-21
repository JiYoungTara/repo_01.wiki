## $scope.watch()
- 스코프 객체 상에 존재하는 메소드.
- 특정 변수를 주시하면서 값의 변화가 있는지를 체크하고, 변화가 있으면 등록해놓은 콜백 메서드를 호출
```
$scope.$watch('주시할 모델이름', function(newValue, oldValue){
    window.alert('$scope.name 값이 ' + $scope['name'] + '으로 변경되었다 !!');
}, true)

- false : 관찰하고 있는 변수의 레퍼런스가 변화했는지 체크
- true :  레퍼런스가 아닌 실제 변수내의 값이 변화했는지를 체크 