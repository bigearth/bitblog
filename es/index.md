---
layout: default
title: BITBLOG
permalink: /es/
lang: es
---

{% assign page_lang = page.lang | default: site.default_lang %}
{% assign strings = site.data.i18n[page_lang] | default: site.data.i18n[site.default_lang] %}

{% for post in site.posts %}
  {% assign post_lang = post.lang | default: site.default_lang %}
  {% if post_lang == page_lang %}
  <h2>{{ post.title }}</h2>
  <p>{{ post.excerpt }}</p>
  <a href="{{ post.url | relative_url }}">{{ strings.read_more | default: "Read more..." }}</a>
  {% endif %}
{% endfor %}
