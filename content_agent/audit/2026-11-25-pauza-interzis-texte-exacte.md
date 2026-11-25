# D-PAUZĂ și D-INTERZIS: texte exacte pe fișier și rând (auditor-reguli, 25.11.2026)

Cererea: `content_agent/delegari/cereri/2026-11-25-auditor-reguli-pauza-interzis-texte.md`. Cuvintele ei: «6. Le ștergem daca e ok» (D-PAUZĂ) și «7. Loc unic» (D-INTERZIS). Adăugire tehnică: varianta `[a]` la ambele (`preferinte.md` rd. 1345: «aprobate ca direcție (varianta `[a]`)»). Doar propun. N-am modificat nicio regulă și n-am atins `outputs/`; am scris doar acest fișier în `content_agent/audit/`. Nimic de mai jos nu se aplică fără aprobarea ei pe text (`CLAUDE.md`, «Protocolul de gestionare a regulilor», pașii 2–4).

## VERDICT: FĂRĂ CONFLICT NOU, FĂRĂ BLOCANT — VERIFICARE INCOMPLETĂ (nu dau «CURAT»)

- Rândurile și textele de mai jos sunt recitite la zi (25.11), prin Read pe rândurile respective și Grep pe tot repo-ul (fără `outputs/`, `audit/`, `delegari/`, `knowledge/`, `preferinte.md`). Pe rândurile mele nu am găsit nicio clauză de pauză sau copie a interdicțiilor în afara celor listate.
- NEVERIFICAT: fișierele din lista obligatorie pe care nu le-am citit integral (vezi §5). Nu pot declara că nicio altă regulă necitită nu depinde de clauzele șterse.
- Fiecare text: ștergerea clauzei lasă o regulă cu sens de sine stătător (verificat propoziție cu propoziție). Nu propun reguli noi. Singurul loc unde se ADAUGĂ text e `REGULI-COMUNE.md` §2 (I-1), pentru că «comentariu fixat» nu e acolo azi; textul adăugat reia cuvintele ei din `preferinte.md` rd. 79.
- Forma: varianta curată (fără note lipite, fără «vezi …»), ca în raportul A1. Din fragmentele rescrise am scos și «cât timp planul e pe pauză» și atribuirile care țineau doar de clauză; provența rămâne în `preferinte.md`.

## 1. Ce cade odată cu pauza, ce rămâne (consecințe pe care ea trebuie să le știe)

- `preferinte.md` rd. 221 (06.10): «Prompturile/director care spun „daca planul e pe pauza” se aplica doar la o noua pauza.» Cu `[a]`, la o pauză nouă clauzele nu mai există; ea o spune și se notează o singură dată, în `context/plan_continut.md` (cum a ales în A1, `[a]`).
- Intrările din jurnal despre pauză (rd. 217, 745, 834, 873, 918, 1207, 1276, 1316) NU se ating: sunt istoric, jurnalul e al cuvintelor ei.
- `abordare-noua/00-CITESTE-ma.md` rd. 12–13 («planul pe PAUZĂ (reia ea)»; «Planul e pe pauză») și `02-rubrici-editoriale.md` rd. 3: sunt cuvintele ei din 14.11, nu fac parte din cererea de azi; NU le ating. Rămân sub D4 (în așteptare, `preferinte.md` rd. 1346). Atenție: cât D4 e deschis, un cititor nou încă dă peste «Planul e pe pauză» în `00`.
- Istoricul din `STARE.md` (rd. 99, 202, 219) nu se atinge (evidență, «Istoric (neșters)»).
- `plan_continut.md`: azi nu conține «pe pauza» (rd. 3 spune planul activ 23–29.11). Rămâne neschimbat; se schimbă doar descrierea lui din 4 locuri (P-1, P-2, P-3, P-4).

## 2. D-PAUZĂ — texte exacte pe fișier

### P-A. `content_agent/CLAUDE.md`

**P-A1 — rd. 58 (indicatorul).**
Actual: «`context/plan_continut.md` e doar un indicator: «planul activ: <cale>» sau «pe pauza»; il actualizeaza orchestratorul.»
Propus: «`context/plan_continut.md` e doar un indicator: «planul activ: <cale>»; il actualizeaza orchestratorul.»

**P-A2 — rd. 60.** Actual: «explicita (si planul NU e pe pauza), iei urmatorul item "de facut" din planul activ» → Propus: «explicita, iei urmatorul item "de facut" din planul activ»

**P-A3 — rd. 61 (finalul).**
Actual: «Daca nu exista plan activ sau s-a epuizat, ii propui un plan nou la cererea ei (nu continui pe cont propriu). Daca planul e pe pauza si cererea nu da o idee: nu iei niciun item; o intrebi ce idee vrea (GRESELI 5, „alegerea ideii”).»
Propus: «Daca nu exista plan activ sau s-a epuizat, ii propui un plan nou la cererea ei (nu continui pe cont propriu).»

