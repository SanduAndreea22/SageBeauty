# Verificare după aplicare (pasul 5): `agent-carusel` (cererea 359, 09.12.2026)

Autor: `auditor-reguli`. Cererea: `content_agent/delegari/cereri/2026-12-09-auditor-reguli-verificare-agent-carusel.md` (citită integral, nemodificată). Referință: `audit/2026-12-09-agent-carusel-fisa-skill-pachet.md` (§2.A, 2.B, 2.C). Nu am modificat nicio regulă și n-am atins `outputs/`; am scris doar acest raport.

**VERDICT: CONFLICTE, fără BLOCANT. VERIFICARE INCOMPLETĂ** (vezi «Evidența»: nu am citit integral lista obligatorie a fișei mele; verific doar lotul și sursele citate).

## Constatări

**1. (trimitere ruptă, PARȚIAL) `agent-carusel.md` rd. 19, «punctul 31» e greșit.**
- Text aplicat: «Înainte de prompturi scrii în fișier: conceptul vizual … elementele grafice comune (3b, punctul 31).» (`.claude/agents/agent-carusel.md` rd. 19)
- Punctul 31 din 3b (rd. 80) este «Produse reale pe imagini»; art direction «Beauty Editorial» este punctul 30 (rd. 79).
- Cauza: raportul de referință (F3) a dat «(3b, punctul 31)» (greșeală a raportului, aplicată cum e). Corectura propusă: «(3b, punctul 30)» în `.claude/agents/agent-carusel.md` rd. 19. Nu e BLOCANT.

**2. (abatere de la raport, în bine) rd. 111 spune «3b, punctul 45»; raportul spunea «punctul 46».**
- F6 din raport: «a doua picare: 3b, punctul 46». Punctul 46 e «Ce nu e încă în vigoare»; «Când e BLOCANT» e 45 (rd. 98). Textul aplicat (rd. 111) are 45 = corect. Fără acțiune. Abatere față de textul aprobat, de spus Andreei.

**3. (trimitere veche rămasă) `prompts/instagram_carousel_prompt.md` rd. 8:** «căutarea din pasul 1 al fișei (toate mențiunile produsului…)».
- Pasul 1 din fișă (rd. 15) e «Tip și surse» și nu mai conține căutarea; ea e acum în 3b, punctul 14 (rd. 55: «căutarea din pachet») și în §4 (4) (rd. 102). Corectura propusă: «căutarea din pachet (fișa, §4, punctul 4; 3b, punctul 14)» în promptul de carusel, rd. 8. Promptul era în lot doar la rd. 3 și 27; propun o a treia modificare, pentru aprobare.

**4. (ambiguitate rămasă, decizia ei) Fraza de trimitere în «o singură frază».**
- Aplicat: `tone_of_voice.md` rd. 35 și fișa 3b pct. 38 (rd. 89): «Fraza de trimitere, dacă există, intră în «o singură frază» (Andreea, 09.12.2026)». Textul nu e din raport (raportul nu dă text exact; abatere mărturisită).
- Dar formatul de livrare din prompt păstrează rând separat: «CAPTION IG: [O SINGURĂ FRAZĂ …]» (rd. 63) și «Fraza de trimitere: [opțională; …]» (rd. 66), fără să spună că al doilea rând e parte din primul. Fișa rd. 20 (pasul 6) listează «caption IG … fraza de trimitere (opțională)» separat. Un executant poate scrie ambele rânduri ca două fraze.
- Lipsește și cazul caruselului de recenzie (2 propoziții, a doua = «ce primește»): nicio sursă nu spune unde intră fraza de trimitere. `verificare.md` rd. 189 («la caption-urile deja aprobate ramane la final») nu contrazice, e despre caption-uri aprobate.
- Corectura propusă (text de aprobat de ea): în prompt rd. 66: «Fraza de trimitere: [opțională; dacă există, face parte din fraza caption-ului, nu e a doua frază; `tone_of_voice.md`, …]»; la recenzie, să spună ea unde intră. Fișiere: `prompts/instagram_carousel_prompt.md` rd. 66; eventual `tone_of_voice.md` rd. 35 (excepția de recenzie).
- Fără conflict cu `agent-postare.md` rd. 20, 45 și `instagram_post_prompt.md` rd. 91: ele privesc postarea (2–4 propoziții), nu caruselul; regula nouă e scrisă doar pentru carusel.

