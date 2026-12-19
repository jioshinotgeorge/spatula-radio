# spatula-radio｜锅铲电台互动执行工作台

这是《锅铲电台》营会的互动式执行网站，包含完整企划内容、章节导航、待办事项、讨论记录、成绩及团队画像、M3资源调度模拟，以及 Google Sheets 云端协作入口。

## GitHub Pages 发布

本仓库采用 GitHub Pages，从 `main` 分支根目录发布。请将网站文件命名为 `index.html` 并放在仓库根目录。

更新时直接用新版 `index.html` 覆盖旧版，再提交到 `main`。进入 Settings → Pages，确认 Branch=`main`、Folder=`/(root)`。

## Google Sheets 云端协作

网站使用 Google Identity Services + Google Sheets API。请按 `GOOGLE_SHEETS_SETUP.md` 完成：

1. 建立共享 Google Sheet，工作表标签为 `CollabLog`。
2. 启用 Google Sheets API。
3. 建立 OAuth Web Client ID，并将 GitHub Pages origin 加入 Authorized JavaScript origins。
4. 将 Client ID 与 Spreadsheet ID 填入网站 CLOUD SYNC 页面。
5. 每位工委使用自己的 Google 账号授权，并对同一份 Sheet 拥有编辑权限。

前端不需要 Client Secret。切勿将 Client Secret、密码或访问令牌提交到 GitHub。

## 本机预览

建议使用本机静态服务器，不要直接用 `file://` 测试 Google OAuth。例如：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000`，并把该 origin 加入 OAuth Authorized JavaScript origins。

## 文件

- `index.html`：网站主文件。
- `GOOGLE_SHEETS_SETUP.md`：Google Sheets 与 OAuth 完整设置说明。
- `.nojekyll`：GitHub Pages 静态发布辅助文件。

## 注意

网站可公开访问；Google Sheet 请只分享给工委账号，不要设置成任何人都可编辑。同步采用追加式事件记录，不是实时数据库；多人同时修改同一事项时，以最后写入的事件为准。建议重要待办指定单一负责人，并定期导出 JSON 备份。
