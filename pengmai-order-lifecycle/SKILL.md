---
name: pengmai-order-lifecycle
description: 芃麦印刷订单生命周期。改订单流程、状态流转、追加/重做/取消/批次时使用。覆盖状态机、未付超时取消、追加单规则、批次工单号、售后联动。
---

# 芃麦印刷订单生命周期

## 状态机
pending(待付款) → paid(已付款) → confirmed(待生产) → processing/producing(生产中)
→ printed(印刷完成) → ready_to_ship(待发货) → shipped/shipping(已发货) → completed(已完成)
- cancelled(已终止) / rejected(已驳回) 可从多个状态进入
- 小程序/员工下单的 pending 是「待确认」不是待付款，不要跟着超时取消

## 未付款超时自动取消（expire-unpaid worker）—— 动取消逻辑必读
- 只处理 source='web' 的单；超时默认 30 分钟（system_config.order_unpaid_timeout_minutes 可覆盖）
- **微信侧 time_expire 只过期交易不回写订单状态**，所以要 worker 兜底
- 取消前先处理微信支付，顺序不能反：
  1. 查单 SUCCESS = 钱已进来，绝不取消（交给回调放行）
  2. 已过期（CLOSED/REVOKED/PAYERROR）→ 直接放行取消
  3. 还挂着（NOTPAY/USERPAYING）→ 先关单，关不掉就跳过下轮再说
  4. 查单失败 → 跳过重试
- 多单合并支付同一 out_trade_no 覆盖多笔：一批里还有一张不需取消 → 整批跳过
- 原则：宁可晚一分钟，不能把已付订单取消掉

## 追加单（append / create-addition）
- 一律生成新订单 is_addition=true，parent_order_id 指向原单
- 金额 = 原单成交单价 × 追加份数，独立付款
- 原单文件服务端复制到新单目录（MinIO copy），客户不用重新上传
- 规格沿用原单，但拼版/生产/出库按新单重走
- 拒绝场景：取消/驳回、支付进行中、有处理中售后、暂停

## 重做单（create-remake）
- 质量问题重印走 remake，不额外收费

## 批次与工单号
- 同批次（batch_no 相同）订单共用工单号，显示 {工单号}-{批次数}-{批次内序号}（如 20-5-1）
- 批次内只有一单则不标注；batch-label.ts 一次查完整批避免 N+1
- 客户搜索支持 batch_order_no（报批次号能查到批内所有子单）

## 售后联动
- 有处理中的售后 → 不能追加、不能取消
- 终止（terminate_state）→ 订单显示「已退单待退款/已退单已退款」
