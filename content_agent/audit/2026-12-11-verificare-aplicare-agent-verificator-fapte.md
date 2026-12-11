# Verificare după aplicare — agentul 10: `verificator-fapte` (fișă, skill, pachet)

Data: 2026-12-11. Autor: `auditor-reguli`. Cerere: `content_agent/delegari/cereri/2026-12-11-auditor-reguli-verificare-agent-verificator-fapte.md` (cuvintele ei, 11.12.2026: «Ok pe recomandări, la toate Î1–Î8. Î3: varianta strictă. Aplică textele exacte.»). Raport comparat: `content_agent/audit/2026-12-11-agent-verificator-fapte-fisa-skill-pachet.md` (secțiunile 2, 3 și 6; nu l-am suprascris).
Nu am modificat nicio regulă și nu am atins `outputs/`. Am scris doar acest raport.

## VERDICT

**CONFLICTE (fără BLOCANT). Aplicarea e în mare parte fidelă raportului; rămân 2 defecte reale în lotul aplicat (pct. 1 și 2), 1 conflict nou în `studio_campanie.md` cauzat de aplicarea parțială a lui Î3 (pct. 4) și reziduurile din fișierele comune.** Nu dau CURAT pe tot sistemul: verificarea e limitată la lot și la fișierele citite (vezi «Evidența citirii»); conflictele cu fișierele necitite sunt **NEVERIFICAT**. Niciun conflict nu e BLOCANT: toate sunt între o regulă veche și o decizie a ei din 09–11.12.2026 (mai nouă), deci fișierul vechi se actualizează prin protocol.

## 1. Statutul punctelor din raportul anterior (aplicare)