**P-A4 — rd. 166 (arborele).**
Actual: «│   ├── plan_continut.md   ← INDICATOR: «planul activ: <cale>» sau «pe pauza»»
Propus: «│   ├── plan_continut.md   ← INDICATOR: «planul activ: <cale>»»

- Câștigă: `preferinte.md` rd. 1345 (D-PAUZĂ `[a]`), după `abordare-noua/` (nu spune nimic despre clauze). `GRESELI-CARE-NU-SE-REPETA.md` pct. 5 («alegerea ideii» ca întrebare permisă) rămâne neatins: acoperă postarea personală și ideea ei; doar propoziția despre pauză dispare.

### P-B. `content_agent/orchestrator.md`

**P-B1 — rd. 47 (finalul).**
Actual: «Cât planul e pe pauză (Andreea, 14.11), Studio pornește doar la cererea ei explicită; la reluarea planului, un item Studio se pornește când e în planul aprobat de Andreea (aprobarea planului îl aprobă; Andreea, 14.11.2026).»
Propus: «Un item Studio se pornește când e în planul aprobat de Andreea (aprobarea planului îl aprobă; Andreea, 14.11.2026).»

**P-B2 — rd. 52.**
Actual: «- **Calendar și probă:** `director-marketing` decide ziua din plan și măsoară proba de 4 săptămâni, când planul e reluat; cât e pe pauză nu propune slot (`studio_campanie.md`) (1–2 caruseluri Studio/săptămână, fără obligația de a publica);»
Propus: «- **Calendar și probă:** `director-marketing` decide ziua din plan și măsoară proba de 4 săptămâni (`studio_campanie.md`) (1–2 caruseluri Studio/săptămână, fără obligația de a publica);» (restul rândului, de la «nu decizi tu calendarul», neschimbat).

### P-C. Fișele din `.claude/agents/`

**P-C1 — `agent-carusel.md` rd. 36 (pct. 7).**
Actual: «… sau ceri un plan nou; cât timp planul e pe pauză (`CLAUDE.md`, «Calendar/plan»), doar ideea ei sau brieful. Brieful directorului are prioritate.»
Propus: «… sau ceri un plan nou. Brieful directorului are prioritate.»

**P-C2 — `agent-postare.md` rd. 37 (pct. 8).**
Actual: «Fără plan aprobat, ceri un plan nou; cât timp planul e pe pauză (`CLAUDE.md`, «Calendar/plan»), doar ideea ei sau brieful.»
Propus: «Fără plan aprobat, ceri un plan nou.»

**P-C3 — `agent-poza.md` rd. 29 (pct. 4).**
Actual: «… sau ceri un plan nou; cât timp planul e pe pauză (`CLAUDE.md`, «Calendar/plan»), doar ideea ei sau brieful. Brieful directorului are prioritate (obiectiv, mesaj, hook, fapte).»
Propus: «… sau ceri un plan nou. Brieful directorului are prioritate (obiectiv, mesaj, hook, fapte).»

**P-C4 — `agent-reels.md` rd. 20 (pct. 2).**
Actual: «… din planul ACTIV și aprobat (fișierul indicat în `content_agent/context/plan_continut.md`); cât timp planul e pe pauză (`CLAUDE.md`, «Calendar/plan»), doar ideea ei sau brieful.»
Propus: «… din planul ACTIV și aprobat (fișierul indicat în `content_agent/context/plan_continut.md`).»

**P-C5 — `agent-reels.md` rd. 26 (pct. 8).**
Actual: «(un pas concret; un item din plan doar când planul nu e pe pauză; nu o întrebare de fapt către Andreea)»
Propus: «(un pas concret, inclusiv un item din plan; nu o întrebare de fapt către Andreea)»

**P-C6 — `agent-reels.md` rd. 38 (pct. 9).** Se înlocuiește întreg:
Actual: «9. Fără idee dată de Andreea, NU alegi liber: iei itemul din planul aprobat, cât timp planul nu e pe pauză (`CLAUDE.md`, «Calendar/plan»). Un plan DRAFT nu e sursă de idei. Plan pe pauză și cerere fără idee: nu iei niciun item; marchezi în raport, orchestratorul o întreabă. Dacă nu există plan aprobat sau s-a epuizat, marchezi situația în raport (orchestratorul o întreabă; tu nu).»
Propus: «9. Fără idee dată de Andreea, NU alegi liber: iei itemul din planul aprobat. Un plan DRAFT nu e sursă de idei. Dacă nu există plan aprobat sau s-a epuizat, marchezi situația în raport (orchestratorul o întreabă; tu nu).»

**P-C7 — `agent-stories.md` rd. 13.**
Actual: «… sau la cererea explicită a Andreei (14.11.2026); cât timp planul e pe pauză (`CLAUDE.md`, «Calendar/plan»), doar la cererea ei.»
Propus: «… sau la cererea explicită a Andreei (14.11.2026).»

