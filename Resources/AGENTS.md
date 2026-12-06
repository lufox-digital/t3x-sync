<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->
<!-- Managed by agent: keep sections and order; edit content, not structure. Last updated: 2026-12-06 -->

# AGENTS.md — Resources

<!-- AGENTS-GENERATED:START overview -->
## Overview
Static resources of the `nr_sync` backend extension: Fluid templates and partials for the sync backend modules, XLIFF translations (English source, other locales maintained by hand), CSS, and SVG icons.
<!-- AGENTS-GENERATED:END overview -->

<!-- AGENTS-GENERATED:START setup -->
## Setup & environment
- No build/preprocessing step — files are shipped as-is (no bundler, no SCSS pipeline)
- Templates are rendered by the backend module controllers in `../Classes/Controller/`
- Translations: `en` is the source language. The other `*.locallang*.xlf` files are edited by hand in this repository; most were added by hand in commit 991e17b8. The repository has no `crowdin.yml` and no Crowdin workflow; the last Crowdin pull request, #8, was opened in November 2022
<!-- AGENTS-GENERATED:END setup -->

<!-- AGENTS-GENERATED:START structure -->
## Directory structure
```
Resources/
  Private/
    Language/    → XLIFF: locallang / locallang_mod / locallang_mod_sync / locallang_scheduler, English source + per-locale prefixed copies
    Partials/    → Fluid partials (SyncList, SyncStatus, WaitList, Checkboxes, …)
    Templates/   → Fluid templates (Backend/)
  Public/
    Css/         → Administration.css (backend module styling)
    Icons/       → Extension.svg, ModuleGroup.svg (shared Lufox group icon, byte-identical in nr_textdb on its TYPO3-13 branch)
```
<!-- AGENTS-GENERATED:END structure -->

<!-- AGENTS-GENERATED:START commands -->
## Build & tests
- No dedicated resource build or test commands exist
- After template changes, run `composer ci:test` at repo root to keep the overall gate green
- Verify rendering manually in a TYPO3 backend (module: nr_sync)
<!-- AGENTS-GENERATED:END commands -->

<!-- AGENTS-GENERATED:START code-style -->
## Code style & conventions
- Fluid: keep logic in controllers/ViewHelpers, not in templates
- Reuse existing partials (`Private/Partials/`) before adding new markup
- Translation keys: a new key goes into the English `locallang*.xlf` first; a translation of an existing key is added to the locale file by hand. Reference keys via `LLL:EXT:nr_sync/Resources/Private/Language/…`
- SVG icons: registered in `../Configuration/Icons.php`
<!-- AGENTS-GENERATED:END code-style -->

<!-- AGENTS-GENERATED:START security -->
## Security & safety
- Fluid `{variable}` output auto-escapes — use `<f:format.raw>` only for values that are provably safe
- Never store secrets or target-system credentials in resource files
- Backend templates render sync/table data — treat record values as untrusted input
<!-- AGENTS-GENERATED:END security -->

<!-- AGENTS-GENERATED:START checklist -->
## PR/commit checklist
- [ ] New translation keys added to the English XLIFF source first; locale files carry only keys that exist in English
- [ ] XLIFF files are valid XML
- [ ] Templates keep logic-free (no business logic in Fluid)
- [ ] No sensitive data in resources
<!-- AGENTS-GENERATED:END checklist -->

<!-- AGENTS-GENERATED:START examples -->
## Patterns to Follow
> **Prefer looking at real code in this repo over generic examples.**
> Existing partials in `Private/Partials/` demonstrate the current Fluid conventions.
<!-- AGENTS-GENERATED:END examples -->

<!-- AGENTS-GENERATED:START help -->
## When stuck
- Check how templates are consumed by controllers in `../Classes/Controller/`
- Fluid reference: https://docs.typo3.org/other/typo3fluid/fluid/main/en-us/
- XLIFF handling: https://docs.typo3.org/m/typo3/reference-coreapi/main/en-us/ApiOverview/Localization/
- Check root AGENTS.md for project conventions
<!-- AGENTS-GENERATED:END help -->
