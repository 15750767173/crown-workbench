# 望辰-Crown事业部工作台 · 源码协作包

本仓库 `src/` 目录存放工作台的可搬移源码，供**其他电脑、其他 WorkBuddy 账号**拉取后继续补充与优化。

## 目录结构（解压后放回项目根）

```
.workbuddy/build/*.py           构建与刷新脚本（pull_live → pull_extra → parse_commission → prepare_crown2 → build_crown2 → push_gh）
.workbuddy/build/crown2_tpl.html   页面模板（单文件 HTML，__DATA__ 占位）
.workbuddy/build/build_pub.js     公网加密页构建（PBKDF2+AES-256-GCM）
data/*.json                     已计算数据 + 附加数据（薪资/品效/入离职/人-品）
.workbuddy/live/*.json          提成解析中间件
```

## 在新电脑 / 新 WorkBuddy 账号下恢复

1. 把本仓库 `src/` 下的 `crown_src.tar.gz` 下载并解压到任意项目目录（保持相对结构）。
2. 在新 WorkBuddy 账号中完成三件事：
   - 连接金山文档（`kdocs` 连接器）——用于 `kdocs_api.mjs` 拉主表/提成表/薪资表
   - 连接钉钉（`dws`）——用于 `pull_attendance.py` 拉考勤
   - 准备 GitHub token，写入 `.workbuddy/secrets/github_token.txt`（或环境变量 `GITHUB_TOKEN`）
3. 运行 `python .workbuddy/build/refresh_daily.py --force` 即可重新拉数、重建并覆盖页面。
4. 运行 `python .workbuddy/build/push_gh.py --rebuild` 推送公网加密页。

> 所有脚本的路径已改为相对路径（按脚本自身位置推导项目根）与 `~/.workbuddy` 用户目录，
> 换电脑/换账号不需要改任何路径。