**5. (punct de iluminat C1: formulare a orchestratorului) 3b pct. 28 (rd. 77):** «Lumina directională de studio din `abordare-noua/07` e permisă ca exemplu (Andreea, 25.11.2026).»
- Coerent cu pct. 30 (rd. 79: «estetica din `07` (… lumină direcțională …) … sunt exemple, nu obligație (25.11.2026)») și cu recomandarea 4 din raport, aprobată acum («Ok pe recomandări, la toate cele 9»). Fără contradicție cu «lumină naturală» implicită (pct. 28, 33; prompt rd. 33): una e implicit, cealaltă exemplu permis.
- Problemă de sursă/dată: raportul de referință a lăsat NEVERIFICAT că decizia din 25.11 acoperă lumina (§6 C1). Permisiunea explicită apare abia la aprobarea din 09.12. Propun data «(Andreea, 25.11 și 09.12.2026)» în `.claude/agents/agent-carusel.md` rd. 77. Ortografie: «directională» → «direcțională» (rd. 77).

**6. (fișierele comune nu sunt aliniate încă; decizia ei: «la sfârșit, odată cu fișierele comune»; NU e BLOCANT, regula 6 din fișa mea)**
- Fișa `agent-carusel` rd. 7 («Nu deschizi alt fișier din repo») e mai nouă (09.12) decât `REGULI-COMUNE.md` §4, `CLAUDE.md` (ordinea unică, «Loc unic» tabel) și `GRESELI-CARE-NU-SE-REPETA.md` rd. 5, care au excepție doar pentru `editor-carusel` (verificat: `GRESELI` rd. 5; `REGULI-COMUNE.md` rd. 3, 24, 41 lungi, necitite aici rând cu rând, doar grep pe nume: nu apare `agent-carusel`). Până la actualizare, un agent care citește `CLAUDE.md` din context sau o listă din `REGULI-COMUNE.md` primește instrucțiuni diferite. Textele de pus sunt în raportul de referință, §3, ultima parte. Fișierele de actualizat: `REGULI-COMUNE.md` §4; `CLAUDE.md` rd. 7 și rândurile din «Loc unic» («Citire integrala + dovada» și rândul nou); `GRESELI` rd. 5.
- Fișa 3b, intro (rd. 35), trimite la «`CLAUDE.md`, «Loc unic pentru reguli repetate»» ca loc unde se declară dubla sursă; rândul pentru `agent-carusel` încă nu există acolo (există doar pentru `editor-carusel`). Se rezolvă odată cu punctul de mai sus.

**7. (minor) Fișa nu mai trimite la lecturi: verificat, cu două rămășițe.**
- Rămășiță A: frontmatter `tools: Read, Write, Edit, Glob, Grep` (rd. 4) vs rd. 7 «`Glob` nu îl folosești». Regula e în text, nu în listă; dacă ea vrea restricție efectivă, se scoate `Glob` din `tools` (decizia ei, nu modific).
- Rămășiță B: promptul rd. 37 («Restul regulilor de imagine sunt în `reguli_imagini.md` … și în `identitate_vizuala.md`») poate fi citit ca trimitere de lectură; acoperit de nota din rd. 3 (P1: trimiterile arată de unde vine un fapt, nu sunt lecturi). Fără corectură necesară; opțional «(copiate în fișă, 3b pct. 27–37)».
- Fișa rd. 104 («Primești») listează mai puțin decât pachetul din §4 (lipsesc `haine_folosite.md`, notele ei, pozele): inconsistență de completitudine, nu contradicție; opțional «Primești: pachetul din secțiunea 4».

## (1) Textele aplicate vs textele din raport

