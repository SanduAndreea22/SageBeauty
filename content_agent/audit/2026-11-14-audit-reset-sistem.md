# FULL PROJECT AUDIT & CLEANUP — Beauty Brand | Editorial System Reset (14.11.2026)

> Auditor. **Nu am modificat, șters sau mutat nimic** (singurul fișier scris este acesta; versiunea 1 a fost scrisă greșit în `outputs/rapoarte/`, vezi sfârșitul). Raportul urmează EXACT cele 8 puncte din cererea ei și cele patru categorii **PĂSTRĂM / CORECTĂM / ARHIVĂM / ELIMINĂM**. Fără strategie nouă: unde direcția ei nu răspunde, scriu **DECIDE ANDREEA**. Domeniu: regulile, datele despre brand, cum lucrăm, cum creăm vizualul; prioritate: `prompts/`, `.claude/agents/` și cele 7 fișiere din `content_agent/`. **`content_agent/outputs/` este în afara auditului** (unde un document trimite la `outputs/…` notez «trimite la outputs/…», fără verificare). Citații: `fișier:rând`; `content_agent/CLAUDE.md` îl citez după secțiune (am primit textul fără numere de rând). Sursa direcției ei: `context/abordare-noua/00–05` + `context/preferinte.md` rd. 708–779.

**Rezumat (≤15 rânduri).** Verdict: **CONFLICTE**, 8 BLOCANTE (marcate în secț. 2). (1) Niciun agent, în afară de `director-marketing`, nu cunoaște cele 5 rubrici, poziționarea sau paleta de testat; fișele lor citesc documente vechi. (2) Rubricile nu sunt separate de formate nicăieri: `CLAUDE.md` numește formatele «tipuri de conținut» și șablonul de brief nu are câmp «Rubrică». (3) 30 de contradicții, dintre care 11 între direcția ei din 14.11 și regulile în vigoare (public, Reels, Stories, TikTok, ritm, KPI, poze reale, «dau note», paleta, recognoscibilitate, prioritate la conflict). (4) Regula 14.11 «produse reale pe imagini și la educațional» e scrisă într-un loc și contrazisă în 9 (inclusiv `verificator-imagini`). (5) Cele 14 fișe de agent corespund exact listei din `CLAUDE.md` (14/14), dar niciuna (în afară de director) nu folosește structura editorială nouă. **Ce decide Andreea:** secț. 8.

---

## 1. Inventarul materialelor verificate

**✔ citit integral · ◐ parțial · ✘ necitit (NEVERIFICAT).**

**Direcția ei:** `context/abordare-noua/00-CITESTE-ma.md`, `01-strategie-de-crestere.md`, `02-rubrici-editoriale.md`, `03-directie-vizuala-pe-rubrici.md`, `04-identitate-vizuala-recunoastere.md`, `05-analiza-de-duminica.md` — ✔ toate.

**Rădăcină și cele 7 fișiere prioritare:** `/CLAUDE.md` ✔; `/README.md` ✔; `content_agent/CLAUDE.md` ✔ (text primit în context); `GRESELI-CARE-NU-SE-REPETA.md` ✔; `REGULI-COMUNE.md` ✔; `STARE.md` ✔ (integral, 181 rd.); `orchestrator.md` ✔; `unelte.md` ✔; `verificare.md` ✔.

**`prompts/` (8 fișiere):** `README.md` ✔; `director_marketing.md` ✔; `instagram_photo_prompt.md` ✔; `instagram_post_prompt.md` ✔; `instagram_reels_prompt.md` ✔; `instagram_carousel_prompt.md` ✔; `instagram_stories_prompt.md` ✔; `studio_campanie.md` ✔.

**`.claude/agents/` (14) — toate ✔ integral:** `director-marketing`, `agent-postare`, `agent-carusel`, `agent-poza`, `agent-reels`, `agent-stories`, `creative-director`, `visual-designer`, `verificator-fapte`, `verificator-imagini`, `auditor-reguli`, `auditor-copywriting`, `research`, `arbitru`. `.claude/agents-retrase/` (5): ✘ doar frontmatter (name/description/tools).

**Context și date despre brand/ea:** `instagram_brand_strategy_profile.md` ✔; `brand.md` ✔; `audience.md` ✔; `content_strategy.md` ✔; `tone_of_voice.md` ✔; `identitate_vizuala.md` ✔; `reguli_imagini.md` ✔; `plan_continut.md` ✔ (planurile le verific doar aici, nu în `outputs/`); `preferinte.md` ◐ (rd. 700–779 + căutări); `limba_romana_beauty.md`, `haine_folosite.md`, `hashtaguri.md` ✘. `knowledge/`: `profil/README.md` ✔; `profilul_meu.md` ◐ (rd. 1–60); `profil_frumusete.md` ✔ (rd. 1–32, fișier scurt); `despre_mine.md` ◐ (rd. 1–50); `analiza_ten.md` ◐ (rd. 1–25); `produse_incercate.md` ◐ (rd. 1–30); pozele, cursul, `examples/`: în afara domeniului.

**Configurări:** `.claude/` conține DOAR `agents/` și `agents-retrase/`. **Nu există** `settings*.json`, hooks, commands, skills, `.gitignore`, `.github`, scripturi (Glob). Singura «configurare» = frontmatter-ul agenților.

**Frontmatter (14 fișe):** `name` = numele fișierului în toate; `description` prezent în toate; `tools` valide. Observații: `auditor-reguli`, `auditor-copywriting`, `verificator-*`, `arbitru` au `Write` fără `Edit` (interdicțiile «nu modifici» sunt doar text); doar `research` are `WebSearch, WebFetch`. **Lista din `CLAUDE.md` («Echipa ca agenți separați») = fișierele din `.claude/agents/`: 14 = 14, nimeni lipsă, nimeni în plus; cei 5 retrași din text = cele 5 din `agents-retrase/`.**

---

## 2. Problemele identificate

### 2.1 Arhitectura editorială: cele cinci rubrici (punctul 2 al cererii)
Forma ei originală, găsită în `context/abordare-noua/02-rubrici-editoriale.md` (rd. 7–45), nemodificată de mine:
- **01. Beauty Stories** — «Povești în care produsele devin parte dintr-un moment.» (exemple: «Zile gri, buze colorate.» / «Un lipstick pentru o seară specială.» / «Ce aleg când am doar cinci minute.» / «Micul meu ritual de duminică.») ✓ identic cu textul din cererea ei.
- **02. The Honest Verdict** — «Review-uri reale, fără obligația de a lăuda produsul.»
- **03. Beauty Face-Off** — «Comparăm produse și invităm oamenii să aleagă.»
- **04. Beauty Diaries** — «Momente personale, preferințe și ritualuri.»
- **05. The Beauty Club** — «Oamenii nu doar citesc, ci participă.»
- Completare (02 rd. 47–49): educaționalul poate intra în orice rubrică, nu e rubrică separată.

