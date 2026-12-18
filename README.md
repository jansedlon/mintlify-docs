# Flixy Engineering Docs

Interní technická, architektonická a provozní dokumentace platformy **Flixy** (Mintlify).

## Lokální náhled

```bash
npx mint dev
```

Portál běží na `http://localhost:3000` a změny v `.mdx` a `docs.json` se načítají živě.

## Struktura portálu

- `start-here/` — Onboarding (přehled systému, monorepo, doménový slovník)
- `domains/` — Doménové dokumentace podle bounded contextů (vzory: `domains/emailing/`, `domains/autodm/`)
- `architecture/` — Průřezová architektonická pravidla a ADRs
- `runbooks/` — Provozní postupy a incident playbooky
- `legacy/` — Zmrazené tabulky, deprecated moduly a co nekopírovat

## Pravidla pro údržbu

- Dokumentujeme **hranice, invarianty, toky, PROČ a provoz** — ne rozpis jednotlivých funkcí či sloupců (zdrojem pravdy je kód a Drizzle schéma).
- Každá větší doména drží konzistentní sadu stránek (`overview`, `flows`, `business-rules`, `env-vars`, `deployment` + odpovídající incident runbook v `runbooks/`).
- Při změně chování, env proměnné nebo invariantu aktualizuj odpovídající stránku zároveň se změnou kódu.
