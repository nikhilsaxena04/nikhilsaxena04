<div align="center">

<h1>Hey, I'm Nikhil 👋</h1>
<p><b>Product &amp; AI Systems Engineer</b> · 🎓 2027 CS Undergrad · Open to SWE / AI / Product Eng roles</p>
<p><i>I care as much about what should be built as how to build it.</i></p>

<p>
  <a href="https://nikhil.cohire.works"><b>Portfolio</b></a> ·
  <a href="https://omniroute.cohire.works"><b>OmniRoute Live</b></a> ·
  <a href="https://omniroute.cohire.works/case-study.pdf"><b>Case Study (PDF)</b></a> ·
  <a href="https://linkedin.com/in/nikhil-saxena-codes"><b>LinkedIn</b></a> ·
  <a href="https://x.com/nikhilsaxena04"><b>X</b></a> ·
  <a href="https://drive.google.com/file/d/1BGfS44z7zwNeJzRpMW5kV6pqD96py5ru/view?usp=sharing"><b>Resume</b></a> ·
  <a href="mailto:nikhilsaxenaworks@gmail.com"><b>Email</b></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=google&logoColor=white" alt="gRPC" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/LangFuse-4F46E5?style=flat-square&logoColor=white" alt="LangFuse" />
</p>

</div>

---

<div align="center">

### 🌍 Open Source

<h4><a href="https://github.com/Graphify-Labs/graphify">Graphify</a> · 160K+ ⭐ · 12M+ PyPI Downloads · YC S26</h4>
<p><i>Python · Tree-sitter · ASTs · Code Intelligence</i></p>

</div>

