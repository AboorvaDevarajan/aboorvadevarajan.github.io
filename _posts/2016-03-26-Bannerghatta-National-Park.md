--- 
layout: post 
title:  Few sightings of Wild Animals at Bannerghatta National Park
date: '2016-03-26T12:34:00.001-07:00' 
author: Aboorva Devarajan
tags: 
- travel
- zoo
- animals
- park
- wildlife
- fun
- blog
thumbnail_path: bannerghatta-national-park/1.jpg

--- 
{% include analytics.html %}

{% include snap_grid.html %}

<p>
  A day out at Bannerghatta National Park, with tigers, elephants, snakes
  and one very relaxed bear.
</p>

<div class="snap-masonry">
{% for snap in site.data.bannerghatta[0].snaps %}
  {% assign photo_id = snap.src | split: '/' | last | remove: '.jpg' %}
  <figure class="snap-card" style="margin-left:0;margin-right:0;margin-top:0">
    <a href="/blog/bannerghatta-national-park/photo/{{ photo_id }}/"
       aria-label="Open {{ snap.caption | escape }}">
      <img src="{{ snap.src }}"
           alt="{{ snap.caption | escape }}"
           loading="lazy"
           decoding="async">
    </a>
    <figcaption class="caption">{{ snap.caption }}</figcaption>
  </figure>
{% endfor %}
</div>
