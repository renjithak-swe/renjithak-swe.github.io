---
title: "Modern Data Architecture: What Each Pattern Was Built to Solve"
description: From batch ETL to streaming lakehouses to AI-native platforms — a walkthrough of how these patterns evolved, what problem each one solves, and how they fit together in a real platform.
topic: "Data architecture"
theme: "Data platform architecture"
tags: [data-engineering, architecture, streaming, lakehouses]
---

Imagine you're on-call at 3am. A nightly batch job failed.

The fraud team emails asking why their real-time model is seeing customer records from yesterday. The search team says their index is six hours behind. The reporting team is pinging to ask if last quarter's numbers are still correct. And somewhere on Slack, the ML platform team has shared a screenshot of a dbt run that completed successfully — just with the wrong data inside it.

These aren't the same problem. And reaching for the same architectural tool for each one will not fix them.

That's what tends to get lost in data architecture discussions. The conversation often starts with a technology. Should we use Kafka? Do we need a lakehouse? Should everything be real-time?

**The right question is: what guarantee does this part of the system actually need?**

A fraud detection system reacting in 200 milliseconds needs a different answer than a regulatory reporting pipeline that runs at month-end. A customer platform tracking historical address changes needs a different answer than a dashboard showing only the latest state. Yet all of these may live in the same organisation, sharing some infrastructure.

Let's break it down!

## Contents
{:.no_toc}

* TOC
{:toc}

## A Quick Thought Experiment: The Hospital

Think about a hospital's data needs.

The lab runs **batch** every morning. Blood panels come back as a grouped report. Nobody needs a streaming pipeline for routine bloodwork — a correct result by rounds is what matters.

The ICU has **real-time monitors**. Vitals update every few seconds. A patient's heart rate from six hours ago isn't just stale — it's dangerous.

The records department keeps a **historical audit trail**. Every diagnosis, every prescription, every change must be preserved exactly as it was believed at the time. A correction applied today cannot retroactively rewrite what was recorded three months ago.

Three patterns. Three different guarantees. None of them "wrong."

That's how modern data architecture actually works — not one pattern replacing another, but a combination of patterns, each owning a different requirement on the platform.

## 1. Where It All Started: The Warehouse Years

The original answer to analytical data needs was the **data warehouse**.

Operational systems — payments, customer management, inventory — stored transactional data optimised for writes. Analytical teams needed a consolidated, read-optimised view across all of them. The pattern that emerged was **ETL: Extract → Transform → Load**.

```text
Operational DBs  ──▶  ETL process  ──▶  Data Warehouse  ──▶  Reporting / BI
```

For structured data with known analytical requirements, this worked well. Dimensional modelling, star schemas, and consistent reporting delivered exactly what was needed.

The constraints, though, were real. Transformations happened before data reached the warehouse, so a new source or changed logic could mean rebuilding pipelines. Storage and compute were tightly coupled to the warehouse platform. And storing raw, unstructured, or high-volume data at scale was expensive.

As data grew in volume and variety, teams started looking for somewhere cheaper to put everything before they decided what to do with it.

## 2. The Data Lake Era: Store First, Decide Later

The **data lake** arrived with a different assumption: don't decide how to model data before storing it.

Distributed storage and cloud object storage made it cheap to retain structured, semi-structured, and unstructured data at scale.

```text
Databases / APIs / Files / Events
           │
           ▼
     Object Storage (Data Lake)
           │
           ▼
  Distributed Processing
           │
           ▼
  Analytics / ML / BI
```

This flipped an important assumption. Source data could be preserved as-is, and modelling decisions deferred until consumption.

Without ownership, metadata, validation, and lifecycle management, data lakes became difficult to reason about. Different teams interpreted the same fields differently. Nobody could reliably tell whether a dataset was raw ingestion, partially validated, or business-ready. The problem shifted from *storing data* to *understanding whether the data could be trusted*.

## 3. The Lakehouse: Tables With a Memory

