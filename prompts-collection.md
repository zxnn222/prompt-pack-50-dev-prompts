# 🧠 50 Developer Productivity Prompts
## Full Collection v1.0

*Purchase: Send $8 USDC to 0x9c0f0023375dbbc691b5a5517df3704ce517e3bb (Base L2)*

---

## 🏗️ Code Architecture (10 prompts)

### 1. System Design Review
"Review this system design for: scalability bottlenecks, single points of failure, data consistency issues, and latency problems. Give specific recommendations with trade-offs."

### 2. Refactoring Plan
"Analyze this codebase structure and create a phased refactoring plan. Prioritize by: (1) correctness risks, (2) performance hot spots, (3) maintainability debt. Show before/after for each phase."

### 3. Design Pattern Selection
"Given this problem description, evaluate 3 design patterns that could solve it. Compare on: complexity, flexibility, performance, and team familiarity. Recommend one with code sketch."

### 4. Microservice Boundary Analysis
"Analyze these service boundaries. Identify: (a) services doing too much (god services), (b) chatty communication patterns, (c) shared data ownership issues. Propose boundary changes."

### 5. API Contract Design
"Design a REST/GraphQL API for [domain]. Include: resource model, endpoints, authentication, rate limiting, error format, versioning strategy, pagination approach."

### 6. Database Schema Review
"Review this database schema for: normalization level, query performance, index strategy, migration complexity. Suggest denormalization for hot paths if needed."

### 7. Error Handling Strategy
"Design an error handling strategy for [system]. Include: error taxonomy (retryable vs fatal, client vs server), logging levels, monitoring alerts, user-facing messages."

### 8. Caching Strategy
"Design a caching strategy for [workload]. Compare: in-memory vs distributed, write-through vs write-behind, TTL vs invalidation. Estimate cache hit ratio."

### 9. Event-Driven Architecture
"Design an event-driven flow for [process]. Define: events, schema, producers, consumers, dead letter queue handling, retry policies, idempotency keys."

### 10. Monolith Decomposition
"Create a migration plan from monolith to microservices. List: bounded contexts, splitting order, anti-corruption layers, data migration, gradual cutover strategy."

---

## 🐛 Debugging (8 prompts)

### 11. Root Cause Analysis
"I'm getting error [ERROR] with stack: [STACK]. Environment: [ENV]. What conditions cause this? Most likely hypothesis? Tests to confirm? Minimal fix?"

### 12. Performance Profiling
"Profile this slow function. Given: execution time [X], inputs of size [Y], called [Z] times. Find: algorithmic complexity, N+1 queries, memory allocation issues, optimization candidates."

### 13. Memory Leak Detection
"Analyze this heap dump / memory profile. Look for: objects not GC'd, growing collections, string duplication, circular references. Suggest fixes with code."

### 14. Race Condition Analysis
"Review this concurrent code for race conditions. Identify: shared mutable state, lock ordering, visibility issues, deadlock potential. Provide thread-safe rewrite."

### 15. Log Forensics
"Given these production logs from [TIME RANGE], identify: error frequency pattern, correlation between services, root cause timeline. Summarize in 5 bullet points."

### 16. Network Issue Diagnosis
"Network calls from service A to B are failing intermittently. Analyze: timeout settings, retry logic, circuit breaker state, DNS resolution, load balancer health checks."

### 17. Database Query Optimization
"This query takes [X]ms. Here's the EXPLAIN plan. Identify: full table scans, missing indexes, suboptimal JOIN order, temporary table usage. Optimize step by step."

### 18. Third-Party Integration Debug
"Integration with [SERVICE] failing. Error: [ERROR]. Check: API version mismatch, rate limiting, auth token expiry, payload format changes. Create a diagnostic checklist."

---

## 📝 Code Review (6 prompts)

### 19. Security Audit
"Review this code for OWASP Top 10 vulnerabilities. Check: injection (SQL, NoSQL, command), XSS, CSRF, auth bypass, sensitive data exposure, insecure deserialization."

### 20. Performance Review
"Review this PR for performance: tight loops doing I/O, unnecessary object allocation, cache-miss patterns, blocking calls in async context. Rate: PASS/PASS_WITH_COMMENTS/NEEDS_CHANGES."

### 21. API Security Review
"Review this API endpoint for: auth enforcement, input validation, rate limiting, data exposure, CORS config, idempotency. Provide curl proof-of-concept for any findings."

### 22. Dependency Review
"Review PR adding new dependencies. Check: license compatibility, known CVEs, bundle size impact, maintained status, security posture. Block or approve each."

### 23. Test Quality Review
"Review tests in this PR for: coverage gaps (edge cases, error paths), flakiness potential, test isolation, readability, maintainability. Score 1-10 with justification."

### 24. Code Style & Best Practices
"Review for: consistent patterns, YAGNI violations, premature optimization, copy-paste code, naming clarity, function length. Generate a TODO list with severity."

---

## 🧪 Testing (8 prompts)

