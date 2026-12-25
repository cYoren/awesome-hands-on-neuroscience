# AGENTS.md

Docs index and write rules for this repo. The README is the public entry
point; this file is the owner index agents check before editing docs.

## Docs index

| Doc | Status | Owns |
|---|---|---|
| `README.md` | current | The curated resource list and the notebook catalogue. Notebook count and difficulty notes live here and move in the same PR as any notebook add or remove. |
| `ATTRIBUTION.md` | current | Credits, citations and licenses for external tools, datasets and atlases. A new external dependency needs a row here in the same PR. |
| `CONTRIBUTING.md` | current | Contribution process and notebook conventions. |
| `LICENSE` | current | License terms. Other docs link here, never restate terms. |
| `notebooks/*.ipynb` | content, exempt | Tutorial content, not docs. No status headers inside notebooks; the README catalogue row is their index entry. |
| `requirements.txt` | current | Canonical Python dependency list. |
| `environment.yml` | mirror | Conda mirror of `requirements.txt`. Any dependency change updates both files in the same PR. |
| `scripts/setup_data.sh` | code | Data setup behaviour. Docs describe it, code owns it. |

## Docs write rules

- Precedence: code and live systems first, then the current runbook or
  specification, then decisions, then plans, audits, handoffs and status
  reports. A doc with no status header, date or index entry is unverified:
  check it against code or the live system before citing it.
- One canonical owner per fact. Other copies are pointers, never restated
  values. Never copy a count, version, price or date into a second doc; link
  to its owner instead.
- A new doc needs, in the same PR: an index entry above, a status header
  (current, superseded, archived or historical, plus last verified, owner,
  and a supersedes or expiry line), and a named canonical owner.
- Snapshot types (audit, plan, handoff, status report) are born historical:
  date them, and archive them under `docs/archive/` with a banner and a
  pointer stub at the old path when they stop being current. Never delete
  the only copy of anything.
- Entry points (README, AGENTS.md, indexes) point at the index and the
  current-state doc, never at a dated snapshot or month plan.
- Generated files are stamped with their generator and never hand-edited;
  fix the generator and regenerate. Runtime and agent-loaded prompts are
  not docs and get no status headers.
- Fix or flag a wrong doc in the PR that found it. No new top-level doc
  when an existing canonical doc owns the topic. No secrets or credential
  values in docs, only credential names.

- External resource facts (links, licenses, dataset terms) are owned by
  their upstream projects. README and ATTRIBUTION rows are pointers with a
  last-verified date in the header, not copies of upstream truth.
