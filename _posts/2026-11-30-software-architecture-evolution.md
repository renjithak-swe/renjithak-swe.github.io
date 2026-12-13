---
title: "Software Architecture: Why Complexity Always Moves, Never Disappears"
description: From monoliths to microservices to event-driven systems to AI agents — a walkthrough of what actually changed, what didn't, and how to decide.
topic: "Software architecture"
theme: "Data platform architecture"
tags: [architecture, microservices, distributed-systems, software-engineering]
---

Imagine it's Friday afternoon. Your team wants to ship a one-line fix to the checkout page.

But Shopwave — the order management platform you work on — has the checkout page in the same codebase as the payments engine, the inventory tracker, the email sender, and the admin dashboard. The fix is yours. The deploy belongs to everyone.

Three hours of coordination later, you ship the one-line fix.

That's not an engineering failure. That's an architecture telling you something: **the deployment boundary has become a team boundary problem.**

The interesting thing is that every architectural shift in the last thirty years has been a response to exactly this kind of signal. Not "this technology is old," but "this constraint has changed." Let's trace it.

---

## Contents
{:.no_toc}

* TOC
{:toc}

## How the Architecture Changed — and Why

Each era below was driven by a real constraint. Step through them to see what that constraint was, what the architecture gained, and what new problem it introduced.

