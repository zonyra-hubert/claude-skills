---
name: system-design
description: Apply Kleppmann's DDIA, Evans' Domain-Driven Design and Bass et al.'s architecture practice when designing, reviewing or documenting a software system's architecture.
---

# System design: architectures that meet their real requirements

Use this skill when designing a new system or a major change to one, choosing storage, messaging or service boundaries, writing a design document or architecture decision record, or reviewing someone else's design. It draws mainly on Martin Kleppmann's *Designing Data-Intensive Applications* (with Chris Riccomini on the 2nd edition), Eric Evans' *Domain-Driven Design* and Bass, Clements & Kazman's *Software Architecture in Practice*, with support from Vlad Khononov's *Learning Domain-Driven Design*, Richards & Ford's *Fundamentals of Software Architecture*, Michael Nygard's *Release It!* and his architecture decision records, and Google's *Site Reliability Engineering*. Every rule below is paraphrased so it can be applied directly.

The idea the three main sources share: **architecture is a set of trade-offs made to satisfy specific, measurable quality requirements in a specific domain. Understand the domain and the requirements first, choose the simplest structure that meets them, and write down why.**

## When to use it

- Writing or reviewing a design doc, RFC or architecture proposal.
- Choosing between databases, caches, queues, streams or batch jobs.
- Deciding service or module boundaries, or whether to split a monolith.
- Planning for scale, availability, consistency, latency or cost targets.
- Answering "how would you design X?" questions, including interview practice.
- Not for: the shape of an individual API (use `api-design`), code-level structure (use `clean-code`), or threat modelling (use `security-review`).

## How to use it

1. **Pin down the requirements** (section 1): functional scope plus quality-attribute scenarios with numbers.
2. **Model the domain** (section 2): subdomains, bounded contexts and the language each uses.
3. **Choose data systems** (section 3) from the access patterns and consistency needs, not from fashion.
4. **Pick structure and tactics** (sections 4 and 5) that serve the top quality attributes, and name what each choice costs.
5. **Record decisions and evaluate** (section 6), then run the checklist and report with the output format below.

---

## 1. Requirements drive architecture (Bass, Clements & Kazman)

- **Architecture exists to achieve quality attributes,** not just functions. Almost any structure can deliver the features; the structure is chosen for availability, performance, modifiability, security, testability, deployability, usability and cost.
- **Write quality-attribute scenarios, not adjectives.** "Fast" and "scalable" can't be tested. A scenario names a source, a stimulus, the environment, the part of the system affected, the response and a measurable response target, for example: under peak load, a user's search returns within 300 ms at the 99th percentile.
- **Find the architecturally significant requirements.** Few requirements actually shape the architecture; rank them by business value and technical difficulty, and design for the top handful.
- **Every tactic trades one attribute against another.** Replication improves availability and costs consistency or money; caching improves latency and costs freshness; indirection improves modifiability and costs performance. State the trade explicitly.
- **Constraints are inputs too:** team size and skills, deadlines, budget, regulation, existing systems and platforms.
- **Document views for their audience.** Describe structure from several angles (modules, runtime components and connectors, deployment) rather than one diagram that mixes them.
- **Evaluate before building.** Methods such as ATAM walk the key scenarios through the design to expose risks, sensitivity points (where one parameter strongly affects an attribute) and trade-off points (where it affects several).

## 2. Model the domain first (Evans, Khononov)

- **Talk the domain's language.** Build a ubiquitous language with domain experts and use the same terms in conversation, documents and code. When words drift, the model and the code drift too.
- **Split the problem into subdomains:** core (where the business competes, worth the most design effort), supporting (needed but not differentiating) and generic (solved problems: buy or reuse).
- **Draw bounded contexts.** A model is only consistent within a boundary; the same word (customer, order) may rightly mean different things in billing and in shipping. Don't force one enterprise-wide model.
- **Map the relationships between contexts** with a context map: who depends on whom, and how (shared kernel, customer-supplier, conformist, anticorruption layer, open host service with a published language, or separate ways).
- **Protect your model with an anticorruption layer** when integrating with a legacy or external system whose model you don't want to adopt.
- **Aggregates are consistency boundaries.** Group the entities that must change together under one root, keep aggregates small, reference other aggregates by ID, and accept eventual consistency between them.
- **Bounded contexts are good candidates for service or module boundaries;** boundaries drawn along technical layers or database tables usually aren't.
- **Refine the model continuously** as understanding deepens; a breakthrough in the model is worth refactoring for.

