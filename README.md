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

Stock Patchright in headless mode avoids `Runtime.enable`, but Chromium still leaks three signals:

1. `HeadlessChrome` appears in the User-Agent string, `sec-ch-ua` headers, `userAgentData` brand lists, and worker scopes. Passing `--user-agent` on the command line blanks out high-entropy Client Hints in workers and sandboxed iframes (`sandbox="allow-scripts"`).
2. Headless Chromium falls back to SwiftShader software rendering for WebGL even when the host has a physical GPU.
3. Headless Chromium defaults to an 800x600 screen with no taskbar area (`availHeight === height`) and passes `--hide-scrollbars`.

## What Behead Browser Does

Behead Browser fixes these signals without Xvfb, `addInitScript`, or prototype overrides:

- Probes the installed Chromium binary once per process on localhost to read the real version, OS, architecture, bitness, form factors, and Client Hints. Falls back to the host kernel version when `platformVersion` is empty on rolling Linux distributions.
- Attaches browser and page CDP `Target.setAutoAttach` listeners to apply `Emulation.setUserAgentOverride` before scripts run in pages, popups, sandboxed iframes, dedicated workers, shared workers, and service workers, including cached service workers in persistent profiles.
- Sets desktop screen geometry (`--screen-info={1920x1080 workAreaBottom=40}`, `--window-size=1920,1040`), removes `--hide-scrollbars`, and defaults to `viewport: null`.
- On hosts with a GPU device, passes `--enable-gpu` and `--ignore-gpu-blocklist` and removes `--enable-unsafe-swiftshader`.

## Branches

- `main`: Wraps stock Patchright Chromium and keeps the native host hardware and OS. Matches headed Patchright on the same host.
- [`cloak`](https://github.com/Vuln-Inc/behead-browser/tree/cloak): Runs the CloakBrowser Chromium binary through Patchright for Linux servers without a GPU or sessions that need hardware rotation. Spoofs hardware GPUs (RTX 4070 SUPER, RTX 3070, RTX 3050 Ti), CPU cores, and RAM from `fingerprintSeed`, with `fingerprintNoise: false` by default.

## Detector Benchmark

Run `bun run bench` (`src/bench.ts`) to test headed Patchright, headless Patchright, and Behead Browser against CreepJS, SannySoft, and Cloudflare Turnstile. The script throws an error if Behead Browser differs from headed Patchright on any metric.

| Metric | Playwright | Puppeteer Stealth | Patchright | CloakBrowser | Patchright (Headed) | Behead (`main`) | Behead ([`cloak`](https://github.com/Vuln-Inc/behead-browser/tree/cloak)) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CDP `Runtime.enable` | Sent | Sent | Not sent | Sent | Not sent | Not sent | Not sent |
| CreepJS `headlessRating` | 100% | 38%+ | 67% | 0% | 0% | 0% | 0% |
| CreepJS `stealthRating` | 0% | 40%+ | 0% | 0% | 0% | 0% | 0% |
| CreepJS `likeHeadlessRating` | 69%+ | 56%+ | 50% | 31% | 38% (Linux) | 38% | 25% (Windows) |
| CreepJS `hasSwiftShader` | true | true | true | false | false | false | false (no GPU) |
| CreepJS `noTaskbar` | true | true | true | false | false | false | false |
| CreepJS `liesCount` | 0 | 12+ | 0 | 5 | 0 | 0 | 0 |
| Worker Client Hints | HeadlessChrome | Blank | HeadlessChrome | Populated | Populated | Populated | Populated |
| SannySoft Failed Checks | 5 | 1 | 4 | 0 | 0 | 0 | 0 |
| Cloudflare Turnstile | Fails | Fails | Passes | Passes | Passes | Passes | Passes |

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
