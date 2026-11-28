<div align="center">
  <img src="./logo.svg" alt="Behead Browser" width="180" />
  <summary><h1>Behead Browser</h1></summary>
  <sup>by <b>vuln.industries</b></sup>
</div>

---

<p align="center">
  Headless Chromium wrapper for <a href="https://github.com/Kaliiiiiiiiii-Vinyzu/patchright">Patchright</a> that matches headed Patchright in detector tests without Xvfb. See the <a href="https://github.com/Vuln-Inc/behead-browser/tree/cloak"><code>cloak</code></a> branch for hardware and GPU spoofing.
</p>

---

## Headless Leaks in Stock Patchright

Stock Patchright in `headless: true` does not send `Runtime.enable`, but Chromium still leaks three headless signals:

1. `HeadlessChrome` appears in `navigator.userAgent`, `sec-ch-ua` headers, `navigator.userAgentData` (`brands` and `fullVersionList`), and worker scopes (`Worker`, `SharedWorker`, `ServiceWorker`). If you pass `--user-agent` on the command line, Chromium blanks out high-entropy Client Hints in workers and sandboxed iframes (`<iframe sandbox="allow-scripts">`).
2. Headless Chromium falls back to software `SwiftShader` rendering for WebGL (`hasSwiftShader: true`) even on a host with a physical GPU, unless hardware GPU flags are set and `--enable-unsafe-swiftshader` is removed.
3. Headless Chromium uses an `800x600` screen with `availHeight === height` (`noTaskbar: true`) and adds `--hide-scrollbars`.

## What Behead Browser Does

Behead Browser fixes these three signals without Xvfb, `addInitScript` injection, or prototype changes:

- Reads the real browser version, OS, architecture, bitness, form factors, and Client Hints from the installed Chromium binary once per process on a local loopback origin. Uses the host kernel version if `platformVersion` is empty on rolling Linux distributions.
- Uses browser and page CDP `Target.setAutoAttach` listeners to apply `Emulation.setUserAgentOverride` before scripts run in pages, popups, sandboxed iframes, dedicated workers, shared workers, and service workers (including cached service workers in reopened persistent profiles).
- Passes `--screen-info={1920x1080 workAreaBottom=40}` and `--window-size=1920,1040`, removes `--hide-scrollbars`, and sets `viewport: null` by default.
- On hosts with a GPU device, passes `--enable-gpu` and `--ignore-gpu-blocklist` and removes `--enable-unsafe-swiftshader`.

## Branches

- `main`: Wraps stock Patchright Chromium and keeps the native host hardware and OS. Matches headed Patchright (`headless: false`) on the same host (`0% headless`, `0% stealth`, `0 lies`, `hasSwiftShader: false`, `noTaskbar: false`, `0` SannySoft failures).
- [`cloak`](https://github.com/Vuln-Inc/behead-browser/tree/cloak): Runs the CloakBrowser Chromium binary through Patchright for Linux servers without a GPU or sessions that need hardware rotation. Spoofs hardware GPUs (`RTX 4070 SUPER`, `RTX 3070`, `RTX 3050 Ti`), CPU cores, and RAM from `fingerprintSeed`. Sets `fingerprintNoise: false` by default (`0 lies` and `25% likeHeadlessRating` on CreepJS, `0` SannySoft failures).

## Detector Benchmark

Run `bun run bench` (`src/bench.ts`) to test headed Patchright, headless Patchright, and Behead Browser against CreepJS, SannySoft, and Cloudflare Turnstile. The script throws an error if Behead Browser differs from headed Patchright on any metric.

| Metric / Detector | Stock Playwright (Headless) | Puppeteer-Extra-Stealth (Headless) | Patchright (Headless) | CloakBrowser (Headless) | Patchright (Headed Baseline) | Behead (`main` Headless) | Behead ([`cloak`](https://github.com/Vuln-Inc/behead-browser/tree/cloak) Headless) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CDP `Runtime.enable` | Sent | Sent | Not sent | Sent (`playwright-core`) | Not sent | Not sent | Not sent |
| CreepJS `headlessRating` | `100%` | `38%+` | `67%` | `0%` | `0%` | `0%` | `0%` |
| CreepJS `stealthRating` | `0%` | `40%+` (JS proxies) | `0%` | `0%` | `0%` | `0%` | `0%` |
| CreepJS `likeHeadlessRating` | `69%+` | `56%+` | `50%` | `31%` (`hasVvpScreenRes`) | `38%` (Linux desktop) | `38%` | `25%` (Windows profile) |
| CreepJS `hasSwiftShader` | `true` | `true` | `true` | `false` | `false` | `false` | `false` (no GPU needed) |
| CreepJS `noTaskbar` | `true` | `true` | `true` (`800x600`) | `false` | `false` | `false` | `false` |
| CreepJS `liesCount` | `0` | `12+` | `0` | `5` (Canvas/Audio/Rects) | `0` | `0` | `0` (default) |
| Worker Client Hints | `HeadlessChrome` | Blank or mismatched | `HeadlessChrome` | Populated | Populated | Populated | Populated |
| SannySoft Failed Checks | `5` | `1` (`SwiftShader`) | `4` (`HeadlessChrome` + `SwiftShader`) | `0` | `0` | `0` | `0` |
| Cloudflare Turnstile (`cf_clearance`) | Fails | Fails | Passes | Passes | Passes | Passes | Passes |

## Setup

```bash
bun install
bunx patchright install chromium
bun test
bun run bench
```

## Usage

```ts
import { launchBeheadBrowser, launchPersistentBeheadSession } from "./src/index.js"

const browser = await launchBeheadBrowser({
  proxy: { server: "http://127.0.0.1:8080" },
})
const session = await browser.newSession()
const page = await session.newPage()
await page.goto("https://example.com")
await browser.close()

const persistent = await launchPersistentBeheadSession("./user-data")
const persistentPage = await persistent.newPage()
await persistent.close()
```

### Hardware Spoofing (`cloak` branch)

```bash
git checkout cloak && bun install
```

```ts
import { launchBeheadBrowser } from "./src/index.js"

const browser = await launchBeheadBrowser({
  fingerprintSeed: 55123,
  timezone: "America/New_York",
  locale: "en-US",
})
```
