---
layout: page
title: Contributions
description: 오픈소스 기여, SDK·빌드 문제 해결 기록, 공개 코드, 기술 글 모음
permalink: /contributions/
lang: ko
page_id: contributions
---
다른 사람의 저장소에 남긴 기여와 직접 공개한 코드, 기술 글을 원본 링크와 함께 모았습니다. 직접 고친 것, 제보만 한 것, 아직 머지되지 않은 것을 구분해서 적었습니다.

## Unity 플랫폼과 SDK

- **[UnityZip](https://github.com/rumaniel/UnityZip)** (2019, 포크): Unity용 zip 라이브러리 [tsubaki/UnityZip](https://github.com/tsubaki/UnityZip)의 플랫폼 코드를 갱신했습니다. iOS 압축 코드를 SSZipArchive로 교체하고, Android JAR를 Java 소스로 바꾸고, C# 쪽 `Ionic.Zip.dll` 의존성을 `System.IO.Compression`으로 대체하고, 예제를 추가했습니다. 원본에 보낸 [PR #18](https://github.com/tsubaki/UnityZip/pull/18)은 머지되지 않고 열려 있어, 코드는 포크에서 볼 수 있습니다.
- **Adjust Unity SDK** (2023, [이슈 #273](https://github.com/adjust/unity_sdk/issues/273)): Firebase Messaging을 함께 쓰면 Android 빌드가 깨지는 원인을 SDK의 빌드 전처리 코드에서 찾아 제보하고, Activity 이름을 설정으로 빼자고 제안했습니다. 커스텀 Activity 설정은 Adjust가 v5.1.0에 추가했습니다.
- **Unity Jar Resolver** (2021, [#384 댓글](https://github.com/googlesamples/unity-jar-resolver/issues/384#issuecomment-886034478)): Unity 2019.4의 Android 빌드 오류를 Gradle 플러그인 3.4.3으로 올려 해결한 방법을 공유했습니다.

## 빌드와 클라우드

- **.NET SDK** (2025, [이슈 #50778](https://github.com/dotnet/sdk/issues/50778)): .NET 10 RC1에서 `dotnet run <file>.cs`가 명령줄 인자를 넘기지 않는 회귀 버그를 최소 재현 코드와 함께 제보했습니다. 10.0.100에서 수정됐습니다.
- **Tinify API** (2023~2024, [이슈 #47](https://github.com/tinify/tinify-nodejs/issues/47)): 퍼블릭 액세스를 막은 S3 버킷에 저장이 실패하는 문제를 제보했습니다. 이후 Tinify가 추가한 `no-acl` 옵션을 직접 검증하고 이슈를 닫았습니다.
- **fastlane** (2019, [이슈 #15590](https://github.com/fastlane/fastlane/issues/15590)): Jenkins의 iOS 빌드가 코드 서명 단계에서 실패하는 문제를 제보한 뒤, 원인을 서드파티 라이브러리와 Bitcode 옵션의 충돌로 좁히고 `compileBitcode: false`로 해결한 과정을 남겼습니다.

## 공개 코드

회사에서 하던 일과 같은 주제를 다룬 Gist입니다.

- **[fastlane 앱 아이콘 교체 액션](https://gist.github.com/rumaniel/b72e2d7f52e108d3957982ede24b00f0)** (2019): Xcode 프로젝트의 앱 아이콘 설정을 바꾸는 커스텀 액션. [빌드 자동화 사례](/portfolio/build-pipeline-automation/)와 이어집니다.
- **[UGUI 말줄임 텍스트](https://gist.github.com/rumaniel/8256dd65b6f027ad0892feef3687922c)** (2019): 영역을 넘는 글자를 `…`로 줄이는 Text 확장.
- **[UGUI 클리핑](https://gist.github.com/rumaniel/09a022e7b59289e2b811cb60a518003d)**, **[스프라이트 소프트 클리핑](https://gist.github.com/rumaniel/a8b929b8791f8759b19068ec00c36c32)**, **[기울어진 이미지](https://gist.github.com/rumaniel/642178fcf7ecc6cdbb8ad4e2e78b96ae)** (2025): Canvas 정렬을 덮어써도 동작하는 클리핑, 셰이더 기반 마스킹, 메시 변형. [UGUI 최적화 사례](/portfolio/ugui-rendering-optimization/)와 이어집니다.

## 기술 글

- **[Unity CoreCLR 전환 대비 마이그레이션 체크리스트](/unity-coreclr-migration/)** (2026): Unity의 공식 업그레이드 가이드를 바탕으로, Mono가 CoreCLR로 바뀌기 전에 기존 프로젝트에서 점검할 항목을 정리한 글. static 상태 초기화와 코드 리로드, API 변경을 예제로 설명하고 점검 순서를 제안합니다.
- **[UnityYAML과 Unicode](/unityyaml-unicode-unity-serializer/)** (2026): 이모지가 든 현지화 에셋을 Unity가 다시 읽지 못하는 문제를 추적한 글. Serializer가 쓴 이스케이프를 같은 엔진의 파서가 거부하는 과정과 CI에서 미리 찾는 방법을 정리했습니다.

## 머지된 PR

대부분 문서와 예제를 바로잡은 작은 PR입니다.

- **2025:** Julius 한국어 번역 수정 ([#777](https://github.com/bvschaik/julius/pull/777))
- **2023:** SoftMaskForUGUI 문서 링크 ([#143](https://github.com/mob-sakai/SoftMaskForUGUI/pull/143))
- **2022:** free-programming-books에 Unity Graphics Programming 한국어판 추가 ([#9114](https://github.com/EbookFoundation/free-programming-books/pull/9114))
- **2021:** Sign in with Apple Unity 플러그인 예제 코드 ([#97](https://github.com/lupidan/apple-signin-unity/pull/97))
- **2019:** dotnet/samples C# 코드 규칙 ([#1596](https://github.com/dotnet/samples/pull/1596)), Multiplayer Networking Resources 링크 ([#33](https://github.com/0xFA11/MultiplayerNetworkingResources/pull/33)), UnityRecyclingListView 문서 ([#1](https://github.com/sinbad/UnityRecyclingListView/pull/1))
