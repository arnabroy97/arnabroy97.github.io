---
layout: archive
title: "Musings"
permalink: /musings/
author_profile: true
---

{% include base_path %}

Welcome to my cozy little corner! This is where the random stuff I love comes out to play: a bit of art, a few clicks, pictures of my favorite cricket or soccer players, some music, or maybe a mini blog when the mood strikes. No plan, no order, just little things that make me happy.

<div class="musings">
{% for item in site.data.musings %}
  <figure class="musing">
    <a href="{{ base_path }}/images/musings/{{ item.image }}"><img src="{{ base_path }}/images/musings/{{ item.image }}" alt="{{ item.alt | escape }}"></a>
    <figcaption><strong>{{ item.title }}:</strong> {{ item.caption }}</figcaption>
  </figure>
{% endfor %}
</div>
