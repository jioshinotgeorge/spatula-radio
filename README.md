# 锅铲电台｜ON AIR

《锅铲电台》活动执行控制台，用于多设备协作管理营员分组、岗位、章节评分与动态规则。

## 在线使用

https://jioshinotgeorge.github.io/spatula-radio/

## 主要功能

- A–D 四组营员资料与固定岗位管理
- M1、M2、M3、M4、M6 章节计分与复核
- 章节动态分支与锁定状态
- Google Sheets 云端储存，页面约每 5 秒同步
- 编辑密码授权及独立系统重置流程
- 明色／暗色界面切换

## 技术结构

- **GitHub Pages**：托管网页（`index.html`）
- **Cloudflare Worker**：网页 API 中间层
- **Google Apps Script**：后端验证、资料读写与备份
- **Google Sheets**：共享资料与操作记录

## 维护说明

正式入口是根目录的 `index.html`。更新前请先备份；不要在 Apps Script 中重新运行 `initializeSchemaV1()` 来代替日常部署。系统重置会清空当前活动资料，执行前请确认备份与授权。

活动规则及评分口径以最新核准的执行手册为准；未确认项目应保持待确认，不应自行补填。
