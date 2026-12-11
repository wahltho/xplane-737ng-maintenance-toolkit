# Scenery optimization

The Scenery tab works on one airport package at a time. It does not need an
aircraft selection or the online package catalog. Nothing is selected by default.

This first version offers three changes:

- Remove native X-Plane service-vehicle starts and destinations at selected
  airports in apt.dat. Custom vehicle references attached to those starts are
  removed with them.
- Keep a chosen percentage of explicitly selected decorative parked-car
  placements. Operational vehicles, aircraft and unknown object types are not
  candidates.
- Add a missing LOD to a supported static object after you confirm its role and
  distance. Existing LODs are left alone. Packages with library exports, opaque
  loaders or object references that cannot be fully checked cannot use this action.

These changes affect what you see. They do not promise a particular FPS gain.
Textures, lighting, terrain, vegetation, scenery ordering and xOrganizer data
are outside this feature.

## Using it

1. Close X-Plane. Select its installation and one airport package directly inside
   Custom Scenery. A package entry linked to a local external folder is supported;
   links inside the package are not followed.
2. Choose **Analyze**. This reads the package without creating scenery stages or
   backups. Findings explain files or actions that cannot be handled safely.
3. Select individual actions. For cars, enter the percentage to **keep**, from
   0 to 100. For LODs, choose the object's role and review the proposed distance;
   you may increase it within the displayed policy limit.
4. Choose **Review selection**. Check the exact paths, removal counts, distances
   and additional space. A local baseline is your current package, not a claim
   that MTK has verified a vendor original.
5. Choose **Apply reviewed selection** and confirm. MTK checks the inputs again,
   backs up the files, stages and verifies both directions, then applies the
   selection. Restart X-Plane afterwards.

Changing a selection invalidates the review. If files, consumers, the folder
binding, backup location or history changed after review, analyze again.

## Verify, Restore and Undo restore

**Verify** compares the managed files and saved backups with their recorded
hashes and access metadata. A changed target and a damaged backup have different
statuses. Neither grants permission to overwrite the file.

**Restore** returns the entire saved selection to its baseline. **Undo restore**
reapplies the saved optimized files. Both preflight every managed file and backup
before the first replacement. Unrelated files are not restored. Undo additionally
checks the original consumer and safety dependencies, since it enables the
optimization again. For example, a new DSF, AGP or library.txt can invalidate Undo;
an edit to an existing unrelated texture does not.

To try different settings, Restore first, then Analyze and review a new selection.
Applying it replaces the previous Undo choice. Older episodes follow MTK's
existing restore-point retention setting; the current baseline and optimized
images remain pinned. Changing the backup setting does not invalidate existing
references to an older backup location. That storage must remain available.

Before updating an airport through its vendor updater: **Restore → vendor
update → Analyze → Review → Apply**. If an updater has already changed managed
files while optimized, MTK stops. It will not save a mixture as a new original.

## Interrupted operations

The journal records the operation before staging begins. Before the commit point,
recovery returns known managed targets and their receipt to the previous state.
After commit, recovery only finishes cleanup. A second recovery is harmless.

If X-Plane starts, storage disappears, or an external edit makes a target match
neither saved image, recovery stops and keeps its evidence. Other MTK mutations
stay blocked. Close X-Plane, make the original storage available, and use
**Recover interrupted operation**. Do not remove the journal or backup blobs.
Reopen MTK after manual recovery so its startup checks can finish. There is no
force-restore button.

## Storage and current qualification

Write adapters are implemented for local APFS, NTFS and ext4. The current source
enables writes only on macOS/APFS, where the native lifecycle tests have run.
Windows and Linux remain analysis-only until their native filesystem matrix has
passed; their parser tests alone are insufficient. SMB, NFS, FUSE, cloud storage,
placeholders and unknown filesystems are analysis-only. Backups and Toolkit state
must also use qualified local storage. Backups must be outside X-Plane and the
transactional state directories. MTK's standard `backups/scenery-optimizations`
folder is supported, including when it sits inside the Toolkit data folder.

Each target's bytes, last-write time, attributes and supported access metadata
are preserved. Unsupported metadata, internal links, hard links and ambiguous
paths block writes. NTFS alternate streams are rejected rather than discarded.
A moved package or retargeted root link is not adopted automatically in V1.

## Validation and release boundary

Small owned fixtures exercise apt.dat formats, binary DSF commands and all four
16-bit pool encodings, OBJ safety rules, combined operations, cancellation,
interruption and restart recovery, stale inputs, metadata, history and UI gates.
The DSF oracle uses the separately installed DSFTool only during tests; MTK ships
no DSFTool dependency and never re-encodes coordinate pools.

Plans and recovery records use the same 32 MiB limit for reading and writing.
Review includes a conservative storage reserve for these records. A selection
that exceeds the limit is rejected before staging or replacing scenery files.

To include that oracle in a developer test run:

```sh
MTK_DSFTOOL='/path/to/DSFTool' dotnet test tests/LevelUp.NavTableUpdater.Core.Tests/LevelUp.NavTableUpdater.Core.Tests.csproj --filter FullyQualifiedName~Scenery
```

For a real-airport file-lifecycle check on macOS, set
`MTK_SCENERY_AIRPORT_SOURCE` to one local airport package and run the
`SceneryRealAirportTests` filter. The test makes a full, temporary copy outside
the repository. It checks every copied file through Apply, repeated Apply,
Restore and Undo restore, then removes the copy. Original file bytes and metadata
are checked separately. No commercial assets are checked into the repository.
An optional `MTK_SCENERY_ACCEPTANCE_REPORT` must name a new file outside both
airport trees. Reopening the manager/state is a persistence check, not a simulator
restart or a visual/FPS test.

Introduced as an experimental feature in MTK 0.34.0. Windows/NTFS and Linux/ext4
writes remain disabled until native qualification. Simulator checks still need
to cover service removal, car density and day/night LOD behavior. File correctness
does not establish visual acceptability or FPS gains.

Local validation on 2026-12-11, after independent review and its corrections:
the full suite passed with 2,144 tests and 24 environment-dependent skips.
That includes 215 Scenery tests and 43 MainWindow UI/diagnostic tests. The
opt-in real-airport case was run separately on complete copies of Aerosoft Faro
and Nice: Apply, repeat, Restore, Undo and final Restore all passed. Every copied
file was checked; both original airports remained unchanged. Only service removal
was supported on those two airports; their car/LOD restrictions remained in force.
The review record and precise test boundaries are in
[SCENERY_OPTIMIZATION_V1_PLAN.md](SCENERY_OPTIMIZATION_V1_PLAN.md#12-full-implementation-review-and-airport-copy-checks--2026-12-11).

Diagnostic export includes the scenery status, recovery phase, plan digest and
managed paths/hashes, with normal path anonymization. It contains no scenery
payloads, geometry, backups or raw ACL/user identities. Nothing is uploaded.