<picture>
  <source media="(max-width: 600px)" srcset="/assets/img/data-arch/fig01-evolution-narrow.svg">
  <img src="/assets/img/data-arch/fig01-evolution.svg" alt="Architecture evolution: data warehouse (structured, governed), data lake (flexible, unvalidated), lakehouse (open table formats with ACID guarantees)" width="760" loading="lazy">
</picture>

The **lakehouse** approach tried to get the best of both: the economics of lake storage with the table-management guarantees traditionally associated with analytical databases.

Table formats like **Delta Lake**, **Apache Iceberg**, and **Apache Hudi** introduced transactional commits, schema evolution, snapshots, and time travel over ordinary object storage. A table is no longer just a directory of Parquet files — it has a managed history of snapshots, metadata, and committed state.

| Format | Key trait |
|---|---|
| **Delta Lake** | Transaction log; ACID for batch and streaming unified |
| **Apache Iceberg** | File-level metadata; atomic metadata commits; multi-engine |
| **Apache Hudi** | Copy-on-Write and Merge-on-Read table types for different update patterns |

These formats have overlapping capabilities but their implementation details, engine integrations, and supported operations are not identical. Check the docs before assuming feature parity between them.

**You might be thinking: "So does this make the warehouse obsolete?"**

Not quite. Today a typical organisation uses a mix: a warehouse for governed business reporting, a lakehouse for large-scale processing and ML, and object storage for raw archival data. The lakehouse expanded the range of workloads that could operate over lake storage — it didn't replace everything else.

## 4. Where Does Transformation Live?

One of the earliest decisions in any pipeline is *where* transformations happen.

**ETL (Extract → Transform → Load)** transforms data before loading. This is correct when the target expects controlled, pre-validated data — a regulatory reporting platform that must reject invalid records before publication, for example.

**ELT (Extract → Load → Transform)** loads raw data first and transforms it inside the analytical platform, using its compute.

```text
Source ──▶ Extract/Load ──▶ Raw tables ──▶ Transform with platform SQL ──▶ Analytics models
```

Cloud warehouses and lakehouses made ELT attractive because transformation could use the platform's scalable compute. Tools like **dbt** gave SQL-based transformation proper dependency management, testing, and documentation.

**Pro Tip:** neither is universally better. Many platforms use both — ETL for sensitive source data that must be filtered before landing, ELT for analytical transformations, and streaming transformations for low-latency processing where neither pattern fits.

## 5. How Data Moves: Batch, CDC, and Streaming

These patterns are often conflated. They solve different problems.

### Batch

Batch processing collects data over a period and processes it as a group. It's the right choice when:

- The business doesn't need immediate updates (nightly reconciliation, monthly reporting)
- Sources provide periodic files or extracts
- Large-scale historical recomputation is needed
- The cost of continuous infrastructure isn't justified

There's no value in adding streaming complexity to a pipeline that only needs a correct result before the next business day.

### Change Data Capture (CDC)

CDC reads a source database's **transaction log** and publishes inserts, updates, and deletes to downstream consumers — without repeatedly querying full tables.

```text
Source DB  ──▶  Transaction Log  ──▶  CDC Connector (Debezium)  ──▶  Kafka  ──▶  Consumers
```

CDC is right when:

- The source database is the system of record
- Downstream systems need relatively fresh changes
- Multiple consumers need the same source changes
- Database updates and deletes must be propagated

**Here's the tricky part:** CDC gives you a database-level change stream, not a domain event stream. A row changing from `PENDING` to `APPROVED` tells you a value changed. A `CustomerOnboardingApproved` event communicates a *business meaning*. That distinction matters when downstream systems depend on business semantics rather than database implementation details. For atomic database-plus-event writes, the **transactional outbox pattern** is worth looking at.

### Streaming

A streaming system processes events continuously rather than waiting for a scheduled batch. Common components: Kafka (durable event transport), Flink or Kafka Streams (processing), and a database, warehouse, or lakehouse for results.

Streaming is right when:

- Fraud detection, IoT monitoring, or real-time risk calculations need sub-second reactions
- Events must be correlated across time windows
- Stateful aggregations need to reflect current state continuously

