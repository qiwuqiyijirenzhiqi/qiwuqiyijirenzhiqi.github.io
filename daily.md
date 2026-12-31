---
layout: default
title: "日常随笔"
---

<h2>日常随笔</h2>
<ul>
  {% for post in site.posts %}
    {% if post.categories contains '随笔' %}
      <li>
        <span>{{ post.date | date: "%Y-%m-%d" }}</span> 
        <a href="{{ post.url }}">{{ post.title }}</a>
      </li>
    {% endif %}
  {% endfor %}
</ul>
