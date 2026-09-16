# Upstream project

PIXO is derived from the open-source **Mural** project.

- Upstream repository: https://github.com/Chuloo/mural
- Upstream project name: Mural
- Upstream license: MIT
- Original copyright notice: Copyright (c) 2026 Hackmamba
- PIXO fork repository: https://github.com/syedsadhik16/PIXO

## PIXO changes

The PIXO fork is intended to retain the upstream application architecture and functionality while introducing PIXO product branding, including the PIXO name and official PIXO logo.

When source files from Mural are copied or modified, applicable upstream copyright and MIT license notices must be retained.

## Syncing upstream

When the full repository has been imported, configure the original Mural repository as an `upstream` remote so future open-source fixes can be reviewed before being incorporated into PIXO:

```bash
git remote add upstream https://github.com/Chuloo/mural.git
git fetch upstream
```

Do not blindly merge upstream changes into a production PIXO release. Review changes, run tests, and verify that PIXO-specific branding and configuration remain intact.

## Imported revision

Latest automated import: `3a1214748784fa272735a55a2f4e0555165813f4` from `Chuloo/mural`.
