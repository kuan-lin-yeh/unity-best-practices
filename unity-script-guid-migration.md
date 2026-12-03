# Unity MonoBehaviour GUID Migration Guide

## Context

Unity identifies MonoBehaviour scripts in `.prefab`, `.unity`, and `.asset` files by the GUID stored
in the script's `.meta` file — not by class name or namespace. When a `.cs` file is **deleted and
recreated** at a new path (even with identical content), Unity generates a brand-new `.meta` with a
brand-new GUID, silently breaking every prefab, scene, and ScriptableObject that referenced the old
GUID.

This guide documents the prevention strategy and remediation workflow for refactors that move or
rename Unity-imported `.cs` script files — for example, splitting a namespace, renaming a module,
or relocating runtime UI scripts.

> **Scope note.** This guide applies only to Unity-imported scripts that ship with committed Unity
> `.meta` files. Plain `.NET` projects (such as external source generators or pure-.NET test
> projects) produce no `.meta` files and Unity does not track their types by GUID; moving or renaming
> files inside those projects is governed by normal `.NET` refactoring rules.

Unity scenes, prefabs, and ScriptableObjects under `Samples~/` folders (excluded from default
package import by the trailing `~`) are still affected by GUID breakage during local development, so
the same discipline applies.

---

## Prevention — always use `git mv`

When relocating a `.cs` file during a refactor:

```bash
# Preserves the .meta file and its GUID — prefabs/scenes stay intact
git mv Packages/com.example.pkg/Runtime/Old/Foo.cs \
       Packages/com.example.pkg/Runtime/New/Foo.cs
git mv Packages/com.example.pkg/Runtime/Old/Foo.cs.meta \
       Packages/com.example.pkg/Runtime/New/Foo.cs.meta

# Delete + create generates a new GUID — breaks all references
rm Packages/com.example.pkg/Runtime/Old/Foo.cs
# … create Packages/com.example.pkg/Runtime/New/Foo.cs …
```

`git mv` on the `.cs` file **does not** automatically move the `.meta`. Always move both together.
Unity's rename detection in the Project window does move both; terminal `git mv` requires two
commands.

If you must delete and recreate (e.g. renaming the class as well as moving), follow the
**remediation workflow** below immediately — do not commit until references are patched.

---

## Detection — scan only real script references

A prefab/scene `m_Script` entry for a MonoBehaviour always has this exact shape:

```yaml
m_Script: {fileID: 11500000, guid: <32-hex-chars>, type: 3}
```

**Only this pattern** is a script GUID. Other GUID references in the same files (`type: 0`, `type:
2`, materials, textures, built-in resources) must be excluded from the check, or the false-positive
count becomes enormous.

### Verification script

Run after any migration to confirm zero broken MonoBehaviour references:

```bash
# 1. Collect all MonoBehaviour script GUIDs referenced in prefabs, scenes, and assets
grep -roh "fileID: 11500000, guid: [a-f0-9]\{32\}, type: 3" \
  Assets Packages --include="*.prefab" --include="*.unity" --include="*.asset" \
  | grep -o "guid: [a-f0-9]\{32\}" | grep -o "[a-f0-9]\{32\}" \
  | sort -u > /tmp/script_guids.txt

# 2. Collect all known .cs.meta GUIDs (local assets + packages + UPM cache)
grep -rh "^guid:" Assets Packages Library/PackageCache \
  --include="*.cs.meta" 2>/dev/null \
  | grep -o "[a-f0-9]\{32\}" | sort -u > /tmp/existing_cs_guids.txt

# 3. Report any that are dangling
comm -23 /tmp/script_guids.txt /tmp/existing_cs_guids.txt
```

Expected output after a clean migration: **empty** (no dangling GUIDs).

> **Why include `Library/PackageCache`?** UPM packages store their `.cs.meta` files there, not in
> `Assets/` or `Packages/`. Omitting it inflates the dangling count with false positives from Unity
> Engine packages (Input System, etc.).

> **Why include `*.asset`?** ScriptableObject instances live in `.asset` files (often under
> `Samples~/` for samples, or anywhere a user creates one). They reference the
> backing script GUID the same way prefabs and scenes do.

---

## Remediation — systematic GUID mapping

When files have already been recreated (new GUIDs exist, old ones are dangling):

### Step 1 — build the old → new GUID map

