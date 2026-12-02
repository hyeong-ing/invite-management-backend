# 🔒 Invite and Management 🔑

<br/>

<p align="center">

  <br/>
  이전 프로젝트에서 회원가입과 로그인을 구현했지만, 로그아웃이나 인증 상태 유지, 권한 처리까지 깊게 다루지 못했습니다. <br/>
  그리고 DB도 H2 위주로만 사용해서 실제 DB를 설계하고 관리하는 경험이 부족하다고 느꼈습니다.<br/>
  그래서 이번 프로젝트에서는 Keycloak을 활용한 인증, Spring Security 기반의 권한 처리,<br/>
  MySQL을 사용한 고객·관리자 데이터 관리까지 경험하기로 했습니다. <br/>
  <br/>

  <br/>

  <img width="800" height="450" alt="image" src="https://github.com/user-attachments/assets/25ed9b61-e432-438e-a6c4-a49c78ee17c9" />

</p>

<br/>
<br/>
<br/>

### 🔶 프로젝트 관련 링크

+ [Blog (프로젝트 기록)](https://post-this.tistory.com/category/%F0%9F%92%BB%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/%F0%9F%90%A0%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%20%ED%8E%98%EC%9D%B4%EC%A7%80%F0%9F%90%A0)
+ [YouTube (동작화면)](https://youtu.be/g4nXTk9zHbc)
+ [Figma (다이어그램)](https://www.figma.com/board/ymjJijKbxc8MZPF4UT8Ysn/Invite-and-Management?node-id=0-1&t=RE8pZSuCVea9F2X6-1)


<br/>
<br/>


### 🔶 프로젝트 구조

<br/>

<p align="center">

  <img width="1000" height="500" alt="스크린샷 2026-07-03 오후 8 56 27" src="https://github.com/user-attachments/assets/1c970f5a-b9bf-4415-97db-2189df8f5795" />

</p>

<br/><br/>

### 🔶 프로젝트 설명

+ 메인 화면
 
<img width="1512" height="987" alt="1  메인화면" src="https://github.com/user-attachments/assets/3b1e55c0-2989-4e7d-9a8c-1d129844eda0" />

가장 왼쪽 버튼은 초대코드 페이지로 향합니다. 가운데 버튼은 고객 관리 페이지로 향합니다. 오른쪽 버튼은 관리자 관리 페이지로 향합니다.

<br/>

+ 관리자 로그인 화면

<img width="1512" height="987" alt="2  관리자 로그인" src="https://github.com/user-attachments/assets/2efaa4fd-ec5a-4500-b5d8-7c728df3617a" />

Keycloak을 통해 로그인을 진행합니다.

<img width="1512" height="987" alt="3  최고관리자" src="https://github.com/user-attachments/assets/9cf30441-34e5-486a-8d21-c4707dd39ee4" />

관리자는 최고관리자와 일반관리자로 나뉩니다. 최고관리자는 모든 권한이 자동적으로 부여됩니다. <br/>
그래서 고객과 관리자를 자유롭게 관리할 수 있습니다. 하지만 일반관리자는 부여된 권한에 맞춰 고객을 관리할 수 있습니다.

<img width="1512" height="987" alt="4  관리자 추가" src="https://github.com/user-attachments/assets/ec68a3f5-a509-4f25-a1d3-e862ed1f8d41" />

admin12 일반 관리자를 추가합니다.

<br/>

+ 일반관리자 (모든 권한)

<img width="1512" height="987" alt="5  일반관리자" src="https://github.com/user-attachments/assets/940a9db6-3bb0-4404-b5b9-f3714f081451" />

현재 일반관리자는 모든 권한을 가지고 있습니다.

<img width="1512" height="987" alt="6  고객 추가" src="https://github.com/user-attachments/assets/a1a0bf76-1c4c-4f7c-9d47-1da5eaaa7227" />

그렇기에 고객을 추가할 수 있습니다.

<img width="1512" height="987" alt="검색" src="https://github.com/user-attachments/assets/7435024b-bebe-4182-bd5e-223077578b7d" />
<img width="1512" height="987" alt="검색결과" src="https://github.com/user-attachments/assets/72405ebc-e6ad-4cf5-942d-d64e71bfbc4b" />

또한 검색을 이용할 수 있습니다. Elasticsearch로 초성 검색을 구현했습니다.

<br/>

+ 일반관리자 권한 변경

<img width="1512" height="987" alt="8  권한 변경" src="https://github.com/user-attachments/assets/308e5379-3d60-4f89-8d35-5c875542067c" />

일반관리자의 권한이 변경되어 검색과 삭제만 가능합니다.

<img width="1512" height="987" alt="9  권한 없음" src="https://github.com/user-attachments/assets/7ceebe92-9b2f-4097-a9c6-6d7c42655850" />

권한이 없는 추가 버튼을 누르면 해당 알림이 뜹니다.

<br/><br/> 

### 🔶 기술 스택 & 라이브러리
+ 백엔드 : Java 17, Spring Boot 3.5.6
+ 프론트엔드 : JavaScript, React 19, Vite
+ 데이터베이스 : MySQL, Spring Data JPA
+ 검색 : Elasticsearch
+ 보안 : Spring Security, Keycloak
+ 실행 환경 : Docker
+ 라우팅 : React Router
+ 서버 상태 관리 : TanStack Query
+ 테이블 관리 : TanStack Table
+ 알림 UI : React Toastify, SweetAlert2
  
<br/><br/>

### 🔶 문제 해결

### [ 관리자 권한 다대다 관계 설계와 중복 저장 방지 ] <br/>

1) 문제 발생 <br/>
+ 한 명의 관리자가 여러 권한을 가질 수 있고 하나의 권한도 여러 관리자에게 부여될 수 있는 구조가 필요했습니다.
+ 관계형 DB에서는 다대다 관계를 직접 관리하기 어렵고 권한 추가, 삭제 흐름도 명확하게 보이지 않았습니다.
+ 또한 같은 관리자에게 같은 권한이 중복 저장될 수 있는 문제가 있었습니다.

<br/><br/>

2) 원인 파악 <br/>
+ Admin과 Permission은 다대다 관계이지만, @ManyToMany를 직접 사용하면 중간 테이블을 객체로 다루기 어렵습니다.
+ 권한 연결 자체를 명확히 관리하고, 추후 필드 확장 가능성도 고려해야 했습니다.

<br/><br/>

3) 문제 해결 <br/>
+ AdminPermission 중간 엔티티를 만들어 관리자와 권한의 연결을 직접 관리했습니다.
+ admin_id, permission_id 조합에 unique 제약을 두어 중복 저장을 방지했습니다.
+ orphanRemoval = true를 사용해 권한 목록에서 제거된 연결 데이터가 DB에서도 삭제되도록 처리했습니다.
  
