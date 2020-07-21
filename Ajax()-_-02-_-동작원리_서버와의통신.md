## Ajax 구성요소
- 웹 페이지의 표현을 위한 HTML 과 CSS
- 데이터에 접근하거나 화면 구성을 동적으로 조작하기 위해 사용되는 DOM 모델
- 데이터 교환을 위한 JSON 이나 XML
- 웹 서버와의 비동기식 통신을 위한 XMLHttpRequest 객체
- 위에서 언급한 모든 기술을 결합하여 사용자의 작업흐름을 제어하는데 사용되는 Javascript

## Ajax 동작원리
- 사용자 요청 이벤트 발생 -> 이벤트 핸들러에 의해 자바스크립트 호출   
 -> 자바스크립트는 XMLHttpRequest 객체를 가지고 Ajax 요청     
 -> 서버는 전달받은 XMLHttpRequest 객체를 갖고 Ajax 요청처리
 -> 서버가 처리한 결과를 html, xml, json 형태로 웹 브라우저에 전달    
 -> Ajax 호출한 부분에서 서버가 처리한 결과를 받아 그 데이터를 가지고 javascript를 이용해 html, css 페이지 일부분만을 변경

![](http://tcpschool.com/lectures/img_ajax_ajax_application.png) ![](http://tcpschool.com/lectures/img_ajax_other_application.png)
