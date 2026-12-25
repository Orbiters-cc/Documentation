---
title: ReFit Validation and Performance
section: Reference
order: 145
audience: dev
stage: alpha
id: orbiters.refit.validation-performance
domain: refit
type: reference
owner: orbiters-refit
lastVerified: 2026-12-25
relations: orbiters.tools.refit-operating-contract
---

# ReFit Validation and Performance

This describes ReFit 0.9.0. See the [ReFit Operating
Contract](/documentation/orbiters.tools.refit-operating-contract) for the creator-facing workflow.

## Execution Contract

Use `ReFitService.ExecuteCoroutine(request, progress, onComplete)` from an editor
coroutine runner. Staging and baking use Unity objects on the main thread;
geometry uses captured arrays on a worker. The existing three-argument entry point
remains the MCB integration contract. A fourth `CancellationToken` argument is
available; synchronous service/engine calls also accept a token after progress.
The service still applies and saves successful output when `onComplete` is null;
the callback is a notification, not permission to perform application.

Settings and requested shape names are copied at invocation. Keep input Unity
objects alive. The service checks input transforms, renderer state, metadata and
native mesh revisions before applying asynchronous output. A changed input rejects
the result rather than applying geometry computed against an obsolete pose.

Dispose an abandoned coroutine. The wizard disposes its execution stack when
closed. Cancellation is cooperative at geometry-phase boundaries. Validation and
preflight do not repair the live scene. Explicit armature repair is a separate
`ReFitAssetPipeline.RepairSceneAssetArmature(request, report)` operation.

Scene application is a short synchronous Undo transaction after computation.
Invalid armature application rolls back the scene and removes only
operation-created output assets. Prefab instances are never unpacked: objects the
prefab owns are hidden instead of deleted, and shown again on rollback or Undo.
An optional prefab-save warning can retain a valid saved mesh. Successful scene
undo does not remove mesh files. Direct engine callers own the output mesh,
including partial output reported on failure; the service cleans up failed output.

## Settings and Integrations

`ReFitSettings.tightness` (0 to 1) is the one setting for how close clothing sits. At `.5` it keeps the
room it was made with, towards 0 it gets a little more, towards 1 it gives up part of it, never through the
skin or a garment under it. The window's **Fit** choice and the controls of My Avatar and MCB set this value.

ReFit 0.9.0 removed the settings of the passes it replaced. `ReFitSettingsPresets`, `ReFitClothingDetection`,
`ReFitDeclip`, `inpaintSkinningChange`, `extraBoneWeightThreshold` and the fields for clearance, Fix clipping,
offset mode, garment type and the refit's own smoothing no longer exist. `RefitJob.FixClipping` of Orbiters
Toolkit still compiles and has no effect. `transferWeights` applies to every mesh refit, also when the
clothing keeps its armature.

Avatar Gizmos come with Orbiters Toolkit. `ReFitXRayIntegration` registers the projection-ray
and welded-group toggles with the Toolkit's `XRayExternalGizmoRegistry`.
Optional MCB authentication/environment reflection is centralized in one service.

Cached bindings and transferred deltas validate mesh content, pose, skinning,
base-affecting garment shapes/sliders, target frame content and geometry settings.
Same vertex/triangle counts or unchanged shape names are insufficient. Missing or
mismatched provenance causes recomputation, not reuse of potentially stale output.

## Geometry and Performance

The package's `Documentation~/DESIGN.md` explains the algorithm and `Documentation~/VALIDATION.md` holds the
measurements for each garment. This is the outline:

1. `ReFitBodyRegistration` lays the source body onto the target. Registered bodies are kept in memory and in the
   project's `Library/ReFit`, so other garments between the same bodies skip this step.
2. `ReFitClothFit` fits the clothing as one elastic surface held over the skin it covered. Body shapes are
   solved the same way from the fitted clothing. There is no second fitting path to fall back to.
3. The clothing takes the skin weights of the skin it lies on. Loose cloth, bones only the clothing has and
   pieces that move as one keep their own.
4. The avatar's joints are bent on hidden copies. Where skin comes out from under the clothing, the fabric is
   drawn into the hollow or lifted at rest.

Every body is fitted at the size of a person, so lengths in the settings refer to an avatar of ordinary height.

Independent body shapes run on up to eight workers (half the logical processors by default). `new ReFitEngine(1)`
runs them one after another for comparison. Results are merged in input order and are the same either way.

### Measured Against 0.8.4

Nine garments, both versions run in turn on the same computer:

| | 0.8.4 | 0.9.0 |
| --- | --- | --- |
| Processor time | 80.6 s | 37.0 s |
| Clock time | 74.2 s | 30.5 s |

