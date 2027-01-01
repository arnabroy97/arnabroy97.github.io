---
layout: archive
title: "Musings"
permalink: /musings/
author_profile: true
---

{% include base_path %}

A small corner for the things I love outside of research. I will keep adding to it.

<div class="musings">
{% for item in site.data.musings %}
  <figure class="musing">
    <a href="{{ base_path }}/images/musings/{{ item.image }}"><img src="{{ base_path }}/images/musings/{{ item.image }}" alt="{{ item.alt | escape }}"></a>
    <figcaption><strong>{{ item.title }}:</strong> {{ item.caption }}</figcaption>
  </figure>
{% endfor %}
</div>
