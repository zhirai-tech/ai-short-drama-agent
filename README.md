[English](README.md) | [简体中文](README.zh-CN.md) | [Personal Website](https://zhirai.cloud)

# AI Short Drama Agent

A DeepSeek Harness plugin that packages six runtime agents, their orchestration and creative-stage conventions for short-drama production.

**Status:** development snapshot · **Latest release:** none yet (install from this repository)

## Contents
- Six agent presets: director, writer, artist, voice actor, music composer and editor
- Director orchestration and named delegation tools
- Architecture notes, prompt assets and per-role skills
- No model/provider declaration; the Harness selects the active model

## Install (local bundle)

1. Clone this repository.
2. In DeepSeek Harness, open **Plugins → Install bundle** and select the repository directory, or use the plugin manager's local-bundle installation flow described in the [Chinese README](README.zh-CN.md#三安装).
3. Restart/reload the profile if Harness asks you to.

This repository is not published as a premium marketplace release. Installation and behaviour described here are for the current public snapshot.

## Current limitations
- The director currently has only the **writer** delegation channel enabled. The artist, voice actor, music composer and editor delegation tools are intentionally paused in this snapshot; those roles remain selectable as separate agent presets.
- No npm package or versioned GitHub release is published yet.
- Real model access is provided by the user's DeepSeek Harness configuration; this plugin does not bundle credentials or call a private service.

## Verify

The Chinese README documents the bundle validation scripts:

```bash
node scripts/validate-bundle.mjs "<Harness node_modules directory>"
node scripts/compare-with-shipped.mjs
node scripts/verify-standalone.mjs
```

These validations depend on a local DeepSeek Harness installation; no pass result is claimed for this README update.

## License
MIT License; retain LICENSE and NOTICE. Third-party components remain under their own licenses.

---

## Author & Contact

**ZHIRAI · 智睿科技 · 独立开发者**

- Personal website: [zhirai.cloud](https://zhirai.cloud)
- GitHub: [github.com/zhirai-tech](https://github.com/zhirai-tech)
- Technical support: [xtang3125@gmail.com](mailto:xtang3125@gmail.com)
- Business / cooperation: [zhirai@zhirai.cloud](mailto:zhirai@zhirai.cloud)
- Slogan: *Build Ideas Into Reality / 把想法变成现实*
- Copyright: © 2026 ZHIRAI. All Rights Reserved.
