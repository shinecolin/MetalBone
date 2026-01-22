# AGENTS.md

## 项目概览
MetalBone 是一个用于 Windows 的 DirectUI 库（无窗口 GUI 库）。
- **核心理念**：摆脱传统的 Windows 控件（每个控件都是一个窗口）的设计，采用 Widget（微件）模式。
- **渲染引擎**：支持使用 Direct2D 或 Skia 进行绘制。
- **样式系统**：使用 CSS（层叠样式表）来定义 Widget 的样式，而非 XML。

## 编码规范
根据项目约定，在进行代码开发时请遵守以下规范：

### 命名约定
1.  **类名**：所有的公共类（Public Classes）必须以字母 `M` 开头（例如 `MButton`），**禁止**使用 MFC 风格的 `C` 前缀。
2.  **函数名**：函数名必须以小写字母开头（camelCase，驼峰命名法），**禁止**使用 Windows API 风格的 PascalCase（首字母大写）。

### 样式与绘制
1.  **CSS 样式**：Widget 没有默认样式。在开发 Widget 时，必须通过 CSS 来使其可见。
2.  **CSS 支持**：主要支持与 UI 相关的 CSS 属性（部分 CSS2/CSS3 支持）。
3.  **无窗口**：所有 UI 元素应作为 Widget 实现，而不是 Windows 窗口句柄（HWND）。

## 开发指南
- **目标平台**：虽然是无窗口设计，但主要针对 Windows 平台，不要引入不必要的跨平台复杂性。
- **外观**：MetalBone 不追求原生 Windows 的外观（Native look and feel）。如果需要原生外观，请勿使用此库。
- **依赖**：避免引入像 Qt 那样庞大的跨平台依赖。
