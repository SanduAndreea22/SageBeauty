# T5 — Audit reguli, rerulare 2 (27.10.2026), pe lot, working tree

**VERDICT: CONFLICTE (fără BLOCANT). Verificare INCOMPLETĂ, deci fără verdictul CURAT.** Motivul e la «Citit / necitit» (NEVERIFICAT).

Numărătoare: BLOCANT 0. Probleme noi, INTRODUSE de diff-uri: 7 (P1–P7). Pre-existente (față de bază): 5 (Q1–Q5). Deciziile C2, C3, C4, C8, C9, C11d, C12, C13 sunt aplicate coerent; singurele riscuri de contradicție create de ele sunt P5, P6, P7 și Q1 (detaliate mai jos).

Convenții: FAPT = citat + fișier:rând verificat în working tree. IPOTEZĂ = interpretare, marcată. Prefixe patch: A = `diff-861c5bc-vs-base.patch`, B = `diff-0032237-vs-861c5bc.patch`, C = `diff-necomis-curent.patch`.

---

## A. Probleme INTRODUSE de diff-uri

### P1. Auditorul: lungimea caption-ului nu folosește `recenzie: da`, deși pachetul îl trimite (INTRODUSĂ în parte)
- FAPT, A (orchestrator.md): pachetul primește «linia `TIP: …` și, dacă e cazul, `recenzie: da` … ca să judece caption-ul și punctul 5 pe tipul corect» (`orchestrator.md:39`).
- FAPT, B: `auditor-copywriting.md:113` (regula 7) are doar «carusel cu text pe imagini = o frază; postare cu o poză = 2–4 propoziții; altă lungime e excepție locală DOAR dacă `preferinte.md` o spune». Nu apare «recenzie» nicăieri în fișa lui.
- Locul unic: `tone_of_voice.md:35`: carusel de recenzie de produs = DOUĂ propoziții; `tone_of_voice.md:40`: excepția «RĂMÂNE». Copia din auditor o contrazice.
- Câștigă: `tone_of_voice.md` (CLAUDE.md «Loc unic»: Caption IG). Nu e BLOCANT, fiindcă fișa îi cere să judece și «după tone_of_voice.md». Totuși, în cuvinte, regula 7 cere «o frază» și «altă lungime = excepție doar dacă preferinte.md o spune».
- Nucleul (lipsa excepției recenziei) e pre-existent (în bază: «Caption IG cu două propoziții e excepție locală DOAR dacă preferinte.md o spune»). Introdus: pachetul cu `recenzie: da`, pe care nicio regulă a auditorului nu îl folosește.
- Corectură: `auditor-copywriting.md:113` → «carusel de recenzie (pachet: `recenzie: da`) = 2 propoziții, `tone_of_voice.md:35`». Mai bine, scoți numerele și rămâne doar trimiterea la «Caption IG» (un singur loc).

### P2. `agent-postare` nu mai citește auditul de copywriting, dar auditorul spune că el îl respectă de la scriere (INTRODUSĂ de B)
- FAPT, B: din lista `agent-postare.md:80` a dispărut «### Audit de copywriting pentru carusele» din «## 3b» («se aplică și postărilor, 23.10»); a apărut «## Imagini generate».
- FAPT: `auditor-copywriting.md:147`: «Textul îl scrie `agent-carusel` sau `agent-postare`; ei respectă cele 11 puncte încă de la scriere». `verificare.md:83` (titlul secțiunii) scrie «Se aplică … ȘI textului fiecărei postări»; `verificare.md:84` scrie «`agent-carusel` le respectă de la scriere» (doar el). `agent-carusel.md:44` (regula 14) cere aplicarea de la scriere; `agent-postare.md` n-are nicio regulă similară.
- IPOTEZĂ: B a vrut să alinieze lista cu `verificare.md:84`. Dar auditul se aplică postărilor (`CLAUDE.md:145`), iar auditorul presupune că postarea a fost scrisă după el.
- Câștigă: `CLAUDE.md:145` + `verificare.md:83` (auditul se aplică și postărilor). Nu e BLOCANT; auditorul prinde oricum defectele, doar că mai târziu.
- Corectură: ori adaugi la loc secțiunea în `agent-postare.md:80`, ori corectezi `auditor-copywriting.md:147` și `verificare.md:84` («agent-carusel»). Decide Andreea / orchestratorul.

