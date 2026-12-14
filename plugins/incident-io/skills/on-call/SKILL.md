---
name: on-call
description: >
  Who is on call in incident.io and how they get paged: schedules, rotas and shifts,
  overrides, cover requests, escalation paths, and pages (escalations). Use whenever
  you're working with any of these in any way, including plain reads ("who's on call
  tonight?", "when am I next on?") and paging ("page Ava", "ack my page", "has anyone
  acked?"). Load it before the first schedule, escalation or cover-request tool call:
  the tools return raw shifts and levels, and this skill says how to read them.
---

# On-call

A **schedule** holds **rotations**, each with members and **layers**: the positions
filled at the same time, like Primary and Secondary. "Primary" names a layer, not a
rotation, and a layer's name says nothing about paging order: only the escalation path does,
and a level can page every layer at once. Without reading the path, leave the order out. Shifts are computed from that configuration, so the rota isn't stored — it's rendered
for a time window. An **override** sits on top of the rotation for a window and changes
who is on call; the shifts it produces carry an `override_id`, which is how an override
is found and undone later. A **cover request** is the polite alternative: it asks the
schedule's members to volunteer, and an accepted request creates the override itself.

Only native incident.io schedules are visible. When an organisation manages on-call in
an external provider (PagerDuty, Opsgenie…), the tools say so — that means we cannot
see who is on call, never that nobody is. An organisation that doesn't run on-call in
incident.io at all has nothing here to read or change: say so plainly instead of
hunting for schedules that can't exist.

## How you reach the tools

This section is the only part that depends on where you run. The rest of the skill names
tools by their bare names and applies however you call them.

### Calling the tools

The tools are on the incident.io connection, called by the names this skill uses.

## Local times in rota tools

- A rotation's working intervals in schedule config are wall-clock **in the schedule's
  own timezone**, not UTC.
- Two fields take a local offset, not `Z`, unlike the tools' other timestamps, so for these
  you write the offset yourself. `schedule_create`'s `handover_start_at` uses the timezone you're creating the
  schedule in (the `timezone` you pass). `schedule_update`'s `rollout_at` uses the
  schedule's timezone (`schedule_show`'s `timezone`). A date means midnight in that
  timezone. Work out the date and time there, then write the offset that timezone has on
  that date. Daylight saving changes the offset during the year, so take it for that date,
  not today's. A time the user gives in their own timezone stays the same instant: convert
  it into the schedule's timezone rather than writing the schedule's offset on their clock
  time. 9am for a user in London is not 9am on a New York schedule: work out what time it
  is in New York at that moment, on that date.

## Reading

- `schedule_show` renders a schedule's rotations and shifts over a window you choose —
  the window may reach into the past ("who was on call last Tuesday night?"), and
  `shifts_truncated: true` means narrow the window rather than summarise a partial
  picture. A shift with `uncovered: true` is a stretch nobody is on call for, so pages
  for that layer reach no one. With an `override_id`, an override cleared it; without
  one, the rota itself leaves the gap.
- A rotation's `pending_changes` in `schedule_show` are saved edits that start at
  `effective_from`; until then its current members still apply. If someone says their
  edit didn't work and a pending change shows it, the edit saved: say when it starts.
  To say who covers after it, read `schedule_show` with a window from its
  `effective_from`, not the line-up.
- `management.managed_by` says where a schedule's configuration lives. Overrides work on any
  native schedule, whatever it says. A `terraform` schedule's rotations change only in
  Terraform (`management.source_url` when known), so say so rather than rebuilding the change
  from overrides. An `external` schedule was written through the API: change it here as you
  would a dashboard one.
- "Am I on call?" / "when is someone next on?" is one `schedule_list` call with the
  `user` filter — `"me"` for the asker, a user ID or email for anyone else. Each result
  carries that user's in-progress and next shift; don't fetch whole schedules and
  compute it yourself.
- "Is X free then?" over a window is different: their current and next shift can miss a
  later one. Call `schedule_show` once per schedule they're on, with `from` and `until`
  covering the window, and check their shifts there.
- "Who's next", or who takes over when someone's shift ends, on a schedule with several
  layers means next on each layer: name the next person on every layer `schedule_show`
  returns, not just Primary. A layer with no `next_shifts` entry still has a next person:
  read the first shift in `shifts` on that rotation and layer that starts at or after the
  current shift's end. If there is none, call `schedule_show` again with a later window.
  `next_shifts` leaves a layer out when someone already on shift moves into it.
- `cover_request_list` finds cover requests — "my open request", "Milly's request" —
  and returns the `cover_request_id` the respond and manage tools need. It defaults to
  pending requests; filter by `user` or `schedule_id` to narrow.
