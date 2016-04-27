### MessageSource 접근방법

> messages-properties.xml

```xml
<properties>
	<comment>application-properties</comment>


	<entry key="msg.test1">ko 한글 정보는...</entry>
	<entry key="msg.test2">ko 파라미터1 = {0}, 파라미터2 = {1}...</entry>
</properties>
```

> context-common.xml

```xml
..
<bean id="messageSource" class="org.springframework.context.support.ReloadableResourceBundleMessageSource"><!-- org.springframework.context.support.ResourceBundleMessageSource -->
	<property name="basenames">
		<list>
			<value>classpath:/properties/messages-properties</value>
		</list>
	</property>
</bean>
..
```

* JSP에서

```html
<li>
	msg = <spring:message code="msg.test1"/>
</li>
<li>
	msg param = <spring:message code="msg.test2" arguments="첫번째, 두번째" />
</li>
</code>
  * msg = ko 한글 정보는...
  * msg param = ko 파라미터1 = 첫번째, 파라미터2 = 두번째...
```

* JAVA에서
```java
...
@Resource MessageSource messageSource;
..

log.debug("msg.test1: {}", messageSource.getMessage("msg.test1", null, Locale.getDefault()));
log.debug("msg.test2: {}", messageSource.getMessage("msg.test2", new Object[]{"첫번째","두번째"}, Locale.getDefault()));
</code>
  * msg.test1: ko 한글 정보는...                           
  * msg.test2: ko 파라미터1 = 첫번째, 파라미터2 = 두번째...
```