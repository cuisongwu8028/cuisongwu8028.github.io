# 我的导航

一个纯静态的个人导航页，把家里的自建服务、常用开发平台和日常站点收在一个页面上，手机和电脑都能用。

**在线地址**：https://cuisongwu8028.github.io/

## 包含内容

- **家庭服务**：LibreTV、天翼网关管理页、装维界面（标注「仅内网」）
- **开发与部署**：GitHub、Vercel、Cloudflare
- **常用**：豆包、飞书、必应、哔哩哔哩
- **搜索框**：输入关键词回车，直接在必应打开结果

## 技术说明

- 单文件实现：全部 HTML / CSS / JS 内联在 `index.html` 里，不依赖任何框架和 CDN
- 响应式布局：电脑端多列卡片，手机端自动单列
- 深色主题，无外部图片资源，加载快
- 静态资源为 0，只有 `index.html` 一个文件

## 如何更新

1. 在 GitHub 仓库点 **Add file → Upload files**
2. 上传新的 `index.html`（同名覆盖）
3. 提交后 GitHub Pages 会自动重新构建，约 1 分钟生效

也可以直接编辑 `index.html`：仓库页面打开文件 → 右上角铅笔图标 → 修改 → Commit changes。

## 部署方式

通过 **GitHub Pages** 托管：

- 仓库：`cuisongwu8028/cuisongwu8028.github.io`
- 源：`main` 分支 / `/ (root)`
- HTTPS：自动签发
- 费用：免费，无需备案

## 说明

家庭服务类链接使用的是局域网地址（`192.168.1.x`），只有连上家里 WiFi 时才能打开；如需外网访问，需自行配置端口映射或 Cloudflare Tunnel 等内网穿透方案。
