# Unity Project Structure — Best Practices

A reference compilation of Unity's official guidance on project file/folder structure, UPM package layout, and assembly definitions, plus community consensus on topics where Unity declines to prescribe. Per [doc-accuracy.md §8](https://github.com/kuan-lin-yeh/ai-docs-best-practices/blob/main/doc-accuracy.md), this document holds only external Unity guidance and community consensus; project-specific package layouts belong in the adopting repository's own docs.

**Unity-official sources are authoritative; community sources are supplementary** and are flagged as such throughout. Where the community is split, both positions are presented without picking a side.

**Primary Unity sources:**
- [Reserved folder name reference](https://docs.unity3d.com/Manual/SpecialFolders.html) (verified verbatim where quoted)
- [Asset metadata](https://docs.unity3d.com/Manual/AssetMetadata.html) (verified verbatim where quoted)
- [Package layout for UPM packages](https://docs.unity3d.com/Manual/cus-layout.html) (verified — asmdef placeholder uses `<organization-name>`)
- [Create or edit assembly definitions](https://docs.unity3d.com/Manual/cus-asmdef.html) (verified verbatim where quoted)
- [Organizing scripts into assemblies](https://docs.unity3d.com/Manual/assembly-definition-files.html) (verified verbatim for §5 rationale block)
- [`EditorBuildSettings.scenes` scripting reference](https://docs.unity3d.com/ScriptReference/EditorBuildSettings-scenes.html) (verified verbatim)
- [`upm-concepts.html`](https://docs.unity3d.com/Manual/upm-concepts.html), [`upm-embed.html`](https://docs.unity3d.com/Manual/upm-embed.html) (verified verbatim for §2)

**Pages cited but not directly fetchable** (HTTP 403 from this environment; content paraphrased rather than quoted verbatim):
- [Best practices for organizing your Unity project](https://unity.com/how-to/organizing-your-project) — basis of §6 and parts of §7, §10
- [Naming Rules & Style Conventions for C# Scripting Code](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity) — basis of §7

**Unity-published e-book** (background reading; not quoted verbatim):
- [Version control and project organization best practices for game developers — Unity 6 edition](https://unity.com/resources/best-practices-version-control-unity-6)

---

## 1. Reserved Folder Names (engine-defined, MUST)

Unity reserves specific folder names anywhere under `Assets/`. The semantics are baked into the engine and asset importer.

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

> *"During the import process, Unity ignores the following files and folders in the `Assets` folder and its subfolders:*
>
> - *Hidden folders.*
> - *Files and folders which start with `.`, except for those under `StreamingAssets` where this pattern is not ignored.*
> - *Files and folders which end with `~`.*
> - *Files and folders named `cvs`.*
> - *Files with the extension `.tmp`."*

---

## 2. `Assets/` vs `Packages/`

Unity treats both as project roots, but the rules differ.

> *"Once installed in a project, Unity treats package assets similarly to other assets in the project. The only difference is that these assets are stored inside the package folder and are immutable."* — [upm-concepts.html](https://docs.unity3d.com/Manual/upm-concepts.html)

| Install mode | Location | Mutability |
|---|---|---|
| Registry package | Global cache (managed by Unity) | Immutable |
| Embedded package | `Packages/<package-name>/` | Mutable |
| Local package | Any path on disk, referenced by manifest | Mutable |

> *"An embedded package is a mutable package that you store under the `Packages` directory at the root of a Unity project."*
>
> *"Any package that appears under your project's `Packages` folder is embedded in that project."*

→ Source: [upm-embed.html](https://docs.unity3d.com/Manual/upm-embed.html)

The Package Manager only scans the `Packages/` directory for packages — placing a UPM package under `Assets/` will not register it with the Package Manager. (Author note; not verbatim on the cited page.)

---

## 3. `.meta` Files and Version Control (MUST)

Every asset gets a `.meta` sidecar generated by Unity. It holds the GUID that every prefab, scene, and `[SerializeField]` reference uses to find the asset.

> *"If you move or rename an asset within the Project window, Unity automatically moves or renames the corresponding `.meta` file. However, if you move or rename an asset outside of Unity, you must move or rename the `.meta` file to match."*
>
> Consequence: for textures, *"any materials that use that texture lose their reference to that texture"*; for scripts, *"any GameObjects or Prefabs that have that script assigned instead have an unassigned script component, and lose their functionality."*

→ Source: [AssetMetadata.html](https://docs.unity3d.com/Manual/AssetMetadata.html)

For version control, standard practice across Unity-with-VCS guides is to commit `Assets/`, `Packages/`, and `ProjectSettings/`, and to commit every `.meta` file alongside its asset. (Treat as community-universal Unity-with-VCS practice; a verbatim Unity Manual citation was not located.)

---

## 4. UPM Package Layout (hard spec)

For every package under `Packages/`, Unity prescribes a layout (per [Package layout for UPM packages](https://docs.unity3d.com/Manual/cus-layout.html)):

Required / expected root files:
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

The `Tests/Runtime/` asmdef carries the `.Tests` suffix only — not `.Runtime.Tests`. The `.meta` files for `Editor/`, `Runtime/`, and `Tests/` and their contents must be included for the asmdefs to function.

---

## 5. Assembly Definitions (SHOULD)

Package-side rule (MUST for packages):

> *"When you start developing your package, you need only one assembly definition per package folder that contains code (`Editor`, `Runtime`, `Tests/Editor`, `Tests/Runtime`)."*

→ Source: [cus-asmdef.html](https://docs.unity3d.com/Manual/cus-asmdef.html)

Dependency rule (MUST):

> *"If the code in your `Editor` folder depends on runtime code, then you need to add a reference from the `Editor` assembly definition to the `Runtime` assembly definition."* Runtime code cannot reference Editor code.

→ Source: [cus-asmdef.html](https://docs.unity3d.com/Manual/cus-asmdef.html)

Rationale (Unity, verbatim):

> *"Assemblies help you think clearly about the architecture of your code and about managing dependencies. By exercising fine-grained control over references, you can reduce unnecessary recompilation time and make your code easier to debug."*

→ Source: [assembly-definition-files.html](https://docs.unity3d.com/Manual/assembly-definition-files.html)

### Consistency advice (community)

Community guides (such as [Coffee Brain Games — Reducing Compile Time in Unity](https://coffeebraingames.wordpress.com/2018/01/21/reducing-compile-time-in-unity-using-assembly-definition-files/)) advise applying assembly definitions to all scripts rather than only a subset: per Unity's [Organizing scripts into assemblies](https://docs.unity3d.com/Manual/assembly-definition-files.html), predefined assemblies (`Assembly-CSharp`) reference all custom asmdef assemblies, so edits to scripts in predefined assemblies can still trigger broader recompilation.

### Granularity — debated

Per-feature vs per-package asmdef granularity is **not** prescribed by Unity. Community discussion ([Coffee Brain Games — Reducing Compile Time in Unity](https://coffeebraingames.wordpress.com/2018/01/21/reducing-compile-time-in-unity-using-assembly-definition-files/)) splits between per-feature asmdefs (finest control over recompilation, risks dependency tangling) and one asmdef per package or large layer (simpler structure, larger incremental rebuilds). Over-splitting can increase compile time when asmdef metadata processing dominates for tiny assemblies.

---

## 6. Top-Level Folder Organisation

Unity's *"Best practices for organizing your Unity project"* article ([unity.com/how-to/organizing-your-project](https://unity.com/how-to/organizing-your-project), HTTP 403 to direct fetch — paraphrased from secondary references):

- Unity does **not** prescribe a fixed folder structure; Starter templates split sub-folders by asset type as an example, not a mandate.
- Document the naming conventions and folder structure your project adopts.
- Avoid creating extra folders at the project's root level (outside `Assets/`, `Packages/`, `ProjectSettings/`) unless necessary.
- Keep project-owned assets separate from third-party imports.
- Avoid empty folders — version-control systems handle empty directories inconsistently.

### Type-based vs feature-based — debated in the community

| Camp | Pattern | Cited example |
|---|---|---|
| Type-based | `Scenes/`, `Prefabs/`, `Materials/`, `Textures/`, `Scripts/` | Unity Hub templates; [stillwwater/UnityStyleGuide](https://github.com/stillwwater/UnityStyleGuide) |
| Feature-based | `Player/`, `Enemy/`, `UI/Shop/` containing all asset types per feature | [justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide) |
| Hybrid | Feature-based root, type sub-folders inside each feature | [timdhoffmann/unity-project-style-guide](https://github.com/timdhoffmann/unity-project-style-guide) |

Across community guides, the universal advice is: *"pick one early, document it, and don't reorganise mid-production."*

Community style guides also commonly suggest prefixing the project-owned content folder with `_` (`_Project/`, `_Game/`, `_<Codename>/`) so it sorts above third-party Asset Store imports (`Assets/<VendorName>/`) in the Project window. Unity does not prescribe this.

---

## 7. Naming Conventions

### Unity-official guidance

Unity's *"Organizing your Project"* article (403-blocked, paraphrased) advises against spaces in file and folder names because Unity's command-line tools have issues with paths containing spaces; CamelCase is suggested instead.

For C# code naming, [Naming Rules & Style Conventions for C# Scripting Code](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity) (403-blocked, paraphrased from secondary references) recommends:
- Public fields: PascalCase.
- Private fields: camelCase, with optional `m_` / `k_` / `s_` prefixes or `this.` qualification.

No official Unity guidance was located on PascalCase vs camelCase for folder names specifically; Unity Hub templates use PascalCase.

### Asset naming — debated

Two community camps exist (Unity prescribes neither):
- **Type-prefix system** (`T_Texture`, `M_Material`, `SM_StaticMesh`): codified in [justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide).
- **Descriptive grouping, no type prefix** (`weapon_miniGun`): used by [stillwwater/UnityStyleGuide](https://github.com/stillwwater/UnityStyleGuide).

Universal sub-rules across guides: no spaces, pick one casing style and don't mix, and put the most-specific descriptor on the left so related assets sort together.

---

## 8. Scene Organisation

Unity tracks the build scene list at `ProjectSettings/EditorBuildSettings.asset`. The `EditorBuildSettings.scenes` property is:

> *"The list of scenes in the active platform profile or build profile to be included in the build."*

→ Source: [EditorBuildSettings.scenes scripting reference](https://docs.unity3d.com/ScriptReference/EditorBuildSettings-scenes.html)

No official Unity guidance was found on a prescribed `Scenes/` folder layout. Community guides ([justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide), [timdhoffmann/unity-project-style-guide](https://github.com/timdhoffmann/unity-project-style-guide)) and Unity's [`SceneManager.LoadSceneAsync`](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.LoadSceneAsync.html) / [`LoadSceneMode.Additive`](https://docs.unity3d.com/ScriptReference/SceneManagement.LoadSceneMode.Additive.html) patterns commonly converge on:
- **Bootstrap / persistent scene** containing a loader and persistent managers (`DontDestroyOnLoad`).
- **Additive scene loading** (`LoadSceneMode.Additive`) for UI overlays and persistent systems.
- **Async loading** (`LoadSceneAsync`) for transitions to avoid main-thread stalls.
- **One purpose per scene** rather than mega-scenes mixing gameplay and management logic.

---

## 9. `Resources/` — Avoid Except for Tiny Startup Assets

Unity-side definition:

> *"Reserved for assets to load on-demand from a script at application runtime rather than creating references to assets in a scene."*

Community consensus ([Why have both Resources and Addressables?](https://discussions.unity.com/t/why-have-both-resources-and-addressables/938769), [Refactoring out Addressables & Resource Folder](https://discussions.unity.com/t/refactoring-out-addressables-resource-folder-what-is-the-best-substitute/889594)) advises avoiding `Resources/` for non-trivial asset sets because:
- Every `Resources/` asset is included in the build whether referenced or not, bloating build size.
- Unity builds an in-memory index proportional to asset count, adding startup cost at large counts.
- There is no per-platform delivery or incremental update support.

Recommended replacements: **direct asset references** for scene-owned assets, and **[Addressables](https://docs.unity3d.com/Packages/com.unity.addressables@latest/)** for large or remote asset sets. Acceptable `Resources/` uses: third-party-required settings assets or very small startup-only data needed before scene activation.

---

## 10. Third-Party / Vendor Isolation

Unity advises keeping project-owned assets separate from third-party imports (paraphrased from [unity.com/how-to/organizing-your-project](https://unity.com/how-to/organizing-your-project)). Community style guides ([justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide), [stillwwater/UnityStyleGuide](https://github.com/stillwwater/UnityStyleGuide)) apply this by:

1. **Not modifying imported third-party files in place** — re-importing overwrites edits; wrap or duplicate into your own folder if adaptation is needed.
2. **Keeping third-party imports out of project-owned folders** (either at default `Assets/<VendorName>/` or under `Assets/Plugins/ThirdParty/`), keeping `Plugins/` at `Assets/Plugins/` for native-plugin discovery ([SpecialFolders.html](https://docs.unity3d.com/Manual/SpecialFolders.html)).

---

## 11. Anti-Patterns (sourced summary)

| Pattern | Why it's harmful | Source |
|---|---|---|
| Renaming or moving files outside the Editor without their `.meta` | Breaks GUID references; prefabs and scenes drop the reference silently. | [AssetMetadata.html](https://docs.unity3d.com/Manual/AssetMetadata.html) (§3) |
| `Shared/`, `Common/`, `Utils/`, `Helpers/` catch-all folders | Become unbounded over time; no meaningful boundary for what belongs inside. | [justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide) |
| Editing third-party plugin source in place | Re-import wipes the edit; no upgrade path. | Community (§10) |
| `Assets/Scripts/` mega-folder named `Managers`, `Systems`, `Old`, `DoNotDelete` | Pure organisational debt. | [justinwasilenko/Unity-Style-Guide](https://github.com/justinwasilenko/Unity-Style-Guide) |
| Spaces in file or folder names | Can cause issues with Unity's command-line tools. | [Organizing your project](https://unity.com/how-to/organizing-your-project) (§7) |
| Empty folders with orphaned `.meta` files | Unity generates `.meta` files for empty folders, causing VCS noise when empty directories are not tracked. | [Organizing your project](https://unity.com/how-to/organizing-your-project) (§6) |
| `Resources/` for large or mostly-cold assets | Build-size bloat + startup cost. | Community (§9) |
| Mid-production reorganisation | Rename churn breaks references and stalls the team. | [timdhoffmann/unity-project-style-guide](https://github.com/timdhoffmann/unity-project-style-guide) (§6) |

---

## Project layout lives separately

How **redux-unity** structures its `src/CoreSDK.Redux.*/` UPM packages, dual `.csproj`/UPM layout, `csc.rsp` (`REDUX_UNITY_DEPLOY`), source-generator analyzer DLLs, and test assemblies lives in [`unity-project-structure.md`](unity-project-structure.md).
