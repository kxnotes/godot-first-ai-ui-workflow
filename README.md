# Godot-first AI UI Workflow

把 AI 参考图、PSD、现有图片素材或 UI 想法，转成 Godot 可运行、可维护、可验证的游戏 UI 与素材生产流程。

Turn AI reference images, PSDs, existing image assets, or UI ideas into Godot-ready, maintainable, and verifiable game UI assets and scenes.

## 这是什么 / What It Is

`godot-first-ai-ui-workflow` 是一个 Codex skill，用于把“看起来不错的 UI 图”推进到真正能在 Godot 里运行的状态。

它覆盖：

- 功能目标和状态契约。
- UI 参考图或 PSD 的元素拆分。
- 单素材单生成。
- chroma-key 抠图、裁切和透明 PNG 归一化。
- `layout_contract.json` 和 `runtime_manifest.json`。
- Godot `.tscn` 场景接入。
- 截图、交互和多分辨率验证。

This is a Codex skill for turning visual UI concepts into real Godot runtime assets and scenes. It is not just an image-generation prompt pack; it is a full Godot-first production workflow.

## 适用场景 / Use Cases

适合：

- Godot 手机游戏 UI。
- HUD、菜单、弹窗、商店、背包、相册、结算页。
- 从 AI 参考图拆分可用素材。
- 从 PSD 导出裁切 PNG 并生成布局契约。
- 整理旧素材，把它们接进 Godot runtime。
- 避免把整张静态图直接塞进游戏。

Good for:

- Godot mobile game UI.
- HUDs, menus, popups, shops, inventories, albums, result screens.
- Splitting AI reference images into runtime assets.
- Converting baked PSD layers into cropped PNGs and layout metadata.
- Cleaning up legacy assets before Godot integration.

## 核心流程 / Core Pipeline

```text
功能目标 / Feature goal
-> 状态、数据、按钮语义 / State, data, button semantics
-> UI 参考图或 PSD / UI reference image or PSD
-> 屏幕区块划分 / Screen module split
-> 元素实例拆解 / Element instance decomposition
-> 可复用素材归并 / Reusable asset consolidation
-> 单素材生成或处理 / Single-asset generation or processing
-> 透明 PNG / Transparent PNG
-> layout_contract.json
-> runtime_manifest.json
-> Godot .tscn integration
-> Screenshot and interaction verification
```

## 关键原则 / Key Principles

- Godot `.tscn` 是运行时布局真相。
- 参考图不是最终布局源，只用于确认方向、模块和风格。
- 一个最终素材对应一次独立生成或一个明确来源。
- 不把 batch sheet、contact sheet 或多元素拼图作为主流程 runtime 来源。
- 正式 UI 文案、分数、价格、多语言文本默认由 Godot 渲染。
- `full_canvas_layer` 只用于校位、预览和 PSD。
- `compact_runtime_asset` 才是 Godot 默认消费的图片素材。
- 任务完成标准不是 PNG 生成，而是 Godot 场景加载、截图和交互验证。

English summary:

- Godot `.tscn` is the runtime layout source of truth.
- Reference images guide direction, modules, and style, but are not runtime layouts.
- Each final image asset should come from one isolated generation or one clear source.
- Batch sheets and contact sheets are review aids, not the main runtime source.
- Dynamic UI text should be rendered by Godot.
- `full_canvas_layer` is only for alignment preview, PSD, and review.
- `compact_runtime_asset` is the default image asset consumed by Godot.
- Completion means Godot scene integration and verification, not just image export.

## 安装 / Installation

把整个文件夹复制到 Codex skills 目录。

Copy the whole folder into your Codex skills directory.

Windows:

```powershell
robocopy "godot-first-ai-ui-workflow" "C:\Users\<YourName>\.codex\skills\godot-first-ai-ui-workflow" /E
```

macOS / Linux:

```bash
cp -R godot-first-ai-ui-workflow ~/.codex/skills/godot-first-ai-ui-workflow
```

安装后重启 Codex，或开启一个新对话。

Restart Codex, or start a new conversation, after installation.

## 使用 / Usage

在 Codex 里调用：

```text
Use $godot-first-ai-ui-workflow to turn this UI reference image into Godot-ready assets, layout_contract, runtime_manifest, and verification steps.
```

中文示例：

```text
使用 $godot-first-ai-ui-workflow，把这张结算弹窗参考图拆成 Godot 可用的透明 PNG、layout_contract.json、runtime_manifest.json，并给出 .tscn 接入和验证步骤。
```

## 目录结构 / Structure

```text
godot-first-ai-ui-workflow/
  SKILL.md
  agents/
    openai.yaml
  references/
    asset-generation.md
    layout-contract.md
    psd-workflow.md
    verification.md
```

`SKILL.md` 是 Codex skill 入口。`README.md` 只是 GitHub 首页说明。

`SKILL.md` is the Codex skill entry point. `README.md` is only the human-facing GitHub landing page.

## 与普通 AI 生图流程的区别 / Difference From Image Generation

普通 AI 生图流程通常停在“图片好看”。这个 skill 的目标是继续往后走：

```text
图片好看
-> 素材可拆
-> PNG 可用
-> 布局可描述
-> Godot 可接入
-> 交互可验证
-> 后续可维护
```

A normal image-generation workflow often stops at a nice-looking picture. This skill pushes further: split assets, validate transparent PNGs, describe layout, integrate into Godot, verify interactions, and keep the UI maintainable.

## License

No license has been selected yet. Add a license if you want others to reuse, modify, or redistribute this skill under explicit terms.
