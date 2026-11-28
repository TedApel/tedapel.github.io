---
layout: page
title: Incremental Instances
description: Live electroacoustic performances with distributed sound sources
img: assets/img/incrementalinstances.jpg
date: 2024-01-01
importance: 200
category: music
---

Incremental Instances is a series of live electroacoustic performances in which sounds are generated and realized as independent sources within a space. Each sound is assigned to a specific speaker that is carried and placed during the performance, gradually assembling a distributed sonic configuration. The work unfolds through accumulation rather than composition, producing a temporary field of discrete, coexisting instances whose relationships arise through spatial placement and continued sounding.

<div style="padding:56.25% 0 0 0;position:relative;">
  <iframe
    src="https://www.youtube.com/embed/PL2YdueIeTE"
    title="Incremental Instances — Performance 1"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;"
  ></iframe>
</div>

<div style="padding:56.25% 0 0 0;position:relative; margin-top: 1rem;">
  <iframe
    src="https://www.youtube.com/embed/0R8Aou1rtNM"
    title="Incremental Instances — Performance 2"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;"
  ></iframe>
</div>

<div style="padding:56.25% 0 0 0;position:relative; margin-top: 1rem;">
  <iframe
    src="https://www.youtube.com/embed/8b9SYujs9xQ"
    title="Incremental Instances — Performance 3"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen
    style="position:absolute;top:0;left:0;width:100%;height:100%;"
  ></iframe>
</div>

<div class="projects">
<div class="row row-cols-1 row-cols-md-3">
  {% assign sub_projects = site.projects | where_exp: "p", "p.category == 'incrementalinstances' or p.parent == 'incrementalinstances'" | sort: "importance" | reverse %}
  {% for project in sub_projects %}
    {% include projects.liquid %}
  {% endfor %}
</div>
</div>
