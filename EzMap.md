org.apache.commons.collections.map.ListOrderedMap 를 상속받아 구현되어 put 된 값의 정렬을 보장함
또한 DB Field 의 _(하이픈) 스타일을 Camel 표기법으로 변환된 key값으로 put 한다.

### MyBatis

> sqlMapConfig.xml

```xml
...
<typeAliases>
	<!--
		필요에 따라 아래와 같이 재정의 하여 기능 추가하여 사용한다.
		<typeAlias type="org.ezdevgroup.ezframework.support.dataaccess.EzMap" alias="ezMap" />
	-->
	<typeAlias type="org.ezdevgroup.sample.domain.EzMap" alias="ezMap" />
</typeAliases>
...
```

### 셈플

* Query

> SampleMapper.xml

```xml
<select id="getSampleOneToOne" resultType="ezMap">
	/*
		sample OneToOne
		getSampleOneToOne
		org/ezdevgroup/sample/persist/sample/user-mapper.xml
	*/
	SELECT
		A.SEQ  /* 모든 필드들은 자동으로 Camel표기법으로 변환되어 put된다. *.
		, A.NAME
		, A.EMAIL
		, B.MSG
	FROM EZ_SAMPLE A, EZ_SAMPLE_DESC B
	WHERE A.SEQ = B.SEQ
</select>
```

* Controller
	
	* Service, Mapper 생략
	
	> SampleController.java
	
	```java
	@RequestMapping(value = "/relation", method = RequestMethod.GET)
	public String relation(Model model) {
		// My


		List<EzMap> sampleOneToOne = sampleService.getSampleOneToOne();
		model.addAttribute("sampleOneToOne", sampleOneToOne);
	}
	```

* View JSTL Case

	```jsp
	<c:forEach var="sampleVo" items="${ sampleOneToOne }">
	<tr>
		<td>${sampleVo.seq}</td>
		<td>${sampleVo.name}</td>
		<td>${sampleVo.email}</td>
		<td>${sampleVo.msg}</td>
		<td>${sampleVo.getPhone('phone')}</td>
		<td>${sampleVo.seq}</td>
	</tr>
	</c:forEach>
	```

* View Scriptlets Case
	* getString, getInteger, getNumberDot, getPhone 등 추가 함수를 이용 할 수 있다.
	
	```jsp
	<%
	List<EzMap> sampleOneToOneList = (List<EzMap>) request.getAttribute("sampleOneToOne");
	if (sampleOneToOneList != null) {
		for (int i=0,size=sampleOneToOneList.size(); i<2; i++) {
			EzMap sample = sampleOneToOneList.get(0);
			out.print("<div>" + sample.getInteger("seq") + ", " + 
								sample.getString("name") + ", " + 
								sample.getInteger("abCd") + ", " + 
								sample.getNumberDot("abCd") + ", " + 
								sample.getString("phone") + ", " + 
								sample.getPhone("phone") + 
						"</div>");
		}
	}
	%>
	```