| Punct din raport | Statut | Observație |
|---|---|---|
| 2.1 Fișa (subțire, `tools: Read, Write, Grep`) | REZOLVAT | Corpul fișei (rd. 7 și 9) = textul din raport, cuvânt cu cuvânt. Abatere nedeclarată, inofensivă: `description` (rd. 3) a primit propoziția «Citește doar fișa, skill-ul și pachetul.». `Glob` scos ✓. |
| 2.2 B1 | REZOLVAT | Identic. |
| 2.2 B2 (pachetul, tabel pe tip) | PARȚIAL | Tabelul = cel din raport, rând cu rând ✓ (Î5, Î7). **Defect:** propoziția «Dacă un fișier cerut lipsește: «LIPSEȘTE DIN PACHET»; BLOCANT doar când pachetul e complet și nu există nicio sursă pentru fapt.» apare de două ori la rând (skill rd. 22, după «…pentru fapt.:»). Vezi pct. 1. |
| 2.2 B3, punctele 1–26 | PARȚIAL | 26 de puncte ✓, fără `[DE CONFIRMAT]` ✓ (Î1, Î3, Î4, Î6 confirmate). Textul = raportul, cu abaterile declarate (pct. 1 fără «GRESELI rd. 3»; pct. 16 fără «3b p.11»; pct. 24 «verificat la pasul 3.5»; pct. 19 fără «3b»). **Defect:** pct. 20, ultima propoziție, vs D2 (pct. 2 de mai jos). |
| 2.3 pașii 1.1–1.3, 3.1–3.2, 6.2 | REZOLVAT | «ia din pachet», «confirmat de Andreea în Fișă (pachet)», log «din pachet; fără ele: LIPSEȘTE DIN PACHET». Adaos: 1.3 (preferinte.md nu e în pachet), coerent cu raportul. |
| 2.3 A5 (titlul TikTok, alt text) | REZOLVAT | A5 = text slide + caption IG + caption TikTok, titlul TikTok inclus; hashtag-uri și alt text în afara domeniului ✓; aliniat cu 9.2. |
| 2.3 D2 (ordinea) | PARȚIAL | Aplicat cu alt text decât cel din raport (vezi pct. 2). |
| 2.3 F3 «conform mărcii/surselor» | REZOLVAT | |
| 2.3 12.4, C intrări, E1–E4 | REZOLVAT | «din pachet / LIPSEȘTE DIN PACHET» în loc de «citește/Grep în repo». |
| 2.3 5.1–5.2, F2, F5 «la Studio nu se aplică (B3, punctul 17)» | REZOLVAT | |
| 2.3 Pasul 8 stabil | REZOLVAT | `studio_campanie.md`, «Detalii de execuție», pct. 7 îl citează corect. |
| Î8 la `creative-director.md` §4 (rularea 4) și `orchestrator.md` (rularea 4) | REZOLVAT | Text identic cu cel din raport, în ambele. Tensiune cu §2 pct. 4: vezi pct. 5. |
| Bulletul `orchestrator.md` «Pachetul `verificator-fapte`» | REZOLVAT | Pus după bulletul `research`; conținutul = tabelul din raport. Adaosul «Nicio regulă, niciun alt fișier; mesajul de pornire nu adaugă listă de citit…» nu era în raport, dar e la fel la toate celelalte pachete (nedeclarat, fără conflict). Rămâne o lipsă: pct. 6. |
| `studio_campanie.md` «Reguli de autenticitate» p. 1 (Î3) | REZOLVAT pe p. 1; vezi pct. 4 pentru restul secțiunii | Propoziția aplicată e cea din raport: «ce spun alții (recenzii, citate) nu apare în postările ei, în afară de [TENDINȚĂ] confirmată din ≥3 surse, formulată ca tendință». |
| `studio_campanie.md` «Detalii de execuție» p. 9 | PARȚIAL, declarat | Aplicat doar la `verificator-fapte`; `auditor-copywriting` rămâne cu «citește» până la agentul 11 (declarat). Formularea diferă de textul din raport (adaugă «TIP: STUDIO», trimite la «Pachetul `verificator-fapte`», `orchestrator.md`), cu același sens: nedeclarat, fără conflict. |
| `preferinte.md` (intrarea 2026-12-11 `verificator-fapte`, rd. 1672) | PARȚIAL | Hotărâri Î1–Î8 și fișierele aplicate: corecte și complete. Nu consemnează abaterile de text (pct. 24 «pasul 3.5», scoaterea «GRESELI rd. 3» și «3b p.11»), cerute a fi scrise de ea. Lista «rămân pentru lot» e bună, dar incompletă (vezi §3). |
| `STARE.md` rd. 14 | REZOLVAT | «10 din 14 gata … `verificator-fapte`, aplicat 11.12, verificarea în curs; urmează `auditor-copywriting`». După acest raport, «verificarea în curs» se poate actualiza. |

## 2. Verificările cerute, (1)–(6)

1. **Textul aplicat = textul din raport:** da, cu abaterile ei declarate (toate trei confirmate în fișier: `studio_campanie.md` p. 9 doar `verificator-fapte`; B3 p. 24 «verificat la pasul 3.5»; B3 scoase «GRESELI rd. 3» și «3b p.11»). Abateri **nedeclarate** găsite: B2 duplicat (pct. 1), D2 (pct. 2), formularea p. 9 din `studio_campanie.md`, `description` din fișă, adaosul din bulletul `orchestrator.md`.
2. **`[DE CONFIRMAT]` în skill:** zero (Grep pe `.claude/`: apare doar în fișele `agent-reels`, `agent-stories`, `creative-director`, `director-marketing`, `research`, `visual-designer`; în skill și în fișa `verificator-fapte` nu). ✓
3. **Trimiterile din skill:** B3 p. 1 (GRESELI, mesajul de la început) ✓; p. 4 (`CLAUDE.md` pct. 1–7 din «Reguli de continut», GRESELI 17) ✓; p. 5, 17 (`studio_campanie.md`, `REGULI-COMUNE.md` §6) ✓; p. 12 (`verificare.md` §1) ✓; p. 22 (GRESELI 23–24) ✓; p. 23 (GRESELI 15) ✓; p. 24 → pasul 3.5 există ✓; pașii citați în B3 și în pași (3.3, 3.4, 5.1–5.2, 6.3→p. 12, 8, 9.2, 10, 11.4, 12) toți există ✓; trimiterea de la `studio_campanie.md` p. 7 la «pasul 8» ✓. Singura trimitere ruptă ca funcționare: B3 p. 20 la `studio_campanie.md` (pct. 2).
4. **Reziduuri «citește»/repo în skill sau fișă:** nu mai sunt instrucțiuni de citit în repo. Rămân doar trei apariții fără efect de lectură: skill rd. 71 «nu cauți în repo» (interdicție, corect), rd. 157 «citește raportul tău `.fapte.md`» (D4: despre `auditor-copywriting`, nu despre el) și trimiterile de proveniență la fișiere pe care nu le deschide (`verificare.md` §0/§1, `REGULI-COMUNE.md`, GRESELI). Spre deosebire de fișa lui `creative-director`, fișa `verificator-fapte` nu spune explicit că trimiterile «nu sunt lecturi»; sensul rezultă din «Citești DOAR trei lucruri». Observație, fără defect.
5. **Reziduuri în alte fișe aplicate / fișiere comune:** §3 (listate, neaplicate).
6. **Conflicte noi:** pct. 2, 4, 5, 6 de mai jos. Niciunul BLOCANT.

