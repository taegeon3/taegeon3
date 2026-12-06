<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Taegeon Kim — Backend Developer · Java, Spring Boot, Data and Infrastructure" />
</p>

# 김태건 · Backend Developer

**서비스의 기능부터 데이터 흐름과 배포까지 연결하는 백엔드 개발자입니다.**

Java와 Spring Boot로 API와 DB를 설계·구현하고, AWS와 Docker 환경에 서비스를 배포한 경험이 있습니다.
실제 축제 서비스 운영, 실시간 채팅, 채용 데이터 수집·적재 프로젝트를 수행했습니다.

[기술 블로그](https://idyidy.tistory.com/) · [이메일](mailto:kimtgun7193@gmail.com)

## 대표 프로젝트

조직에 있는 팀 프로젝트를 모았습니다. **프로젝트 이름을 누르면 코드로, 기여 PR을 누르면 제가 작성한 변경 내용으로 이동합니다.**

| 프로젝트 | 서비스와 담당 역할 | 코드 |
| :--- | :--- | :--- |
| **[Festino](https://github.com/DEV-TINO/Festino)**<br>축제 정보·주문·예약 | 백엔드 팀원 · 사용자 메인 기능/API·DB 설계<br>v2 AWS 인프라 구축·배포 전담 | [Main BE](https://github.com/DEV-TINO/Festino-Main-BE)<br>[Admin BE](https://github.com/DEV-TINO/Festino-Admin-BE) |
| **[기숙사 중고거래](https://github.com/tuk-groupbuy/Groupbuy-BE)**<br>학생 대상 거래 앱 | 팀장 · 백엔드 개발<br>1:1 채팅·알림·이미지 업로드, 협업·QA | [Backend](https://github.com/tuk-groupbuy/Groupbuy-BE)<br>[Frontend](https://github.com/tuk-groupbuy/Groupbuy-FE) |
| **[취업 공고 매칭](https://github.com/tuk-joljak/BE)**<br>졸업작품 | 백엔드 개발 · 팀장 역할 승계<br>채용 데이터 수집·적재, 이력서·공고 비교, AI 피드백 연계 | [Backend](https://github.com/tuk-joljak/BE)<br>[Crawler](https://github.com/tuk-joljak/BE/tree/main/crawler) · [Frontend](https://github.com/tuk-joljak/FE) |

### 01. Festino — 실제 서비스 개발과 운영

학교 축제 정보와 주문·예약을 제공한 팀 프로젝트입니다.

- **기능 개발:** 공지·공연 정보 등 사용자 메인 기능과 REST API·DB 설계, 관리자 기능 개발에 참여했습니다.
- **배포:** v2에서 Main/Admin의 FE·BE를 EC2 4대로 분리하고, ALB·Route 53·ACM과 Docker 기반 배포 환경을 구성했습니다.
- **운영 대응:** 주문·테이블 관련 비정상 데이터를 정리하고 DB 정합성을 점검했습니다.
- **기술:** Java · Spring Boot · JPA · MariaDB · AWS · Docker

**내 기여 보기 →** [공지 조회 #22](https://github.com/DEV-TINO/Festino-Main-BE/pull/22) · [테이블 저장 방식 개선 #152](https://github.com/DEV-TINO/Festino-Admin-BE/pull/152) · [운영 회고](https://idyidy.tistory.com/entry/Festino-2%EB%B2%88%EC%A7%B8-%ED%9A%8C%EA%B3%A0%EB%A1%9D)

### 02. 기숙사 중고거래 — 실시간 채팅과 협업

기숙사 거주 학생을 위한 앱의 MVP를 구현하고 시연·제출했습니다.

- **실시간 통신:** WebSocket/STOMP 기반 1:1 채팅과 메시지 저장·조회 API를 구현했습니다.
- **서비스 기능:** 참여 요청 알림과 서버 로컬 이미지 파일 업로드를 구현했습니다.
- **팀 진행:** 7명 팀의 팀장으로 요구사항·일정·업무 분배, 개발 컨벤션·PR 리뷰, 시연용 데이터와 QA를 조율했습니다.
- **기술:** Java · Spring Boot · JPA · WebSocket · STOMP

**내 기여 보기 →** [채팅 API #9](https://github.com/tuk-groupbuy/Groupbuy-BE/pull/9) · [채팅 조회 #12](https://github.com/tuk-groupbuy/Groupbuy-BE/pull/12) · [채팅 수정 #14](https://github.com/tuk-groupbuy/Groupbuy-BE/pull/14)

### 03. 취업 공고 매칭 — 데이터 수집부터 API 연계까지

이력서와 채용 공고를 비교해 추천과 기술 피드백을 제공하는 졸업작품입니다.

- **데이터 흐름:** Python/Selenium 크롤러 → Spring Boot API → DB 적재 파이프라인을 구성했습니다.
- **매칭·AI 연계:** 공통·부족 기술을 비교하는 로직과 OpenAI API 기반 추천·피드백 JSON 응답 구조를 설계했습니다.
- **협업:** 프로젝트 도중 팀장 역할을 승계해 일정과 우선순위를 조율하고 시연·제출까지 진행했습니다.
- **기술:** Java · Spring Boot · MySQL · Python · Selenium · OpenAI API

**코드 보기 →** [백엔드](https://github.com/tuk-joljak/BE) · [크롤링 코드와 실행 방법](https://github.com/tuk-joljak/BE/tree/main/crawler)

## 사용 기술

| 영역 | 프로젝트에서 사용한 기술 |
| :--- | :--- |
| Backend | Java · Spring Boot · Spring Data JPA |
| Database | MariaDB · MySQL |
| Communication | REST API · WebSocket · STOMP |
| Infrastructure | AWS EC2 · ALB · Route 53 · ACM · Docker |
| Data & AI API | Python · Selenium · FastAPI · LangChain · LangGraph · ChromaDB |

<details>
<summary><b>추가 경험 · Cloud Compass</b></summary>

AWS 공식 기술 문서를 바탕으로 서비스를 탐색·추천하는 AI 프로젝트를 수행했습니다.
Python/FastAPI와 LangChain·LangGraph·ChromaDB를 사용해 RAG 검색과 AI API 개발을 경험했습니다.
소스는 SSAFY 전용 GitLab에서 관리하여 공개 GitHub 링크는 제공하지 않습니다.

</details>

## About

한국공학대학교 컴퓨터공학부 소프트웨어전공 졸업 · 2026.02  
API 구현과 함께 데이터가 저장되고 서비스로 전달되는 흐름을 이해하며, 실제 운영에서 발생하는 문제를 설명할 수 있는 개발자로 성장하고 있습니다.