### P3. Directorul: fișa cere punctele din `verificare.md` §2, dar lista de citit a scos §2 (INTRODUSĂ de B)
- FAPT, B: `director-marketing.md:73` — «0. Tip…», «1. Adevar…», «6. Plan si evidenta» (în loc de «2. Text»).
- FAPT: `director-marketing.md:98`: «la avizul de hook, conținutul respectă regulile pilonului din brief … și punctele din curs din `verificare.md` §2». `prompts/director_marketing.md:131-132` spune același lucru.
- Rezultat: aviz de verificat pe §2, dar §2 e în «Restul din `verificare.md` nu îl citești». Ieșirea e prin clauza REGULI-COMUNE §4 (regulă aplicabilă dintr-un document necitit = o citești). Instrucțiune de citire care se bate cu validarea.
- Corectură: `director-marketing.md:73` → §0, §1, §2, §6.

### P4. Paznicul: fișa lui cere reguli «care se aplică tipului», dar lista a scos secțiunile pe tip (INTRODUSĂ de B)
- FAPT, B: din `paznic-reguli.md:69` a dispărut «secțiunea tipului conținutului (§3 carusel, §4 poză, §5 reel/stories)».
- FAPT: `paznic-reguli.md:12`: verifică «regulile din `CLAUDE.md` și `verificare.md` care se aplică tipului de conținut». `verificator.md:54` păstrează secțiunea pe tip.
- IPOTEZĂ: nu e contradicție dură, fiindcă GRESELI (retenție, regula 10) acoperă o parte. Dar §3 carusel (firul, re-hook) și §4 poză nu mai sunt citite de paznic.
- Corectură: `paznic-reguli.md:69` → readaugi «secțiunea tipului conținutului» sau scoți formularea de la `:12`.

### P5. «Imagini generate» a rămas în unele fișe de executanți cu prompturi de imagine și a dispărut din altele (INTRODUSĂ de A și B)
- FAPT: `agent-poza.md:78,97` și `agent-postare.md:80,98` au «## Imagini generate». `agent-carusel.md:91` și `:110` nu mai o au (B a scos-o). `agent-stories.md:73` și `agent-reels.md:69` n-o au (A).
- FAPT: `verificare.md:223-225` («Imagini generate») cere metoda standard pentru prompturile de imagine. Caruselul are 8 reguli de imagine (`agent-carusel.md:55-63`), iar Stories scrie prompturi 9:16.
- IPOTEZĂ: B pare să fi mutat «Imagini generate» de la carusel la postare; nu se vede motivul. Nu e conflict între reguli, ci inconsistență de acoperire. Toți citesc `reguli_imagini.md`.
- Corectură: aliniezi cele 5 fișe (toate cu prompturi de imagine citesc secțiunea, sau niciuna).

### P6. `agent-reels`: «nu o a doua listă», imediat urmat de o a doua listă (INTRODUSĂ de C)
- FAPT, C: `agent-reels.md:75` → «**Citești:** lista de la începutul acestei secțiuni («Lista de citit»), nu o a doua listă.»
- FAPT: `agent-reels.md:76` (rămas din bază): «**Citești și:** `knowledge/curs/notite.md` … și `knowledge/` doar după tipul conținutului».
- `notite.md` nu e în lista de la `:56-70`. Prompturile carusel/postare/poză (`instagram_*_prompt.md:9`) spun că `notite.md` «se deschid doar când cauți o formulă anume, nu la fiecare cerere»; `instagram_reels_prompt.md:12` doar «Sursa: `knowledge/curs/notite.md`».
- Nu e BLOCANT (C11d reparat pentru lista dublă; «Citești și» e un adaos, nu o listă dublă). Rămâne discrepanța obligatoriu / la nevoie.
- Corectură: `notite.md` în «La nevoie» (`agent-reels.md:70`), «Citești și» șters sau rescris.