```java
@Table(
    name = "admin_permission",
    uniqueConstraints = @UniqueConstraint(
        name = "uk_admin_permission",
        columnNames = {"admin_id", "permission_id"}
    )
)
public class AdminPermission {
    // ...
}
```

<br/><br/>

### [ MySQL과 Elasticsearch 검색 인덱스 불일치 문제 ] <br/>

1) 문제 발생 <br/>
+ 고객 원본 데이터는 MySQL에 저장하고, 검색 데이터는 Elasticsearch에 저장했습니다.
+ 기존에는 고객 등록·수정·삭제 시 Elasticsearch도 바로 갱신하도록 구현했습니다.
+ 불일치가 발생하면 수동 동기화 API를 통해 검색 데이터를 다시 맞추는 방식이었습니다.

<br/><br/>

2) 원인 파악 <br/>
+ MySQL과 Elasticsearch는 서로 다른 저장소이기 때문에 하나의 DB 트랜잭션으로 처리할 수 없습니다.
+ MySQL 변경이 성공한 뒤 Elasticsearch 반영에 실패하면 두 저장소의 데이터가 달라질 수 있습니다.
+ 수동 동기화만으로는 실패한 변경 작업을 자동으로 추적하거나 복구하기 어려웠습니다.

<br/><br/>

