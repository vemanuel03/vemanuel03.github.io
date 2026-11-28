---
layout: page
title: Archive
permalink: /archive/
description: Every post, newest first.
---

{% if site.posts.size > 0 %}
{% for post in site.posts %}
- {{ post.date | date: "%Y-%m-%d" }}: [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
{% else %}
There are no posts yet. New posts will be listed here, newest first.
{% endif %}
