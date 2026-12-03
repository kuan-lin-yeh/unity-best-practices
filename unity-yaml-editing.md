# Editing Unity YAML files

Unity's YAML serializer writes lines with **significant trailing whitespace** to mark empty scalars. The most common form is `m_Name: ` (with a single trailing space) for an empty string field. Two consecutive newlines also have meaning — they separate the document from the next `--- !u!` block.

## Trailing-whitespace trimming gotcha

Many editors and editing tools (including AI agents' string-replace edit tools) **strip trailing whitespace** on save or on the way through the tool. Passing a `m_Name: ` line through such a tool produces `m_Name:` (no trailing space) on disk, even when the input clearly retains the trailing space.

This corrupts the YAML in subtle ways: Unity still reads the file, but `git diff` shows phantom whitespace changes on lines you did not intend to touch, and review noise grows. In a cleanup commit the diff blast can hide the actual change.

## Required workflow for `*.unity` / `*.prefab` / similar

When you must remove a single line (orphan SerializeField after deleting the C# field, dangling reference, etc.), do **not** use a tool that trims trailing whitespace. Use one of:

1. **Python** — exact-bytes write:
   ```python
   path = 'Assets/Scenes/Demo.unity'
   with open(path, 'r') as f:
       lines = f.readlines()
   # locate and modify lines[i] precisely
   with open(path, 'w') as f:
       f.writelines(lines)
   ```
2. **`sed -i ''`** with a tightly-anchored pattern:
   ```bash
   sed -i '' '/^  _title: {fileID: 0}$/d' Assets/Scenes/Demo.unity
   ```
3. After **any** YAML edit (no matter the tool), run `git diff -- <file>` and confirm the diff contains **only** the lines you intended. If `m_Name:` or similar lines appear in the diff with no semantic change, you have hit the trim. Restore them with the Python form above.

## Recovery

If a tool already stripped a trailing space, the file shows lines like `m_Name:\n` instead of `m_Name: \n`. Restore by reading the file as bytes and rewriting with the missing space — see the Python pattern above.
