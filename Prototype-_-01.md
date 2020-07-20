### Prototype vs Class
- java, python 등등 : class기반 객체지향언어 | 상속 가능
- javascript :   prototype 기반 객체지향언어 | 상속 불가 (프로토타입 기반으로 상속을 흉내냄)

### 함수가 정의 될 때 
Prototype Object 기본 속성으로 **`constructor`** 와 **`__proto__`**  를 갖는다.
- constructor는 내가 선언한 함수를 가리킨다. new 키워드와 함께 함수를 호출할 경우 constructor함수를 실행하고 부수적으로 객체가 생성된다.
- 생성자 함수가 아니라 함수를 생성하는 호출 이라고 생각하는 것이 맞다. 
- prototype은 생성자 함수에 사용자가 직접 넣는 거고, `__proto__`는 new 를 호출할 때 prototype을 참조하여 자동으로 만들어진다.

1. 해당함수에 Constructor(생성자) 자격 부여 
- new를 통해 객체를 만들어 낼 수 있음

2. 해당 함수의 PrototypeObjcet 생성 및 연결
- 함수를 정의하면 함수만 생성되는 것이 아니라, Prototype Object도 같이 생성됨
![](https://miro.medium.com/max/1050/1*PZe_YnLftVZwT1dNs1Iu0A.png)

### Prototype Object
- 함수로 생성됨    
ex) function Person(){ };    
var person = new Person();  --> 함수로 객체를 생성

- Object, Fuction, Array 모두 함수로 정의되어 있음. 
Object = function Object(){}



