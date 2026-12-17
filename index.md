---
layout: default
title: Home
description: "Open source Python tools for durable engineering state: tasks, architecture, documentation, memory, contracts, repairs, decisions, and releases."
---

<section class="hero ecosystem-hero">
  <div class="hero-copy">
    <p class="eyebrow">Open source engineering state for people and coding agents</p>
    <h1>Keep the work legible across the whole change.</h1>
    <p class="hero-lede">Ledgerwerk is a family of focused Python tools for durable, reviewable engineering state. Each tool owns one concern, from tasks and architecture to documentation, memory, contracts, repairs, decisions, and releases. Shared project conventions and explicit references let them compose without hiding the workflow in a black box.</p>
    <div class="hero-actions">
      <a class="button button-primary" href="#ecosystem">See how the tools work together</a>
      <a class="button button-secondary" href="{{ '/tools/' | relative_url }}">Browse technical docs</a>
    </div>
  </div>
  <aside class="hero-panel shared-model-panel" aria-label="Shared project model">
    <div class="hero-panel-label">One project model</div>
    <ul class="shared-model-list">
      <li><code>.ledger/ledger.toml</code><span>shared project identity</span></li>
      <li><strong>Focused tool records</strong><span>reviewable files</span></li>
      <li><strong>Explicit references</strong><span>cross-tool provenance</span></li>
    </ul>
    <p class="hero-tools-note">{{ site.data.tools | size }} focused tools</p>
  </aside>
</section>


<section id="ecosystem" class="ecosystem-section" aria-labelledby="ecosystem-title">
  <header class="section-heading">
    <div>
      <p class="eyebrow">One repository, multiple owners</p>
      <h2 id="ecosystem-title">Separate concerns. Shared ground.</h2>
    </div>
  </header>
  <p class="ecosystem-intro">Architecture, tasks, documentation, memory, contracts, and release evidence should not collapse into one database or one agent transcript. Ledgerwerk keeps each concern explicit while giving tools shared project conventions and a reference language.</p>

  <div class="ecosystem-map">
    <div class="ecosystem-domains">
      {% for group in site.data.ecosystem.groups %}
      {% unless group.id == 'foundation' %}
      <section class="ecosystem-cluster" aria-labelledby="ecosystem-group-{{ group.id }}">
        <h3 id="ecosystem-group-{{ group.id }}">{{ group.title }}</h3>
        <p>{{ group.description }}</p>
        <ul class="ecosystem-tool-list">
          {% for tool_name in group.tools %}
          {% assign tool = site.data.tools | where: "name", tool_name | first %}
          <li>
            {% if tool.docs_url %}
            <a href="{{ tool.docs_url | relative_url }}">{{ tool.name }}</a>
            {% else %}
            <a href="{{ tool.repo_url }}" rel="external noopener">{{ tool.name }}</a>
            {% endif %}
          </li>
          {% endfor %}
        </ul>
      </section>
      {% endunless %}
      {% endfor %}
    </div>

    {% assign foundation = site.data.tools | where: "name", "ledgercore" | first %}
    <section class="ecosystem-foundation" aria-labelledby="ecosystem-foundation-title">
      <div>
        <p class="ecosystem-foundation-label">Shared foundation</p>
        <h3 id="ecosystem-foundation-title">
          {% if foundation.docs_url %}
          <a href="{{ foundation.docs_url | relative_url }}">{{ foundation.name }}</a>
          {% else %}
          <a href="{{ foundation.repo_url }}" rel="external noopener">{{ foundation.name }}</a>
          {% endif %}
        </h3>
      </div>
      <p>Project identity · storage · references · atomic I/O</p>
    </section>
  </div>

  <section class="ecosystem-connections" aria-labelledby="ecosystem-connections-title">
    <h3 id="ecosystem-connections-title">Documented connections</h3>
    <ul class="ecosystem-relationship-list">
      {% for relationship in site.data.ecosystem.relationships %}
      <li>
        <p class="ecosystem-relationship-route" aria-label="{{ relationship.from }} {{ relationship.kind }} relationship to {{ relationship.to }}">
          <strong>{{ relationship.from }}</strong>
          <span aria-hidden="true">→</span>
          <strong>{{ relationship.to }}</strong>
          <span class="ecosystem-relationship-kind">{{ relationship.kind }}</span>
        </p>
        <p>{{ relationship.label }}</p>
      </li>
      {% endfor %}
    </ul>
  </section>
  <p class="ecosystem-note">This is a conceptual map, not a runtime dependency graph. Each tool keeps ownership of its own records.</p>
</section>


{% assign reqledger = site.data.tools | where: "name", "reqledger" | first %}
{% assign archledger = site.data.tools | where: "name", "archledger" | first %}
{% assign taskledger = site.data.tools | where: "name", "taskledger" | first %}
{% assign memoryledger = site.data.tools | where: "name", "memoryledger" | first %}
{% assign documentledger = site.data.tools | where: "name", "documentledger" | first %}
{% assign contractledger = site.data.tools | where: "name", "contractledger" | first %}
{% assign specmason = site.data.tools | where: "name", "specmason" | first %}
{% assign repairledger = site.data.tools | where: "name", "repairledger" | first %}
{% assign pyjev = site.data.tools | where: "name", "pyjev" | first %}
{% assign releaseledger = site.data.tools | where: "name", "releaseledger" | first %}

