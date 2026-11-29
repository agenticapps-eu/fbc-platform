## Projektkonventionen

- Schreibe keine Secrets ins Repo, nur `.env.example` mit Platzhaltern. Das Repo
  ist öffentlich.
- **Conventional Commits** für jede Commit-Message (z. B. `feat: matching ui`).

## Projektüberblick

Die **Fair-Business-Club-Plattform (FBC)** ist auf drei Ebenen angelegt: Ebene 1
**FBC Community** ist gebaut; Ebene 2 **Potential Ecosystem** und Ebene 3
**DKRI** sind nur architektonisch vorbereitet.

## Kernprinzipien

Die Sicherheits- und Sichtbarkeits-Invarianten — Rechte nach Mitgliedsstufe,
RLS-erzwungene Sichtbarkeit (Frontend ist Komfort, nicht Sicherheitsgrenze) und
keine automatische Freigabe von Kontaktdaten — sind als Requirements spezifiziert.
See `openspec/specs/access-control/spec.md` und `openspec/specs/membership-tiers/spec.md`.

## Datenmodell & Mitgliedsstufen

- Quelle der Wahrheit fürs Schema sind die Migrationen unter `supabase/migrations/`.
- Die Stufenleiter steht in `openspec/specs/membership-tiers/spec.md`. Die
  Stufenmodelle der Legacy-Docs (6 Level, 3/7 Stufen) sind überholt.
- Prüfe eine Stufe immer über `membership_tiers.level_rank`, nie über den
  Schlüsselnamen oder `profiles.tier` allein: `connect` und `discover` haben mit
  AGE-903 den Rang gewechselt.

<!-- BEGIN: agentic-apps-workflow sections (do not remove this marker) -->
<!-- section-version: 1.2.0 -->

## The AgenticApps workflow

Code, spec and decision-record work here follows the `agentic-apps-workflow`
skill. Add no copies of workflow skills, hooks or host config: `install.sh`
provides them machine-level.

Decision records live in `docs/decisions/` and nowhere else, whatever directory an
installed skill defaults to. Once merged, a record is append-only: correct it
with a new record.

<!-- END: agentic-apps-workflow sections -->