### P7. «Termeni ai ei»: cerut pentru EXPERIENȚĂ/MIXT, dar absent din lista «Obligatorii» a briefului (INTRODUSĂ de C și de B)
- FAPT: `director-marketing.md:30`: «La EXPERIENȚĂ/MIXT, fiecare brief are linia «Termeni ai ei»». `prompts/director_marketing.md:116` (C) are câmpul în șablon.
- FAPT: `prompts/director_marketing.md:90` și `director-marketing.md:38` (regula 10): «Obligatorii: Obiectiv, Pilon, … SURSE FOLOSITE/EXCLUSE» fără «Termeni ai ei». Regula 10: «un câmp fără conținut real se sare».
- Mai departe: linia «Termeni ai ei» apare în 5 fișe de executanți («când există») și în director, dar nu în `REGULI-COMUNE.md` §5 (locul unic al terminologiei).
- Corectură: la EXPERIENȚĂ/MIXT câmpul intră în lista de obligatorii (`prompts/director_marketing.md:90`, `director-marketing.md:38`); adaugi în `REGULI-COMUNE.md` §5 o jumătate de rând care îl definește.

### Mărunțișuri introduse (cosmetice, nu conflicte)
- `paznic-reguli.md:93-94`: două puncte numerotate «7.» (B a renumerotat 5/6/7 dar a lăsat vechiul «7.»). Corectură: al doilea devine 8.
- `CLAUDE.md:40` (C2, în parantezele de după «poză → postare → reel/carusel → stories»): excepția e urmată în aceeași paranteză de «postarea se poate referi la poza generată la primul pas». Citit în excepție, sună invers (la excepție postarea e prima). Corectură: pui excepția după propoziția veche (cum e în `agent-poza.md:92`: excepția a doua).

---

## B. PRE-EXISTENTE (fără citat din patch, textul e neatins)

### Q1. «Poză singură cu text»: cine scrie promptul imaginii? (accentuată de C2)
- `agent-postare.md:52` (regula 19): promptul de poză al postării îl scrii tot tu, «nu pornești alt agent»; `agent-postare.md:54` (21) și `instagram_post_prompt.md:62`: «`agent-poza` scrie doar promptul imaginii și descrierea, cu textul exact primit de la tine».
- Același articol, același text: ori postare (Agent 2 scrie promptul), ori poză (Agent 1). C2 fixează ordinea postare → poză, nu rezolvă proprietarul promptului. Nu e BLOCANT (porțile sunt separate: postare = caption + prompt; poză singură = Agent 1). Rămâne ambiguitate de rutare («pachet» = poză + postare ar produce 2 prompturi).

### Q2. Aceeași ordine scrisă în 4 locuri, fără excepția C2
- `CLAUDE.md:23` (rădăcină), `prompts/README.md:36-37`, `agent-stories.md:88` repetă «poză → postare → reel/carusel → stories»; excepția C2 e doar în `content_agent/CLAUDE.md:40` și `agent-poza.md:92`.
- `content_agent/CLAUDE.md:129` declară `CLAUDE.md` (rădăcină) și README «doar trimit aici», dar scriu ordinea. Divergență posibilă. Corectură: «în ordinea din «Rutare»» în cele 3 locuri.

### Q3. Citiri `produse_incercate.md` la «X vs Y»
- `verificator-fapte.md:65` și `paznic-reguli.md:68`: «doar EXPERIENȚĂ/MIXT», dar `verificator-fapte.md:34` și `paznic-reguli.md:52` permit listele la «X vs Y». Introdus în parte de listele din A; textul regulilor e vechi. Mică, se rezolvă cu «(+ listele, la «X vs Y»)».

