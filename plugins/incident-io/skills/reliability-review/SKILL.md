---
name: reliability-review
description: >
  Work with the reliability review incident.io posted on a pull request: the ways it
  found the change could fail in production, the rollout signals to watch and their live
  queries, the logging and metrics it says are missing, and the past incidents that
  changes to the same code caused. Use when it is run with a pull request's URL, or when
  someone asks about a reliability review, wants to fix what it found, or wants to watch
  the change roll out.
---

# Reliability review

incident.io reviews pull requests for one question: could this change cause an incident
in production? To answer it, the reviewer reads the code, queries the organisation's live
telemetry, and looks up past incidents that changes to the same files caused. This skill
pulls down everything the review gathered, so the developer's agent can work with their
own system while it works on the code.

Pull the review with `reliability_review_show`, passing the pull request's URL as
`permalink`.

## What the review holds

- **What the change does.** `latest_result.summary`. `latest_result` is absent while the
  first run is still going. When `significant` is false the reviewer found nothing that
  changes what production does, and set nothing else.
- **How it could fail.** `issues`, each with a severity, the lines it is about, and the
  replies and reactions on its comment. `status` is `open`, `fixed` or
  `no_longer_applies` (a later commit fixed it or removed the code), or `dismissed` by a
  person. Locations are at the commit of the run that raised the issue, so the lines may
  have moved since.
- **The reviewer's write-ups.** Artifacts of type `markdown`: one per issue, on how it
  breaks step by step, the code paths and the suggested fix, and `checked.md`, on what it
  checked and ruled out.
- **What was ruled out.** `latest_result.checked`, and `checked.md` in more detail.
- **Rollout signals.** `latest_result.signals`: what would show the change working in
  production as it rolls out, each with its datasource, its query and the `query_id` it
  ran as.
- **Missing observability.** `latest_result.missing`: the log or metric to add when
  nothing in production would show the change working.
- **The reviewer's telemetry.** Artifacts of type `telemetry_query`: every telemetry and
  connector query it ran, with the datasource, the expression, why it ran it and the time
  range.
- **The reviewer's questions about the code.** Artifacts of type `code_query`: what it
  asked a code agent about the repository and the answers it got, including which
  metrics, logs and middleware already cover the changed code.
- **Past incidents.** Artifacts of type `past_incident`: an incident that a past change to
  the same code caused, with how it was caused, what fixed it, what was tried and didn't
  work, and the files it shares with this change.
- **The history.** `runs`, one per commit reviewed, newest first, each with a link to the
  review it posted.

## What you can do with it

What happens next is the developer's choice. Things the review makes possible:

- **Fix an issue** in the local checkout, with the reviewer's write-up, the past incident
  it repeats, and what production is doing right now in hand.
- **Check whether an issue still applies** on the current branch, since it may have been
  fixed after the review ran.
- **See production now.** Any signal or telemetry artifact runs again against live data:
  pass its `query_id` (a `telemetry_query` artifact's `telemetry_query_id`) as
  `from_query_id` to the telemetry query tools. The `telemetry` skill covers writing new
  queries and drilling into results.
- **Read a past incident in full** with `incident_show`: what broke, how it was found, how
  long it lasted and how it was fixed. The `incidents` skill covers the rest of an
  incident.
- **Add the missing logging or metrics**, beside what the code questions found already
  covers the changed code.
- **Watch the rollout.** Run the signals before merging for a baseline, then again as the
  change deploys, and compare.
- **Re-check what was ruled out**, against the code as it stands now.
- **Follow the review across commits** through `runs`, and see what people said about each
  issue in its replies and reactions.
