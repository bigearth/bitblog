---
layout: home
permalink: /zh/
lang: zh
---

{% for post in site.posts %}
<h2>{{ post.title }}</h2>
<p>{{ post.excerpt }}</p>
<a href="/bitblog/zh{{ post.url }}">阅读更多...</a>
{% endfor %}