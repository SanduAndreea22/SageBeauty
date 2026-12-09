# FULL PROJECT AUDIT & CLEANUP — Beauty Brand | Editorial System Reset (14.11.2026)

> Auditor. **Nu am modificat, șters sau mutat nimic** (singurul fișier scris este acesta; versiunea 1 a fost scrisă greșit în `outputs/rapoarte/`, vezi sfârșitul). Raportul urmează EXACT cele 8 puncte din cererea ei, cu categoriile **PĂSTRĂM / CORECTĂM / ARHIVĂM / ELIMINĂM**. Fără strategie nouă: unde direcția ei nu răspunde, scriu **DECIDE ANDREEA**.
> **Domeniul (literal, Andreea 14.11: «Vreau să verifici fix ce am dat eu»):** (1) cele 7 fișiere din `content_agent/`: `CLAUDE.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`, `STARE.md`, `orchestrator.md`, `unelte.md`, `verificare.md`; (2) tot `content_agent/prompts/`; (3) tot `.claude/agents/`. **Etalon** (nu e auditat): `content_agent/context/abordare-noua/00–05`. **În afara domeniului** (nu e auditat; apare doar ca «trimite la…» sau «dependență în afara domeniului», fără verdict): `context/*` (altul decât etalonul), `knowledge/`, `/CLAUDE.md` din rădăcină, configurări `.claude/` în afara `agents/`, `outputs/`. Citații: `fișier:rând`; `content_agent/CLAUDE.md` îl citez după secțiune (am primit textul fără numere de rând).

**Rezumat (≤15 rânduri).** Verdict: **CONFLICTE**, 8 BLOCANTE (nr. 1, 2, 3, 5, 9, 15, 18, 22 din secț. 2.3). (1) Dintre cele 14 fișe de agent, doar `director-marketing` trimite la etalon (`:63`); niciun prompt din `prompts/` și niciun alt agent nu cunoaște cele 5 rubrici, poziționarea sau paleta de testat. (2) Rubricile nu sunt separate de formate: `CLAUDE.md` numește formatele «tipuri de conținut», iar șablonul de brief (`prompts/director_marketing.md:106–138`) nu are câmp «Rubrică». (3) 29 de contradicții, dintre care 11 față de etalon (public, Reels, Stories, TikTok, ritm, KPI, fotografii reale, «dau note», paleta, recognoscibilitate, prioritate la conflict). (4) Regula din 14.11 «produse reale pe imagini și la educațional» e contrazisă în 8 locuri din domeniu, inclusiv `verificator-imagini`. (5) Lista de agenți din `CLAUDE.md` = fișierele din `.claude/agents/` (14/14). **Ce decide Andreea:** secț. 8.

---

## 1. Inventarul materialelor verificate

**✔ citit integral · ◐ parțial · ✘ necitit.**
- **Etalon (neauditat):** `context/abordare-noua/00-CITESTE-ma.md`, `01-strategie-de-crestere.md`, `02-rubrici-editoriale.md`, `03-directie-vizuala-pe-rubrici.md`, `04-identitate-vizuala-recunoastere.md`, `05-analiza-de-duminica.md` — ✔.
- **Cele 7 fișiere:** `content_agent/CLAUDE.md` ✔ (text primit în context), `GRESELI-CARE-NU-SE-REPETA.md` ✔, `REGULI-COMUNE.md` ✔, `STARE.md` ✔ (181 rd.), `orchestrator.md` ✔, `unelte.md` ✔, `verificare.md` ✔.
- **`prompts/` (8):** `README.md` ✔, `director_marketing.md` ✔, `instagram_photo_prompt.md` ✔, `instagram_post_prompt.md` ✔, `instagram_reels_prompt.md` ✔, `instagram_carousel_prompt.md` ✔, `instagram_stories_prompt.md` ✔, `studio_campanie.md` ✔.
- **`.claude/agents/` (14), toate ✔:** `director-marketing`, `agent-postare`, `agent-carusel`, `agent-poza`, `agent-reels`, `agent-stories`, `creative-director`, `visual-designer`, `verificator-fapte`, `verificator-imagini`, `auditor-reguli`, `auditor-copywriting`, `research`, `arbitru`.
- **Frontmatter (14):** `name` = numele fișierului în toate; `description` prezent; `tools` valide. Observație: `auditor-*`, `verificator-*`, `arbitru` au `Write` fără `Edit` (interdicțiile «nu modifici» sunt doar text); doar `research` are `WebSearch, WebFetch`.
- **Lista de agenți din `CLAUDE.md` («Echipa ca agenți separați») = fișierele din `.claude/agenți/`:** 14 = 14, nimeni lipsă, nimeni în plus. Cei 5 «retrași» menționați în text (paznic-reguli, editor, evaluator-romana, corector-logica, verificator) nu sunt în `.claude/agents/` (corect).

**Trimiteri din domeniu către afara lui (doar notate, neauditate):** trimite la `context/` (brand, audience, tone_of_voice, content_strategy, identitate_vizuala, reguli_imagini, limba_romana_beauty, instagram_brand_strategy_profile, plan_continut, haine_folosite, hashtaguri, preferinte), `knowledge/` (produse_incercate, despre_mine, analiza_ten, profilul_meu, profil_frumusete, examples, poze, curs) și `outputs/…` (log, briefuri, rapoarte, _verificari, studio, planuri). Existența lor nu e verificată; nu le număr ca trimiteri rupte.

### Dependențe în afara domeniului (reguli definite DOAR în afară, pe care cele 3 seturi se bazează; fără verdict)
`tone_of_voice.md` (caption IG, locul întrebării, hook-uri, hashtag-uri/emoji — loc unic pentru D8 și pentru regula întrebării); `reguli_imagini.md` (metoda ChatGPT, verificarea mărită §5, regula 14.11 §5b, «poza reală nu se propune ca rezervă»); `identitate_vizuala.md` (regulile vizuale, paleta, «compoziție diferită»); `content_strategy.md` (ritm «7/săpt», decizia despre Reels, piloni, planul implicit); `plan_continut.md` (planul și bannerul de pauză); `instagram_brand_strategy_profile.md` (citit de toate fișele, «la conflict câștigă profilul»); `limba_romana_beauty.md` («Cuvinte de evitat»); `produse_incercate.md` și celelalte `knowledge/` (termenii ei); `preferinte.md` (jurnalul). Unde o corectură din domeniu depinde de una din ele, o spun.

