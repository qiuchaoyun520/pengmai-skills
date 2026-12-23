---
name: pengmai-web-business
description: 芃麦商城客户端/Web 业务口径。改登录、退出、子账号、通知、支付、购物车时使用。覆盖双 origin 存储陷阱、退出凭证清单、员工子账号权限、通知已读落库。
---

# 芃麦商城 Web/客户端业务口径

## 登录与退出（大坑区）
- **双 origin 存储区**：登录页 = tauri.localhost，工作台 = 远程 origin（110.42.239.85:3005）。
  两边 localStorage 不互通！清登录态必须两边都清
- **退出凭证三件套**（漏一个就免密进入）：session_bridge.bin + login.dat（壳 config 目录）+
  WebView sessionStorage/localStorage 全清
- **删除顺序**：先删壳凭证 → 再 navigate 回登录页。反过来 autoLogin 查询先于删除执行 → 免密进入
- autoLogin（app.html）必须只信壳凭证 load_session_bridge，不能读本页 localStorage（退出只清后台区）
- 登录挤下线：createSession 带 device（desktop/web）；同设备覆盖不踢，异设备 30 秒宽限
- 设备标识走 body.device，不要自定义 header（CORS 预检白名单不含）

## 员工子账号
- 表 customer_sub_users，只此一张，**不同步 PC 后台 customers**（员工是客户公司的员工，不是我们的客户）
- 登录：不管账号格式（含 11 位数字）都先查子账号表，NOT_FOUND 才回退客户/员工
- 支持用户名或手机号登录（手机号 11 位校验）；用户名允许中文但禁纯数字
- 权限：can_order / can_view_price / can_view_all_orders / can_statement
- 前端必须保留 sub_user 字段（toUser 别丢），否则员工被当主账号
- exe 侧栏按权限过滤：员工管理 __owner_only__；下单/购物车 can_order；对账 can_statement

## 通知
- 已读必须落库：markNotifRead（单条）/ markAllNotifRead（全部）——只改本地状态刷新就回来
- read-all 必须 or 条件：customer_id=我 OR is_global=true（漏 is_global 则公告清不掉）
- 客户端托盘闪烁由 desktop-bridge 轮询驱动；未读数没变化不要重复 set_taskbar_badge（会重启闪烁线程=乱闪）
- 闪烁间隔 3 秒

## 支付
- PaymentSheet 四通道：授信（payWithCredit）/ 预存余额（payOrder）/ 积分（1000分=¥10）/ 微信扫码
- 授信支付订单仍记未付款（占额度，待对账）
- 微信 Native 扫码：待付款单合并付（2~10 笔），付款结果以服务端查单为准
- 签名/密钥：TAURI_SIGNING_PRIVATE_KEY 未配置，updater 签名产物关闭（createUpdaterArtifacts:false）

## 订单列表（桌面表格）
- 首列两行：订单号在上、上传文件名在下（firstOrderFileName 兼容三种 files 格式）
- 操作分层：主操作（继续支付/详情）常显；低频（追加/退款/售后/删除）收「更多」下拉
- 追加数量走 append_info（详情接口）校验资格与成交单价
- 预览列三态：有文件=缩略图点放大；flipbook.ready=翻书入口（书徽章）；无文件=灰占位
