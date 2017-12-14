출처:

[[WEB TECH NEWS] Cross Domain 깨부수기 참 쉽게.](http://webtn.tistory.com/entry/javascriptCross-Domain-%EA%B9%A8%EB%B6%80%EC%88%98%EA%B8%B0)<br>
[[codeJS] JQUERY의 JSONP을 사용한 크로스 도메인간 통신](http://www.codejs.co.kr/jquery-jsonp/)<br>
[[스토브 훌로구] CrossDomain Ajax 호출#1: jQuery JSONP ajax 호출 이용.](http://stove99.tistory.com/10)<br>
[[Final.Data] ajax 크로스도메인 문제해결 / [Ajax] CrossDomain 설정](https://m.blog.naver.com/PostView.nhn?blogId=youngram2&logNo=220129424078&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)

<hr>

## 1. 현상

$.ajax() 같은 ajax 관련 함수를 호출할 때 타겟이 되는 URL이 클라이언트와 다른 도메인이면 호출이 되지 않습니다.
자바스크립트 (Javascript) 보안 정책 중 하나인 동일 근원 정책(Same-Origin Policy)에 걸리게 되기 때문입니다.

### 1.1. CORS 표준

웹 브라우저에서는 Ajax를 사용해 데이터를 가져올 수 있도록 XHR(XMLHttpRequest)을 지원하고 있습니다.
하지만 보안 문제가 있기 때문에 웹 사이트에서 제공하는 서버가 아닌 다른 서버는 접속하지 못하게 제약을 걸었습니다.
그러나 OpenApi의 활용이 점점 늘어나고 있고,
하나의 클라이언트에서도 여러 서버에 접속하여 데이터를 가져와야 하는 일이 빈번하게 일어나기 때문에 이 제약이 걸림돌이 되는 경우가 많습니다.

그렇기 때문에 Cross-Origin Resource Sharing 이라는 CORS 표준을 만들어 데이터 제공 요청을 받은 서버가 허용할 경우 다른 웹 서버로도 접속할 수 있게 되었습니다.

더 자세한 내용을 보시려면 [모질라 HTTP 접근 제어(CORS)](https://developer.mozilla.org/ko/docs/Web/HTTP/Access_control_CORS)를 참고해 봅시다.

## 2. 해결책

### 2.1. document.domain
~~~javascript
/*
http://apple.naver.com/apple.jsp -> http://bear.naver.com/bear.jsp
apple.jsp 에서 bear.jsp에 ajax 요청을 보낼 경우입니다.
이 방법은 서브도메인만 다를 때 사용할 수 있습니다.

다음과 같은 형태로 스크립트에 넣어주면 됩니다.
*/

/* apple.jsp */
document.domain = 'naver.com';

/* bear.jsp */
document.domain = 'naver.com';
~~~

### 2.2. Proxy를 이용하는 방법
~~~javascript
/*
http://apple.com/apple.jsp -> http://bear.com/bear.jsp
apple.jsp에서 bear.jsp에 ajax 요청을 보낼 경우 도메인이 다르기 때문에 document.domain이 적용이 되지 않습니다.

이런 경우 apple.jsp에서 proxy server를 하나 띄웁니다.

proxy server는 Java HttpURLConnection으로 bear.jsp를 호출하여 결과값을 apple.jsp로 전달해줍니다.

[요청]
[ apple.jsp -> proxy server ] -> [ bear.jsp ]
         (요청 서버)            ->   (응답 서버)
*/
~~~

### 2.3. jsonp를 이용하는 방법

~~~javascript
/*
jQuery Version 1.2 이상부터는 JSONP 호출에 대한 네이티브 지원이 제공되고 있습니다.
JSONP 콜백을 지정하는 경우 다른 도메인에 있는 JSON 데이터를 로드할 수 있으며 JSONP 콜백은 "url?callback=?" 이라는 구문을 사용합니다.

그런데 JSONP는 호출방식이 GET 방식을 사용하기 때문에 Parameter의 양이 많으면 문제가 됩니다.
만약 넘기는 Parameter 값의 크기가 작다면 사용해볼만 합니다.
*/

jQuery.getJSON(url+"&callback=?", function(data) {
    alert("Symbol: " + data.symbol + ", Price: " + data.price);
});
~~~

### 2.4. header 설정

~~~java
/*
Header에 있는 Access-Control-Allow 등을 변경하여 보내서 설정하는 방법입니다.

Java 기준으로 요청 받는 서버 & 페이지에서 아래와 같이 헤더 설정을 해줍니다.
*/

response.addHeader("Access-Control-Allow-Origin", "*");
response.setHeader("Access-Control-Allow-Headers", "origin, x-requested-with, content-type, accept");
~~~