---

## 2. Problemele identificate

### 2.1 Arhitectura editorială: cele cinci rubrici (punctul 2)
Forma ei originală, în `context/abordare-noua/02-rubrici-editoriale.md` rd. 7–45, nemodificată de mine:
- **01. Beauty Stories** — «Povești în care produsele devin parte dintr-un moment.» (exemple: «Zile gri, buze colorate.» / «Un lipstick pentru o seară specială.» / «Ce aleg când am doar cinci minute.» / «Micul meu ritual de duminică.») ✓ identic cu cererea ei.
- **02. The Honest Verdict** — «Review-uri reale, fără obligația de a lăuda produsul.»
- **03. Beauty Face-Off** — «Comparăm produse și invităm oamenii să aleagă.»
- **04. Beauty Diaries** — «Momente personale, preferințe și ritualuri.»
- **05. The Beauty Club** — «Oamenii nu doar citesc, ci participă.»
- Completare (rd. 47–49): educaționalul poate intra în orice rubrică; nu e rubrică separată.

**Cum le folosește fiecare agent (citire integrală + grep în domeniu): nimeni.** Numele rubricilor: 0 apariții în `.claude/agents/` și în `prompts/`; în domeniu apar doar în `STARE.md:6` și în etalon. `director-marketing.md:63` doar îl trimite să citească folderul `abordare-noua/`; nici fișa, nici șablonul de brief nu au câmp «Rubrică».

**Denumiri diferite pentru același concept (nu redenumesc; DECIDE ANDREEA — BLOCANT de vocabular):**
| 02 (original) | `03-directie-vizuala-pe-rubrici.md` | `01-strategie-de-crestere.md` |
|---|---|---|
| 02 The Honest Verdict | «Honest Reviews» (rd. 7) | pilon «Review-uri sincere» (rd. 35) |
| 03 Beauty Face-Off | «Comparisons» (rd. 9) | pilon «Comparații și teste» (rd. 37) |
| 05 The Beauty Club | «Community» (rd. 11) | «comunitate» (rd. 25, 56) |
| 04 Beauty Diaries | *fără stil descris în 03* | – |
Numerotarea «01–05» există și la rubrici (02) și la piloni (01), cu conținut diferit. Relația piloni 01 ↔ rubrici 02 nu rezultă din textul ei → **DECIDE ANDREEA**.

### 2.2 Rubrici confundate cu formate (punctul 3: rubrica = CE; formatul = CUM; idee → rubrică → format)
| Loc exact | Confuzia | De ce trebuie corectat |
|---|---|---|
| `content_agent/CLAUDE.md`, «Ce faci»: «Cinci tipuri de continut, fiecare cu propriul agent…» + tabelul poză/postare/reel/carusel/stories | formatele sunt numite «tipuri de conținut» | rubrica lipsește; «tip» e deja alt concept (EXPERIENȚĂ/EDUCAȚIONAL/MIXT) |
| `content_agent/CLAUDE.md`, «Rutare» («pachet = poză + postare/carusel») | «pachet» definit prin formate | idee → format direct |
| `prompts/director_marketing.md:106–109`: `BRIEF #[N] — [tip] — [idee]`, `Pilon: [Educatie / Culise-conexiune / Dovada / Valori]`, `Tip: [crestere / brand]`, `TIP DE CONTINUT` | «tip» = format; trei alte axe (pilon, tip-obiectiv, tip-sursă); **fără Rubrică** | brief fără rubrică |
| `prompts/README.md:30–37` (rutare pe cuvânt) | rutează doar pe format | |
| `agent-carusel.md:100`, `agent-reels.md:87` («tip: carusel/reel, categoria din `content_strategy.md`») | «tip» = format; «categorie» = încă o axă (dependență în afara domeniului) | |
| `prompts/studio_campanie.md:10`: «Tip NOU de conținut: STUDIO» | o serie numită tip | |
| `prompts/instagram_*_prompt.md` (carusel/postare/reels/stories/poză): titlurile «Agent N» = formate; niciunul nu cere rubrica | | |
| `01-strategie-de-crestere.md` rd. 41–45 «Strategia de format» (textul ei, etalon) | amestecă format și tip | textul ei NU se atinge |
**Axe în sistem (în domeniu):** rubrică (doar în etalon), format, tip-sursă (EXPERIENȚĂ/EDUCAȚIONAL/MIXT/STUDIO), tip-obiectiv (creștere/brand), pilon. Ea a spus: rubricile ≠ tipuri de conținut; educaționalul poate intra în orice rubrică; tip și format rămân axe separate (`00:7`). **Cum se așază tip-sursă / tip-obiectiv / pilon lângă rubrică și format = DECIDE ANDREEA (BLOCANT).**