## 3. Lista numerotată de constatări

**1. Propoziție dublată în skill, B2 (defect de aplicare, nedeclarat).**
Citat: `.claude/skills/verificator-fapte/SKILL.md:22`: «…BLOCANT doar când pachetul e complet și nu există nicio sursă pentru fapt.: Dacă un fișier cerut lipsește: «LIPSEȘTE DIN PACHET»; BLOCANT doar când pachetul e complet și nu există nicio sursă pentru fapt.»
Corectură propusă (în `.claude/skills/verificator-fapte/SKILL.md`, rd. 22): se șterge de la «.: Dacă un fișier cerut lipsește…» până la capăt, rămâne o singură propoziție.

**2. Ordinea la Studio: B3 p. 20 și D2 trimit la surse pe care agentul nu le are (abatere nedeclarată de la raport).**
Citate: skill rd. 59 (B3 p. 20): «La Studio ordinea e cea din `studio_campanie.md`.» (agentul nu citește `studio_campanie.md`: fișa rd. 9 și B1) vs skill rd. 155 (D2): «la Studio ordinea e cea din pachet (orchestratorul)» (pachetul din `orchestrator.md` rd. 77 și din skill B2 nu conține nicio ordine). Raportul propunea la D2: «la Studio ordinea e cea din `studio_campanie.md`». Rezultat: nici una din cele două trimiteri nu duce la un text pe care agentul îl are.
Corectură propusă (în skill, B3 p. 20 și D2; text exact de aprobat): B3 p. 20, ultima propoziție → «La Studio rulezi după `visual-designer` (cu textele finale), înainte de `auditor-copywriting` (`studio_campanie.md`, «Fluxul», pașii 5–6; `orchestrator.md`, seria Studio).»; D2 → «Lucrezi pe rând, în ordinea din B3, punctul 20; la Stories fără aviz de hook; la poza singură după postare; fără rulări în paralel pe același conținut.» (se scoate «la Studio ordinea e cea din pachet (orchestratorul)»).

**3. Formularea punctului 9 din `studio_campanie.md` diferă de textul din raport (sens egal; nedeclarat).**
Citat: `content_agent/prompts/studio_campanie.md:36`: «…(la `verificator-fapte`, pachetul din «Pachetul `verificator-fapte`», `orchestrator.md`: nu citește `studio_campanie.md` și `REGULI-COMUNE.md` §6, regulile Studio sunt copiate în skill-ul lui; la `auditor-copywriting`, până îi vine rândul: citește …)». Raportul (secț. 3): «Cererea către fiecare verificator conține: fișierul cu texte, `concepte.md`, raportul `research`. Verificatorul nu citește `studio_campanie.md`; regulile Studio sunt copiate în skill-ul lui.»
Corectură: niciuna necesară pe fond; se notează în `preferinte.md` ca abatere. «Citește» pentru `auditor-copywriting` rămâne pentru agentul 11 (declarat); bannerul rd. 3 («Ce spune «Detalii de execuție», punctul 9 («citește…»), e pentru cererea către verificatori») rămâne adevărat până atunci.

