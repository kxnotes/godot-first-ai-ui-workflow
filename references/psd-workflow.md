# PSD 工作流

## 定位

PSD 是 Godot-first 工作流里的可选布局来源或审稿派生产物，不是默认 runtime 格式。

使用 PSD 时分清两类文件：

```text
design_master.psd  -> 设计源文件，可保留文字、智能对象、图层效果、调整图层和组混合模式
design_baked.psd   -> 自动化读取文件，只保留普通像素图层、透明 alpha、图层名、坐标和层级
```

Codex / pipeline 只应自动读取 `design_baked.psd`。

## baked PSD 约束

进入 pipeline 的 PSD 必须满足：

- 每个需要导入 Godot 的视觉元素是普通像素图层，或已合并为普通像素图层组。
- 描边、投影、外发光、颜色叠加等图层效果已烘焙进像素。
- 调整图层已合并到受影响图层。
- 蒙版已应用到 alpha。
- 智能对象已栅格化或导出为普通像素层。
- 组混合模式已盖印或合并成普通像素结果。
- 运行时文字优先不要烘焙成图片；用图层名或 manifest 标记 `programText: true`。

## 默认导出规则

```text
PSD 图层 bounds -> 裁切 PNG
PSD 图层 left/top -> 原设计画布 x/y
PSD 图层顺序 -> zIndex / sibling order
PSD 图层名 -> 素材名、语义、Godot 节点类型提示
```

从 PSD 导出的 PNG 应等价于 Photoshop “快速导出 PNG”：按图层边界得到裁切后的紧凑透明 PNG，而不是每个图层导出成完整画布大图。

默认裁切口径使用 Photoshop 图层 bounds，不额外按 alpha 可见像素强行 trim。按钮、面板、阴影、发光和点击热区可能需要半透明边缘或预留空间。只有明确标记为图标、贴纸、小装饰且留白过大时，才允许额外 alpha trim，并把新 `x/y` 偏移写回 manifest。

## 推荐图层命名

```text
bg/fullscreen_garden
modal/panel_result
button/primary_bg__action=continue
button/secondary_bg__action=home
text/title__programText=true
text/score__programText=true
decor/star_left
icon/fish_reward
cat/ginger_pose
```

图层名应提供语义，不只是视觉描述。按钮必须带 action 语义；运行时文字必须标记 `programText`。

## PSD 到 Godot 闭环

```text
design_baked.psd
-> inspect PSD layers
-> export cropped layer PNGs
-> psd_manifest.json / layout_contract.json
-> import PNGs into godot/assets/
-> generate or update .tscn
-> verify in Godot
```

manifest 必须记录每个图层在原画布中的 `x`、`y`、`width`、`height`、`zIndex`、`anchor`、`programText` 和源图层名。

## 从紧凑 PNG 派生 PSD 审稿版

如果需要 Photoshop 继续审稿或调整，可以从紧凑 PNG + layout 派生 PSD：

```text
.asset_work/<module_name>/psd_reconstruction/
  <module_name>_reconstruction.psd
  psd_manifest.json
  composite_preview.png
```

规则：

- PSD 画布尺寸等于 `module_layout.json` 的 `layoutCanvas`。
- 每个图层内容来自紧凑 PNG。
- 图层 `left/top` 来自 layout 或 manifest 的设计画布坐标。
- 不要先保存一套全画布 PNG 再拼 PSD。
- 图层顺序按父子结构、`zIndex` 和 sibling order 写入；Photoshop 打开后要检查显示顺序。
- PSD 派生版不是素材源，也不直接进 Godot。
