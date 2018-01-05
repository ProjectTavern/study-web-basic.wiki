~~~javascript
0.3 == (0.1 + 0.2)
// false
~~~

Machine Epsilon

~~~javascript
var EPSILON = Math.pow(2, -53);
function epsEqu(x, y) {
    return Math.abs(x - y) < EPSILON;
}

epsEqu(0.1 + 0.2, 0.3)
// true
~~~