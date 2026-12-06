<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Hi, I'm Taegeon — Backend Developer" />
</p>

<p align="center">
  <b>서비스의 기능부터 데이터 흐름과 배포까지 연결하는 백엔드 개발자 김태건입니다.</b><br><br>
  실제 서비스 운영 · 실시간 채팅 · 채용 데이터 수집과 API 연계 경험을 쌓았습니다.
</p>

<p align="center"><img alt="Java" src="https://img.shields.io/badge/Java-B07219?style=flat-square" height="25" /> <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" height="25" /> <img alt="JPA" src="https://img.shields.io/badge/JPA-596A88?style=flat-square" height="25" /> <img alt="AWS" src="https://img.shields.io/badge/AWS-FF9900?style=flat-square" height="25" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white" height="25" /></p>
<p align="center"><a href="https://idyidy.tistory.com/"><img alt="Tech Blog" src="https://img.shields.io/badge/Tech%20Blog-6D5ACF?style=flat-square&amp;logo=tistory&amp;logoColor=white" height="25" /></a> &nbsp; <a href="mailto:kimtgun7193@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-278F88?style=flat-square&amp;logo=gmail&amp;logoColor=white" height="25" /></a></p>

<br>

## 🚀 Selected Projects

조직에 흩어져 있는 대표 프로젝트입니다. **카드를 누르면 저장소로, PR을 누르면 제가 작성한 코드로 이동합니다.**

| Project | My contribution & Links |
| :---: | :--- |
| [<img src="./assets/festino.svg" width="210" alt="Festino · 실제 서비스와 클라우드 배포" />](https://github.com/DEV-TINO/Festino) | **축제 정보·주문·예약 서비스**<br>백엔드 팀원 · v2 인프라 구축·배포 전담<br>API·DB 설계 / AWS·Docker / 운영 데이터 대응<br><br>[Main BE](https://github.com/DEV-TINO/Festino-Main-BE) · [Admin BE](https://github.com/DEV-TINO/Festino-Admin-BE)<br>↳ [공지 조회 PR](https://github.com/DEV-TINO/Festino-Main-BE/pull/22) · [테이블 저장 개선 PR](https://github.com/DEV-TINO/Festino-Admin-BE/pull/152) |
| [<img src="./assets/dorm-market.svg" width="210" alt="기숙사 중고거래 · 실시간 채팅과 협업" />](https://github.com/tuk-groupbuy/Groupbuy-BE) | **기숙사 학생 대상 중고거래 앱**<br>팀장 · 백엔드 개발<br>WebSocket/STOMP 채팅 / 알림 / 이미지 업로드<br><br>[Backend](https://github.com/tuk-groupbuy/Groupbuy-BE) · [Frontend](https://github.com/tuk-groupbuy/Groupbuy-FE)<br>↳ [채팅 구현 PR](https://github.com/tuk-groupbuy/Groupbuy-BE/pull/9) · [조회 API PR](https://github.com/tuk-groupbuy/Groupbuy-BE/pull/12) |
| [<img src="./assets/job-match.svg" width="210" alt="취업 공고 매칭 · 데이터 파이프라인과 AI 연계" />](https://github.com/tuk-joljak/BE) | **이력서 기반 취업 공고 매칭 · 졸업작품**<br>백엔드 개발 · 팀장 역할 승계<br>채용 데이터 수집·적재 / 기술 비교 / AI 피드백<br><br>[Backend](https://github.com/tuk-joljak/BE) · [Crawler](https://github.com/tuk-joljak/BE/tree/main/crawler) · [Frontend](https://github.com/tuk-joljak/FE)<br>↳ Python → Spring Boot API → DB |

<details>
<summary><b>🔎 프로젝트별 담당 기능과 기여 PR 자세히 보기</b></summary>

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

</details>

<br>

## 🛠 Tech Stack

프로젝트에서 직접 사용한 기술입니다.

<b>Backend</b><br>
<img alt="Java" src="https://img.shields.io/badge/Java-B07219?style=flat-square" height="25" /> <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" height="25" /> <img alt="Spring Data JPA" src="https://img.shields.io/badge/Spring%20Data%20JPA-596A88?style=flat-square" height="25" /><br><br>
<b>Database</b><br>
<img alt="MariaDB" src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&amp;logo=mariadb&amp;logoColor=white" height="25" /> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" height="25" /><br><br>
<b>Communication</b><br>
<img alt="REST API" src="https://img.shields.io/badge/REST%20API-6554A4?style=flat-square" height="25" /> <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-278F88?style=flat-square" height="25" /> <img alt="STOMP" src="https://img.shields.io/badge/STOMP-328E79?style=flat-square" height="25" /><br><br>
<b>Infrastructure</b><br>
<img alt="AWS EC2" src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square" height="25" /> <img alt="ALB" src="https://img.shields.io/badge/ALB-8C4FFF?style=flat-square" height="25" /> <img alt="Route 53" src="https://img.shields.io/badge/Route%2053-8C4FFF?style=flat-square" height="25" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&amp;logo=docker&amp;logoColor=white" height="25" /><br><br>
<b>Data & AI</b><br>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" height="25" /> <img alt="Selenium" src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&amp;logo=selenium&amp;logoColor=white" height="25" /> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white" height="25" /> <img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&amp;logo=langchain&amp;logoColor=white" height="25" /><br><br>

<details>
<summary><b>🌱 추가 경험 · AI 검색과 API</b></summary>

AWS 공식 기술 문서 기반 서비스 탐색·추천 프로젝트 **Cloud Compass**를 수행했습니다.
Python/FastAPI와 LangChain·LangGraph·ChromaDB를 사용해 RAG 검색과 AI API 개발을 경험했습니다.
소스는 SSAFY 전용 GitLab에서 관리합니다.

</details>

<br>

## 👋 A Little About Me

- 🎓 한국공학대학교 컴퓨터공학부 소프트웨어전공 졸업 · 2026.02
- ☁️ API 구현부터 데이터 저장, 클라우드 배포와 운영까지 이어지는 흐름에 관심이 있습니다.
- 📝 [기술 블로그](https://idyidy.tistory.com/)에 프로젝트 경험과 학습 내용을 기록합니다.
- 📬 **Contact** · [kimtgun7193@gmail.com](mailto:kimtgun7193@gmail.com)

<img src="./assets/footer.svg" width="100%" alt="Thanks for visiting. Let's build something useful." />
