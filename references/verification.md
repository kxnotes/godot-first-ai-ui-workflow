# 验证与交付

## 验证层级

不要把“PNG 已生成”当作完成。至少按四层验证：

1. 素材验证。
2. manifest / layout contract 验证。
3. Godot 场景加载验证。
4. 截图、交互和多分辨率验证。

## 素材验证

检查：

- PNG 有 alpha 通道。
- 背景透明，无 chroma-key 色边。
- 主体没有被裁切。
- 透明边界不过大，或 padding 有明确热区 / 阴影理由。
- 同组图标视觉高度和重量感接近。
- 文字、分数、价格、倒计时、多语言内容没有烘焙进图片。
- 文件名符合项目命名规则，路径落点正确。

`full_canvas_layer` 出现“小元素占比太小”通常是预期现象，因为它本来是整屏校位图。发布 runtime 前必须切换到 `compact_runtime_asset` 再校验。

## 契约验证

检查：

- `layout_contract.json` 与 `runtime_manifest.json` 中的 asset id、路径、尺寸和坐标一致。
- 每个按钮有 action 或 signal 语义。
- 每个动态文字有 `textSlot`、最大长度和溢出策略。
- 每个数据字段有 `dataSlot` 或 `dataBinding`。
- 低置信候选没有被强行写进 `.tscn`。
- `programText: true` 的内容没有对应烘焙图片。

## Godot 验证

接入后至少检查：

- 目标 `.tscn` 能加载。
- 主视口截图与参考图的模块和层级一致。
- 关键按钮热区正确，disabled / pressed / selected 状态正确。
- 弹窗关闭、返回、继续、重试等流程能走通。
- 动态文字、长数字、多语言文本不溢出或被遮挡。
- 720x1600、1080x2400 或项目目标视口下布局稳定。
- `.gd` 只处理状态、数据、信号、动画和运行时文本；不要把固定 UI 大量运行时拼出来，除非项目本身选择脚本 UI。

## 交付汇报

默认不在会话里展示图片。汇报时给：

- 文件路径。
- 图片尺寸。
- 用途：reference、compact runtime asset、full_canvas_layer、PSD preview 等。
- 验证结果：通过、警告、未验证。
- 剩余风险：缺少 Godot 截图、按钮未接线、多语言未测、PSD 未打开确认等。

示例：

```text
已发布到 my_game_assets/result_popup/：
- primary_button_bg.png，320x96，compact runtime asset，alpha 边缘检查通过。
- runtime_manifest.json，已记录 runtimeRect 和 assetRef。
- layout_contract.json，按钮 action 已标记为 continue/home。

Godot 接入：res://scenes/popups/result_popup.tscn 已加载；仍需真机触摸热区复查。
```

只有实际运行或截图验证过，才把任务标记为完成。
