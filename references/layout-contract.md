# layout_contract 与 Godot 映射

## 目标

`layout_contract.json` 是 Codex 写入或更新 Godot `.tscn` 前的实施说明。它不只记录坐标，还必须记录组件语义、运行时文字、按钮行为、状态、数据绑定和布局容器。

## 必备字段

最小结构：

```json
{
  "module": "result_popup",
  "designCanvas": {
    "width": 1080,
    "height": 1920,
    "coordinateSpace": "design_pixels"
  },
  "godotScene": "res://scenes/popups/result_popup.tscn",
  "rootStrategy": {
    "nodeType": "Control",
    "anchor": "full_rect",
    "scalePolicy": "fit_height_keep_center",
    "safeArea": true
  },
  "assets": [],
  "layoutGroups": [],
  "elements": [],
  "textSlots": [],
  "dataSlots": [],
  "stateVariants": [],
  "signals": []
}
```

## 元素分类

`elements[]` 中每个元素至少记录：

- `id`
- `implementationType`
- `parent`
- `rect`: `[x, y, width, height]`
- `anchor`
- `zIndex`
- `assetRef`、`componentRef`、`textSlotRef` 或 `dataBinding`
- `godotNodeType`
- `nodePath`
- `programText`
- `states`

推荐 `implementationType`：

- `texture`
- `runtime_component`
- `program_text`
- `data_slot`
- `decoration`
- `layout_container`
- `hit_area`

## Container 映射

内容结构优先使用 Godot Container，装饰构图可以固定位置。

常用映射：

- 横排：`HBoxContainer`
- 竖排：`VBoxContainer`
- 内边距：`MarginContainer`
- 网格：`GridContainer`
- 滚动区：`ScrollContainer`
- 固定视觉层：`Control` + `TextureRect`
- 可点击图片：`TextureButton` 或 `Button` + 子节点贴图

需要记录：

- `layoutMode`: `hbox` / `vbox` / `grid` / `absolute`
- `padding`
- `gap`
- `alignment`
- `sizeBehavior`: `fixed` / `hug` / `expand_fill`
- `minSize`
- 多语言溢出策略：换行、缩小、截断、滚动或改用短文案。

## runtime_manifest.json

`runtime_manifest.json` 面向素材发布和 Godot 引用，至少记录：

```json
{
  "module": "result_popup",
  "layout": "layout_contract.json",
  "assets": [
    {
      "id": "primary_button_bg",
      "path": "primary_button_bg.png",
      "type": "compact_runtime_asset",
      "source": ".asset_work/result_popup/normalized_assets/primary_button_bg.png",
      "width": 320,
      "height": 96,
      "runtimeRect": [380, 1420, 320, 96],
      "visualScaleGroup": "popup/action_button_bg",
      "notes": ""
    }
  ]
}
```

发布不是只复制 PNG。必须让 manifest、layout contract、Godot 引用路径和 `.import` 状态一致。

## 写入 .tscn 的边界

- 固定视觉、热区、遮罩、节点层级和容器结构写进 `.tscn`。
- 状态切换、存档数据、分数、货币、解锁条件和按钮行为由 `.gd` 绑定。
- 可复用结构先在当前场景验证，再抽成共享组件。
- 如果人工在 Godot 编辑器微调位置、锚点或层级，必要时反向更新 `layout_contract.json` 或在场景 README/NOTES 里记录偏差。