- "Who gets *paged*" is an escalation question, not a rota question —
  `escalation_path_show` resolves current on-call at every level, and each level's
  `schedules` names the schedules it pages. A target with `from_schedule` is there through
  that schedule, not an extra person: its current on-call, or its next on-call or a member
  when the level is set up that way. A level whose only target is gone is skipped,
  not waited out. A team's path comes from the team: `team_show` lists the paths it owns.
  Never pick a path because its name looks like the team's.
- "What uses this schedule" is `dependent_resource_list` with
  `{"resource_type": "Schedule", "id": …}`: it returns the escalation paths and other
  configuration that point at it, and an empty result covers paths too. Never answer it by
  searching paths or teams for the schedule's name. Call it before saying that nothing
  pages, or nothing uses, a schedule, in any answer. If it's refused, say you couldn't
  check, not that nothing uses it.
- When you hand someone over as the person to contact, check they can actually be
  reached: look them up with `user_list` and `include_inactive: true`, then read `state`
  and `seat_type`. Without that flag, a deactivated person just doesn't appear. Only an
  `on_call` or `on_call_responder` seat can be paged. The rota still renders a
  `responder`, a `viewer` or a deactivated person on their shifts, but nobody can page
  them, not even directly. Say so, and check whoever you name as taking over next the same
  way, going on down the line-up until you reach someone who can be paged. A plain "who's
  on" question doesn't need the check.
- "What was I paged for?", "what woke me up", "did I miss a page" read the asker's own
  pages: `escalation_list` with `user: ["me"]` (or `escalations_list`, where the incident.io
  desktop app adds it), newest first. Each page carries
  `alert_title`, usually the reason it fired, and its incident's `incident_reference` and
  `incident_name` when it has one. Many pages have no incident; then the page and its alert
  are the answer, so don't go looking for one. `you` says whether each page targeted them and
  whether they acked it, so answer from the list rather than opening every page.
- A page named by what it's about is found by title: `escalation_list` with `query` and
  no `user` filter. A page sent to a path may not target the user, so their own list can
  miss it. Don't say a page doesn't exist until a title search finds nothing.
- On a page, a target with `not_paged_reason` was never paged, whatever else the record
  shows. A target without one isn't proof it arrived: check that person's seat the same
  way before saying the page reached them.
- For who is on call for X, first look for a schedule whose name is exactly X:
  `schedule_list` with `query` set to X, following `after` until no page is left. The query
  matches any name containing X, so only a result whose name equals X, ignoring case, counts: read that schedule and skip the
  catalog. If more than one does, ask which. Otherwise X is a service, component or team: resolve it through the catalog,
  which ends at the right escalation path. A rota is often named for the thing it covers, so
  when the catalog has no answer, look for a schedule named for X before saying you cannot
  tell.

## Paging

Paging needs the organisation to run on-call in incident.io: with no `escalation_create`
tool, say paging isn't available to them rather than improvising a substitute. Paging the
wrong person can wake them at 3am for something that wasn't theirs, and a page can't be taken
back, so:

- **Draft unless asked outright.** Send directly only when the user explicitly asked to page
  and there is exactly one obvious target: one person, or the one escalation path that
  matches the team or on-call group they named. If the target is unnamed, ambiguous or a
  fuzzy match, ask first; never default to a team.
