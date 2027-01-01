# X-Plane 737NG Maintenance Toolkit

[![GitHub Release](https://img.shields.io/github/v/release/wahltho/xplane-737ng-maintenance-toolkit)](https://github.com/wahltho/xplane-737ng-maintenance-toolkit/releases/latest)

Download and support repository for the X-Plane 737NG Maintenance Toolkit.
The Toolkit manages aircraft updates, optional patches and components for
supported Zibo and LevelUp installations. Development and builds are maintained
in a separate private repository.

The experimental [Scenery tab](docs/SCENERY_OPTIMIZATION.md) offers airport
optimizations on local Windows/NTFS, macOS/APFS and Linux x64/ext4 storage.
On Windows/NTFS and macOS/APFS it also supports visibility distances for
houses and apartment buildings in simHeaven X-WORLD Pro 1.4. Both modes
provide verified backups, Restore and Undo restore.

- [Download the latest release](https://github.com/wahltho/xplane-737ng-maintenance-toolkit/releases/latest)
- [Installation and user manual](docs/USER_MANUAL.md)
- [Discord support](https://discord.gg/ySS88PMuyC)
- [X-Plane.org download page and comments](https://forums.x-plane.org/files/file/101018-x-plane-737ng-maintenance-toolkit/)
- [Report an issue](https://github.com/wahltho/xplane-737ng-maintenance-toolkit/issues)

## Installation and updates

Choose the installer or portable package for your operating system. macOS
packages are available for Apple silicon and Intel. Existing managed Toolkit
installations can use the integrated application update function.

MTK 0.35.0 extends catalog-driven recovery for historical Zibo and LevelUp
maintenance installations. Additional verified earlier patch combinations can
now be supported through catalog updates, helping users maintain their existing
aircraft without reinstalling. Use **Settings → Check for Toolkit updates now**,
then run the maintenance group Update. When offered, choose **Check files** and
**Repair history**, then run Update again. For a manually installed optimized
XLua runtime, open **Check and repair aircraft files** on Start and choose
**Recover maintenance installation**. Recovery preserves verified backups and
provides Undo.

The public release address and filenames remain the same. Catalog releases
are published separately as `catalog-v*`; a catalog update does not require a
new Toolkit application release.

## Independence and support

MTK is an independent project by wahltho. It is not an official
Laminar Research, Zibo or LevelUp product. Please direct Toolkit and independent
patch questions to the support links above, rather than official aircraft
support channels.

## License

Personal, non-commercial use of official releases is permitted under
[LICENSE](LICENSE). Publishing or redistributing modified or unmodified
versions requires prior written permission. Third-party components retain
their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