The gain differs by garment: three of the nine still need 52 to 58 % of the former processor time.

Skin covered at rest and bare in a pose, summed over the 38 garments of the regression suite:

| Pose | 0.8.4 | 0.9.0 |
| --- | --- | --- |
| Crouch | 9356 cm² | 1056 cm² |
| Squat | 13156 cm² | 1760 cm² |
| Legs spread | 1779 cm² | 915 cm² |
| Knees and hips bent | 7873 cm² | 785 cm² |

Some counts rose: clothing lying more than 3 mm inside the body at rest and with body shapes, and places where skin
weights change abruptly. `VALIDATION.md` gives the reasons, and the package README lists the flaws that still show.

### Report Codes

| Code | Meaning |
| --- | --- |
| `cloth-fit-limited` | Skin still shows more than 3 mm through its fabric after the fit or a body shape |
| `surface-coverage-limited` | The garment still lies inside a garment worn under it |
| `bending-covered` | How much skin the bent poses showed, and how much was covered |
| `bending-not-covered` | Why the bent poses were not looked at |
| `mesh-broken` | A mesh has positions that are no numbers; the refit is refused |
| `blendshape-broken`, `blendshape-failed` | One body shape was skipped; the rest was fitted |

A report without a warning is not proof that nothing clips. Look at the result with the poses and body shapes you use.

## Running Validation

Use a disposable test scene/project for batch work. Never upload licensed models
or generated previews into source control. The runner's types below are in
`Orbiters.ReFit.Editor.Tests`.

| Entry point | Evidence |
| --- | --- |
| `ReFitDeterministicTestRunner.RunOrThrow()` | Synthetic cases, authored FBXs, optional private asset regressions; throws on failure |
| `ReFitDeterministicTestRunner.RunBatchMode()` | Batch/CI exit status |
| `ReFitDeterministicTestRunner.BenchmarkHoodie(true)` | Explicit baseline recording on a reference revision |
| `ReFitDeterministicTestRunner.BenchmarkHoodie(false)` | One/four-shape timing and geometry comparison against the recorded baseline |
| `ReFitDeterministicTestRunner.AuditHoodie()` | Full debug-stage hierarchy, per-bone weights/bounds and four offscreen JPEG views |
| `ReFitStandaloneCompilation.Run()` | Asynchronous main-source compilation excluding Orbiters/project references |

Per-case status/timings are in `Temp/ReFitTests/latest.txt`. Missing prerequisites
are `SKIP`, not `PASS`. The deterministic suite excludes the selection-changing
VRCFury build and scene-dependent validation; run those only through their explicit
integration entries. The public MCB coroutine contract is tested separately using
multiple shapes, without driving the MCB UI or a complete version-application flow.
Standalone compilation writes `Temp/ReFitTests/standalone/result.txt`; this does not
replace a fresh-project package-resolution test.

`ReFitRegressionSuite.Start(label, only, settings, render)` refits the 38 private garments, or the comma-separated
case names in `only`, and writes one row of measurements for each to `Library/ReFitTests/regression/`. Compare those
rows with an earlier label, then look at the rendered images: several visible faults did not move the numbers, such as
clothing placed beside its avatar or the inner side of fabric showing.

These deterministic checks did not pass for 0.9.0: the inserted-joint comparison (mean 0.0256 against a
limit of 0.01), a hanging lace (12.4 against 12 mm), a one-piece at rest (71 against 60) and the dense-peak
check, which 0.8.4 fails the same way.

Private audit/benchmark artifacts stay under `Temp/ReFitBenchmarks`. Capture needs
graphics support. Engine timings exclude scene saving and debug snapshot overhead;
record settings, machine/editor load and repeated timings. The four-shape sample
uses one muscle shape plus three other available shapes, not necessarily four
full-body deformations. Never overwrite a baseline after an optimization and then
call the comparison independent validation.

## Reading Results

Both authored fixtures check forward/reverse surface distance and polygon quality.
An additional v1/v2 inserted-joint comparison requires every corresponding base
vertex and shape delta to agree within 1 mm. That does not mean the separately
authored result matches everywhere within 1 mm; coverage and outlier distances must
be reported separately. Performance parity permits at most 0.01 mm output drift.

Inspect the complete hierarchy, not only counts: one intended root, anatomically
connected mapped chains, preserved clothing extras, correct leaf direction/length
and no unintended deforming lower-leg/hand branches. Compare influence totals,
vertex counts and spatial bounds against original clothing and target-body regions.
Review offscreen images too. A passing regression suite or unchanged geometry can
still preserve pre-existing clipping under particular poses or clearance settings.
