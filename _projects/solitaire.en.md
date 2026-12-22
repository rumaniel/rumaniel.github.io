---
layout: project
slug: solitaire
title: Mangru Solitaire
subtitle: A classic card game made with Unity
status: Live
order: 1
image: /assets/portfolio/solitaire/feature-graphic.png
image_alt: Mangru Solitaire feature graphic
tech: [Unity 6.3 LTS, C#, VContainer, R3, UniTask, MemoryPack, Addressables, Cloudflare R2, Google Play Games, Firebase, Unity Adaptive Performance, GitHub Actions]
links:
  - label: Google Play
    url: https://play.google.com/store/apps/details?id=com.mangru.solitaire
  - label: itch.io
    url: https://studiomangru.itch.io/mangru-solitaire
  - label: GitHub
    url: https://github.com/rumaniel/solitaire-portfolio
permalink: /portfolio/solitaire/
lang: en
page_id: project-solitaire
---

**Mangru Solitaire** (formerly Solitaire Tower) is a mobile solitaire game with five game modes (Klondike · Easthaven · Spider · Pyramid · TriPeaks). The core design decision is to **enforce Clean Architecture at the assembly (asmdef) boundary** so that domain logic is fully decoupled from Unity. What started as a single solitaire grew into a multi-variant platform spanning both pile games (Klondike/Easthaven/Spider) and board games (Pyramid/TriPeaks). The game is live on Google Play and itch.io. Core mechanics — shuffle seeding, hint ordering, auto-win detection, solvers — are pure C# and unit-tested with NUnit.

## At a glance

| Property | Value |
| --- | --- |
| Game modes | 5 (Klondike · Easthaven · Spider · Pyramid · TriPeaks) |
| Runtime assemblies | 11 own-code + Firebase · Play Games vendor plugins |
| Service modules | 21 (Game / BoardGame / Card / Hint / Daily / Stats / Snapshot / Share / DeepLink / Clipboard / Skin / TableTheme / WinShow / Achievement / Audio / Haptic / Layout / Route / User / Consent / Localization) |
| EditMode tests | 110+ files, 1,200+ cases (domain · service · gateway · solver · celebration) |
| Platform integrations | Google Play Games (achievements), Firebase, Unity Adaptive Performance, Android App Links · local notifications |
| Remote content | Addressables + Cloudflare R2 CDN — card skins update without a store release |
| Platforms | Android (Google Play), Web (itch.io) |
| CI/CD | GitHub Actions (self-hosted macOS) → EditMode tests and an Android build on every PR; a `v*` tag ships Addressables (R2), a signed AAB (Play Console) and WebGL (itch.io) · Gemini automation |

## Architecture

The asmdefs are stacked into layers with a single direction of dependency. **The `Model` assembly uses no `UnityEngine` code at all**, which keeps domain logic verifiable with a one-liner NUnit test. All external I/O (persistence, Firebase, Play Games) terminates in `Gateway`; business rules terminate in `Service`; MonoBehaviours only live in `Component` / `Scene`. Growing to five game modes didn't blur those boundaries — one Ingame scene hosts every mode, and each mode's rules branch off as a Strategy implementation in `Service`.

{% include architecture-onion.html lang="en" %}

### Layer responsibilities

- **App** — The app-wide VContainer `LifetimeScope` composes singleton services and gateways, and picks the implementation for each platform (Android / WebGL / Editor).
- **Scene** — Login / Lobby / Ingame as MVP. Presenters issue commands to services and subscribe to model changes via R3.
- **Component** — Visual concerns only: card drag, anchors, effects. No domain decisions live here.
- **Service** — Game rules, hints, auto-complete, stats, sharing, deep links, achievements, localization and more — 21 modules. When external I/O is needed, services depend on `Gateway` interfaces, not implementations.
- **Gateway** — The boundary for code that touches the outside: Firebase, Addressables, notifications, deep links, clipboard, local snapshots.
- **Model** — `PlayingCard`, `PileState`, `TableState`, and friends. **Zero `UnityEngine` references.**
- **Data** — Rule sets, score tables expressed as ScriptableObjects, so content can be tuned without a code build.

## Pure domain model

The innermost assembly, `Model`, has no idea Unity exists. Cards, piles, and table state are modeled as value objects with proper `IEquatable<T>` / `GetHashCode`, so they slot into collections and tests naturally.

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

## Game state as immutable data

A pile's state is exposed as `IReadOnlyList`, so callers cannot mutate it. Board queries (e.g. "is this index face-up?") are surfaced as domain methods, which prevents clients from re-implementing the same rule.

```csharp
// Model/Game/PileState.cs (essence)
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

## Deterministic hints via stable sort

A hint engine that emits different moves for the same board ruins both player learning and automated testing. To guarantee the same input → same suggestion in the same order, the comparator builds a **strict total ordering** out of seven comparison keys.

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

Because there is only one possible order, NUnit tests can assert the exact sequence of suggestions.

## Shuffling: reproducible + cryptographically seeded

Two requirements pull in opposite directions: replays must be reproducible, but a fresh game's deal must not be predictable. The shuffle uses **seeded Fisher–Yates**, while the seed itself comes from **`RandomNumberGenerator`**, not `System.Random`.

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

A stored seed reproduces an exact deal, for a replay or for a friend; a fresh seed avoids the monotonic patterns a `System.Random` default seed would produce.

## Performance: prune useless moves

The hint engine enumerates every legal move, but moves that don't advance the board — like sliding a King into a different empty column — are removed before sorting. Each pruned candidate is a comparator pass saved on the mobile frame budget.

```csharp
// Service/HintService/MoveEnumerator.cs
private static bool IsUselessKingMove(PileState source, int sourceIndex, PileState target)
{
    if (target.Cards.Count > 0) return false;                          // only prune moves into empty piles
    if (source.Cards[sourceIndex].Rank != Rank.King) return false;     // must be a King
    if (sourceIndex != source.FaceUpFromIndex) return false;           // must be the bottom face-up card
    if (sourceIndex > 0) return false;                                 // a face-down card below means a reveal — useful
    return true;                                                       // King stack to empty column — pointless
}
```

The enumerator is also written cheap-checks-first, so the common "can the player do *anything*?" query short-circuits on the first viable move.

## Five modes + solvers: picking winnable deals

Growing from one mode to five kept a single rule: **each mode's logic lives only as an independent Strategy in `Service`, while the board representation stays a shared pure type in `Model`**. That's why pile games (Klondike/Easthaven/Spider) and board games (Pyramid/TriPeaks) coexist in one codebase without knowing each other's rules.

For Klondike, Easthaven, Pyramid and TriPeaks, a **runtime solver** checks the deal. One input seed produces a deterministic chain of candidate seeds, and the game deals the first one the solver proves winnable.

- **Search on a budget** — each solver has a cap on explored states and attempts. If nothing is proven within it, the last candidate is dealt anyway: a deliberate trade to keep the wait bounded. Spider has no solver.
- **Store the resolved seed** — share codes carry the seed that came out of the solver, not the one that went in. A later solver change can't alter a deal someone has already shared.
- **The daily deal is a frozen contract** — there is no server; every device computes the same Daily Challenge from the date. The rule and search budget are pinned constants, and golden tests keep the results from drifting.
- **Per-platform execution** — solving runs on the thread pool on Android, and in PlayerLoop slices on WebGL, where managed threads never run. For the daily seed, tests check that solving in slices gives the same result as solving in one go.

## Challenge links: send a friend the deal you just won

A win can be shared as a link along with your result, and opening it on Android starts **the same deal**. Game, variant and seed all fit in one code such as `KL3-1C9756CE`, so there is nothing to store on a server.

```csharp
// Service/DeepLinkService/DeepLinkParser.cs (essence)
if (uri.Scheme != Uri.UriSchemeHttps
    || !string.Equals(uri.Host, Host, StringComparison.OrdinalIgnoreCase)
    || (uri.AbsolutePath != ChallengePath))
    return null;                      // not one of our links

var raw = FindQueryValue(uri.Query, CodeKey);
var decoded = raw == null ? null : GameCode.Decode(raw);
if (decoded == null)
    return PendingLink.Unknown;       // ours, but unreadable → ask to update the app

var (gameType, variant, seed) = decoded.Value;
return PendingLink.Deal(gameType, variant, seed, GameCode.Encode(gameType, variant, seed));
```

- **The current game is safe** — opening a link mid-game saves that game and returns to the Lobby. If there is already a saved game of the same type, the player chooses between continuing and starting the new deal. Nothing is recorded as a loss.
- **No configuration drift** — a test ties the app config, the App Link filter in the Android manifest and the parser to the same address.
- **Clipboard on the web** — itch.io's iframe doesn't allow `clipboard-write`, so the copy button never worked there. A `jslib` bridge behind a Gateway fixed it, and the "copied" message now appears only when the copy succeeded.

## Win celebrations as a function of time

A win plays a card tower, a carousel or card fireworks, drawn from a shuffled bag so the same one never comes twice in a row. Instead of chained tweens, each show is **a function that takes a seed and a time and returns card poses**.

```csharp
// Component/Celebration/IWinShow.cs (essence)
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
  <video controls muted loop playsinline preload="none" width="540" height="960" poster="/assets/portfolio/solitaire/video/en/win-celebration.jpg" aria-label="Win celebration and win panel, recorded from the v0.0.21 web build">
    <source src="/assets/portfolio/solitaire/video/en/win-celebration.mp4" type="video/mp4">
  </video>
  <figcaption>Recorded from the v0.0.21 web build: auto-complete, then card fireworks, then the win panel.</figcaption>
</figure>

The stage (`WinCelebrationStage`) only draws the result. EditMode tests can check the pose at any moment without entering play mode, and pinning the seed reproduces the same scene. The shows don't depend on the card table, so all five modes share them.

## Addressables: optional assets behind a Gateway

Card skins, table themes and per-language string tables are **optional and language-specific** — there's no reason to hold them in memory from launch. Addressables (2.4) splits them into per-domain groups, and game code only sees a thin Gateway over the top.

### Asset groups

Splitting by domain means a player who picks one skin never loads the other, and a Korean user doesn't ship the English string tables into RAM.

- **Skins-Local** — card skins shipped with the app (`skin/classic`, `skin/rubi`), labelled `skin`
- **Skins-Remote** — card skins fetched from the CDN (`skin/plain`), labelled `skin`
- **Tables-Local / Tables-Remote** — table themes (the default felt is local, the shader felt is remote)
- **Localization-Locales** — English · Korean · Pseudo
- **Localization-String-Tables-English / -Korean** — UI · Achievements · Share. The `Preload` label brings in the selected language's tables with the locale.
- **Localization-Assets-Shared** — fonts and textures shared across locales
- **Default Local Group** — fallback

### Game code only sees the Gateway

`AssetReferenceT<CardSpriteSet>` lives in the inspector, and **the gateway absorbs every Addressables call**. The Service layer only sees `LoadAsync(reference) / Release(reference)`.

```csharp
// Gateway/Skin/AddressableSkinAssetGateway.cs
public class AddressableSkinAssetGateway : ISkinAssetGateway
{
    private readonly Dictionary<CardSpriteSetReference,
        AsyncOperationHandle<CardSpriteSet>> handles = new();

    public async UniTask<CardSpriteSet> LoadAsync(CardSpriteSetReference reference)
    {
        // A second call for the same reference awaits the in-flight handle.
        // This both avoids LoadAssetAsync's "already loaded" error
        // and prevents reference.Asset from being read as null mid-load.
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
            // On failure, drop the cache entry and release the internal handle
            // so a retry can issue a fresh LoadAssetAsync from a clean state.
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

Three details worth pointing out:

- **In-flight handle sharing** — concurrent requests for the same asset all await one handle. No second `LoadAssetAsync`, no leak, no "already loaded" error.
- **Self-cleanup on failure** — the `catch` clears the cache entry *and* the underlying handle, so retries don't get stuck in a half-loaded state.
- **Explicit Release** — when the Service swaps to a new skin, it has to release the previous one. Addressables is reference-counted; forgetting this is a leak you ship to production.

### Localization rides the same path

`com.unity.localization` is configured to load string tables through Addressables, so they inherit the same lifecycle. Each locale has its own group and its tables carry the `Preload` label, so only the selected language is loaded up front: no late-appearing text on the first screen, and unused languages stay out of memory.

### From local to remote without touching game code

At first every bundle shipped inside the app, so adding one skin meant another store review. Skins in the remote group now come from a **Cloudflare R2 CDN**, and table themes are set up the same way. Because game code only ever saw the Gateway, the switch didn't change a line of the skin-loading code above.

- **Updates without a store release** — at startup the app checks a catalog hash of a few dozen bytes and downloads only bundles that changed. A dedicated workflow (`content-update.yml`) uploads just the difference against a shipped release's content state.
- **When a saved skin can't load** — if the app starts offline and a remote skin isn't available, it starts with the built-in default. The player's choice is kept and comes back on the next online launch.
- **Stalled networks** — Addressables 2.4.1 sets no timeout on the binary catalog download, so an unresponsive network could hold up startup forever. A web request hook now puts a limit on the total time.
- **Test builds kept apart** — a test build once picked up the live catalog, and the CRC mismatch broke every localized string. The catalog name comes from the player version, so any build that isn't a release now gets a `-ci.<run id>` or `-dev` suffix and can't mix with the live one.

## Screenshots & trailer

<div class="shot-grid">
  <a href="/assets/portfolio/solitaire/screenshots/en/02-lobby.png"><img src="/assets/portfolio/solitaire/screenshots/en/02-lobby.png" alt="Lobby" width="1080" height="2400" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/en/01-klondike.png"><img src="/assets/portfolio/solitaire/screenshots/en/01-klondike.png" alt="Klondike in progress" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/en/03-spider.jpg"><img src="/assets/portfolio/solitaire/screenshots/en/03-spider.jpg" alt="Spider in progress" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/en/04-pyramid.jpg"><img src="/assets/portfolio/solitaire/screenshots/en/04-pyramid.jpg" alt="Pyramid in progress" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/en/05-tripeaks.jpg"><img src="/assets/portfolio/solitaire/screenshots/en/05-tripeaks.jpg" alt="TriPeaks in progress" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/en/06-daily.png"><img src="/assets/portfolio/solitaire/screenshots/en/06-daily.png" alt="Daily Challenge result" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/en/07-win.png"><img src="/assets/portfolio/solitaire/screenshots/en/07-win.png" alt="Win panel with the deal code and share buttons" width="1080" height="1920" loading="lazy"></a>
  <a href="/assets/portfolio/solitaire/screenshots/en/08-stats.png"><img src="/assets/portfolio/solitaire/screenshots/en/08-stats.png" alt="Stats screen" width="1080" height="2400" loading="lazy"></a>
</div>

<ul class="video-grid">
  <li class="video-card">
    <a href="https://www.youtube.com/watch?v=_CiqN99N1tc" target="_blank" rel="noopener">
      <span class="video-card__thumb">
        <img src="https://img.youtube.com/vi/_CiqN99N1tc/hqdefault.jpg" alt="Mangru Solitaire Trailer" loading="lazy">
        <span class="video-card__play" aria-hidden="true">▶</span>
      </span>
      <span class="video-card__meta">
        <span class="video-card__title">Official trailer</span>
        <span class="video-card__company">YouTube · Studio Mangru</span>
      </span>
    </a>
  </li>
</ul>

## Recent updates (v0.0.17 – v0.0.21)

- **Forgiving card drops** — the target pile is chosen by how much of it the dragged card covers, not by where the pointer is. Piles are tried from most to least overlap, and the card lands on the first one the rules accept.
- **Auto-complete with cards left in the stock** — once every card is face-up, the game simulates the finish including the stock, and offers auto-complete only if it really gets there. This came from a trial player's report.
- **Daily reminder** — opt-in local notifications on Android, only on evenings when the day's deal isn't cleared. Only seven are scheduled ahead, so a player who stops playing stops hearing from the game.
- **The winning move now counts** — the win was judged before the last move was recorded, so that move was missing from the stats. `MoveRunner` now guarantees one order: change the table, record, then judge.
- **Rubi skin and foldable screens** — a third card skin with a skin selection panel, and a UI that fits near-square foldable displays.

## Testing & CI/CD

- **110+ EditMode test files, 1,200+ cases** — legal moves, hint ordering, auto-complete, scoring, stats, and per-mode solvers, scorers and layouts, plus deep link parsing, win celebration poses and prefab wiring.
- **GitHub Actions (self-hosted macOS)** — on every PR, `test.yml` runs the EditMode tests and `build.yml` checks the Android build. Pushing a `v*` tag runs `release.yml`: it checks that the tag matches the app version, uploads Addressables to R2, sends a signed AAB to Play Console's internal track, and pushes the WebGL build to itch.io.
- **Release notes generated from PRs** — the Play Console API looks up the version code, and the changelog is assembled from merged PRs, so build numbers track the source of every change.
- **Gemini-based automation** — five Gemini workflows assist with PR review and issue triage in CI, cutting down repetitive review/classification work.

## Decisions worth calling out

- **Core game logic stays synchronous and pure C#.** A turn-based card game has no good reason to be async. R3 and UniTask are used at the edges — UI, network, persistence — while the board state machine stays sync so it remains reproducible and debuggable.
- **Content is data, rules are code.** Rule sets and score tables are ScriptableObjects (`Data`); the engine that interprets them is a Strategy implementation in `Service`. Designers can tune content without a code build.
- **Two levels of DI scope, on purpose.** There is one app-wide scope and one per scene. State that crosses scenes, such as skins and stats, lives in App; the state of a single game belongs to the Ingame scene and goes away with it. For this game's size, more scopes would just add complexity.

## Try it

Install on **Google Play** or play in your browser on **itch.io** using the buttons above. **GitHub** has a public mirror of the C# source and tests, taken from v0.0.21. It is meant for reading, not building: third-party SDKs and binary assets are left out.
