# ezwel-core-framework
공통 표준 Framework 에서 제공하는 기능을 설명한다.

## 리소스 관리
리소스 파일은 .properties를 사용하지 말고, .xml 확장자를 사용하도록한다.
.properties의 경우 ISO-8859-1 Endcoding만 지원하므로 기본적으로는 한글 사용에 제약이 있다.
  * [[다국어 처리 MessageSource]]
  * [[Glboal Properties 사용]]
  
## Transaction
  * [[트랜잭션 관리]]


## Controller
  * [[Class Method 케이스별 사용방법]]
  * [[페이징 처리 방법]]
  * [[RESTFul 설계에 따른 HTTP METHOD, PUT, DELETE... 사용]]


## View 관련
  * [[ContentType에 따른 뷰처리]]
  * [[Spring El 의 유용한 활용방법]]
  * [[커스텀 태크]]

## Cache
캐쉬로는 서버 캐쉬로 EhCache 와 Infinispan 를 사용한다.
상황에 따라 로컬 캐쉬로 EhCache를 사용 할 수 있고, 소스코드에서 아무런 수정 없이 전환 가능하게 설계되어 있다.
  
  * [[EhCache 설정 및 사용]]
  * [[Infinispan 설정 및 사용]]