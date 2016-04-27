### Class Method 케이스별 사용방법
Web Controller Class의 케이스별 사용방법을 설명한다.

* Class

	* Case 1
	
		Method에 선언한 @RequestMapping 정보만을 이용한다.
		
		```java
		@Controller
		public class SampleController {
		}
		```

	* Case 2
	
	접두어를 지정한다.
	Class @RequestMapping + Method @RequestMapping
	
	```java
	@Controller
	@RequestMapping("/sample")
	public class SampleController {
	```

* Method

	* @RequestParam
	
	요청 파라미터를 일반 변수 및 Map 스타일의 변수에 바인딩한다.

		* defaultValue = 생략 가능하다.
		* Map 형태로 Parameter를 받을 경우 배열의 경우는 org.springframework.util.MultiValueMap 를 이용해서 처리 할수 있다.
		```java
		@RequestMapping(value="/testParams1")
		public void testParams1(@RequestParam(defaultValue="냠냠") String test, Model model) {
			log.debug("test: {}", test);
		}

		@RequestMapping(value="/testParams2")
		public void testParams2(@RequestParam Map<String, Object> params, Model model) {

			log.debug("params: {}", params);
		}

		@RequestMapping(value="/testParams3")
		public void testParams3(@RequestParam MultiValueMap<String, String> params, Model model) {

			log.debug("params: {}", params);
		}
		```

	* @ModelAttribute

	요청 파라미터를 Value Object 형태의 Calss 에 바인딩한다.

		* Spring form Tag를 사용 할 경우 <form:form modelAttribute="smaple"..> 에 지정된 정보를 @ModelAttribute("sample") 와 같이 지정한다.
		* 일반적인 경우는 자동 바인딩 된다.
		* 함수 파라미터의 경우 요청 바인딩 Class 변수에 한해서 변수명에 Vo를 붙여준다.

		```java
		@RequestMapping(value="/testParams4")
		public void testParams4(@ModelAttribute("sample") Sample sampleVo, Model model) {

			log.debug("sampleVo: {}", sampleVo);
		}
		```

	* @PathVariable
	
	RestFul 방식의 URI를 처리한다.

	  * 호출 URI가 "/user/ddakker" 일 경우 "ddakker" 이 String userId에 바인딩 된다.

	```java
	@RequestMapping(value = "/user/{userId}", method = RequestMethod.GET)
	public String list(@PathVariable String userId, Model model) {
		log.debug("userId: {}", userId);
		// TODO : 상세 구현

		return "acl/user/userInfo";
	}
	```