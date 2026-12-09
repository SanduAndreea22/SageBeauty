# Cerere către auditor-reguli (17.11.2026, 23:50)

## Cererea Andreei (cuvânt cu cuvânt, din conversație)
«Ti am zis ca ce am facut pana acum nu e bine. Ca nu a avut repet fisierele din abordarea noua. De ce sa continui?»

«Dar de ce sa extragi lista cand pui agentul sa citească abordarea noua si spre exemplu claude.md si sa compare»

Context (tot cuvintele ei): «Vreau sa stergi tot ce tine de vechea abordare», «Eu as scoate tot ce contrazice abordarea noua», «Nu câștigă ton of voice..câștigă abordarea noua!!!», «Tot ce am spus intra de ce vreau de acum in colo», «Hai sa o luăm cu rulat pe rand. Abordarea noua castiga.», «E ok pe rand fiecare fisier».

## Adăugiri tehnice ale orchestratorului (separate de cerere)
- Referința (singura): `content_agent/context/abordare-noua/00–06` (7 fișiere, citite integral) și intrările ei din `content_agent/context/preferinte.md` datate 14.11.2026–17.11.2026. Nicio listă intermediară: citești referința și compari direct.
- Comparat, pe rând, UN fișier odată, în ordinea: `/CLAUDE.md`, `content_agent/CLAUDE.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`, `orchestrator.md`, `verificare.md`, `unelte.md`, `STARE.md` (doar dacă conține reguli), `context/*.md` (fără abordare-noua și preferinte), `prompts/*.md`, cele 14 fișiere din `.claude/agents/`, `knowledge/profilul_meu.md`, `knowledge/despre_mine.md`. `knowledge/curs/` nu se atinge (decizia ei: «Lasam asa cum e»).
- Pentru fiecare fișier: (a) ce CONTRAZICE referința (citat din referință cu sursa + citat din fișier cu rândul), (b) ce LIPSEȘTE față de referință și ar trebui să fie acolo, (c) ce n-are acoperire în cuvintele ei (propus pentru ștergere). Referința câștigă la orice conflict. Fișierele deja aplicate (19) se re-verifică la fel.
- Raport: UN fișier `content_agent/audit/comparatie-abordare-noua.md`, scris incremental, câte o secțiune per fișier, scurt: doar problemele, cu propunerea de corectură. Fără modificări de reguli, fără atins `outputs/`.
- La final: rezumat de max. 15 rânduri (câte probleme pe fișier, ce n-ai putut verifica, limite).
