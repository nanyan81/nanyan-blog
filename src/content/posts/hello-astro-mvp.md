---
title: "用 Astro 搭起个人博客的最小闭环"
description: "记录一期 MVP 的技术选型与目录结构：以静态内容为主、分层暗黑视觉、按栏目管理 Markdown 文章。"
pubDate: 2026-11-30
category: tech
tags: ["Astro", "博客搭建", "MVP"]
---

搭建个人网站最容易陷入的陷阱，是一开始就追求大而全的功能和厚重的架构文档。一期 MVP 的目标很明确：**先让写作、预览、构建和部署这条最小闭环稳定跑通**。

## 为什么选择 Astro

对于以内容阅读为核心的个人博客，Astro 非常契合：

- **默认零客户端 JS**：页面以纯静态 HTML 输出，加载极快，托管在 Cloudflare Pages 或 GitHub Pages 几乎零成本。
- **类型安全的内容集合**：通过 `src/content.config.ts` 校验每篇 Markdown 文章的 Frontmatter 字段，减少漏填日期或分类的低级错误。
- **按需扩展**：后续如果要加搜索、目录导航或交互组件，可以局部引入而不影响整站性能。

## 新增一篇文章的方式

以后写作只需要在 `src/content/posts/` 目录下新建一个 `.md` 文件，填好基础元信息即可：

```markdown
---
title: "文章标题"
description: "一句话摘要，展示在列表页卡片中"
pubDate: 2026-11-30
category: tech # 或 life
tags: ["标签1", "标签2"]
---

正文从这里开始……
```

本地启动开发环境也只需要一条命令：

```bash
npm run dev
```

把骨架立稳之后，剩下的精力就可以留给真正重要的事情——持续输出。
