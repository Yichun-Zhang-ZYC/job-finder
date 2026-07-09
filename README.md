# Daily Job Finder

一个纯静态、单文件的岗位搜索小工具。打开页面后点「搜索」，会现场从几个每天自动更新的公开 GitHub 岗位列表仓库拉取数据，按你选的条件（intern/new grad、graduation term、category、degree、visa sponsorship、时间范围）筛选，返回一个可以直接复制粘贴的岗位列表（公司、职位、地点、发布时间、申请链接）。

没有后端、没有数据库、不收集任何数据 —— 所有请求都是从你自己的浏览器直接发到 GitHub，简历也只在本地浏览器里解析，不会上传到任何地方。

## 部署到 GitHub Pages（3 分钟）

1. 在 GitHub 上新建一个仓库（public，随便起名，比如 `job-finder`）。
2. 把这个文件夹里的 `index.html` 和 `.nojekyll` 两个文件拖进仓库（GitHub 网页版支持直接拖拽上传，Add file → Upload files）。
3. 进仓库 Settings → Pages，Source 选 `Deploy from a branch`，Branch 选 `main` / `/(root)`，保存。
4. 等 1-2 分钟，页面会在 `https://<你的用户名>.github.io/<仓库名>/` 上线。

如果你已经有 `<用户名>.github.io` 这个仓库（个人主页仓库），也可以把 `index.html` 放进一个子文件夹，比如 `jobs/index.html`，访问地址就是 `https://<用户名>.github.io/jobs/`。

## 以后想改什么

- 数据源写在 `index.html` 顶部的 `SOURCES` 这个数组里。如果某个 GitHub 仓库明年改名/被 archive 了（这类仓库经常按年份重开新仓库），把对应的 owner/repo/branch 换掉就行，不用改别的逻辑。
- Category 关键词、resume 关键词都是简单的字符串匹配，在 `CATEGORY_MAP` / `RESUME_KEYWORDS` 里，可以随时加词。
- 目前默认时间范围是「过去 24 小时」，可以在下拉框里临时切到 3 天/7 天（比如冷门日子 24 小时内没什么新岗位的时候）。

## 已知局限

- Visa sponsorship 的判断完全依赖数据源自己标注的 `sponsorship` 字段，标注为「未注明/Other」的岗位会被保留而不是排除，投之前建议自己再确认一遍。
- New Grad 数据源（`vanshb03/New-Grad-2027`、`SimplifyJobs/New-Grad-Positions`）没有 category/degree/毕业年份字段，Category 和 Graduation 在这个 track 下是靠职位标题关键词做的软匹配，不是硬过滤。
- 简历解析用的是 pdf.js（走 CDN 动态加载），如果 CDN 一时抽风或者浏览器网络策略拦截，会静默失败并提示你手动勾选 Category，不影响搜索本身。
