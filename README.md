# Hi, I'm vnmchuo 👋

Backend engineer with a focus on distributed systems and developer tooling.
I build things that are meant to run at scale — reliably.

---

## 🛠️ What I Work With

**Primary:** Go (Golang) · PostgreSQL · Redis · gRPC  
**Infrastructure:** Docker · Podman · OpenTelemetry · Prometheus  
**Also use:** Java · Kotlin · TypeScript

---

## 🌟 Featured Work

### 🛰️ [gocron-dist](https://github.com/vnmchuo/gocron-dist)
Distributed job scheduler in Go — built from scratch.  
Gossip protocol (Memberlist) for node discovery, consistent hashing for job distribution, PebbleDB for persistence. Handles node failure with automatic job re-assignment.  
`Go` `Distributed Systems` `gRPC` `OpenTelemetry`

### 🛡️ [ratelimiter](https://github.com/vnmchuo/ratelimiter)
Production-grade distributed rate limiting library for Go.  
Sliding window algorithm via Redis + Lua scripting for atomicity. Supports `Allow` and `AllowN` for token-based limiting. Framework agnostic with Gin middleware included.  
`Go` `Redis` `Lua` `Open Source`

### 🔀 llm-gateway *(in progress)*
LLM API gateway in Go — single entry point for OpenAI, Gemini, and Claude.  
Per-tenant rate limiting, circuit breaker with cost-based routing, streaming (SSE), usage tracking, and distributed async job queue powered by gocron-dist.  
`Go` `AI Infrastructure` `Chi` `PostgreSQL` `OpenTelemetry`

---

## 📈 Currently

- Building **llm-gateway** — an open-source LLM gateway in Go that composes
  my own libraries (rate limiter + distributed scheduler) into a production-ready system
- Deepening expertise in **distributed systems patterns**: circuit breakers,
  consistent hashing, event-driven architecture
- Learning how to integrate **AI capabilities into backend infrastructure**
  without sacrificing reliability or observability

---

## 🧠 How I Think About Engineering

I care about the *why* behind technical decisions — not just making things work,
but understanding the trade-offs and being honest about limitations.
Every project I build has an ADR (Architecture Decision Record) and a
"Known Limitations" section, because I think that's what separates
production-grade engineering from demo code.

---

## 📫 Let's Connect

[LinkedIn](https://linkedin.com/in/your-profile](https://www.linkedin.com/in/virgilius-nana-manek)) · [Email](mailto:virgiliusnanamanek@yahoo.com)

*"Ship it. Instrument it. Understand it."*
