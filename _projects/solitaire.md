---
layout: project
slug: solitaire
title: 망루 솔리테어 (Mangru Solitaire)
subtitle: Unity로 만든 클래식 카드 게임
status: 서비스 중
order: 1
image: /assets/portfolio/solitaire/feature-graphic.ko.png
image_alt: 망루 솔리테어 피처 그래픽
tech: [Unity 6.3 LTS, C#, VContainer, R3, UniTask, MemoryPack, Addressables, Cloudflare R2, Google Play Games, Firebase, Unity Adaptive Performance, GitHub Actions]
links:
  - label: Google Play
    url: https://play.google.com/store/apps/details?id=com.mangru.solitaire
  - label: itch.io
    url: https://studiomangru.itch.io/mangru-solitaire
  - label: GitHub
    url: https://github.com/rumaniel/solitaire-portfolio
permalink: /portfolio/solitaire/
lang: ko
page_id: project-solitaire
---

**망루 솔리테어**(Mangru Solitaire, 구 Solitaire Tower)는 5종의 게임 모드(클론다이크 · 이스트헤이븐 · 스파이더 · 피라미드 · 트라이픽스)를 지원하는 모바일 솔리테어 게임이며, **Clean Architecture를 어셈블리(asmdef) 경계로 강제**해서 도메인 로직을 Unity 의존성과 완전히 분리한 것이 핵심 설계입니다. 단일 솔리테어에서 시작해 파일 기반(클론다이크/이스트헤이븐/스파이더)과 보드 기반(피라미드/트라이픽스)을 모두 품는 멀티 변형 플랫폼으로 확장됐습니다. Google Play와 itch.io에 출시되어 있고, 셔플 시드·힌트 정렬·자동승 판정·솔버 같은 핵심 로직은 순수 C#으로 분리되어 NUnit 단위 테스트로 검증됩니다.

## 프로젝트 한눈에 보기

| 항목 | 값 |
| --- | --- |
| 게임 모드 | 5종 (클론다이크 · 이스트헤이븐 · 스파이더 · 피라미드 · 트라이픽스) |
| 런타임 어셈블리 | 11개 자체 코드 + Firebase · Play Games 벤더 플러그인 |
| 서비스 모듈 | 21개 (Game / BoardGame / Card / Hint / Daily / Stats / Snapshot / Share / DeepLink / Clipboard / Skin / TableTheme / WinShow / Achievement / Audio / Haptic / Layout / Route / User / Consent / Localization) |
| EditMode 테스트 | 110+ 파일, 1,200+ 케이스 (도메인·서비스·게이트웨이·솔버·연출) |
| 플랫폼 연동 | Google Play Games (업적), Firebase, Unity Adaptive Performance, Android App Links · 로컬 알림 |
| 원격 콘텐츠 | Addressables + Cloudflare R2 CDN — 스토어 재배포 없이 카드 스킨 갱신 |
| 플랫폼 | Android (Google Play), Web (itch.io) |
| CI/CD | GitHub Actions(self-hosted macOS) → PR마다 EditMode 테스트 · Android 빌드 검증, `v*` 태그로 Addressables(R2) · 서명 AAB(Play Console) · WebGL(itch.io) 배포 · Gemini 자동화 |

## 아키텍처

asmdef를 레이어로 묶어 의존 방향을 한 방향으로 못 박았습니다. **Model은 `UnityEngine`을 전혀 쓰지 않으며**, 그 덕분에 도메인 로직이 NUnit 한 줄로 검증됩니다. 모든 외부 I/O(저장소, Firebase, Play Games)는 Gateway에서 끝나고, 비즈니스 로직은 Service에서 끝나며, MonoBehaviour는 Component/Scene 레이어에만 존재합니다. 게임 모드가 5종으로 늘어난 뒤에도 이 경계 덕에 변형마다 코드가 섞이지 않습니다 — 하나의 Ingame 씬이 모든 모드를 호스팅하고, 모드별 규칙은 Service의 Strategy 구현으로 갈립니다.

{% include architecture-onion.html lang="ko" %}

### 레이어별 책임

- **App** — 앱 전역 VContainer `LifetimeScope`가 싱글턴 서비스와 게이트웨이를 조립하고, 플랫폼별 구현(Android / WebGL / Editor)도 여기서 고릅니다.
- **Scene** — Login / Lobby / Ingame을 MVP로 분리. 프레젠터가 Service에 명령을 보내고, R3 스트림으로 모델 변화를 구독합니다.
- **Component** — 카드 드래그·앵커·이펙트 같은 시각 요소만. 도메인 결정을 내리지 않습니다.
- **Service** — 게임 규칙, 힌트, 자동 완성, 통계, 공유, 딥링크, 업적, 로컬라이즈 등 21개 모듈. 외부 의존이 필요한 경우 Gateway 인터페이스에만 의존.
- **Gateway** — Firebase, Addressables, 알림, 딥링크, 클립보드, 로컬 스냅샷 등 외부와 닿는 코드의 경계.
- **Model** — `PlayingCard`, `PileState`, `TableState` 등의 순수 도메인 타입. **`UnityEngine` 참조 0건**.
- **Data** — 룰셋, 점수표 등을 ScriptableObject로 표현. 콘텐츠 튜닝을 코드 빌드 없이 가능하게 합니다.

## 순수 도메인 모델

가장 안쪽 어셈블리인 `Model`은 Unity를 모릅니다. 모든 카드/파일/테이블 상태가 값 객체로 표현되며, `IEquatable<T>`/`GetHashCode` 구현으로 컬렉션·테스트에서 자연스럽게 동작합니다.

```csharp
// Model/Card/PlayingCard.cs
namespace Model.Card
{
    /// <summary>
    /// Pure domain model representing a playing card without Unity dependencies.
    /// </summary>
    public class PlayingCard : IEquatable<PlayingCard>
    {
        public Rank Rank { get; private set; }
        public Suit Suit { get; private set; }

        public PlayingCard(Rank rank, Suit suit)
        {
            Rank = rank;
            Suit = suit;
        }

        public bool Equals(PlayingCard other)
        {
            if (other is null) return false;
            if (ReferenceEquals(this, other)) return true;
            return Rank == other.Rank && Suit == other.Suit;
        }

        public override int GetHashCode() => HashCode.Combine(Rank, Suit);
    }
}
```

## 게임 상태는 불변 객체로

파일(pile) 한 줄의 상태는 외부에서 수정할 수 없게 `IReadOnlyList`로 노출하고, 보드 질의(어디까지 뒤집혔는가 등)는 도메인 메서드 안으로 옮겨 클라이언트가 같은 규칙을 다시 만들지 않도록 합니다.

```csharp
// Model/Game/PileState.cs (요지)
public class PileState : IEquatable<PileState>
{
    public PileId Id { get; }
    public IReadOnlyList<PlayingCard> Cards { get; }
    public int FaceUpFromIndex { get; }

    public PileState(PileId id, List<PlayingCard> cards, int faceUpFromIndex)
    {
        if (cards == null) throw new ArgumentNullException(nameof(cards));
        Id = id;
        Cards = cards.AsReadOnly();
        FaceUpFromIndex = faceUpFromIndex;
    }

    public bool IsFaceUp(int index) => index >= FaceUpFromIndex;
}
```

## 결정론적 힌트: stable sort로 같은 보드 = 같은 추천

힌트는 단순히 “둘 곳 있는 카드”를 보여주는 게 아닙니다. **같은 보드 상태에서는 항상 같은 순서로 같은 수**를 추천해야 플레이어 학습이 가능하고, 자동 테스트도 가능합니다. 이를 위해 7단계 비교 키로 완전한 전체 순서(strict total ordering)를 정의합니다.

```csharp
// Service/HintService/HintService.cs
public IReadOnlyList<HintMove> GetHints(TableState state)
{
    var moves = MoveEnumerator.FindAllMoves(state, cardService, dealRule);
    // Strict total ordering — deterministic across platforms/runs
    moves.Sort((a, b) =>
    {
        int cmp = b.Priority.CompareTo(a.Priority);                            if (cmp != 0) return cmp;
        cmp = ((int)a.MoveType).CompareTo((int)b.MoveType);                    if (cmp != 0) return cmp;
        cmp = ((int)a.Request.SourcePileId.Type).CompareTo((int)b.Request.SourcePileId.Type); if (cmp != 0) return cmp;
        cmp = a.Request.SourcePileId.Index.CompareTo(b.Request.SourcePileId.Index);            if (cmp != 0) return cmp;
        cmp = a.Request.SourceIndex.CompareTo(b.Request.SourceIndex);                          if (cmp != 0) return cmp;
        cmp = ((int)a.Request.TargetPileId.Type).CompareTo((int)b.Request.TargetPileId.Type);  if (cmp != 0) return cmp;
        return a.Request.TargetPileId.Index.CompareTo(b.Request.TargetPileId.Index);
    });
    return moves;
}
```

정렬 결과가 하나로 정해지므로, NUnit 테스트가 기대하는 추천 순서를 그대로 단언할 수 있습니다.

## 셔플: 재현 가능 + 충분한 엔트로피

“리플레이 가능한 게임” 요구사항과 “예측 불가능한 첫 덱” 요구사항을 동시에 만족시키기 위해, **셔플은 시드 기반 Fisher–Yates**, **시드 자체는 암호학적 RNG**로 분리했습니다.

```csharp
// Service/GameService/DeckFactory.cs
public static List<PlayingCard> CreateShuffled(int seed)
{
    var deck = CreateOrdered();
    var rng = new Random(seed);
    for (int i = deck.Count - 1; i > 0; i--)
    {
        int j = rng.Next(i + 1);
        (deck[i], deck[j]) = (deck[j], deck[i]);
    }
    return deck;
}

public static int CreateRandomSeed()
{
    var bytes = new byte[4];
    using var rng = RandomNumberGenerator.Create();
    rng.GetBytes(bytes);
    return BitConverter.ToInt32(bytes, 0);
}
```

덕분에 (a) 같은 시드로 똑같은 판을 재생하거나 친구와 공유할 수 있고, (b) 시드 자체는 `System.Random`이 아닌 `RandomNumberGenerator`로 만들어 단조 패턴이 생기지 않습니다.

## 성능: 무용한 수 가지치기

힌트 탐색은 모든 가능한 이동을 후보로 만들지만, “킹을 빈 자리로 옮기기”처럼 보드를 진척시키지 못하는 수는 잘라냅니다. 분기점 하나하나가 모바일 프레임 예산을 갉아먹기 때문에, 의미 있는 수만 남도록 도메인 지식으로 필터링했습니다.

```csharp
// Service/HintService/MoveEnumerator.cs
private static bool IsUselessKingMove(PileState source, int sourceIndex, PileState target)
{
    if (target.Cards.Count > 0) return false;                          // 빈 자리로의 이동만 대상
    if (source.Cards[sourceIndex].Rank != Rank.King) return false;     // 킹이 아니면 통과
    if (sourceIndex != source.FaceUpFromIndex) return false;           // 면이 꺾이는 위치만
    if (sourceIndex > 0) return false;                                 // 아래에 뒷면이 있으면 reveal — 의미 있음
    return true;                                                       // 전부 만족 → 무의미한 재배치
}
```

탐색 자체도 “먼저 가장 싼 검사부터”라는 원칙으로 짜여 있어서, 평균적으로 첫 번째 유효 수가 발견되는 즉시 단락(short-circuit) 됩니다.

## 5종 모드 + 솔버: "풀 수 있는 판"을 골라서 배포

게임 모드를 클론다이크에서 다섯으로 늘리면서 핵심 원칙 하나를 지켰습니다 — **각 모드의 규칙은 Service의 독립 Strategy로만 존재하고, 보드 표현은 Model의 순수 타입으로 공유**합니다. 그래서 파일 기반(클론다이크/이스트헤이븐/스파이더)과 보드 기반(피라미드/트라이픽스)이 한 코드베이스에 공존하면서도 서로의 규칙을 모릅니다.

클론다이크·이스트헤이븐·피라미드·트라이픽스는 **런타임 솔버**가 딜을 검증합니다. 시드 하나에서 후보 시드를 결정론적으로 이어 뽑고, 솔버가 풀 수 있다고 증명한 첫 후보를 씁니다.

- **예산이 있는 탐색** — 솔버마다 탐색 상태 수와 시도 횟수에 상한을 둡니다. 상한 안에서 증명하지 못하면 마지막 후보로 진행합니다. 대기 시간을 묶어 두기 위한 의도적인 타협이고, 스파이더는 솔버를 쓰지 않습니다.
- **검증된 시드를 저장** — 공유 코드에는 입력 시드가 아니라 솔버를 거친 최종 시드가 들어갑니다. 나중에 솔버가 바뀌어도 이미 공유한 판은 변하지 않습니다.
- **데일리는 고정된 계약** — 데일리 챌린지는 서버 없이 기기마다 날짜로 같은 판을 계산합니다. 규칙과 탐색 예산을 상수로 고정하고, 골든 테스트로 결과가 바뀌지 않게 지킵니다.
- **플랫폼별 실행** — Android에서는 스레드 풀에서, 관리형 스레드가 돌지 않는 WebGL에서는 PlayerLoop에 나눠서 돌립니다. 데일리 시드는 한 번에 푼 결과와 나눠서 푼 결과가 같은지도 테스트합니다.

## 챌린지 링크: 이긴 판을 그대로 친구에게

판을 이기면 기록과 함께 링크를 공유할 수 있고, Android에서 링크를 열면 **같은 판**이 시작됩니다. 게임 종류·변형·시드가 `KL3-1C9756CE` 같은 코드 하나에 다 들어 있어 서버에 저장할 것이 없습니다.

```csharp
// Service/DeepLinkService/DeepLinkParser.cs (요지)
if (uri.Scheme != Uri.UriSchemeHttps
    || !string.Equals(uri.Host, Host, StringComparison.OrdinalIgnoreCase)
    || (uri.AbsolutePath != ChallengePath))
    return null;                      // 우리 링크가 아님

var raw = FindQueryValue(uri.Query, CodeKey);
var decoded = raw == null ? null : GameCode.Decode(raw);
if (decoded == null)
    return PendingLink.Unknown;       // 우리 링크지만 읽을 수 없는 코드 → 업데이트 안내

var (gameType, variant, seed) = decoded.Value;
return PendingLink.Deal(gameType, variant, seed, GameCode.Encode(gameType, variant, seed));
```

- **진행 중인 게임 보호** — 게임 도중 링크를 열면 현재 판을 저장하고 로비로 돌아갑니다. 같은 게임의 저장된 판이 있으면 이어 할지 새로 시작할지 묻고, 패배로 기록하지 않습니다.
- **설정 불일치 방지** — 앱 설정, Android 매니페스트의 App Link 필터, 파서가 같은 주소를 쓰는지 테스트로 묶어 두었습니다.
- **웹 클립보드** — itch.io의 iframe은 `clipboard-write`를 허용하지 않아 웹에서 복사 버튼이 동작하지 않았습니다. `jslib` 브리지를 Gateway로 추가해 해결했고, 복사에 성공했을 때만 완료 메시지를 띄웁니다.

## 승리 연출: 시간의 함수로 만들기

승리하면 카드 타워 · 회전목마 · 카드 불꽃놀이 중 하나가 나옵니다. 셔플 백에서 뽑아 같은 연출이 연달아 나오지 않습니다. 각 연출은 트윈을 이어 붙이는 대신 **시드와 시간을 받아 카드 자세를 돌려주는 함수**로 만들었습니다.

```csharp
// Component/Celebration/IWinShow.cs (요지)
public interface IWinShow
{
    float Duration { get; }
    IReadOnlyList<ShowSound> Sounds { get; }

    CardPose CardAt(int flyer, float time);
    EmblemPose EmblemAt(float time);
    void AddLight(float time, List<Spark> behindCards, List<Spark> inFrontOfCards);
}
```

<figure class="project-clip">
  <video controls muted loop playsinline preload="none" width="540" height="960" poster="/assets/portfolio/solitaire/video/ko/win-celebration.jpg" aria-label="승리 연출과 승리 패널, v0.0.21 웹 빌드에서 녹화">
    <source src="/assets/portfolio/solitaire/video/ko/win-celebration.mp4" type="video/mp4">
  </video>
  <figcaption>v0.0.21 웹 빌드에서 녹화: 자동 완성 → 카드 불꽃놀이 → 승리 패널.</figcaption>
</figure>

무대(`WinCelebrationStage`)는 그 결과를 그리기만 합니다. 그래서 EditMode 테스트가 플레이 모드 없이 원하는 순간의 자세를 확인할 수 있고, 시드를 고정하면 같은 장면을 다시 뽑을 수 있습니다. 카드 테이블에 의존하지 않아 다섯 모드가 같은 연출을 씁니다.

## Addressables: 선택 자산을 Gateway 뒤로 숨기기

카드 스킨 · 테이블 테마 · 다국어 문자열 테이블처럼 **선택적·언어별로만 필요한 자산**은 처음부터 메모리에 들고 있을 이유가 없습니다. Addressables(2.4)로 자산 그룹을 도메인 단위로 쪼개고, 게임 코드는 그 위에 얇은 Gateway 인터페이스만 쓰게 했습니다.

### 자산 그룹 분리

도메인이 다른 자산을 한 번들에 묶지 않은 덕에, 사용자가 한 가지 스킨만 적용할 때 다른 스킨을 로드하지 않습니다. 로케일도 같은 방식 — 한국어 사용자가 영어 테이블을 메모리에 들고 있을 이유가 없습니다.

- **Skins-Local** — 앱에 포함되는 카드 스킨(`skin/classic`, `skin/rubi`) · 라벨 `skin`
- **Skins-Remote** — CDN에서 받는 카드 스킨(`skin/plain`) · 라벨 `skin`
- **Tables-Local / Tables-Remote** — 테이블 테마(기본 펠트는 로컬, 셰이더 펠트는 원격)
- **Localization-Locales** — 영어 · 한국어 · Pseudo
- **Localization-String-Tables-English / -Korean** — UI · Achievements · Share 테이블. `Preload` 라벨로 선택된 언어의 테이블을 선로드
- **Localization-Assets-Shared** — 전 언어 공유 폰트 · 텍스처
- **Default Local Group** — 폴백

### 게임 코드는 Gateway만 본다

`AssetReferenceT<CardSpriteSet>`를 인스펙터에서 지정해 두고, **Addressables의 모든 API를 게이트웨이가 흡수**합니다. Service 레이어는 `LoadAsync(reference) / Release(reference)` 두 개만 봅니다.

```csharp
// Gateway/Skin/AddressableSkinAssetGateway.cs
public class AddressableSkinAssetGateway : ISkinAssetGateway
{
    private readonly Dictionary<CardSpriteSetReference,
        AsyncOperationHandle<CardSpriteSet>> handles = new();

    public async UniTask<CardSpriteSet> LoadAsync(CardSpriteSetReference reference)
    {
        // 같은 reference에 대한 중복 호출은 진행 중인 핸들을 공유한다.
        // LoadAssetAsync의 "already loaded" 에러도 막고,
        // 미완료 시점에 reference.Asset(null)이 노출되는 사고도 막는다.
        if (handles.TryGetValue(reference, out var existing))
            return await existing.ToUniTask();

        var handle = reference.LoadAssetAsync<CardSpriteSet>();
        handles[reference] = handle;
        try
        {
            return await handle.ToUniTask();
        }
        catch
        {
            // 실패 시엔 캐시 항목과 내부 핸들을 같이 푼다.
            // 그래야 재시도가 반쯤 로드된 상태에 막히지 않는다.
            handles.Remove(reference);
            reference.ReleaseAsset();
            throw;
        }
    }

    public void Release(CardSpriteSetReference reference)
    {
        if (!handles.Remove(reference)) return;
        reference.ReleaseAsset();
    }
}
```

세 가지 디테일이 들어 있습니다:

- **In-flight 핸들 공유** — 같은 자산에 대한 동시 요청이 와도 하나의 핸들만 발급. 두 번 `LoadAssetAsync`로 메모리 누수나 "already loaded" 에러를 만들지 않습니다.
- **실패 시 자체 정리** — `catch`에서 캐시와 내부 핸들을 같이 풀어, 재시도가 깨끗한 상태에서 다시 시작합니다.
- **명시적 Release** — Service 레이어가 스킨을 바꿀 때 이전 스킨을 명시적으로 풀어야 자산이 GC됩니다. Addressables는 참조 카운트 기반이라 이걸 잊으면 그대로 누수입니다.

### 로컬라이즈도 같은 길로

`com.unity.localization`이 내부적으로 String Table을 Addressables로 가져오도록 설정돼 있어, 같은 라이프사이클을 공유합니다. 로케일마다 그룹을 나누고 `Preload` 라벨을 붙여, 선택된 언어의 테이블만 시작할 때 미리 올립니다. 첫 화면에서 문자열이 늦게 뜨지 않으면서 쓰지 않는 언어는 메모리에 올라오지 않습니다.

### 로컬에서 원격으로: 게임 코드는 그대로

처음에는 모든 번들을 앱에 넣어 배포했고, 스킨 하나를 추가할 때마다 스토어 심사를 다시 거쳐야 했습니다. 지금은 원격 그룹으로 나눈 스킨을 **Cloudflare R2 CDN**에서 받습니다. 테이블 테마도 같은 구조로 준비해 두었습니다. 게임 코드가 Gateway만 보고 있었기 때문에 위의 스킨 로딩 코드는 한 줄도 바꾸지 않고 전환했습니다.

- **스토어 재배포 없는 갱신** — 앱은 시작할 때 수십 바이트짜리 카탈로그 해시만 확인하고, 바뀐 번들만 받습니다. 배포된 릴리스의 content state를 기준으로 변경분만 올리는 전용 워크플로(`content-update.yml`)를 두었습니다.
- **저장된 스킨을 못 받을 때** — 오프라인으로 시작해 원격 스킨을 불러오지 못하면 앱에 포함된 기본 스킨으로 시작합니다. 사용자의 선택은 지우지 않아 다음 온라인 실행에서 돌아옵니다.
- **멈춘 네트워크** — Addressables 2.4.1은 바이너리 카탈로그 다운로드에 타임아웃을 걸지 않아, 응답 없는 네트워크에서 앱 시작이 끝나지 않을 수 있었습니다. 요청 훅으로 전체 시간 상한을 걸었습니다.
- **테스트 빌드 격리** — 테스트 빌드가 라이브 카탈로그를 받아 CRC 불일치로 문자열이 모두 깨진 일이 있었습니다. 카탈로그 이름은 플레이어 버전에서 나오므로, 배포 빌드가 아니면 버전에 `-ci.<run id>`나 `-dev`를 붙여 라이브 카탈로그와 섞이지 않게 했습니다.

## 스크린샷 & 트레일러

<div class="shot-grid">
  <a href="/assets/portfolio/solitaire/screenshots/ko/02-lobby.png"><img src="/assets/portfolio/solitaire/screenshots/ko/02-lobby.png" alt="로비 화면" width="1080" height="2400" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/ko/01-klondike.png"><img src="/assets/portfolio/solitaire/screenshots/ko/01-klondike.png" alt="클론다이크 진행" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/ko/03-spider.jpg"><img src="/assets/portfolio/solitaire/screenshots/ko/03-spider.jpg" alt="스파이더 진행" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/ko/04-pyramid.jpg"><img src="/assets/portfolio/solitaire/screenshots/ko/04-pyramid.jpg" alt="피라미드 진행" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/ko/05-tripeaks.jpg"><img src="/assets/portfolio/solitaire/screenshots/ko/05-tripeaks.jpg" alt="트라이픽스 진행" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/ko/06-daily.png"><img src="/assets/portfolio/solitaire/screenshots/ko/06-daily.png" alt="데일리 챌린지 결과" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/ko/07-win.png"><img src="/assets/portfolio/solitaire/screenshots/ko/07-win.png" alt="딜 코드와 공유 버튼이 있는 승리 패널" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/ko/08-stats.png"><img src="/assets/portfolio/solitaire/screenshots/ko/08-stats.png" alt="통계 화면" width="1080" height="2400" loading="lazy"></a>
</div>

<ul class="video-grid">
  <li class="video-card">
    <a href="https://www.youtube.com/watch?v=_CiqN99N1tc" target="_blank" rel="noopener">
      <span class="video-card__thumb">
        <img src="https://img.youtube.com/vi/_CiqN99N1tc/hqdefault.jpg" alt="Mangru Solitaire 트레일러" loading="lazy">
        <span class="video-card__play" aria-hidden="true">▶</span>
      </span>
      <span class="video-card__meta">
        <span class="video-card__title">공식 트레일러</span>
        <span class="video-card__company">YouTube · Studio Mangru</span>
      </span>
    </a>
  </li>
</ul>

## 최근 업데이트 (v0.0.17 – v0.0.21)

- **너그러운 카드 드롭** — 포인터 위치 대신, 끌고 있는 카드가 덮은 면적으로 대상 더미를 고릅니다. 많이 겹친 순서로 규칙을 확인해 처음 허용되는 곳에 놓습니다.
- **덱이 남아도 자동 완성** — 카드가 모두 앞면이면 남은 덱까지 포함해 끝까지 시뮬레이션하고, 실제로 끝낼 수 있을 때만 자동 완성을 시작합니다. 테스트 플레이어의 제보에서 나온 개선입니다.
- **데일리 알림** — 사용자가 켠 경우에만, 그날의 판을 아직 못 깬 저녁에 로컬 알림을 보냅니다(Android). 7일치만 예약해 오래 쉬는 사용자에게 계속 보내지 않습니다.
- **마지막 수 집계 수정** — 승리 판정이 수 기록보다 먼저 일어나 마지막 수가 통계에서 빠졌습니다. `MoveRunner`가 테이블 변경 → 기록 → 판정 순서를 한곳에서 보장하도록 바꿨습니다.
- **루비 스킨 · 접는 화면 대응** — 세 번째 카드 스킨과 스킨 선택 화면을 추가하고, 정사각형에 가까운 폴더블 화면에 UI를 맞췄습니다.

## 테스트 & CI/CD

- **EditMode 테스트 110+ 파일, 1,200+ 케이스** — 합법 수 판정, 힌트 정렬, 자동 완성, 점수, 통계, 모드별 솔버·스코어러·레이아웃에 더해 딥링크 파싱, 승리 연출의 자세, 프리팹 연결까지 NUnit으로 검증합니다.
- **GitHub Actions (self-hosted macOS)** — 모든 PR에서 `test.yml`이 EditMode 테스트를, `build.yml`이 Android 빌드를 검증합니다. `v*` 태그를 푸시하면 `release.yml`이 태그와 앱 버전이 같은지 확인한 뒤 Addressables를 R2에 올리고, 서명한 AAB를 Play Console 내부 트랙에, WebGL 빌드를 itch.io에 배포합니다.
- **릴리스 노트 자동 생성** — Play Console API로 버전 코드를 조회하고, 머지된 PR에서 changelog를 만들어 빌드 추적과 릴리스 메모를 코드 변화와 일치시킵니다.
- **Gemini 기반 자동화** — PR 리뷰·이슈 트리아지 등을 보조하는 Gemini 워크플로우 5종을 CI에 두어, 반복적인 리뷰·분류 작업을 줄였습니다.

## 설계에서 의식적으로 한 선택들

- **핵심 게임 로직은 동기/순수 C#** — 차례 기반 카드 게임은 비동기를 강제할 이유가 없습니다. R3·UniTask는 UI·네트워크·저장소 같은 경계 계층에서만 쓰고, 보드 로직은 동기적으로 유지해 재현성과 디버깅 가능성을 확보했습니다.
- **컨텐츠는 데이터, 규칙은 코드** — 룰셋이나 점수표는 ScriptableObject(Data)로, 규칙 해석은 Service의 Strategy 구현으로 분리되어 있어, 디자이너가 코드 빌드 없이 튜닝할 수 있습니다.
- **DI 스코프는 두 단계** — 앱 전역 스코프 하나와 씬마다 스코프 하나만 둡니다. 스킨·통계처럼 씬을 넘나드는 상태는 App에, 게임 한 판의 상태는 Ingame 씬에 묶여 씬과 함께 사라집니다. 게임 규모상 그 이상은 복잡성만 추가합니다.

## 직접 플레이해보기

위의 **Google Play** / **itch.io** 버튼으로 설치·플레이할 수 있습니다. **GitHub**에는 v0.0.21 기준 C# 소스와 테스트의 공개 미러가 있습니다. 서드파티 SDK와 바이너리 에셋은 빠져 있어, 빌드용이 아니라 읽기용입니다.
