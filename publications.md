---
layout: default
title: Research & Publications
permalink: /publications/
---

<div class="pg-wrapper">
  <aside class="pg-sidebar">
    <div class="sidebar-card">
      <span class="section-tag">// Navigation</span>
      <nav class="sidebar-nav">
        <a href="/" class="sidebar-link no-push-state no-mark">← Home</a>
        <a href="/projects/" class="sidebar-link no-push-state no-mark">Projects</a>
        <a href="/publications/" class="sidebar-link no-push-state no-mark active">Publications</a>
        <a href="https://github.com/C-Canon12" target="_blank" class="sidebar-link no-push-state no-mark">GitHub ↗</a>
      </nav>
    </div>
    <div class="sidebar-card" style="margin-top: 1.5rem;">
      <span class="section-tag">// Research Areas</span>
      <div style="margin-top: 1rem; display: flex; flex-wrap: wrap; gap: 0.4rem;">
        <span class="card-tag">Tactile Sensing</span>
        <span class="card-tag">Human–Robot Interaction</span>
        <span class="card-tag">Medical Devices</span>
        <span class="card-tag">IoT</span>
      </div>
    </div>
  </aside>

  <main class="pg-content">
    <div class="pg-header reveal">
      <span class="section-tag">// Peer-reviewed journal papers</span>
      <h1>Research &amp;<br>Publications</h1>
    </div>

    {% for pub in site.data.publications %}
    <div class="glass-card reveal" style="margin-bottom: 2rem;">
      <div style="display: flex; justify-content: space-between; align-items: flex-start; gap: 2rem; flex-wrap: wrap;">
        <div style="flex: 1; min-width: 280px;">
          <span class="card-tag">{{ pub.date }}</span>
          <span class="card-tag">{{ pub.journal }}</span>
          <span class="card-tag">{{ pub.volume }}</span>
          <h2 style="font-size: 1.5rem; margin: 1rem 0 0.75rem;">{{ pub.title }}</h2>
          <p style="color: var(--text-muted); line-height: 1.8; margin-bottom: 1rem;">{{ pub.description }}</p>
          <p style="font-size: 0.85rem; color: var(--text-muted);">
            <strong style="color: var(--accent);">Keywords:</strong>
            {% for kw in pub.keywords %}{{ kw }}{% unless forloop.last %}, {% endunless %}{% endfor %}
          </p>
        </div>
        {% if pub.url != "" %}
        <div style="display: flex; flex-direction: column; gap: 0.75rem; align-items: flex-end; min-width: 140px;">
          <a href="{{ pub.url }}" target="_blank" class="btn-primary no-push-state no-mark" style="font-size:0.8rem;">Read Paper</a>
        </div>
        {% endif %}
      </div>
    </div>
    {% endfor %}
  </main>
</div>
