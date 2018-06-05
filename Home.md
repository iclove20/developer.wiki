# 이 프로젝트는

> 하나투어 모하지 플랫폼 구축 프로젝트 중 Backend MicroService 입니다.

## 기술 사양

### 개발 환경

1. 개발 언어는 **자바** 이며, JDK 버젼은 **_8_** 입니다.
   * JDK 9 버젼은 _JAXB_ 라이브러리가 삭제되어 Undertow 실행에 오류가 발생합니다.
1. 개발 IDE
   * Eclipse 기반의 최신 [Spring Tool Suite](https://spring.io/tools) (이하 STS) 를 기본으로 합니다.
   * [Visual Stuido Code](https://code.visualstudio.com/) (이하 VSC) 는 STS 의 대안으로 사용 가능하며, 추가 플러그인 설치로 코드 및 프로젝 문서 작성에 사용 가능합니다.
1. 코드 형상 관리
   * 코드 형상관리는 [Git](https://git-scm.com/) 을 이용합니다.
   * 원격 저장소는 [GitLab](https://about.gitlab.com/) 으로 관리되며, 개발자별 계정을 할당 받아 사용합니다.
1. 코드 빌드
   * 코드 빌드 및 라이브러리 의존성 관리를 위해 [Maven](http://maven.apache.org/) 을 사용합니다.
   * 지속적인 통합 빌드는 [Jenkins](https://jenkins.io/) 로 구축된 빌드 시스템에서 처리하며, 빌드 시스템에서 성공한 빌드에 대한 개발환경 배포를 처리합니다.
1. 코드 품질 관리
   * 코드 통합 빌드시 [SonarQube](https://www.sonarqube.org/) 를 이용하여 지속적으로 코드 품질에 대한 정적 분석을 수행하여 코드 품질을 관리합니다.
1. Database
   * 개인 개발환경에서의 Database 는 MariaDB 를 아래 명령어와 같이 Docker 로 구동하여 사용합니다.

    ```bash
    docker run -d \ # Daemon 모드로 MariaDB Docker Container 실행
        --name mohaji-mariadb \ # Docker Container 이름 설정
        -p 23306:3306 \ # 포트 충돌을 방지하기 위해 Docker Container 3306 포트를 Docker Host 의 23306 로 연결
        -e "MYSQL_ROOT_PASSWORD=mohajiroot" \ # Database ROOT 비밀번호 설정
        -e "MYSQL_DATABASE=mohajiplatform" \ # Mohaji Platform 프로젝트 Database 생성
        -e "MYSQL_USER=mohaji" \ # Database 접속 계정 설정
        -e "MYSQL_PASSWORD=mohajiservices" \ # Database 접속 계정의 비밀번호 설정
        mariadb:10 \ # MariaDB Docker Container Image 중 "10" 으로 tag 가 지정된 버젼 사용
        --character-set-server=utf8mb4 \ # Database 기본 CharacterSet 을 UTF8 로 설정
        --collation-server=utf8mb4_unicode_ci # Database 기본 Collation 을 UTF8 로 설정
    ```
1. RESTful 도구
   * API 구현 및 테스트를 위해 [POSTMAN](https://www.getpostman.com/apps) 을 이용합니다.

### 주요 Framework

* [Spring Boot](https://projects.spring.io/spring-boot/) 2.x
  * Spring 을 이용한 프로젝트 구성의 기본이 프레임워크입니다.
  * 별도로 명시된 협의사항이 없다면 Spring Boot 에서 제안하는 라이브러리 버젼을 사용합니다.
* [Spring Cloud](https://projects.spring.io/spring-cloud/) Finchley
  * Spring 기반의 MicroService 구축을 위한 프레임워크입니다.
* [MyBatis](http://www.mybatis.org/mybatis-3/)
  * Persistence Layer 를 담당하는 라이브러리로 Database 처리에 사용합니다.
* [HikariCP](https://brettwooldridge.github.io/HikariCP/)
  * 다른 Database Connection Pool 과 비교하여 탁월한 성능을 가지고 있고, Spring Community 에서도 이를 기본으로 추천하므로 HikariCP 를 기본 DBCP 로 사용합니다.
* [Jackson](https://github.com/FasterXML/jackson)
  * JSON, CSV, XML 등의 serialization / deserialization 처리에 사용합니다.
* [POI](https://poi.apache.org/)
  * Excel 파일 입 / 출력에 사용합니다.
* [iText](https://itextpdf.com/)
  * PDF 파일 생성에 사용합니다.
* [Undertow](http://undertow.io/)
  * WildFly 의 HTTP 처리 라이브러리로 [성능상의 이점](https://examples.javacodegeeks.com/enterprise-java/spring/tomcat-vs-jetty-vs-undertow-comparison-of-spring-boot-embedded-servlet-containers/)등을 고려하여 Spring Boot 의 Embeded Web Server 로 사용합니다.

### 주요 기술

* [Docker](https://www.docker.com/)
  * 즉시 배포 가능한 격리된 환경의 경량화된 가상화 기술로 본 프로젝트에서는 서비스 이미지 생성 및 개발환경 인프라 구성에 사용합니다.
* [OAuth 2](https://oauth.net/2/)
  * 계정 인증에 사용되는 인증 프로토콜 입니다.
  * 본 프로젝트에서는 Spring Security OAuth 라이브러리를 이용하여 구현합니다.
* [JWT](https://jwt.io/)
  * 인증에 따른 인증 서비스의 부하를 낮추기 위해 OAuth 와 함께 사용되는 라이브러리입니다.
* [AWS](https://aws.amazon.com/)
  * 본 프로젝트 개발 및 서비스 운영에 사용될 클라우드 인프라입니다.

## 개발 주요 인프라

> 개발에 사용되는 인프라는 아래와 같으며 _**코드 형상관리 시스템에서 계정을 할당받아 SSO 로 로그인 처리**_ 한다.

1. 코드 형상 관리 (GitLab): <https://git.mohaji.kr/>
1. 코드 통합 빌드 (Jenkins): <https://ci.mohaji.kr/>
1. 정적 코드 분석 (SonarQube): <https://qc.mohaji.kr/>
1. 일감 관리 (Redmine): <https://pms.mohaji.kr/>

## 모듈

> Backend 서비스는 아래 Maven Sub-module 로 구분됩니다.

|모듈명|설명 |Uri Prefix|Port|JVM Options|
|----|----|----------|----|-----------|
|server-eureka|MicroService 를 구성하고 있는 Service 접속 정보를 관리하는 서버입니다.|/eureka/|8761|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|server-config|각 Service 의 설정 관리를 중앙에서 처리하기 위한 설정 관리 서버입니다.|/config/|8888|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|server-zuul|사용자의 Request 진입점으로 CORS 문제를 해결하며, 각 MicroService 로 Request 선처리 작업 후 해당 Service 로 Request 를 전송하고 처리된 Response 의 후처리 작업을 진행합니다.|/zuul/|5555|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-manager|플랫폼 관리자의 인증 및 권한 확인을 처리하는 서비스입니다.|/manager/|8090|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-user|플랫폼 사용자의 인증 및 정보 관리를 처리하는 서비스입니다.|/user/|8100|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-product|상품 데이터 등을 처리하는 서비스입니다.|/product/|8110|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-promotion|쿠폰 데이터 등을 처리하는 서비스입니다.|/promotion/|8180|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-board|게시판, 댓글, 상담을 위한 지원 서비스입니다.|/board/|8190|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-trip|여행일정 데이터 등을 처리하는 서비스입니다.|/product/|8200|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-platform|플랫폼 운영에 필요한 코드 데이터 등을 처리하는 서비스입니다.|/platform/|8210|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-notification|SMS, Email, App Push 알림 등을 처리하는 서비스입니다.|/notify/|8220|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-vendor-hub|API 로 상품 정보 제공 및 판매가 가능한 업체의 API 를 처리하는 Hub 서비스입니다.|/vendor-hub/|8230|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|
|service-support|사용자를 위한 지원 서비스입니다.|/support/|8240|-Duser.timezone=UTC -Djava.net.preferIPv4Stack=true|

## 개발시 주의사항

* `server-eureka` 와 `server-config`, `server-zuul` 을 먼저 구동 후 구현해야 할 마이크로서비스를 구동해주세요.
* 개발 단계 (개인 개발환경, 개발서버, 운영서버) 별 변경이 필요한 설정은 `application.yml` 에 개인 개발환경 기준으로 명시해주세요. 주기적으로 해당 내용 검토후 Config 저장소에 반영토록 하겠습니다.
* Database 는 항상 새로운 환경에서 재사용 가능하도록 `schema.sql` 과 `data.sql` (필요시) 파일을 작성해주세요.
* 작업은 `dev` 브랜치에서 하고, 작업이 완료되면 `개발 PL` 에게 개발서버 반영을 요청해주세요.

## 구현 참고사항

### X-Requested-Lang 처리

API 사양서에 Request Header 로 `X-Requested-Lang` 로 전달되는 항목 처리를 위해 아래 내용 적용해주세요.

  1. pom.xml 에 의존성 추가
     ```xml
     <dependency>
        <groupId>com.mohajiplatform</groupId>
        <artifactId>commons-helper</artifactId>
        <version>${parent.version}</version>
     </dependency>
     ```
  2. WebMvcConfiguration 추가
     ```java
     @Configuration
     public class WebMvcConfiguration {

        @Bean
        public WebMvcConfigurer webMvcConfigurer() {
            return new WebMvcConfigurer() {
                @Override
                public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
                    resolvers.add(new LanguageRequestMethodArgumentResolver());
                }
            };
        }
     }
     ```
  3. Controller 의 Argument 로 `com.mohajiplatform.helper.model.Language` 선언

### Manager 인증 처리

1. `service-manager` 를 구동합니다.
2. Postman 으로 아래 파라메터와 같이 요청을 호출합니다. (/manager/oauth/token)
3. Response 에서 access_token 의 값을 복사합니다.
4. 서비스 요청 Request Header 항목에 Key 를 `Authorization` 으로 하고 Value 를 `Bearer ` + access_token 으로 하여 전송합니다.
   * ex) access_token 이 `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MjUyNTkzNDcsInVzZXJfbmFtZSI6InVzZXJAbW9oYWppLmNvLmtyIiwiYXV0aG9yaXRpZXMiOlsiUk9MRV9VU0VSIl0sImp0aSI6ImE3MmE0OTgzLTU4NTMtNGU2Ny04Y2YwLWM5ZGFjOTBlMzI4OCIsImNsaWVudF9pZCI6ImtyLm1vaGFqaS51c2VyIiwic2NvcGUiOlsibW9oYWppcGxhdGZvcm0iXX0.BPALnvMrpoMXGgbOZWUa9DrxavEYvmdh8TKaXgsNlD0` 이면, `Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1MjUyNTkzNDcsInVzZXJfbmFtZSI6InVzZXJAbW9oYWppLmNvLmtyIiwiYXV0aG9yaXRpZXMiOlsiUk9MRV9VU0VSIl0sImp0aSI6ImE3MmE0OTgzLTU4NTMtNGU2Ny04Y2YwLWM5ZGFjOTBlMzI4OCIsImNsaWVudF9pZCI6ImtyLm1vaGFqaS51c2VyIiwic2NvcGUiOlsibW9oYWppcGxhdGZvcm0iXX0.BPALnvMrpoMXGgbOZWUa9DrxavEYvmdh8TKaXgsNlD0` 으로 설정
5. access_token 의 유효시간은 30분입니다. access_token 만료시 다시 2번의 절차로 access_token 발급 받으세요.
6. Controller 의 Method Argument 로 `org.springframework.security.core.Authentication` 를 선언하여 사용하면 됩니다.

* Postman 파라메터

|구분 |Parameter |Value |
|----|----------|------|
|Header |Authorization |Basic a3IubW9oYWppLm1hbmFnZXI6bW9oYWpp |
|POST Parameter |username |master@mohaji.kr |
|POST Parameter |password |mohajiplatform |
|POST Parameter |grant_type |password |
|POST Parameter |scope |manager-console |

### JAVA Coding Convention

#### 기본

* [자바 기본 가이드라인](http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html) 을 준수합니다.
* [Statements](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-142311.html) 을 준수합니다.

#### 들여쓰기

* `Tab` 이 아닌 `Space 4칸` 을 사용합니다.
  * 이클립스 환결설정 > General > Editors > Text Editors > Insert spaces for tabs 체크 표시
  * EditPlus 도구 > 사용자도구 > 파일 : 설정 & 구문강조 > 탭/들여쓰기 > 탭/들여쓰기 4 설정, 탭 대신 공백 삽입 체크 표시
  * Notepad++ 설정 > 환경설정 > 탭 설정 > 탭 크기 4 설정, 공백으로 대체 체크 표시

* `Tab` 을 이용할 경우 사용자 환경등에 따라 들여쓰기 위치가 다르게 표시되거나, 버젼 관리시스템에서 변경된 것으로 잘못 인식할 수 있는 오류를 방지하기 위함입니다.

#### 로깅 프레임웍 사용

* `System.out.print` 대신 `Logger` 를 이용합니다.
  >```java
  > public class ExampleClass {
  >
  >     private static final Logger LOGGER = LoggerFactory.getLogger(ExcampleClass.class);
  > }
  >```

* IO 로 인한 시스템 성능 저하를 방지하기 위해 로깅 프레임웍 (Logback) 을 사용하며, 각 로거 레벨은 다음과 같이 사용합니다.

|레벨|설명|적용 환경|
|--|--|-----|
|debug|개발시 데이터 디버깅을 위해 사용|개발자 로컬, 개발서버|
|info |어플리케이션이 정상작동임을 알기 위한 단순 알림을 위해 사용|모든 환경|
|warn |발생이 예상되나 어플리케이션 동작에 지장을 주지 않는 내용 확인을 위해 사용|모든 환경|
|error|발생될 확률이 희박하나 발생시 즉각적인 조치가 필요한 코드 확인을 위해 사용|모든 환경|

#### 불필요한 코드 삭제

* 소스 형상 관리 시스템을 이용하여 변경이력이 관리되고 있으며, 차후에 불필요한 코드 삭제를 위해서는 매우 많은 비용이 필요하므로 사용하지 않는 코드는 주석처리하지 말고 즉시 삭제합니다.

#### 패키지

* **_기본 패키지명은_** `com.mohajiplatform` 로 합니다.

* MVC 의 Controller 에 해당 하는 클래스는 `com.mohajiplatform.<모듈 코드>.controller` 패키지 또는 그 하위에 위치합니다.
  > ```java
  > package com.mohajiplatform.front.controller;
  > package com.mohajiplatform.mobile.controller;
  > package com.mohajiplatform.bbs.controller.admin;
  > ```

* 비지니스 로직(서비스) 인터페이스 `com.mohajiplatform.<모듈 코드>.service` 패키지 또는 그 하위에 위치하며, 그 구현체는 하위에 `impl` 이라는 패키지에 위치합니다.
  > ```java
  > package com.mohajiplatform.tv.service;
  > package com.mohajiplatform.bbs.service.impl;
  > ```

* DB 처리를 위한 클래스는 `com.mohajiplatform.<모듈 코드>.persistence` 패키지 또는 그 하위에 위치하며, MyBatis Mapper Interface 는 `mapper` 라는 패키지에 MyBatis TypeHandler 는 'typehandler' 라는 하위 패키지에 위치합니다.
  > ```java
  > package com.mohajiplatform.tv.persistence.mapper;
  > package com.mohajiplatform.global.persistence.typehandler;
  > ```

#### 클래스

* **_클래스명은_** `대문자로 시작하는 CamelCase` 로 합니다.

* MVC 의 Controller 에 해당 하는 클래스는 `Controller` 접미사를 붙입니다.
  > ex) IndexController, EventController

* 비지니스 로직(서비스) 인터페이스는 `Service` 접미사를 붙입니다.
  > ex) UserService, BoardService

* 인터페이스 구현체는 `Impl` 접미사를 붙입니다.
  > ex) UserServiceImpl, BoardServiceImpl

* MyBatis Mapper 인터페이스는 `Mapper` 접미사를 붙입니다.
  > ex) UserMapper, BoardMapper

* MVC Interceptor 클래스는 `Interceptor` 접미사를 붙입니다.
  > ex) AccessInterceptor, ForceBrowserCompatibilityInterceptor

#### 메서드

* **_메서드명은_** `소문자로 시작하는 CamelCase` 로 합니다.

* 메서드에 전달되는 파라메터 또는 반환되는 값에서의 Map 클래스 사용을 지양합니다.
  * Model (VO) 클래스가 아닌 단순 Map 클래스 사용은 개발자의 오타 등 파악하기 힘든 오류를 유발할 가능성이 크기 때문입니다.

#### 변수

* **_변수명은_** `소문자로 시작하는 CamelCase` 로 합니다.

* **_상수는_** `대문자와 밑줄(_)로 이루어진 MacroCase` 로 합니다.
  > ```java
  > public static final String MAIN_DOMAIN = "mohaji.com";
  > private static final Logger LOGGER = LoggerFactory.getLogger(UserServiceImpl.class);
  > ```

* **_List_** 클래스의 인스턴스 변수는 코드 가독성 증대 및 변수명 지정을 쉽게 하기 위하여 `List` 라는 접미사를 붙입니다.
  > ```java
  > List<String> banWordList = new ArrayList<>();
  > ```

* **_Map_** 클래스의 인스턴스 변수는 코드 가독성 증대 및 변수명 지정을 쉽게 하기 위하여 `Map` 이라는 접미사를 붙입니다.
  > ```java
  > Map<String, String> serviceHostnameMap = new HashMap<>();
  > ```

#### 분기문

* **_if_** , **_else_** 뒤에 한칸을 뛰우며, 조건절 다음에 한칸을 뛰우고 다음의 형태를 가집니다.
  > ```java
  > if (condition) {
  >     // if 와 ( 사이에 공백, ) 와 { 사이에 공백
  > } else if (anotherCondition) {
  >     // } 와 else 사이에 공백
  > } else {
  >     // TODO
  > }
  > ```

* 코드 가독성 및 의도치 않은 오류 발생을 막기 위해 조건문 다음에 `{ }` 를 필수로 사용합니다.

* **_for_** 뒤에 한칸을 뛰우며, 조건절 다음에 한칸을 뛰우고 다음의 형태를 가집니다.
  > ```java
  > for (initialization; condition; update) {
  >     // TODO
  > }
  > ```

#### 예외

* `Exception` 은 불필요한 예외처리 코드 감소를 위해 `RuntimeException` 을 이용합니다.

* 예외 처리가 필요한 경우 예외 처리 코드는 다음의 형태를 가집니다.
  > ```java
  > try {
  >     // TODO Process Code
  > } catch (ExceptionClass exception) {
  >     LOGGER.error(exception.getMessage(), exception);
  >     // TODO Exception Handling
  > } finally {
  >     // TODO Finally Handling
  > }
  > ```

## 커뮤니케이션 채널

### 채널 유형

커뮤니케이션 채널은 MOHAJI PLATFORM 의 PMS, GitLab, Slack 을 사용합니다.

1. [PMS](https://pms.mohaji.kr) 는 정책 정의, 기능 확인 등 고객사/펜타브리드/이모션 타그룹과의 커뮤니케이션에 사용합니다.
   * 일감 작성에 대한 제한은 없으나 개발파트는 작성시 총괄PL(유주연그룹장), 서브PL(김인철책임, 김현주책임)과 사전 협의합니다.
   * 일감 변경시 Slack **#pms** 채널로 알림 메세지 전송됩니다.
2. [GitLab](https://git.mohaji.kr/mohaji-platform/backend/issues) 은 개발자간 커뮤니케이션에 사용합니다.
   * 각 저장소별로 이슈가 존재하기 때문에 서비스 내용에 맞도록 이슈 등록을 합니다.
   * 상태별 이슈를 확인하고 싶다면 Project > Issues > [Board](https://git.mohaji.kr/mohaji-platform/backend/boards) 에서 확인 가능합니다.
   * 모든 이슈를 확인하고 싶다면 GNB > [Issues](https://git.mohaji.kr/dashboard/issues) 에서 Assignee 등의 필터를 조절하여 확인 가능합니다.
   * 이슈 상태값은 Project > Issues > [Labels](https://git.mohaji.kr/mohaji-platform/backend/labels) 에서 관리 가능합니다.
3. [Slack](https://mohajiproject.slack.com) 은 고객사/J&C/펜타브리드/이모션에서 공통으로 사용하는 메신저 입니다.
    * Workspace 는 **mohajiproject** 입니다.
    * Display name 은 E_이름_구현파트(기획,개발,퍼블) 로 작성하며,
      H_홍길동은 고객사(하나투어), J_김철수는 J&C, P_김영희는 펜타브리드, E_김영미는 이모션으로 회사를 구분합니다.
    > ex) E_김영미_개발, E_김영미_퍼블, E_김영미_기획
    * **#general** 채널은 태화빌딩 사무실 열쇠 현황등을 공유합니다.
    > ex) 키 받았습니다. 키 맡겼습니다.
    * **#pms** 채널은 PMS > [설계](https://pms.mohaji.kr/projects/plan) 프로젝트의 일감 변경시 알림 메세지가 전송됩니다.
    * **#development** 채널은 PMS > 구현 > [개발](https://pms.mohaji.kr/projects/dev) 프로젝트의 일감 변경시 알림 메세지가 전송됩니다.
    * **#infra** 채널은 인프라와 관련된 현황등을 공유합니다.

### PMS 일감 사용 방법

1. 기능 정의, 검토, 요청 등의 업무를 상태값 "신규" 로 일감을 등록합니다.
  담당자를 알지 못할 경우 아래 메인 담당자로 지정하며, 메인 담당자는 실제 담당자로 변경하여 일감을 진행할 수 있도록 합니다.
    * 사용자 플랫폼 : 펜타브리드 고성령 리더
    * 판매자 플래폼 : 펜타브리드 강시내 리더
    * 제휴회원 플랫폼 : 펜타브리드 강시내 리더
    * 관리자 플랫폼 : 이모션 강병호 책임
    * FRONT-END PC, MOBILE : 이모션 윤영서 수석
    * FRONT-END APP : 이모션 김성용 수석
    * FRONT-END API : 이모션 유주연 수석
    * 총괄 : 이모션 심재연 PM, 펜타브리드 최희석 리더
2. 일감 담당자는 할당된 일감을 시작했다면 진척도, 상태값 "진행" 으로 변경합니다.
3. 일감 담당자는 할당된 일감을 완료했다면 진척도 100%, 상태값 "해결", 담당자는 일감 등록자로 되돌려 줍니다.
4. 일감 등록자는 "해결"된 일감을 확인하여 "완료"로 상태값을 변경하여 일감을 종료하거나, 재확인이 필요하면 "진행" 으로 상태값을 변경하여 일감 담당자에게 되돌려 줍니다.
    * 일감의 "완료" 상태는 일감 등록자가 진행된 업무를 파악후 처리하여 업무를 마무리합니다.

### GitLab 이슈 사용 방법

1. 기능검토 요청, 신규기능 구현, 오류수정 등의 업무를 이슈로 등록합니다.
   * 구두로 지시된 업무는 담당자가 이슈를 등록하여 1번 이하가 진행될 수 있도록 합니다.
   * 신규 이슈를 등록하면 Board 에서 backlog 로 구분됩니다.
1. 담당자, 기한등의 정보를 설정하며 상태값을 TODO(or 대기) 로 Label 을 지정하여 진행 상태를 확인합니다.
   * 이슈 등록자가 설정하지 않더라도 담당자는 이슈의 상태를 변경하여 2번 이하가 진행될 수 있도록 합니다.
1. 담당자는 할당된 이슈 작업을 시작했다면 상태값을 DOING(or 진행중) 로 Label 상태를 변경합니다.
1. 담당자는 할당된 이슈 작업을 완료했다면 상태값을 DONE(or 완료) 로 Label 상태를 변경합니다.
1. 이슈 등록자는 DONE(or 완료) 의 이슈를 확인하여 Label 상태값을 변경하거나 이슈를 종료하여 업무를 마무리합니다.