**P-C8 — `creative-director.md` rd. 27 (pct. 6).**
Actual: «Cât planul e pe pauză (Andreea, 14.11), pornești doar la cererea ei explicită; propunerile sezoniere rămân în fișierul tău, nu intră în plan.»
Propus: se șterge propoziția. Rămâne: «6. Nu decizi calendarul și nu pui nimic în plan; propunerile sezoniere merg la orchestrator (→ `director-marketing`). Dacă fața ei apare în imagini, trăsăturile rămân fidele (`identitate_vizuala.md`, regula 7).»
- Motiv: propoziția ștearsă era o excepție în pauză și contrazicea «propunerile sezoniere merg la orchestrator» din aceeași regulă; după ștergere regula e coerentă.

**P-C9 — `director-marketing.md` rd. 21 (pct. 4).**
Actual: «… vezi regula 22). Cât planul e pe pauză (Andreea, 14.11), brief faci doar la cererea ei explicită.»
Propus: «… vezi regula 22).» (se șterge a doua propoziție).

**P-C10 — `director-marketing.md` rd. 30 (pct. 1).**
Actual: «… le propune `creative-director`, nu tu; Studio pornește doar la cererea ei explicită cât planul e pe pauză)»
Propus: «… le propune `creative-director`, nu tu)»

**P-C11 — `director-marketing.md` rd. 75.**
Actual: «`content_agent/context/plan_continut.md` (indicator: planul activ sau pauză);»
Propus: «`content_agent/context/plan_continut.md` (indicator: planul activ);»

**P-C12 — `research.md` rd. 15 (pct. 5).**
Actual: «Directorul cere cercetarea printr-un brief/fișier; cât planul e pe pauză (Andreea, 14.11), subiectul vine din ideea ei, prin orchestrator. Orchestratorul te rulează (agenții nu se cheamă direct).»
Propus: «Directorul cere cercetarea printr-un brief/fișier. Orchestratorul te rulează (agenții nu se cheamă direct).»

**P-C13 — `research.md` rd. 78 (pct. 1).**
Actual: «… cere cercetarea printr-un brief/fișier („de cercetat: …”); cât planul e pe pauză (Andreea, 14.11), subiectul vine din ideea ei, prin orchestrator. Orchestratorul te pornește.»
Propus: «… cere cercetarea printr-un brief/fișier („de cercetat: …”). Orchestratorul te pornește.»

**P-C14 — `verificator-fapte.md` rd. 34 (pct. 1).**
Actual: «(dacă există; cât planul e pe pauză, cererea poate veni din ideea ei, dată de orchestrator, fără brief)»
Propus: «(dacă există)»

### P-D. Prompturi din `content_agent/prompts/`

**P-D1 — «Dacă Andreea nu a dat o idee explicită» (aceeași propoziție în patru fișiere).** Se șterge propoziția «Cat timp planul e pe pauza (`CLAUDE.md`, «Calendar/plan»), nu iei urmatorul item: lucrezi doar pe ideea data de Andreea sau pe brief.» din:
- `instagram_carousel_prompt.md` rd. 38; `instagram_photo_prompt.md` rd. 30; `instagram_post_prompt.md` rd. 42; `instagram_reels_prompt.md` rd. 30.
Rămâne în fiecare: «… ("Plan de continut"). Daca nu exista plan aprobat (doar ciorna) sau s-a epuizat, ii propui un plan nou la cererea ei inainte sa continui …» (restul rândului neschimbat).

**P-D2 — «Ideea de conținut a Andreei» (patru fișiere).** Actual: «iei itemul din planul aprobat, cat timp nu e pe pauza, sau ceri un plan nou la cererea ei» → Propus: «iei itemul din planul aprobat sau ceri un plan nou la cererea ei». Rânduri: `instagram_carousel_prompt.md` 165; `instagram_photo_prompt.md` 138; `instagram_post_prompt.md` 113; `instagram_reels_prompt.md` 103.

**P-D3 — «Pasul următor (Next)».** Actual: «un item din plan doar cand planul nu e pe pauza» → Propus: «un item din plan» (restul parantezei neschimbat). Rânduri și forma întreagă:
- `instagram_photo_prompt.md` rd. 136: «(nu o intrebare de fapt catre Andreea; un item din plan; Stories doar daca itemul din plan sau Andreea le cere)»
- `instagram_post_prompt.md` rd. 111: «(nu o intrebare de fapt catre Andreea; un item din plan) sau varianta TikTok»
- `instagram_reels_prompt.md` rd. 101: «(nu o intrebare de fapt catre Andreea; un item din plan)»
- `instagram_stories_prompt.md` rd. 115: «(nu o intrebare de fapt catre Andreea; un item din plan)»

