# Curățenie: inventar de reguli învechite (auditor-reguli, 02.12.2026)

Cererea: `delegari/cereri/2026-12-02-auditor-reguli-curatenie.md` (Andreea: «da porneste, dar as vrea sa facem putin si curatenie . sa stergem ce nu mai e de actualitate din reguli»). Execut doar «Partea 2» (curățenia), cum o descrie adăugirea tehnică. Partea 1 («da porneste») nu e definită în cerere: nu am executat-o și o semnalez (fișa 3.4: domeniul nu mi-l extind).

**Nu am modificat nicio regulă și nu am atins `outputs/`, `knowledge/`, `preferinte.md`, `delegari/`.** Scriu doar acest fișier.

## Verdict

**CONFLICTE: niciunul (nicio contradicție între reguli la fel de noi; niciun BLOCANT).**
**CURĂȚENIE: 3 propuneri dovedite (grupa A, 14 locuri) + 8 decizii care îi aparțin Andreei (grupa B). Nimic de șters care să fie dovedit depășit în afara acestora.**
**Verificare: completă pe domeniul cererii**, cu limitările din secțiunea «Evidența». NEVERIFICAT: sensul lui «da porneste» (Partea 1) și data corectă a regulii «orchestratorul nu scrie textele» (19.10 vs 21.10, secțiunea D).

---

## A. Propuneri cu dovadă, pentru aprobare

### A1. «Prioritate» în alt sens (criteriul d). Ea a spus 27.11: «Nu există cine câștigă. Punct.» / «Dar nu se scrie în fișiere că cine are prioritate»

Dovada: `context/preferinte.md` rd. 1401–1404 (27.11: G1–G9 aplicate; «Neaplicat (neaprobat sau nedecis): … G10 («prioritate» în alt sens)»); rd. 1430 și 1434 (28.11: «brieful are prioritate» «rămâne la cererea ei»); `STARE.md` rd. 9 («Așteaptă de la ea: «aprob» pe … «brieful are prioritate» din fișe și prompturi»); textele exacte au fost propuse în `audit/2026-11-27-contradictii-poze-din-prompt.md` rd. 118–124 (G10). Recitit azi pe rândurile curente, toate locurile mai există. Cererea ei de azi («sa stergem ce nu mai e de actualitate») acoperă G10, dar **aprobarea pe textul exact rămâne a ei** (protocol, pașii 2–4).

