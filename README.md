# mow 的 Skills 目录

2026-11-30 · 按作者或维护组织分组，每个来源项目只列一次。

共 **65 项 skill**，其中 **60 项在本次 Codex 会话可用**，另有 5 项仅在本机目录中发现。同项目的安装副本和上游已确认的同一 skill 新旧名称合并计数。

## 安装 Skills Pack

`@kiokku/skills-pack` 通过 `package.json` 声明来源。默认同步 64 项 skill，每个来源固定到一个 Git 提交。CLI 将 skill 安装到消费项目的 `.agents/skills/`，并记录在 `skills-lock.json` 中。可以把锁文件提交到消费项目，以便其他机器复现安装。

在目标项目中运行以下命令，从 GitHub 安装这个 pack 并同步到 Codex。

```bash
npm install -D skills@1.9.1 'git+https://github.com/Kiokku/skills-pack.git#v0.1.0'
npx skills experimental_sync -a codex -y
```

### 从压缩包安装

在 Skills Pack 目录运行以下命令，生成安装包。

```bash
npm pack
```

将生成的 `kiokku-skills-pack-0.1.0.tgz` 放到目标项目根目录，然后在目标项目中运行以下命令。示例使用 Codex。

```bash
npm install -D skills@1.9.1 ./kiokku-skills-pack-0.1.0.tgz
npx skills experimental_sync -a codex -y
```

同步机制沿用 [Antfu Skills Pack](https://github.com/antfu/skills-pack) 和 [Skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-experimental_sync)。

### 单独安装的条目

- Emil Kowalski 的 `prototype` 使用原名。Matt Pocock 的同名 skill 可用下面的命令装为 `mattpocock-prototype`，两者可同时使用。

```bash
npx skills add mattpocock/skills@fe3b143d813e0d9f0b22531e4e4c5f239745d643 --skill prototype --rename mattpocock-prototype -a codex -y
```

JimLiu 的 9 项来自原项目的历史快照，逐项与盘点时本机的 `SKILL.md` 内容一致。该提交由 fork 保留。[Baoyu Design 历史快照](https://github.com/hh0592821/baoyu-design/tree/d68c2445bf7fbd94f6223f91c1fbc1ebdfef530f)

## mow 工作流

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [Kiokku/skills](https://github.com/Kiokku/skills) | 1 | **独立安装 · 已发布**　`mow-repo2ebook`（源码仓库 → 交互电子书） |

安装 `mow-repo2ebook`：

```bash
npx skills add Kiokku/skills --skill mow-repo2ebook
```

## Emil Kowalski

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 20 | **独立安装**　`animate`、`animate-expo`、`animation-performance`、`animation-vocabulary`、`apple-design`、`ask-emil`、`ask-sonner`、`break-ui`、`choreograph`、`emil-design-eng`、`find-animation-opportunities`、`gestures`、`improve-animations`、`learn-taste`、`mobile-native`、`pick-ui-library`、`prototype`、`remove-animations`、`review-animations`、`write-swift` |

## GoogleChrome

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | 1 | **独立安装**　`modern-web-guidance` |

## img2threejs

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) | 1 | **独立安装**　`img2threejs` |

## JimLiu

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [JimLiu/baoyu-design](https://github.com/JimLiu/baoyu-design) | 9 | **独立安装**　`claude-dashboard`、`claude-design`、`claude-design-system`、`claude-motion`、`claude-slides`、`claude-whiteboard`、`dataviz`、`motion-director`、`release-skills` |

## Matt Pocock

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | 28 | **插件**　`code-review`（独立安装旧名 `review`）、`codebase-design`、`diagnosing-bugs`（独立安装旧名 `diagnose`）、`domain-modeling`、`grilling`、`pr`、`prototype`、`research`、`tdd`、`wizard`、`writing-for-agents`<br>**独立安装**　`caveman`、`design-an-interface`、`edit-article`、`obsidian-vault`、`request-refactor-plan`、`resolving-merge-conflicts`、`scaffold-exercises`、`setup-pre-commit`、`write-a-skill`、`writing-beats`、`writing-shape`、`zoom-out`<br>**本机留存**　`claude-handoff`、`to-issues`、`to-prd`、`writing-fragments`、`writing-great-skills` |

## morluto

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [morluto/rea](https://github.com/morluto/rea) | 1 | **独立安装**　`reverse-engineer-anything` |

## oil-oil

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui) | 1 | **独立安装**　`oil-ui` |

## op7418

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) | 1 | **独立安装**　`humanizer-zh`（两处安装，入口文件一致） |

## pbakaus

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 1 | **插件、独立安装**　`impeccable` |

## tt-a1i

| 来源项目 | 项数 | Skills 与安装状态 |
|---|---:|---|
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | 1 | **独立安装**　`archify` |

## 核对依据

- 来源依据包括本机安装锁、插件署名、项目符号链接、安装收据和许可证。盘点范围为当前会话和全局安装目录，调用频率未知。
- Matt Pocock 的两组新旧名称已按上游变更记录合并。[代码审查改名](https://github.com/mattpocock/skills/commit/639df6e) · [故障诊断改名](https://github.com/mattpocock/skills/commit/47bde84)