| Punct | Rezultat |
|---|---|
| F1 rd. 7 | identic |
| F2 rd. 12 | identic |
| F3 rd. 18 / 19 / 22 | rd. 18 și 22 identice; rd. 19 identic, dar cu punctul greșit din raport (constatarea 1) |
| F4 rd. 32 | identic |
| F5 §4 | identic |
| F6 rd. 111 | DIFERIT: 45 în loc de 46 (constatarea 2, corect) |
| F7 rd. 116 | identic |
| F8 blocul 3b, 46 puncte | identic cu raportul, cu o singură adăugare: pct. 28, ultima propoziție (C1, abatere mărturisită); pct. 38, adăugare cu fraza de trimitere (C2, abatere mărturisită; citat identic cu `tone_of_voice.md` rd. 35) |
| P1 prompt rd. 3 | identic (cu «3b, punctul 11» la Studio, corect: pct. 11 = STUDIO) |
| P2 prompt rd. 27 | identic («3b, punctul 33»; pct. 33 = metoda cu șablon, corect) |
| 2.C `orchestrator.md` rd. 68 | identic, cu o singură schimbare: «cere plan sau brief» în loc de «ceri» (corectură gramaticală a greșelii din raport); apare după rd. 67 (rd. 66–68 sunt trei bulleturi «Pachetul …»), cum cerea raportul |
| `tone_of_voice.md` rd. 35 | adăugare de la ea: «fraza de trimitere … intră în «o singură frază» (Andreea, 09.12.2026)»; coerentă cu cererea 359 («La 5: fraza de trimitere intră în „o singură frază”») |

## (2) Trimiteri 3b

Verificate: fișă rd. 18→25 ✓; rd. 19→31 ✗ (30); rd. 22→14–16, 21–27, 28–38, 39–42 ✓ (acoperă 14–16, 21–42; omite 17–20 și 43–46, intenționat: idee/hook/flux nu sunt «verificare la livrare»); rd. 32→13 ✓; rd. 111→45 ✓; 3b pct. 27→31 ✓ (poza lipsă); fișă rd. 28 (Studio)→pct. 11 în prompt ✓; prompt rd. 3→11 ✓; prompt rd. 27→33 ✓; fișă rd. 7→«secțiunea 4» ✓ (există). Total 3b = 46 puncte, numerotare continuă ✓.