**4. NOU — Î3 aplicat doar la p. 1; restul secțiunii «Reguli de autenticitate» și «Experiența» spun altceva (conflict cu decizia ei din 11.12).**
Andreea (11.12): «Î3: varianta strictă.» = doar [TENDINȚĂ] ≥3, formulată ca tendință; fără vorbire raportată în rest. Citate:
- `studio_campanie.md:59` (p. 3): ««mulți oameni spun…» doar la [TENDINȚĂ] (≥3 surse independente); altfel «unii cumpărători spun…» sau nimic.»
- `studio_campanie.md:61` (p. 5): «în textele publicate afirmațiile despre produs vin doar din faptele verificate, tendințe sau opinii formulate ca atare»
- `studio_campanie.md:52`: «Experiențe documentate: bazate pe opinii reale găsite de `research` ([TENDINȚĂ] sau [OPINIE INDIVIDUALĂ], cu sursă, formulate ca atare).»
- vs `studio_campanie.md:57` (p. 1, aplicat): «ce spun alții (recenzii, citate) nu apare în postările ei, în afară de [TENDINȚĂ] …» și skill B3 p. 18 (rd. 57): «nu apare vorbire raportată, decât [TENDINȚĂ] ≥3, formulată ca atare; recenziile și citatele altora nu apar».
Efect: verificatorul respinge «unii cumpărători spun…» sau o [OPINIE INDIVIDUALĂ] formulată ca atare, iar promptul le permite. Nu e BLOCANT (decizia ei din 11.12 acoperă; fișierul vechi se actualizează), dar textul exact are nevoie de aprobarea ei prin protocol.
Corectură propusă (în `content_agent/prompts/studio_campanie.md`; text exact de aprobat): p. 3 → «Nu transformi o opinie izolată într-o concluzie generală: «mulți oameni spun…» doar la [TENDINȚĂ] (≥3 surse independente); altfel nu apare vorbire raportată.»; p. 5, a doua propoziție, «…vin doar din faptele verificate și din [TENDINȚĂ] formulată ca tendință; [OPINIE INDIVIDUALĂ] rămâne în concept și în cercetare, nu apare în textele publicate»; rd. 52 → «Experiențe documentate: bazate pe [TENDINȚĂ] confirmată din ≥3 surse de `research`, formulată ca tendință; [OPINIE INDIVIDUALĂ] rămâne sursă de inspirație.»
Aceeași aliniere în fișierele care repetă varianta veche: `REGULI-COMUNE.md` rd. 43 («ce spun alții (recenzii, citate) nu apare în postări»; și «opinii formulate ca atare», rd. 38–43), `CLAUDE.md` rd. 52 (tipul 7, «ce spun alții (recenzii, citate) nu apare în postări»), `.claude/agents/agent-carusel.md` rd. 50 (3b p. 11), `.claude/agents/research.md` rd. 85 (3b p. 24, «la Studio ce spun alții … nu apare în postările ei»), `.claude/agents/creative-director.md` rd. 47 (3b p. 10, «recenzii și citate ale altora … în textele publicate»). `REGULI-COMUNE.md` §6 și `CLAUDE.md` tipul 7 sunt deja pe lista de lot a orchestratorului; **`agent-carusel.md`, `research.md` și `creative-director.md` nu sunt** și trebuie adăugate.