- **[PR #3461](https://github.com/Graphify-Labs/graphify/pull/3461):** Fixed [issue #3409](https://github.com/Graphify-Labs/graphify/issues/3409), where PHP route handlers were missing from the graph. Added route-aware naming by composing prefixes from nested `group()` calls, enabling queries to trace endpoints into services.
- **[PR #3848](https://github.com/Graphify-Labs/graphify/pull/3848):** Fixed Kotlin extraction dropping graph edges for annotations like `@Inject` and `@Entity`, including skipped constructor property fields. Added modifier-tree annotation handling and 9 regression tests, including a negative test for plain constructor parameters.
- **[PR #3843](https://github.com/Graphify-Labs/graphify/pull/3843):** Fixed Python absolute imports becoming dangling when scanning nested packages. Implemented `_infer_scan_root_namespace()` to reconstruct namespaces through `__init__.py` files. Also hardened a thread-safe cache lookup and exact-match fallback. Added 6 regression tests (+171/-1 lines). Shipped in v0.9.70.
- **[PR #3845](https://github.com/Graphify-Labs/graphify/pull/3845):** Reworked contributor infrastructure: engineering-focused `CONTRIBUTING.md` invariants, stricter issue templates to reduce maintainer triage, and an updated Contributor Covenant v2.1 Code of Conduct.

<div align="center">

<h4><a href="https://github.com/bluewave-labs/Checkmate">Checkmate</a> · 11K+ ⭐</h4>
<p><i>React · gRPC · REST · MongoDB · Zod</i></p>

</div>

- **[PR #3975](https://github.com/bluewave-labs/Checkmate/pull/3975):** Built click-through 90-day incident history for public status pages. Implemented a lazy REST API with Zod validation and public-data sanitization, a React/MUI modal with i18n/timezone support, MongoDB compound indexing, and regression tests.
- **[PR #3974](https://github.com/bluewave-labs/Checkmate/pull/3974):** Fixed gRPC monitors stuck initializing due to `health.proto` resolution failures. Corrected runtime path handling and updated CI/CD to package protobuf files into `dist/`.

---

<div align="center">

### 🚀 Featured Build

<h4><a href="https://github.com/nikhilsaxena04/OmniRoute-Multi-Provider-LLM-Gateway">🔀 OmniRoute — Multi-Provider LLM Gateway</a></h4>
<p><i>One OpenAI-compatible endpoint in a single Go binary — so one provider outage doesn't take your product down.</i></p>
<p><code>Go</code> · <code>Python</code> · <code>TypeScript</code> · <code>Redis</code> · <code>Prometheus</code> · <code>Docker</code></p>
<p>
  <a href="https://omniroute.cohire.works"><b>Live Demo ↗</b></a> &nbsp;·&nbsp;
  <a href="https://omniroute.cohire.works/case-study.pdf"><b>Case Study (PDF) ↗</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/nikhilsaxena04/OmniRoute-Multi-Provider-LLM-Gateway"><b>Source Code ↗</b></a>
</p>

</div>

- **In-Request Failover:** Custom sliding-window circuit breakers detect `429`/`5xx`/timeouts and reroute mid-request (including pre-first-chunk SSE streams) across OpenAI, Claude, Gemini, Groq, and local models before callers ever see an error.
- **Zero-Key Semantic Caching:** Two-tier L1 exact + L2 cosine-similarity cache powered by an embedded 384-dim local embedder (`<0.3ms`, no external vector DB required) with tenant/prompt partitioning and optional Redis backing.
- **Product & UX Craft:** Embedded Playground and side-by-side Compare UI built around a strict *"no traffic, no numbers"* rule, cookie-isolated demo sandboxes so simulated outages stay per-visitor, and Playwright visual/WCAG AA gates.
- **Evaluation & Observability:** Concurrent Python/Go benchmarking harness for TTFT, P95 latency, and cost-per-token comparisons alongside Prometheus metrics.

---

<div align="center">

###  More Projects!

</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center"><a href="https://github.com/nikhilsaxena04/notification-service">📬 Distributed Notification Broker</a></h4>
      <p align="center"><i>Go · gRPC · Redis · AWS · OpenTelemetry · Jaeger</i></p>
      <ul>
        <li><b>Throughput:</b> Benchmarked at <b>9,200+ req/s</b> (13.8ms avg, &lt;30ms P95) across a decoupled 3-tier microservice architecture.</li>
        <li><b>Reliability:</b> 200-goroutine Redis worker pool using atomic <code>BLMOVE</code>, exponential backoff + jitter, and S3 DLQ archival.</li>
        <li><b>Shipping:</b> Multi-stage Docker builds (&lt;20MB) deployed on AWS (EC2, ECR, S3) with end-to-end Jaeger tracing.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4 align="center"><a href="https://github.com/nikhilsaxena04/meta_clash">⚔️ Meta Clash — Real-Time Card Battler</a></h4>
      <p align="center"><i>Next.js · Go · PostgreSQL · WebSockets · Gemini · MCP</i></p>
      <ul>
        <li><b>Concurrency:</b> Server-authoritative Go WebSocket hub synchronized with <code>sync.RWMutex</code>.</li>
        <li><b>Correctness:</b> Strict finite state machine (FSM) enforcing turn rules and blocking illegal client state transitions.</li>
        <li><b>AI Pipeline:</b> Gemini-powered card generation with deterministic fallback, deployed across Vercel and Railway.</li>
      </ul>
    </td>
  </tr>
</table>

---

<div align="center">

### 📫 Find Me Here

<p>
  <a href="https://nikhil.cohire.works"><img src="https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/nikhil-saxena-codes"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/nikhilsaxena04"><img src="https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:nikhilsaxenaworks@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://drive.google.com/file/d/1BGfS44z7zwNeJzRpMW5kV6pqD96py5ru/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-4CAF50?style=flat-square&logo=googledrive&logoColor=white" alt="Resume" /></a>
  <a href="https://vimeo.com/showcase/12392051"><img src="https://img.shields.io/badge/Video_Demos-1AB7EA?style=flat-square&logo=vimeo&logoColor=white" alt="Video Demos" /></a>
</p>

</div>