**Cum le folosește fiecare agent (grep + citire integrală a 14 fișe): niciunul nu le menționează.** `director-marketing.md:63` doar îl trimite să citească folderul `abordare-noua/`; nici fișa, nici șablonul lui de brief (`prompts/director_marketing.md:106–138`) nu au un câmp «Rubrică». Nicio fișă din `.claude/agents/` și niciun prompt din `prompts/` nu conține numele rubricilor. **Singurul document din afara folderului ei care le numește: `00-CITESTE-ma.md:9`, `STARE.md:6`, `preferinte.md`.**

**Denumiri diferite pentru același concept (nu redenumesc; DECIDE ANDREEA — BLOCANT de vocabular):**
| 02 (original) | `03-directie-vizuala-pe-rubrici.md` | `01-strategie-de-crestere.md` |
|---|---|---|
| 02 The Honest Verdict | «Honest Reviews» (rd. 7) | pilon «Review-uri sincere» (rd. 35) |
| 03 Beauty Face-Off | «Comparisons» (rd. 9) | pilon «Comparații și teste» (rd. 37) |
| 05 The Beauty Club | «Community» (rd. 11) | «comunitate» (rd. 25, 56) |
| 04 Beauty Diaries | *fără stil descris* | pilon «Personalitate și experiență» (rd. 38)? — nu rezultă din textul ei |
Numerotarea «01–05» apare și la rubrici (02) și la piloni (01), cu conținut diferit. Relația 01-piloni ↔ 02-rubrici nu e stabilită de ea → **DECIDE ANDREEA**.

### 2.2 Rubrici confundate cu formate (punctul 3 al cererii: rubrica = CE, formatul = CUM; idee → rubrică → format)
| Loc exact | Confuzia | De ce trebuie corectat |
|---|---|---|
| `content_agent/CLAUDE.md`, «Ce faci»: «Cinci tipuri de continut, fiecare cu propriul agent…» + tabelul poză/postare/reel/carusel/stories | formatele sunt numite «tipuri de conținut» | rubrica nu apare; «tip» e deja alt concept (EXPERIENȚĂ/EDUCAȚIONAL/MIXT) |
| `/CLAUDE.md:28–29` (rutare pe cuvânt: «postare»/«reel»/«carusel»/«stories») | rutează doar pe format | corect pentru agent, dar nicio regulă nu cere rubrica înainte de format |
| `content_agent/CLAUDE.md`, «Rutare» («pachet = poză + postare/carusel») | «pachet» definit prin formate | |
| `prompts/director_marketing.md:106–109`: `BRIEF #[N] — [tip] — [idee]`, `Pilon: [Educatie / Culise-conexiune / Dovada / Valori]`, `Tip: [crestere / brand]`, `TIP DE CONTINUT` | «tip» = format; trei alte axe (pilon, tip-obiectiv, tip-sursă); **fără Rubrică** | idee → format direct, fără rubrică |
| `instagram_brand_strategy_profile.md` §8 «Tipuri de conținut» (rd. 48–56) | listă mixtă: formate (carusele, poze), rubrici (comparații, review-uri, personale), tip-sursă (educațional), subiecte (calendare/box-uri) | |
| `context/plan_continut.md` coloanele «Tip», «Pilon / funcție» (rd. 39–48) | fără «Rubrică» | |
| `agent-carusel.md:100`, `agent-reels.md:87`: rândul din log «tip: carusel/reel, categoria din `content_strategy.md`» (trimite la outputs/log.md) | «tip» = format; «categorie» = încă o axă | |
| `prompts/studio_campanie.md:10`: «Tip NOU de conținut: STUDIO» | o serie numită tip | |
| `content_strategy.md:75–102`: «Rotație de teme (categorii)» | a 6-a axă | |
| `01-strategie-de-crestere.md` rd. 41–45 «Strategia de format» (textul ei) | amestecă format și tip («fotografii personale și postări de tip review») | textul ei NU se atinge; se notează |
**Axele existente în sistem: rubrică, format, tip-sursă (EXPERIENȚĂ/EDUCAȚIONAL/MIXT/STUDIO), tip-obiectiv (creștere/brand), pilon, categorie.** Ea a spus doar: rubricile ≠ tipuri de conținut; educaționalul poate intra în orice rubrică; tip și format rămân axe separate (`00-CITESTE-ma.md:7`). **Cum se așază tip-sursă / tip-obiectiv / pilon / categorie lângă rubrică și format = DECIDE ANDREEA (BLOCANT).**