**5. `creative-director.md`: cine repară erorile de fapt din concept (tensiune, nu conflict).**
Citate: §4 (rd. 66, aplicat): «`<conținut>.fapte.md` (raportul `verificator-fapte`, ca să repari erorile de fapt din concept)» vs §2 pct. 4 (rd. 20): «erorile obiective le corectează autorul textului, nu tu» și `studio_campanie.md` rd. 35 (pct. 8): «erorile obiective le corectează autorul». Eroarea de concept (B3 p. 16: «eroare de concept») nu are, în §2, regula care o atribuie lui.
Corectură propusă (în `.claude/agents/creative-director.md` §2 pct. 4, text de aprobat): «erorile obiective din text le corectează autorul textului; erorile de fapt din concept (raportul `<conținut>.fapte.md`) le corectezi tu, în «AJUSTĂRI ȘI DECIZII»». Identic, cu o trimitere, la `studio_campanie.md`, «Detalii de execuție», pct. 3 și 8.

**6. «Extrase de orchestrator» — pregătire de material neacoperită de «Limite de rol».**
Citate: `orchestrator.md` rd. 77: «fragmentele per produs din `knowledge/produse_incercate.md` (extrase de orchestrator …)»; la fel rd. 73 (director) și rd. 74 (`creative-director`, «extrasă de orchestrator din `context/preferinte.md`») vs rd. 8 («Limite de rol», pct. 2): pregătirea mecanică permisă = «decupaje, ecrane, marcaje `[CITAT SITE]`, retușul unei litere … și tăierea panoramei», cu material derivat `.derivat` și jurnal; extragerea de fragmente din fișiere de cunoaștere nu e în listă.
Corectură propusă: decizie a ei (rol): fie se adaugă «extragerea de fragmente din fișiere de cunoaștere, ca pachet, cu sursa și rândurile» în lista de la pct. 2 (`orchestrator.md` rd. 8), fie fragmentele nu se mai extrag și pachetul dă fișierul întreg (`Grep` oricum limitat la pachet). Până atunci, rămâne NEVERIFICAT dacă fragmentele sunt «materialul derivat» care cere sufixul `.derivat`.

**7. Skill pasul 3.1 nu spune că se aplică doar la EXPERIENȚĂ/MIXT (ambiguitate minoră).**
Citat: skill rd. 78: «fiecare nume … există scris așa în fragmentele din `produse_incercate.md` din pachet» vs B2 EDUCAȚIONAL: «fără `produse_incercate.md`» și 3.2: «La EDUCAȚIONAL compari numele … doar cu raportul `research`». 3.2 rezolvă, dar 3.1 luat singur e imposibil la EDUCAȚIONAL.
Corectură propusă (în skill, 3.1): «La EXPERIENȚĂ/MIXT: fiecare nume … (la EDUCAȚIONAL, 3.2).»

**8. Reziduuri în fișierele comune și în alte fișe (listate, neaplicate acum; majoritatea sunt deja pe lista de lot din `preferinte.md` rd. 1672):**
- `REGULI-COMUNE.md` rd. 3 și §4 (rd. 24): «la `verificator-fapte` și `auditor-copywriting` lista e în skill-ul lui» / «(la `arbitru`, paragraful de citire din fișă; la `verificator-fapte` și `auditor-copywriting`, lista din skill-ul lui)»; trebuie «`verificator-fapte` citește doar fișa, skill-ul și pachetul» (conflict cu hotărârea ei din 09.12, mai nouă; nu BLOCANT). Tot §4: «Excepție: `editor-carusel` … Excepția nu se extinde la alți agenți» vs hotărârea din 09.12 pentru agenții 1–10.
- `GRESELI-CARE-NU-SE-REPETA.md` rd. 5 și `00-CITESTE-ma.md` rd. 3: excepția de la citire e doar `editor-carusel`.
- `CLAUDE.md` rd. 7 («la `verificator-fapte` și `auditor-copywriting`, fișa trimite cu `Read` la skill-ul lui, iar lista de citit e în skill»), rd. 54, 143 («lista e în skill-ul lui»), 145 (`[LIPSA]` → `[LIPSĂ]`), 149; rândul nou în tabelul «Loc unic» pentru blocul B3 al `verificator-fapte` (și rd. 131 «fișele lor … au doar identitatea și trimiterea la skill»: fișa lui spune acum și «pachetul»).
- `orchestrator.md` rd. 52 (clauza către `agent-carusel`: «citește `prompts/studio_campanie.md` și `REGULI-COMUNE.md` §6») vs `agent-carusel.md` (citește doar fișa, promptul lui și pachetul).
- `prompts/director_marketing.md` rd. 53 (`[LIPSA]`).
- `studio_campanie.md` p. 9 pentru `auditor-copywriting` (agentul 11).
- Din pct. 4: `agent-carusel.md` rd. 50, `research.md` rd. 85, `creative-director.md` rd. 47 (de adăugat pe lista de lot).

