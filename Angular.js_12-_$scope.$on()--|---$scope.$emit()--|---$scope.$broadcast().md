### $scope.$broadcast()
- 부모 $scope에서 $broadcast() 메소드르 통해 자식에게도 같은 이벤트를 발생시킬 수 있음.
- $scope.$broadcast('sameEvent', function(){})
- 이 때 자식은 $scope.$on('sameEvent', function(){}) 으로 그 이벤트를 받아서 실행시킬 수 있음. 

### $scope.$emit()
- 자식 $scope에서 $emit 메소드를 통해 부모에게도 같은 이벤트를 발생시킬 수 있음. $scope.$emit('sameEvent', function(){})
-> 이때 부모는 $scope.$on('sameEvent', function(){})


참조 : http://blog.iotinfra.net/?p=2080