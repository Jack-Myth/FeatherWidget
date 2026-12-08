# FeatherWidgets

纯 Feather 实现的轻量级桌面小工具 UI 框架（Slate / WPF 风格的两阶段布局：`Measure` + `Arrange`），基于 Feather 内置的 `window`（SDL3）和 `render.Canvas2D`（bgfx）。

## 目录结构

```text
FeatherWidgets/
├── fw/
│   ├── core.fe        # Color, Size, Rect, Edges, Align, Theme, Utf8, Widget 基类与 UiContext
│   ├── layout.fe      # Container, Stack(VStack/HStack), Panel, Spacer, ScrollView
│   ├── controls.fe    # ImageView, Label, Divider, Button, Checkbox, Slider, ProgressBar, TextInput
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

## 图片、滑块与动画

`ui.ImageView(texture)` 借用当前设备的纹理，从 `texture.Width` 和 `texture.Height` 读取像素尺寸。调用 `SetTexture(null)` 可清空，纹理由创建方释放。`SourceRect(core.Rect(...))` 选择源像素区域，空参数恢复整图。`ScaleMode(controls.ImageScale.Contain)` 默认居中等比适应，也支持 `None` 原始像素居中裁切和 `Stretch` 铺满。`Tint(core.Color(...))` 的 alpha 与 `Opacity(0..1)` 相乘。

`ui.Slider(min, max, value).Step(step)` 以最小值为步进起点。运行时可调用 `SetStep(step)`、`SetRange(min, max)`。非正步进恢复连续值。当前值发生变化时触发 `OnChange`。相等的上下限会锁定滑块，`Enabled(false)` 会取消正在进行的拖动。

`ui.ProgressBar().Indeterminate(true)` 开始循环动画，`SetIndeterminate(false)` 恢复显示已有进度。自定义控件可在 `Render(ctx)` 中调用 `ctx.RequestAnimationFrame()` 预约下一帧。可交互控件通过 `ctx.SetCapture(this)` 申请捕获，成功后进入按下或拖动状态。释放捕获时，框架调用 `OnCaptureLost(ctx)`。

## 窗口与坐标

`UiWindow.SetSize(w, h)` 使用 SDL 窗口坐标单位。控件的固定尺寸、边距、间距、边框和字号使用逻辑像素。`UiContext.Px()` 按当前窗口的 `DisplayScale` 换算为渲染目标像素，`Bounds`、Canvas、鼠标命中和拖放回调均使用渲染目标像素。自定义控件若根据 `Hovered` 改变外观，应覆写 `HasHoverVisual()` 并返回 `true`。框架按两轴的实际像素尺寸与窗口尺寸之比转换坐标，IME 候选框使用逆变换。滚轮增量保留 SDL 滚动单位。

`win.ShowMessageBox(title, message, kind)` 使用当前窗口作为父窗，`app.App.ShowMessageBox(title, message, kind)` 提供无父窗版本（`app` 为 `fw/app.fe` 的模块名）。两者的 `kind` 默认为 `"info"`，也接受 `"warning"` 和 `"error"`。
