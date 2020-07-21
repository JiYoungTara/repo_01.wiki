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

