### 정적 자원 Include

* Project에 포함된 리소스 자원

```xml
<%@taglib prefix="url" uri="http://ezdevgroup.org/url"%>

<script src="${url:resource('/resources/js/jquery-1.11.1.min.js')}"></script>
```

* 이지서버와 같은 외부 리소스 자원

이 기능은 Http기반하에 작동하기 때문에 Protocal에 따라서(http, https) 자동으로 적용된다.

```html
<%@taglib prefix="url" uri="http://ezdevgroup.org/url"%>

<!-- Spring Container 안에서의 방법 -->
<img src="${url:img('/welfare/eznew/service/images/logo/2013/logo_ez1.gif')}" />
<!-- http://img.ezdevgroup.org/welfare/eznew/service/images/logo/2013/logo_ez1.gif -->

<!-- Sitemesh의 사용으로 Sitemesh Include로 별도의 파싱과정이 발생하는 상황에서의 방법(img 함수명에 숫자 2가 붙고, request 정보를 보내 줘야 함) -->
<img src="${url:img2('/welfare/eznew/service/images/logo/2013/logo_ez1.gif', pageContext.request)}" />
<!-- http://img.ezdevgroup.org/welfare/eznew/service/images/logo/2013/logo_ez1.gif -->
	```