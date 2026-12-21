# Contributing to ARA 2859 · Heritage Guide — Inventions

Thank you for helping improve this local-first, trilingual (EN/PT/ES) heritage guide for inventions.

## Principles
- **Local-first:** the page and notes must work offline; do not add trackers, remote fonts, analytics or required accounts.
- **i18n parity:** every user-facing string, guide section and scenario summary must exist in English, Portuguese (pt-BR) and Spanish with identical names, dates and facts.
- **Heritage care:** distinguish fact, tradition and speculation; cite sources; never publish private addresses, security details or vulnerable storage locations; credit makers, custodians and communities.
- **Accessibility:** plain language, large-print friendly layouts, keyboard access, alt text, and warnings for loud, flashing or confined experiences.

## Development
1. Open `index.html` directly in a browser — no build step is required.
2. Edit content in `docs/guide.md` and `examples/scenarios.md`, keeping the three languages aligned section by section.
3. Run the test suite before committing:

```sh
node tests/run.mjs
```

4. Keep commits small and specific, e.g. `Add tram depot stop to heritage route (EN/PT/ES)`.

## Pull requests
- Describe the visitor benefit, sources checked, and accessibility or conservation impact.
- Confirm `node tests/run.mjs` passes and CI is green.
- If you add a stop, object or story, include its provenance and permission status for photos and demonstrations.

## Português (resumo)
Contribua mantendo o projeto local-first, com paridade i18n EN/PT/ES, cuidado patrimonial e acessibilidade. Rode `node tests/run.mjs` antes de commitar e descreva fontes, permissões e impacto de conservação.

## Español (resumen)
Contribuya manteniendo el proyecto local-first, con paridad i18n EN/PT/ES, cuidado patrimonial y accesibilidad. Ejecute `node tests/run.mjs` antes de confirmar y describa fuentes, permisos e impacto de conservación.