### 2.3 Contradicții (A = etalon sau alt text al ei; B = în domeniu)
«În vigoare» conform `00:5` (Andreea acum › restul); între două lucruri spuse tot azi câștigă cel mai nou.
| Nr | A | B (în domeniu) | În vigoare |
|---|---|---|---|
| 1 Public | `01:25` «femei 24–35 ani, din România» | `REGULI-COMUNE.md:20` (§3) «FĂRĂ limită de țară și de vârstă»; `prompts/director_marketing.md:19`; `director-marketing.md` reg. 4; `research.md` §2 pct. 1 | 01 (14.11 > 22.10); **DECIDE ANDREEA — BLOCANT** |
| 2 Piloni / rubrici | `01:35–39` 5 piloni cu %; `02` 5 rubrici | `prompts/director_marketing.md:55–56, 109`; `verificare.md:55–58`; `agent-stories.md` reg. 15; `instagram_reels_prompt.md:10–12`; `instagram_stories_prompt.md:9–11`; tabelul «Loc unic» din `CLAUDE.md` («piloni» → content_strategy, dependență) | **DECIDE ANDREEA — BLOCANT** |
| 3 Reels (pondere) | `01:42` «35% Reels», `:51` «Joi: Reel» | `agent-reels.md` rol («rare… nu se readuce în discuție»); `director-marketing.md` reg. 17; `instagram_reels_prompt.md:31`; `CLAUDE.md` («Reels» doar la cerere) | **DECIDE ANDREEA — BLOCANT** |
| 4 Reels (conținut) | `01:44` «Reels: produsul, textura, aplicarea sau rezultatul, nu imagini decorative» | `instagram_reels_prompt.md:47`, `agent-reels.md` reg. 2: «Doar avatarul ElevenLabs… fără cadre separate de mâini/produs» | **DECIDE ANDREEA** |
| 5 Stories | `01:17, 51–52, 56` | `REGULI-COMUNE.md:17` (§2) «Fără Story»; `CLAUDE.md` «Platforme»; `unelte.md:22`; `agent-stories.md` reg. 1–3, 16; `instagram_stories_prompt.md:14, 31, 78` | **DECIDE ANDREEA — BLOCANT** |
| 6 Platforme | `01` = doar Instagram (TikTok 0 apariții) | RC §2; `CLAUDE.md`; `unelte.md:19`; toate prompturile și fișele: livrare TikTok | **DECIDE ANDREEA** |
| 7 Ritm | `01:52` «4 postări/săpt»; `:64` «mai multe postări ≠ mai multă creștere» | `director_marketing.md:85`, `director-marketing.md` reg. 16 trimit la «7/săpt» definit în `content_strategy.md` (dependență în afara domeniului); `STARE.md` conține ritmul 14–16 în istoric | 01 → **DECIDE ANDREEA** |
| 8 KPI | `01:55, 59` prioritate vizualizări de la non-urmăritori; 4.000–6.000 vizualizări/30 zile | `prompts/director_marketing.md:49` «Succesul = încrederea, nu vanitatea… vizualizările sunt context»; `director-marketing.md` reg. 9 | **DECIDE ANDREEA** |
| 9 Fotografii reale | `01:48` «fotografii reale cu produsele, swatch-uri, aplicarea, ambalaj» | `unelte.md:14` «poza reală cu produse nu se postează (2026-10-04)»; `agent-poza.md` reg. 22–24 («nu propui poza reală ca rezervă»; «Andreea nu face poze»); `agent-postare.md` reg. 19; `instagram_carousel_prompt.md:85`; `verificator-imagini.md` reg. 20 (regula-sursă: `reguli_imagini.md`, dependență) | 01; echipa nu poate face fotografii → **DECIDE ANDREEA — BLOCANT** |
| 10 Chip AI | `01:47` «nu mai folosim aproape exclusiv același chip generat AI» | `agent-poza.md` reg. 19, `agent-postare.md` reg. 20 (fața din poza de referință) | parțial compatibile → **DECIDE ANDREEA** |
| 11 «Dau note» | `01:35` «Am dat 2/10 acestui iluminator»; `02:19` «Nota mea după testare» | `prompts/director_marketing.md:86–87`; `director-marketing.md` reg. 17 «dau note doar dacă cere ea» | 01/02 |
| 12 Review negativ | `01:35` «Produse scumpe care m-au dezamăgit», «Ce produse nu aș mai cumpăra» | `verificare.md:56` «Valori: poziție, nu atac (fără atac la mărci)» | limita nu e scrisă → **DECIDE ANDREEA** |
| 13 Paleta | `03:13–18` antracit, ivory, gri rece, roz pudrat, teracotă; «nu toate roz» | `instagram_photo_prompt.md:86` «paleta de bază crem/neutru a contului»; `agent-poza.md` reg. 20; `reguli_imagini.md:22` citat în fișe (dependență; paleta e definită în `identitate_vizuala.md`, dependență) | 03 «de testat» → **DECIDE ANDREEA** |
| 14 Compoziție diferită | `04:7` «recunoscută înainte să citească numele contului» | `agent-carusel.md` reg. 23 «compoziții diferite»; `verificare.md:78`; `instagram_photo_prompt.md:39–44` | **DECIDE ANDREEA** |
| 15 Sursa «cum arată o postare de-a noastră» | `04:7` | `instagram_photo_prompt.md:39–52` «Nu ai un șablon fix… variază real»; `agent-poza.md` reg. 10–11; cele 3 seturi trimit la `identitate_vizuala.md` (dependență) — **niciun fișier din domeniu nu fixează un look** | **DECIDE ANDREEA — BLOCANT** |
| 16 Stil pe rubrici | `03:7` Honest Reviews «fundal curat… verdict vizibil»; `03:11` Community «text puțin» | GRESELI 7 (rd. 13) «Fără limită de cuvinte pe slide»; `agent-carusel.md` reg. 13 | **DECIDE ANDREEA** |
| 17 Lumină | `03:5` Beauty Stories «fotografie cinematică» | `instagram_photo_prompt.md:68–71`; `agent-poza.md` reg. 13 («lumină naturală… nu de reclamă») | **DECIDE ANDREEA** |
| 18 Studio vs recognoscibilitate | `04:7` | `studio_campanie.md:10` (vizual propriu); `visual-designer.md` reg. 6 «nu repeți estetica, paleta sau compoziția»; `creative-director.md` reg. 4 | **DECIDE ANDREEA — BLOCANT** |
| 19 Frecvență Studio | `STARE.md:171` «limita Studio 1–2/săptămână aprobată (de scris în `studio_campanie.md` + `CLAUDE.md`)»; `STARE.md:160` | `studio_campanie.md:73` «cel mult un carusel Studio pe săptămână»; `orchestrator.md:40`; tabelul «Loc unic» din `CLAUDE.md` («max 1/săptămână») | `STARE` (mai nou, nescris) → **DECIDE ANDREEA** |
| 20 Pauză | `STARE.md:6, 180` «PLANUL E PE PAUZĂ» | `CLAUDE.md` «Calendar/plan: pauza SCOASĂ (06.10)»; `director_marketing.md:77`; `STARE.md:9` (postare Studio planificată Mi 18.11) | pauză |
| 21 Prioritate la conflict | `00:5` abordare-noua › restul, fără confirmare per diferență | `CLAUDE.md` «Prioritate la conflict» (Andreea › profil › … › «nu se alege pe tăcute»); `auditor-reguli.md` reg. 6; `arbitru.md` §3 pct. 3 «nicio ierarhie între reguli»; fiecare fișă «la diferență câștigă fișierul-sursă» | 00 |
| 22 Ordinea de citire | `00:3` (etalonul se citește înainte de orice conținut/plan) | `CLAUDE.md` banner (GRESELI → RC → fișa); `GRESELI:5`; `STARE.md:1`; `prompts/README.md:3`; cele 5 prompturi de executant (rd. 4); 14 fișe «citește întâi GRESELI, RC, fișa» | subagenții nu primesc etalonul — **BLOCANT** |
| 23 Tip vs rubrică | `00:7`; `02:49` | `CLAUDE.md` «Selecția informațiilor» pct. 2: EDUCAȚIONAL fără notele ei | **DECIDE ANDREEA** (2.2) |
| 24 X vs Y | `02:23–29` Face-Off «invităm oamenii să aleagă»; `01:37` | `CLAUDE.md` pct. 6: «X vs Y» = EDUCAȚIONAL fără părerile ei | **DECIDE ANDREEA** |
| 25 Comentarii | `01:56` «comentarii autentice pe conturi relevante», «Story-uri interactive»; `02` The Beauty Club | `STARE.md:172` «Hai să las-o asta cu comentarii. Nu am timp» | **DECIDE ANDREEA** (fără timestamp) |
| 26 Regula întrebării | `STARE.md:176` + `tone_of_voice.md` (dependență): nu mai există loc/limită | `instagram_carousel_prompt.md:66` «întrebarea nu se reia»; `auditor-copywriting.md` pct. 5(d) «și că nu se reia» | șters 14.11 → CORECTĂM |
| 27 Studio: întrebare la final | `STARE.md:176` «nu mai e loc fix pentru întrebare» | `studio_campanie.md:46` «întrebare la final conform regulii»; `:76` criteriu (e) «o întrebare naturală pentru final» | CORECTĂM |
| 28 Postări personale non-beauty | `02`/`01`: niciun loc pentru non-beauty | `director-marketing.md` reg. 22, 24 (~80% beauty / ~20% personal, «drumuri, gânduri»); `agent-postare.md` reg. 6 | **DECIDE ANDREEA** |
| 29 Produse reale la educațional | `STARE.md:151` + regula 14.11 (scrisă în `reguli_imagini.md` §5b, dependență) | **8 locuri în domeniu care spun opusul:** `verificare.md:177`; `agent-carusel.md` reg. 26; `agent-postare.md` reg. 20; `agent-poza.md` reg. 23; `agent-stories.md` reg. 21; `agent-reels.md` reg. 16; `instagram_carousel_prompt.md:99`; `verificator-imagini.md` reg. 1 (contrazis și de reg. 12 din același fișier) | regula 14.11 |

