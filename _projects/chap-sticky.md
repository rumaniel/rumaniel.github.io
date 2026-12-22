---
layout: project
slug: chap-sticky
title: 찹! 찐득이 (Splat! Sticky)
subtitle: 엔진 없이 바닐라 JS로 만든 물리 미니게임
status: 출시 / Live
order: 3
image: /assets/portfolio/chap-sticky/ko/itch_cover.png
image_alt: 찹! 찐득이 커버
tech: [JavaScript, HTML5 Canvas, WebAudio, Capacitor, GitHub Actions]
mermaid: true
links:
  - label: itch.io (플레이)
    url: https://studiomangru.itch.io/splat-sticky
  - label: GitHub
    url: https://github.com/rumaniel/chap-sticky
permalink: /portfolio/chap-sticky/
lang: ko
page_id: project-chap-sticky
---

끈적이 장난감을 벽에 **던져 붙이고**, 접착력이 닳아 굴러떨어질 때까지 버티는 물리 미니게임입니다. 점수는 매달린 시간 × 과녁 링 배수. 던지면서 스핀을 주면 **마그누스 효과**로 궤적이 휘어집니다. **엔진도 라이브러리도 에셋 파일도 없이** — 바닐라 JavaScript + HTML5 Canvas, 그래픽은 코드로 그리고 사운드는 WebAudio로 합성합니다. 2026 미니게임 메이커스 챌린지 출품작으로, itch.io에 공개했고 Google Play는 내부 테스트 중입니다.

![플레이 루프 — 조준, 던지기, 부착, 크롤](/assets/portfolio/chap-sticky/ko/itch_play.gif)

<div class="shot-grid shot-grid--five">
  <a href="/assets/portfolio/chap-sticky/ko/itch_s1_aim.png"><img src="/assets/portfolio/chap-sticky/ko/itch_s1_aim.png" alt="던지기 조준" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/ko/itch_s3_curve.png"><img src="/assets/portfolio/chap-sticky/ko/itch_s3_curve.png" alt="스핀을 장전한 마그누스 커브" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/ko/itch_s2_crawl.png"><img src="/assets/portfolio/chap-sticky/ko/itch_s2_crawl.png" alt="칠판에 붙어 버티기" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/ko/itch_s4_party.png"><img src="/assets/portfolio/chap-sticky/ko/itch_s4_party.png" alt="파티 모드 (동시 크롤)" width="960" height="1600" loading="lazy"></a>
  <a href="/assets/portfolio/chap-sticky/ko/itch_s5_glass.png"><img src="/assets/portfolio/chap-sticky/ko/itch_s5_glass.png" alt="유리창" width="960" height="1600" loading="lazy"></a>
</div>

## 프로젝트 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 엔진 | 없음 — 바닐라 JavaScript + HTML5 Canvas |
| 웹 빌드 런타임 의존성 | 0개 (이미지·오디오 파일도 0개 → `file://` 더블클릭으로 실행) |
| 모듈 | JS 16개, 빌드 스텝 없이 `<script>` 순서대로 로드 |
| 모드 | Practice(5구 라운드 + localStorage 리더보드), Party(2~8인 핫시트 + 동시 크롤) |
| 콘텐츠 | 토이 3종(찐득맨/문어/별) · 벽 4종(칠판/거실/유리창/냉장고) · 업적 12개 |
| 검사 | 실제 게임 파일을 Node에서 그대로 돌리는 시뮬레이션 스크립트 6종 |
| 모바일 패키징 | Capacitor 8.5 → Android AAB |
| 배포 | 태그 기반 GitHub Actions → itch.io(butler) + Google Play(내부 테스트) · v1.2.0 |

## 아키텍처

16개 JS 모듈을 빌드 스텝 없이 `<script>` 태그로 `window.ST` 네임스페이스에 순서대로 올립니다. 그리기 규칙과 데이터가 먼저, 물리가 그다음, 화면과 게임 루프가 마지막입니다. 모듈끼리의 호출은 실행 시점에 `ST.*`로 찾기 때문에, 로드 순서는 정의 시점만 맞으면 됩니다.