<div class="ae-explorer" role="region" aria-label="Architecture evolution — step through eras to see what drove each shift">
<style>
.ae-explorer{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.ae-tabs{display:flex;gap:.4rem;flex-wrap:wrap;margin-bottom:1rem}
.ae-tab{padding:.3rem .75rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.8rem;font-weight:600;border-radius:3px}
.ae-tab.active{background:var(--leaf,#2f6332);color:white;border-color:var(--leaf,#2f6332)}
.ae-body{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
@media(max-width:600px){.ae-body{grid-template-columns:1fr}}
.ae-diagram{background:white;border:1px solid var(--sheet-line,#d9ddd3);border-radius:3px;padding:.75rem;font-family:monospace;font-size:.75rem;line-height:1.6;color:var(--sheet-ink,#1d231f);white-space:pre;overflow-x:auto}
.ae-meta{display:flex;flex-direction:column;gap:.6rem}
.ae-pill{font-size:.75rem;padding:.25rem .6rem;border-radius:2px;font-weight:600;display:inline-block;margin-bottom:.1rem}
.ae-label{font-size:.72rem;color:var(--sheet-muted,#4b5650);font-weight:700;text-transform:uppercase;letter-spacing:.04em;margin-bottom:.2rem}
.ae-gain{border-left:3px solid var(--leaf,#2f6332);padding:.35rem .65rem;background:white;font-size:.8rem;color:var(--sheet-ink,#1d231f)}
.ae-cost{border-left:3px solid var(--stamp,#2a5a93);padding:.35rem .65rem;background:white;font-size:.8rem;color:var(--sheet-ink,#1d231f)}
.ae-driver{font-size:.82rem;color:var(--sheet-ink,#1d231f);padding:.4rem .6rem;background:white;border:1px solid var(--sheet-line,#d9ddd3);border-radius:3px}
</style>
<div class="ae-tabs" role="tablist">
  <button class="ae-tab active" onclick="aeShow(0,this)">Monolith</button>
  <button class="ae-tab" onclick="aeShow(1,this)">Microservices</button>
  <button class="ae-tab" onclick="aeShow(2,this)">Event-Driven</button>
  <button class="ae-tab" onclick="aeShow(3,this)">AI-Augmented</button>
</div>
<div class="ae-body" id="ae-body"></div>
<script>
(function(){
var eras=[
  {
    diagram:'        Users\n          |\n          v\n   Presentation Layer\n          |\n          v\n    Business Logic\n   (Orders, Payments,\n    Inventory, Notify)\n          |\n          v\n     Data Access\n          |\n          v\n     PostgreSQL DB',
    driver:'Constraint: one team, one codebase, predictable workload. Everything in one deployable unit keeps interactions local and transactions simple.',
    gain:'Local method calls. ACID transactions across all data. Simple debugging — one stack trace, one process.',
    cost:'Scaling means scaling everything. One team\'s deploy is everyone\'s deploy. A small change triggers a full redeploy.'
  },
  {
    diagram:'        API Gateway\n             |\n    +---------+---------+\n    |         |         |\n    v         v         v\n  Orders  Payments  Inventory\n  Service  Service   Service\n    |         |         |\n    v         v         v\n  Orders    Pay DB    Inv DB\n   DB',
    driver:'Constraint: teams grew, release cycles diverged. Checkout could ship daily. Payments needed compliance review. They couldn\'t share one deploy.',
    gain:'Independent deployment per team. Scale each service by its own workload profile. Separate ownership and release cadence.',
    cost:'Local calls become network calls. Transactions become distributed workflows. A failure in one service surfaces as a timeout in another.'
  },
  {
    diagram:'      Order Service\n            |\n            v\n       Event Broker\n       (Kafka/SNS)\n            |\n   +--------+--------+\n   |        |        |\n   v        v        v\nPayments Inventory Notify\nService   Service  Service',
    driver:'Constraint: synchronous chains break under load. Payments slowness blocked the whole checkout. Services needed to communicate without waiting.',
    gain:'Temporal decoupling. Consumers process independently. A slow Notification Service no longer blocks order confirmation.',
    cost:'What if a consumer is unavailable? Duplicate messages. No global transaction. Eventual consistency becomes the default, not a choice.'
  },
  {
    diagram:'   User Goal\n       |\n       v\n  Agent Runtime\n  (interprets request)\n       |\n  +----+----+\n  |         |\n  v         v\nRetrieval Tool Gateway\n(RAG)        |\n         +---+---+\n         |       |\n         v       v\n      REST    Existing\n      APIs    Services',
    driver:'Constraint: some workflows need interpretation, not just execution. Unstructured customer requests don\'t map to fixed decision trees.',
    gain:'Handles ambiguous input. Can coordinate across tools and data sources. Adapts to context rather than following a fixed script.',
    cost:'Probabilistic decisions. Behaviour varies with model, prompt, and context. Needs identity, permissions, evaluation, and durable execution infrastructure.'
  }
];
function aeShow(i,btn){
  document.querySelectorAll('.ae-tab').forEach(function(t){t.classList.remove('active')});
  btn.classList.add('active');
  var e=eras[i];
  document.getElementById('ae-body').innerHTML=
    '<div class="ae-diagram">'+e.diagram+'</div>'+
    '<div class="ae-meta">'+
      '<div><div class="ae-label">What drove the shift</div><div class="ae-driver">'+e.driver+'</div></div>'+
      '<div><div class="ae-label">What you gain</div><div class="ae-gain">'+e.gain+'</div></div>'+
      '<div><div class="ae-label">What it costs you</div><div class="ae-cost">'+e.cost+'</div></div>'+
    '</div>';
}
window.aeShow=aeShow;
aeShow(0,document.querySelector('.ae-tab'));
})();
</script>
</div>

---

## Microservices — The Part the Industry Got Wrong

The move to microservices was driven by real constraints. Amazon, Netflix, and Uber faced a specific problem: how do you let hundreds of engineers ship independently without coordinating every release?

Microservices solved that. But the industry then treated it as a default destination, which was a mistake.

**You might be thinking: "But doesn't everyone use microservices now?"**

Shopify didn't. Instead of decomposing its large Ruby on Rails application into hundreds of services, Shopify made its monolith more modular — introducing explicit component boundaries and dependency enforcement using tools like Packwerk. Teams got code ownership and clean module boundaries without adding a network hop between every component.

The distinction is worth remembering: **modularity and independent deployment are two different architectural decisions.** A system can be modular without being distributed. It can also be distributed without having good module boundaries.

Microservices make sense when independent deployment, ownership, scaling, or fault isolation justify the operational overhead. If two components always change together and share the same data, separating them into services may create more problems than it solves.

---

## How Services Talk — and Why Synchronous Chains Break

Once you have multiple services, communication becomes a first-class architectural decision.

The natural starting point is synchronous HTTP: the Order Service calls Payment Service, waits for the response, then calls Inventory, then Shipping. This works. Until it doesn't.

Toggle between the two models below to see what happens when the Payment Service becomes slow.

<div class="comm-explorer" role="region" aria-label="Communication comparison — toggle between synchronous and event-driven to see failure behaviour">
<style>
.comm-explorer{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.comm-tabs{display:flex;gap:.5rem;margin-bottom:1rem}
.comm-tab{padding:.35rem .875rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.82rem;font-weight:600;border-radius:3px}
.comm-tab.active{background:var(--leaf,#2f6332);color:white;border-color:var(--leaf,#2f6332)}
.comm-flow{display:flex;flex-direction:column;gap:.4rem;margin-bottom:.85rem}
.comm-row{display:flex;align-items:center;gap:.5rem}
.comm-box{padding:.4rem .75rem;border-radius:3px;font-size:.8rem;font-weight:600;min-width:120px;text-align:center;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-ink,#1d231f)}
.comm-box.slow{background:#fff3e0;border-color:#f0a84b;color:#7a4a00}
.comm-box.blocked{background:#fdecea;border-color:#e57373;color:#7a0000;text-decoration:line-through}
.comm-box.ok{background:#f0f9f0;border-color:#81c784;color:#1b4d1d}
.comm-arrow{font-size:.8rem;color:var(--sheet-muted,#4b5650);flex-shrink:0}
.comm-arrow.red{color:#e57373}
.comm-fanout{display:flex;gap:.5rem;margin-top:.3rem;flex-wrap:wrap}
.comm-note{font-size:.8rem;padding:.4rem .7rem;border-left:3px solid var(--stamp,#2a5a93);background:white;color:var(--sheet-ink,#1d231f)}
.comm-note.warn{border-left-color:#f0a84b}
</style>
<div class="comm-tabs" role="tablist">
  <button class="comm-tab active" onclick="commShow('sync',this)">Synchronous (REST)</button>
  <button class="comm-tab" onclick="commShow('async',this)">Event-Driven (Kafka)</button>
</div>
<div id="comm-body"></div>
<script>
(function(){
function commShow(mode,btn){
  document.querySelectorAll('.comm-tab').forEach(function(t){t.classList.remove('active')});
  btn.classList.add('active');
  var el=document.getElementById('comm-body');
  if(mode==='sync'){
    el.innerHTML=
      '<div class="comm-flow">'+
        '<div class="comm-row"><div class="comm-box ok">Order Service</div></div>'+
        '<div class="comm-row"><span class="comm-arrow">→ calls and waits</span></div>'+
        '<div class="comm-row"><div class="comm-box slow">Payment Service ⏳ slow</div></div>'+
        '<div class="comm-row"><span class="comm-arrow red">→ Order Service thread held open — waiting</span></div>'+
        '<div class="comm-row"><div class="comm-box blocked">Inventory Service (waiting for Payment)</div></div>'+
        '<div class="comm-row"><span class="comm-arrow red">→ cannot proceed</span></div>'+
        '<div class="comm-row"><div class="comm-box blocked">Shipping Service (waiting)</div></div>'+
      '</div>'+
      '<div class="comm-note warn">A slow Payment Service holds threads in Order Service. If enough requests back up, Order Service runs out of connections. The slowness in one dependency becomes an outage in another. This is a cascading failure.</div>';
  } else {
    el.innerHTML=
      '<div class="comm-flow">'+
        '<div class="comm-row"><div class="comm-box ok">Order Service</div><span class="comm-arrow" style="margin:0 .5rem">→ publishes</span><div class="comm-box ok">OrderPlaced event</div></div>'+
        '<div class="comm-row" style="margin-left:1rem"><span class="comm-arrow">↓ stored durably</span></div>'+
        '<div class="comm-row"><div class="comm-box ok">Event Broker (Kafka)</div></div>'+
      '</div>'+
      '<div style="font-size:.78rem;color:var(--sheet-muted,#4b5650);margin-bottom:.4rem">Each consumer reads independently:</div>'+
      '<div class="comm-fanout">'+
        '<div class="comm-box ok">Payment Service — processes when ready</div>'+
        '<div class="comm-box ok">Inventory Service — processes when ready</div>'+
        '<div class="comm-box ok">Notification Service — even if delayed</div>'+
      '</div>'+
      '<div class="comm-note" style="margin-top:.75rem">Order Service returns immediately after publishing. Each consumer processes at its own pace. A slow Payment Service does not block Order Service or other consumers. The event is retained — if Notifications is down for an hour, it catches up when it recovers.</div>';
  }
}
window.commShow=commShow;
commShow('sync',document.querySelector('.comm-tab'));
})();
</script>
</div>

Async communication isn't free either.

What if a consumer processes an event but crashes before committing? What about duplicates? This is where the **transactional outbox pattern** matters: write both the business record and the event to the same local database transaction. A separate process reads the outbox and publishes to the broker. If the publish fails, the outbox retains the event for retry.

Even with this in place, consumers must be **idempotent** — processing the same event twice must produce the same result as processing it once. There is no universal exactly-once guarantee across arbitrary databases, APIs, and external services.

---

## When Infrastructure Became Part of the Design

Shopwave now had four services. That meant four deployment pipelines, four runtime environments, four scaling policies, and four teams expected to understand all of it.

**Containers** standardised packaging. **Kubernetes** solved orchestration: instead of manually managing where containers ran, you declare the desired state (`replicas: 3`, `image: payments-service:v2`) and the control plane continuously reconciles actual state with that declaration. A failed container gets restarted without manual intervention.

This **reconciliation model** is one of Kubernetes' most important ideas. And it doesn't enforce a particular application architecture — it runs monoliths, batch jobs, and AI inference workloads equally well.

**Platform engineering** emerged when every development team was expected to understand Kubernetes, CI/CD, GitOps, secrets management, and observability on top of building features. The response was to provide reusable, self-service capabilities — Spotify's Backstage is the well-known example. The key lesson from teams that got this wrong: a platform team can become another bottleneck if it creates rigid workflows that don't reflect how product teams actually work. **The platform needs to be treated as a product, with developers as its users.**

---

## When Software Started Reasoning

The AI era introduces a different kind of change. Earlier systems were built around **deterministic application logic**: same input, same state, same output.

AI systems introduce **probabilistic components**. A model interprets a request, selects a tool, retrieves information, and decides what to do next. For Shopwave, this might mean a customer support agent that reads an unstructured refund message, looks up the order and return policy, and either processes the refund or escalates to a human.

The model is no longer generating text. It's participating in a workflow.

A few new responsibilities emerge from this:

- **RAG (Retrieval-Augmented Generation)**: connecting the model to Shopwave's order history and policies. This is a search and data-management problem as much as a model problem. A vector index is a derived representation, not the source of truth.
- **MCP (Model Context Protocol)**: a standard that lets agents discover and call tools without each application building its own connector. Existing services keep their established APIs; an MCP server acts as an adapter that exposes selected capabilities to AI clients. This means AI capabilities can be layered on top of existing service infrastructure rather than requiring it to be rebuilt for agents.
- **Durable execution**: agents run longer than an HTTP request. Tools like Temporal manage state, retries, and recovery across failures.
- **Agent identity and scoped permissions**: a refund agent should not be able to issue arbitrary refunds because the model decided it would be helpful. The systems it interacts with must enforce their own business rules. The model is not the authority.

What's notable is how much *didn't* change:

| Earlier concern | AI-era equivalent |
|---|---|
| API latency | Inference latency and time-to-first-token |
| Database consistency | Retrieval freshness and document provenance |
| Service authorisation | Agent identity and tool-level permissions |
| Distributed tracing | Agent, model, retrieval, and tool execution traces |
| Unit and integration tests | Behavioural evaluation and outcome validation |
| Infrastructure capacity | GPU memory, KV cache, and inference scheduling |

The underlying disciplines haven't disappeared. What changed is that the system now contains a component whose decisions are probabilistic — and whose behaviour can vary with the model, the prompt, the context, and the available tools. That makes architecture more important, not less.

---

## Should You Split? A Decision Guide

Before reaching for a new architectural pattern, it's worth asking what constraint is actually driving the decision. Answer five questions below to get a recommendation, an architecture diagram, and a real-world example.

<div class="ag2" role="region" aria-label="Architecture decision guide — answer five questions to get a recommendation">
<style>
.ag2{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.ag2-progress{font-size:.72rem;color:var(--sheet-muted,#4b5650);text-align:right;margin-bottom:.75rem}
.ag2-q{margin-bottom:.9rem}
.ag2-qlabel{font-size:.82rem;font-weight:700;color:var(--sheet-ink,#1d231f);margin-bottom:.35rem}
.ag2-opts{display:flex;flex-wrap:wrap;gap:.35rem}
.ag2-opt{padding:.3rem .65rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.78rem;border-radius:3px;transition:background .12s,color .12s,border-color .12s}
.ag2-opt.selected{background:var(--leaf,#2f6332);color:white;border-color:var(--leaf,#2f6332)}
.ag2-result{margin-top:.85rem;border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;background:white;overflow:hidden;display:none}
.ag2-result.show{display:block}
.ag2-rhead{padding:.6rem .85rem;background:var(--leaf,#2f6332);color:white;font-size:.88rem;font-weight:700}
.ag2-rbody{padding:.75rem .85rem;display:grid;grid-template-columns:auto 1fr;gap:.75rem}
@media(max-width:600px){.ag2-rbody{grid-template-columns:1fr}}
.ag2-diagram{font-family:monospace;font-size:.72rem;line-height:1.5;background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:3px;padding:.6rem .75rem;white-space:pre;color:var(--sheet-ink,#1d231f);align-self:start;margin:0}
.ag2-rmeta{display:flex;flex-direction:column;gap:.5rem}
.ag2-rlabel{font-size:.7rem;font-weight:700;text-transform:uppercase;letter-spacing:.05em;color:var(--sheet-muted,#4b5650);margin-bottom:.1rem}
.ag2-rdo{font-size:.8rem;color:var(--sheet-ink,#1d231f);padding:.35rem .65rem;border-left:3px solid var(--leaf,#2f6332);background:var(--sheet,#fbfbf7)}
.ag2-rdo ul{margin:.2rem 0 0 1.1rem;padding:0}
.ag2-rdo li{margin-bottom:.25rem}
.ag2-rwatch{font-size:.78rem;color:var(--sheet-ink,#1d231f);padding:.35rem .65rem;border-left:3px solid var(--stamp,#2a5a93);background:var(--sheet,#fbfbf7)}
.ag2-rex{font-size:.78rem;color:var(--sheet-muted,#4b5650);font-style:italic;padding:.3rem .65rem;border-left:3px solid var(--sheet-line,#d9ddd3);background:var(--sheet,#fbfbf7)}
</style>
<div class="ag2-progress" id="ag2-prog">0 of 5 answered</div>
<div class="ag2-q">
  <div class="ag2-qlabel">1. Where are you starting from?</div>
  <div class="ag2-opts">
    <button class="ag2-opt" onclick="ag2Pick(0,0,this)">New system, blank slate</button>
    <button class="ag2-opt" onclick="ag2Pick(0,1,this)">Existing monolith that has become difficult to change</button>
    <button class="ag2-opt" onclick="ag2Pick(0,2,this)">Already have services — deciding how to structure them</button>
  </div>
</div>
<div class="ag2-q">
  <div class="ag2-qlabel">2. How large is the engineering team working on this system?</div>
  <div class="ag2-opts">
    <button class="ag2-opt" onclick="ag2Pick(1,0,this)">1–8 engineers</button>
    <button class="ag2-opt" onclick="ag2Pick(1,1,this)">8–30 engineers across a few teams</button>
    <button class="ag2-opt" onclick="ag2Pick(1,2,this)">30+ engineers across many independent teams</button>
  </div>
</div>
<div class="ag2-q">
  <div class="ag2-qlabel">3. How independently do teams need to release?</div>
  <div class="ag2-opts">
    <button class="ag2-opt" onclick="ag2Pick(2,0,this)">Coordinated — everyone deploys together</button>
    <button class="ag2-opt" onclick="ag2Pick(2,1,this)">Partly — a few components would benefit from their own cadence</button>
    <button class="ag2-opt" onclick="ag2Pick(2,2,this)">Fully — every team must ship on its own schedule</button>
  </div>
</div>
<div class="ag2-q">
  <div class="ag2-qlabel">4. How different are the traffic or resource demands across components?</div>
  <div class="ag2-opts">
    <button class="ag2-opt" onclick="ag2Pick(3,0,this)">Similar — load is roughly uniform</button>
    <button class="ag2-opt" onclick="ag2Pick(3,1,this)">Different — some components spike while others stay quiet</button>
  </div>
</div>
<div class="ag2-q">
  <div class="ag2-qlabel">5. What consistency does the most critical business logic require?</div>
  <div class="ag2-opts">
    <button class="ag2-opt" onclick="ag2Pick(4,0,this)">Strong — operations like payments must succeed or fail atomically</button>
    <button class="ag2-opt" onclick="ag2Pick(4,1,this)">Mixed — some operations need strong consistency, others can tolerate delay</button>
    <button class="ag2-opt" onclick="ag2Pick(4,2,this)">Eventual is acceptable — the system can tolerate a short propagation delay</button>
  </div>
</div>
<div class="ag2-result" id="ag2-result">
  <div class="ag2-rhead" id="ag2-rhead"></div>
  <div class="ag2-rbody">
    <pre class="ag2-diagram" id="ag2-diagram"></pre>
    <div class="ag2-rmeta" id="ag2-rmeta"></div>
  </div>
</div>
<script>
(function(){
var A=[null,null,null,null,null];
var P={
  monolith:{
    name:'Start with a Monolith',
    diagram:'  Users\n    │\n ┌──┴──────────────────┐\n │    Single Deploy     │\n │                      │\n │  Orders   Payments   │\n │  Inventory  Notify   │\n │                      │\n └──────────┬───────────┘\n          Database',
    do:['Keep everything in one deployable unit — it simplifies transactions, debugging, and deployment.','Draw clear module boundaries in the code from day one, enforced by linting or tooling, not just convention.','Extract a component into a service only when a specific team constraint makes the monolith boundary genuinely painful.'],
    watch:'Watch for: big-ball-of-mud creep. If module boundaries are not enforced by tooling, they erode. The pain you are avoiding now becomes a larger problem to untangle later.',
    example:'Basecamp, Stack Overflow, and many production SaaS products run successfully on a well-structured monolith. The right question is not "should we use microservices?" — it is "what constraint makes a single deploy genuinely painful?"'
  },
  modular:{
    name:'Modular Monolith',
    diagram:'  Users\n    │\n ┌──┴──────────────────────┐\n │      Single Deploy       │\n │  ┌─────────┐ ┌─────────┐ │\n │  │ Orders  │ │ Payments│ │\n │  ├─────────┤ ├─────────┤ │\n │  │Inventory│ │ Notify  │ │\n │  └─────────┘ └─────────┘ │\n └────────────┬─────────────┘\n           Database',
    do:['Enforce module boundaries with tooling: Packwerk for Ruby, ArchUnit for Java, module resolution rules for TypeScript.','Each module owns its own slice of the domain — shared state across modules is a code smell, not a shortcut.','Extract to a separate service only when a specific scaling or release reason clearly justifies the network boundary.'],
    watch:'Watch for: shared mutable state between modules and logic that belongs to one module spreading into another. These make future extraction significantly harder.',
    example:'Shopify kept its Rails monolith and introduced Packwerk to enforce boundaries. Teams got code ownership and release coordination without the overhead of distributed services.'
  },
  strangler:{
    name:'Strangler Fig Migration',
    diagram:'      Users\n        │\n ┌──────┴──────────┐\n │  New Services   │\n │  (extracted)    │\n └────────┬────────┘\n          │ remaining traffic\n ┌────────┴─────────┐\n │  Legacy Monolith │\n │  (shrinking)     │\n └──────────────────┘',
    do:['Extract capabilities at the edges first — the parts with the clearest boundaries and least shared state.','Run old and new implementations side by side; route traffic incrementally, not all at once.','Establish the new service\'s data ownership before migration, not during — a shared database between legacy and new service is a trap.'],
    watch:'Watch for: the never-finished migration. Without a clear plan for which capabilities move and when, Strangler Fig migrations stall and you end up maintaining two systems indefinitely.',
    example:'Netflix\'s migration from its monolithic DVD platform to AWS-based microservices ran from 2008 to 2016 — eight years of gradual extraction, not a single rewrite.'
  },
  microservices:{
    name:'Microservices',
    diagram:'      API Gateway\n           │\n    ┌──────┼──────┐\n    │      │      │\n  Orders  Pay   Inv\n  Service Svc   Svc\n    │      │      │\n  DB-O   DB-P  DB-I',
    do:['Draw service boundaries around team ownership — a service boundary is a team boundary, not just a code boundary.','Each service owns its own data store; services that share a database are not truly independent.','Keep the number of services proportional to team count. Two services that always change together probably belong together.'],
    watch:'Watch for: service proliferation and the distributed monolith anti-pattern (services that must deploy together or share a database). Uber accumulated thousands of services and had to introduce domain gateways to manage the resulting complexity.',
    example:'Amazon moved to service-oriented architecture as its engineering organisation grew. Each team owns their capability end-to-end — including deployment and on-call.'
  },
  eventdriven:{
    name:'Event-Driven Microservices',
    diagram:'  Order Service\n       │\n       ▼ publishes\n  Event Broker\n  (Kafka / SNS)\n  ┌─────┼──────┐\n  │     │      │\n Pay   Inv  Notify\n  │     │\n DB-P DB-I',
    do:['Use an event broker for workflows where services should process independently and not block each other.','Ensure every consumer is idempotent — the same event processed twice must produce the same result as processing it once.','Use the transactional outbox pattern to avoid dual-write failures between database writes and event publication.'],
    watch:'Watch for: eventual consistency in workflows where the business actually requires strong consistency. Eventual consistency is a design choice with real trade-offs — not a free performance upgrade. Sagas require explicit compensating actions designed in advance.',
    example:'Netflix and Uber use event-driven communication for high-volume, loosely coupled workflows. Not all service communication is async — synchronous calls remain where an immediate response is genuinely required.'
  }
};
function score(){
  var a=A,s={monolith:0,modular:0,strangler:0,microservices:0,eventdriven:0};
  if(a[0]===0){s.monolith+=3;s.modular+=1;}
  else if(a[0]===1){s.strangler+=4;s.modular+=1;}
  else{s.microservices+=2;s.eventdriven+=1;}
  if(a[1]===0){s.monolith+=3;s.modular+=2;}
  else if(a[1]===1){s.modular+=3;s.microservices+=1;}
  else{s.microservices+=3;s.eventdriven+=2;}
  if(a[2]===0){s.monolith+=2;s.modular+=2;}
  else if(a[2]===1){s.modular+=1;s.microservices+=2;}
  else{s.microservices+=3;s.eventdriven+=2;}
  if(a[3]===0){s.monolith+=2;s.modular+=1;}
  else{s.microservices+=2;s.eventdriven+=1;}
  if(a[4]===0){s.monolith+=2;s.modular+=2;}
  else if(a[4]===1){s.modular+=1;s.microservices+=1;}
  else{s.eventdriven+=3;s.microservices+=1;}
  if(a[0]!==1) s.strangler=0;
  var best='monolith',top=s.monolith;
  for(var k in s){if(s[k]>top){top=s[k];best=k;}}
  return best;
}
function ag2Pick(q,v,btn){
  var qs=document.querySelectorAll('.ag2-q');
  qs[q].querySelectorAll('.ag2-opt').forEach(function(b){b.classList.remove('selected');});
  btn.classList.add('selected');
  A[q]=v;
  var filled=A.filter(function(x){return x!==null;}).length;
  document.getElementById('ag2-prog').textContent=filled+' of 5 answered';
  if(filled===5) ag2Render();
}
function ag2Render(){
  var p=P[score()];
  document.getElementById('ag2-rhead').textContent=p.name;
  document.getElementById('ag2-diagram').textContent=p.diagram;
  var items=p.do.map(function(d){return'<li>'+d+'</li>';}).join('');
  document.getElementById('ag2-rmeta').innerHTML=
    '<div><div class="ag2-rlabel">What to do</div><div class="ag2-rdo"><ul>'+items+'</ul></div></div>'+
    '<div class="ag2-rwatch">'+p.watch+'</div>'+
    '<div class="ag2-rex">Real-world example: '+p.example+'</div>';
  document.getElementById('ag2-result').classList.add('show');
}
window.ag2Pick=ag2Pick;
})();
</script>
</div>

One question the guide doesn't ask — but which is worth asking before introducing AI agents: **does this decision genuinely need interpretation, or can a deterministic rule execute it safely?** If a fixed rule can reliably handle the business process, adding a probabilistic model introduces uncertainty without adding value.

---

## Wrapping Up

Software architecture is not a story about monoliths being replaced by microservices, then microservices being replaced by something newer.

It's a story about changing constraints.

Each pattern solves a problem by introducing a different set of trade-offs. Microservices give you independent deployment and introduce distributed-systems complexity. Event-driven architecture reduces temporal coupling and introduces eventual consistency. AI agents handle unstructured reasoning and introduce probabilistic behaviour and new governance requirements.

**The complexity doesn't disappear. It moves.**

Good architecture is not about having the most sophisticated stack. It's about making the complexity of a system proportional to the problem it needs to solve — and knowing exactly where you've put it.

---

## References

### Architecture patterns
- [Martin Fowler — Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [Amazon Dynamo paper (2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Uber — Domain-Oriented Microservice Architecture (2020)](https://eng.uber.com/microservice-architecture)
- [Shopify — Deconstructing the Monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity)

### Distributed systems
- [Debezium — Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Google Borg paper (2015)](https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/)

### AI and agents
- [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents) *(December 2024; tooling landscape has evolved — see also [Managed Agents docs](https://docs.anthropic.com/en/docs/agents))*
- [Google — Agent Development Kit](https://google.github.io/adk-docs/) *(canonical docs may move to adk.dev)*
- [Temporal — Durable execution](https://temporal.io/how-it-works)
- [Model Context Protocol spec](https://modelcontextprotocol.io)

*Architecture patterns evolve. The constraints that make one pattern right for your system today may not apply tomorrow.*
