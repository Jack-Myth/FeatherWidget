# FeatherWidgets

纯 Feather 实现的轻量级桌面小工具 UI 框架（Slate / WPF 风格的两阶段布局：`Measure` + `Arrange`），基于 Feather 内置的 `window`（SDL3）和 `render.Canvas2D`（bgfx）。

## 目录结构

```text
FeatherWidgets/
├── fw/
│   ├── core.fe        # Color, Size, Rect, Edges, Align, Theme, Utf8, Widget 基类与 UiContext
│   ├── layout.fe      # Container, Stack(VStack/HStack), Panel, Spacer, ScrollView
│   ├── controls.fe    # Label, Divider, Button, Checkbox, Slider, ProgressBar, TextInput
│   ├── app.fe         # UiWindow（Slate 风格顶层窗体控件）与多窗口 App 运行时
│   └── ui.fe          # Slate 风格便捷构造门面
└── examples/
    └── demo_tool/
        └── main.fe    # 多窗口实用小工具示例（独立设置子窗、深浅主题同步、文件选择、拖放、IME 输入、滚动日志）
```

## 运行示例

使用包含最新 `window` 与 `render.Canvas2D` 的 `feather.exe` 运行：

```powershell
feather.exe run examples\demo_tool\main.fe
```
