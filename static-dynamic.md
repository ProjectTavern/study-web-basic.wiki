## static

~~~javascript
function f() {
    function g() {
    }
}
~~~

## dynamic

~~~javascript
function g() {
}
function f() {
    g();
}
~~~