### 2.4 Informații duplicate / «loc unic» încălcat (doar în domeniu)
| Nr | Regula | Locuri | Loc unic (în domeniu) |
|---|---|---|---|
| D1 | Pasul 0 / Fișa de surse | `CLAUDE.md` pct. 1–7; GRESELI 17; `verificare.md` §0; banner în 5 prompturi; 5 fișe executant; `verificator-fapte`, `research`, `visual-designer`, `creative-director` | `CLAUDE.md` |
| D2 | Dezvoltare / ce nu se inventează / experiență propusă | RC §1 (declarat loc unic); `CLAUDE.md`; GRESELI 6, 16; `verificare.md:16, 32`; 6 fișe; `instagram_post_prompt.md:70`; `instagram_reels_prompt.md:51` | RC §1 |
| D3 | Blocul «PLATFORME» | RC §2; `CLAUDE.md`; `verificare.md:11`; `unelte.md:22`; banner în 6 prompturi; fișe | RC §2 |
| D4 | «Terminologia (Andreea, 25.10)» | RC §5 + paragraf identic în `agent-carusel`, `agent-postare`, `agent-poza`, `agent-stories`, `agent-reels` | RC §5 |
| D5 | Fluxul simplu | `CLAUDE.md` «Echipa ca agenți separați»; GRESELI 11–12; `orchestrator.md` 2, 3c, 3d; 5 fișe §5; excepția 23.10/27.10 identică în GRESELI 12 și `orchestrator.md` 3c | `orchestrator.md` |
| D6 | BLOCANT / limita de runde / arbitru | `CLAUDE.md` (2 locuri); GRESELI 11; `orchestrator.md` 3d; `arbitru.md`; `auditor-copywriting.md` §4 | `arbitru.md` + definiția din `CLAUDE.md` |
| D7 | Cele 11 puncte de copywriting | `verificare.md:85–164` și `auditor-copywriting.md:85–163` (text copiat integral) | un singur loc |
| D8 | Caption / întrebare / hashtag / emoji | `verificare.md:48, 60, 73`; GRESELI 22; fișe; prompturi (loc unic în `tone_of_voice.md`, dependență) | – |
| D9 | Ordinea de citire | `CLAUDE.md`, `prompts/README.md`, `STARE.md`, 5 prompturi, 14 fișe | un singur loc |
| D10 | Regula 14.11 (produse reale la educațional) | 8 locuri (nr. 29) | – |

### 2.5 Reguli depășite sau anulate care mai apar ca valabile
| Nr | Regula | Loc | De ce |
|---|---|---|---|
| S1 | «Pauza SCOASĂ» | `CLAUDE.md` «Calendar/plan»; `director_marketing.md:77` | `STARE.md:180` |
| S2 | «Fără Story Instagram» | RC §2; `CLAUDE.md`; `unelte.md:22`; `agent-stories` reg. 16; `instagram_post_prompt.md:113`; `instagram_carousel_prompt.md:164`; `instagram_stories_prompt.md:14` | nr. 5 |
| S3 | piloni vechi | `prompts/director_marketing.md:55–56`; `verificare.md:55–58`; tabelul «Loc unic» din `CLAUDE.md` | nr. 2 |
| S4 | «Dacă planul nu e pe pauză, iei următorul item» (fără mențiunea pauzei) | `instagram_photo_prompt.md:30–33`; `instagram_reels_prompt.md:28–32`; `agent-*` pct. «Idee și plan» | pauză |
| S5 | «Nu începe nicio campanie Studio înainte ca Andreea să aprobe arhitectura» | `studio_campanie.md:73`; `orchestrator.md:35` | `STARE.md:158` («O aprob» pe campania Studio 1) |
| S6 | «Citiri ale orchestratorului, încă de confirmat de Andreea» | `studio_campanie.md:96–97` | statut neclar |
| S7 | regulă fără proveniență confirmată | `auditor-copywriting.md` pct. 11 și 20 | se declară singură provizorie |
| S8 | «păstrând stilul Glow Diary» | `verificare.md:159`; `auditor-copywriting.md:158` | ținta nu e definită în domeniu |
| S9 | frază necompletată | `verificare.md:164`; `auditor-copywriting.md:163` | text lipsă |
| S10 | text dublat în GRESELI 6: «în limitele regulii 16 în limitele regulii 16» | `GRESELI:12` | typo |
| S11 | «Prima revizie (2026-09-23)», «Roadmap real», «Fișiere active adăugate recent» | `content_agent/CLAUDE.md` (secțiunile cu aceste titluri) | istoric / dublă cu «Structura proiectului» |
| S12 | «Structura proiectului» fără `context/abordare-noua/`, `STARE.md` | `content_agent/CLAUDE.md` «Structura proiectului» | incompletă |