| # | Fișier:rând | Text vechi exact (fragment) | Se înlocuiește cu |
|---|---|---|---|
| A1.1 | `prompts/instagram_carousel_prompt.md`:6 | «îl citești primul; obiectivul, mesajul, hook-ul și faptele din el au prioritate față de alegerile tale.» | «îl citești primul și îl respecți: obiectivul, mesajul, hook-ul și faptele din el.» |
| A1.2 | `prompts/instagram_photo_prompt.md`:34–35 | «citeste-l primul si respecta-l — obiectivul, mesajul, hook-ul si faptele de acolo / au prioritate fata de alegerile tale.» | se șterge «au prioritate fata de alegerile tale» (rămâne «citeste-l primul si respecta-l — obiectivul, mesajul, hook-ul si faptele de acolo.») |
| A1.3 | `prompts/instagram_post_prompt.md`:46–47 | idem | idem |
| A1.4 | `prompts/instagram_reels_prompt.md`:34–35 | idem | idem |
| A1.5 | `.claude/agents/agent-postare.md`:38 | «9. Brieful directorului are prioritate (obiectiv, mesaj, hook, fapte).» | «9. Brieful directorului se respectă (obiectiv, mesaj, hook, fapte).» |
| A1.6 | `.claude/agents/agent-poza.md`:29 (final) | «Brieful directorului are prioritate (obiectiv, mesaj, hook, fapte).» | «Brieful directorului se respectă (obiectiv, mesaj, hook, fapte).» |
| A1.7 | `.claude/agents/agent-reels.md`:83 | «(obiectivul, mesajul, hook-ul și faptele de acolo au prioritate față de alegerile tale)» | «(obiectivul, mesajul, hook-ul și faptele de acolo se respectă)» |
| A1.8 | `prompts/instagram_photo_prompt.md`:9; `prompts/instagram_post_prompt.md`:9 | «Regula „nimic inventat” ramane mai presus de orice formula.» | «Regula „nimic inventat” se aplică oricărei formule.» |
| A1.9 | `prompts/instagram_reels_prompt.md`:13; `prompts/instagram_stories_prompt.md`:15 | «Regula „nimic inventat” rămâne mai presus de orice formulă.» | «Regula „nimic inventat” se aplică oricărei formule.» |
| A1.10 | `.claude/agents/agent-reels.md`:31 | «(are prioritate la aspectul produsului)» | se șterge parantezei (rămâne «poza reală a produsului») |
| A1.11 | `.claude/agents/agent-reels.md`:95 | «poza produsului e referință cu prioritate» | «poza produsului e referință» |
| A1.12 | `prompts/instagram_reels_prompt.md`:47 | «Prioritate: aspectul produsului din poza reala de referinta.» | «Aspectul produsului din poza reala de referinta.» |
| A1.13 | `GRESELI-CARE-NU-SE-REPETA.md`:13 (regula 7) | «(logica are prioritate; o treime din imagine = țintă, nu limită, vezi `context/identitate_vizuala.md` pct. 4, 22.10)» | «(o treime din imagine = țintă, nu limită, vezi `context/identitate_vizuala.md` pct. 4, 22.10)». Atenție: același rând e atins și de decizia C2 din `audit/2026-11-26-implementare-propuneri-postari-wow.md` (neaplicat). |

Ce alte locuri trimit la ele: niciun fișier de reguli nu citează aceste propoziții. Le pomenesc doar `STARE.md` rd. 9 (evidență, de actualizat după aplicare) și jurnalul. `GRESELI` 7 e citat în `brand.md`:37 și `director-marketing.md`:59 doar pentru «fără prețuri pe imagini», care rămâne.
Neatinse (nu sunt reguli de conflict): `abordare-noua/08`:218 și `context/beauty-editorial-strategy-v2.0.md`:43 («experiențele reale să aibă prioritate»): textul ei verbatim, respectiv ciorna neaplicată.

### A2. Trimitere ruptă: notă cu numere de rând spre o «fișă veche» care nu mai există (criteriul b)

