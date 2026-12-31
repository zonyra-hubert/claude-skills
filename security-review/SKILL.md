---
name: security-review
description: Apply Shostack's threat modeling, Anderson's Security Engineering and OWASP Top 10 and ASVS when designing, reviewing or auditing software for security weaknesses.
---

# Security review: find what can go wrong before an attacker does

Use this skill when threat modelling a system or feature, reviewing a design or pull request for security, auditing a web app or API, or deciding which security controls a project needs. It draws mainly on Adam Shostack's *Threat Modeling: Designing for Security*, Ross Anderson's *Security Engineering* (3rd edition) and two OWASP standards: the *Top 10* (2025 edition) and the *Application Security Verification Standard* (ASVS 5.0). It adds Saltzer & Schroeder's classic design principles, the OWASP Cheat Sheet Series, MITRE's CWE Top 25 and the OWASP Top 10 for LLM Applications. Every rule below is paraphrased so it can be applied directly.

The idea the sources share: **security is a property of the whole system, judged against a specific threat model. Know what you are protecting and from whom, look systematically for ways it fails, fix the causes in the design, and verify against a written standard rather than intuition.**

## When to use it

- Writing or reviewing a design doc, and you need a threat model.
- Reviewing code that touches authentication, authorisation, input handling, secrets, files, payments, personal data or third-party calls.
- Preparing for a penetration test, audit or compliance review, or triaging its findings.
- Choosing which ASVS level a project should meet.
- Adding AI or LLM features that call tools or handle untrusted text.
- Not for: overall architecture trade-offs (use `system-design`), API shape (use `api-design`), or general code quality (use `clean-code`). Never use it to build exploits against systems the user doesn't own or isn't authorised to test.

## How to use it

1. **Model the system** (section 1): what are we working on, drawn as data flows with trust boundaries.
2. **Find threats** (sections 1 and 2): STRIDE per element and boundary, plus the incentives and human factors Anderson stresses.
3. **Check against known failure classes** (section 3): walk the OWASP Top 10 categories.
4. **Verify controls** (section 4): pick an ASVS level and check the relevant requirement areas.
5. **Apply design principles** (section 5) to choose fixes that remove causes, not symptoms.
6. Run the checklist and report with the output format below.

---

## 1. Threat modelling (Shostack)

- **The four questions.** Every threat model answers: What are we working on? What can go wrong? What are we going to do about it? Did we do a good job? Any method that answers these counts; don't wait for a perfect process.
- **Model before you hunt.** Draw a data flow diagram: external entities (users, other systems), processes, data stores and data flows. Then draw **trust boundaries** wherever data crosses between different levels of privilege or ownership (browser to server, service to database, your code to a vendor). Most threats sit on those boundaries.
- **STRIDE** gives a structured way to ask "what can go wrong" for each element:
  - **Spoofing**: pretending to be someone or something else. Countered by authentication.
  - **Tampering**: changing data or code. Countered by integrity controls.
  - **Repudiation**: denying an action with no way to prove it. Countered by trustworthy logs.
  - **Information disclosure**: exposing data to those who shouldn't see it. Countered by confidentiality controls.
  - **Denial of service**: exhausting or blocking a resource. Countered by availability controls.
  - **Elevation of privilege**: gaining abilities you weren't granted. Countered by authorisation.
- **Processes face all six; data stores mostly tampering, disclosure and denial; data flows tampering, disclosure and denial; external entities spoofing and repudiation.** Use this to make sure no element gets skipped.
- **Attack trees** help for a single high-value goal: put the attacker's goal at the root and break it into the alternative ways to reach it, then mark which branches are cheap or likely.
- **Four ways to handle a threat:** mitigate it (add a control), eliminate it (remove the feature or data), transfer it (to a party better placed, with their agreement), or accept it (explicitly, by someone with authority). Unaddressed is not a fifth option.
- **Track threats like bugs.** Each one goes into the tracker with an owner; validation means checking the model still matches what was built and that each mitigation exists and works.
- **Threat model early and often.** Cheapest at design time, repeated when the design changes. Developers can do it; it is not only a job for specialists.

## 2. Security engineering (Anderson)