**P-D4 — `instagram_reels_prompt.md` rd. 96.**
Actual: «Daca ideea a venit dintr-un plan activ din `plan_continut.md` (planul e acum pe pauza), orchestratorul marcheaza itemul respectiv "facut" acolo.»
Propus: «Daca ideea a venit dintr-un plan activ din `plan_continut.md`, orchestratorul marcheaza itemul respectiv "facut" acolo.»

**P-D5 — `instagram_stories_prompt.md` rd. 14.**
Actual: «Stories se fac pentru un item din planul activ sau la cererea ei; cât planul e pe pauză, doar la cererea ei (Andreea, 14.11.2026).»
Propus: «Stories se fac pentru un item din planul activ sau la cererea ei (Andreea, 14.11.2026).»

**P-D6 — `director_marketing.md` rd. 87.**
Actual: «`context/plan_continut.md` e doar un indicator: «planul activ: <cale>» sau «pe pauza»; il actualizeaza orchestratorul.»
Propus: «`context/plan_continut.md` e doar un indicator: «planul activ: <cale>»; il actualizeaza orchestratorul.»

**P-D7 — `studio_campanie.md` rd. 23 (sfârșitul pct. «Andreea nu e întrebată între pași»).**
Actual: «Cât planul e pe pauză (Andreea, 14.11), Studio pornește doar la cererea ei explicită; `director-marketing` nu propune slot și nu măsoară ritmul. La reluarea planului: `director-marketing` stabilește în ce zi din plan cade slotul Studio și măsoară proba; nu alege produsul, conceptul sau hook-ul.»
Propus: «`director-marketing` stabilește în ce zi din plan cade slotul Studio și măsoară proba; nu alege produsul, conceptul sau hook-ul.»

**P-D8 — `studio_campanie.md` rd. 73 («Proba»).**
Actual: «Cât planul e pe pauză (Andreea, 14.11), Studio pornește doar la cererea ei explicită. La reluarea planului: un item Studio intră în plan propus de director; aprobarea planului de către Andreea îl aprobă (Andreea, 14.11.2026), fără o aprobare separată.»
Propus: «Un item Studio intră în plan propus de director; aprobarea planului de către Andreea îl aprobă (Andreea, 14.11.2026), fără o aprobare separată.»

### P-E. `verificare.md` și `context/content_strategy.md`

**P-E1 — `verificare.md` rd. 210.**
Actual: «- [ ] Ideea vine din planul activ (indicat în `context/plan_continut.md`; aprobat, cât timp nu e pe pauză; sau a dat-o Andreea explicit; sau vine din brief).»
Propus: «- [ ] Ideea vine din planul activ (indicat în `context/plan_continut.md`; aprobat; sau a dat-o Andreea explicit; sau vine din brief).»

**P-E2 — `content_strategy.md` rd. 27.**
Actual: «`content_agent/context/plan_continut.md` indica doar planul activ sau pauza.» → Propus: «`content_agent/context/plan_continut.md` indica doar planul activ.»

**P-E3 — `content_strategy.md` rd. 32.**
Actual: «2. Daca planul nu e pe pauza (`CLAUDE.md`, «Calendar/plan») si exista un plan cu status **aprobat**» → Propus: «2. Daca exista un plan cu status **aprobat**»

**P-E4 — `content_strategy.md` rd. 38.**
Actual: «… orchestratorul o intreaba daca vrea un plan nou inainte sa continui (cat timp planul e pe pauza, doar la cererea ei) (agentii nu o intreaba direct; A11). Daca planul e pe pauza si cererea nu da o idee: nu iei niciun item; orchestratorul o intreaba ce idee vrea (GRESELI 5, „alegerea ideii”).»
Propus: «… orchestratorul o intreaba daca vrea un plan nou inainte sa continui (agentii nu o intreaba direct; A11).»

### P-F. Evidența orchestratorului și rezumatul limitelor

**P-F1 — `STARE.md` (evidență; `orchestrator.md` pct. 6a; textul se dă pentru aprobare, ca în G15).**
- rd. 6: «**PLANUL E PE PAUZĂ**; nu există plan activ.» → «Planul activ: vezi `context/plan_continut.md`.»
- rd. 39: se șterge «(acum: pe pauză)» din «`context/plan_continut.md` e doar indicator (acum: pe pauză); statusuri …» → «`context/plan_continut.md` e doar indicator; statusuri …»
- rd. 54: se șterge rândul «- La reluarea planului: pauza e activă; planul 16–22.11 e aprobat, dar pus pe pauză.»

