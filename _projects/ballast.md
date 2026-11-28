---
layout: page
title: Ballast
description: Ted Apel and Jon Sadler, Universal Dressing Room, Boise, Idaho
img: assets/img/ballast/ballast248.jpg
date: 2026-06-08
importance: 125
category: soundart
permalink: /ballast/
---

Ballast is a one-evening outdoor exhibition by Ted Apel (sound) and Jon Sadler (photography) at the Universal Dressing Room, three concrete enclosures standing in the Boise foothills.

The sound work takes the surrounding landscape as its material and is heard in three parts, one in each enclosure. The first is built from recordings made in the environment, the second from transformations of those recordings, and the third from synthesized sound made to resemble them. All three were produced on a modular synthesizer system and sit close to the ambient sound of the site, so that what is heard inside the enclosures is not easily separated from what is heard outside them.

<div style="margin: 1.5rem 0;">
  <button
    id="ballast-toggle"
    type="button"
    style="font: inherit; padding: 0.4rem 1.2rem; border: 1px solid var(--global-divider-color); border-radius: 4px; background: transparent; color: var(--global-theme-color); cursor: pointer;"
  >
    Play
  </button>
</div>
<audio id="ballast-a" src="/assets/audio/ballast/dressingRoom01.mp3" loop preload="none"></audio>
<audio id="ballast-b" src="/assets/audio/ballast/dressingRoom02.mp3" loop preload="none"></audio>
<audio id="ballast-c" src="/assets/audio/ballast/dressingRoom03.mp3" loop preload="none"></audio>
<script>
  (function () {
    var button = document.getElementById("ballast-toggle");
    var parts = ["ballast-a", "ballast-b", "ballast-c"].map(function (id) {
      return document.getElementById(id);
    });
    var playing = false;
    button.addEventListener("click", function () {
      if (playing) {
        parts.forEach(function (a) {
          a.pause();
          a.currentTime = 0;
        });
        button.textContent = "Play";
      } else {
        parts.forEach(function (a) {
          a.play();
        });
        button.textContent = "Stop";
      }
      playing = !playing;
    });
  })();
</script>

{% include figure.liquid loading="eager" path="assets/img/ballast/ballast248.jpg" class="img-fluid rounded z-depth-1" %}

{% include figure.liquid path="assets/img/ballast/ballast253.jpg" class="img-fluid rounded z-depth-1" %}

{% include figure.liquid path="assets/img/ballast/ballast256.jpg" class="img-fluid rounded z-depth-1" %}

Universal Dressing Room, Boise, Idaho, June 8, 2026.