- **Four things must line up: policy, mechanism, assurance and incentive.** Policy says what you want to achieve; mechanisms (crypto, access control, hardware) enforce it; assurance is how much you can trust the mechanisms; incentives decide whether the people involved will make it work. Most real failures come from a gap between them, not from broken cryptography.
- **Know the threat model you are engineering against.** Systems fail when built against yesterday's or an imagined attacker. Name the adversaries realistically: opportunistic criminals, insiders, competitors, states, curious users.
- **Economics drives security.** When the party who could fix a risk isn't the one who suffers from it, the risk persists. Ask who bears the cost of failure and who controls the defence.
- **People are part of the system.** Users are busy, phishable and trusting; designs that need perfect behaviour will fail. Make the secure path the easy one, avoid training users to click through warnings, and assume some credentials will be stolen.
- **Protocols fail at their assumptions.** Most protocol attacks replay, reflect or reorder messages, or exploit an unstated assumption about who is talking. Write the assumptions down and check freshness and binding.
- **Access control is layered and centralised where possible.** Decisions made in many scattered places drift and leak; a single, well-tested enforcement point is easier to get right.
- **Don't rely on secrecy of the design.** Assume attackers know how the system works; only keys and credentials stay secret.
- **Plan for detection and recovery.** Prevention eventually fails. Logging, monitoring, revocation, patching and incident response are part of the design, not afterthoughts.
- **Assurance is evidence.** Claims of security need testing, review and, for high stakes, independent evaluation; complexity is the enemy of assurance.

## 3. Known failure classes (OWASP Top 10, 2025 edition)

Use the list as a coverage check, not as the whole of security. Paraphrased:

1. **Broken access control**: users acting outside their permissions, such as reading another user's record by changing an ID, missing checks on API routes, or server-side request forgery. Deny by default and check ownership on every request, server side.
2. **Security misconfiguration**: default accounts, verbose errors, open cloud storage, unneeded features left on, missing security headers. Use hardened, repeatable configuration.
3. **Software supply chain failures**: vulnerable, abandoned or malicious dependencies, compromised build pipelines. Keep an inventory (SBOM), pin and verify, patch quickly, protect CI/CD.
4. **Cryptographic failures**: sensitive data sent or stored without strong encryption, weak or home-made algorithms, poor key handling, fast hashes for passwords. Use vetted libraries and modern defaults.
5. **Injection**: untrusted data interpreted as code or commands (SQL, OS, LDAP, template, and cross-site scripting). Keep data and commands apart with parameterised queries, safe APIs and context-aware output encoding.
6. **Insecure design**: missing or wrong controls at the design level, such as no rate limit on password reset. Fixed with threat modelling and secure patterns, not with code patches.
7. **Authentication failures**: credential stuffing, weak or default passwords, broken recovery flows, session fixation. Use MFA, breached-password checks, rate limiting and secure session handling.
8. **Software or data integrity failures**: trusting updates, plugins, serialized objects or CI artefacts without verifying them. Sign and verify; avoid unsafe deserialisation of untrusted data.
9. **Security logging and alerting failures**: attacks that go unseen because events aren't logged, logs aren't watched, or alerts don't reach anyone.
10. **Mishandling of exceptional conditions**: errors that fail open, leak internals, leave state half-changed or crash under unexpected input. Fail closed, roll back cleanly, and return generic messages.

## 4. Verification (OWASP ASVS 5.0)

- **ASVS is a list of testable requirements** for designing, building and verifying application security. Use it as the definition of "done" for security, and for scoping tests and audits.
- **Three levels.** Level 1 is the baseline every application should meet. Level 2 suits most applications that handle sensitive data or business transactions. Level 3 is for the highest-value or highest-risk systems (critical infrastructure, health, large-scale finance). Pick the level from the risk, then apply all requirements up to it.
- **Verification needs inside access.** The standard expects reviewers to see code, configuration and documentation; black-box testing alone can't confirm most requirements.
- **Requirement areas to walk** (use the ones that apply): encoding and sanitisation; validation and business logic; web front-end security; APIs and web services; file handling; authentication; session management; authorisation; self-contained tokens; OAuth and OpenID Connect; cryptography; secure communication; configuration; data protection; secure coding and architecture; security logging and error handling.
- **Tailor, don't skip silently.** Mark requirements as not applicable with a reason; anything left unverified is a gap in the report.

## 5. Design principles (Saltzer & Schroeder, OWASP Cheat Sheets)

- **Least privilege**: every user, service and token gets only what it needs, for only as long as it needs it.
- **Fail-safe defaults**: access is denied unless explicitly granted; errors fall closed.
- **Complete mediation**: check authority on every access, not just the first one; don't cache decisions past their validity.
- **Economy of mechanism**: keep security code small and simple enough to review.
- **Open design**: security comes from keys, not secret designs.
- **Separation of privilege and duties**: high-impact actions need more than one condition or person.
- **Least common mechanism**: minimise shared state between users and tenants.
- **Psychological acceptability**: if the secure way is painful, people route around it.
- **Defence in depth**: layer independent controls so one failure isn't a breach.
- **Treat all input as untrusted** until validated at the boundary, and encode all output for its context.
- **Use proven building blocks**: framework protections, vetted crypto libraries and the relevant OWASP cheat sheet before writing your own.

## 6. AI and LLM features (OWASP Top 10 for LLM Applications)

