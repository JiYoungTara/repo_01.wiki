2020/07/10

### 동적 로딩 (Dynamic Loading, Lazy Loading)
- `<script>` 태그는 페이지 렌더링을 방해함. 스크립트 태그의 http 요청과 다운로드, 파싱이 일어나는 동안 브라우저는 동작하지 않음. 그래서 그동안 `<body>` 태그 마지막에 배치했음
- 동적로딩은 페이지 렌더링을 방해하지 않음
- 필요한 파일만 로딩 할 수 있음. 
https://d2.naver.com/helloworld/591319