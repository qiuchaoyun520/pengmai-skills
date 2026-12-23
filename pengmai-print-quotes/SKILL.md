---
name: pengmai-print-quotes
description: 芃麦印刷报价/价格体系的规则与陷阱。改报价、算价、价格体系相关代码时使用。覆盖 calculate-price 引擎、印色/装订名称归一化、口径三处同步清单、区间价与组合装订。
---

# 芃麦印刷报价规则

## 引擎位置
- 核心引擎：`src/app/api/calculate-price/route.ts`（~1300 行），Post 版本 `/api/order/price/calculate`
- 价格表：`price_items` 表，按 fee_type（印刷费/工艺费/表面处理费/装订费）分类
- 区间价：`src/lib/pricing/range-price.ts`（pickRangePrice / rangeChargeAmount）

## 印色归一化（容易踩）
- 数据库统一存「彩印」和「黑白」
- 前端「彩色」→彩印；「黑白/单色/单黑」同义
- 显示时「单色」要显示成「黑白」（getPrintColorDisplayName）

## 装订费匹配（重灾区）
- 价格表装订费**按方向分开定价**（竖版胶装/横版胶装是两个价格项）
- 没有「无线胶装」价格项——无线胶装=竖版胶装或横版胶装，必须先确定方向
- 用 `normalizeBinding`（src/lib/imposition/binding-normalize.ts）统一解析，不要手写精确匹配表
- Web 端可能下发展示前缀（「常见工艺-扣条」），查价前必须脱前缀
- **锁线精装 = 两道工艺分开收费**（锁线 + 精装各一条），不能只匹配第一条（getSplitBindingGroups）
- 区间价里装订名写法随意（有方向/裸名/换词序），用 getBindingRangeAliases 加候选

## 口径三处同步（改一处必须同步其余）
1. 印色映射表 PRINT_COLOR_MAP：Web 产品页 / multi-order 配置页 / multi-order/page.tsx 三张同名表
2. 内页页数折算 pagesForBinding：产品页 / 购物车 / 配置页
3. spec_params 键：buildOrderSpecParams（PengmaiWeb）写入的键 = 后端读取的键
   - 历史格式：camelCase（bindingMethod）与中文键（装订方式）并存，读时两个都认
4. 无装订（皮纹纸）：bindingMethod='无装订'/'页边两钉' 原样下发，不兜底成胶装；
   不传 cover，否则后端白算封面费；封面单面/书脊填充这两个键不收

## 报价显示规则
- 出血恒 3mm（客户选「已出血」则不加）
- 折页只出一份大版（quantity=1）
- 拼不下不许 max(1,..) 硬塞，要报错
- 进度按页(面)不除2、实际用纸按张除2
- 不干胶：不选印面/印色（价格表这两列是「-」），按材质+尺寸拼版算张数
- 混合尺寸 PDF：内页 P数=跨页×2，不是总页数−4；判定要逐页看尺寸