### 2.3 Contradicții (punctul 4; «în vigoare» = conform 00 rd. 5: Andreea acum › restul; între două lucruri spuse tot azi câștigă cel mai nou)
| Nr | A (direcția ei) | B (sistem) | În vigoare |
|---|---|---|---|
| 1 Public | `01:25` «femei 24–35 ani, din România» | `REGULI-COMUNE.md:20` (§3) «FĂRĂ limită de țară și de vârstă»; profil §2 rd. 15; `audience.md:23`; `research.md` §2 pct. 1 («publicul din profil, RC §3»); `director-marketing.md` pct. 4 | 01 (14.11 > 22.10); **DECIDE ANDREEA** (22.10 nu a fost anulată explicit) — **BLOCANT** |
| 2 Piloni / rubrici | `01:35–39` 5 piloni cu % ; `02` 5 rubrici | `content_strategy.md:104` «Educație → Culise → Dovadă → Valori»; `director_marketing.md:55–56, 109`; `verificare.md` rd. 55–58; `agent-stories` reg. 15; `prompts/instagram_reels_prompt.md:10–12`, `instagram_stories_prompt.md:9–11` | **DECIDE ANDREEA — BLOCANT** |
| 3 Reels (pondere) | `01:42` «35% Reels», rd. 51 «Joi: Reel» | `content_strategy.md:7` «decizia ei… nu se readuce în discuție»; profil §8 rd. 56 «doar dacă cere ea»; `agent-reels.md` rol; `director-marketing.md` reg. 17 | **DECIDE ANDREEA — BLOCANT** |
| 4 Reels (conținut) | `01:44` «Reels: produsul, textura, aplicarea sau rezultatul, nu imagini decorative» | `instagram_reels_prompt.md:47`, `agent-reels.md` reg. 2: «Doar avatarul ElevenLabs… fără filmare reală și fără cadre separate de mâini/produs» | **DECIDE ANDREEA** |
| 5 Stories | `01:17, 51–52, 56` («Stories constant», Story cu sondaj/personal) | `REGULI-COMUNE.md:17` «Fără Story»; `content_agent/CLAUDE.md` «Platforme»; profil §8 rd. 56; `brand.md:74`; `agent-stories.md` reg. 1–3, 16 («nu inventezi o temă nouă… nu sunt parte principală»); `instagram_stories_prompt.md:14, 31, 78` | **DECIDE ANDREEA — BLOCANT** |
| 6 Platforme | `01` = doar Instagram (TikTok nu apare) | RC §2, CLAUDE.md, `unelte.md:19`, toate prompturile și fișele: livrare TikTok obligatorie | **DECIDE ANDREEA** |
| 7 Ritm | `01:52` «4 postări principale/săpt»; rd. 64 «mai multe postări ≠ mai multă creștere» | `content_strategy.md:11` «7/săpt (loc unic)»; `director-marketing.md` reg. 16; ora «14–16» `plan_continut.md:13` (nepomenită în 01–05) | 01 → **DECIDE ANDREEA** |
| 8 KPI | `01:55, 59` prioritate vizualizări de la non-urmăritori; țintă 4.000–6.000 vizualizări/30 zile | profil §3 rd. 22 «vizualizări și retenție = context»; `director_marketing.md:49` «succesul = încrederea, nu vanitatea»; țintă ≥100 persoane/3 luni | **DECIDE ANDREEA** |
| 9 Fotografii reale | `01:48` «fotografii reale cu produsele, swatch-uri, aplicarea, ambalaj» | `reguli_imagini.md:11` «Andreea nu face poze noi»; `unelte.md:14`; `identitate_vizuala.md:51–54`; reg. «poza reală nu se propune ca rezervă» (`reguli_imagini.md:37`) | 01; echipa nu poate face fotografii → **DECIDE ANDREEA — BLOCANT** |
| 10 Chip AI | `01:47` «nu mai folosim aproape exclusiv același chip generat AI» | profil §7 rd. 46 «imaginile AI cu fața ei rămân în strategie»; `agent-poza` reg. 19 | parțial compatibile |
| 11 «Dau note» | `01:35` «Am dat 2/10 acestui iluminator»; `02:19` «Nota mea după testare» | `plan_continut.md:13` «reels și «dau note» nu se propun»; `director_marketing.md:86–87`; `director-marketing.md` reg. 17 | 01/02 |
| 12 Review negativ | `01:35` «Produse scumpe care m-au dezamăgit», «Ce produse nu aș mai cumpăra» | `verificare.md:56`, `tone_of_voice.md:98` «poziție, nu atac (fără atac la mărci)» | limita nu e scrisă → **DECIDE ANDREEA** |
| 13 Paleta | `03:13–18` antracit, ivory, gri rece, roz pudrat, teracotă; «nu toate roz» | `identitate_vizuala.md:44–48` (nude/roz pudrat/piersică; text alb cald sau maro-roșcat; accent terracotta); `reguli_imagini.md:22`; `instagram_photo_prompt.md:86` «paleta de bază crem/neutru»; `brand.md:19` | 03 «de testat» (nu modifică `identitate_vizuala` până nu spune ea) → **DECIDE ANDREEA** |
| 14 Compoziție diferită | `04:7` «recunoscută înainte să citească numele contului» | `identitate_vizuala.md:22–23` «compoziție diferită pe fiecare slide»; `agent-carusel` reg. 23; `verificare.md:78` | **DECIDE ANDREEA** |
| 15 Sursa «cum arată o postare de-a noastră» | 04 (recognoscibil) | `brand.md:19` «stil vizual: mix, ales în funcție de idee, nu un stil fix»; `instagram_photo_prompt.md:39–52` «Nu ai un șablon fix… variază real»; `agent-poza` reg. 10–11; Studio = vizual propriu | **nu există fișier-sursă pentru look → DECIDE ANDREEA — BLOCANT** |
| 16 Stil pe rubrici | `03:7` Honest Reviews «fundal curat… verdict vizibil»; `03:11` Community «text puțin» | `identitate_vizuala.md:12–13` «fără slide-uri cu doar text pe fundal simplu»; GRESELI 7 și `identitate_vizuala.md:24` (text = țintă o treime, fără limită de cuvinte) | **DECIDE ANDREEA** |
| 17 Lumină/fotografie | `03:5` Beauty Stories «fotografie cinematică» | `identitate_vizuala.md:27` «lumină naturală, nu de reclamă» | **DECIDE ANDREEA** |
| 18 Studio vs recognoscibilitate | `04:7` | `studio_campanie.md:10` (vizual propriu); profil §7 rd. 44; `identitate_vizuala.md:27`; `visual-designer.md` reg. 6 «nu repeți estetica, paleta sau compoziția»; `creative-director.md` reg. 4 | **DECIDE ANDREEA — BLOCANT** |
| 19 Frecvență Studio | `preferinte.md:709` «Studio 1–2/săpt (de scris în `studio_campanie.md` și `CLAUDE.md`)» | `studio_campanie.md:73`, `orchestrator.md:40`, tabelul «Loc unic» din `content_agent/CLAUDE.md`: «max 1» | `preferinte` (nescris) → **DECIDE ANDREEA** |
| 20 Pauza | `preferinte.md:744`; `plan_continut.md:1,3` | `content_agent/CLAUDE.md` «Calendar/plan: pauza SCOASĂ (06.10)»; `director_marketing.md:77`; `plan_continut.md:5` «PLAN ACTIV din Lu 16.11», `:7` «PLAN ACTIV Mi 11–Ma 17»; `STARE.md:9` (Mi 18.11) | pauză; bannerele se contrazic între ele |
| 21 Prioritate la conflict | `00:5` abordare-noua › profil › restul, fără confirmare per diferență | `content_agent/CLAUDE.md` «Prioritate la conflict» (Andreea › **profil** › … › «nu se alege pe tăcute»); `auditor-reguli.md` reg. 6; `arbitru.md` §3 pct. 3 «Nu folosești nicio ierarhie între reguli»; fiecare fișă «la diferență câștigă fișierul-sursă» | 00 (mai nou) |
| 22 Ordinea de citire | `/CLAUDE.md:8` 00 → STARE | `content_agent/CLAUDE.md` banner; `GRESELI:5`; `STARE.md:1`; `prompts/README.md:3`; 14 fișe «citește întâi GRESELI, RC, fișa» | subagenții nu citesc `/CLAUDE.md` → 00 nu ajunge la ei — **BLOCANT** |
| 23 Tip vs rubrică | `00:7`; `02:49` | `content_agent/CLAUDE.md` «Selecția informațiilor» pct. 2: EDUCAȚIONAL fără notele ei | **DECIDE ANDREEA** (2.2) |
| 24 X vs Y | `02:23–29` Face-Off «invităm oamenii să aleagă»; `01:37` | `content_agent/CLAUDE.md` pct. 6: «X vs Y» = EDUCAȚIONAL, fără părerile ei | **DECIDE ANDREEA** |
| 25 Comentarii | `01:56` «comentarii autentice pe conturi relevante», «Story-uri interactive»; `02` The Beauty Club | `preferinte.md:711` «Hai să las-o asta cu comentarii. Nu am timp» | **DECIDE ANDREEA** (fără timestamp) |
| 26 Regula întrebării (ștearsă 14.11, `preferinte.md:735`) | – | `instagram_carousel_prompt.md:66` «întrebarea nu se reia»; `auditor-copywriting.md` pct. 5(d) «și că nu se reia» | șters → CORECTĂM |
| 27 Studio: întrebare la final | `tone_of_voice.md:39` «nu există loc obligatoriu» | `studio_campanie.md:46` «întrebare la final conform regulii»; `:76` criteriu (e) «o întrebare naturală pentru final» | CORECTĂM |
| 28 Postări personale non-beauty | `brand.md:23`, `profilul_meu.md:15` «Beauty + drumuri + gânduri» | `02` și `01` nu au loc pentru non-beauty; `04 Beauty Diaries` = momente personale beauty | **DECIDE ANDREEA** |
| 29 Produse reale la educațional | `preferinte.md:726` + `reguli_imagini.md:52` | **9 locuri** care spun încă opusul: `identitate_vizuala.md:62`; `verificare.md:177`; `agent-carusel` reg. 26; `agent-postare` reg. 20; `agent-poza` reg. 23; `agent-stories` reg. 21; `agent-reels` reg. 16; `instagram_carousel_prompt.md:99`; `verificator-imagini.md` reg. 1 («imaginile sunt generice, fără marcă… nu compari cu poze reale»; contrazis și intern de reg. 12) | `reguli_imagini.md` §5b |
| 30 Bio/conturi (date despre brand) | `knowledge/profil/README.md:10, 21` (12.11): IG «Fără sponsorizări, doar păreri reale»; TikTok «Machiaj testat pe bune, fără sponsorizări» | `brand.md:64–67` IG «Fără colaborări plătite… 📩 PR: DM»; `brand.md:71–73`; `profilul_meu.md:14` TikTok «Machiaj, drumuri și gânduri…» | 3 versiuni de bio TikTok, 2 de IG → **DECIDE ANDREEA** care e actuală |

