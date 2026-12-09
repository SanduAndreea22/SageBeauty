# Cerere către auditor-reguli (09.12.2026): agent-postare citește doar fișa, skill-ul și pachetul (agentul 2 din 14, pe rând)

Cuvintele ei (09.12), nemodificate:

«Am oprit tot.

Eu vreau ca agenții să nu mai citească o mie de fișiere. Fiecare agent citește doar fișa lui, skill-ul lui și pachetul. Atât.

Soluția e deja la editor-carusel: el citește doar fișa lui, skill-ul lui și pachetul, iar regulile de care are nevoie sunt copiate în skill-ul lui, cu sursa și data.

Fă la fel pentru toți agenții: copiază în fișa fiecărui agent doar regulile lui, scurte, cu sursa, și scoate-i de la citit integral GRESELI, REGULI-COMUNE, CLAUDE.md, preferinte.md și audituri. Doar orchestratorul citește tot, ca să-i coordoneze.

Până nu rezolvi asta, nu mai facem nimic altceva.»

Apoi, după ce am pornit cu toți odată: «Ar fi trebuit sa facem pe rand agentii».

Ce faci acum: DOAR `agent-postare` (fișa `.claude/agents/agent-postare.md`; promptul lui `prompts/instagram_post_prompt.md`, care e «sursa unică» a regulilor lui). Protocolul `CLAUDE.md`, pasul 1–2, UN raport, cu textele exacte. Modelul: `editor-carusel` (fișa `.claude/agents/editor-carusel.md`, skill-ul `.claude/skills/editor-carusel/SKILL.md`, blocul «0.2b Faptele de care ai nevoie» cu sursa și data fiecărui fapt, pachetul definit în `orchestrator.md` rd. 67; raportul: `audit/arhiva/2026-12-07-editor-citiri-limitate.md`). Livrezi: (a) lista de citit acum (din fișă) și ce rămâne: DOAR fișa, skill-ul (dacă propui unul; spune dacă regulile încap în fișă sau cer skill separat) și pachetul; pachetul lui într-o linie definită (ce îi dă orchestratorul pentru un carusel: brief, planul, sursele permise de tip, pozele, `ecrane.md` la reparații etc.); (b) blocul de reguli copiate, scurte, fiecare cu sursa (fișier + secțiune/punct) și data deciziei ei, text exact gata de lipit, cu regulile pe care le aplică efectiv agentul azi (din GRESELI, REGULI-COMUNE, `tone_of_voice.md`, `reguli_imagini.md`, `content_strategy.md`, `limba_romana_beauty.md`, `identitate_vizuala.md`, profilul strategic etc., doar ce îl privește); (c) ce se scoate de la citit: citirea integrală a `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`, `CLAUDE.md` (secțiunile), `preferinte.md` și a rapoartelor din `audit/`, text exact «înlocuiesc X cu Y»; (d) lungimea fișei după copiere (rânduri) și dacă e rezonabilă; (e) conflicte și lucruri pe care agentul nu poate face fără o regulă pe care nu o primește în pachet; (f) întrebări pentru ea, cu recomandare. NU atinge fișierele comune (`REGULI-COMUNE.md` §4, `CLAUDE.md` rd. 7 și rândul «Citire integrală + dovadă»): schimbarea lor vine la sfârșit, după toți agenții, dar scrie ce ar trebui să spună pentru acest agent. Raport: `audit/2026-12-09-agent-postare-fisa-skill-pachet.md`. Model complet: agent-carusel, deja aplicat (fișa `.claude/agents/agent-carusel.md` blocul 3b; raportul `audit/2026-12-09-agent-carusel-fisa-skill-pachet.md`); la fel: o linie «Citești DOAR trei lucruri», pachet definit, bloc 3b cu sursă și dată, «în context, nedeschis», conflicte numerotate, întrebări cu recomandare. Hotărâri deja luate de ea la carusel, valabile și aici: fraza de trimitere intră în «o singură frază» a caption-ului; auditor-reguli și fișierele comune se fac la sfârșit. Nu modifica nimic în afara raportului.
