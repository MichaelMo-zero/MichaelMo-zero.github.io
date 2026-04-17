---
layout: home
title: 首页
---

# 欢迎来到我的技术博客

这里会记录我编程路上的心得与思考。

## 最新文章

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span style="font-size:0.8em; color:gray;">（{{ post.date | date: "%Y-%m-%d" }}）</span>
    </li>
  {% endfor %}
</ul>