<section class="workflow-section" aria-labelledby="workflow-title">
  <header class="section-heading">
    <div>
      <p class="eyebrow">A change can leave a trail</p>
      <h2 id="workflow-title">From intent to release, without losing the context between steps.</h2>
    </div>
  </header>
  <p class="workflow-intro">Use only the tools a project needs. When several tools are present, their records can reinforce one another without turning the workflow into a single opaque service.</p>

  <ol class="workflow-steps">
    <li class="workflow-step">
      <span class="workflow-step-number" aria-hidden="true">01</span>
      <h3>Capture intent and architecture</h3>
      <p>Make the intended behavior and architectural decision reviewable before implementation starts.</p>
      <p class="workflow-step-tools"><strong>Tools:</strong>
        <a href="{{ reqledger.repo_url }}" rel="external noopener">{{ reqledger.name }}</a> <span class="tool-chip">GitHub project</span>
        <a href="{{ archledger.docs_url | relative_url }}">{{ archledger.name }}</a> <span class="tool-chip">Docs</span>
      </p>
    </li>
    <li class="workflow-step">
      <span class="workflow-step-number" aria-hidden="true">02</span>
      <h3>Stage the work</h3>
      <p>Turn the change into durable task, plan, todo, validation, and handoff state that survives agent or developer sessions.</p>
      <p class="workflow-step-tools"><strong>Tool:</strong>
        <a href="{{ taskledger.docs_url | relative_url }}">{{ taskledger.name }}</a> <span class="tool-chip">Docs</span>
      </p>
    </li>
    <li class="workflow-step">
      <span class="workflow-step-number" aria-hidden="true">03</span>
      <h3>Carry project memory</h3>
      <p>Keep durable project rules and learned context outside a single chat session, then render the agent-facing context that belongs in the repository.</p>
      <p class="workflow-step-tools"><strong>Tool:</strong>
        <a href="{{ memoryledger.docs_url | relative_url }}">{{ memoryledger.name }}</a> <span class="tool-chip">Docs</span>
      </p>
    </li>
    <li class="workflow-step">
      <span class="workflow-step-number" aria-hidden="true">04</span>
      <h3>Validate code and documentation</h3>
      <p>Track which documentation sections are affected by source changes, protect declared Python contracts, and keep behavior/spec evidence close to the work.</p>
      <p class="workflow-step-tools"><strong>Tools:</strong>
        <a href="{{ documentledger.docs_url | relative_url }}">{{ documentledger.name }}</a> <span class="tool-chip">Docs</span>
        <a href="{{ contractledger.docs_url | relative_url }}">{{ contractledger.name }}</a> <span class="tool-chip">Docs</span>
        <a href="{{ specmason.repo_url }}" rel="external noopener">{{ specmason.name }}</a> <span class="tool-chip">GitHub project</span>
      </p>
    </li>
    <li class="workflow-step">
      <span class="workflow-step-number" aria-hidden="true">05</span>
      <h3>Record repairs and decisions</h3>
      <p>Record failures and repairs as durable observations, and make confidence-aware or policy-driven decisions explicit instead of burying them in ad-hoc automation.</p>
      <p class="workflow-step-tools"><strong>Tools:</strong>
        <a href="{{ repairledger.docs_url | relative_url }}">{{ repairledger.name }}</a> <span class="tool-chip">Docs</span>
        <a href="{{ pyjev.docs_url | relative_url }}">{{ pyjev.name }}</a> <span class="tool-chip">Docs</span>
      </p>
    </li>
    <li class="workflow-step">
      <span class="workflow-step-number" aria-hidden="true">06</span>
      <h3>Publish the release</h3>
      <p>Turn Git history and explicit provenance into reviewable release records and deterministic changelog output.</p>
      <p class="workflow-step-tools"><strong>Tool:</strong>
        <a href="{{ releaseledger.docs_url | relative_url }}">{{ releaseledger.name }}</a> <span class="tool-chip">Docs</span>
      </p>
    </li>
  </ol>

  <aside class="workflow-example" aria-labelledby="workflow-example-title">
    <h3 id="workflow-example-title">Example: a documentation-affecting implementation</h3>
    <p>A team can stage and validate work in Taskledger, use Documentledger to identify documentation sections linked to changed source units, then record the shipped change in Releaseledger. Releaseledger can include an explicit global reference such as <code>tl:task-0103</code> without importing or inspecting Taskledger state.</p>
    <p>Each tool keeps its own records. Ledgercore provides shared primitives to the packages that use them, without a central server coordinating the trail.</p>
  </aside>
</section>