### 2.4 Informații duplicate / «loc unic» încălcat
| Nr | Regula | Locuri | Propunere (loc unic existent) |
|---|---|---|---|
| D1 | Pasul 0 / Fișa de surse | `CLAUDE.md` pct. 1–7; GRESELI 17; `verificare.md` §0; banner în 5 prompturi; 5 fișe executant; `verificator-fapte`, `research`, `visual-designer`, `creative-director` | `CLAUDE.md` («Selecția informațiilor»); restul trimit |
| D2 | Dezvoltare / ce nu se inventează / experiență propusă | RC §1 (declarat loc unic); `CLAUDE.md`; GRESELI 6, 16; `verificare.md:16, 32`; `tone_of_voice.md:25`; profil §9; `content_strategy.md` (5 locuri); `brand.md` (2); 6 fișe; `instagram_post_prompt.md:70`; `instagram_reels_prompt.md:51` | RC §1 |
| D3 | Blocul «PLATFORME» | RC §2; `CLAUDE.md`; `verificare.md:11`; `unelte.md:22`; banner în 6 prompturi; fișe | RC §2 |
| D4 | «Terminologia (Andreea, 25.10)» | RC §5 + paragraf identic în `agent-carusel`, `agent-postare`, `agent-poza`, `agent-stories`, `agent-reels` | RC §5 |
| D5 | Fluxul simplu | `CLAUDE.md` «Echipa ca agenți separați» (un paragraf); GRESELI 11–12; `orchestrator.md` 2, 3c, 3d; 5 fișe §5; excepția 23.10/27.10 apare identic în GRESELI 12 și `orchestrator.md` 3c | `orchestrator.md` |
| D6 | BLOCANT / limita de runde / arbitru | `CLAUDE.md` (2 locuri); GRESELI 11; `orchestrator.md` 3d; `arbitru.md`; `auditor-copywriting.md` §4 | `arbitru.md` + definiția din `CLAUDE.md` |
| D7 | Cele 11 puncte de copywriting | `verificare.md` rd. 85–164 și `auditor-copywriting.md` rd. 85–163 (text copiat integral în ambele) | un singur loc |
| D8 | Caption / întrebare / hashtag / emoji | `tone_of_voice.md` (loc unic) + `verificare.md:48, 60, 73`; GRESELI 22; fișe | `tone_of_voice.md` |
| D9 | Ordinea de citire | `/CLAUDE.md`, `CLAUDE.md`, `prompts/README.md`, 5 prompturi, 14 fișe, `STARE.md` | un singur loc |
| D10 | Regula 14.11 (produse reale la educațional) | 10 locuri (nr. 29) | `reguli_imagini.md` §5b |

### 2.5 Reguli depășite sau anulate care mai apar ca valabile
| Nr | Regula | Loc | De ce |
|---|---|---|---|
| S1 | «Pauza SCOASĂ» | `CLAUDE.md` «Calendar/plan»; `director_marketing.md:77` | plan pe pauză (`preferinte.md:744`) |
| S2 | «Fără Story Instagram» | RC §2; CLAUDE.md; `brand.md:74`; `agent-stories` reg. 16; `instagram_post_prompt.md:113`; `instagram_carousel_prompt.md:164`; `instagram_stories_prompt.md:14` | `01` (nr. 5) |
| S3 | piloni vechi | `content_strategy.md:103–104`; tabelul «Loc unic» din CLAUDE.md («Structura educațională / piloni») | nr. 2 |
| S4 | «7 postări/săpt»; «ora 14–16»; «personale doar Sa/Du» | `content_strategy.md:11, 16`; `plan_continut.md:13` | nr. 7 |
| S5 | «Dacă planul nu e pe pauză, iei următorul item» (fără mențiunea pauzei) | `content_strategy.md:37–48`; `instagram_photo_prompt.md:30–33`; `agent-*` pct. «Idee și plan» | pauză |
| S6 | «Nu începe nicio campanie Studio înainte ca Andreea să aprobe arhitectura» | `studio_campanie.md:73`; `orchestrator.md:35` | `STARE.md:158` («O aprob» pe campania Studio 1) |
| S7 | «Citiri ale orchestratorului, încă de confirmat de Andreea» | `studio_campanie.md:96–97` | statut neclar |
| S8 | regulă fără proveniență confirmată | `auditor-copywriting.md` pct. 11 și 20 | se declară singură provizorie |
| S9 | «păstrând stilul Glow Diary» | `verificare.md:159`; `auditor-copywriting.md:158` | «Glow Diary» = site-ul ei; ținta nu e definită |
| S10 | frază necompletată | `verificare.md:164`; `auditor-copywriting.md:163` | text lipsă |
| S11 | «întreabă înainte să scrie» | `produse_incercate.md:3` | GRESELI 5 (fără întrebări de fapt) |
| S12 | «Repere… ea nu postează Story» | `brand.md:74` | nr. 5 |
| S13 | GRESELI 6, text dublat: «în limitele regulii 16 în limitele regulii 16» | `GRESELI:12` | typo |
| S14 | «Prima revizie (2026-09-23)», «Roadmap real», «Fișiere active adăugate recent» | `content_agent/CLAUDE.md` (secțiunile cu aceste titluri) | istoric / dublă cu «Structura proiectului» |

