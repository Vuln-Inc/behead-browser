<div align="center">
  <img src="./logo.svg" alt="Behead Browser" width="180" />
  <summary><h1>Behead Browser</h1></summary>
  <sup>by <b>vuln.industries</b></sup>
</div>

---

<p align="center">
  Run headless Chrome on <a href="https://github.com/Kaliiiiiiiiii-Vinyzu/patchright">Patchright</a> and pass bot detectors the same as a visible Chrome window, without running a virtual screen (Xvfb).
</p>

---

Patchright hides Playwright's automation hooks, but headless Chrome still gets flagged. Sites catch HeadlessChrome in background workers and sandboxed iframes, or spot the default headless screen and software graphics.

Behead Browser fixes those tells at launch. It reads the clean version and OS strings from Patchright's Chromium binary and applies them to every tab and worker so detectors see a real browser instead of HeadlessChrome. It sets a desktop screen with a taskbar and enables hardware WebGL so display and graphics checks pass.

## Quick Start

Install dependencies and Chrome:

```bash
bun install
bunx patchright install chromium
```

Launch a browser session:

```ts
import { launchBeheadBrowser, launchPersistentBeheadSession } from "./src/index.js"

const browser = await launchBeheadBrowser({
  proxy: { server: "http://127.0.0.1:8080" }, // optional
})
const session = await browser.newSession()
const page = await session.newPage()
await page.goto("https://example.com")
await browser.close()

// Or keep cookies and login state on disk
const persistent = await launchPersistentBeheadSession("./user-data")
const savedPage = await persistent.newPage()
await persistent.close()
```

Run `bun test` for local checks, or `bun run bench` to test against live detectors.

## Benchmark

`bun run bench` compares visible Patchright and headless Behead Browser against live bot detectors. It exits with an error if headless Behead Browser scores worse than visible Patchright.

| Check | Playwright | Puppeteer Stealth | Patchright | CloakBrowser | Patchright (Visible) | Behead (main) | Behead ([cloak](https://github.com/Vuln-Inc/behead-browser/tree/cloak)) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| DevTools leak (Runtime.enable) | Leaked | Leaked | Clean | Leaked | Clean | Clean | Clean |
| CreepJS Headless score | 100% | 38%+ | 67% | 0% | 0% | 0% | 0% |
| CreepJS Stealth score | 0% | 40%+ | 0% | 0% | 0% | 0% | 0% |
| CreepJS Like-Headless score | 69%+ | 56%+ | 50% | 31% | 38% (Linux) | 38% | 25% (Windows) |
| Software graphics (SwiftShader) | Yes | Yes | Yes | No | No | No | No (no GPU needed) |
| Missing taskbar | Yes | Yes | Yes | No | No | No | No |
| CreepJS Lies | 0 | 12+ | 0 | 5 | 0 | 0 | 0 |
| Worker browser metadata | HeadlessChrome | Blank | HeadlessChrome | Populated | Populated | Populated | Populated |
| SannySoft failed checks | 5 | 1 | 4 | 0 | 0 | 0 | 0 |
| Cloudflare Turnstile | Fails | Fails | Passes | Passes | Passes | Passes | Passes |

## Hardware Spoofing (cloak branch)

The `main` branch uses your real machine's OS and graphics card. If you run on a Linux server with no GPU, or need each session to look like a different computer, use the [`cloak`](https://github.com/Vuln-Inc/behead-browser/tree/cloak) branch.

It runs CloakBrowser's Chromium binary through Patchright to spoof the GPU and CPU from a seed, removing SwiftShader leaks on servers without a graphics card. Canvas and audio stay untouched by default so CreepJS reports 0 lies.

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