## 4. Conflicte noi (secțiunea 6 din cerere)

Niciun BLOCANT. Conflicte de actualizat: pct. 2 (skill intern), pct. 4 (Î3, `studio_campanie.md` intern și față de skill), pct. 5 (`creative-director.md` intern), pct. 6 (neacoperit). Fișierele vechi se actualizează prin protocol (textul exact de la pct. 2, 4, 5 și 7 cere aprobarea ei).

## 5. Constatări, pe grupe

**Confirmate direct în sursă:** pct. 1 (skill rd. 22); pct. 2 (skill rd. 59 și 155; `orchestrator.md` rd. 77; `studio_campanie.md` Fluxul pașii 4–6); pct. 3 (`studio_campanie.md` rd. 36); pct. 4 (rd. 52, 57, 59, 61 din `studio_campanie.md`; skill rd. 57; `REGULI-COMUNE.md` rd. 43; `CLAUDE.md` rd. 52; `agent-carusel.md` rd. 50; `research.md` rd. 85); pct. 5 (`creative-director.md` rd. 20 și 66); pct. 6 (`orchestrator.md` rd. 8, 73, 74, 77); lipsa `[DE CONFIRMAT]` din skill; fișa = textul din raport; Î8 aplicat în ambele locuri; STARE rd. 14 și intrarea `preferinte.md` rd. 1672 aliniate cu aplicarea; B3 are 26 de puncte.
**Neconfirmate:** dacă `agent-poza` și `agent-reels` (Î5) au nevoie de o trimitere la `verificator-fapte` «doar la cerere» în fișele lor (necitite în acest audit); dacă `unelte.md` și `verificare.md` §2 (PR, «cu banii mei») mai atribuie punctul altcuiva (doar Grep: `verificare.md` rd. 204 spune doar «`verificator-fapte` a răspuns CORECT»); dacă există alte rânduri cu varianta veche a lui Î3 în prompturile `instagram_*` (necitite).
**Ipoteze:** textele propuse la pct. 2, 4, 5 și 7 sunt formulări mele pentru aprobare, nu decizii; pct. 7 e minor.
**Decizii care îi aparțin Andreei:** textul exact pentru pct. 2, 4, 5 și 7 (protocol, pas 2–3); pct. 6 (rolul orchestratorului la extragerea de fragmente); consemnarea abaterilor în `preferinte.md` (pct. 3).

## 6. Reguli verificate

