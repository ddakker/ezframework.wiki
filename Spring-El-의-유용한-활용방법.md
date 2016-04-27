### Java Api 접근 방법(Java Static Method Call)

JSP View에서 데이터 가공이 필요할때 별도의 CustomTag를 만들지 않고도 SpringEl을 활용하면 손쉽게 사용할 수 있다.

```html
<li>java Date = <spring:eval expression='new java.util.Date()'/>" />
<li>Java DecimalFormat = <spring:eval expression='new java.text.DecimalFormat("###,##0").format(1000)'/>
```