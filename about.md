---
layout: page
title: About
permalink: /about/
lang: ko
page_id: about
---
# 김효진

[GitHub](https://github.com/{{ site.github_username }}) · [LinkedIn](https://www.linkedin.com/in/rumankim) · [Email](mailto:{{ site.email }})

### Senior Unity / C# Engineer · Game Systems, Tools & Pipelines

<dl class="about-highlights">
  <div class="case-study__metric">
    <dt>라이브 모바일 게임</dt>
    <dd>10년+</dd>
  </div>
  <div class="case-study__metric">
    <dt>참여한 라이브 타이틀</dt>
    <dd>9종</dd>
  </div>
  <div class="case-study__metric">
    <dt>빌드·배포 시간 단축</dt>
    <dd>50%+</dd>
  </div>
  <div class="case-study__metric">
    <dt>팀 리딩</dt>
    <dd>엔지니어 4~7명</dd>
  </div>
</dl>

10년 이상 라이브 모바일 게임을 만들고 운영해 온 Unity/C# 엔지니어입니다. 까다로운 라이브 문제를 해결하고, 그 해결책을 다른 프로젝트와 팀이 재사용하는 시스템으로 만드는 일을 합니다. 현재는 인디 게임 스튜디오인 Studio Mangru를 운영하고 있습니다.

Unity3D 클라이언트 개발을 중심으로, Node.js/ASP.NET core를 활용한 백 엔드, AWS/Terraform 기반의 인프라 구축(IaC), Jenkins/Github Actions를 이용한 CI/CD 파이프라인 자동화까지 프로젝트의 전체 생명주기를 책임진 경험이 있습니다.

10명 미만의 스타트업이 100명 이상의 글로벌 기업으로 성장하는 과정에서 기술 리더십과 팀 매니지먼트 역량을 길렀으며, 데이터 기반의 문제 해결과 개발 생산성 최적화에 강점을 가지고 있습니다.

---

### Core Competencies

- **Game Client:** Unity3D (C#), Clean Architecture, VContainer, R3, UniTask, Addressables, asmdef 모듈화, NUnit
- **Performance:** Unity Profiler, Memory Profiler, Frame Debugger, 드로우콜·GC 최적화, UGUI Canvas 최적화, 커스텀 HLSL
- **Platform:** iOS (Objective-C), Android (Java), WebGL, 서드파티 SDK 연동
- **Backend:** TypeScript/Node.js, ASP.NET Core
- **Infrastructure & DevOps:** AWS, K8s, Terraform, Jenkins, Github Actions, Fastlane
- **Data & Telemetry:** Firebase Analytics, 퍼블리셔 애널리틱스(클라이언트·서버), 크래시 수집, Splunk, Google Analytics, BigQuery, Google Data Studio

### Professional Experiences

**Studio Mangru**, Nov 2025 - Present, 대표 (인디 게임 스튜디오)

- **프로젝트: [망루 솔리테어](/portfolio/solitaire/) (Google Play, itch.io)**
    - Unity에 의존하지 않는 C# 엔진 위에 5종의 게임 모드를 구현. 시드로 같은 판을 재현.
    - 5종 중 4종은 솔버가 풀 수 있다고 증명한 판을 골라 쓰고, 탐색 한도 안에 증명하지 못하면 마지막 후보로 진행.
    - 1,200개 이상의 테스트와 배포를 GitHub Actions CI/CD로 자동화.
    - Addressables와 Cloudflare R2로 스토어 업데이트 없이 카드 스킨을 원격 배포.
- **프로젝트: [찹! 찐득이](/portfolio/chap-sticky/) (itch.io)**
    - 엔진 없이 JavaScript로 만든 물리 미니게임. 고정 시간 간격 물리 계산과 충돌 보간 적용.
    - 같은 입력이면 주사율이나 프레임 지연과 관계없이 같은 곳에 착지함을 22가지 프레임 스케줄, 5,280개 케이스로 검증.

**SZ Code Lab (구 StudioZoo, 2023년 사명 변경)**, Jun 2020 - Aug 2025

_**Lead Programmer**_, Jun 2023 - Aug 2025

- **게임 클라이언트/서버 총괄:** Unity3D 클라이언트 및 TypeScript/Node.js 백엔드 API 서버 개발을 리드하고, 코드 리뷰와 1:1로 팀원을 멘토링.
- **DevOps 환경 구축 및 자동화:**
    - Terraform과 Helm을 활용하여 AWS EKS 환경의 인프라를 코드로 관리(IaC)하고, 배포 프로세스를 표준화.
    - Github Actions, Fastlane, Firebase App Distribution으로 CI/CD를 구축해 빌드부터 배포까지 걸리는 시간을 50% 이상 단축하고, Jenkins로 모바일 빌드를 자동화 ([빌드 자동화 사례](/portfolio/build-pipeline-automation/)).
- **라이브 계측:** 라이브 타이틀 2종의 클라이언트와 서버에 퍼블리셔 애널리틱스를 구현하고, 라이브 클라이언트에 크래시 수집을 추가.
- **사내 운영 툴 개발:** 운영팀이 엔지니어 도움 없이 게임 설정을 관리하는 React 기반 어드민 툴을 개발.
- **프로젝트: Golden Mango Casino(Jul 2024, 다운로드 10만+)**
    - 게임 클라이언트 및 서버 전체 개발을 주도.
    - k8s 기반의 고가용성 서버 아키텍쳐 적용, Splunk로 서비스 텔레메트리 수집.

_**Co-Founder & Lead Client Programmer**_, Jun 2020 - Jun 2023

- **초기 개발 환경 설계:** 공동 창업자로서 클라이언트 개발, 배포, 인프라를 포함한 전체 개발 환경 설계 및 구축.
- **개발팀 리딩:** 엔지니어 4~7명을 이끌며 Jenkins 빌드 서버, Git 워크플로우, 코드 컨벤션을 정립.
- **프로젝트: City of Holdem (Apr 2023, 프로토타입명 HeadsUp Poker)** · [서버 아키텍처 사례](/portfolio/server-architecture/)
    - 게임 클라이언트 및 서버 전체 개발을 주도. Unity 클라이언트는 asmdef, DI, MVP로 모듈화.
    - Photon Engine Realtime으로 실시간 멀티플레이를 프로토타이핑한 뒤, 클라이언트와 C# 콘텐츠 로직을 공유하는 서버 권위 방식의 ASP.NET 백엔드로 재구축해 Azure Container Apps로 프로덕션 배포.
- **프로젝트: Slot & Dragons (Apr 2021)** · [UGUI 최적화 사례](/portfolio/ugui-rendering-optimization/)
    - 게임 클라이언트 전체 개발을 주도.
    - 커스텀 HLSL과 UGUI Canvas 최적화로 iPhone 5s에서 드로우콜 100 미만, 안정적인 60 FPS를 유지.
    - Firebase Analytics 이벤트를 설계하고, Google Analytics와 BigQuery를 연동한 데이터 파이프라인을 구축.
    - 주요 비즈니스 지표(KPI)를 시각화하고 데이터 기반 의사결정을 지원.

**Bagelcode,** May 2017 - May 2020, Lead Client Programmer (Senior → Lead)

- **개발팀 리딩:** 클라이언트 팀장 및 개발 팀장으로서 파트 매니징 및 런던·텔아비브 오피스와의 기술 협업 주도.
- **렌더링 최적화:** UGUI Canvas 구조를 리팩토링해 여러 라이브 타이틀의 렌더링 병목을 해결.
- **아티스트용 UI 파이프라인:** 아티스트가 성능을 해치지 않으면서 직접 UI를 고쳐 나갈 수 있는 제작 파이프라인을 구축.
- **빌드 파이프라인 고도화:** Jenkins를 활용하여 단일 소스 코드로 여러 앱을 빌드하고 배포하는 '원소스 멀티 프로덕트' 파이프라인을 구축, 신규 앱을 빠르게 멀티 런칭.
- **프로젝트: Jackpotjoy Slots (Aug 2019) / Starspins Slots (May 2019)**
    - 다양한 퍼블리셔의 Native SDK(결제, 광고 등)를 연동하고 자체 플러그인을 개발하여 안정적인 라이브 서비스 운영.
- **프로젝트: Club Vegas (Apr 2017, MAU 10만+)**
    - 개발 첫날부터 라이브 서비스까지 핵심 클라이언트 엔지니어로 참여.
    - 슬롯 콘텐츠를 제작하는 비주얼 스크립팅 시스템을 Behavior Tree와 중첩 FSM으로 개발.
    - UGUI 기반의 UI 및 슬롯머신 콘텐츠 제작, TypeScript를 이용한 서버 콘텐츠 개발 참여.

**Bagelcode,** Jan 2014 - Apr 2017, Client Programmer

- **프로젝트: Epic Diamond Slots (Nov 2017)**
    - 기존 프로젝트(Vegas Party Slots)의 UI 시스템을 NGUI에서 UGUI로 성공적으로 포팅하여 유지보수성을 향상.
- **프로젝트: Vegas Party Slots (Jan 2016) / Party Slots (Apr 2014)**
    - Unity3D(NGUI)를 이용한 슬롯 게임 클라이언트 핵심 로직 및 UI 개발.
    - Android/iOS 플랫폼별 Native 유틸리티 코드 및 퍼블리셔 SDK 적용.

---

### Open Source

- **Adjust Unity SDK:** Firebase Messaging과 함께 쓸 때 나는 Android 빌드 충돌의 원인을 찾고, v5.1.0에 추가된 커스텀 Activity 설정을 제안 ([#273](https://github.com/adjust/unity_sdk/issues/273)).
- **Tinify API:** 비공개 S3 버킷에 저장이 실패하는 문제를 제보하고, Tinify가 추가한 `no-acl` 옵션을 검증 ([#47](https://github.com/tinify/tinify-nodejs/issues/47)).
- **.NET SDK:** .NET 10 RC1의 회귀 버그를 최소 재현 코드와 함께 제보, 10.0.100에서 수정됨 ([#50778](https://github.com/dotnet/sdk/issues/50778)).
- **머지된 PR:** Julius 한국어 번역 수정 ([#777](https://github.com/bvschaik/julius/pull/777)), dotnet/samples C# 샘플 코드 규칙 정리 ([#1596](https://github.com/dotnet/samples/pull/1596)).

UnityZip 포크, SDK·빌드 문제 해결 기록, 기술 글은 [Contributions](/contributions/)에 모았습니다.

---

### Other Experience

**Gaonsoft,** Dec 2012 - Jan 2013, Internship

- VBA를 이용한 XML 코드 자동생성기 개발
- QT를 이용한 pda sqlite DB와 서버 Oracle DB연동 모듈 개발

**Republic of Korea Army,**  Jul 2010 - Apr 2012, Software Development

- php, mysql 를 이용한 육군 인트라넷 및 인터넷 페이지 제작 및 유지보수
- jsp, informix 를 이용한 육군 인트라넷 페이지 제작 및 유지보수

---

### Education

**Bachelor of Science in Computer Engineering**

Changwon National University, Mar 2007 - Feb 2014

---

## Languages

- Korean(Native)
- English(Professional Working Proficiency) - 미국·영국·이스라엘의 스튜디오, 퍼블리셔와 영어로 직접 협업
- Japanese(Beginner)