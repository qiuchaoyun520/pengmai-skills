# 芃麦印刷 Claude Code Skills

芃麦印刷系统的 Claude Code 知识库 —— 8 个 skill 覆盖报价/拼版/打印下发/订单生命周期/部署/Web业务口径/UI设计规范/印刷专业知识。

## 在新电脑上安装

```bash
# 克隆到 Claude Code 的 skills 目录
cd ~/.claude/skills
git clone <本仓库地址> .
# 或者只拷贝 pengmai-* 开头的文件夹到 ~/.claude/skills/ 下
```

## Skill 清单

| Skill | 用途 |
|---|---|
| pengmai-print-quotes | 报价引擎规则与陷阱、口径三处同步 |
| pengmai-impose-pipeline | 拼版流水线（LayoutEngine 是 Python！）、补白规则 |
| pengmai-work-order-print | 工作单打印下发（B 方案异步、防白出纸） |
| pengmai-order-lifecycle | 订单状态机、追加/重做/超时取消/批次 |
| pengmai-deploy | 三仓库部署链路、踢构建、客户端发版流程 |
| pengmai-web-business | 登录/退出/子账号/通知/支付业务口径 |
| pengmai-ui-design | 商城/客户端 UI 设计规范（品牌色/卡片/布局） |
| pengmai-print-specs | 印刷行业知识（纸张/装订/工艺/行话对照） |

## 维护

新增/修改 skill 后：把对应文件夹更新到本仓库并 push；其他电脑 `git pull` 同步。