### 2.6 Roluri suprapuse și responsabilități neclare
1. **Cine atribuie rubrica unei idei?** Nicio fișă/prompt nu spune (director? brief? orchestrator?).
2. **Cine scrie promptul de imagine:** `agent-poza` (poză singură), `agent-postare` reg. 19 (promptul postării, deși există `agent-poza`), `agent-carusel` («director de creație… text și vizual»), `visual-designer` (`:11` «singurul care scrie prompturile de imagine la Studio»). Patru scriitori; reguli de prompt în `instagram_photo_prompt.md`, `instagram_carousel_prompt.md` («Reguli pentru prompturile de imagine»), `studio_campanie.md`. **DECIDE ANDREEA.**
3. **Citire «cu ochi proaspăt» ×3:** orchestratorul (`CLAUDE.md` «Citirea orchestratorului»), `auditor-copywriting` Partea A, `verificator-fapte` (coerență); `auditor-copywriting.md` pct. 22 spune că nu dublează `verificator-fapte`.
4. **`auditor-copywriting` Partea B pct. 13/15** («fișiere vechi sau contradictorii») = sarcina `auditor-reguli`.
5. **`director-marketing` vs `creative-director`:** hook-ul (flux normal) vs coperta (Studio); ambii «aleg idei» (delimitat doar în `studio_campanie.md` «Atribuții»).
6. **Analiza de duminică (05):** proprietar = directorul (`prompts/director_marketing.md:66`), dar lipsește din fișa `director-marketing.md` (reg. 1–27) și din `orchestrator.md` (cine cere capturile).
7. **Educaționalul «în orice rubrică»:** fără proprietar pentru coerența rubrică–tip–format.
8. **Prompt vs fișă la același agent:** `prompts/director_marketing.md:11–14` (lista de citit) nu conține etalonul, `director-marketing.md:63` îl conține.

### 2.7 Idei de conținut încadrate greșit (doar cele din `STARE.md`; fără mutări; încadrare propusă, nu decizie)
Nicio idee din `STARE.md` nu are rubrică (au tip/format). Propus: Lu 16 «Fond de ten vs crema BB/CC» (`STARE.md:10`) → **03 Beauty Face-Off**; Ma 17 «Merită banii sau doar ambalajul?» (Kylie) → **02 The Honest Verdict**; Studio 1 «Singura culoare caldă» (`STARE.md:9`) → **01 Beauty Stories**; personala ChatGPT «cum mă vede» → **04 sau 05** (ambiguu); Jo 19 sprâncene → neclar. Toate = **DECIDE ANDREEA**. (`context/plan_continut.md` și `outputs/` nu intră.)

### 2.8 Prompturi care nu respectă noua strategie / referințe la vechea identitate (în `prompts/`)
- `instagram_photo_prompt.md:39–52` (variază obligatoriu haina/machiajul/cadrul), `:68–71` (3 stiluri autentic/editorial/lifestyle vs cele 4 din 03), `:86` («paleta de bază crem/neutru»).
- `instagram_reels_prompt.md:47` (avatar-only vs `01:44`), `:10–12` piloni vechi.
- `instagram_stories_prompt.md:9–14, 31, 78` (piloni; «Story oprit»; „nu inventezi o temă”).
- `instagram_carousel_prompt.md:4–5, 66, 99, 164`; `instagram_post_prompt.md:5, 62, 113`.
- `director_marketing.md`: nr. 1, 2, 7, 8; șablon fără «Rubrică»/«Format».
- `studio_campanie.md:10, 46, 73, 76`.

---

## 3. Contradicțiile dintre agenți
1. `director-marketing` primește etalonul (rubrici, direcție vizuală, analiza de duminică); ceilalți 13 lucrează pe public «fără limită», piloni vechi, TikTok+IG, Reels rare, fără Story, «dau note doar la cerere» (nr. 1–7, 11, 22).
2. `director-marketing` (01: Stories constante, Reels 35%) ↔ `agent-stories` reg. 1–3, 16 și `agent-reels` reg. 2, 12 (nr. 3–5).
3. `auditor-reguli` reg. 6 («profilul câștigă») și `arbitru` §3 pct. 3 (nicio ierarhie) ↔ `00:5` (nr. 21).
4. `agent-carusel` 26, `agent-postare` 20, `agent-poza` 23, `agent-stories` 21, `agent-reels` 16 și `verificator-imagini` reg. 1 ↔ regula 14.11 (nr. 29).
5. `agent-poza` reg. 10–11, 20, `agent-carusel` reg. 23, `visual-designer` reg. 6, `creative-director` reg. 4 ↔ `04:7` (nr. 14, 15, 18).
6. Patru agenți scriu prompturi de imagine (2.6 pct. 2).
7. `auditor-copywriting` pct. 5(d) ↔ regula întrebării ștearsă (nr. 26).
8. `research` §2 pct. 1 (publicul din RC §3) ↔ `01:25` (nr. 1).
9. `verificator-imagini` reg. 1 ↔ reg. 12 (în același fișier).

---

