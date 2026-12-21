---
date: 2026-05-12
---
- url마다 서블릿이 하나씩 매핑되었음, 이렇게하면 기능이 늘어나면 공통 처리 코드가 많아짐
- 프론트 컨트롤러 패턴은 모든 요청을 하나의 컨트롤러가 먼저 받고, 실제 작업을 할 핸들러로 위임

로직 반복, 요청 흐름 분산되어있었음... 
그래서 목적

- 요청 진입점 하나로 통일하고, 공통 관심사를 중앙에서 처리
- 비즈니스 로직을 컨트롤러에 위임
- 디자인 패턴 중 전략 패턴 방식! 

내부 동작 원리
- 클라이언트 요청이 프론트 컨트롤러로
- 프론트 컨트롤러가, URL에 맞는 컨트롤러 탐색
- 컨트롤러 실행 결과를 받아서 뷰 선택, 응답 생성
- 즉 dispatcher Servlet이 프론트 컨트롤러

```
① HTTP 요청이 들어옴
      │
      ▼
② DispatcherServlet (= 프론트 컨트롤러)
      │
      │  "이 URL 담당하는 컨트롤러가 누구야?"
      ▼
③ HandlerMapping
      └── "/my-page" → MemberController.myPage() 반환
      │
      │  "이 컨트롤러 실행할 수 있는 어댑터가 뭐야?"
      ▼
④ HandlerAdapter 선택
      └── RequestMappingHandlerAdapter 선택됨
      │
      │  "파라미터 준비하고 메서드 실행해줘"
      ▼
⑤ handle() 내부
      ├── ArgumentResolver로 파라미터 준비
      │       └── @LoginUser → User 객체 주입
      │
      └── myPage(user) 실행
              └── "members/list" 반환 (뷰 이름)
      │
      │  "뷰 이름을 실제 파일 경로로 바꿔줘"
      ▼
⑥ ViewResolver
      └── "members/list" → /templates/members/list.html
      │
      ▼
⑦ HTML 응답 반환
```