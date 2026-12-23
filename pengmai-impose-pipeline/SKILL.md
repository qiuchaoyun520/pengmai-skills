---
name: pengmai-impose-pipeline
description: 芃麦印刷拼版流水线知识。改拼版、翻书、出版相关代码时使用。覆盖 LayoutEngine 技术栈、补白规则、翻书生成、拼版任务队列、常见雷区。
---

# 芃麦印刷拼版流水线

## 技术栈（别搞混）
- **拼版引擎 LayoutEngine = Python**（FastAPI + PyMuPDF/pdfimpose + Pillow），Docker 部署，端口 8000
- **客户端壳 = Rust（Tauri 2）**——壳不是拼版！
- 引擎仓库在 D:/Desktop/project_20260508_085836/LayoutEngine（131 个 py 文件）
- PENGmaiPC 通过 `src/lib/imposition/layout-engine-client.ts` 调引擎

## 内页补白规则（pagesForBinding）
- 补白单位与引擎 booklet_service.pages_per_sheet 一致：
  - 胶装/锁线/精装：补满整张大纸（引擎先补到 4 的倍数，再补到每张纸页数）
  - 骑马钉：4（一套贴）
  - 无装订（皮纹纸）：双面 2、单面 1
- 每张大纸页数 = 报价 copiesPerSheet × 2（一格=一本道对，双面每格 4 页）
- 42P 胶装要补到 48P（不是 44）——引擎实际用 48 页，书脊也按 48/2 算

## 翻书（flipbook）
- 从拼版大版裁回页序；几何用 impose_config，横版 TrimBox 不可靠
- 状态机：generating → ready/failed；generating 超 30 分钟视为残留锁（自动重排）
- 封面/封底预览取自拼版封面大版（正面封四|书脊|封一，反面封三|封二）
- 存量 v2 翻书靠后台扫描慢慢补，别当 bug
- 只有拼版完成且有 result_content_url 的单才生成（flipbookEligible）

## 拼版任务队列
- 入队：src/lib/imposition/enqueue.ts；重活闸门：heavy-job-gate.ts
- 「等待」不是「计算」：实测单任务只要 2.4GB/8 秒，线上慢是排队
- HEAVY_GATE_SLOTS 的「55 倍内存」说法对大文件不成立，别拿 OOM 反对加并发
- calculate 与 impose 的缩放口径必须一致（calculate 按成品尺寸算几何）

## 折页/单张特殊规则
- 折页/单张出血恒 3mm；折页只出一份大版
- 横版胶装展开页放得下就别转 90°
- 多页单张奇数双面=每页 1 产品且不拼全白背面
- 混拼多文件/共背/皮纹纸封底三种模式在 quick-order、Web 产品页、批次单三入口都要同步
