# CRS Roles & Responsibilities

> **Status: draft v0.3.** This document exists to make the work already being
> done for CRS visible, so it can be distributed, sustained, and handed off
> — not to create new bureaucracy. If a role below has no realistic path to
> a second person covering it, that's useful information too: it tells the
> team what's a single point of failure and what might need to be scoped
> down or dropped rather than silently carried by one person indefinitely.

## Why this exists

A lot of CRS's day-to-day operation currently runs through a small number of
people doing many things at once, mostly informally. That works until it
doesn't — vacations, burnout, or someone's employer changing priorities
shouldn't be able to silently stall triage, releases, or security response.
Writing the roles down lets:

- new and existing contributors see where help is actually needed and step
  into a specific, bounded role rather than "helping out" in the abstract
- the team have an explicit conversation about which roles are worth
  keeping as-is, which need more hands, and which aren't earning their
  maintenance cost
- role transitions happen on paper, not through tribal knowledge

## How to volunteer

Open an issue, ask in the #coreruleset Slack channel, or raise it at a
monthly community meeting. Roles can be shared by more than one
person, and most are not full-time — the "time commitment" column is a
rough, honest estimate, not a requirement.

## Roles

### Rules & attack research

| Role | Responsibilities | Current | Time |
|---|---|---|---|
| **Rule maintainer / FP triage** | Reproduce reported false positives and bypasses against the real ModSecurity/Coraza test stack (not just regex-reading), diagnose root cause, write and verify fixes, keep the regression suite and quantitative FP corpus results honest. | Felipe Zipitria (primary), shared informally with `core-developers` | Several hours/week, bursty around releases |
| **Threat & new attacks research** | Track emerging attack techniques, CVEs, and bypass write-ups (bug bounty reports, security research, WAF-evasion disclosures) relevant to the attack classes CRS covers; curate payload and evasion-technique collections; assess whether existing rules already catch them; turn confirmed gaps into candidate detections for rule maintainers to implement and test. Proactive/forward-looking, distinct from reactive FP triage on existing rules. | Ervin Hegedüs | A few hours/week, self-paced |
| **Plugin ecosystem maintainer** | Review new plugin submissions against `template-plugin`, allocate rule-ID ranges in `plugin-registry`, keep the registry listing accurate. | TBD — offered to Esad Cetiner and Jozef Sudolský (azurit); maps to `plugin-admins` team | Low, event-driven |

### Security

| Role | Responsibilities | Current | Time |
|---|---|---|---|
| **Security response coordinator** | Triage reports arriving via security@coreruleset.org and GitHub private vulnerability reporting, tracked in the internal security tracker; coordinate reproduction and fixes on the private fork across both engines (ModSecurity and Coraza) and the official plugins; coordinate with reporters, the engine projects and downstream distributors; draft advisories (GHSA), request CVEs and credit finders as described in `SECURITY.md`; decide disclosure timing, backport security fixes to LTS. | Felipe Zipitria, Franziska Bühler | Reactive, unpredictable — can be intense for days at a time |

### Quality, tooling & testing

| Role | Responsibilities | Current | Time |
|---|---|---|---|
| **Quality & tooling** | Maintain `crs-toolchain` (regex-assembly compiler), `go-ftw` (test runner) and its `albedo` test backend, and the SecRule parsers this tooling depends on (`secrules_parsing`, the seclang ANTLR grammar, `msc_pyparser`). Maintain `crs-linter` (`rules-check`, built on `msc_pyparser`) and the `go-ftw`-tests-schema, own the CI gates every PR runs through. | Felipe Zipitria (primary); Matteo Pace (Go tooling); Ervin Hegedüs (parsers) | A few hours/week; spikes when tooling breaks |
| **Rule performance & DoS testing** | Profile regex/rule performance regressions, test for catastrophic backtracking (ReDoS) on new and changed rules, own the methodology and tooling for both. | Ervin Hegedüs | Event-driven, spikes around suspect PRs |

### Release

| Role | Responsibilities | Current | Time |
|---|---|---|---|
| **Release manager** | Cut stable and LTS releases, own the backport policy and cherry-pick triage onto `lts/*` branches, maintain `CHANGES.md`, GPG-sign releases. | Felipe Zipitria (primary), Max Leske (secondary) | Concentrated around each release cadence |

### Community & events

