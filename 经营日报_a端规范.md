# 经营日报 A端设计规范

> 文件对应：`经营日报demo_a端_mobile.html`
> 更新日期：2026/05/27

---

## 一、字体规范

| 元素 | 字号 | 字重 | 行高 | 颜色 |
|------|------|------|------|------|
| Body 基础 | 14px | — | — | rgba(0,0,0,0.9) |
| 状态栏时间 | 15px | 600 | — | rgba(0,0,0,0.9) |
| Header 标题「智能助手」 | 17px | 500 | — | rgba(0,0,0,0.9) |
| 打招呼主标题 | 20px | 600 | 1.6 | rgba(0,0,0,0.9) |
| 打招呼副标题 | 16px | 400 | 1.6 | rgba(0,0,0,0.55) |
| Section 标题 | 16px | 600 | 1.6 | rgba(0,0,0,0.9) |
| 用户气泡文字 | 16px | 400 | 1.6 | rgba(0,0,0,0.9) |
| 正文分析文字 | 16px | 400 | 1.6 | rgba(0,0,0,0.9) |
| 指标数值 | 16px | 500 | 1.6 | rgba(0,0,0,0.9) |
| 指标标签 | 14px | 400 | 1.6 | rgba(0,0,0,0.55) |
| 指标变化值 | 14px | 400 | 1.6 | 上涨 #0ab8a6 / 下跌 rgba(0,0,0,0.9) |
| Tab 默认 | 16px | 400 | 1.6 | rgba(0,0,0,0.4) |
| Tab 激活 | 16px | 600 | 1.6 | rgba(0,0,0,0.9) |
| Tab 百分比 | 14px | 400 | 1.6 | rgba(0,0,0,0.4) |
| 引用链接 | 16px | 400 | 1.6 | rgba(0,0,0,0.55) |
| Drill chip | 14px | 400 | 20px | rgba(0,0,0,0.9) |
| Alert 注意文字 | 16px | 400 | 1.6 | rgba(0,0,0,0.9) |
| Bottom 快捷 chip | 13px | 400 | — | rgba(0,0,0,0.9) |
| 输入框文字 | 14px | 400 | — | rgba(0,0,0,0.9) |
| 输入框 placeholder | 14px | — | — | rgba(0,0,0,0.3) |

**字体族**：`"PingFang SC", "Helvetica Neue", Arial, sans-serif`
指标数值额外引用：`'WeChat Sans Std', 'PingFang SC', sans-serif`

---

## 二、间距规范

| 元素 | 属性 | 值 |
|------|------|----|
| Header | padding | 18px 上下 / 20px 左右 |
| 内容区 | padding | 0 上下 / 20px 左右 |
| 用户气泡 | margin-bottom | 20px |
| 气泡内容 | padding | 10px 上下 / 14px 左右 |
| 打招呼块 | margin-bottom | 24px |
| 打招呼主标题 | margin-bottom | 6px |
| Section 块 | margin-bottom | 32px |
| Section 标题 | margin-bottom | 12px |
| 指标卡 | padding | 0 上下 / 12px 左右 |
| 指标卡 | margin-bottom | 12px |
| 指标行 | padding | 8px 上下 |
| 指标列 label↔value | gap | 2px |
| 指标列分隔 | padding-right / left | 16px |
| 指标变化值内部 | gap | 4px |
| 分析段落 | margin-bottom | 12px |
| 引用链接行 | gap | 16px（横向）|
| 引用链接行 | margin-bottom | 28px |
| Drill chips 行 | gap | 8px |
| Drill chips 行 | margin-bottom | 28px |
| Tab 行 | gap | 24px |
| Tab 行 | margin-bottom | 14px |
| Tab 下划线 | bottom | -9px |
| Tab 下划线 | height | 2px |
| Bottom 区域 | padding | 4px 上 / 20px 左右 / 16px 下 |
| Bottom chips 行 | gap | 8px |
| Bottom chips 行 | margin-bottom | 10px |
| 输入框 | padding | 9px 上下 / 12px 左右 |
| 输入框内部 | gap | 8px |

---

## 三、圆角规范

| 元素 | 圆角 |
|------|------|
| 用户气泡 | 8px |
| 指标卡 | 8px |
| 输入框 | 8px |
| Drill chip | 6px |
| Bottom chip | 6px |
| Alert action | 6px |
| Tab 激活下划线 | 1px |
| FAB 按钮 | 50%（圆形）|

---

## 四、颜色规范

| 变量名 | 色值 | 用途 |
|--------|------|------|
| `--theme` | `#0ab8a6` | 主题色、上涨标识色 |
| `--theme-light` | `#e6f9f7` | 主题浅色背景 |
| `--black-0` | `rgba(0,0,0,0.9)` | 主文字 |
| `--black-1` | `rgba(0,0,0,0.55)` | 次要文字 |
| `--black-2` | `rgba(0,0,0,0.3)` | 弱文字 / 图标 |
| `--black-3` | `rgba(0,0,0,0.15)` | 分割线 |
| `--black-4` | `rgba(0,0,0,0.06)` | 极浅背景 |
| — | `#e0f1f0` | 用户消息气泡背景 |
| — | `rgba(0,0,0,0.03)` | Chip 默认背景 |
| — | `rgba(0,0,0,0.07)` | Chip hover 背景 |
| — | `rgba(0,0,0,0.05)` | 指标卡边框、Tab 底线 |
| — | `rgba(0,0,0,0.1)` | 输入框边框、Header 分隔线 |
| `--red` | `#fa5151` | 警告红 |
| `--orange` | `#ff8f1f` | 橙色 |
| `--blue` | `#1677ff` | 蓝色链接 |
| `--orangered` | `#ff6146` | 橙红色 |

---

## 五、组件尺寸

| 组件 | 尺寸 |
|------|------|
| 画布（手机屏）| 390 × 844px |
| Header 图标 | 24 × 24px |
| Header 分隔线 | 1 × 16px |
| FAB 按钮 | 48 × 48px |
| 发送按钮 | 28 × 28px |
| 渐变遮罩 | height 40px |
| iOS 状态栏 | height 54px |
| Dynamic Island | 126 × 36px |
| Home indicator | 134 × 5px |
