2020/07/10

# CommonJS 
- Javascript를 브라우저 뿐 아니라, 서버사이드 애플리케이션이나 데스트탑 애플리케이션에서도 사용하려고 조직한 자발적 워킹그룹
- Javascript를 범용적으로 사용하기 위해 필요한 Specification은 현재 Module 명세 1.0dmf Ekfrh 있다. (Node.js도 마찬가지)
- 서버사이드에서도 Javascript를 사용하기 위해 만들어짐
  
#### 흐름 
- 2005년 Ajax가 부상하면서 Javascript 중요성은 더 부각됨 -> 2008년 Google에서 공개한 V8 Javascript 엔진이 주목받음 (빠르고 브라우저 밖에서도 쓸만한 성능)
- V8 등장으로 서버사이드 javascript가 성공하려면 공동으로 표준을 정하고 지켜나가는 활동이 필요하다고 보고 이렇게 시작한 CommonJS그룹은 CommonJS API 0.1을 발표함

### Javascript의 문제점과 이로 인한 모듈화
-  서로 호환되는 표준 라이브러리가 없다.
- 데이터베이스에 연결할 수 있는 표준 인터페이스가 없다.
- 다른 모듈을 삽입하는 표준적인 방법이 없다.
- 코드를 패키징해서 배포하고 설치하는 방법 필요
- 의존성 문제까지 핼결하는 공통 패키지 모듈 저장소가 필요
>  1. Scope :  모든 모듈은 자신만의 독립적인 실행 영역이 있어야한다.  (?)
>  2. Definition :  모듈 정의는 exports 객체를 이용한다
>  3. Usage :  모듈 사용은 require 함수를 이용한다. 
>> CommonJS 모듈명세는 모든 파일이 로컬 디스크에 있어 필요할 때 바로 불러올 수 있는 상황을 전제로 한다. (서버사이드 환경)
>> 이런 방식은 브라우저에 단점. 필요한 모듈을 모두 내려받을 때 까지 아무것도 할 수 없음. 
>> 브라우저에서는 require.define()  함수를 통해(함수 클로저) 전역변수를 통제함
>> CommonJS를 따르는 프로그램 : curl.js / Node.js


***

# AMD (Asynchronous Module Definition)
- 비동기 상황에서도 javascript 모듈을 쓰기위해 CommonJS 에서 함께 논의하다 합의점을 이루지 못하고 독립한 그룹
- 네트워크를 이용해 내려받아야 하는 브라우저 환경에서도 모듈을 사용할 수 있도록 표준을 만드는 것이 목표

### AMD 모듈 spcifiction (CommonJS와 많이 닮아있음)
- require() 함수 사용
- exports 형태로 모듈을 정의
- define() : AMD 만의 특징 | 브라우저 환경의 javascript는 파일 스코프가 따로 존재하지 않기 때문에 define() 함수로 파일 스코프 역할을 대신함 | 네임스페이스 역할 (모듈에서 사용하는 변수와 전역변수를 분리)

### define() 함수
- 정의 : define(id, [dependencies], factory)
1. id : 모듈을 식별하는데 사용하는 인수. (선택적사용 가능 - id가 없으면 `<script>`태그의 src 값을 기본 id 로 설정함 | id 명시할 때는 파일의 절대경로사용)
2. [dependecies] : 정의하려는 모듈의 의존성을 나타내는 배열. 먼저 로드되어야 하는 모듈을 나타냄. 이렇게 먼저 로드된 모듈은 factory의 함수의 인자로 넘겨짐. (생략 가능 - 생략하면 CommonJS에서 정의한 전역객체 동일한 역할을 하는 ['require', 'exports', 'module'] 이라는 이름이 기본으로 지정됨. )  
3. factory : 모듈이나 객체를 인스턴스화 하는 실제 구현을 담당함. (팩토리 인수가 함수라면 싱글톤으로 한번만 실행되고, 반환되는 값이 있다면 그 값을 exprots 객체의 속성값으로 할당함. | 팩토리 인수가 객체라면 exports 객체의 속성값으로 할당 )  --뭔말?

https://d2.naver.com/helloworld/12864

# RequireJS
- Javascript 로더 중 하나
- AMD 명세를 충실히 구현
- CommonJS 스타일의 포맷도 지원
- API 문서를 갖추고 있고 사용법 또한 쉬움. 
```
<script type="text/javascript" src="/js/require.js"></script> 
<script type="text/javascript" src="/js/main.js"></script>
-------- main.js ---------
require(['js/jy.min'], function(jy){ 실제구현 ~~ }) 
define (function( jy 구현 코드){ return jy // jy 네임스페이스 객체반환 }) 
```

