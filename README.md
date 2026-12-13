# PlusLib — SystoleOS fork

This is **not** the official PlusLib repository.  It is the [SystoleOS](https://github.com/SystoleOS/guix-systole) fork of [PlusToolkit/PlusLib](https://github.com/PlusToolkit/PlusLib), the Plus toolkit library for data acquisition in image-guided interventions.

SystoleOS packages PlusLib in the [guix-systole](https://github.com/SystoleOS/guix-systole) Guix channel.  This fork is where the patches the channel applies are kept as git commits, on top of the exact upstream commit the package builds, so that they can be reviewed, rebased onto new upstream versions and contributed back upstream.

## Branches

| Branch | On top of (upstream) | guix-systole package | Vendored as |
|---|---|---|---|
| [`Systole-patches`](https://github.com/SystoleOS/PlusLib/tree/Systole-patches) | `0c75fc06b0` | `pluslib` | `systole/systole/packages/patches/plustoolkit/` |

Branches under `archive/` are superseded patch branches, kept for their history.  Other branches come from upstream.

## Changing a patch

guix-systole does not fetch from this fork: it vendors the patches.  A patch branch is always the upstream commit plus exactly the vendored patches, so to change one:

1. commit on (or rebase) the patch branch;
2. regenerate the vendored series from it, e.g. `git format-patch --zero-commit --no-signature -o <guix-systole>/<dir> <upstream-commit>..<branch>`;
3. build the package and send the change to guix-systole.

## Contributing

Changes that make sense for everyone belong upstream: open them against [PlusToolkit/PlusLib](https://github.com/PlusToolkit/PlusLib).  Issues with the SystoleOS packaging go to [guix-systole](https://github.com/SystoleOS/guix-systole/issues).
