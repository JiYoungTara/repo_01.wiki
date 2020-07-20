2020.07.20

## Ajax (Asynchronous Javascript And XML) : 비동기 자바스크립트 그리고 XML
- 동기적 방식 : 요청 -> 그 요청이 완료될 때까지 기다림
- 비동기적 방식 : 요청 -> 요청 보내놓고 다른 일들도 할 수 있음 -> 요청이 오면 그 요청을 실행함 
- 원리 : XMLHttpRequest 라는 객체를 통해서 수행됨. 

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