### Q4. `orchestrator.md:37` — «rapoartele vechi trec în `outputs/<tip>/_verificari/`», dar toate sunt deja acolo
- Frază veche (în bază: «lângă conținut»), devenită fără sens după A («se scriu în `_verificari/`»). Același text în `verificator.md:67`, `corector-logica.md:77`, `verificator-fapte.md:80`. Parțial introdusă de A și B (au mutat destinația, nu au curățat fraza). Propunere: «cele vechi se suprascriu (git le păstrează)» sau un subfolder `_verificari/arhiva/`.

### Q5. `GRESELI-CARE-NU-SE-REPETA.md:21` (regula 15) vs :11 (regula 5)
- Regula 15: «Nu ceri clarificări Andreei decât dacă sensul unei note e imposibil de stabilit» vs lista de excepții din regula 5 (plan, experiență propusă, tip neclar, alegerea ideii, ElevenLabs, 4c(d)). Nu o contrazice în intenție (15 e despre clarificarea notelor), dar «decât dacă» e exhaustiv. Pre-existent; C9 n-a îmbunătățit și n-a înrăutățit.

---

## C. Deciziile Andreei: aplicate coerent? (nu sunt raportate ca conflicte)

- **C2** ✓ aplicată în `CLAUDE.md:40` (`content_agent`) și `agent-poza.md:92`; coerentă cu `agent-postare.md:21,91,94`, `agent-poza.md:6,33,91`. Rest: Q2, Q1, mărunțiș `CLAUDE.md:40`.
- **C3** ✓ `director-marketing.md:30,80,102` + șablon `prompts/director_marketing.md:116`. Rest: P7.
- **C4** ✓ `verificator-fapte.md:28,39,40` și `paznic-reguli.md:52` (acum «La EXPERIENȚĂ/MIXT, un cuvânt de categorie … = ✗»); coerent cu `REGULI-COMUNE.md:26` (Domeniu) și `:27` (cine ce face). Rest: Q3.
- **C8** ✓ textul identic în `GRESELI-CARE-NU-SE-REPETA.md:18` (regula 12) și `orchestrator.md:10` (3c); `auditor-copywriting.md:149`, `:6` și `CLAUDE.md:145` («nu îl mai rulezi a doua oară») sunt coerente cu el. Observații: (a) textul e copiat verbatim în 2 locuri; propun un singur loc (GRESELI 12), orchestratorul doar trimite (`CLAUDE.md` «Loc unic»). (b) `CLAUDE.md:145` și `paznic-reguli.md:5,83` pomenesc doar auditorul / «ultimul control», nu scutirea paznicului. IPOTEZĂ: nu se contrazic, dar un cititor de `paznic-reguli.md` nu află de excepție. Poate fi lăsat, fiindcă orchestratorul nu-l rulează în cazul excepției.
- **C9** ✓ `GRESELI:15` (regula 5), `orchestrator.md:12` (pct. 4) și `prompts/README.md:45`; ținta `limba_romana_beauty.md:15`, 4c(d) există, iar `orchestrator.md:11` (3b) și `corector-logica.md:87` (5.5) o spun la fel. Lista întrebărilor permise e aceeași în cele 3 locuri.
- **C11d** ✓ `agent-reels.md:75`, `agent-stories.md:80` («nu o a doua listă»). Rest: P6 (reels).
- **C12/C13** ✓ bannerul `CLAUDE.md:7` (`content_agent`) și numele auditorului la `orchestrator.md:37` («`auditor-reguli` scrie în `outputs/rapoarte/`»), coerente cu `auditor-reguli.md:36,57`.
- **C10, C11a–c** — nu s-au atins, nu s-au reverificat.

---

## D. Reguli verificate

