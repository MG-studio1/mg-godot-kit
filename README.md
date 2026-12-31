# MG-Studio Kit

Reusable Godot 4.7.2 gameplay systems, components, and UI helpers designed to be copied or integrated across projects without hardcoding scene paths.

## Conventions

- **Engine:** Godot `4.7.2`
- **Indentation:** Tabs (`\t`), width `4` (enforced via `.editorconfig` and VS Code settings)
- **Boundaries:** Pass dependencies via `@export` or `initialize()`, communicate upward via signals, and keep persistence adapters inside the consuming game project.

## example Module Layout

```text
godot-kit/
├── .gitignore
├── .editorconfig
├── README.md
├── LICENSE
├── project.godot
└── addons/
    └── mg_kit/
        └── plugin.cfg           