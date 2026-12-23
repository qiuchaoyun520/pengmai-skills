---
name: pengmai-deploy
description: 芃麦印刷三仓库部署机制。发版、部署卡住、确认上线时使用。覆盖 PengmaiWeb/PENGmaiPC/web_exe 三个仓库的部署链路、踢构建方法、上线探测。
---

# 芃麦印刷部署机制

## 三仓库三条链路
1. **PengmaiWeb**（客户商城，端口 3005）：push GitHub → Action 同步 CNB → CNB 自动构建部署
2. **PENGmaiPC**（PC 后台+接口，同域 3005）：同上（sshinelt/PENGmaiPC.git）
3. **web_exe**（客户端 exe）：不自动部署，本机打 NSIS 包 → 上传 MinIO → 客户端应用内更新或 web 下载页

## 部署卡住怎么办（常见！）
- 特征：push 后 10+ 分钟线上无变化，探测一直是旧版
- 方法 1：推空提交踢构建 `git commit --allow-empty -m "chore: 触发重新构建部署" && push`
- 方法 2：换个来源推（另一台电脑推一次）
- 探测上线：用行为特征探测而非看页面（如改了登录错误文案就 curl 那个接口看文案变化）

## 上线探测脚本模式
```js
// 每 20s 探一次，用「只有新版才有的特征字符串」判断
// fetch 页面 → 正则抽 /_next/static/*.js → 逐个查特征串
```

## web 下载页发版流程（客户端 exe）
1. 升 `src-tauri/tauri.conf.json` + `Cargo.toml` 的 version
2. 打包（见 pengmai-exe-build skill）得到 NSIS setup.exe
3. 复制到 PengmaiWeb `public/downloads/印刷报价系统客户端_vX.Y.Z_x64-setup.exe`
4. 更新下载页 `src/app/client/page.tsx` 的 CLIENT_VERSION
5. PENGmaiPC 数据库 notifications 写一条：type='system', is_global=true,
   data={type:'app_update', version, notes, download_url}
6. push → 全部客户端弹强制更新 + 通知中心红点

## 客户端应用内更新机制（0.1.3+）
- 启动 8 秒后 + 每 10 分钟查更新（tauri updater 配置的 MinIO latest.json + 版本接口双轨）
- 网页通知中心「软件更新」/数据库 app_update 通知 → download_and_install 命令
- 直接 reqwest 下载 setup.exe 到 temp → 等进程退出 → 静默安装 /S → 自动重启
- ⚠️ reqwest 必须 features 含 native-tls（否则 rustls 无 provider 直接 panic = 更新永远卡「正在下载」）
