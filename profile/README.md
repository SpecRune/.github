<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SpecRune/logo/refs/heads/main/v2/golden-ratio/SVG/SpecRune-E2.svg">
    <img src="https://raw.githubusercontent.com/SpecRune/logo/refs/heads/main/v2/golden-ratio/SVG/SpecRune-E2.svg" alt="SpecRune" width="128">
  </picture>
</p>

<p align="center">面向 AI 编码代理的规格驱动工作流引擎</p>

## 关于 SpecRune

AI 写代码很快，但没人管它「该做什么、做到了哪、是不是真的做对了」。SpecRune 把这件事变成一条轨道：需求先落成规格，实现对照清单，每轮会话自动注入必要的上下文，注入过程全程可回放。

核心是一个单静态二进制（Go，`CGO_ENABLED=0`），支持 Pi、OpenCode、Claude Code、Codex、DSH 五种宿主接入；技能与宿主插件提供 global / project 两种安装模式。

## 仓库

| 仓库 | 说明 |
| --- | --- |
| [SpecRune](https://github.com/SpecRune/SpecRune) | 主项目：规格驱动工作流引擎、CLI 与宿主插件 |
| [SpecRune-Lite](https://github.com/SpecRune/SpecRune-Lite) | 轻量版：只保留 Agent Skill，没有 CLI、守护进程和插件 |
| [logo](https://github.com/SpecRune/logo) | 羽翼 E2 品牌标识与视觉素材：SVG、PNG、ICNS、Icon Composer 源文件与比例说明 |

## 快速开始

```bash
npm i -g specrune
specrune version
```

更多安装方式、宿主接入与命令说明见 [主仓库 README](https://github.com/SpecRune/SpecRune#readme)。
