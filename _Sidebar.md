# 실용적인 테스트 가이드🛠️

### 🌟 주요 주제
- [더 나은 테스트를 작성하기 위한 구체적 조언](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-%EB%8D%94-%EB%82%98%EC%9D%80-%ED%85%8C%EC%8A%A4%ED%8A%B8%EB%A5%BC-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%9C-%EA%B5%AC%EC%B2%B4%EC%A0%81-%EC%A1%B0%EC%96%B8)
  - 테스트에서만 필요한 메서드가 생겼는데 프로덕션 코드에서는 필요 없다면?
  - private 메서드의 테스트는 어떻게 하나요?
  - 테스트 수행도 비용이다. 환경 통합하기
  - DynamicTest
  - ParameterizedTest
  - Test Fixture 클렌징
  - 한 눈에 들어오는 Test Fixture 구성하기
  - given 절에서 deductQuantity(1)과 같은 API 사용은 지양하는 것이 좋다
- [📌 Classicist VS. Mockist](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-classicist-vs-mockist)
- [📌 BDDMockito](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-bddmockito)
- [📌 @mock, @SPY, @Injectmocks](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-mock-spy-injectmocks)
- [📌 Test Double](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-test-double)
- [📌 Mock을 마주하는 자세](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-mock%EC%9D%84-%EB%A7%88%EC%A3%BC%ED%95%98%EB%8A%94-%EC%9E%90%EC%84%B8)
- [📌 Spring & JPA 기반 테스트 마무리 - [키워드 정리]](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-spring--jpa-%EA%B8%B0%EB%B0%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%A7%88%EB%AC%B4%EB%A6%AC---%ED%82%A4%EC%9B%8C%EB%93%9C-%EC%A0%95%EB%A6%AC)
- [📌 Spring & JPA 기반 테스트 (5)](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-spring--jpa-%EA%B8%B0%EB%B0%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-5)
- [📌 Spring & JPA 기반 테스트 (4)](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-spring--jpa-%EA%B8%B0%EB%B0%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-4)
- [📌 Spring & JPA 기반 테스트 (3)](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-spring--jpa-%EA%B8%B0%EB%B0%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-3)
- [📌 Spring & JPA 기반 테스트 (2)](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-spring--jpa-%EA%B8%B0%EB%B0%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-2)
- [📌 Spring & JPA 기반 테스트](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-spring--jpa-%EA%B8%B0%EB%B0%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)
- [📌 테스트는 문서다](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-%ED%85%8C%EC%8A%A4%ED%8A%B8%EB%8A%94-%EB%AC%B8%EC%84%9C%EB%8B%A4)
- [📌 TDD 맛보기](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-tdd-%EB%A7%9B%EB%B3%B4%EA%B8%B0)
- [📌 테스트 하기 어려운 영역을 분리하기](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%95%98%EA%B8%B0-%EC%96%B4%EB%A0%A4%EC%9A%B4-%EC%98%81%EC%97%AD%EC%9D%84-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0)
- [📌 테스트 케이스 세분화하기](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BC%80%EC%9D%B4%EC%8A%A4-%EC%84%B8%EB%B6%84%ED%99%94%ED%95%98%EA%B8%B0)
- [📌 단위 테스트 진행완료](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-%EB%8B%A8%EC%9C%84-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A7%84%ED%96%89%EC%99%84%EB%A3%8C)
- [📌 Practical Testing: 실용적인 테스트 가이드](https://github.com/mingeonho1/practical-testing/wiki/%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C-%F0%9F%9B%A0%EF%B8%8F#-practical-testing-%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B0%80%EC%9D%B4%EB%93%9C)