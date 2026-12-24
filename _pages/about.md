---
permalink: /
title: "Data Scientist & Applied AI Researcher"
excerpt: "Data Scientist at Satalia WPP and WPP Research contributor with a PhD in Applied AI, building AI agents, RAG pipelines and production ML systems."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a Data Scientist at **[Satalia WPP](https://www.satalia.com/)** and a contributor to **[WPP Research](https://research.wpp.com/)**, holding a PhD in Applied AI. I bridge the gap between state-of-the-art academic research and real-world industrial systems, taking machine learning models from concept to production pipelines.

My current focus is **autonomous AI agent architectures**, **retrieval pipelines (RAG)**, and reliable machine learning applications.

<div class="cta-row">
  <a href="/cv/" class="sexy-btn"><i class="fas fa-file-alt" aria-hidden="true"></i> Read my CV</a>
  <a href="https://github.com/{{ site.author.github }}" class="ghost-btn" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> View GitHub</a>
  <a href="mailto:{{ site.author.email }}" class="ghost-btn"><i class="fas fa-envelope" aria-hidden="true"></i> Get in touch</a>
</div>

<h2 class="section-label"><i class="fas fa-pen-nib" aria-hidden="true"></i> Latest Writing</h2>

<ul class="latest-list">
{%- for post in site.posts limit:4 %}
  <li>
    <span class="latest-date">{{ post.date | date: "%b %Y" }}</span>
    <a href="{{ post.external_url | default: post.url }}"{% if post.external_url %} target="_blank" rel="noopener"{% endif %}>{{ post.title }}</a>
  </li>
{%- endfor %}
</ul>

<p class="section-more"><a href="/posts/">All posts <i class="fas fa-arrow-right" aria-hidden="true"></i></a></p>

<h2 class="section-label"><i class="fas fa-code-branch" aria-hidden="true"></i> Featured Projects &amp; Open Source</h2>

<div class="card-grid">
  <div class="sexy-card">
    <div>
      <span class="badge">Multi-Agent · WPP Research</span>
      <h3>Agentic Data Guardian</h3>
      <p>Multi-agent workflows (Google ADK, AutoGen) that detect and fix data quality issues in enterprise databases, validating schemas so downstream LLM answers stay grounded.</p>
    </div>
    <div class="card-footer">
      <a href="/posts/2026/06/agentic-data-guardian/">Write-up</a>
      <a href="https://github.com/WPPResearch/x-wppopen-researchlab_wpp_data_quality_assurance_agent" class="sexy-btn" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code</a>
    </div>
  </div>

  <div class="sexy-card">
    <div>
      <span class="badge purple">Teaching · AUEB</span>
      <h3>Introduction to AI Agents</h3>
      <p>Hands-on code and exercises from my AUEB guest lecture: agent loops, tool calling and prompt design, from first principles to working agents.</p>
    </div>
    <div class="card-footer">
      <a href="/teaching/teaching-4">Lecture</a>
      <a href="https://github.com/stamtron/aueb-agent" class="sexy-btn" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code</a>
    </div>
  </div>

  <div class="sexy-card">
    <div>
      <span class="badge green">Multimodal · Vector Search</span>
      <h3>Embedding Similarity</h3>
      <p>Modular reference implementation for multimodal embeddings, putting text, images and other modalities in a shared vector space for semantic search.</p>
    </div>
    <div class="card-footer">
      <a href="/posts/2025/12/multimodal-embeddings-guide/">Guide</a>
      <a href="https://github.com/stamtron/embedding-similarity" class="sexy-btn" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code</a>
    </div>
  </div>

  <div class="sexy-card">
    <div>
      <span class="badge">Automation · APIs</span>
      <h3>Strava → Google Sheets</h3>
      <p>Scheduled sync of Strava activities into Google Sheets, with automatic OAuth token rotation.</p>
    </div>
    <div class="card-footer">
      <a href="/posts/2026/03/strava-to-google-sheets/">Details</a>
      <a href="https://github.com/stamtron/strava_to_google_sheet" class="sexy-btn" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code</a>
    </div>
  </div>
</div>

<h2 class="section-label"><i class="fas fa-layer-group" aria-hidden="true"></i> Core Specialities</h2>

<div class="card-grid">
  <div class="sexy-card">
    <div>
      <span class="badge">LLM & Agents</span>
      <h3>AI Agents & Tool Integration</h3>
      <p>How LLM agents use environments and call tools (<strong>web search</strong>, code execution, database APIs) to complete multi-step tasks. Frameworks for agent evaluation, safety and routing.</p>
    </div>
  </div>
  
  <div class="sexy-card">
    <div>
      <span class="badge purple">Retrieval</span>
      <h3>RAG & Web Search</h3>
      <p>Retrieval-Augmented Generation systems that combine real-time search with semantic indexes (knowledge graphs, vector DBs) to ground LLM generations.</p>
    </div>
  </div>
  
  <div class="sexy-card">
    <div>
      <span class="badge green">Computer Vision</span>
      <h3>Subsea Deep Learning</h3>
      <p>PhD research on automating subsea pipeline survey video annotation with 2D/3D CNNs and domain adaptation on high-resolution underwater footage.</p>
    </div>
  </div>

  <div class="sexy-card">
    <div>
      <span class="badge purple">Retrieval · Vision</span>
      <h3>Visual Similarity Search</h3>
      <p>Image embeddings and vector search for finding visually similar content, from pretrained vision encoders to nearest-neighbour retrieval engines.</p>
    </div>
    <div class="card-footer">
      <span></span>
      <a href="https://github.com/stamtron/aueb-visual-similarity-engine" class="sexy-btn" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code</a>
    </div>
  </div>

  <div class="sexy-card">
    <div>
      <span class="badge">Optimization</span>
      <h3>Industrial Data Science</h3>
      <p>Optimization algorithms and predictive models at Satalia WPP. Previously at CMAC, correlating particle microscopy with bulk powder properties for medicine manufacturing.</p>
    </div>
  </div>
</div>

<h2 class="section-label"><i class="fas fa-graduation-cap" aria-hidden="true"></i> Education</h2>

- **PhD in Applied AI**, [University of Strathclyde](https://www.strath.ac.uk/), Glasgow, UK. Automated subsea surveys using deep learning and computer vision.
- **MEng in Electrical & Computer Engineering**, [National Technical University of Athens (NTUA)](https://www.ntua.gr/), Athens, Greece. Thesis on carotid ultrasound classification using wavelets and SVMs.
