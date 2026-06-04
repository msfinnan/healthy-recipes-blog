---
layout: page
title: Recipes by Meal Type
permalink: /recipes/
---

Browse all recipes organized by meal type.

{% assign all_categories = "" | split: "" %}
{% for post in site.posts %}
  {% for category in post.categories %}
    {% unless all_categories contains category %}
      {% assign all_categories = all_categories | push: category %}
    {% endunless %}
  {% endfor %}
{% endfor %}

{% assign sorted_categories = all_categories | sort %}

{% for category in sorted_categories %}
## {{ category | capitalize }}

<ul>
{% for post in site.posts %}
  {% if post.categories contains category %}
  <li>
    <a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a>
    <span class="post-meta"> — {{ post.date | date: "%B %-d, %Y" }}</span>
  </li>
  {% endif %}
{% endfor %}
</ul>

{% endfor %}