## 3. Data systems (Kleppmann)

- **Three goals for any data system:** reliability (keeps working correctly despite hardware faults, software bugs and human error), scalability (has a reasonable way to cope as load grows) and maintainability (operable, simple, evolvable). The 2nd edition also stresses operability in the cloud and the legal and ethical duties around personal data.
- **Describe load and performance precisely.** Name load parameters (requests per second, read-to-write ratio, fan-out, data volume) and measure response times as percentiles; the tail (p99, p999) is what the heaviest users feel.
- **Choose the data model from the access patterns.** Relational for joins and many-to-many relationships, document for self-contained trees read together, graph for highly connected data, and specialised stores (search index, time series, column store for analytics) where the queries demand them.
- **Know your storage engine's shape.** Log-structured stores favour writes; B-tree stores favour reads; column-oriented storage suits analytical scans. OLTP and analytics workloads usually belong in different systems.
- **Plan for schema evolution.** Encodings and schemas must allow old and new code to read each other's data (backward and forward compatibility) during rolling deploys.
- **Replication** (single-leader, multi-leader or leaderless) buys availability and read scale; understand replication lag and the anomalies it causes, and offer guarantees such as read-your-writes where users would notice.
- **Partitioning (sharding)** buys write and storage scale; pick keys that spread load evenly, watch for hot spots, and know that cross-partition queries and secondary indexes get expensive.
- **Transactions and isolation levels are a contract.** Weak isolation allows lost updates, write skew and phantoms; know which level you have and what it permits.
- **Distributed systems are unreliable by nature:** networks drop and delay messages, clocks drift, processes pause. Design for partial failure and don't trust timeouts or wall clocks for correctness.
- **Consistency and consensus.** Linearizability is expensive and limits availability under network partitions; use consensus-backed systems for leader election, locks and uniqueness, and weaker guarantees where they're enough.
- **Derived data and streams.** Treat the system of record as the source of truth and derive caches, indexes and views from it, ideally via a change log or event stream so they can be rebuilt. Batch and stream processing are two speeds of the same idea.
- **End-to-end correctness needs end-to-end checks.** Idempotent operations and request IDs make retries safe across the whole pipeline.

## 4. Structure and styles (Richards & Ford, Bass et al.)

| Style | Good for | Costs |
|---|---|---|
| Modular monolith | Small teams, evolving domains, simple ops | Must enforce module boundaries by discipline |
| Layered | Simple CRUD apps | Changes cut across layers; tends to a big ball of mud |
| Microservices | Independent teams and deploys, varied scaling | Network failures, data consistency, heavy operational load |
| Event-driven | Decoupled producers and consumers, high throughput | Harder to trace, reason about order and debug |
| Pipeline or batch | Data transformation, analytics | Latency; reprocessing design needed |
| Serverless or managed services | Spiky load, small teams | Vendor coupling, cold starts, cost at steady high load |

