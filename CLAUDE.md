# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Jellyfin 10.11 server plugin ("Random Reel") that picks a random video from a library or
playlist and plays it from a random timestamp for a fixed number of minutes, then auto-advances.
The plugin ships two things: a small REST API and a self-contained TV web app embedded in the DLL.

## Build and deploy

No local .NET SDK is required — everything builds inside a container.

```bash
./deploy.sh
```

`deploy.sh` builds Release inside `mcr.microsoft.com/dotnet/sdk:9.0`, copies the DLL plus
`meta.json` into `dist/`, and restarts the `jellyfin-shuffle-dev` container if it is running
(`dist/` is bind-mounted at `/config/plugins/RandomReel`). Pass `--debug` for a Debug build.
Start the dev server first with `docker compose up -d`; Jellyfin then runs on
http://localhost:8096.

Build only, without touching Docker Compose:

```bash
docker run --rm -v "$(pwd)":/src -w /src mcr.microsoft.com/dotnet/sdk:9.0 dotnet build Jellyfin.Plugin.RandomReel/Jellyfin.Plugin.RandomReel.csproj -c Release --nologo -v quiet
```

Always target the `.csproj`, not a `.sln` — see "Repo layout gotchas".

There is **no test project and no test runner**. `.github/workflows/{build,test}.yaml` delegate to
`jellyfin/jellyfin-meta-plugins` reusable workflows; local verification means building, deploying,
and exercising the app in a browser.

### The build is strict

`TreatWarningsAsErrors`, `AnalysisMode=AllEnabledByDefault`, `GenerateDocumentationFile`, StyleCop,
SerilogAnalyzer and MultithreadingAnalyzer are all on, with `../jellyfin.ruleset` applied. In
practice this means new code will not compile unless every public member has an XML doc comment
(`<summary>`, `<param>`, `<returns>`), log messages are static templates (CA2254), and anything
culture-sensitive passes an `IFormatProvider` (CA1305). Match the existing files' doc-comment
style rather than adding docs as an afterthought.

### Editing the TV app requires a rebuild

`Web/tvapp.html` and `Configuration/configPage.html` are `EmbeddedResource` entries in the csproj,
read out of the assembly at request time. There is no static file serving and no hot reload — every
HTML change needs `./deploy.sh` and a Jellyfin restart.

## Architecture

### Server side — `Jellyfin.Plugin.RandomReel/Api/`

Two controllers, both routed under `[Route("RandomReel")]`:

- `ShuffleController` — `GET /RandomReel/Next` (`[Authorize]`) and `POST /RandomReel/Session/Reset`.
- `InjectController` — `GET /RandomReel/app` (`[AllowAnonymous]`, so a TV browser can reach the
  login screen with no Jellyfin session) returns `tvapp.html` from the embedded resources.

`GetNext` is the whole of the selection logic:

1. `ILibraryManager.GetItemList` with `ParentId = folderId`, recursive, filtered to
   `Movie`/`Episode`/`Video` with a non-zero `RunTimeTicks`.
2. **Playlist fallback** — playlists hold their entries as `Folder.LinkedChildren`, not as children,
   so a zero-result query is retried by resolving each `LinkedChild.ItemId`. Keep this path when
   touching the query; playlist support depends on it.
3. Session dedup — a `static ConcurrentDictionary<string, HashSet<Guid>>` keyed
   `"{sessionId ?? "default"}:{folderId}"` tracks played item ids. Skipped entirely when
   `AllowRepeatsInSession` is set; cleared and restarted when the pool empties. State is in-memory
   and dies with the server process. The TV app currently never sends `sessionId`, so all its
   clients share the `default:` bucket.
4. Random start position inside `[EdgeExclusion, total - EdgeExclusion - clipDuration]`, falling
   back to 0 when the file is shorter than those margins. `durationMinutes` from the query string
   overrides `PlaybackDurationMinutes` from config.

