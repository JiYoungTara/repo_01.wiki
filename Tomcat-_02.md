### 톰캣 서버의 구조
```
$ tree -L 1     
.      
├── LICENSE    
├── NOTICE    
├── RELEASE-NOTES    
├── RUNNING.txt    
├── bin # 명령어 스크립트들이 있는 디렉터리    
├── conf # 설정 파일 디렉터리     
├── lib # 라이브러리 디렉터리    
├── logs # 로그 디렉터리    
├── temp # 임시 파일 디렉터리    
├── webapps # 웹 애플리케이션 deploy 디렉터리     
└── work # .class로 컴파일된 디렉터리
```

톰캣 엔진에 해당하는 모듈 부분은 bin, lib     
인스턴스에 해당하는 부분은 conf, logs, temp, work, webapp

### 다중 인스턴스 생성 구조
```
$ tree -L 2
.
├── tomcat1
│   ├── conf
│   ├── logs
│   ├── temp
│   ├── webapps
│   └── work
├── tomcat2
│   ├── conf
│   ├── logs
│   ├── temp
│   ├── webapps
│   └── work
└── tomcat_main
    ├── bin
    └── lib
</code></pre>
```
각각의 톰캣 인스턴스가 다른 포트를 사용하여 구동되어야 하기 때문에 conf > server.xml  > port 넘버 수정.
