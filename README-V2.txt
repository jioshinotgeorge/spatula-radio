锅铲电台｜Schema V2 升级包

文件：
- index.html：GitHub Pages 网站入口
- Code.gs：Google Apps Script 后端（含 V1 -> V2 非破坏性迁移）
- worker.js：Cloudflare Worker API 代理
- DEPLOYMENT-GUIDE-V2.md：完整部署与验收步骤
- QA-REPORT-V2.txt：本地语法及模拟测试报告

重要：先备份，再部署新版 Code.gs，运行 initializeSchemaV2()，最后更新 Worker 与 GitHub Pages。不要运行 initializeSchemaV1()，不要用系统重置来迁移数据。
