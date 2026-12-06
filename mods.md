---
layout: default
title: Mods
permalink: /mods/
description: Free graphics and quality of life mods for PC games, mostly the Assassin's Creed series, The Witcher 3 and Cyberpunk 2077.
---

# Mods

<p class="section-intro">I make free mods for the PC games I play, mostly the Assassin's Creed series, plus The Witcher 3 and Cyberpunk 2077. Most of it is graphics work: ReShade add-ons in C++ that hook into a game's own renderer, and shaders in HLSL. The rest fixes things a game should have shipped with. Every mod is free on <a href="{{ site.social.nexus }}" target="_blank" rel="noopener">Nexus Mods</a>, and the source for each one is on GitHub.</p>

{% include compare.html
   before="/assets/images/mods/aegean-light-valley-game.jpg"
   after="/assets/images/mods/aegean-light-valley-mod.jpg"
   before_label="Game"
   after_label="Aegean Light"
   ratio="16 / 10"
   caption="Assassin's Creed Odyssey, looking into the sun. The game's SDR tone mapping flattens the sky around the sun and the haze over the valley. Drag to compare." %}

## Graphics and rendering

<p class="section-intro">Most of these work inside the game's renderer. I capture a frame, find the pass that matters among the game's shaders, and change it in place instead of stacking a filter over the finished image.</p>

<div class="card-grid">
  {% for mod in site.data.mods.graphics %}
  <div class="card">
    <p class="card-eyebrow">{{ mod.game }}</p>
    <h3>{% if mod.writeup %}<a href="{{ mod.writeup | relative_url }}">{{ mod.title }}</a>{% else %}<a href="{{ mod.nexus }}" target="_blank" rel="noopener">{{ mod.title }}</a>{% endif %}</h3>
    <p>{{ mod.summary }}</p>
    <ul class="tag-list">
      {% for tool in mod.tools %}<li>{{ tool }}</li>{% endfor %}
    </ul>
    <p class="card-links">
      {% if mod.writeup %}<a href="{{ mod.writeup | relative_url }}">Write up</a>{% endif %}
      <a href="{{ mod.nexus }}" target="_blank" rel="noopener">Nexus Mods</a>
      {% if mod.repo %}<a href="{{ mod.repo }}" target="_blank" rel="noopener">{{ mod.repo_label | default: "Source" }}</a>{% endif %}
    </p>
  </div>
  {% endfor %}
</div>

## Quality of life

<div class="card-grid">
  {% for mod in site.data.mods.quality_of_life %}
  <div class="card">
    <p class="card-eyebrow">{{ mod.game }}</p>
    <h3><a href="{{ mod.nexus }}" target="_blank" rel="noopener">{{ mod.title }}</a></h3>
    <p>{{ mod.summary }}</p>
    <ul class="tag-list">
      {% for tool in mod.tools %}<li>{{ tool }}</li>{% endfor %}
    </ul>
    <p class="card-links">
      <a href="{{ mod.nexus }}" target="_blank" rel="noopener">Nexus Mods</a>
      {% if mod.repo %}<a href="{{ mod.repo }}" target="_blank" rel="noopener">{{ mod.repo_label | default: "Source" }}</a>{% endif %}
    </p>
  </div>
  {% endfor %}
</div>

<p class="support-note">All of these stay free. If they made your game look or play better, you can support the work on <a href="{{ site.social.patreon }}" target="_blank" rel="noopener">Patreon</a>.</p>