### 2.6 Roluri suprapuse și responsabilități neclare
1. **Cine atribuie rubrica unei idei?** Nicio fișă/prompt nu spune (director? brief? orchestrator?).
2. **Cine scrie promptul de imagine:** `agent-poza` (poză singură), `agent-postare` reg. 19 (promptul postării, deși există `agent-poza`), `agent-carusel` (fișa lui: «director de creație… text și vizual»), `visual-designer` (Studio; `visual-designer.md:11` «singurul care scrie prompturile de imagine la Studio»). Patru scriitori, trei seturi de reguli de prompt (`instagram_photo_prompt.md`, `instagram_carousel_prompt.md` «Reguli pentru prompturile de imagine», `studio_campanie.md`) + `reguli_imagini.md` §2B. **DECIDE ANDREEA.**
3. **Citire «cu ochi proaspăt» ×3:** orchestratorul (`CLAUDE.md` «Citirea orchestratorului»), `auditor-copywriting` Partea A, `verificator-fapte` (coerență); `auditor-copywriting.md` pct. 22 spune explicit că nu dublează `verificator-fapte`.
4. **`auditor-copywriting` Partea B pct. 13/15 («fișiere vechi sau contradictorii»)** = sarcina `auditor-reguli`.
5. **`director-marketing` vs `creative-director`:** alegerea hook-ului (flux normal) vs coperta (Studio); ambii «aleg idei» (delimitat doar în `studio_campanie.md` «Atribuții»).
6. **Analiza de duminică** (`05`): proprietar = directorul (`prompts/director_marketing.md:66`), dar nu apare în fișa `director-marketing.md` (reg. 1–27) și nici în `orchestrator.md` (cine cere capturile).
7. **Educaționalul «în orice rubrică»:** fără proprietar care să verifice coerența rubrică–tip–format.
8. **Prompt vs fișă la același agent:** `director_marketing.md:11–14` (lista de citit) nu conține `abordare-noua/`, dar `director-marketing.md:63` îl conține.

### 2.7 Idei de conținut încadrate greșit (doar din `context/plan_continut.md`; fără mutări; încadrare propusă, nu decizie)
Toți itemii din `plan_continut.md` au «Tip» și «Pilon», niciunul «Rubrică». Încadrare propusă: Lu 09 Blush guide (rd. 165) și Lu 16 Fond vs BB/CC (rd. 47) → **03 Beauty Face-Off** (exemplul ei «Cream vs Powder»); Ma 17 «Merită banii sau doar ambalajul?» (rd. 48) → **02 The Honest Verdict**; Ma 10 «Rutina pe zone: ochi», Vi 13 «Rutina de dimineață», Du 15 haul (rd. 34, 44–46) → **04 Beauty Diaries**; Mi 04/Jo 05 postarea-întrebare (rd. 141) → **05 The Beauty Club**; Sa 14 «ChatGPT cum mă vede» (rd. 45) → **04 sau 05** (ambiguu); Jo 12 setting vs fixing (rd. 43) → neclar. Subiecte din profil §1 «calendare și box-uri» → fără rubrică (`01:64` «nu transforma pagina într-un catalog»). Toate = **DECIDE ANDREEA** la reluarea planului.

### 2.8 Prompturi care nu respectă noua strategie / referințe la vechea identitate
- `instagram_photo_prompt.md:39–52` (variază obligatoriu haina/machiajul/cadrul), `:86` («paleta de bază crem/neutru»), `:68–71` (3 stiluri autentic/editorial/lifestyle vs cele 4 din 03).
- `instagram_reels_prompt.md:47` (avatar-only) vs `01:44`; `:10–12` piloni vechi.
- `instagram_stories_prompt.md:9–14, 31, 78` (piloni vechi; «Story oprit»).
- `instagram_carousel_prompt.md` rd. 4–5, 66, 99, 164; `instagram_post_prompt.md` rd. 5, 62, 113.
- `prompts/director_marketing.md`: nr. 2, 7, 9, 11; șablon fără «Rubrică»/«Format».
- `identitate_vizuala.md` (rd. 37–49 paleta; rd. 62), `brand.md:19` — vechea identitate.
- Verificatori: `verificator-imagini.md` nu verifică recognoscibilitate/paletă (nr. 14–15).

---

## 3. Contradicțiile dintre agenți
1. `director-marketing` citește `abordare-noua/` (rubrici, direcție vizuală, analiza de duminică); ceilalți 13 lucrează pe public «fără limită», piloni vechi, TikTok+IG, Reels rare, fără Story, 7 postări/săpt (nr. 1–7, 22).
2. `director-marketing` (01: Stories constante, Reels 35%) ↔ `agent-stories.md` reg. 1–3, 16 și `agent-reels.md` reg. 2, 12 (nr. 3–5).
3. `auditor-reguli` reg. 6 («profilul câștigă») și `arbitru` §3 pct. 3 (nicio ierarhie) ↔ `00:5` (nr. 21).
4. Executanții (`agent-carusel` 26, `agent-postare` 20, `agent-poza` 23, `agent-stories` 21, `agent-reels` 16) și `verificator-imagini` reg. 1 ↔ `reguli_imagini.md` §5b (nr. 29).
5. `agent-poza` reg. 10–11, 20 («variază real», «crem/neutru»), `agent-carusel` reg. 23, `visual-designer` reg. 6, `creative-director` reg. 4 ↔ `04` (nr. 14, 15, 18).
6. Patru agenți scriu prompturi de imagine (2.6 pct. 2).
7. `auditor-copywriting` pct. 5(d) ↔ regula întrebării ștearsă (nr. 26).
8. `research` §2 pct. 1 (public din RC §3) ↔ `01:25` (nr. 1).
9. `verificator-imagini` reg. 1 ↔ reg. 12 (în același fișier).
10. `creative-director` reg. 2 / `studio_campanie.md` (experiențe imaginare în vocea ei) ↔ GRESELI 6/16 și RC §1 — rezolvat prin excepția Studio (RC §6), nu contradicție; notat.

---

## 4. Informații care trebuie PĂSTRATE (corecte și valabile)
- `abordare-noua/00–05` (textul ei, inclusiv definițiile rubricilor).
- GRESELI pct. 1–4, 8–10, 13–15, 18–21, 23–24 (logică, prietenă, limbă, scurt întâi, NEVERIFICAT).
- RC §1 (ce nu se inventează), §4 (citire + dovadă), §5 (terminologia).
- `reguli_imagini.md` §2B, §3, §4, §5, §5b (metoda ChatGPT, verificarea mărită, ș/ț, regula 14.11).
- `tone_of_voice.md` (hook-uri; locul întrebării – regula nouă 14.11; caption IG).
- `verificare.md` §0, §1, §5b, §5d.
- Fluxul de verificări: executant → director → `verificator-fapte` → `auditor-copywriting` → Andreea → `verificator-imagini`; `arbitru`.
- Structura 1–6 (rol, responsabilități, reguli, intrări/ieșiri, colaborare, validare) a celor 14 fișe; frontmatter-ul lor (corect); lista de 14 agenți din `CLAUDE.md`.
- Datele măsurate din `analiza_ten.md`, `profil_frumusete.md` (marcate ca estimări AI), `knowledge/profil/README.md` ca date de referință.
- `prompts/director_marketing.md` rd. 65–75 (șablon săptămânal + analiza de duminică din 05).

