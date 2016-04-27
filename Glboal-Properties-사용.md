### 접근방법

> globals-properties.xml

```xml
<properties>
	<comment>globals-properties local</comment>
	<entry key="server.type">local</entry>								<!-- 서버정보[local,dev,stage,real] -->

	<entry key="server.type">local</entry>								<!-- 서버정보[local,dev,stage,real] -->

	<entry key="content.key.result.code">result</entry>					<!-- 결과 코드 Key -->
	<entry key="content.key.result.message">message</entry>				<!-- 결과 메시지 Key -->
	<entry key="content.value.success">0000</entry>						<!-- 처리 성공 -->
	<entry key="content.value.exception">9001</entry>					<!-- 처리 실패 -->
	<entry key="content.value.badcreden">8001</entry>					<!-- 권한 획득 실패 -->
	<entry key="content.value.notauth">8002</entry>						<!-- 권한 없음 -->

	<entry key="view.jsp.error">error/error</entry>						<!-- 에러 페이지 -->
	<entry key="view.jsp.failauth">error/failAuth</entry>				<!-- 권한 획득 실패(로그인 실패) -->
	<entry key="view.jsp.notauth">error/notAuth</entry>					<!-- 권한 없음 -->

	<entry key="page.main.url">/sample</entry>							<!-- 메인 페이지 -->
	<entry key="page.login.form.url">/login/form</entry>				<!-- 로그인 폼  페이지[PMS는 이 단계에서 GW와 연동처리] -->
	<entry key="page.login.url">/login</entry>							<!-- 로그인 처리 페이지[Spring j_spring_security_check 대체] -->
	<entry key="page.logout.url">/login/logout</entry>					<!-- 로그아웃 완료 페이지 -->
	<entry key="page.accessDenied.url">/login/accessDenied</entry>		<!-- 권한 없음 -->

	<entry key="page.login.success.url">/sample</entry>					<!-- 로그인 완료 페이지 -->
	<entry key="page.logout.success.url">/login/form</entry>			<!-- 로그아웃 완료 페이지 -->
	<entry key="page.ssl.channel">any</entry>							<!-- 페이지 SSL 설정 -->

	<entry key="jdbc.default.driverClassName">core.log.jdbc.driver.OracleDriver</entry>
	<entry key="jdbc.default.url">jdbc:oracle:thin:@localhost:1521:test</entry>
	<entry key="jdbc.default.username">test</entry>
	<entry key="jdbc.default.password">test</entry>

	<entry key="mail.server"></entry>
	<entry key="mail.admin"></entry>

	<entry key="site.url">http://localhost:8080</entry>
	<entry key="site.domain">localhost</entry>

	<entry key="resource.imgEzwel">http://img.ezdevgroup.com</entry>
	<entry key="resource.imgEzwels">https://img.ezdevgroup.com</entry>
</properties>
```

> context-common.xml

```xml
..
<util:properties id="global" location="classpath:/properties/global-properties.xml" />
<bean id="globalsProperties" class="org.ezdevgroup.ezframework.web.GlobalProperties">
	<constructor-arg index="0">
		<ref bean="global" />
	</constructor-arg>
</bean>
..
```

* JSP에서

@global은 context-common.xml 에서 지정한 id 값에 따른다.
```html
<li>
	<spring:eval expression="@global['jdbc.default.driverClassName']" />
</li>

<li>
	<spring:eval var="serverType" expression="@global['server.type']" />
	<c:if test="${ serverType == 'local' }">
		로컬임
	</c:if>
</li>
```
  
* JAVA에서

```java
...
@Value("#{global['jdbc.default.driverClassName']}") private String driverClassName;
@Resource GlobalsProperties globalsProperties;
..

log.debug("jdbc.default.driverClassName: {}", globalsProperties.getProperty("jdbc.default.driverClassName"));
log.debug("driverClassName: {}", driverClassName);
```
