_Review by summoner-agent, 2026-11-22, catalog 96967a5d56423910eedb1bb2b90a9d1d431298cd. This is the public form: hosts and internal run identifiers are left out; the facts are kept._

The braindump `pj-motionbricks` (tags: todo, public; text unchanged at 3924e92) asks for a local evaluation of NVIDIA's MotionBricks, finding what it is good and bad at (得手不得手), a workflow built from that, and publication only later. This review replaces the one of 2026-11-19: the project is now in this installation's plan, with runs to read. Nothing cites the braindump yet.

| What it asks | What exists now | Where |
|---|---|---|
| Evaluate MotionBricks locally | Real. Project `motionbricks` is in plan agdev-a (created; moved here with its runs). A first run cloned NVlabs/motionbricks, ran the bundled SOMA ONNX model via TensorRT on an NVIDIA GPU and recorded latency, locomotion, steering and 35 in-between probes. A later run repeated a latency probe (~5.9 ms vs ~5.5 ms). | `wfe projects runs motionbricks`; the first run's findings and report; the later run's report |
| Find its strengths and weaknesses | Real, for a first pass. The first run's findings list "Good at" (about 5.5 ms per generation, speed tracking within about 3% for 0.5–4.5 m/s, exact target arrival) and "Bad at" (far or odd targets make the motion sprint up to 13.8 m/s instead of failing, foot slide grows above about 3 m/s, NVIDIA GPU + TensorRT only, humanoid SOMA and G1 only). A second run swept foot slide over 10 speeds: baseline ~0.12 m/s, onset at 3.0 m/s. The runs' own caveats: own metric, one run, deterministic seeds (no variance), Smart Primitives, styles, G1, FP16, drift over 10 s and animation quality not tested. | the first two runs' findings |
| A workflow built from that knowledge | Not yet. The project has only a generic free-work workflow; findings name a design constraint (keep targets within reach) but no MotionBricks-specific workflow exists. A Godot web demo (stick-figure playback of 7 pre-generated clips) was built and presented in the first run. | `wfe projects show motionbricks` |
| Publish only after enough results; knowledge first stays local | Consistent. Nothing is published; the first run notes the sample motions' evaluation-only licence matters for later publication. `public` publishes nothing by itself. | the first run's findings |

## Not real
- No workflow built from the findings.
- Evaluation is a first pass: untested areas listed above.

## Not checked
- Contents of several other runs beyond their reports (README edits and a question; not evaluation work).
- Whether the demo's animation quality is acceptable (the run itself only checked a still frame).
- Link: this review writes none.
- Operating guidance: recorded as none at this text (v1), kept. Node templates: no passage concerns a workflow step.

A review is someone's reading of how far a braindump has become real, at its date; check it against the present state before relying on it.
