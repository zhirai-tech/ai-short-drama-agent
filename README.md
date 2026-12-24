# AI Short Drama Agent

A short-drama crew inside Harness: director, writer, artist, voice, music and editor presets.

<p>
  <a href="https://zhirai.cloud/#work/ai-short-drama-agent"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> Project page: https://zhirai.cloud/#work/ai-short-drama-agent · [Releases](https://github.com/zhirai-tech/ai-short-drama-agent/releases) · [中文文档](README.zh-CN.md)

Short-drama production split into six roles and shipped as DeepSeek Harness agent presets: the director breaks work down and delegates, the other five each own one stage.

In the current snapshot only the director-to-writer channel is open. The other delegation tools are intentionally paused, but every role still works as a standalone preset.

## Features

- Six role presets: director, writer, artist, voice actor, composer, editor
- Director orchestration with named delegation tools
- Each role ships with its own skills, prompts and production rules
- Declares no model or provider; uses whatever Harness is configured with

## Requirements

| Item | Requirement |
| --- | --- |
| Platforms | DeepSeek Harness |
| Stack | DeepSeek Harness / JavaScript |
| Runtime | DeepSeek Harness (install as a local bundle) |
| Model | Provided by the existing Harness configuration; no credentials or quota sold |
| Distribution | No npm package and no versioned release yet |

## Install

1. **Clone the repository**

   ```bash
   git clone https://github.com/zhirai-tech/ai-short-drama-agent
   ```

2. **Install the bundle in Harness** — Open Plugins → Install bundle and pick this directory.

3. **Reload the profile** — Restart once when Harness asks.

4. **Verify (optional)** — The three validation scripts need a local Harness install.

   ```bash
   node scripts/validate-bundle.mjs "<Harness node_modules>"
   node scripts/compare-with-shipped.mjs
   node scripts/verify-standalone.mjs
   ```

## Usage

- Runs on: DeepSeek Harness
- The three validation scripts need a local Harness install.

## FAQ

**Q: Why can only the writer be delegated to?**

Delegation for artist, voice, composer and editor is deliberately paused in this snapshot so half-finished stages cannot run loose. They still work when selected directly.

**Q: Is there an npm package or official version?**

No. Install it as a local bundle from the repository.

## Changelog

| Version | Date |
| --- | --- |
| — | 2026-12-21 |
| — | 2026-12-05 |

Full history and assets: [Releases](https://github.com/zhirai-tech/ai-short-drama-agent/releases).

## Known issues

- Only the director → writer delegation path is open; the other roles must be invoked directly.
- No npm package and no versioned releases yet.

## License

MIT — see [LICENSE](LICENSE).

## Author & Contact

ZHIRAI Studio · <https://zhirai.cloud> · [All works](https://zhirai.cloud/#works)

## More documentation

- [STANDARD.md](STANDARD.md)
- [AGENT-ARCHITECTURE.md](AGENT-ARCHITECTURE.md)
- [agents/zhirai-director/SKILL.md](agents/zhirai-director/SKILL.md)
