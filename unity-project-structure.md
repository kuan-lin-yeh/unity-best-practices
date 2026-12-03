# Unity Project Structure — Best Practices

## Context

This document is a **reference compilation** of Unity's official guidance on Unity project
file/folder structure, plus community conventions on topics where Unity declines to prescribe.
It is adapted for **redux-unity**, which is delivered as a set of UPM (Unity Package Manager)
packages housed under `src/CoreSDK.Redux.*/` in this repository.

**Unity-official sources are authoritative; community sources are supplementary** and are flagged
as such throughout. Where the community is genuinely split, both positions are presented without
picking a side.

This document does not prescribe a project structure — it summarises *what is known* about Unity
project structure so the redux-unity layout can be reasoned about against Unity's rules and
common community practice.

Primary Unity sources:
- [Reserved folder name reference](https://docs.unity3d.com/Manual/SpecialFolders.html) (verified verbatim where quoted)
- [Asset metadata](https://docs.unity3d.com/Manual/AssetMetadata.html) (verified verbatim where quoted)
- [Package layout for UPM packages](https://docs.unity3d.com/Manual/cus-layout.html) (verified — asmdef placeholder uses `<organization-name>`)
- [Create or edit assembly definitions](https://docs.unity3d.com/Manual/cus-asmdef.html) (verified verbatim where quoted)
- [Organizing scripts into assemblies (assembly-definition-files.html)](https://docs.unity3d.com/Manual/assembly-definition-files.html) (verified verbatim for §5 rationale block)
- [`EditorBuildSettings.scenes` scripting reference](https://docs.unity3d.com/ScriptReference/EditorBuildSettings-scenes.html) (verified verbatim)
- [`upm-concepts.html`](https://docs.unity3d.com/Manual/upm-concepts.html), [`upm-embed.html`](https://docs.unity3d.com/Manual/upm-embed.html) (verified verbatim for the §2 first quote in each block)

**Pages cited but not directly fetchable** (HTTP 403 from this environment, content paraphrased
rather than quoted verbatim):
- [Best practices for organizing your Unity project](https://unity.com/how-to/organizing-your-project) — basis of §6 and parts of §7, §10
- [Naming Rules & Style Conventions for C# Scripting Code](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity) — basis of §7

**Unity-published e-book** (background reading; long-form, not quoted verbatim here):
- [Version control and project organization best practices for game developers — Unity 6 edition](https://unity.com/resources/best-practices-version-control-unity-6)

---

## 1. Reserved Folder Names (engine-defined, MUST)

Unity reserves specific folder names anywhere under `Assets/`. The semantics are baked into the
engine and asset importer — these are not style choices.

| Folder | Unity's wording | Notes |
|---|---|---|
| `Assets` | "Every Unity project has an `Assets` folder in the project root which contains the project's assets." | Root of all project-owned assets. |
| `Editor` | "Reserved for Editor scripts, which add functionality to the Unity Editor at authoring time but aren't available in Player builds at runtime." | Multiple `Editor` folders are allowed anywhere under `Assets`. |
| `Editor Default Resources` | "Reserved for asset files that Editor scripts can load on-demand using `EditorGUIUtility.Load`." | Editor-only counterpart to `Resources`. |
| `Gizmos` | "Reserved for image files used by the `Gizmos.DrawIcon` function to draw icons in a Scene view." | |
| `Plugins` | "Reserved for third-party plugins." | Required location for many native plugin types. |
| `Resources` | "Reserved for assets to load on-demand from a script at application runtime rather than creating references to assets in a scene." | Multiple `Resources` folders allowed. See §9 — avoid except for tiny startup assets. |
| `StreamingAssets` | "Reserved for asset files that should be available in their original format at runtime for streaming." | Maximum 1 folder per project; valid location is the root of `Assets` only (per the structured fields on Unity's page). |

Source: [SpecialFolders.html](https://docs.unity3d.com/Manual/SpecialFolders.html).

### Ignored / excluded patterns (MUST)

> *"During the import process, Unity ignores the following files and folders in the `Assets`
> folder and its subfolders:*
>
> - *Hidden folders.*
> - *Files and folders which start with `.`, except for those under `StreamingAssets` where this
>   pattern is not ignored.*
> - *Files and folders which end with `~`.*
> - *Files and folders named `cvs`.*
> - *Files with the extension `.tmp`."*

The `~` suffix is heavily used in UPM packages — see §4. Redux-unity adopts `Samples~/` per module
as the convention for bundling sample code that should not be imported into the host project by
default. No samples currently ship: the original ones were removed in 2026-06 as test scaffolds
without real demonstrative value, and per-assembly themed samples are planned to replace them.

---

## 2. `Assets/` vs `Packages/`

Unity treats both as project roots, but the rules differ.

> *"Once installed in a project, Unity treats package assets similarly to other assets in the
> project. The only difference is that these assets are stored inside the package folder and are
> immutable."* — [upm-concepts.html](https://docs.unity3d.com/Manual/upm-concepts.html)

| Install mode | Location | Mutability |
|---|---|---|
| Registry package | Global cache (managed by Unity) | Immutable |
| Embedded package | `Packages/<package-name>/` | Mutable |
| Local package | Any path on disk, referenced by manifest | Mutable |

> *"An embedded package is a mutable package that you store under the `Packages` directory at the
> root of a Unity project."*
>
> *"Any package that appears under your project's `Packages` folder is embedded in that project."*

→ Source: [upm-embed.html](https://docs.unity3d.com/Manual/upm-embed.html)

The Package Manager only scans the `Packages/` directory for packages — placing a UPM package
under `Assets/` will not register it with the Package Manager. (Author note; not verbatim on the
cited page.)

### Redux-unity layout note

Redux-unity packages live under `src/CoreSDK.Redux.*/` for development in this repository, but
each one carries a `package.json` and a UPM-compatible folder layout (see §4) so it can be
**consumed downstream as a UPM package** — either via a Git URL, a tarball, or a local-path
manifest reference. The in-repo `src/CoreSDK.Redux.*/` location is a development convenience; the
deliverable is the per-module UPM package.

---

## 3. `.meta` Files and Version Control (MUST)

Every asset gets a `.meta` sidecar generated by Unity. It holds the GUID that every prefab, scene,
and `[SerializeField]` reference uses to find the asset.

> *"If you move or rename an asset within the Project window, Unity automatically moves or renames
> the corresponding `.meta` file. However, if you move or rename an asset outside of Unity, you
> must move or rename the `.meta` file to match."*
>
> Consequence: for textures, *"any materials that use that texture lose their reference to that
> texture"*; for scripts, *"any GameObjects or Prefabs that have that script assigned instead have
> an unassigned script component, and lose their functionality."*

→ Source: [AssetMetadata.html](https://docs.unity3d.com/Manual/AssetMetadata.html)

For version control, the standard practice — applied across all Unity-with-VCS guides — is to
commit `Assets/`, `Packages/`, and `ProjectSettings/`, and to commit every `.meta` file alongside
its asset. A verbatim Unity Manual citation for this guidance could not be located during fact-
check; treat the rule as community-universal Unity-with-VCS practice rather than a verbatim
Unity prescription.

---

## 4. UPM Package Layout (hard spec)

For every package under `Packages/`, Unity prescribes a layout.

Required root files (per [Package layout for UPM packages](https://docs.unity3d.com/Manual/cus-layout.html)):

- `package.json` — the package manifest defining dependencies and metadata.
- `README.md`, `CHANGELOG.md`, `LICENSE.md`, `Third Party Notices.md` — conventional but expected.

Standard folders:

| Folder | Purpose |
|---|---|
| `Runtime/` | Tools and utilities used at runtime. |
| `Editor/` | Tools and utilities used in the Unity Editor. |
| `Tests/Editor/` | EditMode tests. |
| `Tests/Runtime/` | PlayMode tests. |
| `Samples~/` | Bundled samples; tilde excludes them from the asset import in registry packages. |
| `Documentation~/` | Long-form package docs; tilde-hidden. |

asmdef naming pattern shown in Unity's directory-tree diagram:

```
Runtime/         <organization-name>.<package-name>.asmdef
Editor/          <organization-name>.<package-name>.Editor.asmdef
Tests/Editor/    <organization-name>.<package-name>.Editor.Tests.asmdef
Tests/Runtime/   <organization-name>.<package-name>.Tests.asmdef
```

The Tests/Runtime asmdef carries the `.Tests` suffix only — not `.Runtime.Tests`. This is Unity's
exact convention on the page.

The `.meta` files for the `Editor/`, `Runtime/`, and `Tests/` folders and their contents must be
included for the asmdefs to function (`.meta`-file mechanism described in §3, not stated verbatim
on the cited cus-layout page).

---

## 5. Assembly Definitions (SHOULD)

Package-side rule (MUST for packages):

> *"When you start developing your package, you need only one assembly definition per package
> folder that contains code (`Editor`, `Runtime`, `Tests/Editor`, `Tests/Runtime`)."*

→ Source: [cus-asmdef.html](https://docs.unity3d.com/Manual/cus-asmdef.html)

Dependency rule (MUST):

> *"If the code in your `Editor` folder depends on runtime code, then you need to add a reference
> from the `Editor` assembly definition to the `Runtime` assembly definition."* Runtime code
> cannot reference Editor code.

→ Source: [cus-asmdef.html](https://docs.unity3d.com/Manual/cus-asmdef.html)

Rationale (Unity, verbatim):

> *"Assemblies help you think clearly about the architecture of your code and about managing
> dependencies. By exercising fine-grained control over references, you can reduce unnecessary
> recompilation time and make your code easier to debug."*

→ Source: [assembly-definition-files.html](https://docs.unity3d.com/Manual/assembly-definition-files.html)

### Consistency advice (not verbatim-sourced)

Unity-with-asmdef projects are widely advised to apply assembly definitions to all code, not just
parts of it: when a custom asmdef exists, Unity's predefined assemblies depend on it, so a change
to a script in a predefined assembly still triggers a recompilation cascade across everything.
This guidance is repeated across community write-ups; a verbatim Unity Manual source could not
be located during fact-check.

### Granularity — debated

Per-feature vs per-package asmdef granularity is **not** prescribed by Unity. Community discussion
([Coffee Brain Games — Reducing Compile Time in Unity](https://coffeebraingames.wordpress.com/2018/01/21/reducing-compile-time-in-unity-using-assembly-definition-files/),
multiple Medium write-ups) splits between two positions:

- **Per-feature asmdef** — finest control over recompilation; risks dependency tangling.
- **One asmdef per package or large layer** — simpler structure, but a small edit recompiles more.

There is no community consensus, and over-splitting has been observed to *increase* compile time
in some teams because asmdef metadata processing dominates for very small assemblies.

Redux-unity sits at **one runtime asmdef per module** (six modules), with separate Editor,
Tests/Editor and Bootstrap asmdefs where present — neither extreme. This matches Unity's own package-side MUST.

---

## 6. Top-Level Folder Organisation

Unity's published *"Best practices for organizing your Unity project"* article ([unity.com/how-to/organizing-your-project](https://unity.com/how-to/organizing-your-project))
makes the following points. **The unity.com host returns HTTP 403 to direct fetch attempts**, so
the text below is paraphrased from secondary references rather than quoted verbatim from the
page; the URL is given for reader follow-up.

- Unity does **not** prescribe a fixed folder structure. The Hub's Template and Starter projects
  split sub-folders by asset type, which the article presents as an example rather than a mandate.
- Document the naming conventions and folder structure your project adopts — a written style
  guide or project template makes files easier to locate.
- Avoid creating extra folders at the project's root level (outside `Assets/`, `Packages/`,
  `ProjectSettings/`) unless absolutely necessary.
- Keep project-owned assets separate from third-party imports.
- Avoid empty folders — version-control systems handle empty directories inconsistently.

### Type-based vs feature-based — debated in the community

Unity explicitly declines to prescribe one or the other. Community guides split sharply:

| Camp | Pattern | Cited example |
|---|---|---|
| Type-based | `Scenes/`, `Prefabs/`, `Materials/`, `Textures/`, `Scripts/` | Unity Hub templates; [stillwwater/UnityStyleGuide](https://github.com/stillwwater/UnityStyleGuide) |
| Feature-based | `Player/`, `Enemy/`, `UI/Shop/` containing all asset types per feature | [justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide) (Unity port of the Allar/Unreal guide) |
| Hybrid | Feature-based root, type sub-folders inside each feature | [timdhoffmann/unity-project-style-guide](https://github.com/timdhoffmann/unity-project-style-guide) |

Tradeoffs:

- **Type-based** matches Unity's own templates and aligns with how DCC tools (Maya, Blender) and
  artists organise outputs. Drawback: deleting or moving a feature touches many folders, and
  related assets live far apart in the Project window.
- **Feature-based** simplifies feature deletion and ownership ("this folder is the X system").
  Drawback: deep nesting; unfamiliar to artists accustomed to type folders; per-feature folders
  duplicate the type hierarchy internally.
- **Hybrid** combines both axes but doubles the cognitive overhead of "where does this go?"

Across all guides reviewed, the **only universal advice** is *"pick one early, document it, and
don't reorganise mid-production."*

Redux-unity is a code-only library and so the debate above mostly does not apply. Its layout is
**module-based**: `src/CoreSDK.Redux.<Sub>/`, one folder per UPM package. This is the natural
shape for a package collection and matches Unity's package-layout spec (§4).

### `_Project/` underscore-prefix root (community convention)

Community style guides commonly recommend prefixing the project-owned content folder with `_`
(`_Project/`, `_Game/`, `_<Codename>/`, or `!ProjectName/`) so it sorts above third-party
asset-store imports in the Project window. **Unity does not prescribe this.** The convention
exists because:

- Asset Store imports default to `Assets/<VendorName>/`, scattering through the alphabetic sort.
- A pinned-to-top project folder makes it obvious which assets the team owns vs. which came from
  imports.

Trade-off: the underscore is non-standard and may surprise developers used to Unity templates.

Redux-unity does not use this convention — it hosts package source under `src/CoreSDK.Redux.*/`,
not a downstream game project with an `Assets/` root that would import from the Asset Store
alongside project-owned content, so there is no top-level asset folder to prefix.

---

## 7. Naming Conventions

### Unity-official guidance

Unity's *"Organizing your Project"* article (same 403-blocked URL as §6) advises against spaces
in file and folder names — Unity's command-line tools have issues with paths that contain spaces.
CamelCase is the suggested alternative. Paraphrased; not verifiable verbatim against the
unity.com page.

For C# code naming, Unity publishes [Naming Rules & Style Conventions for C# Scripting Code](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity)
(also unity.com, also 403-blocked to direct fetch). Per secondary references the guidance is:

- Public fields: PascalCase.
- Private fields: camelCase. Optional Hungarian-style prefixes `m_` / `k_` / `s_` for member,
  constant, and static; *or* use `this.` to distinguish.

**No official Unity guidance located** on PascalCase vs camelCase for **folder names**
specifically. Unity Hub templates ship PascalCase (`Runtime`, `Editor`, `Tests/Editor`, `Plugins`).

### Asset naming — debated

Two community camps:

- **Type-prefix system** (Unreal-derived): `T_Texture`, `M_Material`, `SM_StaticMesh`,
  `SK_SkeletalMesh`, `PS_Particle`, `A_Audio`. Format: `Prefix_BaseName_Variant_Suffix`. Codified
  in [justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide),
  upstream from the Unreal "Allar style guide".
- **Descriptive grouping, no type prefix**: `weapon_miniGun`, `vehicle_truck_damaged`. Used by
  [stillwwater/UnityStyleGuide](https://github.com/stillwwater/UnityStyleGuide).

**Unity does not prescribe either.** Universal sub-rules across all guides:

- No spaces.
- Pick PascalCase or snake_case and don't mix.
- Put the most-specific descriptor on the left (`DarkVampire`, not `VampireDark`) so related
  assets sort together.

---

## 8. Scene Organisation

Unity tracks the scene list at `ProjectSettings/EditorBuildSettings.asset`. The
`EditorBuildSettings.scenes` property is described as:

> *"The list of scenes in the active platform profile or build profile to be included in the
> build."*

→ Source: [EditorBuildSettings.scenes scripting reference](https://docs.unity3d.com/ScriptReference/EditorBuildSettings-scenes.html)

**No official Unity guidance found** on a prescribed `Scenes/` folder layout.

Community patterns the major guides converge on:

- **Bootstrap scene** (community term for an entry/loader scene) containing only a loader +
  persistent managers (`DontDestroyOnLoad`). All other scenes are loaded from it.
- **Additive scene loading** (`SceneManager.LoadSceneAsync` with `LoadSceneMode.Additive`) for UI
  overlays and persistent systems that should outlive scene transitions.
- **Async loading only** for transitions (`LoadSceneAsync`), never the blocking `LoadScene`,
  to avoid main-thread stalls on large scenes.
- **One purpose per scene**; resist mega-scenes that mix gameplay and management logic.

Folder layout itself is **weak consensus** — `Scenes/Bootstrap.unity`, `Scenes/MainMenu.unity`,
or grouped as `Scenes/Levels/Level1.unity` — pick what fits and document.

Redux-unity currently ships no scenes at all. When the planned per-assembly samples are added,
their scenes will live under each module's `Samples~/` folder and stay unloaded outside the
sample import.

---

## 9. `Resources/` — Avoid Except for Tiny Startup Assets

Unity-side definition:

> *"Reserved for assets to load on-demand from a script at application runtime rather than
> creating references to assets in a scene."*

The community consensus across Unity Discussions threads ([Why have both Resources and
Addressables?](https://discussions.unity.com/t/why-have-both-resources-and-addressables/938769),
[Refactoring out Addressables & Resource Folder](https://discussions.unity.com/t/refactoring-out-addressables-resource-folder-what-is-the-best-substitute/889594))
is essentially universal: avoid `Resources/` for non-trivial sets because

- Every `Resources/` asset goes into the build whether referenced or not — bloats build size.
- Unity builds an in-memory index proportional to the asset count, costing measurable seconds at
  app startup on low-end mobile hardware once the count reaches ~10k.
- No per-platform delivery, no incremental updates.

Recommended replacements:

- **Direct asset references** for anything that fits in a scene.
- **[Addressables](https://docs.unity3d.com/Packages/com.unity.addressables@latest/)** for large
  or remote asset sets.

Acceptable `Resources/` use cases: third-party-required settings assets, very small startup-only
data that must be loadable before scene activation.

Redux-unity does not use `Resources/` anywhere — it ships no runtime asset bundles, only C# code.

---

## 10. Third-Party / Vendor Isolation

Unity advises keeping project-owned assets separate from third-party imports (paraphrased from
[unity.com/how-to/organizing-your-project](https://unity.com/how-to/organizing-your-project) —
same 403-blocked page as §6 and §7).

The default Unity import location for Asset Store packages is the package's own subfolder under
`Assets/`. Two community-converged rules:

1. **Do not modify imported third-party files in place** — you cannot re-import the package
   without losing changes. If you must adapt third-party code, wrap it in your own type or
   duplicate the file into your own folder before editing.
2. **Keep third-party imports out of your project-owned folder** so a "delete all my game's
   assets" operation does not also wipe third-party content.

`Plugins/` is engine-reserved and must stay at `Assets/Plugins/` for native-plugin discovery.

Community style guides commonly suggest one of:

- Leave third-party imports at their default `Assets/<VendorName>/` locations.
- Move them under a single `Assets/Plugins/ThirdParty/` (or `_ThirdParty/`) bucket.

Either works; the requirement is that the project-owned root and the third-party bucket be
disjoint.

Redux-unity is itself the kind of package that a downstream Unity project would treat as
third-party. As a deliverable, it must therefore obey the same rules it would impose: every
asset under `src/CoreSDK.Redux.*/` is internal to that package, and downstream consumers
should never need to edit those files in place (and would lose their edits on package re-import
if they did).

---

## 11. Anti-Patterns (community consensus)

| Pattern | Why it's harmful |
|---|---|
| Renaming or moving files outside the Editor without their `.meta` | Breaks GUID references; prefabs and scenes drop the reference silently. |
| `Shared/`, `Common/`, `Utils/`, `Helpers/` catch-all folders | Become unbounded over time; no meaningful boundary for what belongs inside. |
| Editing third-party plugin source in place | Re-import wipes the edit; no upgrade path. |
| `Assets/Scripts/` mega-folder named `Managers`, `Systems`, `Old`, `DoNotDelete` | Pure organisational debt; every project that adopts this regrets it. |
| Spaces in file or folder names | Breaks Unity's CLI tools. |
| Empty folders committed to VCS | Unity-generated `.meta` files for empty folders cause noise; some VCS workflows drop the folders silently. |
| `Resources/` for large or mostly-cold assets | Build-size bloat + startup cost — §9. |
| Mid-production reorganisation | Universal warning across guides: rename churn breaks references and stalls the team. Pick conventions early. |

---

## Summary

**MUST (Unity-defined behaviour):**
- Reserved folder names mean what Unity says they mean (§1).
- `Packages/` is for embedded/local packages — never put a UPM package under `Assets/` for
  Package-Manager registration (§2).
- Commit `.meta` files; pair every move/rename with its sidecar (§3).
- UPM package layout follows the spec: `Runtime/`, `Editor/`, `Tests/`, `package.json`, asmdef
  naming pattern (§4).

**SHOULD (Unity-recommended):**
- All-or-nothing asmdefs; one per code folder in packages; Editor → Runtime references only (§5).
- No spaces in file or folder names; document the conventions chosen (§7).
- Avoid extra folders at the project root; isolate third-party from project-owned assets (§6, §10).

**Debated in the community (no consensus):**
- Type-based vs feature-based asset-folder organisation (§6).
- `_Project/` (or `_Game/`, `_<Codename>/`) underscore-prefix root vs unprefixed (§6).
- Asset-name prefix system (`T_`, `M_`, `SM_`…) vs descriptive grouping (§7).
- asmdef granularity beyond the Runtime/Editor minimum (§5).
- `Scenes/` folder sub-organisation (§8).

**Universal community consensus (not Unity-prescribed):**
- Avoid `Resources/` for non-trivial asset sets (§9).
- Bootstrap-scene + additive-load + async-only transitions (§8).
- Never modify third-party files in place (§10).
- Anti-patterns in §11.
