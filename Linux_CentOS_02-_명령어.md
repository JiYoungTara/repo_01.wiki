## ./  ~/   
- ./ : dll등이나 binary 같은 항목을 실행할 때
- ~/ : root 를 나타냄

## cat  more  tail
- cat test(파일명) : test 파일을 열어봄. (텍스트로 된 파일의 경우 정상적으로 출력. 바이너리 파일은 출력은 하지만 알아볼 수 없음) 
- more test(파일명) : test파일열고 그 페이지에서 vi로 파일을 열어서 편집할 수도 있음. 텍스트 파일의 내용을 한 페이지씩 차례대로 확인가능
- tail test(파일명) : 특정파일에 계속 추가되는 모든 내용을 모니터링 할 수 있음 (네트워크상태 같은거 실시간 확인) 
|| /var/log/디렉토리에 존재하는 많은 시스템로그파일들의 로그 파일들에 저장되는 내용들을 실시간으로 모니터링하기 위한 용도.
- tail -n 20 test : 마지막 부분의 20개 행 까지 출력
- tail -f adminlog.as.2020_07.log  : 현재 실행되고 있는 log 값 확인
- head -n 20 test : test 파일의 앞 부분부터 20개 행까지 출력

## which  whereis  locate
- which java : 명령어의 위치를 찾아주는 명령어로써 -> 옆의 결과는 /bin/java  로 나타날 것
- whereis java : 명령어의 실행파일 위치, 소스 위치, man 페이지파일의 위치를 찾아줌 -> java: /usr/bin/java /usr/lib/java /etc/java /usr/share/java /usr/share/man/man1/java.1.gz
- locate .txt : 패턴의 파일들을 찾고자 할 때 사용. 현재시스템에 존재하는 .txt에 해당하는 파일을 찾음.

## who  ... 뭔말인지 아직 모르겟다..;
- users : 현재 로그인한 아이디 목록을 보여준다.
- id : 현재 내가 로그인한 사용자의 정보를 출력해준다.
- whoami : 현재 내가 로그인한 사용자를 보여준다.
- who am i : 내가 처음 로그인한 기준으로 정보를 보여준다. 
- w : 로그인된 사용자와 수행중인 작업을 출력해준다.
- whoami : 

## netstat : network staistics -> 전송제어 프로토콜, 라우팅 테이블, 수 많은 네트워크 인터페이스 |  net-tools 의 일부
- netstat -atnp : a=all | t=tcp trotocal | n=다른pc와 연결되어있는 포트번호 확인 | p=processID
- ip가 0.0.0.0 이라면 all interface를 받는다. 모든 ip에 대해 열려있다
- ip가 127.0.0.1 로 되어있다면 loopback이라는 뜻으로 자기자신만 호출가능한 상태 

## cURL
- curl http://127.0.0.1/rkqtehfdl  : 웹 요청도구. REST 어플리케이션 개발 테스트시에 유용하게 사용.(일반 GET요청)

## grep
- |grep  : 특정문자열을 찾고자 할 때 사용함. (검색결과가 많을 경우 |grep 해당문자열 을 해주면 해당조건에 부합한것만 찾아줌)


## iptable
- iptable -L  : 방화벽의 list를 보여줌
- iptable -F  : 방화벽 해제. 

## ping
- ping 192.168.1.1  : 외부 호스트 서버가 네트워크상으로 접근 가능한지 확인하는 명령어

## echo  ...  잘 모르겟다;; 

