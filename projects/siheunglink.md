# 시흥링크 · 지역 정보 통합 웹서비스

[프로필로 돌아가기](../README.md)

시흥시 관광지·문화행사 정보와 주민 소통 기능을 제공하는 3인 팀 웹 프로젝트입니다. 시흥 관광지도와 문화행사 정보 기능의 백엔드를 담당했습니다.

## 해결하려던 사용자 문제

지역 관광지와 행사 정보가 여러 채널에 흩어져 있어, 사용자가 위치와 일정을 함께 살펴보기 어려웠습니다. 관광지도와 문화행사 목록·캘린더를 하나의 서비스에서 탐색할 수 있도록 연결했습니다.

## 내 역할과 사용 기술

- 관광지 데이터를 지도 기능에서 활용할 수 있도록 백엔드 연동
- 경기도 문화행사 API 요청과 응답 처리
- 문화행사 목록이 표시되지 않는 연동 문제 점검 및 수정

백엔드는 Java 17, Spring Boot 3.3, Spring Data JPA, MySQL, Gradle을 사용합니다. 외부 API 응답은 RestTemplate과 Jackson으로 처리합니다.

## 문제 해결 · 문화행사 목록이 표시되지 않음

### 문제 발견

행사 화면에 목록이 표시되지 않아 실제 데이터가 없는 상황과 API 연동 오류를 구분해야 했습니다. 외부 요청과 백엔드 응답을 단계별로 확인했습니다.

### 접근 방법과 이유

외부 API 요청, 원본 JSON, DB 저장용 변환을 각각 확인할 수 있도록 흐름을 살펴봤습니다. 어느 단계에서 데이터가 사라지는지 파악하기 위해 요청 URL과 응답 구조를 확인했습니다.

### 구현에서 확인할 수 있는 흐름

| 처리 경로 | 동작 |
|---|---|
| `GET /api/events` | 페이지 인자를 받아 외부 API의 원본 JSON 반환 |
| `POST /api/events/sync` | 관리자 권한으로 외부 행사 데이터를 변환·저장 |
| `GET /api/events/db` | DB에 저장된 행사를 서비스 응답 형식으로 조회 |

`CultureEventService`는 외부 응답의 `GGCULTUREVENTSTUS[1].row` 배열을 읽어 행사명, 기간, 장소, 홈페이지 등을 Event 데이터로 변환합니다. 원본 JSON 조회와 DB 조회를 각각 제공해 응답 흐름을 확인할 수 있습니다.

- [행사 API 컨트롤러](https://github.com/web-service-programming-project/backend/blob/main/src/main/java/com/example/shiheunglink/controller/EventController.java)
- [외부 API 호출·행사 데이터 변환](https://github.com/web-service-programming-project/backend/blob/main/src/main/java/com/example/shiheunglink/service/CultureEventService.java)

### 구현 결과

관광지도와 문화행사 목록을 서비스 화면에 연결했습니다. 사용자는 관광지 위치와 상세 정보를 확인하고, 문화행사 목록에서 일정과 장소를 살펴볼 수 있습니다.

현재 문서의 API 처리 설명은 팀 저장소의 공개 구현을 기준으로 작성했습니다.

## 관련 저장소와 실행 안내

- [백엔드 저장소 및 실행 방법](https://github.com/web-service-programming-project/backend)
- [프론트엔드 저장소](https://github.com/web-service-programming-project/frontend)
