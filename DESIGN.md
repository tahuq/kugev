# kugev design notes

These design notes explain why kugev keeps its grandfathered tags report sorted, small and free of runtime dependencies.

Goal: grandfathered tags for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
