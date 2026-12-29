# MirDoch 的网页导航

一个无需构建、无需后端的静态网页仓库，使用 GitHub Pages 托管。

- 导航首页：https://mirdoch.github.io/
- 第一个门户（GPU 对比）：https://mirdoch.github.io/gpu/
- [V100 对比](https://mirdoch.github.io/gpu/?preset=v100) 会自动选中 Tesla V100 的 PCIe 和 SXM2 版本，每种各有 16 GB 与 32 GB 两档显存。
- [Blackwell 对比](https://mirdoch.github.io/gpu/?preset=blackwell) 筛选整代显卡，预选 RTX 5090 D、5090 D v2、RTX PRO 6000D 和 RTX PRO 5500。搜索支持 `5090D`、`pro6000D` 和 `pro5500` 等简写。
- 仓库：https://github.com/MirDoch/MirDoch.github.io

## 页面结构

```text
index.html      # 中文导航页
favicon.svg     # 网站图标
gpu/index.html  # NVIDIA GPU 对比工具，数据已内嵌
.nojekyll       # 直接发布静态文件
```

GPU 页来自 GPUCompare 项目的 `dist/gpu-compare.html`。首页显示当前型号数和数据快照日期。

参数矩阵和速览卡片显示中国大陆（¥）与美国（US$）的首发建议零售价（MSRP）。点击金额可核对来源。“—”表示当地未发售或没有查到可靠的单卡建议价。CSV 将人民币和美元金额分列，并附上对应的来源链接。

## 发布

在仓库的 **Settings → Pages** 中，将 Source 设为 **Deploy from a branch**，选择 **main / (root)**。以后每次推送到 `main`，GitHub Pages 自动更新网站。

本仓库使用公开仓库的免费 GitHub Pages，无需绑定付费服务器或自定义域名。

## 添加新的门户

1. 在仓库下新建目录，例如 `my-tool/`，放入 `index.html` 和相关资源。
2. 在首页 `index.html` 的 `.portals` 列表中追加一个 `<li>`，将链接设为 `./my-tool/`。
3. 更新首页的入口数量并推送到 `main`。

使用相对路径，使本地预览和线上页面都能正确跳转。导航页不依赖 JavaScript；GPU 工具在浏览器中完成计算。

## 从本地 GPUCompare 更新 GPU 页

在 GPUCompare 项目目录运行：

```powershell
node tools/build-curated.js
node tools/merge.js
node tools/build.js
node tools/check.js
node tools/render-test.js
node tools/render-test.js --blackwell
node tools/render-test.js --v100
node tools/sync-portal.js
git -C portal add index.html gpu/index.html
git -C portal commit -m "Update GPU comparison page"
git -C portal push
```

`sync-portal.js` 会复制最新的单文件页面，并同步首页上的显卡数量与数据快照日期。网页数据取自 NVIDIA 和板卡、服务器厂商的公开资料。推算值用 † 标明，未注明稀疏口径的服务器 Tensor 峰值单独展示。