**You might be thinking: "Shouldn't everything just be streaming then?"**

Not necessarily. Streaming introduces real complexity: late events, watermarks, checkpoint recovery, ordering guarantees, and dead-letter handling. For a nightly reconciliation job, that complexity is waste.

## 6. Lambda, Kappa, and When You Need Stateful Processing

Two architectural patterns emerged for combining historical and real-time processing.

**Lambda** runs two paths in parallel: a batch layer for recomputed historical results and a speed layer for fresh data. Results combine in a serving layer. The benefit is resilience; the cost is two processing implementations to maintain and reconcile.

**Kappa** uses a single streaming path, with a replayable event log as the foundation. Historical processing is just streaming with a replay. This simplifies maintenance when the event log is durable enough and replay is feasible.

**Here's the secret:** neither is universally superior. The key questions are whether your event log retains enough history, whether you can replay it when needed, and what the operational cost of running two code paths would be.

For event-time processing, frameworks like **Apache Flink** support watermarks, event-time windows, stateful operators, and checkpointing. What happens to a transaction generated at 10:01 but delivered at 10:05? That's a business decision, not a Kafka configuration.

## 7. Reliability: Idempotency, the Outbox, and Checkpoints

The processing patterns above need to be *reliable* to be useful in production.

**Idempotent processing** means a step can be applied more than once without changing the result beyond the first application. This matters because failures and retries are normal in distributed systems. A MERGE statement that correctly detects "this row already exists and hasn't changed" is safe to retry. A bulk INSERT that re-runs on a failed job is not.

**The transactional outbox pattern** solves the problem of writing a database record and publishing a downstream event as an atomic operation. Write the event to an outbox table in the same transaction as the domain record. A CDC connector reads the outbox and publishes the event. If the publish fails, the outbox retains the event for retry — without risking a duplicate database write.

**Flink checkpointing** periodically snapshots the state of a streaming application to durable storage. If the application fails and restarts, it recovers from the last checkpoint rather than replaying from the beginning. Combined with Kafka's retention and exactly-once delivery semantics, this gives a streaming pipeline a recoverable, deterministic path forward.

A pipeline that cannot recover from failure is not a pipeline. It's a proof of concept.

## 8. Medallion Architecture: What Those Three Layers Actually Do

<picture>
  <source media="(max-width: 600px)" srcset="/assets/img/data-arch/fig02-medallion-narrow.svg">
  <img src="/assets/img/data-arch/fig02-medallion.svg" alt="Medallion architecture: Bronze (raw source data), Silver (validated and standardised), Gold (business-ready consumer datasets)" width="760" loading="lazy">
</picture>

Medallion is probably the most discussed lakehouse pattern — and the most frequently misunderstood.

It's not an ingestion mechanism, a streaming framework, or a storage format. It's a way of organising data into progressively refined layers.

**Bronze: preserve the source evidence**

Bronze retains what arrived and when — original payload, source system, ingestion timestamp, event timestamp, schema version. The architectural property that matters is **recoverability**: if a Silver transformation has a bug, you can correct the logic and reprocess from the retained input. Without Bronze, a bad transformation permanently destroys the evidence.

**Silver: establish reusable meaning**

Silver is where source-specific representations become consistent. Schema validation, type normalisation, deduplication, reference enrichment, and historical modelling (SCD2 for slowly-changing dimensions) happen here. The goal is a **reusable representation** — not a one-off transformation for a single report.

**Gold: publish business-ready data**

Gold represents actual consumer needs: customer exposure by legal entity, daily transaction summaries, regulatory reporting datasets. A Gold table should have clear ownership, field definitions, freshness expectations, and stated quality requirements.

**Does every pipeline need three layers?** No. Medallion is an organisational pattern, not a mandate to create three physical copies of everything. For a small application with one source and one consumer, additional layers add complexity without benefit. Apply it where the recoverability and reusability benefits are worth the overhead.

## 9. Historical Modelling: The Part Everyone Gets Wrong

Imagine a customer changes their registered address.

