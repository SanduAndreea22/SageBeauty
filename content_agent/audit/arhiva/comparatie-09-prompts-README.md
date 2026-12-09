# Comparație 09: `content_agent/prompts/README.md` față de abordarea nouă (18.11.2026)

Cererea: `delegari/cereri/2026-11-18-0430-auditor-reguli-comparatie-09-prompts-README.md`. Criteriul (Andreea): se raportează doar ce e în CONTRADICȚIE cu abordarea nouă.

## Verdict (în sfera cererii)
**0 contradicții cu abordarea nouă.** Nu e un verdict CURAT de audit complet de reguli: am comparat doar fișierul nr. 9 cu referința cerută (vezi «Evidența»). Nicio modificare propusă.

## Contradicții (citat din referință + citat din fișier + text propus)
Niciuna. Verificat punct cu punct:

| Subiect din README | Referința (abordarea nouă) | Rezultat |
|---|---|---|
| r.3: ordinea de citire → `CLAUDE.md` (GRESELI → `abordare-noua/00` → `REGULI-COMUNE.md` → fișa) | `preferinte.md` r.828–829 (14.11, R1–R2), r.921–922 (15.11) | ✓ aliniat |
| r.8–28, r.42: cereri cu `[idee]`, fără rubrică, fără procente, fără piloni | `abordare-noua/00` r.7 (rubrica = serie editorială, nu tip de conținut, nu format); `preferinte.md` r.786–787 (rubrică → format → tip, alese de director în plan) | ✓ README nu leagă cererea de rubrică și nu cere ritm sau mix |
| r.30: «Stories se fac mereu dintr-un continut deja generat» | `preferinte.md` r.849–850 (14.11): Stories se propun de director în plan sau la cererea ei; agenții nu le propun din inițiativă | ✓ README descrie cererea ei explicită, nu o inițiativă a agenților |
| r.33: «Poți cere și mai multe deodată («tot pachetul…»)» → `CLAUDE.md`, «Rutare» | `preferinte.md` r.915–922; fără regulă nouă despre pachet | ✓ doar trimitere la locul unic |
| r.35: seria «Studio» → `CLAUDE.md` «Rutare» + `studio_campanie.md` | `preferinte.md` r.837–838 (Studio aprobat prin plan, 1–2/săptămână) | ✓ README nu spune nimic despre aprobare sau volum |
| r.37: raport, plan nou, brief, statistici → `director_marketing.md` | `abordare-noua/05` (analiza de duminică, director); `preferinte.md` r.855–856 | ✓ fără contradicție (vezi «Lipsă» de mai jos) |
| r.45: întrebările permise → GRESELI 5 | `preferinte.md` r.735–736, 843–844 (regula întrebării din postare ștearsă; nu are legătură cu întrebările către Andreea) | ✓ fără legătură |
| Platforme, public, ritm, Reels, avatar, poze, piloni, paletă, fața ei | `abordare-noua/01`, `03`, `04`; `preferinte.md` r.792–799, 804–805, 816–817 | ✓ README nu le menționează deloc, deci nu poate contrazice |

## Ce lipsește / n-are acoperire în cuvintele ei (scurt, fără a fi contradicție)
1. Analiza de duminică (`abordare-noua/05`) nu e pomenită în README. Rutarea ei e în `CLAUDE.md` («Rutare»), iar README trimite acolo la r.33 și r.37. Nu cere acțiune.
2. README nu spune că «Beauty Stories» (rubrica 01) nu e o cerere de Stories. Regula e în `CLAUDE.md` «Rutare» și în `/CLAUDE.md` (`preferinte.md` r.945–946). README nu o contrazice. Nu cere acțiune.

## Evidența
**Citite integral:**
- `content_agent/prompts/README.md` (r.1–46)
- `content_agent/context/abordare-noua/00`–`06` (toate integral)
- `content_agent/context/preferinte.md` r.708–1076, de la prima intrare din 14.11 până la sfârșitul fișierului. Intrările din 15–17.11 sunt în același interval, fără goluri.
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (r.1–30)
- `content_agent/REGULI-COMUNE.md` (r.1–45)
- `content_agent/audit/lista-comparatie-abordare-noua.md` (r.1–51)
- `content_agent/CLAUDE.md` (primit în context, integral)

**Parțial:** `content_agent/context/preferinte.md` r.1–707 (intrări dinainte de 14.11). Nu le-am citit, nefiind cerute de referință.

**Necitite, cu motivul:** `orchestrator.md`, `verificare.md`, `unelte.md`, profilul strategic, `prompts/*` (în afară de README), `.claude/agents/`, restul `context/`. Cererea restrânge domeniul la fișierul 9 față de abordarea nouă, deci nu sunt necesare. Nu am comparat README cu ele (diferențele între fișiere nu se raportează acum).

## Constatările pe grupe
- **Confirmate direct în sursă:** 0 contradicții (tabelul de mai sus). Cele două puncte de «Lipsă» sunt confirmate în `CLAUDE.md` «Rutare» (trimitere existentă).
- **Neconfirmate:** niciuna.
- **Ipoteze:** niciuna.
- **Decizii care îi aparțin Andreei:** niciuna. Nu e nimic de aprobat, fiindcă nu există text de corectat.

## Reguli verificate
- Abordarea nouă `00`: rubricile nu sunt tipuri sau formate, numele lor exacte → ✓ (README nu le folosește).
- `00`: ordinea la conflict → ✓ (nu se aplică; fără conflict).
- `01`: public, ritm, piloni, procente, Reels, KPI → ✓ README nu le conține.
- `02`: cele 5 rubrici, educaționalul în orice rubrică → ✓ README nu le conține.
- `03`–`04`: direcție vizuală, paletă, fața ei → ✓ README nu le conține.
- `05`: analiza de duminică → ✓ fără contradicție; trimitere prin `CLAUDE.md`.
- `06`: brief Studio → ✓ README trimite la `studio_campanie.md`.
- `preferinte.md` 14.11–17.11: ordinea de citire, pauza planului, Stories doar în plan, Studio, README (17.11, «Audit fișierul 19») → ✓ README reflectă ce s-a aplicat pe 17.11.
- Nu modific nicio regulă; nu am atins `outputs/` → ✓ (scriu doar în `audit/`).