- **Fișier:rând:** `.claude/skills/auditor-copywriting/SKILL.md`:57
- **Text vechi exact:** «[rd. 82–160; textul de mai jos este identic cu cel din fișa veche, rd. 84–160]»
- **Dovada:** fișa veche a lui `auditor-copywriting` a fost scurtată și mutată în skill (`preferinte.md` rd. 1487, 02.12); numerele de rând nu mai corespund nici în `verificare.md` (secțiunea «## 3b» începe la rd. 77, cele 11 puncte sunt la rd. 82–158). Titlul pasului 5 spune deja «copiate integral din `verificare.md` §3b; locul unic rămâne `verificare.md` §3b, aici e copie».
- **Se șterge:** întreg rândul 57 (nu înlocuiesc cu nimic).
- **Ce trimite la el:** nimic.

### A3. Referință incompletă la folderul `abordare-noua/` în fișa mea (criteriul a)

- **Fișier:rând:** `.claude/agents/auditor-reguli.md`:7 și :52
- **Text vechi exact:** rd. 7 «(și 01–06)»; rd. 52 «(inclusiv `abordare-noua/00`–`06`)».
- **Dovada:** `context/abordare-noua/00-CITESTE-ma.md`:3 spune că `07` (art direction, 19.11) e direcție în vigoare; `07` există. `08` nu e în vigoare (`00`:12), deci nu intră.
- **Înlocuire:** «01–07» la rd. 7 și «`00`–`07`» la rd. 52 (la fel cum scrie deja `director-marketing.md`:7 și :63).
- **Alte fișe cu «01–06»** (`agent-poza`, `agent-reels`, `agent-stories`, `creative-director`, `visual-designer`, `arbitru`, `auditor-copywriting`, `research`): nu propun să le schimb. `07` privește caruselele, iar `preferinte.md` rd. 1490 notează că au fost lăsate intenționat. Decizia e a ei.

---

## B. Decizii care îi aparțin Andreei (nu propun ștergerea; doar aduc faptele)

**B1. Exemplul «ten gras» dat ca «fapt al ei».**
Locuri: `prompts/instagram_carousel_prompt.md`:65 («doar din faptele ei, ex. „ten gras”»), `prompts/instagram_post_prompt.md`:91 («ex. "ten gras"»), `verificare.md`:188 («cuvinte-cheie reale (ten gras; …)»).
Pe de o parte: `preferinte.md` rd. 1008 (16.11): în conținut tenul ei = «ten mixt (variază între uscat, gras și sensibil)». Pe de altă parte, exemplele cu «ten gras» din `tone_of_voice.md` rd. 59, 74, 94 rămân («E ok asa exemple. Ca sunt exemple», 17.11; `audit/comparatie-15-tone-of-voice.md` rd. 34), iar punctul a fost marcat «DE DECIS DE ANDREEA» în `audit/comparatie-24-carusel.md` rd. 34–36 și `comparatie-06-verificare.md` rd. 25, fără răspuns găsit în jurnal. Propunere dacă vrea schimbat: «ex. „ten gras”» → «ex. „ten mixt”» (3 locuri); `tone_of_voice.md` nu se atinge.

**B2. Excepții despre postări vechi, deja publicate (aprobări anterioare unei schimbări de reguli).**
- `verificare.md`:48: «(ex. calendar 05.10, buze 02.10)»
- `verificare.md`:54: «Caption-urile deja aprobate pentru 02.10, 03.10 și 05.10 rămân neschimbate.»
- `verificare.md`:189: «; la caption-urile deja aprobate ramane la final»
- `tone_of_voice.md`:50: «- Caption-urile deja aprobate raman neschimbate (lista lor: `verificare.md`, punctul „Caption IG”).» (trimite la rd. 54 din verificare; dacă se șterge acela, se șterge și acesta)
Dovada: briefurile din 02.10, 03.10, 05.10 sunt în `outputs/arhiva/briefuri/`; `preferinte.md` rd. 1416–1417 (27.11: «tot ce a fost în trecut nu se mai aplică»); `audit/comparatie-06-verificare.md` rd. 39 le numește «text vechi». Mecanismul «niciuna — decizia Andreei» (`director_marketing.md`:107) rămâne; ar dispărea doar exemplele cu datele. Nu e dovadă strictă că ea consideră aceste excepții depășite: decizia îi aparține.

**B3. Rânduri «pe pauză» din `abordare-noua/`.**
`00-CITESTE-ma.md`:13 «planul pe PAUZĂ (reia ea)», `00`:14 «Planul e pe pauză (pauza s-a încheiat la aprobarea planului 23–29.11, 22.11).», `02-rubrici-editoriale.md`:3 «Planul e pe pauză; nu schimbă planul până reia ea (pauza s-a încheiat …)». Ea a decis la D4 (25.11, `preferinte.md` rd. 1350) să rămână textul și să se adauge nota «pauza s-a încheiat»; deci nu propun ștergere. Doar semnalez că un cititor nou vede întâi «pe pauză» și abia apoi nota. Plan activ aprobat: `context/plan_continut.md`, `preferinte.md` rd. 1439–1440.

**B4. Statut neclar în `abordare-noua/01-strategie-de-crestere.md`:3.**
«Statut: brief către director pentru o strategie + calendar 30 de zile. Neaprobat ca plan; nu schimbă `context/plan_continut.md` până spune ea «da».» vs `00-CITESTE-ma.md`:3 (fișierul 01 = «direcția în vigoare»). Fișierul e al ei, salvat verbatim; nota de statut e a agentului. Dacă vrea clarificare: «Statut: direcție în vigoare (`00-CITESTE-ma.md`)». Nu propun text nou fără ea.

**B5. `context/beauty-editorial-strategy-v2.0.md`.**
Ciornă («STATUS: CIORNĂ, de aprobat», rd. 3–4); ea a spus 26.11 «Nu aprob nimic si nu facem nimic. Lasam cum e» (`preferinte.md` rd. 1393). Nicio regulă și nicio fișă nu trimit la el (verificat prin Grep); îl pomenește doar `STARE.md`. Stă în `context/`, deci un cititor nou îl poate lua drept regulă. Opțiuni ale ei: rămâne cum e, sau se mută/arhivează. Nu propun ștergere; nu a cerut-o.

**B6. `context/plan_continut.md`:3 repetă lista itemurilor din planul activ.**
`content_agent/CLAUDE.md` («Calendar/plan») spune că fișierul e «doar un indicator: «planul activ: <cale>»». Lista de itemuri duplică `outputs/planuri/2026-12-02_12-08-plan.md` și poate diverge. Dacă vrea indicator curat: «Planul activ: `outputs/planuri/2026-12-02_12-08-plan.md` (aprobat de Andreea pe 01.12.2026).» Fișierul e de evidență al orchestratorului (`orchestrator.md`, «Limite de rol», pct. 6a): decizia e a ei.

**B7. `prompts/studio_campanie.md`:36.**
««GATA» la Studio (înlocuiește «CURAT») = zero erori …». «CURAT» nu mai e termen al lui `auditor-copywriting` (skill pasul 6.11: GATA «înlocuiește «CURAT» din 23.10»). Dacă vrea: se scoate parantezei «(înlocuiește «CURAT»)». Efect mic.

**B8. Clauza «fișierul vechi se actualizează; nu e BLOCANT; BLOCANT doar între reguli la fel de noi …» în ~15 fișe și în skill.**
Dublează `GRESELI-CARE-NU-SE-REPETA.md`:3 și `content_agent/CLAUDE.md` («Conflict între reguli»), dar nu în formulare identică. Fișele au fost rescrise cu aprobarea ei pe 27.11 (`preferinte.md` rd. 1403). Fiecare agent citește oricum GRESELI primul. Nu e «dublură exactă»; nu propun ștergere.

---

## C. Verificat și lăsat cum este (curat)

- **Agenți retrași** (`corector-logica`, `evaluator-romana`, `editor`, `verificator` vechi, `paznic-reguli`): niciun fișier din domeniu nu mai trimite la ei (Grep). Apar doar în `preferinte.md` (jurnal) și `STARE.md`.
- **Threads, Canva, comentariu fixat:** interdicțiile stau la loc unic (`REGULI-COMUNE.md` §2, `reguli_imagini.md` §6); rămân mențiuni doar în `unelte.md`:11, :13 (delimitări) și `auditor-reguli.md`:21 (lista mea de exemple). Aprobat 25.11, nu se ating.
- **Clauze «pe pauză»** în fișe, prompturi, `CLAUDE.md`, `verificare.md`: dispărute (aprobat 25.11).
- **«câștigă / prioritate la conflict / lanț de prioritate»:** Grep fără rezultate în fișierele de reguli (G1–G9 aplicate 27.11), în afară de G10 (A1).
- **«Prioritate la conflict»** (trimitere ruptă): Grep fără rezultate (trimiterea din `arbitru.md` a fost scoasă azi).
- **«obiecte generice» / «produse generice»:** textele șterse 28.11 din documentele BB/CC; în reguli a rămas doar interdicția (`reguli_imagini.md`:54, `identitate_vizuala.md`:64). `STARE.md`:9 (în afara domeniului) încă spune că așteaptă «aprob» pentru ele, deși e aprobat (`preferinte.md` rd. 1432): de actualizat de orchestrator.
- **Trimiteri la fișiere și secțiuni** (verificate prin Glob/Grep): `sablon-PENTRU-ANDREEA.md`, `prompts/README.md`, `knowledge/examples/good_posts.md`, `…2026-11-19-5-concepte-vizuale-social-media.docx`, `knowledge/poze/profil-tiktok-2026-09-29.jpg`, `knowledge/poze/personal/`, `swatch-magazin/`, rapoartele din `outputs/rapoarte/` citate (`2026-09-29-content-strategy-statistici-arhiva`, `2026-10-06-concluzie-analiza-6-zone`, `2026-10-06-conturi-referinta-ipoteze`, `2026-10-30-masuratori-si-decizie-lu02`, `2026-11-12-retentie-si-follow`, `2026-11-13-raport-saptamanal`, `2026-09-29-instagram-30zile`, `2026-09-29-tiktok-28zile`), `outputs/carusele/2026-10-05-calendar-sephora-prompturi-coperta.md`, `outputs/reels/2026-10-28-merit-flush-balm.md`, `outputs/retro/2026-10-13.md`, `outputs/planuri/INDEX.md`, `outputs/idei_in_asteptare.md`, `delegari/jurnal-delegari.md`, `knowledge/despre_mine.md` («Cutii de abonament»): toate există. Secțiunile citate din `CLAUDE.md`, `verificare.md`, `tone_of_voice.md`, `content_strategy.md`, `limba_romana_beauty.md`, `studio_campanie.md`, `orchestrator.md`, `REGULI-COMUNE.md`, `instagram_carousel_prompt.md`, plus pașii din cele 2 skill-uri (2.10, 4.15, 4.16, 9.2, 10, 12) există. Referința `REGULI-COMUNE.md`:21 «rd. 25» din `01-strategie` e corectă.
- **Dubluri aprobate, nu se șterg:** cele 11 puncte (`verificare.md` §3b și skill pasul 5, declarată copie în tabelul «Loc unic»); lista rubricilor; `tone_of_voice.md`:35 și :40 (excepția caruselului de recenzie: a doua precizează sfera regulii următoare).

## D. Observații în afara ștergerii (neconfirmate)

- **Dată diferită pentru aceeași decizie:** «orchestratorul nu scrie textele» = 19.10 (`CLAUDE.md`, `orchestrator.md`, prompturi) vs 2026-10-21 (`agent-postare.md`:12). Nu am putut confirma care e corectă (`preferinte.md` neparcurs integral). NEVERIFICAT; nu propun schimbare.
- `prompts/studio_campanie.md`, «Detalii de execuție»: numerotarea sare de la 9 la 11 (lipsește 10; ținta «~5–6 apeluri» a fost ștearsă 25.11). Cosmetic; nu cer renumerotare (alte fișiere citează «pct. 9»).
- `content_agent/CLAUDE.md`, arborele «Structura proiectului»: `context/abordare-noua/` e descris fără `07` și `08`. Cosmetic.

---

## Evidența citirii (fișa 2.12 și 6)

**Integral:**
- fișa mea; `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md` (integral, în varianta primită în context la pornire; verificat prin Grep și pe disc doar la rândurile citate); `/CLAUDE.md` (varianta din context); `orchestrator.md`; `verificare.md`; `unelte.md`;
- `context/`: `instagram_brand_strategy_profile.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `tone_of_voice.md`, `content_strategy.md`, `limba_romana_beauty.md`, `brand.md`, `audience.md`, `hashtaguri.md`, `plan_continut.md`, `haine_folosite.md`, `beauty-editorial-strategy-v2.0.md` (rd. 1–464, în 2 citiri);
- `context/abordare-noua/00`–`08`;
- `prompts/`: `README.md`, `director_marketing.md`, `instagram_carousel_prompt.md`, `instagram_post_prompt.md`, `instagram_photo_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `studio_campanie.md`;
- `.claude/agents/`: cele 14 fișe; `.claude/skills/verificator-fapte/SKILL.md`, `.claude/skills/auditor-copywriting/SKILL.md`.

**Parțial:**
- `context/preferinte.md`: rd. 1225–1236, 1336–1490, plus Grep pe tot fișierul (rândurile lungi omise de Grep nu au fost citite);
- `STARE.md`: rd. 1–40 (evidență, în afara domeniului);
- `audit/2026-11-27-contradictii-poze-din-prompt.md`: rd. 116–137 (+ Grep); `audit/2026-11-25-pauza-interzis-texte-exacte.md` (doar Grep); `audit/comparatie-06`, `-10`, `-11`, `-13`, `-15`, `-19`, `-24`, `2026-11-15-audit-reguli-complet-2.md` (doar Grep pe «ten gras» și «deja aprobate»).

**Necitite, cu motivul:**
- `.claude/agents-retrase/*`: retrase, în afara domeniului;
- `content_agent/sablon-PENTRU-ANDREEA.md`: doar existența confirmată; conținutul nu e pe lista mea și nu e în domeniul cererii;
- `outputs/`, `knowledge/` (în afară de Glob pentru existența căilor), `delegari/`: interzise de cerere/fișă;
- restul rapoartelor din `audit/`: nu sunt reguli în vigoare.

## Constatările pe grupe

- **Confirmate direct în sursă:** A1 (13 locuri, recitite azi pe rând), A2, A3; faptele din B1–B7 (citatele și rândurile); lipsa trimiterilor către agenții retrași; existența căilor din secțiunea C.
- **Neconfirmate:** data corectă «19.10 vs 21.10» (D); dacă ea consideră depășite excepțiile din B2; dacă răspunsul ei la punctul «ten gras» (B1) există într-un rând omis din `preferinte.md`; ce înseamnă «da porneste» (Partea 1).
- **Ipoteze:** [H] că A1 e acoperit de cererea ei de azi (G10 era «nedecis» pe 27–28.11); [H] că B6 e doar o dublură de evidență, nu o regulă.
- **Decizii care îi aparțin Andreei:** aprobarea textului exact la A1–A3; B1–B7 (B8 informativ).

## Reguli verificate (✓/✗)

- ✓ Nu am modificat nicio regulă; scriu doar în `content_agent/audit/` (fișa 3.1–3.3, 6.7).
- ✓ Domeniul din cerere respectat (fără `outputs/`, `knowledge/`, `preferinte.md` ca țintă, `delegari/`).
- ✓ Propun ștergere doar când textul e dovedit depășit prin (a) decizie datată, (b) trimitere ruptă, (c) dublură exactă sau (d) formulare de prioritate; restul sunt decizii ale ei.
- ✓ Fiecare propunere are fișier:rând, text vechi exact, dovadă, înlocuire și locurile care trimit la ea.
- ✓ Fără BLOCANT: niciun conflict între două reguli la fel de noi (fișa 3.6).
- ✓ Nu am ales între reguli care se contrazic; toate punctele din B rămân la ea.
- ✓ Evidența fișierelor: integral / parțial (cu intervale) / necitite, cu motiv; NEVERIFICAT scris în verdict.
- ✓ Regula «Dezvoltarea observațiilor» (`REGULI-COMUNE.md` §1): nu se aplică fișei mele.
- ✗ Partea 1 din cerere («da porneste»): neexecutată, nedefinită; orchestratorul clarifică cu ea.

**Pasul următor (propunere unică):** aprobi textele exacte de la A1–A3 și decizi B1–B7, ca orchestratorul să le aplice, iar eu să verific aplicarea pe lot?