## 4. Informații care trebuie PĂSTRATE
- GRESELI pct. 1–4, 8–10, 13–15, 18–21, 23–24; RC §1, §4, §5; `CLAUDE.md`: Pasul 0, protocolul regulilor, BLOCANT, lista de 14 agenți (= fișierele), «Rutare» (pe format); `orchestrator.md` (coordonare, 3d arbitru, «PENTRU-ANDREEA», rapoarte); `unelte.md` rd. 9–13, 17, 24–28; `verificare.md` §0, §1, §5b, §5d; `prompts/director_marketing.md:65–75` (șablon săptămânal + analiza de duminică din 05).
- Fluxul de verificări: executant → director → `verificator-fapte` → `auditor-copywriting` → Andreea → `verificator-imagini`; `arbitru`.
- Structura 1–6 și frontmatter-ul celor 14 fișe; `STARE.md` rd. 1–16 (direcția în vigoare, în lucru, așteaptă de la Andreea).

## 5. Informații care trebuie CORECTATE

**Cele 7 fișiere**
| Fișier | Rol | Valabil | Depășit / contradictoriu / dublat | Verdict + modificare |
|---|---|---|---|---|
| `content_agent/CLAUDE.md` | ordinea de citire, rutare, reguli de conținut, protocol, loc unic, echipă, structură | Pasul 0; protocol; BLOCANT; lista de 14 agenți | «Cinci tipuri de conținut» (= formate); «Platforme… fără Story»; «Calendar/plan: pauza SCOASĂ»; banner de citire fără etalon; «Prioritate la conflict» (nr. 21); tabelul «Loc unic»: «piloni», «Studio max 1/săpt» (nr. 19); «Structura proiectului» fără `abordare-noua/` și `STARE.md` (S12); «Prima revizie», «Roadmap», «Fișiere active adăugate recent» (S11) | **CORECTĂM**: «tipuri»→«formate», «rubrică» în rutare, banner/prioritate aliniate la 00 (după aprobare), «Structura» completată; **ARHIVĂM** «Prima revizie (2026-09-23)» și «Roadmap real»; **ELIMINĂM** «Fișiere active adăugate recent» (dublură) |
| `GRESELI-CARE-NU-SE-REPETA.md` | regulile scurte | pct. 1–4, 8–10, 13–15, 18–21, 23–24 | pct. 6 (rd. 12) text dublat; pct. 7 (rd. 13) vs `03:11` (nr. 16); pct. 11–12 (rd. 17–18) repetă fluxul din `CLAUDE.md`/`orchestrator.md` (D5) și conțin istoric despre agenți retrași; pct. 22 (rd. 28) | **CORECTĂM** pct. 6 (typo), pct. 11–12 (o linie + trimitere la `orchestrator.md`); **PĂSTRĂM** restul |
| `REGULI-COMUNE.md` | reguli comune | §1, §4, §5 | §2 rd. 17 «Fără Story» (nr. 5); §3 rd. 20 (nr. 1); §6 rd. 34–43 Studio (nr. 18, 19) | **CORECTĂM** §2, §3 după deciziile ei; **PĂSTRĂM** §1, §4, §5, §6 |
| `STARE.md` | «ce e deschis ACUM» (rd. 1, 23) | rd. 1–16 | titlu dublu «citește-mă primul» (rd. 1 și 21); rd. 9 «postare planificată Mi 18.11» vs pauză (nr. 20); istoricul din rd. 19 conține stări rezolvate (ex. rd. 24–45 săptămâna 27.10) și reguli anulate (rd. 38 «ANULAT 30.10»); rd. 166 descrie o variantă intermediară a echipei (rd. 168 spune corect 14 agenți) | **PĂSTRĂM** structura și rd. 1–16; **CORECTĂM** titlul dublu și rd. 9; **ARHIVĂM (mutare, nu ștergere)** istoricul de la rd. 19 — **DECIDE ANDREEA** (ea a cerut să nu se șteargă; motiv: fișierul e «stare ACUM») |
| `orchestrator.md` | fișa orchestratorului | coordonare; 3d; «PENTRU-ANDREEA»; rapoarte | rd. 6 rutare doar pe formate; rd. 10 (3c) excepția 23.10/27.10 identică cu GRESELI 12 (D5); rd. 35 Studio (S5); rd. 45 «Ședința scrisă (retro)» trimite la outputs/retro/ | **CORECTĂM** rd. 6 (rubrică înaintea formatului), rd. 35; **ELIMINĂM** copia dublă 3c/GRESELI 12; **PĂSTRĂM** restul |
| `unelte.md` | cu ce se execută fiecare pas | rd. 9–13, 17, 24–28 | rd. 14 «poza reală cu produse nu se postează» (nr. 9); rd. 19 cifre [PLĂTIT] într-un fișier de unelte; rd. 22 platforme (nr. 5, 6) | **CORECTĂM** rd. 14 (după decizia ei), rd. 22; **PĂSTRĂM** restul |
| `verificare.md` | checklist înainte de livrare | §0, §1, §5b, §5d | rd. 11 platforme; rd. 55–58 pilon (nr. 2); rd. 56 (nr. 12); rd. 73 întrebarea; rd. 78 (nr. 14); rd. 159 (S8); rd. 164 (S9); rd. 177 (nr. 29); rd. 85–164 copiat în `auditor-copywriting` (D7) | **CORECTĂM** rd. 177, 159, 164; **ELIMINĂM** una din cele două copii ale celor 11 puncte; **PĂSTRĂM** restul |

