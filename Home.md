Welcome to the Threads-SNS wiki!

### [01. Threads](https://github.com/IMWoo94/Threads-SNS/wiki/Threads)

### [02. 인스타그램의 대규모 트래픽 노하우](https://github.com/IMWoo94/Threads-SNS/wiki/Instagram-%EC%9D%B4-%EC%88%98%EC%96%B5%EB%AA%85%EC%9D%98-%EC%9C%A0%EC%A0%80%EB%A5%BC-%EA%B0%90%EB%8B%B9%ED%95%9C-%EB%B0%A9%EB%B2%95)

# 03. Threads Architecture

## 모놀리식 아키텍처
> 프로젝트를 시작함에 있어서 모놀리식 기반으로 하나의 Repo 에서 관리 및 빌드 배포가 가능하도록 구성
***

### 1차 아키텍처
![Threads_Architecture_v1](https://github.com/user-attachments/assets/03d750fe-665d-42f6-8f97-372311bfa69a)

> 로컬 환경에서 애플리케이션 메모리를 활용한 단순 CRUD 구현. ( 실제 운영에서 절대 활용 불가 )
***

### 2차 아키텍처
![Threads_Architecture_v2](https://github.com/user-attachments/assets/39f76d65-b557-4627-b640-b285d58810d2)

> 1차 아키텍처에서 부족한 부분을 보완하여 처리
- [x] 영구적인 데이터 보관 불가
> 메모리를 사용한 데이터 저장을 RDBMS 를 활용하여 영구 저장
<br> PostgreSQL 을 사용하며 Application 과 DB 의 연결을 위해 Spring Data JPA 를 활용하여 연결

***

### 3차 아키텍처
![Threads_Architecture_v3](https://github.com/user-attachments/assets/e35bef2e-a9cc-4a1a-a93c-050e3f4ca172)

> 일반적인 Web 환경에서 보안 이슈를 강화 ( CORS, CSRF 등 )
- [x] XSS, CSRF 보안 취약
> Spring Security 를 도입
<br> 다만, CSRF 의 경우 Stateless 한 환경의 API 구성으로 인해 비활성화
<br> 이를 보안하기 위해서 사용자에 대한 인증 및 허가 작업을 JWT 기반으로 활용