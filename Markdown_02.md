2020/07/10

### 1. 제목
```
# h1
## h2
### h3 
```
# h1
## h2
### h3 

### 2. 강조 : 띄어쓰기하면안됨
```
*이탤릭체*
_이탤릭체_
**두껍게**
__두껍게__
**_이탤릭체_와 두껍게 같이**
~~취소선~~  
<u> 밑줄 </u>
```
*이탤릭체*    
_이탤릭체_    
**두껍게**    
__두껍게__    
**_이탤릭체_와 두껍게 같이**    
~~취소선~~   
<u> 밑줄 </u>

***
### 3. `<ol> , <ul> `
``` 
1. 순서필요 01
1. 순서필요 02 
1. 순서필요 03
   1. 03_01 : 세 칸 띄고 1. 다음에 한칸 띄워야함
   1. 03_02
1. 순서필요 04
   - 순서필요04_01 : 세 칸 띄고 - 다음에 한 칸 띄워줘야함
   * 순서필요04-02
   + 순서필요04-03

```
1. 순서필요 01
1. 순서필요 02 
1. 순서필요 03
   1. 03_01
   1. 03_02
1. 순서필요 04
   - 순서필요04_01
   * 순서필요04-02
   + 순서필요04-03

### 4. 링크
```
[구글입니다] (https://google.com) 
[네이버모오바일] https://m.naver.com
[GitHub] [1]  
[1]: https://github.com   : 요건 잘 모르겠다

```
[구글입니다] (https://google.com)
[네이버모오바일] https://m.naver.com
[GitHub] [1]  
[1](https://github.com)

### 5. 코드 강조
````
```html
<a href = "https://naver.com" target = "_blank"> naver </a>
```

```javascript
function func(){
var a = 'A'
return a;
}
```

```bash
$vim ./appinsightor_conf
```
````


```html
<a href = "https://naver.com" target = "_blank"> naver </a>
```

```javascript
function func(){
var a = 'A'
return a;
}
```

```bash
$vim ./appinsightor_conf
```

### 6. 줄 바꿈 
```
안녕? 줄바꿈을 할거야.  
띄어쓰기를 두번하고  
 엔터를 쳐야 되는거야.<br>
`<br>`도 되는지 모르겠네~ 
```
안녕? 줄바꿈을 할거야.  
띄어쓰기를 두번하고  
 엔터를 쳐야 되는거야.<br>
`<br>`도 되는지 모르겠네~  


### 수평선
```
--- 
간격있는 점선 생김
*** 
간격없는 실선 생김
```
--- 
간격있는 점선 생김
*** 
간격없는 실선 생김


### 8. 이미지 
```
이미지 앞에는 ![]() 를 붙인다. 
![대체 텍스트 (강동원) ]:(https://post-phinf.pstatic.net/MjAxOTAzMTJfNDAg/MDAxNTUyMzk1MzczOTEy.QwkIVHLfolexKKpMEro61F6gpr8uRUF8gu0NSkm_oM4g.00uYpoIpUVfYOFgSdLytBfYoEs3k0yJsCglgUE_IRacg.JPEG/1.jpg?type=w1200)
```
이미지 앞에는 ![]() 를 붙인다. 
![대체 텍스트 (강동원)](https://post-phinf.pstatic.net/MjAxOTAzMTJfNDAg/MDAxNTUyMzk1MzczOTEy.QwkIVHLfolexKKpMEro61F6gpr8uRUF8gu0NSkm_oM4g.00uYpoIpUVfYOFgSdLytBfYoEs3k0yJsCglgUE_IRacg.JPEG/1.jpg?type=w1200)


