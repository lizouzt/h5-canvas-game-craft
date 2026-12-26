# h5-canvas-game-craft

一个面向纯前端 **H5 / Canvas 2D / SVG + Web Audio** 轻游戏与感官解压互动玩具的独立 Agent Skill，聚焦**手感打磨、程序化动效、实时音频合成、移动端触控与分档验收自检**。

> **核心原则**：零 MCP 工具依赖 · 零外部素材/CDN 依赖 · 零平台绑定 · 尊重宿主项目既有技术栈与目录结构。

---

## 为什么做这个 Skill？

很多通用游戏开发指南深度绑定 3D 引擎、云端生图/生音 API 或特定渠道上架流，但在实际开发纯前端轻游戏（如 `Vite + TypeScript + Canvas 2D` 短局休闲游戏、移动端竖屏交互玩具、无失败态感官解压页）时，真正决定成败的往往是：

- **手感细节**：顿帧、创伤震屏、弹性形变、输入缓冲与高频连点不发粘；
- **Web Audio 质感**：三层程序化合成、首交互解锁、`AudioBuffer` 复用、防咔嗒斜坡与防削波限幅；
- **移动端 3C 鲁棒性**：单指 Pointer 锁定、`lostpointercapture` 防死锁、安全区与防宿主手势冲突；
- **渲染性能卫生**：`DPR <= 2` 与 `setTransform` 矩阵重置、零 GC 粒子池、离屏噪点缓存；
- **按玩法分档验收**：区分“有胜负循环的常规小游戏（档位 A）”与“无失败态的感官解压/互动玩具（档位 B）”，不用“挂机必死”误伤解压体验。

---

## 目录结构

```text
h5-canvas-game-craft/
├── README.md                  # 项目说明（本文件）
├── SKILL.md                   # Agent Skill 主入口（渐进式按需路由）
├── LICENSE                    # Apache License 2.0
├── LICENSE-HIGGSFIELD         # MIT License（上游手册部分）
├── PROVENANCE.md              # 溯源与独立剥离改造说明
└── references/
    ├── feel-craft.md          # 分级反馈矩阵、顿帧、震屏、缓动与微交互
    ├── audio.md               # Web Audio 实时合成、混音总线、防削波与静音生命周期
    ├── procedural-anim.md     # Canvas 2D 层级变换、挤压拉伸/行波公式与零 GC 粒子
    ├── input-3c.md            # 单指 Pointer 锁定、触控人体工学、2D 宽容度与安全区
    ├── visual-ui.md           # 五维视觉锚定、图底分层、100dvh 渐进回退与轻量 HUD
    ├── quality-gates.md       # 静态构建、DPR/性能自查、A/B 分档验收与四类边界压力测
    └── review-rubric.md       # 成品主观体验自评清单与 P0/P1/P2 打磨优先级
```

---

## 参考手册速览

| 手册 | 核心内容 |
|---|---|
| [SKILL.md](./SKILL.md) | 工作边界、按需加载索引与最小交付自检 |
| [references/feel-craft.md](./references/feel-craft.md) | Small/Medium/Heavy 三级反馈表、局部顿帧与档位 B 弹性防发粘、创伤震屏、集中式 `config` 旋钮 |
| [references/audio.md](./references/audio.md) | 瞬态+滤波噪底+谐振主体三层合成、`AudioBuffer` 复用、`exponentialRamp` 零值避坑、Look-ahead 调度与总线限幅 |
| [references/procedural-anim.md](./references/procedural-anim.md) | Canvas 2D 枢轴层级、2D 面积守恒与柔和挤压拉伸、二级滞后、行波、待机呼吸、对象池与离屏材质缓存 |
| [references/input-3c.md](./references/input-3c.md) | `setPointerCapture` + `lostpointercapture` 兜底、防宿主手势不误伤 DOM 按钮、`≥48px` 热区、土狼时间与失焦清键 |
| [references/visual-ui.md](./references/visual-ui.md) | 视觉五维锚定、明度分级、叠层预读、多通道提示、`100vh`/`100dvh`/`visualViewport` 适配与峰值密度检查 |
| [references/quality-gates.md](./references/quality-gates.md) | `tsc`/`npm run build` 门禁、`setTransform` 防 DPR 累乘、A/B 两档验收与 `idle`/`masher`/`edge_sweeper`/`hesitant` 自测 |
| [references/review-rubric.md](./references/review-rubric.md) | 视觉 5 支柱、手感/听感/无障碍底线、分档终审与诚实交付边界 |

---

## 安装与使用

本 Skill 遵循标准 `SKILL.md` + `references/` 渐进式加载结构，可直接克隆或复制到你常用的 AI 编程工具 Skill 目录中：

### 1. Antigravity / Gemini CLI

- **全局安装（对本机所有项目生效）**：
  ```bash
  git clone <your-repo-url> ~/.gemini/config/skills/h5-canvas-game-craft
  ```
- **项目级安装（仅对当前仓库生效）**：
  ```bash
  git clone <your-repo-url> .agents/skills/h5-canvas-game-craft
  ```

### 2. Claude Code / Cursor / 其他支持 `SKILL.md` 的 Agent

- **Claude Code**：复制到 `~/.claude/skills/h5-canvas-game-craft/`（全局）或 `.claude/skills/h5-canvas-game-craft/`（项目级）。
- **Cursor / 通用项目挂载**：复制到 `.cursor/skills/h5-canvas-game-craft/` 或仓库子目录，并在规则中按需引用 `SKILL.md`。

### 3. 推荐的职责分工

- **`h5-canvas-game-craft`（本 Skill）**：沉淀跨项目复用的通用 H5 游戏工艺（手感数值、Web Audio 合成、触控防误触、渲染与验收标准）。
- **目标游戏仓库的 `GEMINI.md` / `CLAUDE.md` / `.cursor/rules`**：存放具体项目的独特设定（题材美术、材质变体、文案池、构建部署路径与自定义配置）。

---

## 开源许可与溯源

- 本仓库在 **Apache License 2.0** 下发布，详见 [LICENSE](./LICENSE)。
- 部分参考手册源自上游开源手册改编（MIT License），详见 [LICENSE-HIGGSFIELD](./LICENSE-HIGGSFIELD)。
- 完整的上游溯源记录与独立剥离改造说明请查阅 [PROVENANCE.md](./PROVENANCE.md)。
