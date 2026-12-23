---
name: pengmai-ui-design
description: 芃麦印刷商城/客户端 UI 设计规范。做新页面、改界面、设计组件时使用。覆盖品牌色、卡片风格、布局套路、动效基调，产出自动是芃麦风格而非模板味。
---

# 芃麦印刷 UI 设计规范

## 品牌色（Tailwind 变量）
- 主色 --primary: #024AD8（品牌蓝），前景白
- 侧栏主色 --sidebar-primary: #5145F5
- 价格专用字体 --font-price: Bahnschrift/DIN Alternate/Inter（价格数字必须用它）
- 图标：lucide-react，禁止混用其他图标库

## 客户端（exe）设计语言
- 左侧深色侧栏 #101828 宽 190px，内容区留呼吸间距（margin-left:222px + padding）
- 内容区背景 #f4f6fb，卡片白色 + ring-1 ring-slate-100 + shadow-sm
- 表格：表头 bg-slate-50 text-xs slate-500，行 hover:bg-slate-50/70，圆角 rounded-xl 容器
- 状态徽标：圆角 md + 边框 + 11px（amber 待付款 / blue 已付款 / violet 生产中 / emerald 完成 / red 退单）
- 操作分层：主操作实色按钮常显，低频操作收「更多」下拉，危险项红字
- 动效基调：fade-in slide-in-from-bottom-2 duration-300，不搞浮夸动画

## 商城（浏览器）设计语言
- 容器 max-w-[1200px] 居中（客户端内才放开全宽）
- 卡片 rounded-2xl border-border bg-card，hover:border-primary/30 hover:shadow-xl hover:-translate-y-1
- 价格显示：text-price + fontFamily var(--font-price)，禁止普通字体
- 按钮：主按钮 bg-primary 圆角 xl，次按钮 border+primary 文字
- 空态：大图标 opacity-30 + 一句说明 + 行动按钮，不放空白
- 加载：Loader2 animate-spin + 明确文案（「正在计算报价…」而非空白）

## 布局套路
- 页头：面包屑（首页 > 分类 > 产品）+ 右侧主操作
- 筛选行：搜索框最左 → 快捷按钮 → 下拉们 → 日期选择器，全部 h-9 同高
- 表格操作列：文字按钮优先，图标必须有 title，破坏性操作放「更多」
- 弹窗：max-w-md/sm、标题带图标、描述一行说明、底部右对齐按钮（取消在左）
- 移动端：md: 断点适配，桌面客户端（__PENGMAI_DESKTOP__）全宽 max-w-none

## 文案基调
- 中文为主，按钮用动词（「继续支付」不是「支付」）
- 错误提示说人话+给出路（「请联系客服」附上怎么做）
- 数字用 tabular-nums 等宽对齐