| Regulă | Stare |
|---|---|
| Contradicții între fișele din lot (per fișier, 27) | ✗ P1–P3 (și mărunțișuri) |
| Reguli învechite (Threads, Story, Canva, comentariu fixat, poză reală ca rezervă) | ✓ nu am găsit în lot (cele scoase rămân marcate «nu se mai aplică» în prompturi) |
| Ordinea de prioritate (CLAUDE.md «Prioritate la conflict») | ✓ aplicată: P1 → tone_of_voice; P2 → CLAUDE.md:145 |
| Dubluri care pot diverge | ✗ C8 în 2 locuri; Q2 (ordinea în 4 locuri); P1 (numere de caption copiate) |
| Trimiteri rupte (secțiuni citate în liste) | ✓ toate secțiunile din liste există în `verificare.md` (rândurile 14, 24, 37, 67, 81, 83, 164, 180, 185, 190, 200, 205, 223) și în `orchestrator.md` («## Rapoarte de verificare și executanți …») și în `limba_romana_beauty.md` («Cuvinte de evitat (Andreea, 22.10)», «Cuvinte ale Andreei (adăugat 22.10)», «Verificarea ca editor nativ») și `tone_of_voice.md` («Caption IG — regula unica») |
| Instrucțiuni de citire care se bat cap în cap | ✗ P3, P4, P6; ✓ banner `CLAUDE.md:7` vs fișe vs `REGULI-COMUNE.md:23` vs `README.md:3` vs `CLAUDE.md` rădăcină: coerente (README și rădăcina spun orchestratorul integral, agenții după fișă) |
| Reguli imposibile | ✗ ușor: `corector-logica.md:90` «Ordinea reală se verifică din transcript» — corectorul n-are acces la propriul transcript; verifică orchestratorul. IPOTEZĂ, nu BLOCANT |
| Sursă și statut (Andreea + data) pentru regulile noi/schimbate | ✓ C2 (22.10), C8 (23.10), C9 (4c, 22.10), terminologie (25.10), ordine corector (26.10), `recenzie: da` (26.10) au dată; sursa «Andreea» e explicită sau trimite la `preferinte.md` (necitit, vezi mai jos) |
| Pasul 0 (tip → surse) coerent | ✓ `CLAUDE.md:46-52`, `GRESELI:17`, `REGULI-COMUNE.md:26`, fișele și prompturile spun același lucru; C3/C4 nu l-au rupt |
| Același pas, instrucțiuni diferite | ✗ Q1 (promptul de poză), P2 (cine respectă auditul) |
| BLOCANT marcat | 0 conflicte reale nerezolvabile în siguranță |

---

## E. Citit / necitit (NEVERIFICAT)

**Citit integral:** `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md`; `CLAUDE.md` rădăcină (în contextul primit); `orchestrator.md`; `unelte.md`; `prompts/` (toate 7); `.claude/agents/` (toate 15, inclusiv `auditor-reguli.md`, adică fișa mea); cele trei patch-uri (prima pagină din B și A parțial, restul prin Grep + Read pe zona rămasă); `verificare.md` rândurile 1–92 și 160–226; `limba_romana_beauty.md` rândurile 8–19 și 77–84; `tone_of_voice.md` rândurile 23–44.

**NEVERIFICAT (necitit, cu motivul):**
- `context/instagram_brand_strategy_profile.md` — doar Grep pe «pachet»; nu l-am citit integral (limită de resurse în această rulare). Profilul câștigă la conflict: conflictele cu el NU sunt excluse.
- `context/reguli_imagini.md`, `identitate_vizuala.md`, `content_strategy.md` (doar Grep pe «pachet»), `brand.md`, `audience.md`, restul `limba_romana_beauty.md` (rândurile 1–7, 20–76), `tone_of_voice.md` rândurile 1–22 și 45+, `verificare.md` rândurile 93–159 (copia punctelor 2–11 ale auditului). Nu am verificat dacă ele se bat cu lotul.
- `context/preferinte.md` — neconsultat (la nevoie; n-am căutat origini de decizii). Datele/sursele deciziilor din lot nu le-am confruntat cu jurnalul, deci «sursă și statut» e confirmat doar după ce scrie în lot.
- `outputs/` (conținut) — neatins, conform fișei. Rapoartele de test anterioare nu le-am folosit.

Atingeri de reguli: n-am modificat nicio regulă. Singurul fișier scris este acest raport (calea cerută de orchestrator, în afara `outputs/rapoarte/`, deviere declarată de la fișa mea §3.3).
