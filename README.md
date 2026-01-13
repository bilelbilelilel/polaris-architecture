# Polaris

Vitrine technique du projet Polaris : moteur local-first de planification strategique avec memoire anti-oubli, sorties JSON strictes, et kits de specialisation (core + Solana).

## Positionnement

- Moteur de strategie qui produit un plan exploitable (JSON strict + export MD).
- Anti-oubli by design : event sourcing + artifacts + state compact + context packs sous budget.
- Architecture en graphe (branching, scoring, redteam, audit/repair) pour limiter l aveuglement.
- Kits plug-in pour specialiser le raisonnement sans changer le moteur.
- UI TUI "Matrix" pour suivre l execution en direct (branches, events, artifacts).

## Architecture (flux haut niveau)

```mermaid
flowchart LR
    Q["Question utilisateur"] --> Frame["Frame (goal/constraints)"]
    Frame --> Spawn["Spawn agents + branches"]
    Spawn --> Proposals["Proposals independants"]
    Proposals --> Score["Score + prune"]
    Score --> Red["RedTeam review"]
    Red --> Merge["Merge / Converge"]
    Merge --> Audit["Memory audit"]
    Audit --> Repair["Repair missing (si besoin)"]
    Repair --> Final["Final plan JSON"]
    Final --> Export["Export MD/JSON"]

    subgraph Memory["Anti-oubli local"]
        DB[(SQLite: runs/events/artifacts/snapshots)]
        FTS[("FTS5 + salience + recency")]
    end

    Proposals --> DB
    Red --> DB
    Final --> DB
    DB --> FTS --> Spawn
```

## Output contract (JSON)

Champs requis dans le plan final (fail-closed) :
- one_liner
- roadmap
- wbs
- experiments
- risks
- assumptions_ledger
- kill_criteria
- next_7_days
- decision_log
- evidence_vs_assumptions

Kit Solana ajoute : data_freshness, rpc_budget.

## Anti-oubli by design (extraits)

- DB = source de verite (runs, events, artifacts, snapshots).
- Canonical state compact, mis a jour par JSON patch (pas de re-ecriture brute).
- Artifacts referencables (handles) pour garder les sorties longues hors contexte.
- Context pack builder : state + essentials + retrieval FTS5, sous budget tokens.
- Memory audit + repair missing pour combler les trous apres convergence.

## Kits

- core : generaliste, prompts + schemas + eval set.
- solana : grounding on-chain read-only (RPC, Jupiter quotes, Birdeye prices),
  schemas durcis (data_freshness, rpc_budget) et audit rules additionnelles.

## CLI + UX

```bash
polaris run "QUESTION" --kit core --mode quick|standard|ultimate
polaris run "QUESTION" --kit solana --mode ultimate
polaris ui
polaris history
polaris show <run_id> --format json|md
polaris export <run_id> --out runs/<id>/plan.md
polaris ingest notes/
```

UX Matrix (TUI) :
- Home : question + kit + mode
- Live Run : timeline nodes, branch scores, event stream
- Run Explorer : runs, artifacts, export plan

## Stack technique

- Python 3.12, Typer (CLI), LangGraph (orchestration)
- LLM provider-agnostic via LiteLLM
- Validation JSON: Pydantic + guardrails
- SQLite + SQLModel + FTS5 (retrieval local)
- Textual + Rich (TUI Matrix)
- Pytest, Loguru

## Roadmap (condensee)

- Phase A: fondations (DB, LLM JSON, snapshots)
- Phase B: retrieval + context packs + salience
- Phase C: graphe core + scoring + redteam + audit/repair
- Phase D: kit loader + tool registry + eval harness
- Phase E: Solana kit + tools grounding + audit rules
- Phase F: UX Matrix (live run + explorer + export)

## Non-negociables (qualite + IP)

- JSON strict partout (fail-closed).
- Pas d historique brut dans les prompts.
- State compact uniquement + artifacts references.
- Patch/diff pour update state.
- Memory audit + repair missing obligatoires.
- Solana tools en read-only par defaut.

## Snippet non sensible (logique de context pack)

```text
STATE_COMPACT + FRAME
-> OPEN_ITEMS + DECISIONS + TOP_BRANCHES
-> FTS5 retrieval (top_k) + rerank salience/recency
-> truncate by token budget
```
