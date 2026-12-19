# 锅铲电台互动工作台｜Google Sheets 云端同步设置

本网站托管于 GitHub Pages，前端通过 Google Identity Services 登录，并使用 Google Sheets API 直接读写同一份协作工作簿。无需 Apps Script、无需服务器，也不要在网页或 GitHub 中放置 Client Secret。

## 一、建立共享 Google Sheet

1. 下载 `锅铲电台_GoogleSheets协作模板.xlsx`。
2. 上传到 Google Drive，右键选择「使用 Google 表格打开」，再另存为 Google Sheets 格式；或者新建一份空白 Google Sheet。
3. 将工作表标签命名为 `CollabLog`。
4. 第一行必须按以下顺序填写，不能改名或调换：

   `eventId | entityType | entityId | action | payloadJson | actor | createdAt`

5. 将这份 Google Sheet 分享给所有工委成员，并给予「编辑者」权限。不要设成「知道链接的任何人都可编辑」。
6. 从网址复制 Spreadsheet ID：`https://docs.google.com/spreadsheets/d/【这里是ID】/edit`。

> 网页的「检查／初始化工作表」按钮可以在 `CollabLog` 已存在但第一行为空时写入表头；它不会自动建立不存在的工作表标签。

## 二、启用 Google Sheets API

1. 打开 https://console.cloud.google.com/ 。
2. 建立或选择一个 Google Cloud Project。
3. 进入 APIs & Services → Library。
4. 搜索 `Google Sheets API`，按 Enable。

## 三、建立 OAuth Web Client ID

1. 在 Google Cloud Console 打开 Google Auth Platform（或 APIs & Services → Credentials，界面名称可能因账号而异）。
2. 先完成 Branding / Audience / Data Access 等 OAuth consent 设置。
3. Audience：个人 Gmail 账号通常选择 External；若是同一 Google Workspace 组织内使用，可按组织政策选择 Internal。
4. 若应用仍处于 Testing，必须把每一位工委的 Google 账号邮箱加入 Test users。
5. 进入 Clients → Create Client → Web application。
6. 在 Authorized JavaScript origins 加入 GitHub Pages 的**网站来源（origin）**，例如：

   `https://你的GitHub用户名.github.io`

   注意：这里不要加 repository 路径 `/spatula-radio/`。如果使用自定义域名，则添加自定义域名的 origin。
7. 本机测试可额外加入 `http://localhost:8000`。
8. 建立后复制 OAuth Client ID。前端只需要 Client ID；不要把 Client Secret 放入 HTML、README 或 GitHub。

## 四、将资料填入网站

打开 GitHub Pages 网站 → CLOUD SYNC／云端同步：

- Google OAuth Client ID：粘贴刚建立的 Client ID。
- Google Spreadsheet ID：粘贴 Google Sheet URL 中 `/d/` 与 `/edit` 之间的 ID。
- 工作表名称：`CollabLog`。
- 操作者显示名称：填写自己的工委岗位或称呼。

按顺序操作：

1. 保存连接设置。
2. 点击「Google账号授权」，选择有该 Sheet 编辑权限的 Google 账号并同意授权。
3. 点击「检查／初始化工作表」，确认表头正确。
4. 点击「立即同步」。

首次使用建议每位工委都在自己的浏览器完成授权。所有人必须使用相同 Client ID、Spreadsheet ID 和 `CollabLog`，但各自使用自己的 Google 账号。

## 五、更新 GitHub 仓库（对应现有 spatula-radio）

从目前仓库截图看，`main` 根目录已有 `README.md` 和 `index.html`，GitHub Pages 也已有成功部署记录。更新时：

1. 下载并解压本发布包。
2. 打开 GitHub → `spatula-radio` → `main`。
3. 选择 Add file → Upload files。
4. 上传新版 `index.html`，确认 GitHub 提示覆盖旧文件。
5. 同时上传新版 `README.md`、`GOOGLE_SHEETS_SETUP.md`、`.nojekyll`（如仓库还没有）。
6. Commit changes 到 `main`。
7. 进入 Settings → Pages，确认 Source 仍是 Deploy from a branch、Branch 为 `main`、Folder 为 `/(root)`。
8. 等待 Actions / Deployments 中 `github-pages` 成功，再刷新网站。

最终网站地址通常为：

`https://你的GitHub用户名.github.io/spatula-radio/`

OAuth Authorized JavaScript origin 仍只填：

`https://你的GitHub用户名.github.io`

## 六、同步机制与限制

- 网站先在当前浏览器保存本机状态；点击「立即同步」时，读取云端事件并追加本机尚未上传的事件。
- 事件表保留操作者、时间和变更内容；同一任务／讨论项目按最新事件显示。
- 访问令牌只保留在当前页面内存，不写入 localStorage；令牌过期后需重新点击 Google账号授权。
- 自动同步不是实时协作锁。两人同时编辑同一事项时，最后写入的事件会成为显示版本；重要事项建议指定一名主要负责人。
- Google Sheets API 的 `spreadsheets` OAuth scope 属于敏感权限，授权范围较广。测试阶段可把工委列为 OAuth Test users；若要面向不特定公众开放，需评估 Google OAuth verification 要求。
- 不要将营员私人资料、医疗资料、私人联络方式或未授权照片放入公开网站或不必要的云端字段。
- 定期从网站导出 JSON，并在 Google Sheets 建立版本副本。

## 官方参考

- Google Sheets JavaScript quickstart: https://developers.google.com/workspace/sheets/api/quickstart/js
- Google Identity Services OAuth setup: https://developers.google.com/identity/oauth2/web/guides/get-google-api-clientid
- Google Sheets values.append: https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values.append
- Google Sheets values.update: https://developers.google.com/workspace/sheets/api/reference/rest/v4/spreadsheets.values.update
