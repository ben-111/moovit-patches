# Moovit Patches

Community patches for Moovit, compatible with Morphe. The supported Moovit
version is **5.192.0.1773** (`com.tranzmate`).

## Use with Morphe Manager

In **Patch sources → + → Remote**, enter `https://github.com/ben-111/moovit-patches`
or use the button below. Enable Expert mode to choose the patches you want.
The **Change package name** patch defaults to `com.tranzmate.morphe`.

<a href="https://morphe.software/add-source?github=ben-111/moovit-patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="40">
</a>

<!-- PATCHES_START -->
> **[v1.0.0-dev.1](https://github.com/ben-111/moovit-patches/releases/tag/v1.0.0-dev.1)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`dev`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**11 patches** across **1 app**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Full details](PATCHES.md)

| # | App | Patches | Version | Package |
|---|---|---|---|---|
| 1 | [**Moovit**](PATCHES.md#moovit-comtranzmate) | 11 | `5.192.0.1773` | [`com.tranzmate`](https://play.google.com/store/apps/details?id=com.tranzmate) |
<!-- PATCHES_END -->

## Build locally

Run `./gradlew :patches:buildAndroid` with JDK 21. Import the resulting
`.mpp` from `patches/build/libs/` as a local patch source in Morphe Manager,
or pass it to Morphe Desktop.

The patches were ported from the ReVanced `moovit-patches` branch at
`28a35ac92`. The build uses the [Morphe patches template](https://github.com/MorpheApp/morphe-patches-template).

[GPLv3 license](LICENSE) · [Notices](NOTICE)
