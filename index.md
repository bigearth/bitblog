---
# You don't need to edit this file, it's empty on purpose.
# Edit theme's home layout instead if you wanna make some changes
# See: https://jekyllrb.com/docs/themes/#overriding-theme-defaults
layout: default
lang: en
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
