# Unity package samples — authoring best practices

Unity's own published guidance for including **samples** in a Unity Package Manager (UPM)
package. It exists so skills, depth docs, and AI sample-generation can cite one place instead
of re-deriving the rules. Applies to every UPM package this repo ships
(`com.coresdk.redux`, `com.coresdk.redux-thunk`, …) when adding or revising a sample.

This doc holds **Unity-official guidance only**. The project's own sample conventions —
one asmdef per sample, committing `.meta` files, the IMGUI-driver / shared-RPG-vocabulary
style, the sample-compile rot gate, and the per-sample README structure — are out of scope
here; see [§6](#6-what-this-doc-does-not-cover) for the cross-links. For where `Samples~/`
sits in the wider package and asset layout, see
[`unity-project-structure.md`](unity-project-structure.md) §1, §4, §8 and [`unity-project-structure.md`](unity-project-structure.md) §1.

> Quotes below are reproduced from the linked official pages and attributed to their source.
> They were fetched and verified against the live pages on 2026-06-15. Deep doc URLs drift —
> if a link 404s or the wording no longer matches, re-fetch the page and refresh both the
> quote and the link (per [doc-accuracy.md](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)).

**Sources.**

- Unity Manual, "Creating samples for packages" — <https://docs.unity3d.com/Manual/cus-samples.html>
- Unity Manual, "Package layout" — <https://docs.unity3d.com/Manual/cus-layout.html>
- Unity Manual, "Package manifest" (`package.json` reference) — <https://docs.unity3d.com/Manual/upm-manifestPkg.html>

---

## 1. Samples live in a `Samples~` folder

A package author can ship runnable samples alongside the package code. From "Creating samples
for packages":

> "You can create samples to include in a Unity Package Manager (UPM) package you develop."

The folder name carries a trailing tilde (`Samples~`) in distributed packages. The tilde is a
Unity reserved suffix that hides the folder from the **Project** window, so the sample is not
imported into the host project automatically. Unity applies the tilde for you at export time —
from the same page:

> "During the export process, Unity will rename the `Samples` folder to `Samples~`
> automatically so that it's hidden in the `Packages` folder of the **Project** window."

So the folder is named `Samples` while you author the package with the *Create package*
workflow, and becomes `Samples~` once the package is exported or installed from a registry.
(For this repo's `Samples~/` folder convention, see
[`unity-project-structure.md`](unity-project-structure.md) §1.)

## 2. Register each sample in the `samples` manifest field

A sample only appears in the Package Manager UI once it is listed in the package's
`package.json`. The "Package manifest" reference describes the field:

> "List of samples included in the package. Each sample has a display name, a description, and
> the path to the sample folder starting at the `Samples~` folder"

Each entry has three fields. From "Creating samples for packages":

- `displayName` — "The name of the sample as it appears in the package details panel of the
  Package Manager window."
- `description` — "A brief description of what the sample demonstrates or contains."
- `path` — "The path to the sample's folder, starting with `Samples`."

Example, verbatim from "Creating samples for packages":

```json
{
    "samples": [
        {
            "displayName": "HDRP Shaders",
            "description": "Contains sample shaders for the High Definition render pipeline",
            "path": "Samples/SamplesHDRP"
        },
        {
            "displayName": "Standard RP Shaders",
            "description": "Contains sample shaders for the Standard render pipeline",
            "path": "Samples/SamplesStandard"
        },
        {
            "displayName": "URP Shaders",
            "description": "Contains sample shaders for the Universal render pipeline",
            "path": "Samples/SamplesUniversalRP"
        }
    ]
}
```

## 3. The `path` prefix — a documented inconsistency between two Unity pages

The two official pages disagree on whether `path` begins with `Samples` or `Samples~`, and
this is worth recording because it is easy to "fix" the wrong one:

- "Creating samples for packages" uses **`Samples`** — the field is described as "starting
  with `Samples`", and the example value is `"path": "Samples/SamplesHDRP"`.
- The "Package manifest" reference uses **`Samples~`** — "starting at the `Samples~` folder",
  with the shape `"path": "Samples~/<sample-subfolder>"`.

The two forms map to the two authoring workflows, and the source is explicit about the
*Create package* case: keep the manifest `path` pointing to `Samples` (no tilde) and do not
adjust it for export — Unity renames the folder to `Samples~` and the Package Manager
resolves the path. From "Creating samples for packages":

> "Don't append a trailing tilde (`~`)."

The same page notes that you do not need to adjust the manifest path after export — the
Package Manager resolves it (paraphrased from "Creating samples for packages"; the verbatim
instruction above is the load-bearing part). The `Samples~/<sample-subfolder>` form shown in
the "Package manifest" reference applies to package sources that already carry the tilde'd
folder on disk (for example a package installed from a registry or Git). **Rule of thumb:**
under the *Create package* workflow, author with the un-tilde'd `Samples/<sub>` path and let
Unity handle the rename; use the `Samples~/<sub>` form only when the package source you are
editing already has the tilde'd folder. Either way, do **not** rewrite a working `path` just
to chase the export-time rename. For this repo's `Samples~/` folder convention, see
[`unity-project-structure.md`](unity-project-structure.md) §1.

## 4. Where the samples folder sits in the package layout

Unity's documented package layout places the samples folder at the package root, beside the
code and documentation folders — i.e. `Runtime/`, `Editor/`, `Tests/`, `Documentation~/`, and
`Samples~/` are siblings under `<package-root>/`, with `package.json` and the `README` /
`CHANGELOG` / license files at the top (per "Package layout",
<https://docs.unity3d.com/Manual/cus-layout.html>). As with `Samples~`, the `Documentation~`
folder takes the tilde in distributed packages and is created without it by the *Create
package* workflow. The full layout, reserved-folder rules, and this repo's per-module shape
are documented in [`unity-project-structure.md`](unity-project-structure.md) §1 and §4.

## 5. Import behaviour

Samples are imported on demand, one at a time. From "Creating samples for packages":

> "When you open the Package Manager window and select a package containing samples, an
> **Import** button appears in the package's details panel for each sample in the package."

> "When you select **Import**, the Package Manager copies the whole subfolder structure for
> that sample under the project's `Assets` folder."

So each sample is imported independently, as a copy of its own subfolder placed under the
project's `Assets` folder. Unity's guidance documents this mechanism; it does not prescribe
how a sample must be structured beyond it. The design expectations this repo places on a
sample that follow from the copy-on-import model — that each is **self-contained** (no
dependency on a sibling sample or package-internal test code, since only the selected
subfolder is copied) and **runnable immediately after import** — are project conventions,
not Unity-official requirements; see [§6](#6-what-this-doc-does-not-cover).

## 6. What this doc does not cover

The following are **project conventions**, not Unity-official guidance, and live elsewhere so
this doc stays a clean external reference (per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md)):

- Package and asset layout, reserved folders, `Samples~/` placement, asmdef boundary rules →
  [`unity-project-structure.md`](unity-project-structure.md).
- The self-contained / runnable-on-import design expectations, one assembly definition per
  sample, committing `.meta` files for every sample asset, the IMGUI-driver style, shared RPG
  vocabulary, the per-sample README structure, and the sample-compile rot gate → the
  core-package samples design spec under `docs/superpowers/specs/` (the current design record
  for this repo's first sample set).
- GUID preservation when moving sample scripts referenced by scenes/prefabs →
  [`unity-script-guid-migration.md`](unity-script-guid-migration.md).
