2020.07.02

What is the Linux? 
-> 리누스 토르발스가 커뮤니티 주체로 개발한 컴퓨터 운영체제.혹은 커널
-> 서버쪽 운영체제, 임베디드, 모바일 기기의 운영체제라고보면됨
-> https://namu.wiki/w/%EB%A6%AC%EB%88%85%EC%8A%A4
-> https://jhnyang.tistory.com/18

What is the CentOS?
-> 리눅스계 운영체제. 레드햇 회사가 만든 REHL기반 리눅스 배포판의 OS. 웹서버 구축을 위해 사용

What is the difference CentOS & Ubuntu?
-> 리눅스를 대표하는 두가지 배포판 중 하나는 우분투(데비안), 또 다른 하나는 센토스(레드햇). 
-> 개인용 pc 및 서버에는 우분투를 주로 사용 (조금 더 배우기 쉬움) 


***
1. CentOS - 앱 프로그램 설치 / RPM / yum
 1-1. 소스코드 설치법 
   - 압축풀기 -> 디렉토리 이동 -> configure -> make (소프트웨어를 컴파일 하는 유틸리티) -> make install
 1-2. RPM 
   - Readhat Package Manager / 패키지관리 프로그램 / 프로그램을 .rpm형태의 파일로 배포-> rpm 명령으로 손쉽게 설치,갱신,제거
 1-3. 자동설치 도구 yum
   - rpm 명령어의 패키지 의존성 문제를 해결. (의존성 관련 패키지도 자동으로 찾아서 설치함)
   - 명령어 : yum install / yum -y install(설치할 때 다yes) | yum check-update / yum update 패키지이름 | yum remove 패키지이름 