| Role | Responsibilities | Current | Time |
|---|---|---|---|
| **Community & issue triage** | First responder for incoming issues across GitHub (respond within 24h), the CRS Google Group, the ModSecurity mailing list, the #coreruleset Slack channel, Stack Overflow/Stack Exchange/Server Fault, and X/Twitter support questions; verify legitimacy, reproduce in the sandbox, escalate real bugs or schedule for discussion. Existing weekly-rotation program, compensated $200 USD/week via OWASP HQ (payments handled by Andrew Howe) — see the [Dev on Duty wiki page](https://github.com/coreruleset/coreruleset/wiki/Dev-on-Duty) for the schedule. | Developer on duty (rotating weekly; recent rotation includes azurit, airween, franbuehler, Xhoenix, Felipe Zipitria) | ~Weekly shift |
| **PR review** | Technical review of incoming PRs against `CONTRIBUTING.md` — architecture, regex correctness/ReDoS, test coverage, FP risk. | `core-developers` team | Ongoing |
| **Meeting coordinator** | Set the agenda for recurring monthly community/dev meetings, solicit topics from open issues, publish and archive notes. | Max Leske (primary), Felipe Zipitria (secondary) | ~1 hour/meeting plus prep |
| **Developer engagement** | Attract and onboard new contributors, help match volunteers to open roles/issues (including the gaps in this document), keep first-contribution friction low. | TBD | Ongoing, low-effort |
| **Developer retreat** | Yearly role, can be split between people. Owns the retreat budget and overall project/activity planning (what gets worked on, knowledge-transfer sessions); sources lodging and food, coordinates on-location team activities. | Determined by discussion every year | Concentrated around the yearly retreat |
| **Community & partner relationships** | Maintain relationships with sponsors, upstream engine teams (ModSecurity/libmodsecurity, Coraza), other OWASP projects, and OWASP HQ. | TBD | Low, event-driven |

### Infrastructure

| Role | Responsibilities | Current | Time |
|---|---|---|---|
| **Repository, CI & container infrastructure** | GitHub repo settings, branch protection, secrets, GitHub Actions workflows, Renovate-driven dependency updates, and container image builds/publishing for `modsecurity-crs-docker` (Apache, nginx, OpenResty variants) and `coraza-crs-docker`. | Felipe Zipitria | Low, event-driven |
| **Sandbox maintainer** | Keep sandbox.coreruleset.org running and current with `main` — AWS infrastructure, the OpenResty front end, the docker-compose stack behind it, and the sandbox's test "challenges". Handle abuse/infra issues. | Felipe Zipitria (primary), Matteo Pace (secondary) | Low, mostly passive with occasional incidents |

### Documentation & public presence

| Role | Responsibilities | Current | Time |
|---|---|---|---|
| **Website** | Maintain coreruleset.org site content. | Felipe Zipitria | Low, event-driven |
| **Documentation** | Maintain the docs site (coreruleset.org/docs) content and structure. | Shared | Low, event-driven |
| **OWASP project page** | OWASP migrated project pages to a CMS, so this is mostly self-service, but occasional manual changes are still needed on the official OWASP project page (owasp.org/www-project-modsecurity-core-rule-set), distinct from coreruleset.org. | TBD | Low, event-driven |
| **Public relations** | Blog posts and official social media presence (X/Twitter, LinkedIn, etc.) — external-facing announcements and promotion, distinct from Dev on Duty's support monitoring of the same channels. | TBD | Low, event-driven |

## Notes on this draft

The role assignments above were discussed at the 2026 developer retreat.
The remaining `TBD` rows are roles nobody has taken on yet; several may
already be done informally by someone today (sponsor relations and social
media don't run themselves), so please correct rather
than assume vacancy.

Two things stand out from filling this in:

- **Concentration risk.** Security response, release management, quality &
  tooling, and the sandbox now have a second person. Rule maintainer/FP
  triage, website, and repo/CI/container infrastructure still sit with one
  person (Felipe Zipitria), and threat research and rule performance & DoS
  testing with one person (Ervin Hegedüs); these are the remaining single
  points of failure.
- **Community & issue triage is already a mature, running program** — the
  "Dev on Duty" weekly rotation, compensated by OWASP HQ, with a published
  schedule and several regular rotating participants. This table should
  defer to that wiki page as the source of truth rather than duplicate its
  schedule here.

The roles and assignments are to be reviewed again through comments on the
pull request that introduces this document, and revisited periodically
rather than left to rot like most governance docs do.
