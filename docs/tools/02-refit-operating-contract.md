---
title: ReFit Operating Contract
section: Tools
order: 120
audience: creator, dev
stage: stable
id: orbiters.tools.refit-operating-contract
domain: refit
type: reference
owner: orbiters-refit
lastVerified: 2026-12-25
relations: orbiters.tools.mcb-operating-contract, orbiters.tools.mixer-git-operating-contract, orbiters.tools.avatar-gizmos-operating-contract
---

# ReFit Operating Contract

<alpha>
Development API, cancellation, cache and regression details are in
[ReFit Validation and Performance](/documentation/orbiters.refit.validation-performance).
</alpha>

ReFit transfers clothing or accessory deformation from model A to model B and
writes the result as non-destructive blendshapes on duplicated mesh assets. Source
mesh assets are never modified.

## Website installation guide

The unlisted `/refit` page shows the ReFit logo and title with a shared particle effect.
The normal Orbiters navbar remains visible, but has no link to this page. Search
engines receive `noindex, nofollow`; the URL is public, not access-controlled.

**Install** and **Next** are blue with white text. The Install trigger is transparent
over the single animated island surface, avoiding overlapping colored layers. The guide uses the same installer component, controls, typography
and transitions as `/my-custom-base`, with these ReFit steps:

1. Add the Orbiters VPM repository in Creator Companion. The button opens VCC.
2. Install **ReFit** from the Orbiters repository in your project's package list.
3. Open the Unity project, right-click the target object in the **Hierarchy**, and
   choose **ReFit**.
4. Follow the instructions in the ReFit window.
5. **Done!** Close the guide with **Finish**.

The guide works without signing into Orbiters. Steps are advanced manually; the
website does not detect or confirm installation in Unity. Close, Escape and clicking outside remain available. Reduced motion uses a static title and immediate
step changes. Particle animation pauses when hidden or outside the viewport. The logo and title
share a viewport-sized effect, with repel strength 6 and a 250 px interaction radius.
Particles fade out around the installer so they never overlap its controls.

## Output

- Generated meshes live under `Assets/ReFit/<asset name>/` and receive a `refit`
  blendshape enabled at 100 by default.
- Body-shape transfer adds separate shapes such as `refit_Belly_Big`.
- Cross-avatar mode replaces the asset armature, projects target skin weights, and
  preserves unmatched skirt, physics, or prop bones by re-parenting them. Clothing
  whose armature already stands on the target's skeleton (Novabeast clothing on the
  Ultinova or the Hypernova) keeps its armature, weights and links; only its mesh is
  refitted.
- Blendshape-only mode keeps the armature and writes a standalone prefab when
  possible.
- Scene application is Undo-aware.

## Prefab outfits (VRCFury, Modular Avatar)

Since ReFit 0.6.0 an outfit prefab never needs unpacking, whether ReFit runs from its
window, MCB or My Avatar. The rebuilt armature is added to the prefab instance, objects
the prefab owns that the refit no longer uses are hidden rather than deleted (Undo shows
them again), and the outfit's other parts keep their own bones. A VRCFury Armature Link
that other parts still use stays theirs, and the refitted part's new armature gets its
own copy of the link.

The shapes an outfit sets while it is worn count too: ReFit reads the clothing's own
VRCFury toggles (blendshape actions on the body or on every renderer) and Modular Avatar
Shape Changers, and fits with them on both bodies, so a turtleneck that hides the chest
fluff is fitted over the shrunk chest.

Between two different bodies, ReFit lays the source body onto the target, then fits the
clothing as one elastic surface held over the skin it covered. Body shapes are fitted the
same way. Tufts, feathers and horns lie wholly over or wholly under the fabric, as the
clothing was made.

## How close clothing sits

**Fit** has one meaning everywhere. **Balanced** keeps the room the clothing was made with,
**Loose** gives it a little more and **Snug** takes part of it away, never through the skin
or a garment under it. The choices in My Avatar and MCB's slider set the same value.

ReFit 0.9.0 has no Clearance, Fix clipping, Offset mode or Garment type settings any more.
Covering the skin is part of every fit.

## Clothing in movement

A refit gives the clothing the skin weights of the skin it lies on, also when it keeps its
own armature. Loose cloth, bones only the clothing has (skirt or hood physics) and pieces
that move as one, such as a button, keep their own.