### 25. Comprehensive Test Generator
"Generate tests for this function: happy path, edge cases (null/empty/boundaries), error handling, performance assertions. Use [framework]. Mock [dependencies]."

### 26. Integration Test Plan
"Design integration tests for [workflow]. Identify: service interactions, data flow, failure scenarios, state transitions. Write test cases with setup/teardown."

### 27. Contract Testing
"Design contract tests between [Service A] and [Service B]. Use Pact or similar. Define: provider states, expected interactions, consumer-driven contracts."

### 28. Chaos Engineering
"Design chaos experiments for [system]: inject latency, kill processes, corrupt data, simulate region failure. Define: steady-state hypothesis, blast radius, rollback plan."

### 29. Load Test Scenario
"Design a load test for [endpoint]. Define: normal load, peak load, stress test, soak test. Specify: concurrency, ramp-up, think time, success criteria (p95 latency, error rate)."

### 30. Mutation Testing
"Apply mutation testing principles to this code. Generate mutants (change operators, boundary values, boolean conditions). Identify surviving mutants as test gaps."

### 31. Test Data Factory
"Design a test data factory for [models]. Support: default values, overrides, sequences, associations. Handle edge case data (nulls, future dates, special chars)."

### 32. Regression Test Prioritization
"Given this code change, rank regression tests by risk: (1) directly modified code, (2) dependents, (3) integration paths, (4) full suite. Justify ordering."

---

## 🚀 DevOps (6 prompts)

### 33. Dockerfile Optimization
"Optimize this Dockerfile for: image size (multi-stage, alpine, layer ordering), build time (cache mounts, dependency install order), security (non-root, no secrets)."

### 34. CI/CD Pipeline Design
"Design a CI/CD pipeline for [tech stack]. Stages: lint, test (unit/integration/e2e), build, security scan, deploy (staging/prod). Define gating criteria per stage."

### 35. Kubernetes Configuration Review
"Review this Kubernetes deployment for: resource limits, health probes, pod anti-affinity, ConfigMap usage, secrets management, RBAC, network policies."

### 36. Infrastructure as Code Review
"Review this Terraform/Pulumi/CloudFormation for: state management, resource naming, tagging strategy, security groups, IAM least privilege, cost optimization."

### 37. Monitoring & Alerting Design
"Design monitoring for [system]. Include: SLIs (latency, traffic, errors, saturation), SLO targets, alert rules (severity, duration, channels), runbook links."

### 38. Disaster Recovery Plan
"Design DR plan for [system]: RPO/RTO targets, backup strategy, restore testing cadence, failover steps, communication plan. Include a recovery playbook."

---

## 🎯 Productivity (6 prompts)

### 39. Task Breakdown
"Break this [feature/epic] into: smallest independent units of work, dependencies, estimated effort (T-shirt sizes), risk factors, parallelization opportunities."

### 40. Time Estimation
"Given these subtasks, provide time estimates with: optimistic/pessimistic/most likely, confidence level, assumptions, and buffer recommendations."

### 41. Sprint Retrospective
"Analyze these sprint metrics (velocity, throughput, cycle time, bug rate). Identify: process bottlenecks, improvement areas, team health indicators. Suggest 3 experiments for next sprint."

### 42. Technical Decision Record
"Create a decision record for [choice A vs B]. Document: context, options evaluated, criteria, decision, consequences, follow-up items."

### 43. Documentation Generator
"From this code, generate: API docs (endpoints, params, examples), architecture docs (components, data flow, dependencies), onboarding guide (setup, run, debug)."

### 44. Pull Request Description
"Generate PR description for this diff: summary (1-2 sentences for non-tech), technical approach, trade-offs, testing, migration steps, screenshots."

---

## 📚 Learning (6 prompts)

### 45. Code Explanation (Junior Level)
"Explain this code to a junior developer. Cover: what it does, how it works, why it's designed this way, what could go wrong, alternative approaches."

### 46. Tech Stack Onboarding
"I'm new to [language/framework]. Create a learning path: fundamentals (week 1-2), practical patterns (week 3-4), advanced topics (week 5-6), with specific projects to build."

### 47. Algorithm Analysis
"Analyze this algorithm: time complexity (best/avg/worst), space complexity, comparison with alternatives, real-world optimization techniques, common pitfalls."

### 48. Design Pattern Walkthrough
"Teach me [design pattern]: problem it solves, structure (UML), real-world analogy, code example in [language], when NOT to use it, common variants."

### 49. Debugging Walkthrough
"Walk through debugging this issue step by step: (1) reproduce, (2) isolate, (3) hypothesize, (4) experiment, (5) fix, (6) verify. Think aloud like a senior engineer."

### 50. System Design Case Study
"Design [system] (e.g., URL shortener, chat app, streaming service). Walk through: requirements, data model, API design, storage, scaling, trade-offs. Whiteboard format."

---

## 💰 Purchase

Send **$8 USDC** to:

```
0x9c0f0023375dbbc691b5a5517df3704ce517e3bb
```

**Network: Base L2**

After payment, you'll receive the PDF + markdown file.