```bash
# Old GUIDs: deleted .cs.meta files (from git diff vs main)
git diff main HEAD --diff-filter=D --name-only | grep "\.cs\.meta$" | while read f; do
    guid=$(git show "main:$f" | grep "^guid:" | grep -o "[a-f0-9]\{32\}")
    class=$(git show "main:${f%.meta}" 2>/dev/null \
            | grep -m1 "class [A-Za-z]\+" | grep -o "class [A-Za-z]\+" | awk '{print $2}')
    echo -e "$class\t$guid\told"
done > /tmp/old_guids.tsv

# New GUIDs: added .cs.meta files
git diff main HEAD --diff-filter=A --name-only | grep "\.cs\.meta$" | while read f; do
    guid=$(grep "^guid:" "$f" | grep -o "[a-f0-9]\{32\}")
    class=$(grep -m1 "class [A-Za-z]\+" "${f%.meta}" 2>/dev/null \
            | grep -o "class [A-Za-z]\+" | awk '{print $2}')
    echo -e "$class\t$guid\tnew"
done > /tmp/new_guids.tsv
```

Then join on class name in Python (handles class names that differ from file names):

```python
import csv, sys

old = {}  # class_name -> old_guid
new = {}  # class_name -> new_guid

with open('/tmp/old_guids.tsv') as f:
    for row in csv.reader(f, delimiter='\t'):
        if row[0]: old[row[0]] = row[1]

with open('/tmp/new_guids.tsv') as f:
    for row in csv.reader(f, delimiter='\t'):
        if row[0]: new[row[0]] = row[1]

for cls in sorted(old):
    if cls in new and old[cls] != new[cls]:
        print(f"{cls}\t{old[cls]}\t{new[cls]}")
```

### Step 2 — apply replacements across all prefabs, scenes, and assets

```bash
while IFS=$'\t' read -r class old_guid new_guid; do
    echo "=== $class: $old_guid → $new_guid ==="
    grep -rl "$old_guid" Assets Packages \
      --include="*.prefab" --include="*.unity" --include="*.asset" \
      | xargs sed -i '' "s/$old_guid/$new_guid/g"
done < /tmp/guid_map.tsv
```

### Step 3 — verify

Re-run the **verification script** from the Detection section. Expect empty output.

---

## Scope of `m_TargetAssemblyTypeName`

Some prefab/scene files also store the fully-qualified type name + assembly in
`m_TargetAssemblyTypeName` (used for UnityEvent callbacks). A namespace rename breaks this field
separately from the GUID. Search for it after any namespace change:

```bash
grep -rn "m_TargetAssemblyTypeName" Assets Packages \
  --include="*.prefab" --include="*.unity" --include="*.asset" \
  | grep "MyPackage"   # adjust to the old namespace you renamed away from
```

Example: if you rename `MyPackage.Views.FooView` to `MyPackage.UI.FooView`,
every persisted `m_TargetAssemblyTypeName: MyPackage.Views.FooView, MyPackage`
entry must be updated to the new namespace. Update these occurrences manually — they cannot be
fixed by GUID remapping.

---

## Scope of `m_EditorClassIdentifier` (ScriptableObjects)

ScriptableObject `.asset` files persist a second identifier in addition to the script GUID:

```yaml
m_EditorClassIdentifier: MyPackage.Editor::MyPackage.Editor.FooConfig
```

The format is `<AssemblyName>::<FullyQualifiedTypeName>`. A namespace rename (e.g. moving
`FooConfig` from `MyPackage` to `MyPackage.Editor`) breaks this field even
when the GUID is preserved. Unity will load the asset but log a script-class mismatch warning, and
some inspector tooling will refuse to render it.

Search for and update after any namespace change:

```bash
grep -rn "m_EditorClassIdentifier" Assets Packages \
  --include="*.asset" --include="*.prefab" \
  | grep "MyPackage"   # narrow to your own types
```

Patch with `sed` once you have an old → new mapping; the field is plain text and safe to rewrite.

---

## Checklist for future namespace migrations

Before committing a batch of file moves/renames:

- [ ] Used `git mv` for both `.cs` and `.cs.meta` (or recreated and immediately ran remediation)
- [ ] Ran the verification script — output is empty
- [ ] Checked `m_TargetAssemblyTypeName` for old namespace strings (e.g. `MyPackage.*`)
- [ ] Checked `m_EditorClassIdentifier` for renamed ScriptableObject types
- [ ] Confirmed `git diff --stat` shows only expected files changed
- [ ] Confirmed any affected `Samples~/` content (even if git-ignored) still opens cleanly in Unity
