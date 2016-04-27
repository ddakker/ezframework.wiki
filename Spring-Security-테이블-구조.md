### 접근제한
일반적인 셈플링 구조는 Spring Application Context 설정파일에서 XML 기반으로 호출 URL에 대한 접근권한 목록을 작성한다.
하지만 이러한 방법은 실무에서는 사용하기 쉽지 않다.
대부분의 실무에서는 아이디, 아이디에 따른 그룹이 존재 하고, 아이디별 접근할수 있는 호출 및 그룹별로 접근할수 있는 호출 등 무수히 많은 상황들이 있고, 이러한 상황들을 XML에 기술하게되면 관리가 힘들어질 뿐만 아니라 일반 웹사이트 관리자 입장에서는 할수 없을뿐더러 개발자 입장에서도 쉽지 않다.
따라서 이러한 접근제한 정보를 DB에 담고 이용한다.

### DB Schema
DB에 구조는 아래와 같다.
  * USER - 각 프로젝트 업무의 사용자 테이블이다.
  * ACL_RESOURCE - 호출에 대한 URL 패전 정보가 들어간다.
  * ACL_AUTH - 권한 정보가 들어간다.
  * ACL_AUTH_RESOURCE - 각 권한에서 접근할 수 있는 URL 패턴 정보를 맵핑한다.
  * ACL_USER_AUTH - 사용자별 권한을 준다. 각 사용자는 1개 이상의 권한을 갖는다.
  * ACL_AUTH_HIERARCHY - 각 권한 별 계층관계를 부여한다.
    * 예를들어 "ddakker" 사용자가 "ROLE_ADMIN"권한, "32827980" 사용자는 "ROLE_USER"권한 각각 한개씩 주어졌다고 가정할때, "ROLE_ADMIN" > "ROLE_USER" 이런 부모자식 관계가 지정되었다면, "ddakker"이라는 사용자는 권한을 "ROLE_AMDIN"만 DB상으로 부여했지만, 로그인 했을 경우 ["ROLE_USER", "ROLE_USRE"] 두가지 권한을 갖게된다.

![](https://raw.githubusercontent.com/ddakker/ezframework/master/documents/img/acl_db_erd.png)