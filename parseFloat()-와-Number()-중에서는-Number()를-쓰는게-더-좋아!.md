parseFloat()는 값을 먼저 문자열로 파싱한 다음 앞 공백을 잘라낸 뒤, 앞에서부터 부동소수점 숫자로 볼 수 있는 만큼을 떼어 숫자로 변환.
부동소수점 숫자로 볼 수 없다면 NaN을 반환.

<br>
이러한 이유로 ..

~~~javascript
> Number(false)
< 0
> parseFloat(false)
< NaN
~~~
의 결과가 나온다.

그리고
~~~javascript
> parseFloat('123.45#')
< 123.45
> Number('123.45#')
< NaN
~~~
이런 식의 결과가 나온다.<br>
상황에 따라서 적절하게 잘 이용하면 될 것 같다.<br>
차이는 분명히 알고 있어야 하고.<br>