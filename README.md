# blog

个人博客,基于 [Astro](https://astro.build) 构建,托管在腾讯云 [EdgeOne Pages](https://edgeone.cloud.tencent.com/pages)(国内访问快、免费、免备案)。

## 技术栈

- **Astro 5** —— 静态站点生成器,零默认 JS,构建产物是纯静态 HTML
- **Markdown 写作** —— 文章都在 `src/content/blog/` 目录下
- **EdgeOne Pages** —— 连接 GitHub 仓库,push 自动构建部署

## 本地开发

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # 构建产物在 dist/
npm run preview  # 本地预览构建结果
```

## 写新文章

在 `src/content/blog/` 下新建一个 `.md` 文件:

```markdown
---
title: 文章标题
description: 一句话摘要,会显示在首页卡片和 meta description 里
pubDate: 2026-12-02
tags: [随笔]
---

正文用 Markdown 写,支持 GFM 表格、代码块等。
```

保存后 push 到 GitHub,EdgeOne 会自动重新部署。

## 站点信息

博客名、作者、描述、导航都集中在 `src/consts.ts`,改这一个文件即可。

## 部署到 EdgeOne Pages(首次)

1. 登录腾讯云控制台,搜索 **EdgeOne**,进入 **Pages**(控制台里也可能叫 Makers)
2. 创建项目 → **导入 Git 仓库** → 授权 GitHub → 选择本仓库
3. 构建配置:框架预设选 **Astro**(会自动识别;若手动填:构建命令 `npm run build`,输出目录 `dist`)
4. 点部署,完成后会分配一个 `*.edgeone.app` 的域名,国内可直接访问
5. (可选)绑定自定义域名:项目设置 → 自定义域名 → 添加域名,按提示加 CNAME 记录即可,无需备案

## 部署后记得改

- `astro.config.mjs` 里的 `site` 换成最终域名(影响 RSS 里的链接)
- `src/pages/about.astro` 里的 GitHub / 邮箱占位改成真实信息
- `src/consts.ts` 里的站名和作者名

## 常见问题

- **线上构建失败提示 Node 版本**:Astro 5 需要 Node ≥ 18.17,在 EdgeOne 构建设置里选 Node 20 或 22
- **本地端口被占用**:`npm run dev -- --port 4322`
- **改了代码线上没变**:确认 push 成功,然后去 EdgeOne 控制台看构建状态,浏览器 Ctrl+Shift+R 强刷
