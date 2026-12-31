---
layout: default
title: "技术笔记"
---

<h2>技术笔记</h2>
<ul>
  {% for post in site.posts %}
    {% if post.categories contains '技术' %}
      <li>
        <span>{{ post.date | date: "%Y-%m-%d" }}</span> 
        <a href="{{ post.url }}">{{ post.title }}</a>
      </li>
    {% endif %}
  {% endfor %}
</ul>
