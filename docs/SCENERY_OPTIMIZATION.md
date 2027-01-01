# Scenery optimization

The Scenery tab offers **Airport package** and **Library LOD · simHeaven
X-WORLD Pro**. Both work independently of aircraft selection and the online
catalog. The airport workflow covers one airport package at a time. It does not need an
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

## Library LOD for simHeaven X-WORLD Pro 1.4

Select the X-Plane installation, switch to **Library LOD** and choose
**Analyze**. MTK reads the main library and checks the active providers for
overlapping exports. The two selectable groups are houses and apartment
buildings. Expand a group to view its models, virtual names and exclusion
reasons. The main library is the only write target. Regional packages and
X-Plane resources reached through XP12_libs are read-only.

Active packages in scenery_packs.ini may use a direct Custom Scenery entry
or an absolute local path, including a different drive on Windows. MTK reads
their library.txt when present and checks the package identity and exports
again before applying changes or undoing a restore. Disabled packages with
valid native paths are skipped. A missing or unreadable active package, a
link, or an ambiguous path prevents optimization. External packages must be
separate from X-Plane and Toolkit storage. Windows drive paths must refer to
a local drive. The NTFS and APFS write requirements apply to writable storage.

To enable changes, select a separate, unmodified copy of the X-WORLD Pro 1.4
Library outside X-Plane. MTK compares the version, export list, eligible
objects and their textures against this copy. The user supplies the reference
and is responsible for its provenance. A previously modified installation may
have no eligible changes. Analysis without a reference is read-only.

Select one or both groups. The initial limits are 4,000 m for houses and
6,500 m for apartment buildings. You may increase each up to 10,000 m.
A shorter authored distance is kept. A model without an explicit distance
uses X-Plane's automatic LOD until you apply the selection. Only supported
static OBJ8 geometry with no LOD or a single initial LOD is eligible.
An unsupported variant can protect the entire group of related virtual names.

**Review selection** lists the exact targets and storage requirements.
**Apply reviewed selection** rechecks the approved changes, creates backups
and verifies the installed bytes. Close X-Plane and scenery updaters before
writing. Restart X-Plane after applying or restoring the selection. The pilot
supports local APFS on macOS and local NTFS on Windows.

Use **Restore** before updating simHeaven. **Undo restore** requires the
same reference, exports and dependencies. Restore checks the saved images
and the managed files independently of the current reference. If a target
has changed, MTK preserves it and reports the conflict. The main installation
and reference folders must remain separate. Preserve the Toolkit state and
backup directories together with the ownership record in Custom Scenery.
Existing selections continue to use the backup folder recorded when you
applied them. Changing the setting affects new selections.
MTK records the operation before creating the staging folder in Custom Scenery.
After an interruption during preparation, restart MTK with X-Plane closed.
Recovery removes the recorded staging files and keeps the previous selection
active. If a staged file has unexpected contents, MTK preserves it and reports
the conflict. An interruption before MTK can identify a reservation may leave
a hidden .mtk-slot-*.tmp file in Custom Scenery. Recovery preserves that file
and subsequent analysis can proceed. All groups start unselected.

## Using the airport mode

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
force-restore button. Once staging is complete, an unrecognized staging file
is also retained and blocks recovery. Terminal cleanup does not change targets
that the user has edited after the operation committed.

## Storage and current qualification

Optimization, Restore and Undo restore use the same transaction system on
Windows/NTFS, macOS/APFS and Linux x64/ext4. SMB, NFS, FUSE, cloud storage,
placeholders and unknown filesystems are analysis-only. Backups and Toolkit state
must also use qualified local storage. Backups must be outside X-Plane and the
transactional state directories. MTK's standard `backups/scenery-optimizations`
folder is supported, including when it sits inside the Toolkit data folder.

Each target's bytes, last-write time, attributes and supported access metadata
are preserved. Unsupported metadata, internal links, hard links and ambiguous
paths block writes. NTFS alternate streams are rejected rather than discarded.
A moved package or retargeted root link is not adopted automatically in V1.
Linux uses the system ACL library (`libacl.so.1`) to preserve POSIX access rules.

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

For a real-airport file-lifecycle check, set
`MTK_SCENERY_AIRPORT_SOURCE` to one local airport package and run the
`SceneryRealAirportTests` filter. The test makes a full, temporary copy outside
the repository. It checks every copied file through Apply, repeated Apply,
Restore and Undo restore, then removes the copy. Original file bytes and metadata
are checked separately. No commercial assets are checked into the repository.
An optional `MTK_SCENERY_ACCEPTANCE_REPORT` must name a new file outside both
airport trees. Reopening the manager/state is a persistence check, not a simulator
restart or a visual/FPS test.

The initial MTK 0.34.0 publication was withdrawn. MTK 0.34.1 adds
native Windows/NTFS and Linux x64/ext4 transactions. Simulator checks still need
to cover service removal, car density and day/night LOD behavior. File correctness
does not establish visual acceptability or FPS gains.

The original macOS-only qualification on 2026-12-11, before withdrawal:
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

### Native file replacement

macOS and Linux atomically exchange the staged and current files, retaining the
old file for verification and recovery. Windows locks both files and their
parent directories, then moves the old file aside, installs the new file and
returns the old file to staging. Each rename refuses to overwrite an existing
name. The journal and deterministic displaced-file names allow recovery after
either intermediate step, including when apt.dat is temporarily absent.

Recovery checks the entire file vector, backup images and ownership receipt
before changing files. Unknown target, stage or displaced files are retained and
block the operation. File bytes, timestamps and supported access metadata are
verified in every direction. This protects against process interruption; it is
not a guarantee against storage hardware failure or loss of cached writes in a
power outage.

The Windows adapter also restores the original Archive attribute after renaming;
NTFS sets that bit automatically. Interrupted operations recognize only this
specific temporary difference. Changes to content, permissions, timestamps or
other attributes still block recovery. ACL comparisons preserve the owner,
group, every access rule and inheritance protection; they ignore only Windows'
auto-inheritance bookkeeping flag, which snapshot copies do not retain.

For the subsequent native-platform test results and their limits, see
[the Windows/Linux qualification record](validation/scenery-platforms-2026-12-11.md).
