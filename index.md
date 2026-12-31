---
layout: default
title: Home
---

# AI News Daily

由 [Horizon](https://github.com/Poseiden/Horizon) 每日自动生成：采集 X/Twitter 推文 → 本地模型评分筛选 → 每天北京时间 07:00 自动运行（前一天 23:00 UTC 触发），运行完成后发布到本站。

## 每日日报

<ul>
  {% for post in site.posts %}
    <li>{{ post.date | date: "%Y-%m-%d" }} — <a href="{{ post.url | relative_url }}">{{ post.title }}</a>{% if post.lang %}（{{ post.lang | upcase }}）{% endif %}</li>
  {% else %}
    <li><em>暂无日报——下一次定时运行后自动出现。</em></li>
  {% endfor %}
</ul>
