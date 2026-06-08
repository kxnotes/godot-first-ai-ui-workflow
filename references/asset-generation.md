# 素材拆分与单素材生成

## 适用场景

读取本文件处理：

- 完整 UI 参考图到素材拆解。
- 单个按钮、图标、面板、角色、装饰或背景素材。
- 已有图片资产盘点、归类、清理和重新发布。
- 从 AI 生成图得到 Godot 可用透明 PNG。

## 拆分顺序

先拆实例，再归并唯一素材：

1. 划分根模块：背景、顶部栏、主面板、列表、按钮区、弹窗、装饰层。
2. 列出实例元素：每个可见按钮、图标、底板、贴纸、角色、阴影、光效和文字槽。
3. 为每个实例标记类型：
   - `image_asset`：必须由图片承载的角色、图标、装饰、复杂面板。
   - `runtime_component`：按钮、卡片、列表项、资源条、弹窗骨架。
   - `program_text`：标题、按钮文案、分数、价格、说明、多语言内容。
   - `data_slot`：会随存档或状态变化的数值、库存、进度、奖励。
   - `style_token`：颜色、圆角、描边、阴影、间距、字号。
   - `layout_container`：横排、竖排、网格、滚动区、边距容器。
4. 归并可复用素材：相同底板、按钮背景、同组图标风格、相同装饰只生成一次。
5. 判断来源：已有素材、单素材重新生成、PSD 导出、参考图有限裁切、丢弃。

## 单素材生成规则

主流程只允许单素材生成：

```text
一个最终素材 = 一次独立 imagegen 生成 = 一个独立纯色幕布图
```

每张原始图只包含当前目标元素，不包含其他待切元素、编号、网格线、标签、说明文字或 UI 拼图。可以批量准备 prompt 清单和 `asset_spec.json`，但执行生成时逐条调用。

默认使用纯绿幕 `#00FF00`。如果主体包含绿色、薄荷色、植物、草系元素、绿色装备或绿色怪物，改用与主体反差最大且主体完全不包含的纯色幕布。

生成 prompt 必须明确：

```text
Create only this single asset on a perfectly flat solid #00FF00 chroma-key background.
The background must be one uniform color with no shadows, gradients, texture, floor plane, reflections, labels, grid, or other objects.
Do not use #00FF00 anywhere in the subject.
```

## 透明 PNG 处理

AI 生成图只是源图。进入 runtime 前必须：

1. chroma-key 去背景。
2. 清理色边、半透明残留和噪点。
3. 保留必要阴影、发光和点击热区 padding。
4. 裁切或补边为紧凑透明 PNG。
5. 记录原始设计画布坐标、显示尺寸、`runtimeRect`、`assetRef` 和来源。
6. 检查主体 bbox：同组图标要按视觉高度统一，不只看 PNG 宽高。

不要默认从整张 UI 参考图裁最终素材。只有元素完整可见、没有遮挡、没有文字污染、边缘干净，且用户接受复用原像素时，才把裁切作为正式来源。

## full_canvas_layer 与 compact_runtime_asset

- `full_canvas_layer`：由本地脚本把紧凑 PNG 按 layout slot 贴回设计画布，只用于校位、多批合成预览、PSD 和对照。
- `compact_runtime_asset`：裁成紧凑 PNG，配合 manifest 和 layout 进入 Godot，是默认 runtime 产物。

不要让 imagegen 直接生成全画布单元素图层。imagegen 不负责精确排版；位置必须由 `module_layout.json` / `layout_contract.json` 决定性回贴。

## 旧素材接续

已有图片不要作废，先归类：

- `reference`：完整参考图或风格锚点。
- `single_asset`：可校验并发布的单素材候选。
- `sheet_candidate`：多元素图，只能作为候选索引，必要时重新单素材生成。
- `full_canvas_layer`：校位或 PSD 中间产物，不直接进 runtime。
- `runtime_ready`：已带 alpha、尺寸合理、语义明确且有 manifest 的素材。
- `reject`：边缘、分辨率、语义或版权风险不适合继续用。

通过验证后再复制到 `my_game_assets/<module_name>/` 或 `godot/assets/`。