3) 문제 해결 <br/>
+ Transactional Outbox 패턴을 적용해 고객 데이터와 검색 변경 이벤트를 MySQL 트랜잭션에 함께 저장했습니다.
+ Scheduler가 Outbox의 PENDING 작업을 읽어 Elasticsearch에 반영하고 실패 시 재시도하도록 변경했습니다.
+ 주기적으로 MySQL과 검색 인덱스를 비교해 불일치 항목을 다시 등록하도록 했습니다.
+ 오래된 이벤트가 최신 변경을 덮어쓰지 않도록 Outbox ID를 Elasticsearch의 외부 버전으로 활용했습니다.
+ 고객 삭제는 삭제 표시 데이터인 Tombstone을 기록해 처리하도록 했습니다.
  
```java
Customer saved = customerRepository.save(customer);
searchSync.record(saved);
```

<br/><br/>

### [ MySQL과 Keycloak 관리자 계정 불일치 문제 ] <br/>

1) 문제 발생 <br/>
+ 관리자 정보는 MySQL에 저장하고 실제 로그인 계정은 Keycloak에 생성했습니다.
+ 기존에는 관리자 생성·수정·삭제 과정에서 Keycloak API를 직접 호출했습니다.
+ 이 과정에서 한쪽 작업만 성공하면 관리자 정보와 실제 로그인 계정이 달라질 수 있었습니다.

<br/><br/>

2) 원인 파악 <br/>
+ MySQL과 Keycloak은 하나의 트랜잭션으로 관리되지 않습니다.
+ Keycloak 계정 생성 후 DB 커밋이 실패하면 로그인 계정만 남을 수 있습니다.
+ 반대로 DB 변경 후 Keycloak 요청에 실패하면 변경 내용이 외부 계정에 반영되지 않을 수 있습니다.

<br/><br/>

3) 문제 해결 <br/>
+ 관리자 데이터와 Outbox 작업을 하나의 MySQL 트랜잭션에 저장하도록 변경했습니다.
+ Scheduler가 관리자 상태에 따라 Keycloak 계정을 생성·수정·삭제하도록 구성했습니다.
+ 계정 생성 시 고유한 accountRef를 Keycloak 사용자 속성에 기록해 재시도 과정에서 동일 계정인지 확인하도록 했습니다.
+ 계정 생성·삭제에 실패해도 작업 상태를 보존하고 다시 시도할 수 있도록 했습니다.
+ 관리자 계정의 상태가 ACTIVE가 아니면 기존 JWT가 있더라도 보호된 API에 접근할 수 없도록 했습니다.
  
```java
admin.setState(Admin.State.PENDING_CREATE);
Admin savedAdmin = adminRepository.save(admin);
accountSync.enqueue(savedAdmin);
```


<br/><br/><br/>

### 🔶 테스트 및 검증
Outbox 적용 이후에는 정상적인 데이터 반영뿐 아니라 외부 시스템 장애와 재시도 상황을 확인하는 테스트를 추가했습니다.

### [ 주요 검증 항목 ]

+ 고객 데이터와 Outbox 저장의 트랜잭션 롤백
+ Elasticsearch 장애 발생 후 자동 재시도 및 복구
+ 오래된 이벤트가 최신 고객 정보나 삭제 상태를 덮어쓰지 않는지 확인
+ 검색 인덱스의 누락·불일치 데이터 복구
+ Keycloak 계정 생성·삭제 도중 실패했을 때 재실행 처리
+ 관리자 계정 상태에 따른 JWT 인증 및 API 접근 제어

<br/>

### [ Test Stack ]

```JUnit 5``` ```Spring Boot Test```  ```Mockito``` ```MockMvc```

<br/><br/>


### 🔶 아쉬운 점 및 개선 방향

### [ Outbox 기반 검색 인덱스 반영 방식 ] <br/>

1) 현재 처리 방식 <br/>
+ 고객 데이터 변경과 Outbox 저장을 하나의 트랜잭션으로 처리합니다.
+ Scheduler가 대기 중인 작업을 Elasticsearch에 반영하고 실패한 작업은 재시도합니다.
+ 정합성 점검과 인덱스 재구축 기능도 별도로 구현했습니다.


<br/><br/>

2) 아쉬운 점 <br/>
+ MySQL 변경과 Elasticsearch 반영 사이에는 시간 차이가 발생할 수 있습니다.
+ 장시간 장애가 발생하면 Outbox에 미처리 작업이 쌓일 수 있습니다.
+ 처리 완료된 Outbox 이력도 계속 저장되므로 데이터 보관 및 정리 정책이 필요합니다.

