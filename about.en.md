---
layout: page
title: About
permalink: /about/
lang: en
page_id: about
---
# Hyojin Kim

[GitHub](https://github.com/{{ site.github_username }}) · [LinkedIn](https://www.linkedin.com/in/rumankim) · [Email](mailto:{{ site.email }})

### Senior Unity / C# Engineer · Game Systems, Tools & Pipelines

<dl class="about-highlights">
  <div class="case-study__metric">
    <dt>Live mobile games</dt>
    <dd>10+ years</dd>
  </div>
  <div class="case-study__metric">
    <dt>Live titles worked on</dt>
    <dd>9</dd>
  </div>
  <div class="case-study__metric">
    <dt>Build-to-deploy time</dt>
    <dd>Cut by 50%+</dd>
  </div>
  <div class="case-study__metric">
    <dt>Team leadership</dt>
    <dd>4-7 engineers</dd>
  </div>
</dl>

I am a Unity/C# engineer with over 10 years of experience building and operating live mobile games. I solve hard production problems and turn the fixes into systems that other projects and teams reuse. I currently run Studio Mangru, my indie game studio.

My work spans the full product lifecycle, including Unity3D client development, Node.js/ASP.NET Core backend services, AWS/Terraform-based infrastructure as code, and CI/CD automation with Jenkins and GitHub Actions.

I have grown with teams from fewer than 10 people to global organizations of more than 100, building strong technical leadership and team management skills, with a focus on data-driven problem solving and developer productivity.

---

### Core Competencies

- **Game Client:** Unity3D (C#), Clean Architecture, VContainer, R3, UniTask, Addressables, asmdef modularization, NUnit
- **Performance:** Unity Profiler, Memory Profiler, Frame Debugger, draw-call and GC reduction, UGUI Canvas optimization, custom HLSL
- **Platform:** iOS (Objective-C), Android (Java), WebGL, third-party SDK integration
- **Backend:** TypeScript/Node.js, ASP.NET Core
- **Infrastructure & DevOps:** AWS, K8s, Terraform, Jenkins, GitHub Actions, Fastlane
- **Data & Telemetry:** Firebase Analytics, publisher analytics (client and server), crash reporting, Splunk, Google Analytics, BigQuery, Google Data Studio

### Professional Experiences

**Studio Mangru**, Nov 2025 - Present, Founder & Developer (indie game studio)

- **Project: [Mangru Solitaire](/portfolio/solitaire/) (Google Play, itch.io)**
  - Built five game modes on a Unity-independent C# engine, with reproducible seeded deals.
  - In four of the five modes, a solver picks deals it can prove winnable; if it runs out of search budget, the last candidate is dealt.
  - Run 1,200+ test cases and releases through GitHub Actions CI/CD.
  - Deliver card skins remotely with Addressables and Cloudflare R2, without a store update.
- **Project: [Splat! Sticky](/portfolio/chap-sticky/) (itch.io)**
  - Built a physics minigame in JavaScript with no engine, using fixed-step physics and collision interpolation.
  - Verified that the same input lands in the same place whatever the frame schedule, across 5,280 cases and 22 schedules.

**SZ Code Lab (formerly StudioZoo, renamed in 2023)**, Jun 2020 - Aug 2025

_**Lead Programmer**_, Jun 2023 - Aug 2025

- Led Unity3D client and TypeScript/Node.js backend API server development, and mentored engineers through code reviews and 1:1s.
- Built and standardized AWS EKS infrastructure using Terraform and Helm (IaC).
- Built CI/CD with GitHub Actions, Fastlane, and Firebase App Distribution, cutting build-to-deploy time by 50%+, and automated mobile builds with Jenkins ([build pipeline case study](/portfolio/build-pipeline-automation/)).
- Implemented publisher analytics on both the client and the server for two live titles, and added crash reporting to live clients.
- Developed a React admin tool that let the liveops team manage game configuration without engineering support.
- **Project: Golden Mango Casino (Jul 2024, 100k+ downloads)**
  - Led end-to-end client and server development.
  - Applied high-availability architecture on Kubernetes, with service telemetry in Splunk.

_**Co-Founder & Lead Client Programmer**_, Jun 2020 - Jun 2023

- Designed and established the full development environment as a co-founder, including client, deployment, and infrastructure.
- Led a team of 4-7 engineers; set up Jenkins build servers, Git workflows, and code conventions.
- **Project: City of Holdem (Apr 2023, prototyped as HeadsUp Poker)** · [Server architecture case study](/portfolio/server-architecture/)
  - Led full client and server development, with a modular Unity client (asmdef, DI, MVP).
  - Prototyped real-time multiplayer with Photon Engine Realtime, then rebuilt the game on a server-authoritative ASP.NET backend that shared C# content logic with the client, deployed to Azure Container Apps.
- **Project: Slot & Dragons (Apr 2021)** · [UGUI optimization case study](/portfolio/ugui-rendering-optimization/)
  - Led full game client development.
  - Held a stable 60 FPS with under 100 draw calls on iPhone 5s through custom HLSL and UGUI Canvas optimization.
  - Designed Firebase Analytics events and built a data pipeline with Google Analytics + BigQuery.
  - Supported KPI visualization and data-driven decisions.

**Bagelcode,** May 2017 - May 2020, Lead Client Programmer (Senior → Lead)

- Led the Seoul client team and technical collaboration with the London and Tel Aviv offices.
- Resolved rendering bottlenecks in several live titles by refactoring the UGUI Canvas architecture.
- Built a UI pipeline that let artists iterate on their own without hurting performance.
- Built a one-source multi-product build/deployment pipeline with Jenkins for rapid multi-app launches.
- **Projects: Jackpotjoy Slots (Aug 2019), Starspins Slots (May 2019)**
  - Integrated publisher native SDKs (payments, ads) and developed internal plugins for stable live operations.
- **Project: Club Vegas (Apr 2017, 100k+ MAU)**
  - Core client engineer from day one through live service.
  - Built a visual scripting system for producing slot content, based on behavior trees and nested FSMs.
  - Built UGUI-based UI and slot content, and contributed to server-side content development in TypeScript.

**Bagelcode,** Jan 2014 - Apr 2017, Client Programmer

- **Project: Epic Diamond Slots (Nov 2017)**
  - Successfully ported UI framework from NGUI to UGUI to improve maintainability.
- **Projects: Vegas Party Slots (Jan 2016), Party Slots (Apr 2014)**
  - Developed core game logic and UI with Unity3D (NGUI).
  - Implemented Android/iOS native utility code and publisher SDK integrations.

---

### Open Source

- **Adjust Unity SDK:** traced an Android build conflict with Firebase Messaging and proposed the custom activity setting added in v5.1.0 ([#273](https://github.com/adjust/unity_sdk/issues/273)).
- **Tinify API:** reported saves failing on private S3 buckets, then verified the `no-acl` option Tinify added ([#47](https://github.com/tinify/tinify-nodejs/issues/47)).
- **.NET SDK:** reported a .NET 10 RC1 regression with a minimal repro; fixed in 10.0.100 ([#50778](https://github.com/dotnet/sdk/issues/50778)).
- **Merged PRs:** Korean localization fix in Julius ([#777](https://github.com/bvschaik/julius/pull/777)), C# sample conventions in dotnet/samples ([#1596](https://github.com/dotnet/samples/pull/1596)).

The UnityZip fork, SDK and build fixes, and technical writing are collected on [Contributions](/contributions/).

---

### Other Experience

**Gaonsoft,** Dec 2012 - Jan 2013, Internship

- Developed an XML code generator using VBA.
- Built a module with Qt to bridge PDA SQLite DB and server Oracle DB.

**Republic of Korea Army,** Jul 2010 - Apr 2012, Software Development

- Built and maintained army intranet/internet pages using PHP and MySQL.
- Built and maintained army intranet pages using JSP and Informix.

---

### Education

**Bachelor of Science in Computer Engineering**

Changwon National University, Mar 2007 - Feb 2014

---

## Languages

- Korean (Native)
- English (Professional Working Proficiency) - worked directly with studios and publishers in the US, UK, and Israel
- Japanese (Beginner)
