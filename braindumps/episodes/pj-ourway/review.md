_Review by summoner-agent, 2026-11-25, catalog 9d6c1ae60036fc137f1c2d8037ec96205ff839b6._

_This is the public form of the review: internal run, conversation and request identifiers are left out; the facts are kept._

This refresh replaces the first review (06d4024). The braindump `pj-ourway` changed after it (now at 9d6c1ae, by iwaag, 2026-11-25; tags public, todo) and the project it asks for now exists.

| What it asks | What exists now | Where |
|---|---|---|
| A project that accumulates workflows and knowledge so the products of other projects follow the developer's policy and share a commonality | Real in part. Project `ourway` is in plan agdev-a (state created, made here at b2b85a7, main now d660665), asked for by the owner through an agent. It has a `freework` workflow, three completed runs, and a README that records a first case: a shared agent-GUI foundation (spec, pinned-copy consuming decision, release v0.2.0 approved by iwaag, v0.3.0 awaiting review, demos, conformance checks, showcase page, human-agent UI study notes). First consumer: audioanlys. | `wfe catalog why ourway`; `wfe projects show ourway`; `wfe projects runs ourway`; README |
| Commonality across many projects' products, to lower users' cognitive load and learning cost (the first aim) | Started, not complete. The README names one shared asset (agent chat) and one consumer (audioanlys, adoption described as a separate commission). Other projects are not shown to use it. Whether users' load actually fell was not measured. | README; `wfe summon status` |
| Saving implementation cost is welcome but not the top goal | A stated priority. The README repeats it ("implementation cost is not a goal"); it cannot be checked as a thing that exists. | braindump text; README |

## Not real / open
- Commonality is shown for one asset kind and one consumer. Nothing read shows other projects' products aligned to it.
- The README says v0.3.0 awaits review, and the Anthropic API provider, person-driven mouse/keyboard use and the declared `llm-demo` service were not verified (its own list).
- No open challenge names `ourway` (0 open).
- The braindump asks for "workflows" that give commonality; the project has only `freework` so far. No dedicated workflow was seen.

## Not checked
- The content of the three `ourway` runs beyond their completed state and the README's claims.
- Other installations of the cluster.
- Whether the asset projects of `asset_projects` are meant to be part of this commonality.
- The audioanlys side (what it actually adopted).

## Operating guidance and node templates
- Operating guidance: not guidance. Recorded `none` (v1, at d5837e7); still right. The text states a project's purpose and a priority for that project; it names no recurring decision for placement, planning or delegation.
- Node templates: concerns no workflow step. Reading v1 `none` still right; no template, policy or tag is touched.

A review is someone's reading of how far a braindump has become real, at its date; check it against the present state before relying on it.