**P-F2 — `LIMITE-CE-POT-FACE.md` rd. 30 (doar dacă fișierul rămâne; X7).**
Actual: «Nu postează; nu ridică o pauză; nu extinde o sarcină; nu decide strategia editorială (ce se postează, când, cu ce unghi); nu pornește agenți pe o idee care nu e în planul aprobat.»
Propus: «Nu postează; nu extinde o sarcină; nu decide strategia editorială (ce se postează, când, cu ce unghi); nu pornește agenți pe o idee care nu e în planul aprobat.»
- Dacă X7 se decide `[b]` (fișierul se șterge), punctul dispare.

## 3. D-INTERZIS — texte exacte pe fișier

Locul unic după decizia ei: `REGULI-COMUNE.md` §2 (Threads, comentariu fixat); `context/reguli_imagini.md` rd. 60 (Canva; rămâne neschimbat: «Canva (nicăieri).»).

### I-0. Locul unic

**I-1 — `REGULI-COMUNE.md` rd. 18 (§2).**
Actual: «TikTok + Instagram (feed și Reels). Fără Threads. Stories doar ca format propus de director în plan sau la cererea ei (Andreea, 14.11.2026).»
Propus: «TikTok + Instagram (feed și Reels). Fără Threads. Fără comentariu fixat pe TikTok; trimiterea la IG merge doar în bio și caption. Stories doar ca format propus de director în plan sau la cererea ei (Andreea, 14.11.2026).»
- Sursa: `preferinte.md` rd. 79 (30.09: «nu vreau comentarii de fixat..mi se par aiurea»; «Linkul/trimiterea la IG merge doar în bio și caption»). Aceeași substanță, mutată într-un singur loc; nu e regulă nouă.

### I-A. «Fără comentariu fixat» (se șterge copia)

**I-A1 — `agent-carusel.md` rd. 67 (pct. 30).** Actual: «… sunet original. Fără comentariu fixat. Fără Threads; Stories doar dacă itemul din planul activ sau Andreea le cere.» → Propus: «… sunet original. Stories doar dacă itemul din planul activ sau Andreea le cere.» (Stories rămâne: e regulă pozitivă, nu interdicție din lista ei.)

**I-A2 — `agent-postare.md` rd. 55 (pct. 22).** Actual: «… sau sunet original. Fără comentariu fixat (Andreea, 2026-09-30).» → Propus: «… sau sunet original.»

**I-A3 — `director-marketing.md` rd. 49 (pct. 20).** Actual: «melodie propusă `[DE APROBAT]`, fără comentariu fixat) și Instagram» → Propus: «melodie propusă `[DE APROBAT]`) și Instagram»

**I-A4 — `prompts/director_marketing.md` rd. 6–7.** Actual: «… alternativă: sunet original); **fără comentariu\n> fixat** — decizia Andreei 2026-09-30) si pentru **Instagram (feed si Reels)**» → Propus: «… alternativă: sunet original)) si pentru **Instagram (feed si Reels)**» — mai exact: «melodie propusă `[DE APROBAT]` (titlu + artist; existența o verifică Andreea când alege sunetul în aplicație; alternativă: sunet original)) si pentru **Instagram (feed si Reels)**». Corectura de formă: parantezele se închid o singură dată, deci textul curat este: «… (titlu + artist; existența o verifică Andreea când alege sunetul în aplicație; alternativă: sunet original) si pentru **Instagram (feed si Reels)** (caption + max 5 hashtag-uri).» (rd. 6 încheie parantezele TikTok după «sunet original»; din text dispar doar «; **fără comentariu fixat** — decizia Andreei 2026-09-30», iar parantezele rămân echilibrate: deschisă la «TikTok (titlu», închisă după «max 5 hashtag-uri, melodie propusă … sunet original)»).
- Notă de aplicare: citatul actual are paranteza TikTok deschisă la «(titlu, caption …» și închisă după «decizia Andreei 2026-09-30)»; după ștergere paranteza se închide după «alternativă: sunet original)».

**I-A5 — `instagram_carousel_prompt.md` rd. 12–13.** La fel ca I-A4: se șterge «; **fără comentariu\n> fixat** — decizia Andreei 2026-09-30», iar paranteza TikTok se închide după «alternativă: sunet original)»; apoi «si pentru **Instagram feed** (caption + max 5 hashtag-uri).» rămâne.
**I-A6 — `instagram_post_prompt.md` rd. 17–18.** Identic cu I-A5.

**I-A7 — `instagram_carousel_prompt.md` rd. 142.** Se șterge rândul: «Fără comentariu fixat pe TikTok (Andreea, 2026-09-30: „nu vreau comentarii de fixat”) — trimiterea la IG merge doar în bio și caption.»
**I-A8 — `instagram_post_prompt.md` rd. 95.** Se șterge același rând.

**I-A9 — `verificare.md` rd. 191.** Se șterge rândul: «- [ ] **Niciun comentariu fixat** pe TikTok *(Andreea, 2026-09-30: „nu vreau comentarii de fixat”)*; trimiterea la IG doar în bio și caption.» (§5b-IG rămâne cu rd. 188–190.)

