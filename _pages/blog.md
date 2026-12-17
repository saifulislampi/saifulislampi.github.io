---
layout: default
permalink: /blog/
title: Blog
nav: true
nav_order: 4
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 5
  sort_field: date
  sort_reverse: true
  trail:
    before: 1 # The number of links before the current page
    after: 3 # The number of links after the current page
---

{% assign posts = paginator.posts | default: site.posts %}

<div class="post blog-index">
  <header class="post-header">
    <h1 class="post-title">{{ site.blog_name | default: page.title }}</h1>
    {% if site.blog_description != blank %}
      <p class="blog-summary">{{ site.blog_description }}</p>
    {% endif %}
    {% if site.display_tags.size > 0 or site.display_categories.size > 0 %}
      <ul class="post-tags" aria-label="Browse topics">
        {% for tag in site.display_tags %}
          <li><a href="{{ tag | slugify | prepend: '/blog/tag/' | append: '/' | relative_url }}">{{ tag }}</a></li>
        {% endfor %}
        {% for category in site.display_categories %}
          <li><a href="{{ category | slugify | prepend: '/blog/category/' | append: '/' | relative_url }}">{{ category }}</a></li>
        {% endfor %}
      </ul>
    {% endif %}
  </header>
  {% for post in posts %}
    {% assign year = post.date | date: '%Y' %}
    {% assign read_time = post.feed_content | default: post.content | strip_html | number_of_words | divided_by: 180 | plus: 1 %}
    {% assign destination = post.redirect | default: post.url %}
    <article class="blog-entry">
      {% if post.thumbnail %}
        <img src="{{ post.thumbnail | relative_url }}" alt="" loading="lazy">
      {% endif %}
      <p class="post-meta">
        {% if post.featured %}Featured &middot; {% endif %}
        <a href="{{ year | prepend: '/blog/' | append: '/' | relative_url }}"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%B %-d, %Y' }}</time></a>
        {% for category in post.categories %}
          &middot; <a href="{{ category | slugify | prepend: '/blog/category/' | append: '/' | relative_url }}">{{ category }}</a>
        {% endfor %}
        &middot; {{ read_time }} min read
        {% if post.external_source %}&middot; {{ post.external_source }}{% endif %}
      </p>
      <h2>
        {% if destination contains '://' %}
          <a href="{{ destination }}" target="_blank" rel="noopener">{{ post.title }} ↗</a>
        {% else %}
          <a href="{{ destination | relative_url }}">{{ post.title }}</a>
        {% endif %}
      </h2>
      {% if post.description != blank %}
        <p class="blog-summary">{{ post.description }}</p>
      {% endif %}
      {% if post.tags.size > 0 %}
        <ul class="post-tags" aria-label="Tags">
          {% for tag in post.tags %}
            <li><a href="{{ tag | slugify | prepend: '/blog/tag/' | append: '/' | relative_url }}" rel="tag">{{ tag }}</a></li>
          {% endfor %}
        </ul>
      {% endif %}
    </article>
  {% endfor %}
  {% if page.pagination.enabled %}
    {% include pagination.liquid %}
  {% endif %}
</div>