## 5. Informații care trebuie CORECTATE (utile, dar formulate/aplicate greșit) — per fișier

**Cele 7 fișiere prioritare**
| Fișier | Rol | Valabil | Depășit / contradictoriu / dublat (loc) | Verdict + modificare concretă |
|---|---|---|---|---|
| `content_agent/CLAUDE.md` | ordinea de citire, rutare, reguli de conținut, protocol, loc unic, echipă, structură | Pasul 0; protocolul; BLOCANT; lista de 14 agenți = fișierele; tabelul «Loc unic» (majoritar) | «Cinci tipuri de conținut» (= formate); «Platforme… fără Story»; «Calendar/plan: pauza SCOASĂ»; banner de citire fără `abordare-noua`; «Prioritate la conflict» (nr. 21); tabel Loc unic: «piloni», «Studio max 1/săpt» (nr. 19), «Imagini cu produse reale» (OK); «Structura proiectului» fără `abordare-noua/`, `STARE.md`, `knowledge/profil/`, `agents-retrase/`; «Prima revizie», «Roadmap», «Fișiere active adăugate recent» (S14) | **CORECTĂM**: «tipuri» → «formate»; adăugat «rubrică» în rutare; banner de citire și prioritate aliniate la 00 (după aprobare); «Structura» completată; **ARHIVĂM** «Prima revizie (2026-09-23)» și «Roadmap real»; **ELIMINĂM** «Fișiere active adăugate recent» (dublură a «Structurii») |
| `GRESELI-CARE-NU-SE-REPETA.md` | regulile scurte, citite primele | pct. 1–4, 8–10, 13–15, 18–21, 23–24 | pct. 6 (rd. 12) text dublat; pct. 7 (rd. 13) «fără limită de cuvinte» vs `03:11` (nr. 16); pct. 11–12 (rd. 17–18) repetă fluxul din `CLAUDE.md`/`orchestrator.md` (D5) și conțin istoric despre agenți retrași; pct. 22 (rd. 28) | **CORECTĂM** pct. 6 (typo), pct. 11–12 (o linie + trimitere la `orchestrator.md`); **PĂSTRĂM** restul |
| `REGULI-COMUNE.md` | reguli comune tuturor | §1, §4, §5 | §2 rd. 17 «Fără Story»; §3 rd. 20 «fără limită de țară și de vârstă» (nr. 1); §6 rd. 34–43 Studio (nr. 18, 19) | **CORECTĂM** §2 și §3 după deciziile ei; **PĂSTRĂM** §1, §4, §5, §6 |
| `STARE.md` | «ce e deschis ACUM» (l.1, l.23) | blocul de sus rd. 1–16 (direcția în vigoare, în lucru, așteaptă de la Andreea) | titlu dublu «citește-mă primul» (rd. 1 și rd. 21); rd. 9 «postare planificată Mi 18.11» vs plan pe pauză (nr. 20); istoricul de la rd. 19 conține stări rezolvate (ex. rd. 24–45 săptămâna 27.10) și reguli anulate (rd. 38 «ANULAT 30.10»), care pot fi citite ca stare curentă; rd. 166/168 descriu echipa de 14 agenți corect, rd. 166 conține o variantă intermediară («nou `editor`») | **PĂSTRĂM** structura și blocul de sus; **CORECTĂM** titlul dublu și rd. 9; **ARHIVĂM (mutare, nu ștergere)** istoricul de la rd. 19 — **DECIDE ANDREEA** (ea a cerut să nu se șteargă; motivul mutării = fișierul e «stare ACUM», iar istoricul rămâne în arhivă) |
| `orchestrator.md` | fișa orchestratorului | pașii de coordonare; 3d arbitru; «PENTRU-ANDREEA»; rapoarte | rd. 6 rutare doar pe formate, fără rubrică; rd. 10 (3c) excepția 23.10/27.10 identică cu GRESELI 12 (D5); rd. 35 Studio «nu pornești până nu aprobă arhitectura» (S6); rd. 45 «Ședința scrisă (retro)» — trimite la outputs/retro/ | **CORECTĂM** rd. 6 (rubrică înainte de format), rd. 35; **ELIMINĂM** copia 3c din GRESELI 12 (păstrăm într-un loc); **PĂSTRĂM** restul |
| `unelte.md` | cu ce se execută fiecare pas | rd. 9–13 (ChatGPT, retuș, decupaje), 17 ElevenLabs, 24–28 «Ce NU poate face agentul» | rd. 14 «poza reală cu produse nu se postează» (nr. 9); rd. 19 cifre [PLĂTIT] în fișier de unelte; rd. 22 platforme (nr. 6) | **CORECTĂM** rd. 14 (după decizia ei), rd. 19–22; **PĂSTRĂM** restul |
| `verificare.md` | checklist înainte de livrare | §0, §1, §5b, §5d | rd. 11 platforme; rd. 55–58 pilon Valori/Dovadă/Culise (nr. 2); rd. 73 întrebarea; rd. 78 «compoziții diferite» (nr. 14); rd. 159 «stilul Glow Diary»; rd. 164 frază necompletată; rd. 177 educațional fără produse (nr. 29); rd. 85–164 copiat în `auditor-copywriting` (D7) | **CORECTĂM** rd. 177, 159, 164; **ELIMINĂM** una din cele două copii ale celor 11 puncte; **PĂSTRĂM** restul |

