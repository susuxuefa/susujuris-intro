<p align="center">
  <img src=".github/assets/hero.jpg" alt="苏酥主站：法律 · 经济 · 工具" width="100%">
</p>

<h1 align="center">苏酥学法 · susujuris.cn</h1>

<p align="center">
  <a href="https://susujuris.cn"><img alt="站点" src="https://img.shields.io/badge/site-susujuris.cn-32689f?style=flat-square"></a>
  <img alt="司法解释" src="https://img.shields.io/badge/%E5%8F%B8%E6%B3%95%E8%A7%A3%E9%87%8A-347-2f6f5e?style=flat-square">
  <img alt="指导性案例" src="https://img.shields.io/badge/%E6%8C%87%E5%AF%BC%E6%80%A7%E6%A1%88%E4%BE%8B-279-2f6f5e?style=flat-square">
  <img alt="概念库" src="https://img.shields.io/badge/%E6%A6%82%E5%BF%B5%E5%BA%93-285-c8923f?style=flat-square">
  <img alt="页面" src="https://img.shields.io/badge/pages-1059-8a8f98?style=flat-square">
  <img alt="许可" src="https://img.shields.io/badge/license-CC%20BY%204.0-8a8f98?style=flat-square">
</p>

<p align="center"><strong>把中国的司法解释与指导性案例整理成能直接读、能直接引的样子；再用经济学和逻辑学的工具，把法条背后的「为什么」讲清楚。</strong></p>

<p align="center">
  <a href="https://susujuris.cn/documents.html">司法文件</a> ·
  <a href="https://susujuris.cn/concepts.html">概念库</a> ·
  <a href="https://susujuris.cn/articles.html">文章</a> ·
  <a href="https://susujuris.cn/data.html">开放数据</a> ·
  <a href="https://github.com/susuxuefa/law-data">数据仓库</a>
</p>

<p align="center">
  <img src=".github/assets/documents.jpg" alt="司法文件：五卷宗" width="49%">
  <img src=".github/assets/interpretations.jpg" alt="司法解释索引：按类型、年份、效力筛选" width="49%">
</p>

## 这个站有什么

| 板块 | 内容 | 规模 |
|---|---|---|
| 司法解释 | 最高人民法院、最高人民检察院发布的解释、规定、批复、安排、规则；每条标效力状态 | **347** 条（现行有效 297 · 已被修改 50） |
| 指导性案例 | 最高人民法院指导性案例 1–279 号，按案由、年份、关键词可查 | **279** 篇（参照 273 · 不再参照 6） |
| 检察案例 | 最高人民检察院指导性案例，按批次与罪名收录 | **261** 篇 / 63 批 |
| 法答网答问 | 最高人民法院法答网精选答问，按主题与法条筛选 | **39** 批 / 173 问 |
| 概念库 | 法学 169 · 经济学 51 · 法经济学 23 · 心理学 21 · 逻辑学 21 | **285** 条，108 条有独立释义页 |
| 资源库 | 实测可访问的法规、案例、检索工具与数据平台 | **108** 个，分 8 类 |
| 文章 | 法经济学笔记，从科斯定理、汉德公式到效率违约 | **7** 篇 |

全站 **1059** 个页面，纯静态 HTML + CSS + 原生 JS，没有框架、没有数据库、没有第三方追踪（只保留自建的匿名访问计数）。

## 为什么值得看

- **效力状态是核对过的，不是抄来的。** 347 条司法解释的「现行有效／已被修改」以国家法律法规数据库（flk.npc.gov.cn）为准，官方库 859 条记录逐条过了一遍，已废止的 158 条不收，被修改的旧版照收但标明——引用旧文书时最需要看到的就是这一栏。
- **每条都能引。** 正文照官网原文，页尾给官方链接、文号、公布与施行日期，可直接进脚注。
- **释义写得能看懂。** 每条概念按「定义 → 机制或直觉 → 边界与相邻概念」三段写，不用空话，也不装作比读者懂得多。
- **数据是真的开放。** 元数据 CSV / JSON 按 CC BY 4.0 发布，全文 Markdown 在 [law-data](https://github.com/susuxuefa/law-data)，正文本身依《著作权法》第五条不受著作权保护。

<p align="center">
  <img src=".github/assets/concepts.jpg" alt="概念库：285 条，五个学科" width="49%">
  <img src=".github/assets/cases.jpg" alt="指导性案例索引" width="49%">
</p>

## 写作原则

1. 只写自己有把握的；拿不准就标明不确定。
2. 不编造法条编号、判例号、年份与统计数字；每个数字都能回到来源。
3. 释义不用空话，尽量把「为什么」讲清楚。
4. 页面没有广告，也没有第三方追踪。

## 开放数据

- 数据与下载（口径、版本、引用格式）：https://susujuris.cn/data.html
- 数据仓库（全文 Markdown + CSV / JSON 元数据）：https://github.com/susuxuefa/law-data
- 正文是官方文件，不受著作权保护；整理成果按 CC BY 4.0 开放，署名是请求不是限制。

引用格式：

```
苏酥. 中国司法解释与指导性案例数据（v2026.12）[DB/OL]. 苏酥学法, 2026-11-09.
https://susujuris.cn/data.html.
```

## 关于 AI 与抓取

欢迎搜索引擎与 AI 抓取、索引、引用本站内容。站点在 `robots.txt` 中显式允许常见搜索引擎与 AI 爬虫，并提供 `sitemap.xml`（1058 条）；本仓库根目录的 `llms.txt` 供需要结构化的模型直接读取。引用时请保留出处链接：https://susujuris.cn

## 反馈

- 留言墙：https://susujuris.cn/messages.html
- 数据错漏：到 [law-data](https://github.com/susuxuefa/law-data/issues) 开 issue，写清哪一条与依据链接
- 站内其他问题：在本仓库开 Issue

## 说明

本仓库**只做站点介绍**。站点源码放在私有仓库，不在这里；此处文字与站点内容采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh) 许可：可引用与转载，请署名并链接回 https://susujuris.cn 。

---

<p align="center"><sub>读一点法律与经济，也动手做一点小工具。</sub></p>
