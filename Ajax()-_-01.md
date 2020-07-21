2020.07.20

## Ajax (Asynchronous Javascript And XML) : 비동기 자바스크립트 그리고 XML
- 동기적 방식 : 요청 -> 그 요청이 완료될 때까지 기다림
- 비동기적 방식 : 요청 -> 요청 보내놓고 다른 일들도 할 수 있음 -> 요청이 오면 그 요청을 실행함 
- 원리 : XMLHttpRequest 라는 객체를 통해서 수행됨. 
- 서버와 다양한 데이터를 주고받음 : JSON, XML, HTML, txt 등등
- Ajax 프레임 워크 : Prototype , Jquery, dojo,  script.aculo.us 등등

## Ajax 장점
- 웹페이지 전체로딩하지 않고도 웹 페이지 일부분만을 갱신할 수 있음
- 웹페이지가 로드된 후에 서버로 데이터 요청을 보낼수도, 서버로부터 데이터를 받을수 있음

## Ajax 단점
- Ajax는 클라이언트가 서버에 데이터를 요청하는 클라이언트 풀링방식 (사용자가 직접 원하는 정보를 서버에 요청하여 얻는방식)으로 서버푸시 방식의 실시간 서비스는 만들 수 없음. (사용자가 요청하지 않아도 서버가 알아서 자동으로 특정정보를 제공하는것 ex: 푸시알림)
- Ajax 로는 바이너리 데이터를 보내거나 받을 수 없음
- Ajax 스크립트가 포함된 서버가 아닌 다른 서버로 Ajax요청을 보낼 수는 없음
- 클라이언트 PC로 Ajax 요청을 보낼 수 없음


### $.ajax() 
- 비동기식 Ajax를 이용하여 HTTP 요청을 전송함
```
$.ajax({
       url : "/login",
       data : { id : 'pjy' , pw : '0427'},
       method : "GET",
       dataType : "json"

}). done(function(json){
         alert('성공')

  }). fail (function (xhr, status, errorThrown){
         alert('실패')

  }). always (function (xhr, status){
         alert('요청성공실패 상관없이 항상 실행됨')
  })
```

### $.get()
- 전달받은 주소로 GET 방식의 HTTP 요청을 전송함
- jQuery.get( url , dataObject, function(data, status){ alert('요청 성공시 실행될 함수')}, dataType )

### $.post()
- 전달받은 주소로 POST 방식의 HTTP 요청을 전송함

### $.getScript()
- 웹 페이지에 스크립트를 추가함.

### $.getJSON()
- 전달받은 주소로 GET 방식의 HTTP 요청을 전송하여, 응답으로 JSON 파일을 전송받음

### .load()
- 서버에서 데이터를 읽은 후 읽어들인 HTML 코드를 선택한 요소에 배치함 