| Date | Change |
|---|---|
| Jan 5 | Customer registered in Bengaluru |
| Feb 12 | Address updated to Chennai |
| Mar 3 | Source corrects the Jan record to Mysuru |

How should the system represent this?

**SCD Type 2** is the common answer: create a new version of the record and maintain effective dates. SCD Type 1 simply overwrites — no history. The widget below lets you step through the three events and compare what each model shows.

<div class="scd-explorer" role="region" aria-label="SCD Type comparison — step through events to see how SCD1 and SCD2 respond">
<style>
.scd-explorer{background:var(--sheet,#fbfbf7);border:1px solid var(--sheet-line,#d9ddd3);border-radius:4px;padding:1.25rem;margin:1.5rem 0;font-family:'Overpass','Segoe UI',system-ui,sans-serif}
.scd-tabs{display:flex;gap:.5rem;margin-bottom:1rem}
.scd-tab{padding:.35rem .875rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-muted,#4b5650);cursor:pointer;font-size:.82rem;font-weight:600;border-radius:3px}
.scd-tab.active{background:var(--leaf,#2f6332);color:white;border-color:var(--leaf,#2f6332)}
.scd-timeline{display:flex;align-items:flex-start;margin-bottom:1rem}
.scd-ev{flex:1;text-align:center;padding:.5rem .25rem;cursor:pointer;border-radius:4px;border:1px solid transparent}
.scd-ev.active{border-color:var(--sheet-line,#d9ddd3);background:var(--sheet-line,#d9ddd3)}
.scd-dot{width:11px;height:11px;border-radius:50%;background:var(--sheet-line,#d9ddd3);margin:0 auto .3rem;transition:background .15s}
.scd-ev.active .scd-dot{background:var(--leaf,#2f6332)}
.scd-ev-lbl{font-size:.75rem;color:var(--sheet-muted,#4b5650);font-weight:500}
.scd-conn{flex:0 0 24px;height:2px;background:var(--sheet-line,#d9ddd3);margin-top:1rem}
.scd-desc{font-size:.82rem;color:var(--sheet-muted,#4b5650);margin-bottom:.75rem;padding:.4rem .7rem;background:white;border-left:3px solid var(--stamp,#2a5a93);border-radius:0 3px 3px 0}
.scd-tbl{width:100%;border-collapse:collapse;font-size:.82rem}
.scd-tbl th{background:var(--leaf,#2f6332);color:white;padding:.35rem .6rem;text-align:left;font-weight:600}
.scd-tbl td{padding:.32rem .6rem;border-bottom:1px solid var(--sheet-line,#d9ddd3);color:var(--sheet-ink,#1d231f)}
.scd-tbl tr:last-child td{border-bottom:none}
.scd-tbl .rn td{background:#f0f9f0}
.scd-tbl .rc td{color:var(--sheet-muted,#4b5650)}
.scd-nav{display:flex;gap:.5rem;margin-top:.75rem;align-items:center}
.scd-btn{padding:.32rem .7rem;border:1px solid var(--sheet-line,#d9ddd3);background:white;color:var(--sheet-ink,#1d231f);cursor:pointer;font-size:.8rem;border-radius:3px}
.scd-btn:disabled{opacity:.4;cursor:default}
.scd-cnt{font-size:.75rem;color:var(--sheet-muted,#4b5650);margin-left:auto}
</style>
<div class="scd-tabs" role="tablist">
  <button class="scd-tab active" onclick="sX('m',this,'s1')">SCD Type 1</button>
  <button class="scd-tab" onclick="sX('m',this,'s2')">SCD Type 2</button>
</div>
<div class="scd-timeline">
  <div class="scd-ev active" onclick="sX('s',null,0)" id="se0"><div class="scd-dot"></div><div class="scd-ev-lbl">Jan 5</div></div>
  <div class="scd-conn"></div>
  <div class="scd-ev" onclick="sX('s',null,1)" id="se1"><div class="scd-dot"></div><div class="scd-ev-lbl">Feb 12</div></div>
  <div class="scd-conn"></div>
  <div class="scd-ev" onclick="sX('s',null,2)" id="se2"><div class="scd-dot"></div><div class="scd-ev-lbl">Mar 3</div></div>
</div>
<div class="scd-desc" id="sd"></div>
<div style="overflow-x:auto"><table class="scd-tbl" id="st"><thead></thead><tbody></tbody></table></div>
<div class="scd-nav">
  <button class="scd-btn" id="sp" onclick="sX('n',null,-1)">← Previous</button>
  <button class="scd-btn" id="sn" onclick="sX('n',null,1)">Next →</button>
  <span class="scd-cnt" id="sc"></span>
</div>
<script>
(function(){
var m='s1',s=0;
var ev=[
  {d:'Customer C101 registers. Address: Bengaluru.'},
  {d:'Customer updates address to Chennai.'},
  {d:'Source corrects original Jan 5 address: Bengaluru → Mysuru.'}
];
var s1=[
  [{id:'C101',city:'Bengaluru'}],
  [{id:'C101',city:'Chennai'}],
  [{id:'C101',city:'Chennai',note:'Retroactive correction lost — SCD1 cannot apply it without overwriting current state.'}]
];
var s2=[
  [{id:'C101',city:'Bengaluru',f:'Jan 5',t:'—',cur:true}],
  [{id:'C101',city:'Bengaluru',f:'Jan 5',t:'Feb 11',cur:false},{id:'C101',city:'Chennai',f:'Feb 12',t:'—',cur:true}],
  [{id:'C101',city:'Mysuru ✘→✔',f:'Jan 5',t:'Feb 11',cur:false,fix:true},{id:'C101',city:'Chennai',f:'Feb 12',t:'—',cur:true}]
];
function r(){
  document.getElementById('sd').textContent='Event '+( s+1)+': '+ev[s].d;
  document.getElementById('sc').textContent='Step '+(s+1)+' of '+ev.length;
  document.getElementById('sp').disabled=s===0;
  document.getElementById('sn').disabled=s===ev.length-1;
  for(var i=0;i<ev.length;i++) document.getElementById('se'+i).classList.toggle('active',i===s);
  var tbl=document.getElementById('st');
  if(m==='s1'){
    tbl.querySelector('thead').innerHTML='<tr><th>customer_id</th><th>city</th></tr>';
    var rows=s1[s].map(function(row){
      return '<tr><td>'+row.id+'</td><td>'+row.city+(row.note?'<br><small style="color:#c27b2a;font-size:.75rem">'+row.note+'</small>':'')+'</td></tr>';
    }).join('');
    tbl.querySelector('tbody').innerHTML=rows;
  } else {
    tbl.querySelector('thead').innerHTML='<tr><th>customer_id</th><th>city</th><th>valid_from</th><th>valid_to</th><th>is_current</th></tr>';
    var rows2=s2[s].map(function(row){
      var cls=row.cur?'rn':'rc';
      return '<tr class="'+cls+'"><td>'+row.id+'</td><td>'+row.city+'</td><td>'+row.f+'</td><td>'+row.t+'</td><td>'+(row.cur?'true':'false')+'</td></tr>';
    }).join('');
    tbl.querySelector('tbody').innerHTML=rows2;
  }
}
window.sX=function(type,el,v){
  if(type==='m'){m=v;document.querySelectorAll('.scd-tab').forEach(function(t){t.classList.remove('active')});el.classList.add('active')}
  else if(type==='s'){s=v}
  else{s=Math.max(0,Math.min(ev.length-1,s+v))}
  r();
};
r();
})();
</script>
</div>

This represents corrected business history. If the organisation also needs to preserve what it *believed at the time* — not just what later turned out to be true — a **bitemporal model** tracks both business-valid time and system-recorded time separately.

**Here's the tricky part:** SCD2 provides a *representation* for historical state. It doesn't automatically solve ordering, correction, or replay. An implementation needs explicit rules for:

1. Business key identification
2. Change detection logic
3. Effective timestamps (from the source? from ingestion? from the event log?)
4. Late-arriving records
5. Retroactive corrections
6. Duplicates
7. Deletes and reinstatements
8. Replay without creating duplicate versions

A MERGE statement that correctly handles all eight of those is non-trivial. This is the kind of problem that looks solved in the first sprint and then produces incorrect data for years.

## 10. Quality, Contracts, and Observability

A pipeline can complete successfully while producing incorrect data.

The source silently changes the meaning of a field. A provider sends incomplete records. A transformation drops valid rows. A reference mapping becomes outdated. The job returns exit code 0. Everything looks fine.

It helps to separate four distinct concerns.

**Validation** checks whether data satisfies explicit rules: non-null IDs, valid country codes, non-negative amounts. Frameworks like Great Expectations and Databricks Lakeflow Expectations let you define and enforce these.

**Data contracts** describe what a producer promises to consumers — schema, field types, business meaning, quality requirements, and service-level expectations. Here's why they matter beyond schema checks: a field called `customer_status` can retain the type `STRING` while its business meaning silently changes. The schema hasn't changed. The semantics have. A consumer continues processing without detecting the problem.

**Observability** tracks how the system behaves over time: freshness, volume, completeness, distribution changes, schema changes. Tools like Monte Carlo and Elementary provide this; OpenLineage provides lineage across pipelines.

**Reconciliation** compares related representations: source count versus landed count, input amount versus output amount. A pipeline can pass every row-level validation but still fail to publish the complete dataset.

| Mechanism | What it tells us |
|---|---|
| Validation | Does the data satisfy the declared rules? |
| Observability | Has the system's behaviour changed over time? |
| Reconciliation | Do related representations agree with each other? |
| Lineage | Where did this data come from? |
| Data contracts | What should producers and consumers expect from each other? |

None of them replaces the others.

## 11. What AI Actually Changes

<picture>
  <source media="(max-width: 600px)" srcset="/assets/img/data-arch/fig03-ai-layer-narrow.svg">
  <img src="/assets/img/data-arch/fig03-ai-layer.svg" alt="AI as an operations layer: what AI can help with (explain, suggest, investigate) versus what the platform must guarantee (transaction consistency, idempotency, correctness)" width="760" loading="lazy">
</picture>

AI is changing data engineering — but not by replacing SQL or making streaming obsolete. The more interesting shift is that AI is becoming an additional interface and operational layer over existing infrastructure.

### AI-assisted pipeline development

Newer tools work with project context rather than generating isolated snippets.

**Databricks Genie Code** is the AI coding and data assistant in the Databricks workspace. It operates within the Lakeflow Pipelines Editor, notebooks, and the SQL editor. Its agentic mode can run code, inspect results, and fix errors iteratively — agentic features require partner-powered AI to be enabled in the workspace.

**Google BigQuery Data Engineering Agent** generates and organises pipeline code through Dataform. It can validate generated code and fix compilation errors, propose optimisations, and troubleshoot issues. Its documentation states it cannot execute pipelines — a person must review and schedule them.

**dbt Wizard** is dbt's AI agent for governed data development. It uses dbt project context — lineage and tests from the dbt Information Schema — to support investigation, modification, validation, and review workflows. (Note: dbt Copilot is no longer sold or enabled for new accounts as of November 2026; existing customers keep access.)

The key distinction across these tools: they inspect existing models, dependencies, schema definitions, tests, and execution results before proposing changes. That's different from a code autocomplete that generates SQL in isolation.

**But successful compilation is not proof of business correctness.** A generated SCD2 MERGE statement can compile and still close the wrong historical record.

### Natural-language querying

Platforms like Databricks Genie and Snowflake Cortex let users ask analytical questions in natural language. Snowflake Cortex Agents can coordinate structured querying, retrieval, and tool calls in a single request.

This introduces a critical dependency: **semantic modelling**.

"How many active customers did we onboard last quarter?" sounds simple. But before generating SQL, the system needs to know what qualifies as a customer, what "active" means, whether "onboarding" means initiated or completed, and which date defines the reporting quarter.

**AI doesn't remove the need for semantic modelling. It makes poor semantics more expensive.** If the semantic layer is wrong, natural-language querying scales the problem — the same incorrect definition runs for every person who asks a similar question.

### A useful frame

| Platform responsibility | AI contribution |
|---|---|
| Transaction consistency | Explain failures and suggest recovery steps |
| Idempotent writes | Generate or review implementation approaches |
| Schema enforcement | Explain changes and propose migration fixes |
| SCD correctness | Suggest transformations and test cases |
| Data quality enforcement | Recommend rules and investigate failures |
| Controlled publication | Prepare and validate changes before approval |

The platform remains responsible for correctness, consistency, and recoverability. The agent helps engineers understand and operate it — it doesn't replace the guarantees.

**An agent that can modify production data needs strict boundaries.** Approval must be enforced by the execution architecture, not just by a prompt instruction.

## Wrapping It All Up

Back to that 3am call. The fraud team's stale records are a streaming + CDC problem (§5). The search team's six-hour-old index is a pipeline freshness problem — either a faster CDC path or a monitored SLA with a data contract (§10). The reporting team's concern about "correct numbers" is a question about Gold table quality guarantees and a reconciliation check (§10). The ML team's successful-but-wrong dbt run is exactly what data contracts exist to prevent: a schema that didn't change, but whose meaning did (§10). One on-call incident, four different architectural problems, four different tools.

Looking back at how these patterns evolved, a few things stand out.

**Newer architectures rarely eliminate older ones.** Warehouses didn't disappear when data lakes arrived. Batch didn't become irrelevant when streaming became popular. Each pattern addresses a different set of constraints, and most real platforms use several in combination.

**Latency is only one dimension.** A system that processes data in milliseconds but can't recover safely from failure isn't necessarily better than a batch system that produces a correct result every morning. What is the system's recovery path? Can it replay? Does it guarantee exactly-once delivery of changes to downstream consumers?

**Data quality is an architectural responsibility.** Validation, contracts, observability, lineage, and reconciliation should be designed into the platform from the start, not added after a pipeline has been running in production for six months.

**AI changes the interface, not the fundamentals.** Agents can generate pipelines, investigate anomalies, explain lineage, and propose recovery steps. But they still operate on top of systems that need deterministic processing, controlled state changes, validation, and auditability. The most interesting direction isn't an AI system replacing a data platform. It's a data platform that can increasingly explain itself — while the guarantees that actually matter stay in the deterministic infrastructure underneath.

---

## References

### Data architecture and table formats
- [Databricks — Medallion architecture](https://docs.databricks.com/aws/en/lakehouse/medallion/)
- [Apache Iceberg — Table format specification](https://iceberg.apache.org/spec/)
- [Delta Lake — Documentation](https://docs.delta.io/)
- [Apache Hudi — Concepts](https://hudi.apache.org/docs/concepts/)

### Ingestion and processing
- [Debezium — Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [Apache Flink — Fault tolerance](https://nightlies.apache.org/flink/flink-docs-stable/docs/learn-flink/fault_tolerance/)
- [Confluent — Schema evolution and compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html)

### Data quality and governance
- [Open Data Contract Standard — bitol-io](https://github.com/bitol-io/open-data-contract-standard)
- [OpenLineage — Data quality assertions](https://openlineage.io/docs/spec/facets/dataset-facets/data_quality_assertions/)
- [Databricks — Lakeflow Expectations](https://docs.databricks.com/aws/en/ldp/expectations)
- [Kimball Group — Late-arriving dimensions](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/late-arriving-dimension/)

### AI and data engineering
- [Databricks — Genie Code](https://docs.databricks.com/gcp/en/genie-code)
- [Google Cloud — Data Engineering Agent](https://docs.cloud.google.com/gemini/data-agents/data-engineering-agent/agent-overview)
- [dbt — Wizard overview](https://docs.getdbt.com/docs/platform/wizard-overview)
- [Snowflake — Cortex Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents)

*Architecture patterns evolve. Check product documentation for current feature availability, pricing, and platform-specific limitations before using these examples as implementation guidance.*