**`prompts/` (8)**
| Fișier | Rol | Depășit / contradictoriu / trimiteri | Verdict + modificare |
|---|---|---|---|
| `README.md` | cum se folosește | rd. 3 ordinea de citire fără etalon; rd. 30–37 rutare doar pe formate; rd. 39 Studio | CORECTĂM: ordinea de citire; rubrică → format |
| `director_marketing.md` | metoda directorului | rd. 5–9 platforme; rd. 19 public; rd. 49, 55–56, 109 piloni; rd. 77 pauza; rd. 86–87 reels/«dau note»; rd. 106–138 șablon fără «Rubrică»/«Format»; rd. 11–14 lista de citit fără etalon; rd. 65–75 ✓ | CORECTĂM (câmpuri Rubrică/Format; aliniere la 01/02 după decizii); PĂSTRĂM rd. 65–75 |
| `instagram_photo_prompt.md` | prompt de poză | rd. 4–9 banner dublat (D1/D9); rd. 30–33 plan; rd. 39–52 «nu ai șablon fix»; rd. 68–71 3 stiluri; rd. 86 paleta; rd. 104 exemplu cu «piele impecabilă»/sacou roz (etalon de detaliu) | CORECTĂM după nr. 13–15, 17 |
| `instagram_post_prompt.md` | prompt de postare | rd. 5 banner; rd. 62 promptul de poză scris de `agent-postare` (2.6 pct. 2); rd. 94 trimite la outputs/rapoarte/…; rd. 113 «Story oprit» | CORECTĂM |
| `instagram_reels_prompt.md` | prompt de reel | rd. 10–12 piloni; rd. 28–32 plan; rd. 31 «rare»; rd. 47 avatar-only (nr. 4); rd. 76–94 pașii ElevenLabs sunt ai orchestratorului | CORECTĂM după nr. 3–4 |
| `instagram_carousel_prompt.md` | prompt de carusel | rd. 4–5 banner; rd. 66 (nr. 26); rd. 99 (nr. 29); rd. 139 trimite la outputs/rapoarte/…; rd. 164 Story | CORECTĂM |
| `instagram_stories_prompt.md` | prompt de Stories | rd. 9–14 piloni, «Story oprit»; rd. 31–41 «nu inventezi o temă» vs `01:51` (nr. 5) | CORECTĂM după nr. 5 |
| `studio_campanie.md` | regulile seriei Studio | rd. 10 «Tip NOU»; rd. 46, 76 (nr. 27); rd. 73 «max 1» (nr. 19) și «nu începe până aprobă» (S5); rd. 96–97 (S6); rd. 3 trimite la `knowledge/examples/…` | CORECTĂM rd. 46, 73, 76; PĂSTRĂM restul (vizual propriu = nr. 18, DECIDE) |

**`.claude/agents/` (14): modificările pe agent sunt la secț. 7.**

## 6. Informații care trebuie ARHIVATE (mutare; fără ștergere)
1. `STARE.md` de la rd. 19 (istoric) → arhivă, cu **DECIDE ANDREEA**.
2. `content_agent/CLAUDE.md`: «Prima revizie (2026-09-23)», «Roadmap real».
**ELIMINĂM (text duplicat/contradictoriu; nu fișiere):** D1–D10 păstrând locul unic; paragraful «Terminologia» ×5; «Fișiere active adăugate recent»; typo-ul GRESELI 6; regulile fără proveniență (S7, S9) doar după decizia ei. **Niciun fișier propus pentru ELIMINARE.**

---

## 7. Verificarea fiecărui agent (punctul 6) și modificările propuse
Legendă: ✓ = fișa conține · ✗ = absent (citire integrală + grep în domeniu: «fără filtru» 0, numele rubricilor 0, `abordare-noua` doar în director, «antracit/ivory/gri rece» 0) · nu se aplică. Identitatea vizuală pe care o citesc fișele este definită în `context/identitate_vizuala.md` (dependență în afara domeniului).

| Agent | 1 Poziționarea | 2 Cele 5 rubrici | 3 Rubrici ≠ formate | 4 Identitatea vizuală | 5 Copywriting | 6 Responsabilități | 7 Dublare |
|---|---|---|---|---|---|---|---|
| director-marketing | ✓ prin citirea `01` (`:63`) | parțial: citește `02`, șablonul nu le folosește | ✗ (brief: Pilon/Tip) | parțial: citește `03/04` | ✓ | ✓ | cu `creative-director` («aleg idei») |
| agent-postare | ✗ | ✗ | ✗ | ✗ (identitatea veche) | ✓ | ✓ | scrie promptul de poză (reg. 19) = zona `agent-poza` |
| agent-carusel | ✗ | ✗ | ✗ | ✗ (reg. 23 compoziții diferite) | ✓ | ✓ | «director de creație… text și vizual» = zona `visual-designer` |
| agent-poza | ✗ | ✗ | ✗ | ✗ (reg. 10–11, 20) | ✓ | ✓ | cu `agent-postare` |
| agent-reels | ✗ | ✗ | ✗ | nu citește identitatea vizuală | ✓ | ✓ | – |
| agent-stories | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | – |
| creative-director | ✗ | ✗ | ✗ («Tip: STUDIO») | ✗ (reg. 4) | ✓ (nu scrie texte) | ✓ | cu director la hook/idei |
| visual-designer | ✗ | ✗ | ✗ | ✗ (reg. 6) | nu scrie texte | ✓ | cu `agent-carusel`/`agent-poza` la prompturi |
| verificator-fapte | ✗ | ✗ | ✗ | nu se aplică | nu se aplică (declarat) | ✓ | parțial cu `auditor-copywriting` |
| verificator-imagini | ✗ | ✗ | ✗ | ✗ (nu verifică recognoscibilitate/paletă; reg. 1 veche) | nu se aplică | ✓ | – |
| auditor-copywriting | ✗ | ✗ | ✗ | pct. 3 «consistență cu identitatea» fără definiția ei | ✓ | ✓ | D7; Partea B vs `auditor-reguli` |
| auditor-reguli | ✗ | ✗ | ✗ | nu se aplică | nu se aplică | ✓ | – |
| research | ✗ (public din RC §3) | ✗ | ✗ | nu se aplică | nu se aplică | ✓ | – |
| arbitru | ✗ | ✗ | ✗ | nu se aplică | nu se aplică | ✓ | – |

**Modificări propuse (toate cer aprobare):**
- **Toți 14:** aceeași trimitere, în lista de citit, la fișierele ei: `abordare-noua/00` (direcție), `02` (rubrici), `01 §1` (poziționare); linia de prioritate la conflict aliniată la `00:5`.
- **director-marketing:** câmp «Rubrică» și «Format» separate în șablon; analiza de duminică în responsabilități; reg. 16–17 (ritm, «dau note»); lista de citit din `prompts/director_marketing.md` aliniată cu fișa.
- **agent-postare / agent-carusel / agent-poza / agent-stories / agent-reels:** rubrica din brief înaintea formatului; reg. 26/20/23/21/16 (produse reale) aliniate la regula 14.11; `agent-reels` reg. 2 și `agent-stories` reg. 1–3, 16 după nr. 3–5; `agent-poza` reg. 10–11, 20 și `agent-carusel` reg. 23 după nr. 14–15; clarificat cine scrie promptul de imagine (2.6 pct. 2).
- **creative-director / visual-designer:** reg. 4 / reg. 6 după nr. 18.
- **verificator-imagini:** reg. 1 (PASUL 0 vechi) aliniată la regula 14.11.
- **auditor-copywriting:** pct. 5(d) (întrebarea); pct. 11/20 (proveniență) după decizie; definiția de «identitate» a ei la pct. 3.
- **auditor-reguli / arbitru:** reg. 6 / §3 pct. 3 aliniate la `00:5`.
- **research:** §2 pct. 1 (public) după nr. 1. **verificator-fapte:** doar trimiterea comună.

