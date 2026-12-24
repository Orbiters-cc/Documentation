---
title: Unity package safety and avatar workflow fixes
section: Tools
order: 195
audience: creator, dev
stage: beta
id: orbiters.tools.unity-package-safety-fixes
domain: mcb
type: reference
owner: orbiters-engineering
lastVerified: 2026-10-19
---

# Unity package safety and avatar workflow fixes

These fixes ship in **My Custom Base 1.7.6**, **Orbiters Toolkit 0.2.6** and
**My Avatar 0.5.1**. MCB and My Avatar require Toolkit 0.2.6 or newer in the 0.2
series. Additional Mixer Git and My Avatar changes are covered in
[Mixer Git history and My Avatar texture fixes](unity-history-and-texture-fixes.md).

## Version storage and downloads

Version and original-base labels must be plain names. MCB rejects separators,
rooted paths, reserved filename characters, control characters, surrounding spaces
and trailing dots before constructing a storage path. Resolved paths must stay
inside version storage; symbolic links and junctions in that path are rejected.
A rejected label leaves existing versions untouched. Choose a plain release name
and retry instead of editing storage directories manually.

Both downloads held in memory and downloads saved to disk extract into a distinct
sibling staging directory. MCB validates archive entry paths, reconciles authorized
delivery metadata, verifies required payloads and their supplied hashes, then
writes version metadata and a completion manifest before replacing the old cache.
A corrupt ZIP, empty archive, unsafe entry or failed payload validation preserves
the previous destination. The directory swap restores the old directory if the
new directory cannot be moved into place.

A directory containing only a README is no longer a downloaded version. The cache
needs matching version metadata, a nonempty manifest, every declared output at its
recorded size, and all required model files listed in that manifest. Apply downloads
missing content again. Cache availability checks inspect metadata and file sizes;
they do not repeatedly hash whole models while drawing the inspector. Download
validation checks supplied payload hashes, and artifact validation checks output
hashes before publishing. Older caches without a completion manifest must be
re-downloaded; MCB does not silently mark partial folders complete.

## Failed ordinary FBX switches

Ordinary FBX switches now use the same rollback snapshot as advanced transitions.
Before changing models, MCB snapshots every affected working FBX and its metadata,
and records the associated editor Undo state. A failure restores that previous
working version across the affected files. If version B was active before a failed
switch to C, rollback restores B, while the immutable original-base backup remains A.
Reset to Base Default remains a separate action.

If restoring a file fails, MCB retains temporary recovery copies, reports the
failure and clears the applied-version marker instead of claiming the transition
succeeded. Inspect the local diagnostic for the recovery paths before retrying.

## Diagnostic reporting

Since MCB 1.14.1, MCB's own warnings and errors are sent to Orbiters unless the
person turns that off (from 1.7.5 to 1.14.0 it was an opt-in under Advanced
Settings, and no report ever arrived). MCB's inspector says so once per computer,
with **Got it** and **Turn off**; nothing is sent before that card has been shown,
and a choice already made with **Advanced Settings > Share MCB diagnostics** is
kept. The switch stays there. Sharing covers diagnostics emitted through MCB's own
logger; it does not subscribe to the global Unity console. Console visibility and
sharing are separate settings. The default minimum severity is Warning.

Messages and stack traces are capped and scrubbed for recognized credentials,
URLs, email addresses and filesystem paths. The current authentication token is
also removed if it appears verbatim in a report. Project paths, active-scene paths,
device names and hardware inventory are omitted. Free-form messages should still
avoid including secrets; pattern-based redaction cannot identify every possible
sensitive value.

Reporting keeps at most 32 pending diagnostics and 128 deduplication signatures.
Duplicate suppression expires after one minute. Only one request runs at a time,
with at least ten seconds between starts and a fifteen-second request timeout.
Additional reports are dropped while the queue is full. Turning sharing off clears
queued reports and aborts the current request. Reports already received by the
server are unaffected by disabling future sharing.

### ReFit, My Avatar and Mixer

These tools report the same way, through one reporter in Orbiters Toolkit: on until
the person turns it off, with a card that says so once per computer, and nothing
sent before that card was in view. The redaction, queue size, duplicate folding,
request spacing and timeout are the same.

- **ReFit:** open ReFit's **Settings** page and use the **Diagnostics** card.
- **My Avatar:** open the Orbiters settings window and use the
  **My Avatar · Diagnostics** card.
- **Mixer** (since 0.3.6): open the Orbiters settings window and use the
  **Mixer · Diagnostics** card. One switch covers Mixer, the Mixer Hierarchy and
  Project, the Mixer console and Mixer Git. The card that announces it is in the
  Mixer window and in the Mixer Hierarchy. The names of objects, assets, scenes,
  avatars and branches are removed from Mixer's messages.