- Treat model output and any text the model read (web pages, documents, emails) as **untrusted input**: prompt injection can turn it into instructions.
- Give tools and agents **least privilege**, require human approval for consequential or irreversible actions, and keep secrets out of prompts.
- Validate and encode model output before it reaches a browser, shell, database or another system.
- Watch for sensitive-data leakage in prompts, logs and training data, and for unbounded cost or resource use.

---

## Step-by-step method

1. State scope: the system or change, the assets (data, money, availability, reputation) and the realistic adversaries.
2. Draw or obtain a data flow diagram; mark trust boundaries and where sensitive data lives and travels.
3. For each element and boundary crossing, ask the STRIDE questions; write each threat as "an attacker can X because Y, leading to Z".
4. Walk the OWASP Top 10 categories against the design and code to catch common classes the model missed.
5. Choose the ASVS level from the risk and check the applicable requirement areas.
6. For each threat, decide mitigate, eliminate, transfer or accept; prefer fixes that remove the cause and follow the design principles.
7. Rate each finding by likelihood and impact; consider who pays if it happens (Anderson's incentive question).
8. Record threats and mitigations in the tracker with owners.
9. Verify: test that each mitigation works (including negative tests), check the model still matches the build, and note residual risk.
10. Revisit when the design, dependencies or threat landscape change.

## Checklist

- [ ] Assets, adversaries and trust boundaries are written down.
- [ ] Every element and boundary has been through STRIDE.
- [ ] Authorisation is checked server side on every request, deny by default, including object ownership.
- [ ] Authentication uses MFA where it matters, rate limiting, safe recovery and secure sessions.
- [ ] All untrusted input is validated; queries are parameterised; output is encoded for its context.
- [ ] Secrets are not in code, logs or client bundles; keys are managed and rotatable.
- [ ] Sensitive data is encrypted in transit and at rest with vetted libraries; passwords use a slow, salted hash.
- [ ] Dependencies are inventoried, pinned, scanned and patched; the build pipeline is protected.
- [ ] Updates, plugins and serialized data are verified before use.
- [ ] Configuration is hardened, with no defaults, debug modes or open storage in production.
- [ ] Errors fail closed, roll back cleanly and don't leak internals.
- [ ] Security events are logged without sensitive data, monitored, and alerts reach a person.
- [ ] An ASVS level is chosen and its applicable requirements are verified or marked with reasons.
- [ ] AI features treat model input and output as untrusted and gate risky tool actions.
- [ ] Each threat has a decision (mitigate, eliminate, transfer, accept) and an owner.

## Output format

When threat modelling, produce:

```
Scope: <system or change, assets, adversaries, ASVS level and why>
Model: <components, data flows, trust boundaries (diagram or list)>
Threats:
  - [STRIDE category] <attacker can X because Y, leading to Z> - likelihood/impact - decision - mitigation - owner
Residual risks accepted: <risk, who accepted it>
Validation plan: <tests and reviews that will show mitigations work>
```

When reviewing code or a design, report findings by severity:

```
Summary: <one-sentence verdict>
Critical:
  - <file:line or component> - <weakness (OWASP category / CWE)> - <how it could be exploited and impact> - <specific fix>
High:
  - ...
Medium / Low:
  - ...
Not verified: <areas or ASVS requirements outside what could be checked>
```

Critical means remote compromise, broad data exposure or auth bypass; high means a realistic path to significant harm; medium and low cover harder-to-exploit or limited-impact issues. Every finding names the location, the weakness class, a plausible attack and a concrete fix, ideally with corrected code. Describe exploitation at the level needed to judge severity, not as a working exploit.

## Common pitfalls

- Starting with a tool scan and calling it a review; scanners miss design and logic flaws.
- Threat modelling once, at the end, and never updating the model.
- Checking authorisation only in the UI, or only on the first request.
- Treating the OWASP Top 10 as a complete standard rather than an awareness list.
- Home-made crypto, fast password hashes, or secrets committed to the repository.
- Blocklist input filtering instead of parameterisation and output encoding.
- Ignoring dependencies and the build pipeline as part of the attack surface.
- Logging passwords, tokens or personal data, or logging everything and watching nothing.
- Designs that only work if users never make mistakes.
- Accepting risk implicitly, with no owner and no record.
- Trusting text an LLM read as if it came from the user.

## Sources

- Adam Shostack, *Threat Modeling: Designing for Security*
- Ross Anderson, *Security Engineering: A Guide to Building Dependable Distributed Systems* (3rd edition)
- OWASP Foundation, *OWASP Top 10* (2025 edition)
- OWASP Foundation, *Application Security Verification Standard* (ASVS 5.0)
- Jerome Saltzer & Michael Schroeder, *The Protection of Information in Computer Systems* (1975)
- OWASP Foundation, *OWASP Cheat Sheet Series*
- MITRE, *CWE Top 25 Most Dangerous Software Weaknesses*
- OWASP Foundation, *OWASP Top 10 for LLM Applications*
