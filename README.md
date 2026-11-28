<div align="center">
  <img src="./logo.svg" alt="Behead Browser" width="180" />
  <summary><h1>Behead Browser</h1></summary>
  <sup>by <b>vuln.industries</b></sup>
</div>

---

<p align="center">
  Headless Chromium wrapper for <a href="https://github.com/Kaliiiiiiiiii-Vinyzu/patchright">Patchright</a> that matches headed Patchright in detector tests without Xvfb. See the <a href="https://github.com/Vuln-Inc/behead-browser/tree/cloak">cloak</a> branch for hardware and GPU spoofing.
</p>

---

## Headless Leaks in Stock Patchright

Stock Patchright in headless mode avoids the CDP Runtime.enable leak, but Chromium still exposes three headless signals:

1. HeadlessChrome appears in the User-Agent string, Client Hints headers, brand lists, and worker scopes. Setting a custom User-Agent flag on the command line blanks out high-entropy Client Hints in workers and sandboxed iframes.
2. Headless Chromium falls back to SwiftShader software WebGL even when the host has a physical GPU.
3. Headless Chromium defaults to an 800x600 screen with no taskbar area and hides scrollbars.

## What Behead Browser Does

Behead Browser fixes these signals without Xvfb, init script injection, or prototype overrides:

- Reads the real browser version, OS, architecture, and Client Hints from the installed Chromium binary once per process on localhost.
- Propagates the cleaned User-Agent and Client Hints through CDP before scripts execute in pages, popups, sandboxed iframes, dedicated workers, shared workers, and service workers, including persistent profiles.
- Restores standard desktop screen geometry, taskbar area, and scrollbars, and uses the host GPU for WebGL when available.

## Branches

- `main`: Wraps stock Patchright Chromium and keeps the native host hardware and OS. Matches headed Patchright on the same host.
- [`cloak`](https://github.com/Vuln-Inc/behead-browser/tree/cloak): Runs the CloakBrowser Chromium binary through Patchright for Linux servers without a GPU or sessions that need hardware rotation. Spoofs hardware GPUs, CPU cores, and RAM from a seed, with canvas and audio noise off by default.

## Detector Benchmark

Run `bun run bench` to test headed Patchright, headless Patchright, and Behead Browser against CreepJS, SannySoft, and Cloudflare Turnstile. The script exits with an error if headless Behead Browser differs from headed Patchright on any metric.

| Metric | Playwright | Puppeteer Stealth | Patchright | CloakBrowser | Patchright (Headed) | Behead (main) | Behead ([cloak](https://github.com/Vuln-Inc/behead-browser/tree/cloak)) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| CDP Runtime.enable | Sent | Sent | Not sent | Sent | Not sent | Not sent | Not sent |
| CreepJS Headless | 100% | 38%+ | 67% | 0% | 0% | 0% | 0% |
| CreepJS Stealth | 0% | 40%+ | 0% | 0% | 0% | 0% | 0% |
| CreepJS Like-Headless | 69%+ | 56%+ | 50% | 31% | 38% (Linux) | 38% | 25% (Windows) |
| SwiftShader WebGL | Yes | Yes | Yes | No | No | No | No (no GPU) |
| Missing Taskbar | Yes | Yes | Yes | No | No | No | No |
| CreepJS Lies | 0 | 12+ | 0 | 5 | 0 | 0 | 0 |
| Worker Client Hints | HeadlessChrome | Blank | HeadlessChrome | Populated | Populated | Populated | Populated |
| SannySoft Failures | 5 | 1 | 4 | 0 | 0 | 0 | 0 |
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

### Hardware Spoofing (cloak branch)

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