- **Start with the simplest structure that meets the scenarios.** Distribution is a cost paid for specific benefits; split only where team autonomy, scaling or fault isolation demand it.
- **Match boundaries to teams** (Conway's law): system structure tends to mirror communication structure, so design both together.
- **Separate what changes for different reasons,** and keep coupling between parts low and explicit through stable interfaces.
- **Prefer reversible decisions;** for irreversible ones (data model, public contracts, vendor lock-in) spend more analysis.

## 5. Resilience and operations (Nygard, Google SRE)

- **Assume every integration point will fail or slow down.** Use timeouts on every remote call, circuit breakers to stop hammering a failing dependency, bulkheads to keep one failure from taking everything down, and back-pressure or load shedding when overloaded.
- **Retries need limits, backoff with jitter and idempotency,** or they turn a blip into an outage.
- **Avoid unbounded resources:** queues, result sets, thread pools and caches all need caps.
- **Set service level objectives** from what users need, measure them with service level indicators, and use the error budget to balance reliability work against features.
- **Design for observability:** structured logs, metrics and traces that let someone on call answer new questions without shipping code.
- **Make deploys boring:** automated, incremental (canary or staged), and quick to roll back; keep schema changes backward compatible across a deploy.
- **Plan capacity and cost** with back-of-the-envelope numbers before building, and revisit them with real measurements.

## 6. Record and review decisions

- **Write architecture decision records (Nygard):** a short note per significant decision with context, the decision, alternatives considered and consequences. Keep them with the code.
- **Name the risks and unknowns** and how you'll retire each (spike, prototype, load test).
- **Revisit decisions** when the scenarios that justified them change.

---

## Step-by-step method

1. Write the problem statement and scope: users, core use cases, what is out of scope.
2. Write five to ten quality-attribute scenarios with numbers; rank them.
3. Estimate load: users, requests per second (average and peak), read-write ratio, data size and growth, latency targets.
4. Map subdomains and bounded contexts; note core versus generic and how contexts integrate.
5. Sketch the high-level components and data flow for the main use cases.
6. Choose data stores per context from access patterns, consistency needs and scale.
7. Walk each top scenario through the sketch; add tactics (replication, partitioning, caching, queues, circuit breakers) only where a scenario needs them, and note what each costs.
8. Cover failure: for each component and dependency, what happens when it is slow, down or returns bad data.
9. Cover operations: SLOs, observability, deployment, migration from the current state, cost.
10. Write ADRs for the significant decisions and list open risks with how to retire them.
11. Review with someone who didn't design it; run the checklist.

## Checklist

- [ ] Quality requirements are scenarios with measurable targets, ranked by priority.
- [ ] Load estimates (peak and growth) exist and the design is sized against them.
- [ ] Bounded contexts are named, with a context map and a ubiquitous language per context.
- [ ] Service or module boundaries follow the domain, not technical layers or tables.
- [ ] Each data store choice is justified by access patterns and consistency needs.
- [ ] Consistency guarantees are stated per data flow, and anomalies users could see are handled.
- [ ] Replication, partitioning and caching each serve a named scenario.
- [ ] Every remote call has a timeout; retries are bounded and idempotent.
- [ ] Failure of each dependency has a defined behaviour.
- [ ] No unbounded queues, lists, pools or caches.
- [ ] Schema and contract changes can roll out without downtime.
- [ ] SLOs, monitoring and alerting are defined.
- [ ] Personal data handling, retention and deletion are designed in.
- [ ] Trade-offs and rejected alternatives are written down in ADRs.
- [ ] The design is the simplest one that meets the top scenarios.

## Output format

When designing, produce:

```
Problem and scope: <users, core use cases, out of scope>
Quality scenarios (ranked): <stimulus -> response, with target>
Estimates: <load, data size, growth, latency budgets>
Domain: <subdomains (core/supporting/generic), bounded contexts, context map>
Architecture: <components, data flow, style chosen and why>
Data: <store per context, model, replication, partitioning, consistency>
Failure and operations: <failure modes, resilience tactics, SLOs, observability, deployment>
Decisions: <ADR-style: decision, alternatives, consequences>
Risks and open questions: <and how to retire each>
```

When reviewing, report findings by severity:

```
Summary: <one-sentence verdict>
Blocking:
  - <component or decision> - <requirement or principle at risk> - <impact> - <specific fix>
Should fix:
  - ...
Consider:
  - ...
Missing information: <scenarios, estimates or decisions the design needs>
```

Every finding names the part of the design, the scenario or principle it threatens, the consequence and a concrete alternative.

## Common pitfalls

- Starting with technologies ("we'll use Kafka and Kubernetes") before requirements.
- Quality goals stated as adjectives with no numbers to test against.
- Microservices for a small team or an unsettled domain, producing a distributed monolith.
- One shared database across services, so no service can change its schema.
- One enterprise-wide model that tries to mean the same thing everywhere.
- Designing for averages and ignoring tail latency and peak load.
- Assuming the network is reliable, clocks agree and dependencies respond.
- Retries without backoff or idempotency, causing retry storms and duplicate writes.
- Caches with no invalidation story; derived data that can't be rebuilt.
- Picking strong consistency everywhere (slow, fragile) or nowhere (confusing anomalies).
- No migration path from the current system, or no rollback plan.
- Decisions made without recording why, so they get relitigated or blindly copied.

## Sources

- Martin Kleppmann (and Chris Riccomini, 2nd edition), *Designing Data-Intensive Applications*
- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software*
- Len Bass, Paul Clements & Rick Kazman, *Software Architecture in Practice* (4th edition)
- Vlad Khononov, *Learning Domain-Driven Design*
- Mark Richards & Neal Ford, *Fundamentals of Software Architecture*
- Michael T. Nygard, *Release It!* (2nd edition) and *Documenting Architecture Decisions* (blog post)
- Betsy Beyer et al. (eds.), *Site Reliability Engineering: How Google Runs Production Systems*
- Melvin Conway, *How Do Committees Invent?* (1968), the origin of Conway's law