<section class="composition-section" aria-labelledby="composition-title">
  <header class="section-heading">
    <div>
      <p class="eyebrow">Designed to compose</p>
      <h2 id="composition-title">Integration is explicit, not magical.</h2>
    </div>
  </header>
  <div class="cards composition-cards">
    <article class="card composition-card">
      <h3>Shared project identity</h3>
      <p>Ledgercore provides reusable project, storage, path, ID, and cross-ledger reference primitives. Domain tools retain ownership of their own records and schemas.</p>
    </article>
    <article class="card composition-card">
      <h3>Cross-tool provenance</h3>
      <p>A release can point to the task that produced it; documentation can point to the source unit it describes. Connections stay visible as data.</p>
    </article>
    <article class="card composition-card">
      <h3>Deterministic outputs</h3>
      <p>Canonical records remain reviewable while indexes, architecture documents, changelogs, and agent-facing context can be regenerated.</p>
    </article>
  </div>
</section>

<section class="tool-section grouped-tools" aria-labelledby="tools-title">
  <div class="section-heading">
    <div>
      <p class="eyebrow">The tool catalog</p>
      <h2 id="tools-title">Find the tool for the record you need.</h2>
    </div>
    <a class="text-link" href="{{ '/tools/' | relative_url }}">View technical documentation <span aria-hidden="true">↗</span></a>
  </div>

  {% for group in site.data.ecosystem.groups %}
  <section class="tool-group{% if group.id == 'foundation' %} tool-group-foundation{% endif %}" aria-labelledby="tool-group-title-{{ group.id }}">
    <header class="tool-group-header">
      <h3 id="tool-group-title-{{ group.id }}">{{ group.title }}</h3>
      <p>{{ group.description }}</p>
    </header>
    <div class="cards tool-cards tool-group-cards{% if group.id == 'foundation' %} tool-group-cards-foundation{% endif %}">
      {% for tool_name in group.tools %}
      {% assign tool = site.data.tools | where: "name", tool_name | first %}
      <article class="card tool-card{% if group.id == 'foundation' %} foundation-tool-card{% endif %}">
        <div class="tool-card-heading">
          <h4>{{ tool.name }}</h4>
          <div class="tool-meta">
            <span class="tool-chip">{{ group.role_label }}</span>
            {% if tool.docs_url %}
            <span class="tool-chip">Docs</span>
            {% else %}
            <span class="tool-chip">GitHub project</span>
            {% endif %}
          </div>
        </div>
        <p>{{ tool.description }}</p>
        {% for relationship in site.data.ecosystem.relationships %}
        {% if relationship.kind != 'foundation' %}
        {% if relationship.from == tool.name %}
        <p class="tool-relationship"><strong>Documented {{ relationship.kind }}:</strong> {{ relationship.to }} · {{ relationship.label }}</p>
        {% elsif relationship.to == tool.name %}
        <p class="tool-relationship"><strong>Documented {{ relationship.kind }}:</strong> {{ relationship.from }} · {{ relationship.label }}</p>
        {% endif %}
        {% endif %}
        {% endfor %}
        <div class="card-links">
          {% if tool.docs_url %}
          <a href="{{ tool.docs_url | relative_url }}">Read docs <span aria-hidden="true">↗</span></a>
          {% endif %}
          <a href="{{ tool.repo_url }}" rel="external noopener">GitHub <span aria-hidden="true">↗</span></a>
        </div>
      </article>
      {% endfor %}
    </div>
  </section>
  {% endfor %}
</section>

<section class="agent-section" aria-labelledby="agent-title">
  <header class="agent-heading">
    <p class="eyebrow">For coding agents</p>
    <h2 id="agent-title">A fresh session should not mean a fresh project history.</h2>
  </header>
  <p class="agent-intro">Coding agents are useful when they can recover the state of the work without reconstructing everything from chat history. Ledgerwerk keeps plans, architectural decisions, project memory, documentation links, contracts, repair observations, and release evidence in repository-visible records that both humans and agents can inspect.</p>
  <ul class="agent-points">
    <li><strong>Recoverable context</strong> <span>A fresh session can read durable state.</span></li>
    <li><strong>Machine-readable interfaces</strong> <span>Several tools expose structured CLI and JSON surfaces for automation.</span></li>
    <li><strong>Human review remains first-class</strong> <span>The same records stay readable in diffs and code review.</span></li>
  </ul>
  <div class="hero-actions agent-actions">
    <a class="button button-primary" href="{{ '/tools/' | relative_url }}">Start with the documentation</a>
    <a class="button button-secondary" href="https://github.com/ledgerwerk" rel="external noopener">Explore the repositories</a>
  </div>
</section>

<section class="next-step" aria-labelledby="next-step-title">
  <p class="eyebrow">Start with the documentation</p>
  <h2 id="next-step-title">Choose one concern to make durable.</h2>
  <p>Browse the technical docs to find a focused tool for the state your project needs to keep reviewable.</p>
  <a class="text-link" href="{{ '/tools/' | relative_url }}">Browse all technical docs <span aria-hidden="true">↗</span></a>
</section>