Each has a **Send from** level (Warning, Error or Exception). The reporter reads the
Unity console and keeps only entries raised by the tool's own code. Unity's logs,
other packages' logs and the tools' tests are never sent. A tool also sends a short
note when something you asked for ends, such as a fit, an install or a commit, with
counts and durations. When Orbiters cannot be reached, sending pauses for two minutes.

<audience include="dev">

Reports reach `POST /bugs` tagged `tool: "MCB"`, `"ReFit"`, `"My Avatar"`, `"Mixer"` or,
from the desktop app Orbiters - N4N0, `"N4N0"`. The backend normalises tool
names (`services/issueTools.js`: `refit` → `ReFit`, `myavatar` → `My Avatar`,
`my custom base` → `MCB`, `orbiters.mixer` → `Mixer`, `Orbiters - N4N0` / `orbiters-n4n0` / `n4n0` →
`N4N0`). A tool signed in sends its own credential
(`Authorization: Bearer orbit-…`) and the report is linked to the member.

`browserInfo` is a JSON object: `toolVersion`, `unityVersion`, `platform`,
`os`, `channel` (`dev` or `stable`, desktop app), `session` (one id per run of
the tool, `[A-Za-z0-9._:-]`, at most 64 characters), `kind` (`log`, or `event`
for a milestone the tool records on purpose), `packages` (`{ id: version }`)
and `trail` (the tool's latest earlier log lines, oldest first:
`{ at, level, text }`). The server cuts it to size instead of refusing the
report (`services/issueReportContext.js`): 40 trail lines of 300 characters, 200
packages, 64 KB in all (older senders' fields go first, then packages, then the
oldest trail lines). `session` and `kind` are also stored as columns.

Each tool of each member (or network when signed out) may send 300 reports per
10 minutes and 1,500 per day; over that, `429` with `Retry-After`. The JSON body
limit is the server's 1 MB.

`/admin/bugs`, its counts and the issue chart accept `tool`, `kind`
(`log`/`event`), `session` and `userId` filters; the list also takes
`order=oldest`. **Admin → Issues** shows them as the **All tools / MCB / ReFit /
My Avatar / Mixer / N4N0** switch next to the status switch, a **Kind** choice in the
filter popover, and **This run** / **All from …** links in a report's detail,
which also shows the tool's context, its packages and the trail as a timeline.
Similar reports of one run (same text but for numbers and quoted names) fold
into one row with their count. The chart's **Day / Week / Month / Year** switch
sits on its own row under the summary line.

</audience>

## Parameters and compression

My Avatar and MCB show parameter estimates **before compression**. Installed
VRCFury controls compression during its build; adding or removing the deprecated
Unlimited Parameters component does not control that behavior. The misleading
per-avatar switch is removed. The status describes VRCFury's actual global setting:
automatic compression, ask during build, or disabled. Change that behavior in
VRCFury's global settings. Reading the estimate does not change those settings or
add/remove avatar components.

Full Controllers have independent parameter namespaces. Two controllers each
adding a local float called `Shared` contribute 16 estimated bits. Explicit global
rules can share the same parameter; two controllers declaring that float global
contribute 8 bits. Local names also remain separate from same-named descriptor
parameters. Wildcard and exclusion rules are respected. These remain estimates:
VRCFury's completed build determines actual compression and final memory use.

## Physics and accessory posing

PhysBone discovery excludes each `ignoreTransforms` branch, including descendants,
from that component's simulated set. An ignored chain can be offered by **Add
physics** when it meets the other eligibility rules. A separate PhysBone driving
that chain still makes it simulated.

Accessory following stores rest offsets in the matching avatar bone's coordinate
space, including scale. Changing the avatar's or bone's scale then editing a pose
keeps the clothing offset proportional, including nonuniform scale. Scale edits on
bones and their ancestors also schedule synchronization. Following remains an
editor pose aid, not a replacement for checking the final avatar build.

## Photoshoot freshness

A photoshoot compares the source hierarchy, local transforms, object visibility,
renderer state, mesh assignments, material assignments and blendshape weights
before reusing its clone. Relevant source changes rebuild that clone. Camera,
lighting and framing changes can still reuse an unchanged avatar. Capture runs
this check as well, so saving from an already-open photoshoot uses current source
appearance. Editing a pose clip also invalidates its sampled pose.

## Verification

In Unity 2022.3.22f1 with VRChat SDK 3.10.3 and VRCFury 1.1334.0:

- 44 new EditMode regression cases passed, covering storage, rollback, reporting,
  parameter namespaces, ignored branches, scale and photoshoot clone refresh.
- 36 existing version-availability, original-base and delivery tests passed.
- All MCB deterministic health checks passed: binary patching, native mesh
  payloads, delivery, and apply/reset invariants.

Tests used local fixtures. No live issue report or VRChat upload was used to
validate these changes. The package edits remain local and uncommitted.
