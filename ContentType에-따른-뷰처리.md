Http Header의 ContentType(Header=Accept) 값에 따라 View가 결정된다.

또다른 방법으로 호출 확장자를 통한 방법도 가능은 하다.

예) ../test.ez, ../test.xml, ../test.json, ../test.jsonp

> servlet-mvc.xml

```xml
<beans>
	<bean class="org.springframework.web.servlet.view.ContentNegotiatingViewResolver">
		<property name="order" value="2" />
		<property name="contentNegotiationManager">
			<bean class="org.springframework.web.accept.ContentNegotiationManager">
				<constructor-arg>
					<bean class="org.springframework.web.accept.HeaderContentNegotiationStrategy" />
				</constructor-arg>
			</bean>
		</property>
		<property name="defaultViews">
			<list>
				<!-- JSON View -->
				<bean class="org.springframework.web.servlet.view.json.MappingJackson2JsonView" />

				<!-- JSONP View -->
				<bean class="org.ezdevgroup.ezframework.web.servlet.view.json.MappingJsonpView" />

				<!-- XML View -->
				<bean class="org.ezdevgroup.ezframework.web.servlet.view.xml.MappingXmlView" />
			</list>
		</property>
	</bean>

	<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<property name="order" value="3" />
		<property name="prefix" value="/WEB-INF/jsp/view/" />
		<property name="suffix" value=".jsp" />
	</bean>
</beans>
```

### 상황별 셈플링

* HTML
	* text/html
	* org.springframework.web.servlet.view.InternalResourceViewResolver
	
	```js
	jQuery.ajax({
		url: '/sample/resultCase.ez',
		dataType: 'html',
		error: function(jqXHR, textStatus, errorThrown){
			alert("error: " + jqXHR + "\n" + textStatus + "\n" + errorThrown);
		},
		success: function(data, textStatus){
			jQuery("#divResult").html("textStatus=" + textStatus);
			jQuery("#txtaData").val(data);
		}
	});
	```
	
	```html
	<html>
	<head>
	</head>
	<body>
	....
	</body>
	</html>
	```

* XML
	* application/xml
	* org.ezdevgroup.ezframework.web.servlet.view.json.MappingJsonpView
	
	```js
	jQuery.ajax({
		url: '/sample/resultCase.ez',
		dataType: 'xml',
		error: function(jqXHR, textStatus, errorThrown){
			alert("error: " + jqXHR + "\n" + textStatus + "\n" + errorThrown);
		},
		success: function(data, textStatus){
			// XML Object
			var iter = data.getElementsByTagName("sampleList")[0].childNodes;
			for (var i = 0; i < iter.length; i++) {
				alert(iter[i].getElementsByTagName("name")[0].childNodes[0].nodeValue);
			} 
		}
	});
	```
	
	```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<result>
		<result>0000</result>
		<message/>
		... request.setAttribute에 담긴 모든 정보 ...
	</result>
	```

* JSON
	* application/json
	* org.springframework.web.servlet.view.json.MappingJackson2JsonView
	
	```js
	jQuery.ajax({
		url: '/sample/resultCase.ez',
		dataType: 'json',
		error: function(jqXHR, textStatus, errorThrown){
			alert("error: " + jqXHR + "\n" + textStatus + "\n" + errorThrown);
		},
		success: function(data, textStatus){
			jQuery("#divResult").html("data.result=" + data.result);
			jQuery("#divSelector").html("a=" + data.a + ", sampleList[0].name=" + data.sampleList[0].name)
			jQuery("#txtaData").val(JSON.stringify(data));

			var iter = data.sampleList;
			for (var i = 0; i < iter.length; i++) {
				alert(iter[i].name);
			}

		}
	});
	```
	
	```json
	// ... request.setAttribute에 담긴 모든 정보 ...
	{"message":"","result":"0000", "sampleList":[{"name":"ddakker","email":null,},{"name":"ddakker2","email":null}]}
	```

* JSONP
	* text/javascript
	* org.ezdevgroup.ezframework.web.servlet.view.json.MappingJsonpView
	
	```js
	jQuery.ajax({
		url: '/sample/resultCase.ez',
		dataType: 'jsonp',
		error: function(jqXHR, textStatus, errorThrown){
			alert("error: " + jqXHR + "\n" + textStatus + "\n" + errorThrown);
		},
		success: function(data, textStatus){
			jQuery("#divResult").html("data.result=" + data.result);
			jQuery("#divSelector").html("a=" + data.a + ", sampleList[0].name=" + data.sampleList[0].name)
			jQuery("#txtaData").val(JSON.stringify(data));

			var iter = data.sampleList;
			for (var i = 0; i < iter.length; i++) {
				alert(iter[i].name);
			}

		}
	});
	```
	
	```js
	// ... request.setAttribute에 담긴 모든 정보 ...
	callbackFun({"message":"","result":"0000", "sampleList":[{"name":"ddakker","email":null,},{"name":"ddakker2","email":null}]})
	```