<div class="mermaid" markdown="0">
flowchart LR
  L1["i18n · art · view · room"] --> L2["shapes · materials"]
  L2 --> L3["audio · score · achievements"]
  L3 --> L4["physics · input · sticky"]
  L4 --> L5["ui · modes · main · platform"]
</div>

게임 흐름은 **두 개의 상태기계**로 갈립니다. 하나는 던지기 한 번의 전체 흐름이고, 다른 하나는 벽에 붙은 뒤의 접착 단계입니다.

<div class="mermaid" markdown="0">
flowchart TD
  subgraph GSM["Game 상태기계 (main.js)"]
    direction LR
    idle --> aim --> fly
    fly --> stuck --> fall --> done
    fly --> bounceoff --> done
    fly --> floorflop --> done
    fly --> fall
    fly -. "파티: 착지까지만" .-> done
    done -. "모두 던진 뒤 동시 크롤" .-> simul
    simul --> done
  end
</div>

<div class="mermaid" markdown="0">
flowchart TD
  subgraph SSM["접착 단계기계 (sticky.js)"]
    direction LR
    settle["settle (안착)"] --> hold["hold (버티기)"]
    hold <--> roll["roll (옆돌기)"]
    hold <--> swing["swing (매달림)"]
    hold <--> tumble["tumble (벽 타고 구르기)"]
    roll --> swing
    roll --> tumble
    swing --> tumble
    hold --> peel["peel (떨어지기)"]
    peel --> drop["낙하"]
    hold --> drop
    swing --> drop
    tumble --> drop
  end
</div>

좌표계는 4개를 구분해 씁니다 — 월드(미터), 벽 정규화, 480×800 가상 스크린, 셰이프 로컬. 물리는 월드 좌표에서만 돌고 렌더만 가상 스크린으로 투영합니다. 480×800은 "안전 영역"이고 캔버스는 기기 화면 전체를 덮어서, 화면비가 다르면 레터박스 대신 방이 더 보입니다.

## 결정론적 비행: 60/90/120/144Hz 어디서든 같은 착탄

물리 미니게임의 핵심 요구는 **"같은 던지기는 항상 같은 곳에 닿는다"**입니다. 프레임레이트나 히치에 따라 착탄점이 흔들리면 실력 게임이 운 게임이 됩니다. `stepFlight`는 프레임 시간을 누적해 **정확히 1/120초 스텝으로만 적분**하고, 벽면까지는 **선형 보간**해서 충돌 상태를 프레임 길이에서 분리합니다.

```js
// game/js/physics.js — 고정 타임스텝 누적기
f.acc = (f.acc || 0) + dt;
while (f.acc >= H_STEP - 1e-9) {
  f.acc -= H_STEP;
  const h = H_STEP;                            // 정확히 1/120s
  // … 서브스텝 이전 상태(px, py, pz, pvx, …) 보관 …
  f.vy -= TUNE.GRAVITY * h;
  f.vx += TUNE.MAGNUS * f.spin * f.vz * h;      // 마그누스 커브
  f.spin *= 1 - TUNE.SPIN_DECAY * h;
  // … x / y / z / angle 적분 …

  if (f.z >= TUNE.WALL_Z) {
    // 벽면까지 보간 → 착탄 위치·속도가 프레임 길이와 무관해진다
    const u = f.z > pz ? (TUNE.WALL_Z - pz) / (f.z - pz) : 1;
    f.x = px + (f.x - px) * u;
    // … y / vx / vy / angle / spin 도 u 로 보간 …
  }
}
```

