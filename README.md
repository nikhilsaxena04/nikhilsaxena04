<div align="center">
  <h1>👋 Hey, I'm Nikhil!</h1>
  <h3>Full-Stack AI Engineer</h3>
  <p><b>🎓 2027 Graduate · Actively seeking Software Engineering roles</b></p>
</div>

<p align="center">
  <a href="https://go.dev/"><img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" /></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" /></a>
  <a href="https://langfuse.com/"><img src="https://img.shields.io/badge/LangFuse-4F46E5?style=for-the-badge&logoColor=white" alt="LangFuse" /></a>
  <a href="https://supabase.com/"><img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" /></a>
  <a href="https://nodejs.org/"><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" /></a>
  <a href="https://nextjs.org/"><img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" /></a>
  <a href="https://www.postgresql.org/"><img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="Postgres" /></a>
  <a href="https://redis.io/"><img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" /></a>
  <a href="https://aws.amazon.com/"><img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS" /></a>
  <a href="https://prometheus.io/"><img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" /></a>
  <a href="https://grafana.com/"><img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" /></a>
  <a href="https://grpc.io/"><img src="https://img.shields.io/badge/gRPC-244c5a?style=for-the-badge&logo=google&logoColor=white" alt="gRPC" /></a>
</p>

---

<div align="center">
🌍 Open Source Contributions
</div>
 
<h3 align="center"><a href="https://github.com/Graphify-Labs/graphify">Graphify</a> (156K+ ⭐, 8M+ Downloads PyPi, YC S26)</h3>
<p align="center"><i>Python, tree-sitter, ASTs</i></p>

- **[PR #3461](https://github.com/Graphify-Labs/graphify/pull/3461):** Fixed [issue #3409](https://github.com/Graphify-Labs/graphify/issues/3409) where PHP route handlers were missing from the graph, so queries couldn't trace endpoints into services. Named each handler by its route (e.g., `GET /api/v1/users/{id}`) by composing prefixes from nested `group()` calls. Shipped in v0.9.67.
- **Extractor Refinements:** Made closure IDs stable across unrelated edits (per-scope numbering instead of line-based names) and refined the extractor over 8 commits, resolving false-positive route detections like `$cache->get()`.
- **[PR #3848](https://github.com/Graphify-Labs/graphify/pull/3848):** Fixed Kotlin extraction that emitted zero graph edges for annotations like `@Inject` and `@Entity`, and skipped constructor property fields. Added a helper that walks the modifier tree for every annotation shape. Added 9 regression tests, plus a negative test proving a plain constructor parameter without `val`/`var` does not become a field. Shipped in v0.9.69.
- **[PR #3843](https://github.com/Graphify-Labs/graphify/pull/3843):** Fixed Python absolute imports going dangling when only a nested package directory was scanned. `_infer_scan_root_namespace()` walks up `__init__.py` files to rebuild the real namespace, then re-resolves imports against the scan root. Also hardened a thread-safe cache lookup and an exact-match fallback. 6 regression tests, +171/-1 lines. Shipped in v0.9.70.
- **[PR #3845](https://github.com/Graphify-Labs/graphify/pull/3845):** Rewrote the contributor infrastructure: `CONTRIBUTING.md` with real engineering invariants (determinism guarantees, zero-node guard, shrink guard), strict issue templates to cut maintainer triage time, and Code of Conduct upgraded to Contributor Covenant v2.1.

<h3 align="center"><a href="https://github.com/bluewave-labs/Checkmate">Checkmate</a> (11K+ ⭐)</h3>
<p align="center"><i>React, gRPC, REST, MongoDB, Zod</i></p>

- **[PR #3975](https://github.com/bluewave-labs/Checkmate/pull/3975):** Built click-through 90-day incident history for public status pages. Implemented a lazy REST API with Zod validation and public-data sanitization, a React/MUI modal with i18n/timezone support, MongoDB compound indexing, and regression tests.
- **[PR #3974](https://github.com/bluewave-labs/Checkmate/pull/3974):** Fixed gRPC monitors stuck in an initializing state due to `health.proto` resolution failures, correcting runtime path handling and updating the CI/CD build pipeline to package the protobuf into `dist/`.

---

<div align="center">
🚀 Featured Projects
</div>

<h3 align="center"><a href="https://github.com/nikhilsaxena04/OmniRoute-Multi-Provider-LLM-Gateway">🔀 OmniRoute: Multi-Provider LLM Gateway</a></h3>
<p align="center"><i>Single-binary AI gateway in Go — born from the Sep 3 Azure outage that killed ChatGPT, Claude & Grok at once</i></p>

- **Resilience:** Custom sliding-window circuit breaker reroutes in-flight traffic across OpenAI, Claude, Gemini & Groq before callers see an error
- **Cost Engine:** Drop-in OpenAI-compatible `base_url` with a two-tier L1/L2 semantic vector cache (<3ms, zero token cost) and dynamic fastest/cheapest model routing via hot-reloadable YAML
- **ROI Proof:** Embedded live Switchboard UI, concurrent multi-model racing, and a Python eval engine proving real cost, p95 latency & quality improvements
- **Observability:** Dual-layer debugging — **Prometheus** for fleet-wide latency & USD saved, plus **LangFuse** and **Supabase** to trace and debug individual prompts

<table>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/nikhilsaxena04/notification-service">📬 Distributed Notification Broker</a></h3>
      <p align="center"><i>High-throughput, event-driven async queueing system</i></p>
      <ul>
        <li><b>Performance:</b> Benchmarked at <b>9,200+ req/s</b> — 552k requests in 60s, P95 latency under 30ms</li>
        <li><b>Architecture:</b> 3-tier microservice decoupled by a Redis queue</li>
        <li><b>Resilience:</b> Zero silent job loss via atomic <code>BLMOVE</code> & DLQ archival to S3</li>
        <li><b>Observability:</b> Distributed tracing with OpenTelemetry & Jaeger</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/nikhilsaxena04/meta_clash">⚔️ Meta Clash: Multiplayer Card Game</a></h3>
      <p align="center"><i>Real-time, persistent WebSocket game engine</i></p>
      <ul>
        <li><b>Real-Time:</b> Concurrent WebSocket connections with <code>sync.RWMutex</code></li>
        <li><b>Safety:</b> Strict Finite State Machine (FSM) to prevent illegal moves</li>
        <li><b>AI Pipeline:</b> Gemini LLM for card generation with deterministic fallback</li>
        <li><b>Full Stack:</b> Next.js + Go/PostgreSQL on Vercel & Railway</li>
      </ul>
    </td>
  </tr>
</table>

---

<div align="center">
📫 Let's Connect!
</div>

<p align="center">
  <a href="https://linkedin.com/in/nikhil-saxena-codes"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/nikhilsaxena04"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:myemailnikhilsaxena@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://drive.google.com/file/d/1akB4AjTEFXGT8M4DRur5zylDSEl7ShI1/view?pli=1"><img src="https://img.shields.io/badge/Resume-4CAF50?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume" /></a>
  <a href="https://vimeo.com/showcase/12392051"><img src="https://img.shields.io/badge/Video_Portfolio-1AB7EA?style=for-the-badge&logo=vimeo&logoColor=white" alt="Video Portfolio" /></a>
</p>
