# Content Package Catalog

The catalog is maintained in the private source repository and mirrored here
for users of the X-Plane 737NG Maintenance Toolkit. Package payloads and their manifests
remain in their owning repositories and GitHub Releases.

The catalog is deliberately independent from Toolkit application releases:

- `content-package-catalog.json` contains the current package entries.
- `content-package-catalog.schema.json` documents the supported catalog schema versions.
- immutable `catalog-v<catalogVersion>` GitHub Releases publish both files.
- the Toolkit validates a remote catalog before caching or using it.
- the last valid saved online catalog is the fallback if the network fails.
- no catalog is embedded in the application.

Schema 2 adds `ownershipPolicies` for aircraft patches. Package IDs, reserved
markers, standalone receipts and payload paths are catalog data. The Core has
no patch-specific ownership registry. Each patch source needs a matching policy;
group members refer to that source's package and module IDs. Non-patch entries
do not need a policy.

A policy can exist without a download entry. Adding a policy does not publish
a patch. Package discovery requires an explicit entry and a catalog release.

Current clients require a valid online or saved catalog with ownership checks.
Without one, aircraft updates and patch writes stay blocked. Older clients may
have bundled catalogs and cannot gain protections their Core does not implement;
the published minimum Toolkit version prevents them from using newer contracts.

Do not replace an existing catalog release. Raise `catalogVersion`, validate the
catalog, and publish a new `catalog-v*` release. This needs no new app build unless
the contract requires functionality not supported by the released Toolkit.

### Historical managed patch originals (Toolkit 0.35.0+)

A copied-patch recovery recipe can declare `historicalPreimages`. Each entry
names an immutable `approvalId` and the subset of its `modules` to replay from
the verified original aircraft archive. The approval must be pinned, approved
for the same group, aircraft baseline, runtime and platforms. An entry can
represent an earlier standalone or managed patch combination recorded as the
original of a later MTK group. The same predecessor can be reused for other
approved current selections on that baseline and runtime.

MTK requires complete current-image reconstruction, consistent owner records,
and one complete predecessor image matching all recorded originals and their
verified backups. It preserves the previous history for Undo. Adding a
historical selection does not authorize unknown edits or independent standalone
ownership. Before publishing, reproduce the reported backup hashes using the
original aircraft archive and the pinned packages, and exercise recovery,
restart, Restore and Undo in the regression suite. Further verified historical
selections can be published through the catalog alone.

Maintain these recipes in `aircraft-compatibility-baseline.json`, advance its
catalog version, and regenerate `content-package-catalog.next.json` with
`python3 tools/materialize_compatibility_catalog.py`. The `--check` option
verifies that the candidate matches the reviewed seed before publication.
Publish MTK 0.35.0 before promoting catalog 2.0.21, which requires that
application version.

## Maintaining ownership policies

For a new patch, record its package/repository identity, products, module IDs and
all target paths. Then declare the filenames or marker namespace that distinguish
its output, including its independent installer's state files. Restrict known
original and result hashes to the exact files they describe. Identical output
hashes help recognize a patch; they do not authorize adoption.

Use an exact path, one wildcard in a filename, or `directory/**` for a flat
exclusive directory. A flat scope must have no subdirectories, symlinks or case
collisions. Reserve the full filename family for companion payloads, including
unexpected extensions. Namespace declarations list exact begin/end pairs and
any permitted non-marker comments; unknown, duplicate and broken blocks stop
the operation.

`originalFiles` describes recognized original files, including explicitly retired
inputs in a managed scope. `resultFiles` recognizes whole-file patch outputs.
Neither grants ownership. Keep recovery instructions short and specific, and
link the patch's own documentation. Standalone installation remains supported;
automatic transfer of its backups into MTK is a separate feature.

For the lifecycle and review matrix, see
[PATCH_INTEROPERABILITY.md](../docs/PATCH_INTEROPERABILITY.md).

Adding a package repository does not publish it in the Toolkit. A package is
visible only after an explicit catalog change, review, version increment and
catalog release. Catalog 1.13.0 adds one optional Intentional Fixes selection
to the LevelUp group and a Zibo group with no required patches. It requires
Toolkit 0.21.1 for the exact-text insertion handling used by the package.
Catalog 1.14.0 adds LevelUp GSE as an optional LevelUp group module from its
regular 0.2.0 release. Its schema-4 managed scopes require Toolkit 0.19.0 or
newer; the existing catalog minimum remains 0.21.1. Equipment positions still
need simulator feedback across all five variants.
Catalog 1.15.0 adds VREF tables (Beta) as an optional, initially unselected
module for Zibo and LevelUp, before Intentional Fixes. It requires Toolkit
0.21.2 for the schema-3 loader migration used by VREF 0.1.0-beta.1. The source
uses a regular GitHub release for discovery through `releases/latest`; its
version, display name and description identify it as Beta. Simulator
validation remains open.
Catalog 1.12.0 offers the Tablet Performance Calculator to
compatible Zibo installations as well as LevelUp, using package v0.1.7.
Catalog 1.11.0 enables the same-path XLua 2 opt4 prerelease on
the Optimized XLua beta channel while Stable continues to resolve XLua
1.3.7r5. Its schema-3 replacement contract requires Toolkit 0.18.0. The LevelUp group
keeps VNAV, FANS CDU and Weight & Balance required; Calculator, AUTO JETWAY,
CPDLC FANS PAGES, VREF tables (Beta), Intentional Fixes and LevelUp GSE are optional. See
`../docs/CATALOG_GROUPS.md`.

Optional livery entries use category `livery` and distribution kind
`gitHubLiveryRelease`. Their release manifest uses schema 1 and package type
`livery`; the declared ZIP root and target directory must match. Livery support
is backward compatible because existing catalog entries require no new fields.

## Publishing

1. Update `content-package-catalog.json` and increment `catalogVersion`.
2. Keep `minimumToolkitVersion` at the oldest Toolkit version that supports
   every declared package contract.
3. Run the complete test suite.
4. Push the reviewed change.
5. Run the `Content Catalog` workflow with the matching catalog version, or
   push the matching `catalog-v<catalogVersion>` tag.

Catalog releases are created with `--latest=false`, so `releases/latest`
continues to identify the current VeloPack application release.