## (3) Contradicții cu sursele citate
- Pct. 38 vs `tone_of_voice.md` rd. 35, 38, 39, 40, 41 (citite): fără contradicție (hashtag-uri, emoji, recenzie 2 propoziții, TikTok 1–2, nerepetare caption). Ambiguitățile: constatarea 4.
- Pct. 24 (rd. 71) vs `tone_of_voice.md` rd. 39: consecvent (loc întrebare ales de director; «A sau B» nu e încă regulă, pct. 46).
- Pct. 46 vs `tone_of_voice.md` rd. 39 («Nu e încă regulă»): consecvent.
- Pct. 1–46 vs `CLAUDE.md` (în context): fără contradicție de conținut găsită la verificarea pe loc de aplicat (BLOCANT: pct. 45 = «Problema importanta = BLOCANT» ✓; fluxul: pct. 43 = «Echipa ca agenti separati» ✓; excepția pentru arbitru ✓).
- Rămân de comparat integral cu sursele: pct. 12–14, 19, 25, 29, 33 (NEVERIFICAT în această rulare: am confirmat doar identitatea cu raportul din 09.12 și verificarea lui de atunci, nu am recitit `verificare.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `limba_romana_beauty.md`).

## Evidența citirii

**Citite integral:** cererea 359; `.claude/agents/agent-carusel.md`; `content_agent/prompts/instagram_carousel_prompt.md`; `content_agent/audit/2026-12-09-agent-carusel-fisa-skill-pachet.md` (rd. 1–257, în două pagini); `content_agent/CLAUDE.md` (dat de sistem, în context, nedeschis cu Read).
**Parțial (rânduri exacte):** `content_agent/orchestrator.md` rd. 68 (Read) + Grep «agent-carusel» (rd. 22, 43, 52, 68, 69; rd. 52 lungă, omisă); `content_agent/context/tone_of_voice.md` rd. 33–41 (Read) + Grep «fraza de trimitere» (rd. 35, 39, 96); `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`: doar Grep pe «editor-carusel|agent-carusel» (rd. 5 și 17 / rd. 3, 24, 41, lungi, omise); `verificare.md`, `prompts/*`, `.claude/agents/*`: doar Grep «fraza de trimitere» / «agent-carusel».
**Necitite (motiv):** lista obligatorie a fișei mele (GRESELI, `00`–`07`, `REGULI-COMUNE.md`, `verificare.md`, `unelte.md`, profilul strategic, tot `prompts/`, `.claude/agents/`, `.claude/skills/`, `context/`): cererea 359 e o verificare pe lot (pasul 5), nu un audit complet; citit doar ce atinge lotul. `preferinte.md`, `outputs/`: nu era nevoie / interzis. Din cauza asta: **verificare incompletă**, fără verdict CURAT.

## Constatările pe grupe
**Confirmate direct în sursă:** 1 (rd. 19 vs 79–80); 2 (rd. 111 vs 98); 3 (prompt rd. 8 vs fișă rd. 15, 55, 102); 4 (prompt rd. 63, 66; fișă rd. 20, 89; `tone_of_voice.md` rd. 35); 5 (fișă rd. 77, 79); 6 (`GRESELI` rd. 5; fișă rd. 7, 35); 7 A (rd. 4, 7); textele identice (tabelul de mai sus).
**Neconfirmate:** acoperirea integrală a pct. 12–14, 19, 25, 29, 33 față de sursele lor (nerecitite acum); că `REGULI-COMUNE.md` rd. 3, 24, 41 nu menționează `agent-carusel` (grep pe nume, nu citire).
**Ipoteze:** că un executant ar livra fraza de trimitere ca a doua frază (constatarea 4) și că 7 B e citit ca lectură.
**Decizii ale Andreei:** textul pentru constatarea 4 (și cazul recenziei); data la 5; scoaterea lui `Glob` din `tools`; momentul actualizării fișierelor comune (constatarea 6, ea a spus «la sfârșit»).

## Reguli verificate
- Fișa mea §3 pct. 1, 3, 5, 10 (nu modific reguli, scriu doar în `audit/`, fără git): ✓. Pct. 2 (nu citesc `outputs/`): ✓. Pct. 4 (domeniul din cererea ei: lotul, cele 4 verificări): ✓. Pct. 6–7 (BLOCANT): ✓, niciun conflict între reguli la fel de noi; punctul 6 e fișier vechi de actualizat (14.11). Pct. 8: nu se aplică. Pct. 9 (citate, fișier:rând, corectură): ✓. Pct. 11 (pasul 5, pe lot): ✓. Pct. 12 și §6 pct. 1–4 (evidență, «verificare incompletă»): ✓. §6 pct. 8 (statut pe punct): aplicabil doar la rularea față de raportul anterior: vezi mai jos. §2 pct. 11 (Pasul 0): ✓ nu s-a atins.
- Verificările (1)–(4) din cerere: (1) ✓ cu abateri 2, 5, orchestrator «cere»; (2) ✗ constatarea 1 (și 3); (3) ✗/ambiguu constatarea 4; (4) ✓ cu rămășițele 7 A și B.

## Statutul punctelor din raportul anterior (`2026-12-09-agent-carusel-fisa-skill-pachet.md`)
C1 lumină: PARȚIAL (aplicat, dar data/ortografie, constatarea 5). C2 fraza de trimitere: PARȚIAL (sursă aplicată, formatul de livrare nealiniat, constatarea 4). C3 dubluri: NEREZOLVAT (rândul din «Loc unic», fișierele comune, la sfârșit, constatarea 6). C4 trimiteri rupte: PARȚIAL (P1, P2 aplicate; rămâne prompt rd. 8, constatarea 3; plus punctul 31/30). C5 `profil_frumusete.md`: REZOLVAT (pct. 37). C6 Studio: NEREZOLVAT (neverificat, provizoriu). C7: REZOLVAT prin pachetul din `orchestrator.md` rd. 68 și fișa §4 (fără `sablon-PENTRU-ANDREEA.md` în fișă: ✓). C8: NEREZOLVAT (de urmărit la 13.12). T3: NEREZOLVAT. NOU: constatările 1, 2, 3, 7. Raportul anterior nu a fost suprascris.