---

## 8. Lista acțiunilor care necesită aprobarea ei
**A. Decizii (fără ele nu pot fi corectate documentele din domeniu):** (1) public țintă; (2) relația piloni 01 ↔ rubrici 02 ↔ tip-sursă ↔ tip-obiectiv (și unde intră Studio); (3) Reels (pondere; avatar vs demonstrații); (4) Stories; (5) TikTok în paralel; (6) ritm (4 vs 7; ora 14–16); (7) KPI; (8) fotografii reale: cine le face; (9) chip AI; (10) «dau note»; (11) limita pentru review negativ; (12) denumirile din `03` față de `02`; (13) paleta de testat; «compoziție diferită» vs recognoscibilitate; «text puțin» vs «fără limită de cuvinte»; lumina «cinematică»; (14) fișierul-sursă al «cum arată o postare de-a noastră»; (15) cine scrie promptul de imagine; (16) Studio vs recognoscibilitate; limita 1 vs 1–2/săpt; (17) planul pe pauză și Studio Mi 18.11; (18) comentarii/comunitate; (19) postări personale non-beauty; (20) arhivarea istoricului din `STARE.md`; (21) regulile fără proveniență (S7, S9).
**B. Corecturi (câte un «da» per fișier):** `content_agent/CLAUDE.md`; GRESELI pct. 6, 11–12; RC §2–3; `STARE.md` (titlu, rd. 9); `orchestrator.md` (rd. 6, 35, 10); `unelte.md` (rd. 14, 22); `verificare.md` (rd. 159, 164, 177); `prompts/*` (secț. 5); cele 14 fișe (secț. 7); regula 14.11 în cele 8 locuri; regula întrebării în `instagram_carousel_prompt.md:66`, `auditor-copywriting.md` 5(d), `studio_campanie.md:46,76`.
**C. Arhivări (câte un «da» per fișier/secțiune):** secț. 6 pct. 1–2.
**D. Eliminări de text duplicat:** secț. 6.
**E. Dependențe în afara domeniului** (pentru informare): unele corecturi din A cer, după aprobare, și modificări în fișierele din afara domeniului (ex. `identitate_vizuala.md`, `content_strategy.md`, `tone_of_voice.md`, profilul strategic); nu le-am auditat.

---

## 9. Verificare de consistență — toți agenții folosesc aceeași structură editorială și aceleași definiții?
| Agent | 5 rubrici (nume exacte din 02) | Rubrică ≠ format | Poziționare | Identitate vizuală (03/04) |
|---|---|---|---|---|
| director-marketing | ✗ (citește, nu aplică) | ✗ | ✓ | ✗ |
| agent-postare | ✗ | ✗ | ✗ | ✗ |
| agent-carusel | ✗ | ✗ | ✗ | ✗ |
| agent-poza | ✗ | ✗ | ✗ | ✗ |
| agent-reels | ✗ | ✗ | ✗ | ✗ |
| agent-stories | ✗ | ✗ | ✗ | ✗ |
| creative-director | ✗ | ✗ | ✗ | ✗ |
| visual-designer | ✗ | ✗ | ✗ | ✗ |
| verificator-fapte | ✗ | ✗ | ✗ | nu se aplică |
| verificator-imagini | ✗ | ✗ | ✗ | ✗ |
| auditor-copywriting | ✗ | ✗ | ✗ | ✗ |
| auditor-reguli | ✗ | ✗ | ✗ | nu se aplică |
| research | ✗ | ✗ | ✗ | nu se aplică |
| arbitru | ✗ | ✗ | ✗ | nu se aplică |
**Concluzie: sistemul NU este consistent** (1 din 14 agenți, parțial).

---

## 10. Citit / necitit și reguli verificate
**Citit integral:** tot ce e listat la secț. 1 (7 fișiere, 8 prompturi, 14 fișe, etalon 00–05). **NEVERIFICAT:** `content_agent/CLAUDE.md` fără numere de rând (text primit în context, citat după secțiune); existența fișierelor din afara domeniului la care trimit cele 3 seturi (nu verificată, conform cerinței); conținutul lor (neauditat). **Verificare completă pentru domeniul stabilit de ea.**
**Disclozură:** înainte de delimitările ei am citit și fișiere din afara domeniului (`context/*`, câteva din `knowledge/`, `outputs/idei_in_asteptare.md` rd. 1–60, nume prin Glob din `outputs/`); toate constatările despre ele au fost scoase din acest raport, iar ele apar doar ca dependențe.
**Reguli verificate:** nu am modificat nimic (✓) · domeniul respectat literal (✓) · nu am redenumit/modificat rubricile (✓) · nu am ales între reguli care se contrazic (✓, DECIDE ANDREEA) · nu am decis așezarea axei «tip» lângă rubrici/formate (✓) · cele 4 categorii folosite (✓) · nicio ștergere propusă fără aprobare per fișier (✓) · fiecare problemă are loc și motiv (✓) · BLOCANT marcat la conflictele nerezolvabile (✓: nr. 1, 2, 3, 5, 9, 15, 18, 22) · lista de agenți din `CLAUDE.md` comparată cu `.claude/agents/` (✓ 14/14) · RC §1 «Dezvoltarea observațiilor»: nu se aplică.

*Nota versiunii 1:* a fost scrisă în `content_agent/outputs/rapoarte/2026-11-14-audit-reset-sistem.md` (conținea constatări despre `outputs/` și despre fișiere din afara domeniului). Nu o pot șterge; calea e dată orchestratorului ca s-o șteargă cu acordul ei.