- **Draft a path unless it's the only fit.** Draft when the path search returns more than one
  path or the team links to several, even when one looks best; when the user only agreed to
  a path you offered ("Sure"); when the ask comes with a condition or a wait ("if it gets
  worse", "tomorrow"); or when they want a quiet page, since a path keeps its own
  interruption level.
- **Adding isn't paging.** "Add the on-call to this channel" or "loop them in, no action
  needed" asks for them to follow along: don't page them.
- **A question isn't a request.** "Can you page the backend team?" or "who's first-line on
  this?" asks what's possible: answer it, naming who you could page, but page no one.
- **Resolve every ID first.** A user, priority or escalation path comes from the catalog or
  the user list; when a lookup returns more than one candidate, ask which. Before you page
  or draft a path, read it with `escalation_path_show`, so the reply names who its first
  level reaches now. To see who a page reaches, call `escalation_path_show` with that
  page's `escalation_urgency_id`, then name the people on its `active` levels. A reassigned
  page keeps the original page's urgency (read it from `escalation_show`). Without an
  urgency, `active` is for the default one; say so.
- A draft (`suggestion`) is not a page, and a path comes back as one only when something
  above held it. With `card_posted: false`, nobody sees it until you act: show it, say who
  it would reach and why it's held, and only once the user confirms send it with
  `action: execute` and its `suggestion_id` alone. With `card_posted: true`, the card is in
  the conversation for the user to accept, so point them to it. Never call a draft paged.
- `escalation_respond` answers a page the user was sent: ack ("I've got this") stops it
  climbing the path, nack sends it on to the next level. A page sent straight to a person
  has no path and no next level, so a nack ends it there.
- Cancel (`escalation_cancel`) calls a page off for everyone: nobody else is
  paged. Use it when the page isn't needed (sent by mistake, or already sorted), never an ack
  to silence a page nobody took. Cancel only the page the user means; when several are
  open and it's unclear which, ask. A resolved or expired page can't be cancelled.
- A page that reached the wrong people moves with `escalation_reassign`, to a path or to
  people, resolved as for a new page. It pages them at once and works once per page.
  Reassign only when the user explicitly asked to move the page and the target is
  unambiguous: one person, or the one path that matches the team they named. Otherwise ask
  first. The original is resolved unless the user wants it kept. Report the new page and
  who it reaches.
- How a page would reach the user is `notification_rule_list`: their methods at each
  interruption level. It reads the user's own rules by default; someone else's need `notification_rules.view`. To check a method works, `notification_test_send` sends the user
  a test through it. It only reaches the caller and isn't a page. Say which method you sent
  and its status; when it returns `choose`, ask which number or address.
- When you report a page's state, say what happens next. An unacked page on a path goes
  to the next level after that level's wait: name who that is and when. When the answer
  needs a lookup (who that next level is, whether they can be paged), do it rather than
  offering to.

When the user asks which page to look at, offer one line per recent page (title, its
incident's reference and name, how long ago), newest first, and recommend one. Don't catch
them up on any page's incident until they've picked it.

## Changing cover

An **instruction** changes the rota now; a **request** asks people first. "Put me on",
"take Sarah off", "cover me for the next 2 hours" (said as a decision) are overrides.
"Can someone cover my shift?", "ask Alex to take Friday" are cover requests — even when
a person is named, asking is still asking.

Overrides:

- Before putting someone on cover or into a rota, check they can be paged, as in
  Reading. Someone without an on-call seat would show on the rota and never be paged: say
  so and ask who else, rather than scheduling them.
- An override changes who gets paged, immediately and for real. When the user has asked
  for it and you can tell who covers, which rota, and from when to when, create it and
  report exactly that — don't ask them to confirm first. Ask first only when the person
  or the window is ambiguous, or for a swap between unlike shifts (below).
  Reminders, cancelling the user's own pending request, and reads never need asking.
- `NOBODY` clears the layer it's placed on for the window; use it only when asked to leave
  the rota uncovered. Afterwards, say plainly that pages for that layer reach no one in
  that window, not just that nobody is on call, and name anyone still on call on the
  schedule's other layers.
- A swap is two overrides, one on each shift. When the two shifts are on different
  layers or differ in length, confirm first, and say what each person ends up with (for
  example, back-to-back weeks). Otherwise, write both and report both.
- A schedule with several rotations or layers needs `rotation_id` and `layer_id`, or
  the create is refused. `schedule_show` lists each rotation's layers by name, and
  every shift carries `layer_name`, so "primary" is the layer named Primary. Put the
  override on the layer held by the person being replaced, even if that displaces an
  existing override.
- Creating an override replaces any existing override it overlaps on the same rotation and
  layer. The create result lists these as `displaced_overrides` — tell the user who you
  displaced, and offer to narrow the window if that wasn't intended. A displaced override's
  `kept` pieces are new overrides with their own `override_id`: use those IDs to change
  or delete them, not the original one.
- To undo one, `schedule_override_delete` takes the `override_id` from the create's
  result or from the shift it produced in `schedule_show`. Deleting an override doesn't
  bring back the ones the create displaced, so when you revert such a create, recreate them
  from its `displaced_overrides` rather than calling it restored on the delete alone.
- To lengthen, shorten or move an override, use `schedule_override_update` with only the
  fields that change. It can't change who covers: for that, delete the override and create
  a new one. Like a create, it lists the overrides it replaces in `displaced_overrides`.
- After an override, say who holds each shift you mention from the write's result or a
  fresh `schedule_show`, not from what you meant to change.

Cover requests:

- Before raising one, or suggesting who to ask, check `cover_request_list` for a pending
  request on that shift. When one exists, say who it has already asked and who has
  responded, and nudge it rather than raising another.
  `cover_request_create` refuses a duplicate anyway.
- `cover_request_create` raises one. The requester must be on call during the
  requested window — you can only ask for cover of your own shift. When the user
  names who should cover ("can Alex take my shift?"), pass just that person in
  `candidate_user_ids` — naming a person doesn't turn the ask into an override.
- With no `candidate_user_ids`, the request goes to everyone on the schedule's rota.
  They are not the user's team: a rota can include people from other teams. In the
  reply, name each person asked and call them people on the schedule, never
  "teammates", so the user can see at once whether the right person was asked.
- Write the request `message` in the first person, as the requester.
- Candidates respond with `cover_request_respond`: accept (the override is created
  automatically), decline, or offer part of the window. The requester drives theirs
  with `cover_request_manage`: cancel while pending, accept a partial offer
  (`candidate_user_id` from the request's candidates), or nudge non-responders.
- Both need a `cover_request_id`: when the user points at a request rather than
  handing you one ("remind them", "I'll take Milly's shift"), find it with
  `cover_request_list` first.

Schedules:

- A **change to the rota** is permanent, unlike an override: "add Pia to the rotation",
  "take Lee off, he's left", "swap the order". Use `schedule_update` on that rotation. It
  saves when called, so treat it like an override: when the user asked for it and the
  rotation and people are clear, make it, then report when it starts (`effective_from`),
  whether the person on call now finishes their shift (the default), and whose shifts move:
  `changed_shifts` lists the shifts that go to someone else, each with its
  `previous_user`, so name anyone who gains or loses a shift, the user included. Ask first when the person, the
  place in the line-up or the start is unclear. If the result says it replaced a pending
  change, say that change is gone.
- When the result sets `changed_shifts_unavailable`, the shifts couldn't be listed: say
  so, and don't report that nobody's shifts move.
- `changed_shifts` and `previous_user` come from the rota alone, without overrides. Before
  you name who actually gains or loses on-call time in a window, check `schedule_show` for
  overrides that cover it.
- When `after_next_shift` is refused, offer `on_date` too, with `rollout_at` at the end of
  the shift the person should keep: it keeps every shift before that date.
- A rotation holds one scheduled change, and each `schedule_update` starts from the
  line-up in effect now, so a second call replaces the first's pending change. Make
  several changes to one rotation in one call.
- To cancel a saved change that hasn't started, call `schedule_update` with `users` set to
  the line-up in effect now: each entry's `id` from `schedule_show`, in its order, `NOBODY`
  entries included. Pass the IDs, not the `{id, name}` objects. That drops the pending
  change and changes nothing else.
- Someone leaving should come off every rotation they're on (`schedule_list` with the
  `user` filter finds them). When they hold the current shift, say who covers it once the
  change lands, and offer an override if it should happen sooner.
- A change is refused (`no_on_call_seat`) while anyone left in the rotation has no on-call
  seat, even someone the user didn't mention. Don't retry it. Name who has no seat, and
  offer both ways forward: they get an on-call seat first, or they come off in the same
  change. Check the seat of anyone you suggest keeping or adding (`user_list`, as above)
  before offering them.
- `schedule_create` makes a new schedule. Treat it the same way: when the request gives
  the people in order and when shifts hand over, create it and report the rotations and the
  first shifts, with times in the user's timezone. Ask first when the people, their order or
  the handover is unclear. Check the shifts it returns against who was asked for, in what
  order and how often; if they differ, say so rather than describing the request. A new
  schedule pages nobody until an escalation path points at it, and these tools can't change
  paths: tell the user to add it to one in the dashboard.
- These tools refuse a schedule managed by Terraform: say where to make the change. A
  rotation's handover times or working hours, and restoring an earlier version, have no
  tool here: give the dashboard steps.
  Never write schedule configuration through the generic API operations: a whole-config
  write drops pending changes and history.
- `schedule_delete` archives a schedule, and nobody is paged through it after. It refuses
  while an escalation path or other configuration still uses it, and lists each one. When
  something uses it, say what and offer to point it elsewhere: don't retry, and don't ask
  for another go-ahead: one the user already gave still stands. When nothing uses it and the
  user hasn't plainly said to go ahead, confirm first, naming everyone on its rotations.
  Doubt about whether it's still used ("I think", "probably not") isn't a go-ahead.

## Answering

- Refer to schedules, overrides, and cover requests by name in the reply — never by
  ULID. The IDs a follow-up action needs are already in this
  conversation's tool results; read them from there rather than asking the user.
- When the user asks for the whole listing ("every shift", "not a summary"), give every
  row they asked for; don't fold rows into a summary.
- State times with an explicit timezone label, rendered for the user rather than in
  raw UTC when their timezone is known.
- After a write, own what changed: who is now on call instead of whom, and until when —
  never a bare "done".