처음엔 프레임을 항상 둘로 쪼개 적분했더니 스텝 크기가 프레임 길이를 따라가서, "100ms 히치면 착탄이 2cm 이동해 유리창 창틀에서 튕기는" 버그가 났습니다. 적대적 리뷰가 이걸 재현했고, 고정 스텝 + 보간으로 바꾼 뒤 **주사율·히치·지터를 섞은 프레임 스케줄 22종, 5,280 케이스에서 착탄 좌표 Δ=0**을 확인했습니다.

## 크롤 v3: 매판 같던 대본을 없애기

착탄까지는 결정론이지만, **붙은 뒤는 일부러 확률적으로** 만들었습니다. 이전 버전은 측정해 보니 거의 같은 대본을 반복하고 있었습니다. 칠판에 던진 찐득맨은 96%가 2~3번 구르고, 97%가 같은 방식으로 떨어졌습니다. 그래서 정해진 동작을 재생하는 대신, **지금 어느 패드가 붙어 있는가**에서 움직임이 나오도록 다시 짰습니다.

- **아래 패드로 버티다 한쪽이 떨어지면** 남은 한 점을 축으로 옆돌기를 합니다. 방향은 무게중심이 정합니다.
- **위 패드 하나에 매달리면** 진자처럼 흔들리고, 흔들림 끝에서 빈 팔이 벽을 짚으면 다시 이어집니다.
- **착지는 확률입니다.** 남은 접착 여유와 벽의 그립으로 정해집니다. 놓쳐도 축이 버티면 그대로 매달리고, 아니면 벽을 타고 구르며 다시 붙을 기회를 얻습니다.

옆돌기와 매달림은 같은 식 하나입니다. 무게중심이 축보다 위에 있으면 넘어지고, 아래에 있으면 흔들립니다.

```js
// game/js/sticky.js — pendStep: 한 점(P.pivot)에 매인 강체 진자 한 스텝
const rx = st.x - P.pivot.x, ry = st.y - P.pivot.y;
const L = Math.max(0.05, Math.hypot(rx, ry));
let th = Math.atan2(rx, ry);                          // 축 바로 위가 0
P.w += ((V3.PIV_G / Math.max(V3.PIV_LMIN, L)) * Math.sin(th) - damp * P.w) * dt;
const d = Math.max(-0.3, Math.min(0.3, P.w * dt));    // 프레임당 회전 상한 (안정성)
th += d;
st.x = P.pivot.x + Math.sin(th) * L;
st.y = P.pivot.y + Math.cos(th) * L;
st.angle += d;
P.turned += Math.abs(d);
```

두 버전에 같은 시드로 같은 던지기를 1,500번씩 넣어 비교했습니다 (칠판 × 찐득맨, 평균 실력의 시뮬레이션 플레이어).

| | v2 | v3 |
| --- | --- | --- |
| 한 판의 움직임 횟수 | 2~3회가 96% | 0회부터 7회 이상까지 퍼짐 (가장 흔한 4회가 33%) |
| 떨어지는 방식 | 착지 실패 97% | 여러 번 구르다 낙하 47% · 매달리다 낙하 32% · 착지 실패 22% |
| 좌우 이동 (중앙값) | 0.11m | 0.38m |
| 버틴 시간 (중앙값) | 10.8초 | 13.9초 |

전개는 크게 달라졌지만, 토이 3종 × 벽 4종을 합친 평균 점수는 이전과 몇 % 차이로 맞춰서 점수로 여는 해금 속도를 유지했습니다.

## 아트 재작화: 그림 규칙을 코드 한 곳에

v1.0.2에서 캐릭터, 벽, 방, HUD, 메뉴까지 전부 다시 그렸습니다. 이전 그림은 외곽선 없는 단색 면과 어두운 그라디언트, 플랫폼마다 모양이 다른 이모지 아이콘이 섞여 있었습니다. 새 그림은 `art.js` 한 파일에 정한 규칙을 따릅니다.

