# Corecturi după auditul de simplificare (13.11.2026)

Aplicate din `2026-11-13-audit-reguli-simplificare.md`, doar deciziile deja aprobate («1 da, 2 da» + simplificarea). Fără git, fără agenți, `outputs/` neatins în afară de acest raport.

## Aplicat
- **2:** `verificare.md` §0 (MIXT): `corector-logica` → `verificator-fapte`; `.claude/agents/verificator-fapte.md` §2.3 (a treia linie de la MIXT): adăugată verificarea «amestecate în aceeași propoziție fără semnal».
- **3:** `context/brand.md`: fluxul simplu = editor, verificator-fapte, paznic-reguli, auditor-copywriting.
- **4:** «înainte de evaluator» → «înainte de editor» în `instagram_post_prompt.md`, `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`.
- **5:** GRESELI 11 și `CLAUDE.md` (regula BLOCANT, rd. 72, și limita de runde, rd. 148): la arbitru merg doar picările lui `editor` și `verificator-fapte`; `paznic-reguli`, `auditor-copywriting`, `verificator-imagini` NU; lista: `arbitru.md`.
- **6:** GRESELI 11: trimitere la «fără reverificare după decizia arbitrului» (`CLAUDE.md`, «Problema importantă = BLOCANT»).
- **7:** `arbitru.md` §3, punct nou 4 (Declanșator A fără cerere opusă); punctele următoare renumerotate 5-7.
- **8:** GRESELI 24: verdicte active (FIRESC și CLAR, CORECT, FIDEL); scoase FLUENT și «APROBAT CU MODIFICĂRI». `CLAUDE.md` rd. 152: APROBAT/FIRESC și CLAR/CORECT/FIDEL.
- **Observații:** `verificare.md` melodie TikTok → `paznic-reguli`; `CLAUDE.md` «agentul care a picat reverifică»; `reguli_imagini.md` (2 locuri) → `verificator-imagini`; GRESELI 13: `editor` face «editor nativ»; `editor.md` rd. 18-19 și `limba_romana_beauty.md` rd. 80: proveniență din `evaluator-romana` / `corector-logica` (retrase); `CLAUDE.md` rd. 148: «`auditor-copywriting` ruleaza la carusele si la postari»; `studio_campanie.md` renumerotat (Mesajul informativ = 11, CURAT = 12, Hashtag-uri = 13; 11 era după 13); `director-marketing.md` rd. 91: ultimul control înainte de Andreea = `auditor-copywriting`, paznicul rămâne ultimul control de reguli.
- **Punctul 1 (neinversat):** `preferinte.md` intrarea 13.11: scos «Andreea a aprobat» pentru consecință (acum «a aprobat (două decizii…)»), consecința scrisă «PROPUSĂ, neaprobată separat de Andreea; așteaptă da/nu»; `limba_romana_beauty.md` 4c(d) marcat «[PROPUS 13.11, de confirmat de Andreea]». `orchestrator.md`, `editor.md`, `studio_campanie.md`, GRESELI 5 și `prompts/README.md` NU le-am atins (rămân aliniate la textul propus; dacă ea spune «nu», se reintroduce întrebarea în toate).

## Fișiere atinse
`content_agent/`: `verificare.md`, `CLAUDE.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `context/brand.md`, `context/reguli_imagini.md`, `context/limba_romana_beauty.md`, `context/preferinte.md`, `prompts/instagram_post_prompt.md`, `prompts/instagram_carousel_prompt.md`, `prompts/instagram_reels_prompt.md`, `prompts/studio_campanie.md`. `.claude/agents/`: `verificator-fapte.md`, `arbitru.md`, `editor.md`, `director-marketing.md`.

## Citit
Raportul de audit integral; liniile vizate (sed) din toate fișierele de mai sus, `verificator-fapte.md` rd. 20-32, `arbitru.md` rd. 8-40, `CLAUDE.md` rd. 72/148/152 (afișate la grep), `studio_campanie.md` lista numerotată (grep). Nu am citit integral niciun fișier modificat.

## NU am verificat
- Nu am rulat `auditor-reguli` pe lotul de corecturi (de făcut de orchestrator).
- Nu am verificat dacă există trimiteri la «punctul 11/12/13» din `studio_campanie.md` (grep după pattern-uri simple nu a găsit nimic).
- Nu am verificat `STARE.md` rd. 145 (document viu, al orchestratorului) și restul punctelor NEVERIFICAT din audit (fișele agenților doar prin grep, `plan_continut.md` etc.).
- GRESELI 8 nu am modificat (excepția a fost pusă în 11, cum permitea sarcina).
- Formularea din GRESELI 13 («o face agentul `editor`, DOAR… : rescrii…») poate fi lustruită stilistic.