ReFit then bends the avatar's joints on hidden copies and looks for skin that comes out
from under the clothing. There it draws the fabric in or lifts it a little. The pose of the
avatar in the scene does not change.

## Refitting again after an update

Fits kept from an earlier ReFit version are not reused. Clothing already in the scene keeps
its old mesh: restore the original clothing, then refit it.

## Known flaws

- Small spots of skin can show in a deep crouch or squat, mostly at the crotch and inner
  thighs of trousers and shorts.
- With **Replace armature** on, put the original avatar and yours at the same place first.
  Otherwise the clothing stays where the original avatar stands.
- A long part the original body lacks, such as a horn, can keep its tip outside the clothing.

The package README has the complete list.

Use `ReFitService.Validate(request)` to stage and diagnose a request without
changing assets. Use `ExecuteCoroutine` for editor UI so geometry work does not
freeze the main thread. Batch validation uses
`Orbiters.ReFit.Editor.Tests.ReFitDeterministicTestRunner.RunBatchMode`.

When MCB invokes ReFit, the default base is model A, the applied custom base is
model B, generated files are committed through Mixer Git, and reset must restore the
original meshes after a Unity restart.

## Clothing not made for this exact avatar

The wizard asks which avatar the clothing was made for. Clothing made for another one is
usually placed roughly over the body and already sinks into it. ReFit then fits it around
the body first and refits it from there. Garments of one outfit are fitted from the inside
out, so a jacket lies over the shirt already fitted under it.

<audience include="dev">
Callers set `ReFitSettings.coverDifferentBaseBody` for clothing that has to cover the body it
is fitted to, and `madeForAnotherBody` when they know it was resized from another body.
`coverageLayers` holds the garments worn under it. All of them take part in the cache identity.
</audience>

## Environment

ReFit Settings exposes the same **Dev Environment** switch as MCB. Production uses
`https://api.orbiters.cc/refit`; development uses `http://localhost:4100/refit`.
When MCB is installed, ReFit reads and writes MCB's persisted environment selection
so both tools always address the same backend. A standalone ReFit install persists
the selection independently and defaults to production.

## Manual ReFit Commissions

<alpha>

### Navigation and Active Requests

Right-click a skinned accessory in Unity's Hierarchy and choose **ReFit**, or use the
renderer's Inspector context menu. The Hierarchy entry is ordered in the leading
custom-command group. ReFit preselects that accessory and its containing
avatar when identifiable. Multiple candidate meshes or an unidentified avatar keep
the corresponding selection step; opening the wizard does not modify the scene.

The blendshape picker supports selecting multiple body shapes for one ReFit run.
Search filters the full list without clearing selections. Recent successful shapes
appear first when the search is empty. Select individual wrapping buttons, use **Select all shown**
to add the current matches, remove a selected name below the list, or use **Clear**.
The selected count stays visible; **Next** requires at least one selection. Going
back preserves selections, while starting over clears them. If the target body
changes, names absent from its mesh are removed.

The summary lists every selected shape. ReFit generates a separate output blendshape
for each selection on one duplicated asset mesh; it does not combine the shapes into
a single deformation. The optional source avatar still lets the same run fit the
base mesh before transferring the selected shapes. Successful wizard and MCB
transfers update local recent history; failed runs do not.

Blendshape choices use compact wrapping buttons inside a list capped at 220 pixels high. Large lists scroll inside that area. Selected chips have a separate 88-pixel height cap, so selecting hundreds of shapes keeps the source field and Next button close by.
The floating ReFit window raises its minimum height to fit the current page after
searches, selection changes, navigation and expanding options. A window made larger
by the user is not automatically shrunk. Growth stops at the available desktop
height with room for window chrome; long pages keep a scrollbar at that limit.
Docked and maximized windows retain Unity's layout and scroll when needed.
This standalone multi-selection is a local development change and is not released.
It uses the same batch request as MCB, sharing staging and surface binding work.
Geometry runs off the editor thread and uses the engine's existing parallel vertex
calculations. Shapes are processed in order; total time depends on mesh size,
selection count and correction settings.
**Back** and **Settings** are now in the top banner.

The main page shows active ReFit commissions below refitted assets. Each compact row
shows its title, status and creator on one line, with website-provided progress below,
without a repeated ReFit logo. The section is centered and capped at 460 pixels wide,
with refresh on the right of its heading. Search, suggestion
and refresh controls use ReFit styling; banner buttons use a lighter charcoal background.
Click a row to open the request on Orbiters. Sign in through MCB to load
the list. Account or environment changes discard cached requests.

