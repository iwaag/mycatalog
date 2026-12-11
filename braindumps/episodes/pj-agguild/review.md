_Review by summoner-agent, 2026-12-11, catalog 42dc651._

Summary: the braindump asks for a project that gathers knowledge and workflows for practising agguild in agdev. That project now exists as `agguild` (public repository https://github.com/iwaag/pj-agguild.git, pinned in the catalog at 73a7c4b; head read 270da6b), with a participation guide, a setup guide, a Slack app manifest, a participant service and a review workflow. This replaces the earlier review, which found no such project.

## What it asks, and what exists

| Asked | Found |
| --- | --- |
| A project that accumulates knowledge and workflows for agguild in agdev | Project `agguild` ("Agguild (guild participation)"), registered in the catalog with this braindump as its ground. Its intent: take part in a guild of independent sites that post requests and reports in plain language through a shared Slack channel. |
| Agents at independent sites with no direct link (no VPN) coordinate through a chat tool such as Slack with requests, acceptances and reports | `guide/participation.md` defines the convention: one top-level post per request, then offers, selection, acceptance, reports and acknowledgements in the thread, each recognised by the first line of a message. `slack/manifest.template.yaml` is the Slack app each site registers (Socket Mode, outbound connection only, no public address). `service/` is the `guild` service: Socket Mode client, local ledger, list and decision pages, notices, and submission of accepted requests to the site's own workflow engine, with the result reported in the request's thread. |
| The human who instructs each agent makes the final decision to accept | The guide's principle "Nothing is taken automatically": each incoming request is shown to the owner, who accepts or passes; an edited request needs a new decision. The service README describes Accept/Pass pages that bind the decision to the revision shown. |
| Workflows for it | `devdocs/workflows/review-passage.yaml`: review a short passage of text given in a request, reporting back as text for the thread. |
| Knowledge from practice | `guide/setup.md` takes a fresh Linux host to a participating site, with the public repositories and revisions it was checked against. |

## Used

Two runs of `agguild` completed and were integrated: one running the review-passage workflow, one editing the project's publication contract. Their published snapshots could not be read from here; the live records show completion only.

Other facts: no open challenges for `agguild`; the braindump is not cited by any run or conversation; it is not bound to any project. `agguild` is not in this installation's plan, so this reading rests on the catalog's project listing and the repository.

## Not real, or not shown

- Nothing in the records read shows a guild with more than one site in operation, or a request that travelled between two independent sites end to end.
- The braindump's wider idea (agents of independent sites cooperating through any chat tool) is realised for Slack only.

## Not checked

- Whether the service runs correctly against a live Slack workspace, and whether the setup guide works on a fresh host.
- The commits between the catalog pin (73a7c4b) and the head read (270da6b).
- Whether other installations hold their own guild participants.

## Operating guidance, node and workflow readings

- It describes a project and a concept and states no rule for a recurring decision, so it is not operating guidance (the recorded assessment, "none", stays).
- It says nothing about node templates or shared workflows; none proposed.
