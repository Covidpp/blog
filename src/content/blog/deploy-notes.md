---
title: 建站笔记:为什么把博客放在 EdgeOne Pages
description: 对比 GitHub Pages、Cloudflare Pages 和腾讯 EdgeOne Pages 在国内的可达性与速度之后,我选了最后一个。
pubDate: 2026-12-01
updatedDate: 2026-12-01
category: 建站
tags: [建站, EdgeOne]
---

博客要给人看,第一硬指标是「国内能不能打开、快不快」。部署之前我把主流的免费方案都查了一遍(2026 年 12 月的社区实测),结论记录如下。

## GitHub Pages:薛定谔的可用

`*.github.io` 背后的 185.199.x IP 段会被间歇性 SNI 阻断,不同地区、运营商、时段表现都不一样:有人实测全部 200、延迟两百毫秒,更多人直接白屏。拿它当主站,等于让读者抽奖。

## Cloudflare Pages:域名是坑

- `pages.dev` / `workers.dev` 共享域名自 2022 年起就被 DNS 污染,国内基本不可用,后者甚至会解析到 Facebook 的 IP 段
- 绑定自定义域名后可用,但免费版没有中国节点,国内流量绕行美国西海岸,实测 TTFB 300–600ms,晚高峰更慢
- 官方禁止「优选 IP」这类操作,被发现有封号风险

## EdgeOne Pages:目前的最优解

腾讯云的静态托管平台(现在叫 EdgeOne Makers):

- 免费、免备案,连接 GitHub 仓库后每次 push 自动构建部署
- 依托腾讯的边缘节点,社区实测国内访问普遍 0.2–0.4 秒
- 自带 SSL 证书和预览域名,也提供 `edgeone` CLI 做命令行部署

## 部署流程(记录备查)

1. 源码推到 GitHub
2. EdgeOne Pages 控制台导入仓库,框架选 Astro,输出目录 `dist`
3. 等构建完成,拿到 `*.edgeone.app` 预览域名
4. 之后每次 `git push` 自动重新部署

再往后如果想追求极致速度,可以考虑买个域名做个人备案、切大陆节点——那是后话,先把内容写起来要紧。
