# 免邀请码 · 公开测评版（GitHub Pages）

「测测你的灵魂对应哪位历史人物」纯静态版：点开即测，**无需邀请码、无后端**。

## 文件

- `index.html` —— 整个站点（单文件，含题库/逻辑/样式）
- `.nojekyll` —— 让 GitHub Pages 跳过 Jekyll 处理（空文件即可）

## 上传到 GitHub

1. 在 GitHub 新建一个**空仓库**（如 `soul-test-free`，不用勾选 README）
2. 进入仓库 → **Add file → Upload files** → 把 `index.html` 和 `.nojekyll` 拖进去 → Commit
   - （或用 git：`git init` → `git add .` → `git commit -m "init"` → 推送到仓库）
3. 仓库 **Settings → Pages**
   - Source 选 **Deploy from a branch**
   - 分支选 `main`，目录选 `/(root)` → **Save**
4. 等约 1 分钟，访问：
   `https://<你的用户名>.github.io/<仓库名>/`

## 注意

- ⚠️ `*.github.io` 在国内经常打不开/很慢，**正式给国内用户用建议绑 EdgeOne（需自定义域名）**；GitHub Pages 适合先跑通、做备份或海外用户。
- 想改内容：直接编辑 `index.html` 里的 `const R=...`（结果文案）、`const Q=...`（题库）、`const RF=`/`const RM=`（女/男人物）。
- 换题库后无需构建，重新上传 `index.html` 即可。

## 免费版包含

- 测试前选性别（女生用女性人物、男生用男性人物）
- 40 道题、7 种人格结果 + 本周运势/本周建议
- 不含 AI 深度解读（那需要后端）
