---
name: pengmai-work-order-print
description: 芃麦印刷工作单打印下发机制。改打印下发、排查打印失败、打印机相关代码时使用。覆盖 B 方案异步架构、60秒反代超时、占位行去重、打印探测、纸张匹配。
---

# 芃麦印刷工作单打印下发

## 为什么是异步架构（B 方案）—— 动这段代码必读
- 浏览器 → PC 应用前面有群晖反代（fanmai.synology.me:8007），proxy_read_timeout=60s
- 引擎灌文档动辄 1~2 分钟：浏览器 61s 必报「网络错误」，服务端其实成功了
- 历史事故：2026-09-30 一下午 4 次下发 4 次误判失败，操作员重点 → 同一单灌两遍白出一份纸
- 所以拆成两段：
  - **同步段**（/api/production/print-job）：订单/机器/定稿/去重校验/建占位行，毫秒级，立刻返回
  - **异步段**（print-async-dispatch.ts）：真正的引擎调用，fire-and-forget，跑完更新占位行
  - 占位行 print_jobs.status='dispatching' → submitted / unconfirmed；check-status 2 秒轮询
- 异步段函数**没人等它**：异常必须全部吞掉并落库，否则没人知道

## 核心文件
- src/lib/print-async-dispatch.ts — 异步执行器
- src/app/api/production/print-job/route.ts — 同步段 + humanizePrintError
- src/lib/print-job-status.ts / print-job-watch.ts — 状态与轮询
- src/lib/print-tray-fit.ts — 纸张/纸盒匹配

## 下发失败后的「回头认一次」
- probeJobOnPrinter：按 printer_job_name 查打印机上有没有这单（引擎 /api/printer/print-job-status）
- 下发失败但打印机实际收到了 → 认领 job_id，避免重复灌

## 去重（防白出纸）
- 下发前按订单/机器/定稿去重校验；机器忙时按保留队列发送，不重复弹窗

## 打印机探测
- RICOH：@PJL DINQUIRE（返回 "?" = 参数不存在）
- 佳能：看 IPP job-creation-attributes-supported
- ⚠️ 参数名别猜，先用探测命令确认

## 打样
- isSample=true：1 份 + 打样单；提交成功后要在该机器补一张打样单
- 引擎请求的 sourceKey（MinIO 对象 key）**不能漏**，漏了引擎回「缺少 PDF」
