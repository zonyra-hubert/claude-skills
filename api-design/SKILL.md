---
name: api-design
description: Apply Lauret's The Design of Web APIs, Bloch's API design maxims and the Google API Design Guide when designing, documenting or reviewing a web API or library interface.
---

# API design: interfaces people can use and you can keep

Use this skill when designing a new API, adding endpoints or methods to an existing one, writing an API contract (OpenAPI, protobuf, a library's public interface), or reviewing someone else's design. It draws mainly on Arnaud Lauret's *The Design of Web APIs*, Joshua Bloch's talk and paper *How to Design a Good API and Why It Matters*, and Google's *API Design Guide* with its API Improvement Proposals (AIPs), with support from JJ Geewax's *API Design Patterns*, the HTTP semantics standard (RFC 9110), the Problem Details standard (RFC 9457) and Hyrum's Law. Every rule below is paraphrased so it can be applied directly.

The idea all three main sources share: **an API is a user interface for developers, and it is very hard to change once people depend on it. Design it from the consumer's goals outward, keep it small and consistent, and treat every public detail as a promise.**

## When to use it

- Designing a REST, RPC (gRPC) or library API from scratch, or extending one.
- Writing or reviewing an OpenAPI or protobuf contract before implementation.
- Choosing names, resource structure, error formats, pagination, versioning or idempotency rules.
- Reviewing a pull request that changes a public interface.
- Planning a breaking change or deprecation.
- Not for: internal code structure behind the API (use `clean-code`), service decomposition and storage choices (use `system-design`), or threat modelling (use `security-review`).

## How to use it

1. **Start from consumers and goals** (section 1): who calls this, what they're trying to get done, and in what order.
2. **Model the domain as resources or operations** (sections 2 and 3), using the consumers' vocabulary, not the database schema.
3. **Apply the conventions** in sections 3 to 5: standard methods, naming, errors, pagination, idempotency.
4. **Plan for change** (section 6) before the first release, not after.
5. **Write the contract and examples first**, then check the design against the checklist and report with the output format below.

---

## 1. Design from the consumer's side (Lauret)

- **An API exists to let someone reach a goal.** List the consumer's goals as "what they want to do" and "what they need to provide and get back", before you think about URLs or classes. Lauret's goals canvas asks, for each goal: who, what, how, inputs (and where they come from), outputs (and how they are used), and which goals follow.
- **Hide the provider's internals.** Don't let database tables, internal service boundaries, legacy codes or implementation steps leak into the interface. A consumer shouldn't need to know how you store or compute something to use it.
- **Make it usable, the same way a good UI is usable.** Apply ordinary usability thinking: clear names, obvious next steps, consistent patterns, sensible defaults, helpful feedback, and few things to remember. Representations should be easy to read and use without a lookup table.
- **Keep it simple by keeping it focused.** Group goals into cohesive APIs; don't build one giant interface that does everything, and don't split a single goal across many calls if one would do.
- **Design for the whole lifecycle.** Think about security (least exposure of data and actions), efficiency on the network (payload size, number of round trips, caching), evolvability, and documentation as part of design, not afterwards.
- **Contract first.** Describe the API in a machine-readable format such as OpenAPI before coding, review it with real consumers, and generate docs, mocks and tests from it.

## 2. Bloch's maxims for good APIs

- **An API should do one thing and do it well.** If you can't name it clearly, the concept is probably muddled.
- **As small as possible, but no smaller.** Anything you add you can never take away. When in doubt, leave it out.
- **Implementation must not leak into the API.** Exposed details (exceptions, formats, ordering, timing) become things callers rely on.
- **Minimise accessibility and mutability.** Make everything as private as possible and prefer immutable values; fewer moving parts means fewer surprises.
- **Names matter.** The API is a little language. Use self-explanatory, consistent names; the same word should mean the same thing everywhere, and different things should have different words.
- **Documentation matters.** Document every public element: what it does, its preconditions, postconditions, side effects, units, thread safety and error cases. Undocumented behaviour will still be depended on.
- **Don't make the client do anything the library could do.** Boilerplate in every caller is a sign of a missing abstraction.
- **Obey the principle of least astonishment.** Every method should do what a reasonable caller would guess from its name.
- **Fail fast.** Report errors as early as possible, ideally at compile time or at the point of the bad input, not later as corrupt state.
- **Provide programmatic access to everything in string form.** Don't make callers parse your messages to get data.
- **Use consistent parameter ordering and avoid long parameter lists.** Three or fewer parameters is a good aim; identical-typed parameters in a row invite mix-ups. Use option objects or builders instead.
- **Avoid return values that demand exceptional processing,** such as null for "none"; return an empty collection instead.
- **Use exceptions only for exceptional conditions,** and don't force callers to catch them for normal control flow.
- **Write to the API before you build it.** Write example client code for the main use cases early and keep it as tests; plan to write at least three different clients to see whether the API generalises.
- **APIs are forever** once published, so get early feedback from as many people as possible while change is still cheap.

## 3. Resource-oriented design (Google API Design Guide and AIPs)

- **Model the API as resources arranged in a hierarchy,** each with a stable name such as `publishers/123/books/456`. Collections hold resources of one type. Most functionality should be expressed as operations on these nouns.
- **Prefer the standard methods:** List, Get, Create, Update, Delete. In HTTP they map to `GET` on a collection, `GET` on a resource, `POST` on a collection, `PATCH` on a resource and `DELETE` on a resource. A small set of familiar verbs makes a large API learnable.
- **Use custom methods only when a standard one can't express the action** (for example `:cancel`, `:move`, `:batchGet`). Name them as verbs, and keep them rare.
- **Partial updates use a field mask** or equivalent, so a client can change one field without overwriting others it didn't send.
- **Name consistently:** plural nouns for collections, lowerCamelCase or snake_case chosen once for fields, no abbreviations unless universal, units in field names where ambiguous (`size_bytes`, `timeout_seconds`), and timestamps in a standard format such as RFC 3339 in UTC.
- **Long-running work returns an operation** the client can poll, rather than holding a request open.
- **Lists must paginate from day one,** using an opaque page token and a page size the server may cap. Adding pagination later is a breaking change.
- **Filtering and ordering** use a documented, consistent syntax across all List methods.
- **Use standard fields** for common concepts (`create_time`, `update_time`, `etag`, `display_name`) so clients learn them once.
- **Optimistic concurrency.** Use etags or version numbers for optimistic concurrency so two writers can't silently overwrite each other.

## 4. HTTP semantics and errors (RFC 9110, RFC 9457, widely shared practice)

- **Respect method semantics.** `GET`, `HEAD` and `OPTIONS` are safe (no side effects). `GET`, `PUT` and `DELETE` are idempotent: repeating them has the same effect as doing them once. `POST` and `PATCH` are not idempotent by default.
- **Make retries safe.** For non-idempotent creates and payments, accept a client-supplied idempotency key so a retried request doesn't create duplicates.
- **Use status codes for their defined meaning:** 2xx success (201 for created, 204 for no body), 4xx for client errors (400 malformed, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 412 precondition failed, 422 semantically invalid, 429 rate limited), 5xx for server faults. Never return 200 with an error inside.
- **Return errors in one structured format** across the whole API, such as Problem Details: a machine-readable type or code, a short human title, a specific detail message, and field-level information for validation errors. Messages should tell the caller what went wrong and how to fix it, without leaking stack traces or internal names.
- **Validate everything at the edge and report all validation errors at once** where practical, so callers don't fix them one round trip at a time.
- **Support caching where it's safe** with `Cache-Control`, `ETag` and conditional requests.
- **Document rate limits and return them in headers,** with a clear retry hint on 429 and 503.

## 5. Patterns for common problems (Geewax, Lauret)

| Problem | Pattern |
|---|---|
| Large result sets | Opaque page tokens; server-capped page size; stable ordering |
| Client retries after timeouts | Idempotency keys or naturally idempotent `PUT` with client-chosen IDs |
| Lost updates from concurrent writers | Etags with `If-Match`; 412 on mismatch |
| Slow operations | Return a long-running operation resource to poll or subscribe to |
| Many calls to do one job | Batch methods or a goal-oriented endpoint, not chatty fine-grained calls |
| Clients need only some fields | Field masks or sparse fieldsets |
| Bulk changes that must all succeed | An explicit batch method with clear atomicity rules, stated in the docs |
| Notifying clients of events | Webhooks with signed payloads, retries and an event ID for de-duplication |
| Polymorphic or optional data | `oneOf`-style unions with an explicit type field, not ambiguous nullable blobs |

## 6. Evolving without breaking people

- **Hyrum's Law:** with enough users, every observable behaviour of your API will be relied on by somebody, documented or not. Keep observable behaviour (ordering, error text, timing, defaults) deliberate.
- **Know what breaks clients:** removing or renaming a field, endpoint or enum value; changing a type, default, meaning or status code; making an optional input required; tightening validation. Adding optional inputs, new fields, new endpoints and (usually) new enum values is backward compatible, provided clients were told to ignore unknown fields and values.
- **Tell clients to be tolerant readers:** ignore unknown fields, handle unknown enum values gracefully.
- **Version deliberately.** Pick one scheme (major version in the path, such as `/v1/`, is the most common, and the one Google recommends) and bump the major version only for breaking changes. Don't version every release.
- **Deprecate with a timeline:** announce, mark in docs and responses (the `Deprecation` and `Sunset` headers exist for this), measure remaining usage, then remove.
- **Prefer additive change.** A new field or method beside the old one is almost always cheaper than changing the old one.

---

## Step-by-step method

1. List the consumers and their goals; for each goal, note inputs, outputs and what happens next.
2. Identify the resources (nouns) and their relationships; sketch the hierarchy and naming.
3. Map each goal to a standard method on a resource; add a custom method only where none fits.
4. Define representations: field names, types, units, required versus optional, standard fields.
5. Decide cross-cutting rules once: errors, pagination, filtering, idempotency, concurrency, auth scopes, rate limits, versioning.
6. Write the contract (OpenAPI or protobuf) with realistic examples for every operation, including errors.
7. Write client code for the top three use cases against the contract; fix anything awkward.
8. Review with at least one real consumer and one person who didn't design it.
9. Run the checklist below; record decisions and their reasons in the docs.
10. Release, then evolve additively; plan deprecations with dates.

## Checklist

- [ ] Every operation traces back to a stated consumer goal.
- [ ] Names use the consumers' vocabulary and are consistent across the API.
- [ ] No database columns, internal IDs, service names or implementation steps leak out.
- [ ] Standard methods are used wherever possible; custom methods are few and verb-named.
- [ ] HTTP methods and status codes follow their defined semantics.
- [ ] All errors share one structured format with actionable messages.
- [ ] Every list paginates and has a capped page size and stable order.
- [ ] Non-idempotent writes accept an idempotency key or equivalent.
- [ ] Concurrent updates are protected (etags, versions).
- [ ] Partial updates don't overwrite fields the client didn't send.
- [ ] Units, formats (timestamps, money, IDs) and defaults are explicit.
- [ ] Each endpoint exposes only the data and actions its consumer needs.
- [ ] The contract is documented with examples for success and failure.
- [ ] Compatibility rules and a versioning and deprecation policy are written down.
- [ ] Sample client code for the main use cases is short and reads naturally.

## Output format

When designing, produce:

```
Consumers and goals: <who, what they need to do, in what order>
Resources: <hierarchy and names>
Operations:
  <METHOD /path or RPC name> - <goal it serves> - <request> -> <response> - <errors>
Cross-cutting rules: <errors, pagination, idempotency, concurrency, auth, versioning>
Open questions: <decisions that need consumer input>
Contract: <OpenAPI or protobuf sketch with one example per operation>
```

When reviewing, report findings by severity:

```
Summary: <one-sentence verdict>
Breaking or blocking:
  - <element> - <principle broken> - <consumer impact> - <specific fix>
Should fix:
  - ...
Nice to have:
  - ...
Compatibility notes: <anything that would break existing clients>
```

Every finding names the endpoint or field, the rule it breaks, who is affected and a concrete alternative.

## Common pitfalls

- Mirroring the database schema, so the API changes whenever storage does.
- Designing endpoints around screens of one front end instead of consumer goals.
- Verbs in resource paths (`/getUser`, `/createOrder`) instead of methods on nouns.
- Returning 200 with an error body, or using 500 for bad input.
- Different error shapes, naming styles or pagination schemes in different parts of the API.
- Unbounded list endpoints that work in testing and fall over in production.
- `PUT`-style full replacement where clients only meant to change one field.
- Retries that create duplicate orders or payments because there is no idempotency key.
- Leaking internal exceptions, stack traces or IDs in error messages.
- Adding a field "just in case"; every addition is a permanent commitment.
- Shipping without writing any client code against the design.
- Breaking changes slipped into a minor release, or a new major version for every small change.

## Sources

- Arnaud Lauret, *The Design of Web APIs* (2nd edition)
- Joshua Bloch, *How to Design a Good API and Why It Matters* (OOPSLA 2006 companion talk and paper)
- Google, *API Design Guide* and the API Improvement Proposals (AIPs)
- JJ Geewax, *API Design Patterns*
- IETF, *RFC 9110: HTTP Semantics*
- IETF, *RFC 9457: Problem Details for HTTP APIs*
- Hyrum Wright, Hyrum's Law (as described in *Software Engineering at Google*)