- **전경만 외곽선** — 찐득이·보너스 스팟·UI는 플럼 잉크(`#33204d`) 외곽선 하나로 통일하고, 배경 소품은 잉크 없이 얇게 그려 찐득이가 벽에서 떠 보이게 합니다.
- **면은 2톤 + 하이라이트 하나** — 찐득이는 기본색, 아래쪽 그늘, 흰 하이라이트만으로 그립니다.
- **보이는 것 = 판정** — 창살, 냉장고 손잡이, 칠판 테두리는 그립이 없는 구역 데이터(`noGrip`/`zone`)에서 그대로 그립니다. 안 붙어 보이는 곳은 실제로 안 붙습니다.
- **아이콘은 전부 벡터** — 업적 아이콘 12장은 함수 하나(`achIcon`)가 그립니다. 게임 안에서는 원으로 자르고, Play 콘솔용으로는 네모 그대로 내보냅니다.

![업적 아이콘 12종 — Play 콘솔용 네모와 게임 안의 원형](/assets/portfolio/chap-sticky/ach_sheet.png)

그림을 전부 바꾸면서도 부착 지점과 판정 구역 같은 물리 데이터는 건드리지 않았고, 시뮬레이션 기준값과 일치하는지로 확인했습니다. 커버, 스크린샷, 플레이 GIF도 캡처 스크립트가 **게임 자신의 렌더러**로 한국어·영어 두 벌을 찍어서, 스토어 그림이 게임과 어긋나지 않습니다.

## 엔진도, 에셋도 없이

웹 빌드는 의도적으로 **런타임 의존성 0**으로 만들었습니다.

- **그래픽은 전부 코드 드로잉** — Canvas 패스와 인라인 SVG. 이미지 파일 0개.
- **사운드는 WebAudio 합성** — 오디오 파일 0개. 저작권 클린, 용량 거의 0.
- **빌드 스텝 없음** — `game/index.html`을 더블클릭하면 `file://`에서도 그대로 돕니다.

용량과 저작권 리스크를 줄이는 동시에, 모바일은 Capacitor로 감싸 AAB만 뽑으면 돼서 파이프라인이 단순합니다.

## 배포

버전의 유일한 소스는 `package.json`이고, 태그는 그 버전을 가리키기만 합니다. 태그를 푸시하면 GitHub Actions가 (1) itch.io에 butler로 웹 빌드를 올리고, (2) Capacitor로 감싼 Android AAB를 Google Play 내부 테스트 트랙에 올립니다. 태그와 `package.json`의 버전이 다르면 배포가 멈춥니다. 웹과 모바일이 **같은 바닐라 JS 코어**를 공유하므로 한 코드베이스로 두 플랫폼을 냅니다.

## 의식적으로 한 결정들

- **엔진을 안 쓴다** — 미니게임 한 판에 Unity/Godot 런타임은 과합니다. 즉시 로드·저작권 클린·극소 용량을 얻는 대신, 물리·렌더·오디오를 직접 짰습니다.
- **실력은 결정론, 전개는 확률** — 던지기는 프레임레이트와 무관하게 재현되어야 실력 게임이 됩니다. 반대로 붙은 뒤까지 똑같으면 금방 질립니다. 그래서 착탄을 경계로 둘을 나눴습니다.
- **시뮬레이션이 못 잡는 건 플레이테스트로** — 플레이테스트에서 "살살 던져야 간신히 붙는다"는 평이 나왔습니다. 시뮬레이션은 플레이어가 게이지의 적정 구간을 겨냥한다고 가정해서 이 문제를 놓쳤습니다. 물리는 그대로 두고 손가락 속도에만 배율 0.5를 곱해, 평소의 플릭으로 붙게 고쳤습니다.
- **적대적 리뷰** — 프레임 의존 버그처럼 눈에 잘 안 띄는 문제는 일부러 깨뜨려 보는 리뷰로 찾아 재현하고, 재발을 막는 검사 스크립트로 남겼습니다.

## 직접 플레이해보기

위의 **itch.io** 버튼으로 브라우저에서 바로 플레이할 수 있고, 전체 소스는 **GitHub**에 공개되어 있습니다.
