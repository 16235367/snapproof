# SnapProof — 网页缺陷证据盒（Redacted Bug Evidence Pack）

**100% 离线、零云端上传、真·像素级打码脱敏的 Chrome / Edge 缺陷证据打包扩展。**

- 🌐 **官网与隐私政策**：[https://snowy-frog-05f2.chenzhongtian028.workers.dev](https://snowy-frog-05f2.chenzhongtian028.workers.dev)
- ⚡ **官方爱发电主页（Pro 离线授权码 / 更新支持）**：[https://ifdian.net/a/snapproof](https://ifdian.net/a/snapproof)

---

## 为什么做 SnapProof？

在给客户提 Bug 或交付验收截图时，常见两个让人头疼的痛点：
1. 普通截图工具只是“盖一层黑框”，或者要求把客户测试环境页面上传到第三方云端、绑定账号并按月收订阅费；
2. 截完图一不留神把地址栏里的 `?access_token=...` 或客户敏感订单信息一起发进了工单或邮件。

**SnapProof** 把整条流程压缩成 100% 本地离线的一步闭环：
1. **点击图标截取当前可见视口**（仅在主动点击时触发，后台零驻留）
2. **拖拽实色遮罩打码 + 高亮框/序号标注**（导出前直接光栅化烧录进 PNG 像素，绝不保留底图或撤销图层）
3. **自动剥离 URL Query / Fragment 敏感参数**（默认开启，可按需手动切换）
4. **一键导出自包含 ZIP 证据包**：
   - `report.html`：离线可打开、严格 HTML 转义防 XSS、零外部字体/脚本请求，可直接发给甲方或同事
   - `evidence-*.png`：已烧录脱敏截图
   - `evidence.json`：结构化复现步骤、环境元数据与文件哈希
   - `SHA256SUMS.txt`：完整 SHA-256 校验清单

---

## 安全与最小权限承诺

- **权限严格仅含 `activeTab` 与 `storage`**（无 `<all_urls>`、无 `cookies`、无 `webRequest`、无内容脚本注入）
- **扩展页面 CSP 锁死 `connect-src 'none'`**，物理层面不发起任何外网数据上报
- **抗休眠本地脱敏草稿**：仅将已光栅化脱敏的结果保存在本地 IndexedDB，浏览器重启后可恢复，支持一键清空

---

## 免费版 vs Pro（一次性买断，无月费）

| 功能 | Free（永久免费） | Pro（v1.x 一次性离线买断） |
| :--- | :---: | :---: |
| 主动截取当前可见视口 | ✅ | ✅ |
| 真·像素级不可逆打码与标注 | ✅ | ✅ |
| URL 敏感参数自动剥离 | ✅ | ✅ |
| 单条证据 ZIP 导出（无水印、不限次） | ✅ | ✅ |
| 多图会话证据包（最多合并 20 张到一份报告 ZIP） | 单条 | ✅ |
| 甲方验收（Client Sign-off）与安全排查模板 | 默认 Bug 模板 | ✅ |
| 自定义团队报告页眉 & 完整 Markdown 一键复制 | 基础 | ✅ |
| 离线 Ed25519 授权激活（断网可用、不绑硬件） | — | ✅ |

👉 前往官方爱发电主页支持与获取 Pro 离线授权码：[https://ifdian.net/a/snapproof](https://ifdian.net/a/snapproof)
