# Cerere către auditor-reguli (09.12.2026): fiecare agent citește doar fișa, skill-ul și pachetul

Cuvintele ei (09.12), nemodificate:

«Am oprit tot.

Eu vreau ca agenții să nu mai citească o mie de fișiere. Fiecare agent citește doar fișa lui, skill-ul lui și pachetul. Atât.

Soluția e deja la editor-carusel: el citește doar fișa lui, skill-ul lui și pachetul, iar regulile de care are nevoie sunt copiate în skill-ul lui, cu sursa și data.

Fă la fel pentru toți agenții: copiază în fișa fiecărui agent doar regulile lui, scurte, cu sursa, și scoate-i de la citit integral GRESELI, REGULI-COMUNE, CLAUDE.md, preferinte.md și audituri. Doar orchestratorul citește tot, ca să-i coordoneze.

Până nu rezolvi asta, nu mai facem nimic altceva.»

Ce faci: protocolul `CLAUDE.md` (pasul 1–2), UN SINGUR raport pe schimbare, cu textele exacte. Modelul: `editor-carusel` (fișa `.claude/agents/editor-carusel.md`, skill-ul `.claude/skills/editor-carusel/SKILL.md`, blocul «0.2b Faptele de care ai nevoie» cu sursa fiecărui fapt, pachetul definit în `orchestrator.md` rd. 67; raportul care l-a introdus: `audit/arhiva/2026-12-07-editor-citiri-limitate.md`). Pentru TOȚI ceilalți agenți din `.claude/agents/` (agent-postare, agent-carusel, agent-poza, agent-reels, agent-stories, director-marketing, creative-director, visual-designer, research, verificator-fapte, auditor-copywriting, verificator-imagini, arbitru, auditor-reguli; verificator-fapte și auditor-copywriting au deja skill):
1. Pentru fiecare agent: (a) ce citește acum (lista din fișă/skill) și ce urmează să citească: DOAR fișa lui, skill-ul lui (dacă are) și pachetul (ce îi dă orchestratorul pentru acea sarcină: brief, `ecrane.md`, sursele permise de tip, pozele; definește pachetul fiecăruia într-o linie, ca la `orchestrator.md` rd. 67); (b) blocul de reguli copiate în fișa lui (sau în skill unde există): doar regulile de care are nevoie, scurte, fiecare cu sursa (fișier + secțiune/punct) și data deciziei ei; text exact, gata de lipit; (c) ce se scoate din lista de citit: citirea integrală a `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`, `CLAUDE.md` (secțiunile), `preferinte.md`, rapoartelor din `audit/`, și orice alt fișier de reguli în afara pachetului; text exact «înlocuiesc X cu Y».
2. Orchestratorul citește în continuare tot (`CLAUDE.md` rd. 7, `orchestrator.md`).
3. Fișierele comune: ce se schimbă în `REGULI-COMUNE.md` §4 («Citire integrală + dovadă»; azi cere citire integrală), în `CLAUDE.md` rd. 7 («Ordinea unică de citire») și în rândul «Citire integrala + dovada» din tabelul «Loc unic» (rd. 105–137), cu textul exact. Atenție la excepția deja scrisă pentru `editor-carusel`.
4. Conflicte, fără să le rezolvi: dublarea regulilor în fișe vs. «Loc unic» (`CLAUDE.md` rd. 105+: «dubluri care pot diverge»); cum se păstrează copiile la zi (modelul editorului: rândul «Faptele … copiate în skill-ul editor-carusel» din tabelul «Loc unic», cu sincronizare la schimbarea unei surse și `auditor-reguli` la pasul 5); ce agent nu poate lucra corect fără o regulă pe care nu o primește în pachet (listează, cu motivul); ce se pierde la verificatori (`verificator-fapte`, `auditor-copywriting` au nevoie de multe reguli: spune cât de mare devine fișa/skill-ul).
5. Estimare de lungime: cât de lungă devine fiecare fișă/skill după copiere (rânduri) și dacă e rezonabil; unde nu, propune ce rămâne trimitere.
6. Întrebări rămase pentru ea (cu recomandare), nu decizii.
Dimensiune: raportul poate fi lung; organizează-l pe agent (un capitol per agent, cu cele a–c). Dacă nu încape într-o rulare, scrie în raport care agenți sunt acoperiți și care nu (verificare incompletă), nu declara complet. Raport: `audit/2026-12-09-agenti-fisa-skill-pachet.md`. Nu modifica nimic în afara raportului.
