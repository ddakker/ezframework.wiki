### 사용자 정보 및 권한 정보 얻기

* JAVA
```java
@RequestMapping(value="/security")
public String security(Model model, Principal principal, HttpServletRequest request) {
	if (UserDetailsHelper.isAuthenticated() ) {
		System.out.println("principal: " + principal.getName());
		
		User user = UserDetailsHelper.getAuthenticatedUser();
		System.out.println("getUserId: " + user.getUserId());
		System.out.println("getUserNm" + user.getUserNm());
		
		for (String role : UserDetailsHelper.getAuthorities()) {
			System.out.println("role: " + role);
		}
	}
	System.out.println("IS ROLE_ADMIN: " + request.isUserInRole("ROLE_ADMIN"));
	System.out.println("IS ROLE_MIDDLE_ADMIN: " + request.isUserInRole("ROLE_MIDDLE_ADMIN"));
	System.out.println("IS ROLE_USER: " + request.isUserInRole("ROLE_USER"));
	
	
	return "sample/security";
}
```



* JSP

권한별 UI 제어 ====

```html
<sec:authorize access="hasAnyRole('ROLE_ADMIN')">
	<button>관리자만 보일거임</button>
</sec:authorize>

<sec:authorize access="hasAnyRole('ROLE_MIDDLE_ADMIN')">
	<button>중간 관리자 및 상위 계층 권한자 보일거임</button>
</sec:authorize>

<sec:authorize access="hasAnyRole('ROLE_USER')">
	<button>사용자 및 상위 계층 권한자 보일거임</button>
</sec:authorize>

<sec:authorize access="hasAnyRole('ROLE_MIDDLE_ADMIN, ROLE_USER')">
	<button>사용자랑 중간관리자 및 상위 계층 권한자 보일거임</button>
</sec:authorize>
```

Session 사용자 접근

```html
사용자 아이디: <b><sec:authentication property="principal.user.userId"/></b>
사용자 이름: <b><sec:authentication property="principal.user.userNm"/></b>
```