The first page refreshes every 30 seconds while the main page is visible. **Load
more** adds older active requests; the refresh icon returns to the latest first page.
After loading additional pages, refresh is manual so the accumulated list stays in
place. Errors retain already loaded rows and offer refresh to retry.

<audience include="dev">
The list reuses authenticated `GET /commissions/mine?scope=active` and cursor
pagination. Progress labels and percentages come from the existing commission
summary service. Only active `REFIT` items are displayed. Authentication tokens
remain request headers and are not written to logs or links.

`Orbiters.ReFit.Editor.Tests.ReFitNavigationTests.RunOrThrow()` checks search,
available recent names, failed-run history isolation, commission DTO/row behavior,
header placement and shortcut ambiguity. The deterministic runner includes it and
restores local history after testing. The optional read-only
`ReFitNavigationTests.ProbeCommissionEndpoint()` writes request counts to
`Temp/ReFitTests/commission-endpoint.txt`, without customer details.
</audience>

</alpha>

The result screen lists creators who currently accept manual ReFit commissions.
Creator profile pictures are center-cropped and circular; missing pictures use the
same circular fallback frame.

<alpha>
The local banner fix requests the PNG variant of uploaded Orbiters creator
banners so Unity can decode them. ReFit uses MCB's shared image URL helper when
installed and supports the same banner request in a standalone installation.
External image CDN URLs keep their existing format and query parameters.
`ReFitCommissionImageTests.RunOrThrow()` covers both URL paths. This fix has not
been released.
</alpha>

Each card shows the artist's price range beside their name. Clicking a card immediately
starts a short-lived, one-time browser handoff with that artist selected; there is no
separate Next button in Unity. When MCB authentication is available, that handoff also
opens the matching Orbiters account in the browser. A standalone ReFit install can
still continue, but the website asks the user to sign in.

The handoff includes selected creator IDs, bounded ReFit context (asset name,
source avatar, target avatar, mode, blendshape), and four rendered preview images.
Clicking the card captures front, three-quarter, side and elevated views in an
offscreen renderer. The primary refit shape is forced to 100% on the temporary
renderer; the current pose and other shape values are preserved. Live scene values
are unchanged. The local capture fix preserves fitted bone positions, rotations and scale, including clothing resized under an avatar; renderer scale is applied only once. Debug snapshots are excluded. It does not upload the Unity asset,
mesh, scene file, local paths, or authentication token as commission content.

Preview images travel as multipart `previews` with a JSON `payload` field to the
handoff endpoint. The ten-minute handoff temporarily holds sanitized images,
which are removed from its stored payload on exchange. After sign-in the browser
imports them into private owned attachments. The user can inspect/remove them or
add other files before submission. Active requested creators see the attachments
before acceptance; only the accepted creator retains access after offers close.

Automatic previews are JPEG. Additional request images use JPEG for opaque images
and PNG for transparency. The website includes HeroUI's animation dependencies in
its initial bundle so opening interactive controls does not require a separate
animation chunk download. Frontend build-configuration changes require restarting
the development frontend server and reloading open browser tabs.

Capture regression checks are available as
`Orbiters.ReFit.Editor.Tests.ReFitCommissionCaptureTests.RunOrThrow()` and the
**Tools > Orbiters > ReFit > Run Commission Capture Tests** menu. They require
graphics support and do not run the deformation pipeline.

On Orbiters, the user can reorder creators, override each response time, or ask all
selected creators at once and take the first acceptance. See [Request a Manual
ReFit Commission](/documentation/orbiters.how-to.request-refit-commission).


<audience include="dev">

## Build a GitHub release

Open [Build Release](https://github.com/Orbiters-cc/ReFit/actions/workflows/release.yml)
and select **Run workflow** on `master`. The repository variable `PACKAGE_NAME`
is `ReFit`. Set the intended version in `package.json` before running it.

The workflow packages the allowed runtime and editor files, validates the ZIP,
creates the version tag, and publishes the ZIP plus `package.json` as GitHub
release assets. Missing configuration or assets fail the build. Check that both
`config` and `build` succeeded; the config job alone does not publish a release.

</audience>
