---
name: godot-first-ai-ui-workflow
description: Godot-first AI UI and game asset production workflow. Use when Codex needs to turn a game UI idea, feature brief, reference image, AI design image, PSD, or existing image assets into Godot-ready transparent PNG assets, layout_contract.json, runtime_manifest.json, .tscn scene integration, and screenshot or interaction verification. Applies to Godot UI screens, HUDs, popups, menus, inventory/shop panels, cozy/mobile game interfaces, and runtime asset cleanup where reference images must become maintainable Godot scenes rather than static pictures.
---

# Godot-first AI UI Workflow

把这项技能当作“从功能想法到 Godot 可运行界面”的生产线，而不是单纯生图流程。默认目标是：先明确功能和状态，再用参考图确认方向，拆分元素和素材，生成或整理透明 PNG，写布局契约，接入 Godot `.tscn`，最后截图和交互验证。

## 核心路线

```text
功能目标 / 场景目的
-> 状态、数据、按钮语义
-> UI 参考图或 PSD / 现有素材盘点
-> 屏幕区块划分
-> 元素实例拆解
-> 可复用素材归并
-> image_asset / runtime_component / program_text / data_slot 分类
-> module_layout.json / asset_spec.json / layout_contract.json
-> 单素材 imagegen 或现有素材处理
-> chroma-key 抠图、裁切、归一化
-> compact runtime PNG
-> runtime_manifest.json
-> Godot .tscn 接入
-> 截图、交互、多分辨率验证
```

## 硬规则

- Godot `.tscn` 是运行时布局真相；参考图、Cameo、Figma、Canva、PSD 审稿版都不是最终运行时布局。
- 先确认功能、状态、数据、按钮语义和动态文字，再生成或导入素材。
- 参考图用于确认模块、层级、风格和元素，不作为逐像素布局蓝图。
- 一个最终图片素材只对应一次独立生成或一个明确来源；不要把 batch sheet、contact sheet 或多元素拼图作为主流程 runtime 来源。
- 正式 UI 文案、数字、价格、倒计时、分数、多语言文本默认由 Godot Label / RichTextLabel 渲染，不烘焙进图片。
- `full_canvas_layer` 只用于校位、多批合成预览、PSD 和对照；进入 Godot 的默认产物是 `compact_runtime_asset`。
- 未通过透明度、尺寸、语义、manifest 和 Godot 验证的素材不要放进运行时目录。
- 动画、spritesheet、GIF、atlas 不是本技能主流程；只有用户明确要求动画时，作为未来扩展或单独流程处理。

## 工作方式

1. 若用户只给模糊想法，先整理轻量 feature brief：入口、状态、数据、按钮、动态文字、验收方式。
2. 若用户给完整 UI 图，自动按整屏 UI 处理：划分模块，拆实例，归并素材，输出布局和素材规格。
3. 若用户给单个图标、按钮、装饰、角色或面板，自动按单素材处理：检查语义、尺寸、背景、alpha、运行时落点。
4. 若用户给 PSD，先区分 `design_master.psd` 和 `design_baked.psd`；只把可自动读取的 baked PSD 当布局来源。
5. 若用户给一堆旧图片，先做资产盘点和身份转换：`reference`、`single_asset`、`sheet_candidate`、`full_canvas_layer`、`runtime_ready`、`reject`。
6. 最终交付必须说明文件路径、尺寸、验证结果和未验证风险；默认不在会话里展示图片。

## 产物分层

推荐保留过程目录和最终目录分层：

```text
.asset_work/<module_name>/
  module_layout.json
  asset_spec.json
  raw_chroma/
  keyed_assets/
  normalized_assets/
  full_canvas_layers/
  reports/

my_game_assets/<module_name>/
  <module_name>_reference.png
  runtime_manifest.json
  layout_contract.json
  *.png

godot/assets/ui/screens/<scene_or_popup>/
  images/
  icons/
  runtime_v1/
```

`.asset_work/` 放可删除的过程文件；`my_game_assets/` 放可分享的最终素材包；`godot/assets/` 只放 Godot runtime 实际会引用的素材。

## 按需读取

- 处理参考图、整屏 UI、元素拆分和单素材生成时，读取 `references/asset-generation.md`。
- 需要写 `layout_contract.json`、`runtime_manifest.json` 或映射 Godot Container 时，读取 `references/layout-contract.md`。
- 需要从 PSD 进 Godot，或从紧凑 PNG 派生 PSD 审稿版时，读取 `references/psd-workflow.md`。
- 发布前、接入 Godot、截图或交互 QA 时，读取 `references/verification.md`。
