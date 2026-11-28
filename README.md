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

On startup, Behead Browser reads the real version and OS metadata from your installed Chrome binary and removes HeadlessChrome.

It sends that metadata through the Chrome DevTools Protocol before scripts run. Every page, popup, sandboxed iframe, and background worker gets the same identity without JavaScript injection.

It sets a standard 1920x1080 desktop screen with a taskbar and visible scrollbars. When the host has a graphics card, it uses the real GPU instead of software graphics (SwiftShader).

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

`bun run bench` runs visible Patchright, stock headless Patchright, and headless Behead Browser against CreepJS, SannySoft, and Cloudflare Turnstile. It fails with an error if headless Behead Browser scores any worse than visible Patchright.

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

The `main` branch uses your machine's real operating system and graphics card. If you run on a Linux server without a graphics card, or need each session to look like a different computer, switch to the [`cloak`](https://github.com/Vuln-Inc/behead-browser/tree/cloak) branch.

It pairs Patchright with the CloakBrowser Chromium binary to spoof real graphics cards, CPU core counts, and RAM from a seed number, with canvas and audio noise turned off by default so CreepJS still reports zero lies.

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