**`prompts/` (8 fișiere)**
| Fișier | Rol | Depășit / contradictoriu / trimiteri | Verdict + modificare |
|---|---|---|---|
| `README.md` | cum se folosește | rd. 3 ordinea de citire fără `abordare-noua`; rd. 30–37 rutare doar pe formate; rd. 39 Studio fără rubrici | CORECTĂM: ordinea de citire; mențiune rubrică→format |
| `director_marketing.md` | metoda directorului (Agent 0) | rd. 5–9 platforme; rd. 19 public; rd. 49, 55–56, 109 piloni vechi; rd. 77 pauza scoasă; rd. 86–87 reels/«dau note»; rd. 106–138 șablon fără «Rubrică»/«Format»; rd. 11–14 lista de citit fără `abordare-noua`; rd. 65–75 analiza de duminică ✓ | CORECTĂM (câmpuri Rubrică/Format în șablon; aliniere la 01/02 după decizii); PĂSTRĂM rd. 65–75 |
| `instagram_photo_prompt.md` | prompt de poză | rd. 4–9 banner dublat (D1/D9); rd. 39–52 «nu ai șablon fix»; rd. 68–71 3 stiluri; rd. 86 paletă; rd. 104 exemplul cu «piele impecabilă»/sacou roz (etalon doar de detaliu) | CORECTĂM după decizia la nr. 14–15 |
| `instagram_post_prompt.md` | prompt de postare | rd. 5 banner; rd. 62 promptul de poză scris de `agent-postare` (nr. 2.6 pct. 2); rd. 94 trimite la outputs/rapoarte/…; rd. 113 «Story oprit» | CORECTĂM |
| `instagram_reels_prompt.md` | prompt de reel | rd. 10–12 piloni vechi; rd. 31 «reels rare»; rd. 47 avatar-only (nr. 4); rd. 76–94 pașii ElevenLabs sunt ai orchestratorului, scriși în prompt | CORECTĂM după nr. 3–4 |
| `instagram_carousel_prompt.md` | prompt de carusel | rd. 4–5 banner; rd. 66 (nr. 26); rd. 99 (nr. 29); rd. 139 trimite la outputs/rapoarte/…; rd. 164 Story | CORECTĂM |
| `instagram_stories_prompt.md` | prompt de Stories | rd. 9–14 piloni, «Story oprit»; rd. 31–41 «nu inventezi o temă» vs `01:51` (nr. 5) | CORECTĂM după nr. 5 |
| `studio_campanie.md` | regulile seriei Studio (loc unic) | rd. 10 «Tip NOU»; rd. 46, 76 întrebare la final (nr. 27); rd. 73 «max 1/săpt» (nr. 19) și «nu începe până aprobă» (S6); rd. 96–97 (S7); rd. 3 depinde de un fișier din `knowledge/examples/` (dacă se mută, trimiterea se rupe) | CORECTĂM rd. 46, 73, 76; PĂSTRĂM restul (vizual propriu = nr. 18, DECIDE) |

**Datele despre brand/ea**
- `brand.md`: CORECTĂM rd. 19 (nr. 15), rd. 64–74 (nr. 30, S12); PĂSTRĂM restul. `audience.md`: CORECTĂM rd. 23 (nr. 1). `content_strategy.md`: CORECTĂM rd. 7, 11, 37–48, 103–104 (nr. 2, 3, 7, S5). `instagram_brand_strategy_profile.md`: CORECTĂM §1, §2, §3, §8 doar la cererea ei (`00:11`). `identitate_vizuala.md`: CORECTĂM / rescriere doar la cererea ei (`03:3`, `04:3`); rd. 62 imediat (nr. 29). `reguli_imagini.md`: CORECTĂM rd. 11 după nr. 9; PĂSTRĂM restul. `tone_of_voice.md`: CORECTĂM rd. 39–41 (istoricul regulii șterse). `plan_continut.md`: CORECTĂM bannerele rd. 1, 3, 5, 7 (nr. 20). `produse_incercate.md`: CORECTĂM rd. 3 (S11). `profilul_meu.md`: CORECTĂM rd. 14 (bio vechi, nr. 30). `profil_frumusete.md`, `despre_mine.md`, `analiza_ten.md`, `knowledge/profil/README.md`: PĂSTRĂM (date). Notă: `profil_frumusete.md:23` și `profilul_meu.md:36` (ea preferă nuanțele reci pentru machiaj) vs `identitate_vizuala.md` «terracotta/warm nude» și `03` «teracotă»: tonurile de machiaj și paleta vizuală nu sunt delimitate → DECIDE ANDREEA.

## 6. Informații care trebuie ARHIVATE (mutare; fără ștergere)
1. `STARE.md` de la rd. 19 (istoric) → arhivă, cu «DECIDE ANDREEA».
2. `plan_continut.md`: secțiunile «PLAN ACTIV Mi 11–Ma 17» și «PLAN VECHI» (rd. 7–200), când ea reia planul (planul e pe pauză; bannerele rd. 1–5 rămân).
3. `content_agent/CLAUDE.md`: «Prima revizie (2026-09-23)», «Roadmap real».
4. `.claude/agents-retrase/`: deja arhivate; PĂSTRĂM acolo.
5. `preferinte.md` (jurnalul): rămâne; arhivare pe luni → DECIDE ANDREEA.
**ELIMINĂM (text duplicat/contradictoriu; nu fișiere):** D1–D10 păstrând locul unic; paragraful «Terminologia» ×5; «Fișiere active adăugate recent»; typo-ul GRESELI 6; regulile fără proveniență (S8, S10) doar după decizia ei. **Niciun fișier propus pentru ELIMINARE.**

---

## 7. Verificarea fiecărui agent (punctul 6) și modificările propuse (punctul 7 din raport)

Legendă: ✓ = fișa conține/aplică · ✗ = absent în fișă (citire integrală + grep: «fără filtru» 0, numele rubricilor 0, `abordare-noua` doar în director, «antracit/ivory/gri rece» 0) · nu se aplică.

| Agent | 1 Poziționarea | 2 Cele 5 rubrici | 3 Rubrici ≠ formate | 4 Identitatea vizuală | 5 Copywriting | 6 Responsabilități | 7 Dublare |
|---|---|---|---|---|---|---|---|
| director-marketing | ✓ prin citirea `01` (`:63`) | parțial: citește `02`, șablonul nu le folosește | ✗ (brief: Pilon/Tip) | parțial: citește `03/04`, dar `identitate_vizuala` veche | ✓ | ✓ | cu `creative-director` («aleg idei») |
| agent-postare | ✗ | ✗ | ✗ | ✗ (identitatea veche) | ✓ | ✓ | scrie promptul de poză (reg. 19) = zona `agent-poza` |
| agent-carusel | ✗ | ✗ | ✗ | ✗ (reg. 23 compoziții diferite) | ✓ | ✓ | «director de creație… text și vizual» = zona `visual-designer` |
| agent-poza | ✗ | ✗ | ✗ | ✗ (reg. 10–11, 20) | ✓ | ✓ | cu `agent-postare` |
| agent-reels | ✗ | ✗ | ✗ | nu citește `identitate_vizuala` | ✓ | ✓ | – |
| agent-stories | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | – |
| creative-director | ✗ | ✗ | ✗ («Tip: STUDIO») | ✗ (reg. 4 nu repeta estetica) | ✓ (nu scrie texte) | ✓ | cu director la hook/idei |
| visual-designer | ✗ | ✗ | ✗ | ✗ (reg. 6) | nu scrie texte | ✓ | cu `agent-carusel`/`agent-poza` la prompturi |
| verificator-fapte | ✗ | ✗ | ✗ | nu se aplică | nu se aplică (declarat) | ✓ | parțial cu `auditor-copywriting` (coerență) |
| verificator-imagini | ✗ | ✗ | ✗ | ✗ (nu verifică recognoscibilitate/paletă; reg. 1 veche) | nu se aplică | ✓ | – |
| auditor-copywriting | ✗ | ✗ | ✗ | pct. 3 «consistență cu identitatea» fără definiția ei | ✓ | ✓ | `verificare.md` (D7); Partea B vs `auditor-reguli` |
| auditor-reguli | ✗ | ✗ | ✗ | nu se aplică | nu se aplică | ✓ | – |
| research | ✗ (public din RC §3) | ✗ | ✗ | nu se aplică | nu se aplică | ✓ | – |
| arbitru | ✗ | ✗ | ✗ | nu se aplică | nu se aplică | ✓ | – |

