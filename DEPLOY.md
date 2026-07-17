# GitHub Pages 部署

线上站点从 `gh-pages` 分支的根目录发布。Vite 的 `base` 是 `./`，因此构建产物同时兼容用户根站点和仓库子路径。

## 发布流程

源码保存在 `main` 分支。发布新版本前依次执行：

1. `npm ci`
2. `npm run typecheck`
3. `npm run test`
4. `npm run build`
5. `npm run test:assets`
6. 将 `dist/` 中的文件提交并推送到 `gh-pages` 分支根目录

在仓库 **Settings → Pages** 中，Source 设置为 **Deploy from a branch**，分支选择 `gh-pages` 和 `/ (root)`。

## 本地发布前验收

```powershell
cd "D:\Git code\答题系统\web-app"
npm ci
npx playwright install chromium webkit
npm run check
```

其中 `test:assets` 会验证入口和延迟加载的 CSS/JS 使用相对路径，并确认文件真实存在，从而防止 Pages 资源 404。

## 本地预览生产构建

```powershell
npm run build
npx vite preview
```

部分浏览器会限制 `file://` 下的 ES Module，因此不要直接双击 `dist/index.html`。

## 数据说明

Excel 只在浏览器本地解析，不上传到 GitHub 或服务器。用户首次选择文件后，浏览器会使用 IndexedDB 缓存上次题库和 Sheet 选择，以便刷新后自动恢复。部署站点本身不包含 `pc-app` 题库。
