# EditorSpecSnapshot

Local tools for deriving reference syntax-coloring expectations from the
developer toolchain installed on this Mac.

The tools use the Xcode that `DEVELOPER_DIR` names, or else the one
`xcode-select` points at. If the standalone Command Line Tools are selected,
they use `/Applications/Xcode.app`. `EditorSpecTool` links against that Xcode's
private frameworks when it is built and reads from the same installation when
it runs. Pass `--xcode <Xcode.app>` to read specifications and themes from
another installation.

Run the commands from the repository root with Swift 6.4 or later.

## Extract supported language specifications

```bash
python3 Tools/EditorSpecSnapshot/xclangspec_snapshot.py --pretty \
  > /tmp/editor-spec-snapshot.json
```

The snapshot includes every `.xclangspec` and `.xcsynspec` entry under
`SourceModel.framework`, every source language metadata plist needed by the
currently supported SyntaxEditorUI languages, and a derived rule closure for
each supported source language. The derived closure follows
`BasedOn`, `Tokenizer`, `IncludeRules`, `Rules`, `Start`, `End`, `AltEnd`,
`AltToken`, and `EntityNameMap` references when they point at known rule
identifiers.

To inspect a single language while still resolving from the full rule index:

```bash
python3 Tools/EditorSpecSnapshot/xclangspec_snapshot.py \
  --language Xcode.SourceCodeLanguage.HTML --pretty
```

Use `--all-languages` only when investigating unsupported languages.

## Generate query word lists

This script rewrites the generated word lists in the bundled `highlights.scm` files.

```bash
python3 Tools/EditorSpecSnapshot/generate_highlight_definitions.py
```

## Compare syntax highlighting

Use `classification-diff` to compare token categories. Each difference includes
Xcode's token type and UI kind and SyntaxEditorUI's capture name. Use
`rendered-diff` to compare colors in the selected theme.

```bash
swift run EditorSpecTool classification-diff \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.swift \
  --language swift --pretty
```

```bash
swift run EditorSpecTool rendered-diff \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.swift \
  --language swift --pretty
```

To inspect each side separately, save the output of these commands.

```bash
swift run EditorSpecTool editor-tokens \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.swift \
  --language swift --pretty

swift run EditorSpecTool xcode-classification-tokens \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.swift \
  --language swift --pretty
```

Swift uses the current file by default. Add `--semantic-depth sdk` to include SDK symbols.
For CSS, use the CSS reference file and language.

```bash
swift run EditorSpecTool classification-diff \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.css \
  --language css --pretty

swift run EditorSpecTool rendered-diff \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.css \
  --language css --pretty
```

### Objective-C

The DVT text storage reports rendered colors. Some declarations and local
names share the same color as ordinary identifiers.

```bash
swift run EditorSpecTool xcode-dvt-rendered-tokens \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.m \
  --language objective-c --pretty

swift run EditorSpecTool rendered-diff \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.m \
  --language objective-c --pretty
```

### Inspect syntax rules

Use `source-model-tokens` for source ranges, matched rules and token names.
A structural match alone does not tell you which color the editor displays.

```bash
swift run EditorSpecTool source-model-tokens \
  --file Tools/Mini/Mini/ReferenceSamples/Reference.swift \
  --language swift --pretty
```
