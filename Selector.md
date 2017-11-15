## 타입 선택자
tagName
~~~css
div {
    color: blue;
}
~~~

## 아이디 선택자
#idName
~~~css
#username {
    color: black;
}
~~~

## 클래스 선택자
.className
~~~css
.btn {
    color: red;
}
~~~

## 전체 선택자
\*
~~~css
* {
    color: black;
}
~~~

## 자식 선택자
parentTagName > childTagName
~~~css
div > p {
    color: green;
}
~~~

## 인접 선택자
tagName + nextTagName
~~~css
p > a {
    color: orange;
}
~~~

## 속성 선택자
tagName[attributeName]
~~~css
*[name] {
    color: yellow;
}
p[class] {
    color: green;
}
img[longdesc] {
    background-color: black;
}
~~~

## 가상 클래스 선택자
a:style
~~~css
a {
    color: black;
}
a:hover {
    color: green;
}
a:visited {
    color: gray;
}
~~~

## 수도 클래스 선택자
:detail-condition
~~~css
.titleDiv:after {
    content: "Select your title."; color: red;
}
p:first-letter {
    font-size: 200%;
}
~~~


## 종속 선택자
tagName.class tagName
~~~css
p.mainStory a {
    color: green;
} 
~~~

## 하위 선택자
.className tagName
tagName tagName
~~~css
.mainStory li {
    color: yellow;
}
~~~

## 그룹 선택자
tagName, tagName, tagName ...
~~~css
div, h1 {
    color: purple;
}
~~~