<br/><br/>

3) 개선 방향 <br/>
+ 실제 운영 환경에서는 미처리 작업 수와 실패 상태를 지속적으로 확인할 수 있는 모니터링을 추가할 수 있습니다.
+ 완료된 Outbox 이벤트는 재처리 및 정합성 복구에 필요한 범위를 고려해 보관 정책을 정의할 수 있습니다.
+ 현재 프로젝트에서는 별도의 메시지 브로커나 CDC 없이 기존 MySQL과 Spring Boot만으로 복구 가능한 구조를 구현하는 데 집중했습니다.

<br/><br/>

----

### [ Keycloak 계정 연동 안정성 ] <br/>

1) 현재 처리 방식 <br/>
+ 관리자 정보와 Outbox 작업을 MySQL에 저장하고 Keycloak 연동은 별도 작업으로 처리합니다.
+ accountRef와 keycloakId를 활용해 계정 연결 관계를 확인합니다.
+ 관리자 상태를 기준으로 서비스 접근을 제어하고 실패한 동기화 작업을 다시 실행할 수 있도록 했습니다.

<br/><br/>

2) 아쉬운 점 <br/>
+ MySQL과 Keycloak은 서로 다른 시스템이므로 모든 작업이 즉시 동일한 상태가 되는 것은 아닙니다.
+ Keycloak 장애가 장기간 지속되거나 계정 연결 관계를 확인할 수 없으면 관리자 확인이 필요합니다.
+ 재시도로 해결하기 어려운 오류는 별도 복구 절차가 필요할 수 있습니다.

<br/><br/>

3) 개선 방향 <br/>
+ 실제 서비스라면 실패한 작업의 원인과 계정 상태를 확인할 수 있는 관리자용 모니터링 화면을 추가할 수 있습니다.
+ 계정 연결 오류나 장기 장애에 대한 운영 절차를 문서화하고 수동 복구 과정을 더 명확하게 만들 수 있습니다.
+ 현재는 개인 프로젝트 규모를 고려해 관리자 상태 관리와 재시도 기능을 중심으로 구현했습니다.

<br/><br/>

----

### [ 운영 환경을 고려한 설정 및 테스트 보강 ] <br/>

1) 현재 처리 방식 <br/>
+ 로컬 환경에서 MySQL, Elasticsearch, Keycloak을 실행하며 전체 기능을 확인했습니다.
+ 설정값을 별도로 관리할 수 있도록 application.example.properties를 제공하고 있습니다.
+ Outbox의 재시도와 정합성 복구, 외부 시스템 연동을 검증하기 위한 테스트 코드를 작성했습니다.

<br/><br/>

2) 아쉬운 점 <br/>
+ 실제 운영 환경에서는 외부 시스템의 장애뿐 아니라 서버 재시작, 장기간 작업 누적, 동시 요청 증가 등의 상황도 고려해야 합니다.
+ 로컬 테스트만으로 실제 운영 환경의 모든 장애 상황을 검증하기는 어렵습니다.

<br/><br/>

3) 개선 방향 <br/>
+ 실제 서비스라면 DB 비밀번호, Keycloak 관리자 계정, Elasticsearch 접속 정보 같은 설정값을 환경 변수나 별도 Secret 관리 방식으로 분리하는 것이 좋습니다.
+ 실패 작업 수, 처리 지연 시간 등을 확인하는 모니터링과 알림을 추가할 수 있습니다.
+ 다양한 장애 상황을 반복 검증할 수 있도록 외부 시스템 통합 테스트와 운영 환경 검증을 보강할 수 있습니다.

<br/><br/>

### 🔶 실행 방법

+ Java 17 환경에서 MySQL, Elasticsearch, Keycloak을 준비합니다. Elasticsearch에는 한글 검색에 사용하는 Nori 분석기가 필요합니다.
+ 각 서비스의 접속 정보와 Keycloak 연동 설정을 맞춘 뒤 `./gradlew bootRun`을 실행합니다.
+ 화면을 확인하려면 프론트엔드도 함께 실행해야 합니다.
