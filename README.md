# Unity Best Practices

Cross-project objective best practices for Unity project structure, UPM packages and samples, safe Unity YAML editing, and MonoBehaviour GUID migration.

## Contents

- [`unity-project-structure.md`](unity-project-structure.md) — Unity reserved folders, `Assets/` vs `Packages/`, `.meta` files, UPM package layout, and assembly definitions.
- [`unity-samples-best-practices.md`](unity-samples-best-practices.md) — Official Unity guidance for authoring UPM `Samples~/` and `package.json` `samples` entries.
- [`unity-yaml-editing.md`](unity-yaml-editing.md) — Preserving significant trailing whitespace when editing `.unity`, `.prefab`, and `.asset` files.
- [`unity-script-guid-migration.md`](unity-script-guid-migration.md) — Preserving script `.meta` GUIDs and patching `m_TargetAssemblyTypeName` / `m_EditorClassIdentifier` during refactors.

## Usage via `git subtree`

Add to a repository:

```bash
git subtree add --prefix=docs/best-practices/unity https://github.com/kuan-lin-yeh/unity-best-practices.git main --squash
```

Pull updates:

```bash
git subtree pull --prefix=docs/best-practices/unity https://github.com/kuan-lin-yeh/unity-best-practices.git main --squash
```

> Note: Merge PRs containing `git subtree add` / `pull` using **Create a merge commit** so Git preserves the `git-subtree-*` trailers for future pulls.
