# TonkaGoDev — Entwicklungs-Meta-Repository

Dieses Repo haelt die TonkaGo-Einzelrepos als Submodule an einem Ort,
damit der komplette Entwicklungsstand (Core + Studio + Skeleton +
Bricks) mit einem Clone greifbar ist. Die Submodule zeigen auf die
aktuellen `main`/`master`-Staende der Einzelrepos (TonkaGoCore,
TonkaGoStudio, skeleton, TonkaGoBricks auf GitHub).

## Clone

    git clone --recursive https://github.com/TonkaGo/TonkaGoDev.git
    cd TonkaGoDev

Danach: Core unter `core/` (Studio ist dort zusaetzlich als
Submodul `core/studio` verdrahtet), Studio unter `studio/`,
Skeleton-Projekt unter `skeleton/`, Brick-Vorlagen unter `bricks/`.

## Regeln (verbindlich, siehe core/AGENTS.md)

- Arbeitsregel 14: keine destruktiven Docker/SQL-Befehle
  (`down -v`, `volume rm`, `DROP ...`); Compose-Volumes sind external.
- Arbeitsregel 15: Code, Editable-Typen, Templates und Konfigs
  existieren ausschliesslich in den Git-Repos — nie nur im laufenden
  Container oder in Volumes. Jede Arbeitseinheit endet mit Commit +
  Push; `git status` muss danach in allen Repos sauber sein.

Dieses Meta-Repo pinnt nur die Einzelrepos zusammen — die Quelle der
Wahrheit bleiben die Einzelrepos selbst; hier wird nichts dupliziert.
