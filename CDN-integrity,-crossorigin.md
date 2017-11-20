integrity, crossorigin이 붙어 있는 이유는 보안 때문.
W3C에서 Subresource Integrity라는 HTTP가 스크립트를 제어할 수 있는 기능을 추가했는데 해쉬값으로 스크립트를 증명하고 해쉬값이 브라우져 값과 일치 하지 않으면 실행되지 않도록 한다.

integrity는 소스코드가 조작된 경우 코드가 로드되지 못하도록 브라우져에게 체크하도록 하는 해쉬값.

crossorigin(anonymous, use-credentials)은 요청이 same-origin이 아닌 경우, Subresource Integrity 요구사항 검사가 Cross Origin Resource Sharing을 사용하여 로드될 수 있도록 하기 위한 것.

[Subresource Integrity](https://www.w3.org/TR/SRI/)
<br>
[이스트시큐리티 알약 블로그](http://blog.alyac.co.kr/321)