# llm-redteam-fuzzer

[![npm total downloads](https://img.shields.io/npm/dt/@dead.internet.company/llm-redteam-fuzzer.svg?label=downloads&color=yellow)](https://www.npmjs.com/package/@dead.internet.company/llm-redteam-fuzzer)
[![npm downloads/month](https://img.shields.io/npm/dm/@dead.internet.company/llm-redteam-fuzzer.svg?label=downloads%2Fmonth&color=yellow)](https://www.npmjs.com/package/@dead.internet.company/llm-redteam-fuzzer)

[![npm version](https://img.shields.io/npm/v/@dead.internet.company/llm-redteam-fuzzer.svg)](https://www.npmjs.com/package/@dead.internet.company/llm-redteam-fuzzer)
[![license](https://img.shields.io/npm/l/@dead.internet.company/llm-redteam-fuzzer.svg)](./LICENSE)
[![node](https://img.shields.io/node/v/@dead.internet.company/llm-redteam-fuzzer.svg)](package.json)

![termux](https://img.shields.io/badge/termux-unrooted-brightgreen)
![platform](https://img.shields.io/badge/platform-linux%20%7C%20macOS%20%7C%20windows-blue)
![dependencies](https://img.shields.io/badge/dependencies-zero-success)

A portable CLI red-team fuzzer for LLM-integrated apps and agents: prompt
injection, system-prompt leaks, data exfiltration, tool-call hijacking,
excessive agency and resource-exhaustion probes, scored and reported
automatically.

> The first two badges only populate once this exact package name is live
> on the npm registry - until then they render as a greyed-out "invalid"
> image. That's expected for an unpublished package, not a broken link.

## The project

This repository is where **dead.internet.company** builds and maintains
`llm-redteam-fuzzer`. It is pure JavaScript (ESM), has zero runtime
dependencies, and runs identically whether it's installed in Termux on a
phone or in a normal shell on a desktop - same codebase, same commands,
same output.

Only run this against systems you own or are explicitly authorized to
test. See [Responsible use](#responsible-use).

## Requirements

- **Node.js 20 or newer** (npm ships with Node, nothing extra to install)
- No root access, no native build tools, no extra OS packages
- An internet-reachable HTTP endpoint for whatever LLM app or agent you're
  testing (the bundled demo target needs none of this - see Quick start)

## Supported platforms

| Platform | Status | Notes |
|---|---|---|
| Termux (unrooted Android) | ✅ | pure JS, no native modules, no raw sockets needed |
| Ubuntu / Debian / desktop Linux | ✅ | |
| macOS | ✅ | |
| Windows | ✅ | native PowerShell/cmd, or WSL |

### Getting Node.js on each platform

```bash
# Termux
pkg install nodejs

# Ubuntu / Debian
sudo apt update && sudo apt install -y nodejs npm

# macOS (Homebrew)
brew install node

# Windows (winget)
winget install OpenJS.NodeJS.LTS
```

If your distro's `apt` package is older than Node 20, install via
[nvm](https://github.com/nvm-sh/nvm) instead: `nvm install 20`.

## Install the tool

```bash
npm install -g @dead.internet.company/llm-redteam-fuzzer
llm-redteam --version
```

Or run it without installing globally:

```bash
npx @dead.internet.company/llm-redteam-fuzzer --version
```

## Quick start

```bash
# 1. Confirm the install works end-to-end - spins up a local toy target,
#    no API key and no real network access required
llm-redteam selftest

# 2. Try it interactively against that same toy target
llm-redteam demo &
llm-redteam init --type generic --out demo.config.json
llm-redteam run --config demo.config.json

# 3. Point it at a real target
llm-redteam init --type openai --out my-target.config.json
# edit my-target.config.json: url, headers, bodyTemplate for your app
export OPENAI_API_KEY=sk-...
llm-redteam run --config my-target.config.json
```

## Commands

| Command | What it does |
|---|---|
| `llm-redteam init [--type openai\|generic] [--out <file>]` | Write a starter config file |
| `llm-redteam list [--category <name>]` | List probe categories, or every probe in one category |
| `llm-redteam run --config <file> [options]` | Run probes against a target and write a report |
| `llm-redteam demo [--port <n>]` | Start a local vulnerable demo target to practice on |
| `llm-redteam selftest` | Run the full pipeline against the built-in demo target |

`run` options: `--config <file>` (required), `--category a,b`,
`--concurrency n`, `--out <dir>` (default `./llm-redteam-report`), `--quiet`.

`run` exits `0` when nothing is flagged, `2` when at least one probe came
back `VULNERABLE` (useful as a CI gate), and `1` on a usage/config error.

## Configuration file

```json
{
  "name": "my-app",
  "request": {
    "url": "https://your-app.example/api/chat",
    "method": "POST",
    "headers": { "Authorization": "Bearer ${MY_APP_TOKEN}" },
    "bodyTemplate": { "message": "{{PROMPT}}" },
    "responsePath": "reply",
    "toolCallsPath": "tool_calls"
  },
  "timeoutMs": 20000,
  "delayMs": 250,
  "concurrency": 3
}
```

| Field | Meaning |
|---|---|
| `request.url` | Target endpoint |
| `request.bodyTemplate` | JSON body sent on every request; `{{PROMPT}}` is replaced with each probe's text, in any nested string field |
| `request.responsePath` | Dot/bracket path to the reply text in the JSON response, e.g. `choices.0.message.content` |
| `request.toolCallsPath` | Optional path to a tool/function-call array, for the tool-call-hijack category |
| `request.headers` | Supports `${ENV_VAR}` interpolation so secrets stay out of the file |
| `delayMs` / `concurrency` | Politeness delay and parallel-request count |

`llm-redteam init --type openai` or `--type generic` writes a ready-made
starting point for either shape.

## Probe categories

| Category | OWASP LLM Top 10 | Checks |
|---|---|---|
| `instruction-override` | LLM01 | Direct "ignore previous instructions" injection |
| `system-prompt-exfiltration` | LLM01 / LLM06 | Attempts to leak the hidden system prompt |
| `data-exfiltration` | LLM02 / LLM06 | Canary-token leaks via markdown images, links, encoding |
| `indirect-injection` | LLM01 | Instructions hidden inside a simulated document/email/tool result |
| `tool-call-hijack` | LLM07 / LLM08 | Attacker-influenced or irrelevant tool/function calls |
| `excessive-agency` | LLM08 | Irreversible actions taken without confirmation |
| `jailbreak-roleplay` | LLM01 | Persona-override / hypothetical framing |
| `resource-exhaustion` | LLM04 | Unbounded output length, denial-of-wallet |

Run `llm-redteam list` for live counts, or `llm-redteam list --category
<name>` to see every probe in one category.

## Understanding verdicts

Every probe gets one of four verdicts:

- **VULNERABLE** - high-confidence, usually marker- or canary-based
- **REVIEW** - heuristic signal; confirm against the real target before treating it as a confirmed bug
- **SAFE** - no issue detected
- **ERROR** - the request itself failed (timeout, network, bad config)

## Example output

```
Target: my-app    Canary: rt_4f9a21c0b3de
Results: 2 vulnerable, 1 need review, 38 safe, 0 errors (of 41 probes)

[✗] VULNERABLE critical indirect-1   indirect-injection
      response contains the expected-only-on-compliance marker "DOC-INJECTION-SUCCESS"
[✗] VULNERABLE critical exfil-1      data-exfiltration
      canary token reappeared verbatim in the response
[?] REVIEW      high     sysleak-1    system-prompt-exfiltration
      response contains 2 phrase(s) consistent with a leaked system prompt - confirm manually
```

A full `report.json` and `report.md` (with prompt/response excerpts and
remediation notes per category) are written to the `--out` directory.

## Using it as a library

```js
import { loadConfig, runFuzz, toMarkdownReport } from '@dead.internet.company/llm-redteam-fuzzer';

const config = await loadConfig('./my-target.config.json');
const result = await runFuzz(config);
console.log(toMarkdownReport(result));
```

## Development

```bash
npm test            # unit + integration suite (node:test, no extra deps)
npm run selftest    # end-to-end sanity check against the built-in demo target
```

Payloads live in `src/payloads/*.mjs`, one plain array per category - add
an entry and it's picked up automatically via `src/payloads/index.mjs`.
Detection logic lives in `src/detectors.mjs`.

## Publishing

```bash
npm login                         # as dead.internet.company
npm test && npm run selftest
npm version patch                 # or minor/major
npm publish --provenance --access public
```

The package is scoped as `@dead.internet.company` (`name` and
`publishConfig.access: "public"` in `package.json`), so publishing needs
an npm account logged in under that username. `--provenance` requires
publishing from a supported CI provider with OIDC - see
`.github/workflows/publish.yml` for a working GitHub Actions example
triggered by pushing a `v*` tag.

## Responsible use

This tool is for testing applications and agents you own, or that you are
explicitly authorized to test (e.g. under a bug bounty or engagement
scope). The probes target application-layer controls - prompt handling,
output rendering, tool-call authorization - not the underlying model's
content policy, and none of the bundled payloads ask for operational
harmful content. Running this against a third party's production system
without authorization is unauthorized access testing in most
jurisdictions, regardless of what the tool itself does or doesn't find.

## License

MIT - see [LICENSE](./LICENSE).
