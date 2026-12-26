---
name: h5-canvas-game-craft
description: 指导纯前端 H5/Canvas 2D 与 Web Audio 互动小游戏（含无失败态感官解压玩具与轻休闲短局）的手感打磨、程序化动效、音频合成与验收自检。仅在开发或优化 Web 小游戏、交互动效体验时使用；不依赖任何 MCP 工具或外部素材 API。
---

# H5 Canvas 游戏手感与工程规范

本 Skill 仅提供通用前端小游戏与互动体验工艺参考，**不改变目标项目既有的技术栈与目录结构**。

## 工作边界

1. **宿主目录优先**：严格遵循当前仓库已有的构建工具与目录约定（如 `Vite + TypeScript`、`src/config`、`src/core`、`src/ui`、`src/utils`）；禁止强行新建特定平台契约目录或额外脚本骨架（如独立规则虚拟机文件或平台立项契约文档）。
2. **纯静态与零外链默认**：除非项目文档另有明确要求，默认使用 Canvas 2D / SVG 程序化绘制与 Web Audio API 实时合成音频，不引入外部图片、字体或音频 CDN，也不假设存在外部多模态生成接口。
3. **无外部工具依赖**：本 Skill 不依赖任何第三方游戏 MCP、自动仿真或录屏服务；验证优先使用项目自带的构建与类型检查命令（如 `npm run build` / `tsc --noEmit`）以及代码级、桌面仿真与真机实测检查。
4. **按玩法类型分档验收**：
   - **档位 A（有胜负循环的常规小游戏）**：检查目标可达性、难度梯度、胜负终局与重开状态彻底重置。
   - **档位 B（无失败态的感官解压 / 互动玩具）**：跳过“挂机必死”或分数惩罚检查，重点验收首秒可识别性、输入即时反馈（顿帧/震屏/粒子/音效）、高频/多指状态防抖与自然收尾复玩流畅度。

## 按需查阅参考手册

根据当前开发或优化的具体环节，仅加载需要的参考文件：

- **打击感、顿帧、震屏、缓动与微交互**：[references/feel-craft.md](references/feel-craft.md)
- **Web Audio 实时合成、首次交互解锁、防削波与静音状态管理**：[references/audio.md](references/audio.md)
- **Canvas 2D 层级动效、弹性变形与零 GC 粒子规范**：[references/procedural-anim.md](references/procedural-anim.md)
- **单指 Pointer 锁定、触控防宿主冲突、2D 宽容度与安全区响应**：[references/input-3c.md](references/input-3c.md)
- **视觉层次、对比度、轻量 UI 与体验设计原则**：[references/visual-ui.md](references/visual-ui.md)
- **构建、性能、WebView 兼容性与分档质量门禁**：[references/quality-gates.md](references/quality-gates.md)
- **成品主观体验自评与打磨优先级**：[references/review-rubric.md](references/review-rubric.md)

## 最小交付自检

1. `npm run build`（及 `tsc --noEmit`）零 TypeScript 与打包错误，静态产物兼容相对路径部署，断网零外部请求。
2. 高频连点、多指误触、贴边拖拽、切后台再切回时，状态机与 `AudioContext` 无卡死、无双触发、无爆音或报错。
3. `devicePixelRatio` 已做合理上限控制（如 `<= 2`），高频渲染路径避免每帧重建离屏噪点或频繁分配临时对象。
4. 在桌面宽屏与 `390×844` 竖屏峰值 HUD 密度下检查，确认 `100dvh` 铺满无横向滚动、无按钮遮挡与文字截断。
