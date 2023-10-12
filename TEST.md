[Spring & JPA 기반 테스트 마무리 - [키워드 정리]](https://github.com/mingeonho1/practical-testing#spring--jpa-%EA%B8%B0%EB%B0%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%A7%88%EB%AC%B4%EB%A6%AC---%ED%82%A4%EC%9B%8C%EB%93%9C-%EC%A0%95%EB%A6%AC)
🏴 Layered Architecture

레이어드 아키텍처는 소프트웨어 디자인에서 널리 사용되는 아키텍처 패턴
이 아키텍처의 주요 단점은 도메인 객체와 데이터베이스가 강결합 되어있는 것.
특히 JPA와 강하게 결합.
🚩 Hexagonal Architecture

헥사고날 아키텍처는 레이어드 아키텍처의 단점을 해결하기 위해 대두.
이 아키텍처는 어플리케이션을 내부와 외부로 구분하여, 내부 도메인 로직을 외부의 변경으로부터 보호.
🏴 단위 테스트 vs 통합 테스트

단위 테스트(Unit Test): 개별 컴포넌트나 함수의 기능을 테스트.
통합 테스트(Integration Test): 여러 컴포넌트가 함께 작동하는지 검증.
🏴 IoC, DI, AOP

IoC(Inversion of Control): 제어의 역전으로, 객체의 생명주기를 개발자가 아닌 프레임워크가 관리.
DI(Dependency Injection): 의존성 주입으로, 객체간의 의존성을 외부에서 주입받아 결합도를 낮춤.
AOP(Aspect-Oriented Programming): 관점 지향 프로그래밍으로, 횡단 관심사를 모듈화.
🏴 ORM, 패러다임의 불일치, Hibernate

ORM(Object-Relational Mapping): 객체와 관계형 데이터베이스의 데이터를 매핑.
패러다임의 불일치: 객체 지향 프로그래밍과 관계형 데이터베이스의 구조적 차이.
Hibernate: 자바 기반의 ORM 프레임워크.
🏴 Spring Data JPA

Spring Data JPA는 스프링에서 제공하는 JPA를 추상화한 Repository 인터페이스를 제공.
🚩 QueryDSL

QueryDSL은 타입 체크와 동적 쿼리를 지원하는 프레임워크.
🏴 Spring Test Annotations

@SpringBootTest: 스프링 부트 어플리케이션의 통합 테스트를 위한 어노테이션.
@DataJpaTest: JPA 컴포넌트를 대상으로 한 테스트를 위한 어노테이션.
@WebMvcTest: MVC 컴포넌트를 대상으로 한 테스트를 위한 어노테이션.
🏴 Transaction Management

@Transactional(readOnly = true): 읽기 전용 트랜잭션을 설정.
🚩 Locking Strategies

Optimistic Lock: 충돌이 발생할 가능성이 낮을 때 사용.
Pessimistic Lock: 데이터를 안전하게 보호하기 위해 사용.
🚩 CQRS

Command Query Responsibility Segregation은 시스템의 읽기와 쓰기를 분리하는 패턴.
🏴 Exception Handling in Spring

@RestControllerAdvice: 전역 예외 처리를 위한 어노테이션.
@ExceptionHandler: 특정 예외를 처리하는 메서드를 지정.
🏴 Spring Bean Validation

@NotNull, @NotEmpty, @NotBlank 등: 스프링에서 제공하는 다양한 검증 어노테이션.
🏴 ObjectMapper

ObjectMapper는 JSON과 Java 객체 간의 변환을 담당.
🏴 Mocking in Testing

Mock: 객체의 행동을 모방.
Mockito: Java에서 사용하는 모킹 프레임워크.
@MockBean: 스프링 컨텍스트에서 모킹된 빈을 등록.