Spring Security는 인증 및 URL 패턴별 접근제어를 담당한다.
인증이라 하면 기존 Session이나 Cookie를 이용하여 로그인 하는것을 말하고, Spring Security는 내부적으로 Session을 이용하여 처리한다.
접근제어는 URL, Class Method와 같은 각 요소들에 대해서 사용자가 접근 여부를 결정해주는 것을 의미한다.
현재 내부 표준프레임워크에서는 URL 패턴에 의한 접근제어만을 채택하고 있다.

### Spring Security
  * [[테이블 구조|Spring Security 테이블 구조]]
  * [[설정]]
    * [[기본|Spring Security 기본]]
    * [[확장-username 이외 추가 파리미터 및 HTTP BASE AUTH 인증|Spring Security 확장]]
  * [[Spring Security 관리 툴 내장]]
  * [[예제|Spring Security 예제]]

### 의존성
  * [[ezframework-web]]