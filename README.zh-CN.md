# AI 短剧 Agent

Harness 里的短剧剧组：导演、编剧、美术、配音、配乐、剪辑六个预设。

<p>
  <a href="https://zhirai.cloud/#work/ai-short-drama-agent"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> 项目主页：https://zhirai.cloud/#work/ai-short-drama-agent · [更新记录](https://github.com/zhirai-tech/ai-short-drama-agent/releases) · [English](README.md)

把短剧生产拆成六个角色，做成 DeepSeek Harness 的预设 agent：导演负责拆活派活，其余五个各管一段。

当前快照里只开了导演→编剧的委派通道，其他几个角色的派活工具是故意暂停的，但每个角色仍然可以作为独立预设直接调用。

## 功能特性

- 六个角色预设：导演、编剧、美术、配音、配乐、剪辑
- 导演编排与具名委派工具
- 每个角色自带技能、提示词和创作规范
- 不声明模型与供应商，用 Harness 当前选的模型

## 环境要求

| 项 | 要求 |
| --- | --- |
| 支持平台 | DeepSeek Harness |
| 技术栈 | DeepSeek Harness / JavaScript |
| 运行环境 | DeepSeek Harness（用本地 bundle 安装） |
| 模型 | 由 Harness 现有配置提供，插件不带凭证、不贩卖额度 |
| 发布方式 | 暂无 npm 包，也没有版本化 Release |

## 安装

1. **克隆仓库**

   ```bash
   git clone https://github.com/zhirai-tech/ai-short-drama-agent
   ```

2. **在 Harness 里装 bundle** — 打开 插件 → 安装 bundle，选中这个仓库目录。

3. **重载 profile** — Harness 提示要重启就重启一次。

4. **校验（可选）** — 三条校验脚本依赖本地 Harness 安装。

   ```bash
   node scripts/validate-bundle.mjs "<Harness node_modules 目录>"
   node scripts/compare-with-shipped.mjs
   node scripts/verify-standalone.mjs
   ```

## 使用

- 运行环境：DeepSeek Harness
- 三条校验脚本依赖本地 Harness 安装。

## 常见问题

**Q：为什么只有编剧能被导演派活？**

当前快照里美术、配音、配乐、剪辑的委派工具是刻意暂停的，避免半成品乱跑。这几个角色仍然可以单独选出来当预设用。

**Q：有 npm 包或正式版本吗？**

没有。只能从仓库装本地 bundle。

## 更新记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| — | 2026-12-21 | 打通导演到编剧的委派通道 |
| — | 2026-12-05 | 六个角色预设收成一个 bundle |

完整记录见 [Releases](https://github.com/zhirai-tech/ai-short-drama-agent/releases)。

## 已知问题

- 只有导演→编剧的派活通道开放，其余角色需单独调用
- 没有 npm 包和正式版本

## 许可

MIT — see [LICENSE](LICENSE).

## 作者与联系

智睿工作室（ZHIRAI Studio）· <https://zhirai.cloud> · [全部作品](https://zhirai.cloud/#works)

## 更多文档

- [STANDARD.md](STANDARD.md)
- [AGENT-ARCHITECTURE.md](AGENT-ARCHITECTURE.md)
- [agents/zhirai-director/SKILL.md](agents/zhirai-director/SKILL.md)
