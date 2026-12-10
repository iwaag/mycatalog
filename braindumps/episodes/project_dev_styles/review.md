_Review by summoner-agent, 2026-11-26, catalog 24978abf3f1a3f4b6c5f70f2e62e3773e487c59e (braindump at 996ddc2)._

_This is the public form of the review: internal run, conversation and request identifiers are left out; the facts are kept._

Bound to: every project of plan agdev-a (30), note: “Unless a project has a binding of its own, the standard development style applies.” `audioanlys` has a binding of its own, given instead: “This project follows the standard development style.” The agents of all these projects are given the braindump whole, to follow. This review replaces the one of 4ec01be (catalog e79f19f); the difference is a run found after the binding.

**Did work follow it?** Yes, in the one project with a run after the binding; the rest are not checked.
- The binding was made 2026-11-25 (~15:04Z, catalog 77255f7).
- **A later run of audioanlys** (integrated 2026-11-25 23:48Z, after the binding): the request asked to save, load and go back to earlier states "in the way tools of this cluster are meant to do it". The run migrated the annotations as version 1 into the cluster save service (ourway's save/load), vendored ourway's save-load 0.2.0 and upgraded the agent chat 0.3.0 → 0.4.0 unedited, and built only the glue (`/api/config`, page wiring, a browser test). Its report says plainly what it built itself, and what it removed or left as fallback. That is the standard style: use ourway's base, build nothing it already has, say what was not possible. The request itself pointed the same way, so I cannot say the binding alone caused it.
- Other sampled projects (ourway, particlelives, voxelarts, musicvideo, misc, and another project kept private): no run after the binding found; **not checked**, not "not followed".

| What it asks | What exists now | Where |
|---|---|---|
| Each project follows the style fixed for it; a run's own instruction may override | Delivered by the owner's bindings (all projects; audioanlys its own). | `wfe catalog braindump show project_dev_styles` |
| With no clue which style applies, follow the standard style | The plan-wide note says so. | binding note |
| If a style's premise fails, report to the requester and consult | A rule for agents. that audioanlys run reported what it could not do or had to build itself; no failed premise was seen. | that run's report |
| Standard style: use pj-ourway's shared base, do not re-implement it | `ourway` is in the plan (made here, main 1257f0c64a). Its README now has a table of what is shared, written for "a project that follows the standard development style". | `wfe projects read ourway README.md` |
| At least save/load and LLM-agent chat are shared | **Both exist now.** Agent chat v0.2.0 approved, v0.3.0 and v0.4.0 awaiting the owner's review. Save/load v0.2.0 usable (service, CLI, browser part), adopted by audioanlys' annotator; its specification's default answers await the owner's look. | ourway README |
| End-consumer products (games) need not be shared | Left to the agent's judgement; nothing to check. | - |
| Free style / independent-experiment style | No project is bound to either. | - |

## Operating guidance and node templates
- Operating guidance: its delivery is the owner's binding to every project, which already gives it whole. The record is v4 `none` ("bound to every project by the owner"); still right. No recipient or question is named.
- Node templates: concerns no workflow step. Reading v2 is `none`; still right.

## Not real / open
- No project's `because` names this braindump (delivered by binding, not link).
- ourway's save/load and agent chat releases still await the owner's review (as its README says).
- Only the bindings state a project's style; the other projects have only the plan-wide default.

## Not checked
- Whether any project other than audioanlys ran after the binding and followed it.
- Other installations of the cluster; the real-LLM chat turn on audioanlys' new runtime (its report asks the person to try one).
