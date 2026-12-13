### Alex Olgubile — platform & infrastructure engineering

I build and operate the systems other teams depend on: observability, distributed
services, developer tooling, and the cost control that keeps them running.

---

## Things I've built

**Developer & AI tooling**

- **[long](https://github.com/PanikParty/longit)** — a natural-language interface to git. Describe
  the change you want; every command is shown, and anything that mutates the repo waits for
  approval. Runs against any OpenAI-compatible server or a local GGUF model, so it works with
  no cloud dependency at all.
- **[unified-state-model-panel](https://github.com/PanikParty/unified-state-model-panel)** —
  panel-data infrastructure where pre-registration is enforced in CI: a dated constant cannot be
  edited after the fact, only appended. The git history is the audit trail.

**Observability & incident response**

- **[homelab-watch](https://github.com/PanikParty/homelab-watch)** — incident-aware health
  monitoring across the fleet. Emits events on first detection, severity change and verified
  recovery; suppresses dependent-service alarms when a host is down instead of claiming those
  services recovered; performs only explicitly allowlisted recovery.
- **[homelab-index](https://github.com/PanikParty/homelab-index)** — indexes 38 services across
  six hosts, probing every endpoint in parallel and classifying each `up`, `auth` or `down`.

**Distributed systems at the edge**

- **[ble-presence](https://github.com/PanikParty/ble-presence)** — multi-host BLE sensor network:
  distributed collectors, a central ingest API, a live dashboard and a spatial view. Per-node
  capture rates are measured rather than assumed, and it is built to extend to cheap ESP32 nodes.

**Measurement**

- **[sensorcast](https://github.com/PanikParty/sensorcast)** — a reproducible zero-shot forecasting
  benchmark on ~7 weeks of real household sensor data. It answers a vendor claim with MASE numbers
  on a CPU, at our scale, instead of a leaderboard screenshot.
- **[risk-hygiene-toolkit](https://github.com/PanikParty/risk-hygiene-toolkit)** — position sizing,
  exposure clustering and volatility-scaled stops computed from live prices.
- **[shed-energy-design](https://github.com/PanikParty/shed-energy-design)** — physics-first power
  sizing for a load-limited outbuilding, settled before any tariff economics.

---

## How I work

- **Measure, then claim.** Every figure in these repos traces to code or to a cited source.
- **The safe path should be the default path.** Tooling that can break something should need a
  human to say yes first.
- **Cost is a design constraint, not an afterthought.** Local inference where it is cheaper,
  cloud where it is not — and know which is which before the invoice arrives.

San Diego, California
