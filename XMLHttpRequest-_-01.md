2020.07.21

## XMLHttpRequest 객체 생성
- 웹 브라우저는 XMLHttpRequest 객체를 내장하고 있음. (IE 6이상부터. 이 전버전은 ActiveXObject를 이용)
- `var 변수이름 = new XMLHTTPRequest();` 

### 서버에 요청하기 : 인스턴스 생성 -> open() -> send()
- open(전달방식, url 주소, 동기여부)
- url 주소 : GET방식-  url주소 ? 파라미터  | POST 방식 - url주소
- GET 방식 : send();

```
	<script>
		function sendRequest() {
			var httpRequest = new XMLHttpRequest();
			httpRequest.onreadystatechange = function() {
				if (httpRequest.readyState == XMLHttpRequest.DONE && httpRequest.status == 200 ) {
					document.getElementById("text").innerHTML = httpRequest.responseText;
				}
			};
			// GET 방식으로 요청을 보내면서 데이터를 동시에 전달함.
			httpRequest.open("GET", "/examples/media/request_ajax.php?city=Seoul&zipcode=06141", true);
			httpRequest.send();
		}
	</script>
```
- POST 방식 : send(파라미터문자열);
```
	<script>
		function sendRequest() {
			var httpRequest = new XMLHttpRequest();
			httpRequest.onreadystatechange = function() {
				if (httpRequest.readyState == XMLHttpRequest.DONE && httpRequest.status == 200 ) {
					document.getElementById("text").innerHTML = httpRequest.responseText;
				}
			};
			// POST 방식의 요청은 데이터를 Http 헤더에 포함시켜 전송함.
			httpRequest.open("POST", "/examples/media/request_ajax.php", true);
			httpRequest.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
			httpRequest.send("city=Seoul&zipcode=06141");
		}
	</script>
```

## 서버로 부터 응답 : readyState 프로퍼티 | status 프로퍼티 | onreadystatechange 프로퍼티
- readyState 프로퍼티 : XMLHttpRequest 객체의 현재 상태를 나타냄
 1. UNSENT (숫자 0) : XMLHttpRequest 객체가 생성됨.
 2. OPENED (숫자 1) : open() 메소드가 성공적으로 실행됨.
 3. HEADERS_RECEIVED (숫자 2) : 모든 요청에 대한 응답이 도착함.
 4. LOADING (숫자 3) : 요청한 데이터를 처리 중임.
 5. DONE (숫자 4) : 요청한 데이터의 처리가 완료되어 응답할 준비가 완료됨.

- status프로퍼티 : 서버의 문서 상태를 나타냄
1. 200 : 서버에 문서가 존재함.
2. 400 : 서버에 문서가 존재하지 않음

- onreadystatechange 프로퍼티 : XMLHttpRequest 객체의 readyState 프로퍼티 값이 변할 때마다 자동으로 호출되는 함수를 설정
```
<!DOCTYPE html>
<html lang="ko">

<head>
	<meta charset="UTF-8">
	<title>Ajax Response</title>
	<script>
		function sendRequest() {
			var httpRequest = new XMLHttpRequest();
			var currentState = "";
			httpRequest.onreadystatechange = function() {
				switch (httpRequest.readyState) {
					case XMLHttpRequest.UNSET:
						currentState += "XMLHttpRequest 객체의 현재 상태는 UNSET 입니다.<br>";
						break;
					case XMLHttpRequest.OPENED:
						currentState += "XMLHttpRequest 객체의 현재 상태는 OPENED 입니다.<br>";
						break;
					case XMLHttpRequest.HEADERS_RECEIVED:
						currentState += "XMLHttpRequest 객체의 현재 상태는 HEADERS_RECEIVED 입니다.<br>";
						break;
					case XMLHttpRequest.LOADING:
						currentState += "XMLHttpRequest 객체의 현재 상태는 LOADING 입니다.<br>";
						break;
					case XMLHttpRequest.DONE:
						currentState += "XMLHttpRequest 객체의 현재 상태는 DONE 입니다.<br>";
						break;
				}
				document.getElementById("status").innerHTML = currentState;

				if (httpRequest.readyState == XMLHttpRequest.DONE && httpRequest.status == 200 ) {
					document.getElementById("text").innerHTML = httpRequest.responseText;
				}
			};
			httpRequest.open("GET", "/examples/media/ajax_intro_data.txt", true);
			httpRequest.send();
		}
	</script>
</head>

<body>

	<h1>onreadystatechange 속성</h1>
	<button type="button" onclick="sendRequest()">Ajax 요청 보내기!</button>
	<p id="status"></p>
	<p id="text"></p>
	
</body>

</html>
```