Everything is in ticks (`TicksPerMinute = 600_000_000`); `ShuffleNextResponse` carries
`StartPositionTicks`, `PlaybackDurationTicks`, `TotalDurationTicks` and `RemainingInPool`.
Jellyfin serializes responses camelCase, so the client reads both casings defensively.

### Client side — `Jellyfin.Plugin.RandomReel/Web/tvapp.html`

One 580-line file: inline CSS, three absolutely-positioned screens (`#loginScreen`,
`#pickerScreen`, `#playerScreen`) toggled by `display`, and an IIFE with no framework and no build
step. Written in ES5 style (`var`, `function`, `.then`) deliberately — it has to run on LG WebOS
and Android TV browsers.

The app talks to the **standard Jellyfin API directly**, not through the plugin, for everything
except `/RandomReel/Next`:

- Auth is a hand-built `Authorization: MediaBrowser Client="…", DeviceId="…", Token="…"` header.
  Password login posts to `/Users/AuthenticateByName`; Quick Connect does
  `GET /QuickConnect/Initiate` → poll `GET /QuickConnect/Connect?Secret=` every 3s →
  `POST /Users/AuthenticateWithQuickConnect`.
- The picker merges `/Users/{id}/Views` (filtered to movies/tvshows/mixed) with
  `/Users/{id}/Items?IncludeItemTypes=Playlist`.
- Playback is the subtle part: `POST /Items/{id}/PlaybackInfo` with direct play *and* direct stream
  disabled, purely to obtain a `PlaySessionId`; the `<video>` src is then
  `/Videos/{id}/stream?PlaySessionId=…&StartTimeTicks=…`. Forcing transcoding is what makes
  Jellyfin honour the random seek offset. Don't "optimise" direct play back on without testing
  that seeking still lands correctly.
- A single 1s `setInterval` (`rr.progressTimer`) drives the progress bar, the last-30-seconds
  countdown, and auto-advance to `playNext()`. The extend button just adds to `rr.clipDurMs`.

Persisted in `localStorage`: `rrtvState` (server URL, token, userId), `rrDeviceId`, `rrDuration`,
`rrShowProgress`.

### Configuration

`PluginConfiguration` holds three settings (`PlaybackDurationMinutes`, `EdgeExclusionMinutes`,
`AllowRepeatsInSession`), edited from the dashboard via `Configuration/configPage.html` using the
`ApiClient.getPluginConfiguration` / `updatePluginConfiguration` pattern keyed on the plugin GUID
`a3a23ce9-cf03-4772-b49a-170913d6139a`.

## Repo layout gotchas

- **`Jellyfin.Plugin.Template/` is the untouched upstream scaffold** that this repo was forked
  from, still present alongside its own `Jellyfin.Plugin.Template.sln`. It is not part of the
  plugin — do not edit it, and prefer building `Jellyfin.Plugin.RandomReel.csproj` explicitly so
  the two solutions can't be confused. `.vscode/tasks.json` and `settings.json` are also upstream
  leftovers still pointing at `Jellyfin.Plugin.Template`.
- **Version lives in four files** and must be bumped together: `Directory.Build.props`,
  `Jellyfin.Plugin.RandomReel.csproj`, `build.yaml`, `meta.json`. Note `build.yaml` still declares
  `framework: net8.0` while the csproj targets `net9.0`.
- **`docker-compose.yml` has a hardcoded macOS media path** (`/Users/deppa/.../media:/media:ro`)
  that won't resolve on a Linux host — change it before `docker compose up`.
- **Stale references to the removed injection approach.** Earlier versions injected an
  `inject.js` into Jellyfin's web UI; v1.1.0 replaced that with the standalone `/RandomReel/app`
  page. `deploy.sh` still extracts and patches `index.html` with a `<script src="/RandomReel/inject.js">`
  tag for a route that no longer exists, and `configPage.html` references a `/RandomReel/logo.png`
  endpoint that was never implemented. Harmless, but don't take them as evidence of live code.

## Conventions

`.editorconfig` governs formatting: 4-space indent for C#, 2 for YAML/csproj, LF endings, file-scoped
namespaces, `System` usings first, `_camelCase` private fields.
