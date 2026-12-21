# 锅铲电台 — 云端共享资料后端（第一阶段）

本包只建立连接架构，不定义最终活动资料字段，也不修改现有 `index.html`。

## 架构

浏览器（GitHub Pages） → Cloudflare Worker → Google Apps Script → Google Sheets

- `CloudData`：一笔 JSON 状态、revision、更新时间。
- `ActivityLog`：记录每次成功写入。
- 任何人可读取；写入必须先通过统一密码取得 session token。
- 更新必须携带 `expectedRevision`；版本不一致时返回 `CONFLICT`，不覆盖他人更新。
- 前端之后以 5 秒间隔读取 `/api/state`。

## A. 建立 Google Sheet 与 Apps Script

1. 新建一份专用 Google Sheet（建议不要放个人敏感资料）。
2. 在该 Sheet 选择「扩展功能 → Apps Script」。
3. 将 `Code.gs` 全部复制到编辑器并保存。
4. 在 Apps Script「项目设置 → 脚本属性」新增：
   - 名称：`INITIAL_EDIT_PASSWORD`
   - 值：`6767`
5. 回到编辑器，选择并运行 `setupBackend`，按提示授权。
   - 此函数会把密码转换为 SHA-256，并删除临时明文脚本属性。
   - 确认脚本属性出现 `EDIT_PASSWORD_SHA256`，且不再有 `INITIAL_EDIT_PASSWORD`。
6. 选择「部署 → 新部署 → 网页应用」：
   - 执行身份：我
   - 谁有权访问：任何人
   - 部署并复制 Web App URL（以 `/exec` 结尾）。
7. Apps Script 项目保持私有；不要把 Sheet 的编辑权限公开给活动参与者。

## B. 建立 Cloudflare Worker

1. 在 Cloudflare Dashboard 建立一个 Worker。
2. 将 `worker.js` 内容贴入 Worker 编辑器并部署。
3. 在 Worker 的 Settings → Variables and Secrets 添加：
   - Secret `APPS_SCRIPT_URL`：上一步的 Apps Script `/exec` URL。
   - Variable `ALLOWED_ORIGIN`：GitHub Pages 的网页来源（origin），例如 `https://你的用户名.github.io`。不要在这里加具体 HTML 路径。
4. Worker 的 API 地址会是：
   - `GET https://你的-worker域名/api/state`
   - `POST https://你的-worker域名/api/login`
   - `POST https://你的-worker域名/api/update`

## C. API 格式

登录：

```json
{"action":"login","password":"6767"}
```

成功返回 `token`。之后更新：

```json
{
  "action":"update",
  "token":"登录取得的token",
  "expectedRevision":0,
  "state":{"test":"hello"}
}
```

读取：`GET /api/state`，返回 `state`、`revision`、`updatedAt`。

若版本已被其他设备更新，会返回 `code: "CONFLICT"` 及最新 `current` 状态。前端应先载入最新状态，再让编辑者重新应用更改；不要自动强制覆盖。

## D. 连接验收（接入现有 HTML 之前）

- 两台不同设备打开同一测试页面，均可读取同一份初始资料。
- 未登录直接写入必须失败。
- 错误密码不能取得 token；正确密码可以取得 token。
- 设备 A 更新后，设备 B 最迟约 5 秒内读到新 revision。
- 两台设备基于相同 revision 同时提交时，只允许一个成功，另一个收到 `CONFLICT`。
- 浏览器开发者工具中不应出现密码、Apps Script URL 或 Google 私密凭证。

## 重要说明

- `6767` 是目前的临时共享密码，属于低强度密码；上线前建议更换为更长的随机密码。
- 统一密码只能提供基本编辑门槛，不等于个人身份认证。知道密码的人都能编辑。
- 本阶段没有建立正式数据结构，也没有接入现有页面。待活动资料审核完成后，再设计字段和页面存储适配层。
- Apps Script / Worker 部署后必须实际做跨设备测试；不要在未验收前把系统视为已上线。