**I-A10 — `sablon-PENTRU-ANDREEA.md` rd. 54.** Actual: «**Sunet:** {{ca la «Ce ai de făcut», punctul 3}}. Fără comentariu fixat.» → Propus: «**Sunet:** {{ca la «Ce ai de făcut», punctul 3}}.»

### I-B. «Fără Threads» (se șterge copia)

**I-B1 — `agent-carusel.md` rd. 67:** vezi I-A1 (în aceeași propoziție).
**I-B2 — `agent-poza.md` rd. 57 (pct. 26).** Actual: «26. Nu faci git și nu publici nimic. Fără Threads; Stories doar dacă itemul din planul activ sau Andreea le cere.» → Propus: «26. Nu faci git și nu publici nimic. Stories doar dacă itemul din planul activ sau Andreea le cere.»
- `auditor-reguli.md` rd. 21 («Reguli învechite: … (Threads, Canva, comentariu fixat, poză reală ca rezervă …)») rămâne: e lista de exemple a ceea ce caută auditorul, nu interdicție. Neatins.

### I-C. «Fără Canva» (se șterge copia; locul unic: `reguli_imagini.md` rd. 60)

**I-C1 — `agent-carusel.md` rd. 60 (pct. 25).** Actual: «… prompt nou complet doar la greșeli mari. Fără Canva.» → Propus: «… prompt nou complet doar la greșeli mari.»
**I-C2 — `agent-carusel.md` rd. 59 (pct. 25a, sfârșitul).** Actual: «… `content_agent/knowledge/examples/2026-11-19-5-concepte-vizuale-social-media.text.derivat.md`; textul se generează direct în prompt, fără Canva).» → Propus: «… `.text.derivat.md`; textul se generează direct în prompt).»
**I-C3 — `agent-poza.md` rd. 55 (pct. 24).** Actual: «… nu faci „variante” și teste multiple, nu pui Canva și nu pui mențiunea „ilustrație AI”.» → Propus: «… nu faci „variante” și teste multiple și nu pui mențiunea „ilustrație AI”.»
**I-C4 — `instagram_carousel_prompt.md` rd. 87 (sfârșitul).** Actual: «… poza ei de referinta; textul se genereaza in prompt, fara Canva).» → Propus: «…; textul se genereaza in prompt).»
**I-C5 — `instagram_carousel_prompt.md` rd. 97.** Actual: «prompt nou complet doar la greseli mari (fara Canva — Andreea, 2026-09-29); prompturile descriu si zona libera pentru text.» → Propus: «prompt nou complet doar la greseli mari; prompturile descriu si zona libera pentru text.»
**I-C6 — `unelte.md` rd. 14.** Actual: «| Text pe imagine | ChatGPT (textul in prompt) | Andreea | **fara Canva** (Andreea, 2026-09-29: „fara Canva!!!”) |» → Propus: «| Text pe imagine | ChatGPT (textul in prompt) | Andreea | textul se cere direct in prompt, intre ghilimele |» (formularea reia agent-carusel pct. 25: «Textul de slide se cere direct în prompt, între ghilimele»; nu e regulă nouă).
**I-C7 — `unelte.md` rd. 11 și 13 (opțional, decizia ei).** Actual rd. 11: «`context/reguli_imagini.md` §4; nu e Canva și nu e «editare».» → Propus: «`context/reguli_imagini.md` §4; nu e «editare».» Actual rd. 13: «`prompts/studio_campanie.md`; nu e Canva și nu e colaj.» → Propus: «`prompts/studio_campanie.md`; nu e colaj.» Sunt delimitări (ce nu e retușul), nu interdicții; le includ pentru coerență cu «loc unic», dar pot rămâne dacă ea preferă.
**I-C8 — `instagram_carousel_prompt.md` rd. 87, «fara aspect de template Canva» (opțional, decizia ei).** Citat din `abordare-noua/07:24` («Evită aspectul de template Canva»), cuvintele ei verbatim; criteriu estetic, nu interdicție de unealtă. Propun să rămână cum e. Dacă vrea Canva doar la locul unic: «fara aspect de template» (cum e deja în `agent-carusel.md` 25a). `07:24` și `07:47` NU se ating.

- Neatinse (loc unic): `context/reguli_imagini.md` rd. 36 («… nu e «editare» sau Canva») și rd. 60 («Canva (nicăieri).»); `abordare-noua/07` (verbatim); `preferinte.md` (jurnal); `STARE.md` rd. 32 (istoric).

## 4. Ordinea de aplicare și lista fișierelor atinse (pentru pasul 5, auditul pe lot)

