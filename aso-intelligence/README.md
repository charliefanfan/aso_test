# ASO Intelligence Dashboard

静态网站，无 AI API、无服务器、无账号认证。示例数据为虚构数据。真实 CSV 和历史记录只保存在当前浏览器的 localStorage；不跨设备同步，也不加密。请勿在共享设备使用。GitHub Pages 网站通常公开，Private 仓库不等于私人网站。若必须限制访问，请先不要开启 Pages，改用具备服务端认证的托管方式。

## 部署
1. 创建 GitHub 仓库 aso-intelligence。
2. 上传 index.html、.nojekyll、README.md、.gitignore 到仓库根目录。
3. Settings → Pages → Deploy from a branch → main → /(root) → Save。私人仓库的 Pages 可用性取决于 GitHub 套餐。
4. 等待部署后打开 Pages 提供的网址。

## 使用
上传同一 App、相同日期及地区范围的两份 CSV。历史数据按日期合并；记录 ASO 修改后可比较前后 7/14/30 天。定期导出 JSON 备份。原本本地 HTML 的数据不会自动迁移，请使用备份恢复。
