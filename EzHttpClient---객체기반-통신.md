Http Protocal 기반으로 외부와 통신하는 방법에 대해 설명한다.


### 상황. 404 에러
getStatusCode() 함수를 통하여 [[http://ko.wikipedia.org/wiki/HTTP_%EC%83%81%ED%83%9C_%EC%BD%94%EB%93%9C|HttpStatus]]값을 확인 할 수 있다.

```java
@Test
public void test404_에러_페이지() {
	EzHttpClient http = new EzHttpClient();
	http.setUrl("http://test.ezdevgroup.org/adfasdf");
	int statusCode = http.send();

	System.out.println("http.getStatusCode(): " + statusCode);
	assertThat("404여부", statusCode, is(404));
}
```

### 상황. 세션 유지
로그인 후 통신에 대한 방법으로 EzHttpClient Instance를 재사용함으로서 해결 할 수 있다.

```java
@Test
public void testSession_세션_유지() {
	EzHttpClient http = new EzHttpClient();
	http.setUrl("http://test.ezdevgroup.org/web/login?id=1&pwd=2");
	int statusCode = http.send();

	System.out.println("http.getStatusCode(): " + statusCode);
	assertThat("로그인 정상 여부", http.getResultString().indexOf("/msin"), greaterThan(-1));




	statusCode = http.send("http://test.ezdevgroup.org/main");
	System.out.println("http.getStatusCode(): " + statusCode);
	assertThat("로그인 후 메인 페이지 정상 여부", http.getResultString().indexOf("/logo_test.jpg"), greaterThan(-1));
}
```

### 상황. 쿠키 설정 및 획득
임의로 쿠키를 생성하거나(임의 로그인 기능 등) 결과에 대한 쿠키 정보를 획득 할 수 있다.

```java
@Test
public void testCookieSetGet_쿠키_설정_및_가져오기() {
	CookieStore cookies = new BasicCookieStore();
	BasicClientCookie cookie = new BasicClientCookie("xeak", "6dd511c2978b5d1e5e3ebe3d65950ec6");
	cookie.setDomain(".ezdevgroup.org");
	cookies.addCookie(cookie);

	EzHttpClient http = new EzHttpClient();
	http.setUrl("http://intranet.ezdevgroup.org/zbxe/?document_srl=161206");
	http.setCookies(cookies);
	int statusCode = http.send();

	assertThat("쿠키 셋팅으로 정상 로그인여부", http.getResultString().indexOf("pw["), greaterThan(-1));


	http = new EzHttpClient();
	http.setUrl("http://ezcafe.ezdevgroup.org/login/loginAction.ez?userBean.cookieSaveYn=on&userBean.userId=20111085&userBean.userPwd=lee1474");
	statusCode = http.send();

	assertThat("로그인 통신 정상 여부", statusCode, is(HttpStatus.SC_OK));

	boolean isKeyEzcafe = false;
	for (Cookie c : http.getCookies().getCookies()) {
		if (c.getName().equals("ezcafe")) {
			isKeyEzcafe = true;
			break;
		}
	}
	assertThat("로그인 쿠키 정상 여부", isKeyEzcafe, is(true));
}
```

### 상황. 파라미터에 대한 암호화 및 결과 값에 대한 복호화
외부로 통신 시 파라미터 값을 암호화 할 필요가 있다.

암호화하는 대상은 setParams(Map) 에 설정되는 값에만 해당되며, 암호화 방법은 setSecurity(암호화 객체) 함수를 통하여 가능하다.

현재 Base64만 있는 상태이며, 생성자(요청파라미터 암호화 여부, 결과 데이터 복호화 여부)를 통하여 상세 설정 가능하다.

별도의 암/복호화 방법을 정의 하려면 org.ezdevgroup.ezframework.support.wrapper.http.security.Security 추상화 객체를 상속받아 구현하면 된다.

```java
@Test
public void testSecurity_암호화() {

	Map<String, Object> params = new HashMap<String, Object>();
	params.put("userKey", "1000122715");


	EzHttpClient http = new EzHttpClient();
	http.setUrl("http://test.ezdevgroup.org/web/login/login?id=1&pwd=2");
	http.setParams(params);
	http.setSecurity(new Base64(true, false));
	int statusCode = http.send();

	assertThat("파라미터 암호화 정상 여부", http.getResultString().indexOf("/main"), greaterThan(-1));
}
```

### 상황. Content Body를 통한 객체기반 통신
요청/응답 데이터를 객체 기반으로 이용할 수 있도록 한다.
실제 주고 받는 데이터는 JSON으로 하고, EzHttpClient 에서 요청에 대한 객체정보를 JSON형태로 변환하여 원격지를 호출하고, 원격지에서는 결과를 JSON형태로 리턴해준다.

```java
@Test
public void testJson_객체주고받기() {
	BodyData bodyDataParam = new BodyData();
	bodyDataParam.setName("ddakker");
	bodyDataParam.setAge(30);

	EzHttpClient http = new EzHttpClient();
	http.setUrl("http://localhost:8080/sample/messageBody");
	http.setMothod(EzHttpClient.POST);
	http.setContentType(EzHttpClient.CONTENT_JSON);
	http.setAccept(EzHttpClient.CONTENT_JSON);
	http.setBody(bodyDataParam);	// HashMap도 가능
	int statusCode = http.send();

	System.out.println("statusCode: " + statusCode);
	System.out.println("data: " + http.getResultString());

	ResponseData responseData = http.getResultClass(ResponseData.class);
	System.out.println("responseData: " + responseData);

	assertThat("객체 통신 정상 여부", responseData.getResult(), is("0000"));

	if (responseData != null) {
		System.out.println("responseData: " + responseData.getResult());
		System.out.println("responseData: " + responseData.getMessage());
		ResultSampleBody sesultSampleBody = responseData.getSampleBodyVo();
		if (sesultSampleBody != null) {
			System.out.println("sesultSampleBody.name: " + sesultSampleBody.getName());
			System.out.println("sesultSampleBody.age: " + sesultSampleBody.getAge());
		}
	}
}
```

### 상황. HTTP Basic Authentication

```java
@Test
public void test_BasicAccessAuthentication() {
	UsernamePasswordCredentials credentials = new UsernamePasswordCredentials("admin@2001", "admin");

	EzHttpClient http = new EzHttpClient();

	Map<String, Object> params = new HashMap<>();

	http.setUrl("http://localhost:8080/sample");

	http.setMothod(EzHttpClient.POST);
	//http.setContentType(EzHttpClient.CONTENT_JSON);
	//http.setAccept(EzHttpClient.CONTENT_JSON);
	http.setDataType(EzHttpClient.JSON);
	http.setBody(params);
	http.setCredentials(credentials);
	http.send();
	System.out.println(http.getResultString());

	Map<String, Object> resultMap = http.getResultClass(HashMap.class);
	System.out.println(resultMap);

	assertThat("성공 여부", resultMap, hasEntry("result", "0000"));
}
```