- ✓ Fișa = textul din raport; `tools: Read, Write, Grep`; fără `Glob`.
- ✓ Skill fără `[DE CONFIRMAT]`; B3 are 26 de puncte, cu sursă și dată unde există.
- ✓ B2 = tabelul din raport (Î5, Î7).
- ✗ B2: propoziție dublată (pct. 1).
- ✗ B3 p. 20 / D2: trimitere la fișier necitit și la pachet fără ordine (pct. 2).
- ✓ Abaterile declarate de ea (3) confirmate în fișiere.
- ✗ Abateri nedeclarate: B2 duplicat, D2, formularea p. 9, `description` fișă, adaosul din bulletul `orchestrator.md` (pct. 1–3, §1).
- ✓ Î1, Î2, Î4, Î5, Î6, Î7, Î8: aplicate conform textului.
- ✗ Î3: aplicat doar la `studio_campanie.md` p. 1; contrazis de p. 3, p. 5 și rd. 52 din același fișier (pct. 4).
- ✓ `orchestrator.md`: bulletul și rularea 4 aplicate; tabelul pachetului = skill B2.
- ✓ `creative-director.md` rularea 4 (§4) aplicat; ✗ tensiune cu §2 pct. 4 (pct. 5).
- ✓ `studio_campanie.md` p. 9: partea `verificator-fapte` aplicată; partea `auditor-copywriting` declarat amânată.
- ✓ `preferinte.md` rd. 1672 și `STARE.md` rd. 14 corecte; ✗ abaterile de text nu sunt consemnate.
- ✓ Eticheta AI (fără memento): nu se aplică lui.
- ✓ `abordare-noua/07`: nu se aplică lui (B3 p. 26).
- ✓ `[LIPSĂ]` cu ă în skill; ✗ rămân `[LIPSA]` în `CLAUDE.md` rd. 145 și `director_marketing.md` rd. 53 (cunoscut, la lot).
- ✓ Nu am modificat nicio regulă; nu am atins `outputs/`; doar acest raport în `content_agent/audit/`.
- Alt text la Studio: nu se aplică (doar autorul, D3).

## 7. Evidența citirii

**Integral:** cererea (rd. 1–7); `GRESELI-CARE-NU-SE-REPETA.md` (rd. 1–30); `REGULI-COMUNE.md` (rd. 1–45); `context/abordare-noua/00-CITESTE-ma.md` (rd. 1–14); `content_agent/CLAUDE.md` (primit integral în contextul sarcinii); raportul anterior `audit/2026-12-11-agent-verificator-fapte-fisa-skill-pachet.md` (rd. 1–186); `.claude/agents/verificator-fapte.md` (rd. 1–9); `.claude/skills/verificator-fapte/SKILL.md` (rd. 1–164); `content_agent/orchestrator.md` (rd. 1–81); `.claude/agents/creative-director.md` (rd. 1–78); `content_agent/prompts/studio_campanie.md` (rd. 1–95); fișa mea (primită în sarcină).
**Parțial:** `content_agent/STARE.md` rd. 1–40; `context/preferinte.md` rd. 1655–1672 (+ Grep pe «verificator-fapte» și pe titlurile 2026-12-1x); `agent-stories.md` rd. 88, `agent-carusel.md` rd. 50, 96, `agent-postare.md` rd. 98, `research.md` rd. 85 (câte un rând, la verificarea reziduurilor).
**Doar Grep:** `[DE CONFIRMAT]` în `.claude/`; `[LIPSA]` în repo; `verificator-fapte` în `REGULI-COMUNE.md`, GRESELI, `CLAUDE.md`, `verificare.md`, `unelte.md` și `.claude/agents/`; «ce spun alții / unii cumpărători / formulate ca atare» în fișierele de reguli și fișe.
**Necitite, cu motivul:** `abordare-noua/01–07` (nu privesc lotul; `verificator-fapte` nu le citește); `verificare.md`, `unelte.md`, `instagram_brand_strategy_profile.md`, `context/*` (în afară de `preferinte.md` parțial), `prompts/instagram_*`, `prompts/README.md`, `prompts/director_marketing.md`, fișele `agent-poza`, `agent-reels`, `director-marketing`, `visual-designer`, `verificator-imagini`, `editor-carusel`, `auditor-copywriting` (fișă și skill), `arbitru`, `auditor-reguli` (în afara lotului primit; verificarea e pe lot); `outputs/` (interzis); restul `preferinte.md` și `STARE.md` rd. 41+ (nu cer decizie pe lot).
**Limitare:** verificarea e **completă pe lotul numit** (7 fișiere + fișa) și **NEVERIFICAT** pentru conflicte cu fișierele necitite de mai sus (în special `verificare.md` §2 și prompturile `instagram_*`).