Dacă aprobă: 1) `REGULI-COMUNE.md` (I-1) primul, ca locul unic să existe înainte de ștergerea copiilor; 2) `CLAUDE.md` (P-A1–P-A4); 3) `orchestrator.md` (P-B); 4) fișele `agent-carusel.md`, `agent-postare.md`, `agent-poza.md`, `agent-reels.md`, `agent-stories.md`, `creative-director.md`, `director-marketing.md`, `research.md`, `verificator-fapte.md` (P-C, I-A1–A3, I-B2, I-C1–C3); 5) prompturi: `instagram_carousel_prompt.md`, `instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `director_marketing.md`, `studio_campanie.md` (P-D, I-A4–A8, I-C4–C5); 6) `verificare.md` (P-E1, I-A9); `content_strategy.md` (P-E2–E4); 7) `sablon-PENTRU-ANDREEA.md` (I-A10); `unelte.md` (I-C6, opțional I-C7); 8) `STARE.md` (P-F1, evidență); `LIMITE-CE-POT-FACE.md` (P-F2, dacă rămâne); 9) `preferinte.md`: doar intrarea datată de aplicare (pasul 6). Apoi, la cererea ei, rulez pe lot: `audit/2026-11-25-pauza-interzis-texte-exacte-dupa-aplicare.md`.
- Marginal: `CLAUDE.md` rd. 66 conține «dupa o pauza» (în sensul «după o perioadă», nu pauza planului): NU se atinge.

## 5. Evidența citirii

**Citite integral, în această rulare:**
- `delegari/cereri/2026-11-25-auditor-reguli-pauza-interzis-texte.md` (1–7); `audit/2026-11-24-a1-varianta-curata.md` (1–389)
- `GRESELI-CARE-NU-SE-REPETA.md` (1–30); `context/abordare-noua/00-CITESTE-ma.md` (1–13); `REGULI-COMUNE.md` (1–45)
- `content_agent/CLAUDE.md`: integral din textul primit în contextul sesiunii; rândurile 55–66 recitite direct din fișier (Read)
- `LIMITE-CE-POT-FACE.md` (1–30); `context/plan_continut.md` (1–3)

**Citite parțial (intervale exacte):**
- `orchestrator.md`: rd. 44–53; `verificare.md`: rd. 186–213; `unelte.md`: rd. 1–20; `sablon-PENTRU-ANDREEA.md`: rd. 48–57
- `context/preferinte.md`: rd. 1336–1346; restul doar Grep («pauz», «Canva», «Threads», «comentariu fix»)
- `context/content_strategy.md`: rd. 22–43; `context/reguli_imagini.md`: rd. 56–63
- `prompts/director_marketing.md`: rd. 1–12, 84–89; `instagram_carousel_prompt.md`: rd. 10–15, 36–39, 85–89, 138–143; `instagram_post_prompt.md`: rd. 14–19, 40–44, 92–96, 108–115; `instagram_photo_prompt.md`: rd. 28–32, 132–139; `instagram_reels_prompt.md`: rd. 28–32, 94–104; `instagram_stories_prompt.md`: rd. 12–16, 106–117; `studio_campanie.md`: rd. 21–24, 72–74
- `.claude/agents/agent-carusel.md`: rd. 57–68; `agent-poza.md`: rd. 54–57; `director-marketing.md`: rd. 47–50
- Doar Grep (rândurile din fișe, cu textul întreg al rândului): `agent-postare.md`, `agent-reels.md`, `agent-stories.md`, `creative-director.md`, `research.md`, `verificator-fapte.md`, `auditor-reguli.md`, `STARE.md` (rd. 6, 39, 54 din rezultatul Grep)

**Necitite (motiv):** `abordare-noua/01–07`, `context/instagram_brand_strategy_profile.md`, `identitate_vizuala.md`, `tone_of_voice.md`, `limba_romana_beauty.md`, `prompts/README.md`, fișele din `.claude/agents/` neatinse de textele de mai sus (inclusiv `visual-designer.md`, `arbitru.md`, `auditor-copywriting.md`, `verificator-imagini.md`), `knowledge/`: nu sunt atinse de textele propuse; nu au fost recitite integral azi, deci NEVERIFICAT pentru orice concluzie care le-ar privi. `preferinte.md` rd. 1–1335: doar Grep. `outputs/`: nu l-am citit (fișa §3 pct. 2). `knowledge/` n-a intrat în Grep.

Declar în plus: am citit în plus față de lista din fișă `LIMITE-CE-POT-FACE.md`, `sablon-PENTRU-ANDREEA.md`, `unelte.md` (parțial), `STARE.md` (Grep).

## 6. Constatările, pe grupe

**Grupa 1 — confirmate direct în sursă:** toate citatele «Actual» din §2 și §3, la rândurile de azi (Read sau Grep cu textul întreg al rândului); aceste locuri nu sunt încă aplicate (confirmat și de `preferinte.md` rd. 1340: «G7.4 și celelalte «pauză» (D-PAUZĂ)» neaplicate); `comentariu fixat` nu e în `REGULI-COMUNE.md` §2 (azi doar «Fără Threads»); `LIMITE-CE-POT-FACE.md` rd. 30 încă are «nu ridică o pauză»; `plan_continut.md` azi nu conține «pe pauza», dar descrierea lui «sau «pe pauza»» e în `CLAUDE.md` 58/166, `director_marketing.md` 87, `content_strategy.md` 27, `director-marketing.md` 75.

**Grupa 2 — neconfirmate:** (N1) dacă există clauze de pauză în fișiere necitite integral sau în `knowledge/`: Grep pe tot repo-ul (fără `outputs/`, `audit/`, `delegari/`, `knowledge/`, `preferinte.md`) n-a găsit altele, dar `knowledge/` n-a intrat în Grep; (N2) dacă prompturile `instagram_stories_prompt.md` și `instagram_photo_prompt.md` mai au o a doua mențiune «Canva»/«fixat» pe rânduri pe care Grep nu le-a returnat (Grep case-insensitive: nu).

**Grupa 3 — ipoteze:** (I1) citesc «Studio pornește doar la cererea ei explicită» ca parte a clauzei de pauză: după ștergere, Studio pornește ca item din plan (cum spun și `studio_campanie.md` și `orchestrator.md` rd. 47, după aprobarea planului); dacă ea vrea ca o cerere explicită Studio să pornească oricând, asta e deja în rutare («seria Studio», `CLAUDE.md`, «Rutare»); (I2) propoziția din P-C14 («dacă există») acoperă cazul «idee a ei, fără brief» fără nicio clauză nouă; (I3) I-A4/I-A5/I-A6: textul curat reia doar parantezele existente, fără alt conținut; (I4) I-C6 folosește formularea din `agent-carusel.md` pct. 25; dacă ea vrea coloana goală, se pune «—».

**Grupa 4 — decizii ale Andreei:** (a) aprobarea textelor P-A–P-F și I-0–I-C pe fișier; (b) I-C7 (delimitările «nu e Canva») și I-C8 («template Canva», cuvintele ei din `07`): se pot lăsa; (c) P-F1 (STARE) e evidență (orchestrator), dar o dau pentru aprobare; (d) P-F2 depinde de X7; (e) D4 (cuvintele ei din 14.11 din `abordare-noua/00` rd. 12–13 și `02` rd. 3) rămâne deschis și separat de această cerere.

## 7. Reguli verificate (✓/✗)

- Citire obligatorie integrală: ✗ parțial (§5); declarat «verificare incompletă», fără CURAT.
- Contradicții (cele două citate, fișier:rând, regula care câștigă, corectura): ✓ pentru toate cele 40+ locuri; regula care câștigă pentru toate: `preferinte.md` rd. 1345 (decizia ei, 25.11, `[a]`), peste textele de 14.11–15.11 care introduceau clauzele (rd. 834, 873, 918).
- Reguli învechite: ✗ găsite: clauzele de pauză (rd. 221: «se aplică doar la o nouă pauză»; rd. 1316: «pauza s-a încheiat») și copiile interdicțiilor (7 locuri «comentariu fixat», 2 «Threads», 8 «Canva»).
- Ordinea de prioritate: ✓ (`abordare-noua/` nu spune nimic despre clauze; decizia ei din 25.11 câștigă; locul unic doar ca loc al regulii).
- Dubluri care pot diverge: ✗ (interdicțiile în 17 locuri; clauzele de pauză în ~40 de locuri); propun loc unic conform deciziei: `REGULI-COMUNE.md` §2 și `reguli_imagini.md`.
- Trimiteri rupte: ✓ după ștergere nu rămâne nicio trimitere la clauze șterse (am scos și «(`CLAUDE.md`, «Calendar/plan»)» din propozițiile pe pauză); `CLAUDE.md`, «Calendar/plan» rămâne secțiune existentă (rd. 58).
- Reguli imposibile: nu se aplică.
- Sursă și statut: ✓ (I-1 reia rd. 79 din jurnal; restul sunt ștergeri aprobate ca direcție la rd. 1345; textul exact așteaptă aprobarea ei).
- Aceeași sarcină, instrucțiuni diferite: ✓ după aplicare (aleg-ideea: același text în `CLAUDE.md`, fișe și prompturi).
- Pasul 0 (tip → surse): ✓ nu e atins.
- BLOCANT marcat: niciun conflict nerezolvabil în siguranță (la fiecare diferență există decizia ei din 25.11).
- Fiecare punct: fișier, rând, text actual, text propus: ✓.
- Nu propun reguli noi: ✓ (I-1 mută o regulă existentă).
- N-am modificat nicio regulă și n-am atins `outputs/`; am scris doar acest fișier în `content_agent/audit/`: ✓.
- Dezvoltarea observațiilor (`REGULI-COMUNE.md` §1): nu se aplică. Git/publicare: nu se aplică.
