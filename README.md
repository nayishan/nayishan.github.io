# 贾明伟的技术博客

[访问博客](https://nayishan.github.io/) · [英文 PostgreSQL RSS](https://nayishan.github.io/feed.xml)

GitHub Pages 从 main 分支的根目录构建 Jekyll 站点。

## 写文章

在 `_posts/` 下新建 `YYYY-MM-DD-title.md`，标题部分建议用小写英文和连字符。以 `2027-01-05-wal-notes.md` 为例，文件开头写入以下内容。

```markdown
---
layout: default
title: "Notes on WAL"
date: 2027-01-05 09:00:00 +0800
lang: en
category: knowledge
tags: [postgresql]
---
The first paragraph appears on the home page.

## Details

Write the rest here.
```

首段作为首页摘要。日期使用上海时间，未来文章需要在日期到达后重新构建。每篇文章只选一个分类，技术研究、学习笔记和知识分享用 `category: knowledge`，生活、旅行、会议经历和个人感悟用 `category: life`。首页自动按发布时间倒序展示并支持筛选。

英文 PostgreSQL 文章使用 `lang: en` 和 `tags: [postgresql]`，RSS 自动收录最新 20 篇符合条件的全文。其他主题可省略该标签，中文文章使用 `lang: zh-CN`。代码块用三个反引号围起，在开头标明 sql、c 等语言。表格可参考首篇文章。

## 图片与简介

把图片放进 `assets/images/`，在正文写 `![页面映射示意图]({{ '/assets/images/mapping.png' | absolute_url }})`。绝对地址也方便 RSS 阅读器加载图片。

修改 `index.md` 的首页简介和项目、`about.md` 的个人经历。姓名、邮箱和项目链接在 `_config.yml`，公共导航在 `_layouts/default.html`，样式在 `assets/css/style.scss`。

## 发布

确认 Settings → Pages 选择 Deploy from a branch、main 和 / (root)。在仓库根目录运行以下命令，按实际修改选择文件。

```sh
git add _posts assets index.md about.md _config.yml
git commit -m "Publish blog update"
git push origin main
```

在 Actions 查看 Pages 构建结果，成功后检查首页和订阅源。以后绑定 blog.nayishan.top 时，配置 DNS 和 Pages 自定义域名，同步修改 `_config.yml` 的 url 并检查 HTTPS。
