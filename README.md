# Ishmael McCalla

**AI solutions and implementation engineer.** I build LLM workflows, agents and integrations, and ship them to production.

Design and development work since 2019, alongside customer experience and operations roles. For the last two years, full time on [CoverTurn](https://coverturn.com), the design and engineering studio I founded. UK based, working remotely.

**Open to** Forward Deployed Engineer, Deployment Strategist, Solutions Architect, Applied AI and Implementation roles.

---

### Selected work

**[Check the Lease](https://checkthelease.com)** — an AI tool that reads US residential tenancy agreements and returns a plain-English summary with the clauses worth a closer look. Retrieval runs over a 50-state legal database so every flag cites the law it came from. React and TypeScript on the front, a Hono API running on Cloudflare Workers, PDF parsing and an LLM analysis layer. Designed and built end to end. → [source](https://github.com/coverturn/check-the-lease)

**Autonomous voice agent** — a realtime outbound calling agent wired to calendar booking and a webhook pipeline on Cloudflare Workers, extracting seven structured fields from every call. **582 live calls, 374 answered, eight versions shipped.** Median latency around 1,440ms at about $0.12 per call, instrumented before launch rather than after.

The telemetry disproved my own hypothesis. I was certain latency was causing the drop-off. It was not: slower calls actually held longer conversations, and the drops clustered hard in the first fifteen seconds. That pointed at the segment rather than the script, so I shut it down on the evidence instead of tuning it for another month. The whole experiment cost about $90.

**Lead system behind it** — 53,000 businesses pulled from three state licensing databases, cleaned, deduplicated, scored 0 to 15 on fit, and fed to the agent through APIs and webhooks.

**Client web work** — brand systems and production websites for small businesses through CoverTurn.

---

### What I work with

TypeScript · React · Node · Hono · Cloudflare Workers · D1 · Anthropic and OpenAI APIs · Claude Code and Cursor · prompt engineering · agent evaluation · webhooks and third-party integrations

---

[ishmaelmccalla.com](https://ishmaelmccalla.com) · [LinkedIn](https://www.linkedin.com/in/ishmael-mccalla) · ishmael.mccalla@gmail.com
