---
layout: page
title: Contributions
description: Open source contributions, SDK and build fixes, public code, and technical writing
permalink: /contributions/
lang: en
page_id: contributions
---
Contributions to other people's repositories, code I have published, and technical writing, each with a link to the original. I note which ones I fixed myself, which I only reported, and which are still unmerged.

## Unity platform and SDKs

- **[UnityZip](https://github.com/rumaniel/UnityZip)** (2019, fork): updated the platform code of [tsubaki/UnityZip](https://github.com/tsubaki/UnityZip), a zip library for Unity. Replaced the iOS archiver with SSZipArchive, turned the Android JAR into Java source, swapped the `Ionic.Zip.dll` dependency for `System.IO.Compression`, and added an example. [PR #18](https://github.com/tsubaki/UnityZip/pull/18) to the original is still open and unmerged, so the code lives in my fork.
- **Adjust Unity SDK** (2023, [issue #273](https://github.com/adjust/unity_sdk/issues/273)): traced an Android build failure alongside Firebase Messaging to the SDK's build preprocessor, reported it, and proposed making the activity name configurable. Adjust added a custom activity setting in v5.1.0.
- **Unity Jar Resolver** (2021, [comment on #384](https://github.com/googlesamples/unity-jar-resolver/issues/384#issuecomment-886034478)): shared how moving to Gradle plugin 3.4.3 fixed an Android build error on Unity 2019.4.

## Build and cloud

- **.NET SDK** (2025, [issue #50778](https://github.com/dotnet/sdk/issues/50778)): reported, with a minimal repro, a .NET 10 RC1 regression where `dotnet run <file>.cs` stopped passing command-line arguments. Fixed in 10.0.100.
- **Tinify API** (2023-2024, [issue #47](https://github.com/tinify/tinify-nodejs/issues/47)): reported saves failing on S3 buckets that block public access, later verified the `no-acl` option Tinify added, and closed the issue.
- **fastlane** (2019, [issue #15590](https://github.com/fastlane/fastlane/issues/15590)): reported an iOS build on Jenkins failing at the code signing step, then narrowed it down to a third-party library conflicting with the Bitcode option and documented the fix, `compileBitcode: false`.

## Public code

Gists on the same topics as my professional work.

- **[fastlane action for app icons](https://gist.github.com/rumaniel/b72e2d7f52e108d3957982ede24b00f0)** (2019): a custom action that switches an Xcode project's app icon setting. Related: [build pipeline case study](/portfolio/build-pipeline-automation/).
- **[UGUI ellipsis text](https://gist.github.com/rumaniel/8256dd65b6f027ad0892feef3687922c)** (2019): a Text extension that shortens overflowing text with `…`.
- **[UGUI clipping](https://gist.github.com/rumaniel/09a022e7b59289e2b811cb60a518003d)**, **[sprite soft clipping](https://gist.github.com/rumaniel/a8b929b8791f8759b19068ec00c36c32)**, **[skewed image](https://gist.github.com/rumaniel/642178fcf7ecc6cdbb8ad4e2e78b96ae)** (2025): clipping that survives overridden Canvas sorting, shader-based masking, and mesh deformation. Related: [UGUI optimization case study](/portfolio/ugui-rendering-optimization/).

## Technical writing

- **[Unity CoreCLR Migration Checklist](/unity-coreclr-migration/)** (2026): what to check in existing projects before Unity replaces Mono with CoreCLR, based on Unity's own upgrade guide. It covers static state, code reload, and API changes with code examples, and ends with a suggested order of steps.
- **[UnityYAML and Unicode](/unityyaml-unicode-unity-serializer/)** (2026): why Unity could not read back a localization asset that contained an emoji. It follows how the engine's parser rejects the escape its own serializer wrote, and how to catch this in CI.

## Merged pull requests

Mostly small fixes to docs and samples.

- **2025:** Korean localization fix in Julius ([#777](https://github.com/bvschaik/julius/pull/777))
- **2023:** docs link in SoftMaskForUGUI ([#143](https://github.com/mob-sakai/SoftMaskForUGUI/pull/143))
- **2022:** Korean edition of Unity Graphics Programming added to free-programming-books ([#9114](https://github.com/EbookFoundation/free-programming-books/pull/9114))
- **2021:** sample code in the Sign in with Apple plugin for Unity ([#97](https://github.com/lupidan/apple-signin-unity/pull/97))
- **2019:** C# conventions in dotnet/samples ([#1596](https://github.com/dotnet/samples/pull/1596)), a link in Multiplayer Networking Resources ([#33](https://github.com/0xFA11/MultiplayerNetworkingResources/pull/33)), docs in UnityRecyclingListView ([#1](https://github.com/sinbad/UnityRecyclingListView/pull/1))