**Fiecare agent trebuie să primească aceleași informații strategice de bază:** în prezent doar `director-marketing` primește `abordare-noua/` (nr. 22). **Modificări propuse (toate cer aprobare):**
- **Toți 14:** să trimită, în lista de citit, la aceleași fișiere ale ei (`abordare-noua/00`, `02` pentru rubrici, `01 §1` pentru poziționare; fără document nou); linia de prioritate la conflict aliniată la `00:5`.
- **director-marketing:** câmp «Rubrică» și «Format» separate în șablon; analiza de duminică în responsabilități; reg. 16–17 (ritm, «dau note»); lista de citit din `prompts/director_marketing.md` aliniată la fișă.
- **agent-postare / agent-carusel / agent-poza / agent-stories / agent-reels:** rubrica din brief înaintea formatului; reg. 26/20/23/21/16 (produse reale) aliniate la `reguli_imagini` §5b; `agent-reels` reg. 2 și `agent-stories` reg. 1–3, 16 după decizia la nr. 3–5; `agent-poza` reg. 10–11, 20 și `agent-carusel` reg. 23 după nr. 14–15; clarificat cine scrie promptul de imagine (2.6 pct. 2).
- **creative-director / visual-designer:** reg. 4 / reg. 6 după nr. 18; `visual-designer` reg. 1 de aliniat cu D2 din `00` (poza reală ca referință rămâne).
- **verificator-imagini:** reg. 1 (PASUL 0 vechi) aliniată la `reguli_imagini` §5b; eventual verificarea de recognoscibilitate doar dacă ea o cere (nr. 14–15).
- **auditor-copywriting:** pct. 5(d) (întrebarea); pct. 11/20 (proveniență) după decizie; să citeze definiția de «identitate» a ei (pct. 3 din cele 11).
- **auditor-reguli / arbitru:** reg. 6 / §3 pct. 3 aliniate la `00:5` (nr. 21).
- **research:** §2 pct. 1 (publicul) după decizia la nr. 1.
- **verificator-fapte:** fără modificare de conținut; doar trimiterea comună.

---

## 8. Lista acțiunilor care necesită aprobarea ei

**A. Decizii (fără ele nu pot fi corectate documentele):** (1) public țintă; (2) relația piloni 01 ↔ rubrici 02 ↔ tip-sursă ↔ tip-obiectiv ↔ categorie (și unde intră Studio); (3) Reels (pondere și conținut, avatar vs demonstrații); (4) Stories; (5) TikTok în paralel; (6) ritm și ora 14–16; (7) KPI; (8) fotografii reale: cine le face; (9) chip AI; (10) «dau note»; (11) limita pentru review negativ; (12) denumirile din `03` față de `02` (Honest Reviews / Comparisons / Community); (13) paleta de testat vs `identitate_vizuala`, «compoziție diferită» vs recognoscibilitate, «text puțin» vs «fără limită de cuvinte», delimitarea tonuri de machiaj / paletă vizuală; (14) fișierul-sursă pentru «cum arată o postare de-a noastră»; (15) cine scrie promptul de imagine; (16) Studio vs recognoscibilitate și limita 1 vs 1–2/săpt; (17) planul 16–22.11 (pauză) și Studio Mi 18.11; (18) comentarii/comunitate; (19) postări personale non-beauty; (20) bio IG/TikTok actual; (21) arhivarea istoricului din `STARE.md` și a jurnalului; (22) regulile fără proveniență (S8, S10); (23) soarta temelor «calendare/box-uri».
**B. Corecturi pe care le pot aplica după «da», pe fișier:** `plan_continut.md` (bannere); `content_agent/CLAUDE.md` («tipuri»→«formate», «Structura», «Calendar/plan»); GRESELI pct. 6; RC §2–3; `studio_campanie.md` rd. 46/76; regula 14.11 în cele 9 locuri; regula întrebării în `instagram_carousel_prompt.md:66` și `auditor-copywriting.md` 5(d); `verificare.md` rd. 159/164; `unelte.md:14`; `brand.md`/`profilul_meu.md` (bio); `produse_incercate.md:3`; `tone_of_voice.md:39–41`; liniile din cele 14 fișe (secț. 7).
**C. Arhivări (câte un «da» per fișier/secțiune):** secț. 6 pct. 1–3, 5.
**D. Eliminări de text duplicat:** secț. 6 («ELIMINĂM»).

---

## 9. Verificare de consistență — toți agenții folosesc aceeași structură editorială și aceleași definiții?
| Agent | Aceleași 5 rubrici (nume exacte din 02) | Aceeași definiție rubrică ≠ format | Aceeași poziționare | Aceeași identitate vizuală (04/03) |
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
**Concluzie: sistemul NU este consistent** (1 din 14 agenți parțial).

---

## 10. Citit / necitit și reguli verificate
**NEVERIFICAT (necitit):** `limba_romana_beauty.md`, `haine_folosite.md`, `hashtaguri.md`; `preferinte.md` rd. 1–699 (căutări țintite doar); restul din `profilul_meu.md`, `despre_mine.md`, `analiza_ten.md`, `produse_incercate.md`; `agents-retrase/` (doar frontmatter); `knowledge/` poze, curs, examples (în afara domeniului); `content_agent/CLAUDE.md` fără numere de rând. **Verificare incompletă → nu dau «CURAT»; verdictul CONFLICTE rămâne valid.** Disclozură: înainte de delimitarea ei am deschis `outputs/idei_in_asteptare.md` (rd. 1–60) și am rulat Glob/Grep pe nume din `outputs/`; nimic din ele nu e folosit aici.

**Reguli verificate:** nu am modificat nimic (✓) · `outputs/` în afara raportului (✓, cu disclozura de mai sus) · nu am redenumit/modificat rubricile (✓) · nu am ales între reguli care se contrazic (✓, DECIDE ANDREEA) · nu am decis așezarea axei «tip» lângă rubrici/formate (✓) · cele 4 categorii folosite (✓) · nicio ștergere propusă fără aprobare per fișier (✓) · fiecare problemă are loc și motiv (✓) · BLOCANT marcat la conflictele nerezolvabile (✓: nr. 1, 2, 3, 5, 9, 15, 18, 22) · NEVERIFICAT în verdict (✓) · RC §1 «Dezvoltarea observațiilor»: nu se aplică.

*Nota versiunii 1:* a fost scrisă în `content_agent/outputs/rapoarte/2026-11-14-audit-reset-sistem.md` (conținea constatări despre `outputs/`). Nu o pot șterge; calea e dată orchestratorului ca s-o șteargă cu acordul ei.
