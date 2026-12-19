# Strawberry Cola

A dark, black and pink Visual Studio Code colour theme with carefully differentiated syntax highlighting.

Built around a deep **Licorice** (`#191516`) canvas with deliberate pink accents, **Strawberry Cola** keeps code readable by assigning distinct colour roles to keywords, types, functions, variables, strings, numbers, comments, and annotations—so not everything looks pink.

---

## Colour Palette

Strawberry Cola is strictly built from six approved colours (plus transparency/opacity variations for UI states):

| Colour | Hex | Swatch Role |
|---|---|---|
| **Licorice** | `#191516` | Editor & workbench background |
| **Amaranth Purple** | `#AC274F` | Keywords, numbers, primary accents |
| **Misty Pink** | `#FFDCDD` | Data types, strings, constants |
| **Rose** | `#F18EAA` | Functions, methods, class names, annotations |
| **Pure White** | `#FFFFFF` | Foreground text, variables, parameters, operators |
| **Dusty Mauve** | `#987E87` | Comments, muted UI text |

---

## Syntax Highlighting Roles

| Programming Element | Colour | Hex |
|---|---|---|
| Keywords (`if`, `else`, `while`, `for`, `import`, `return`, `class`) | Amaranth Purple | `#AC274F` |
| Data types (`int`, `double`, `String`, `boolean`, `void`) | Misty Pink | `#FFDCDD` |
| Functions and methods (`main`, `println`) | Rose | `#F18EAA` |
| Variables and parameters | Pure White | `#FFFFFF` |
| Strings | Misty Pink | `#FFDCDD` |
| Numbers | Amaranth Purple | `#AC274F` |
| Operators (`=`, `!=`, `++`, `+`, `-`) | Pure White | `#FFFFFF` |
| Comments | Dusty Mauve | `#987E87` |
| Class names | Rose | `#F18EAA` |
| Constants | Misty Pink | `#FFDCDD` |
| Annotations | Rose | `#F18EAA` |

Semantic highlighting (`semanticHighlighting: true`) is enabled and aligned with the TextMate `tokenColors` so language servers (such as the Red Hat Java extension) preserve these exact colour distinctions.

---

## Supported Languages

**Java** is the primary focus, with full coverage across TextMate and semantic tokens. Consistent colour roles are also configured for:

- Java (primary)
- Python
- C
- C++
- JavaScript
- TypeScript
- HTML
- CSS
- JSON

---

## Screenshots

> *Screenshots will be added after local visual testing in VS Code.*

| Java | Python | TypeScript |
|---|---|---|
| *Placeholder: Java sample screenshot* | *Placeholder: Python sample screenshot* | *Placeholder: TypeScript sample screenshot* |

---

## Installation (Local `.vsix`)

1. Download or build the `strawberry-cola-0.1.0.vsix` file.
2. Open VS Code.
3. Go to the **Extensions** view (`Ctrl+Shift+X` / `Cmd+Shift+X`).
4. Click the **`...`** (More Actions) menu at the top right of the Extensions view.
5. Select **Install from VSIX...** and choose `strawberry-cola-0.1.0.vsix`.

Or install via the command line:

```bash
code --install-extension strawberry-cola-0.1.0.vsix
```

---

## Activation

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`).
2. Run **Preferences: Color Theme**.
3. Select **Strawberry Cola**.

---

## License

This project is licensed under the [MIT License](LICENSE).
