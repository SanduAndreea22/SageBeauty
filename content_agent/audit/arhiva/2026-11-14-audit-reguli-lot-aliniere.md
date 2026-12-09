# Audit reguli, lot «aliniere la abordarea nouă» (cerere: 2026-11-14-2350)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-14-2350-auditor-reguli-lot-aliniere.md`. Domeniu: cele 35 de fișiere ale lotului, verificate față de abordarea nouă (`context/abordare-noua/`) și față de restul regulilor. Nu am modificat nicio regulă și n-am atins `outputs/`. Raportul e scris pe 15.11, în calea indicată în cerere (data din nume e cea din cerere).

## VERDICT: CONFLICTE (1 BLOCANT) — VERIFICARE PARȚIAL INCOMPLETĂ
- **NEVERIFICAT:** (a) dacă textele din lot sunt identice cu cele aprobate de Andreea în conversație (n-am `git`, nu văd diferența; am citit starea de acum); (b) `context/preferinte.md` r.1–705 (citit doar la nevoie; folosit grep + r.706–868); (c) `STARE.md` (nu e pe lista fișei); (d) dacă lista celor 35 de fișiere e completă.
- Ce s-a aliniat corect (verificat): ordinea de citire în `content_agent/CLAUDE.md`; public/ritm/KPI în RC §3, profil §2–3, audience, content_strategy; pilonii scoși din agenți/prompturi; regula întrebării ștearsă (grep: nicio urmă activă); Reels fără avatar în `agent-reels` și `instagram_reels_prompt`; fotografiile reale din strategie acoperite prin imagini generate (`reguli_imagini.md` §1, preferinte 14.11 «aprob I1») — deci NU mai e conflict; BLOCANT-urile din auditul anterior de azi (orchestrator pct 3 și pct 6) arată rezolvate în `orchestrator.md` r.9 și r.12.
- Trimiteri rupte: nu am găsit (verificat existența: audit/, delegari/, jurnal, retro/, planuri/INDEX.md, knowledge/curs/*.md, examples/*, rapoartele citate, `agents-retrase/`).

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. BLOCANT — CONFLICT REGULI: «produs lipsă → se cere de la Andreea» vs «fără să o întrebi»**
- A: `context/reguli_imagini.md` r.53: «Fără produs real disponibil (poza lipsește): se cere de la Andreea sau itemul se mută.»
- B: `verificare.md` r.176: «lipseste unul → alegi alt produs sau alt unghi (fara sa o intrebi)»; `identitate_vizuala.md` r.68: «alegi alt produs din lista ei sau alt unghi, fără să o întrebi»; `agent-carusel.md` r.60 la fel; `studio_campanie.md` r.41 și `creative-director.md` r.22: «nu se cere poza la Andreea»; `GRESELI` r.13 (regula 5): «Ea doar aprobă ideile și generează pozele» + «Nu-i pui întrebări de fapt» (cererea unei poze nu e în lista de excepții).
- Ordine: `reguli_imagini.md` e sursa unică la imagini și are intrarea cea mai nouă (12/14.11), dar contrazice GRESELI 5 și Studio, ambele reguli ale Andreei. Nu aleg.
- Corectură propusă (decide Andreea): (i) se păstrează «se cere» și se adaugă la GRESELI 5 excepția «poza lipsă a unui produs» + se șterge «fără să o întrebi» din verificare/identitate/agent-carusel; sau (ii) se scoate «se cere de la Andreea» din `reguli_imagini.md` r.53 (rămâne «alt produs / alt unghi»).

**2. Pauza planului nu e reflectată în prompturi și fișe (învechit)**
- `CLAUDE.md` (content_agent) r.58: «PAUZA ACTIVA … fara „urmatorul item”»; r.59–61 condiționează cu «(si planul NU e pe pauza)», dar r.61: «Daca nu exista plan activ … ii propui un plan nou».
- Fără condiția pauzei: `instagram_photo_prompt.md` r.28–30, 141, 143; `instagram_post_prompt.md` r.41–43, 112, 114; `instagram_carousel_prompt.md` r.36–38, 164; `instagram_reels_prompt.md` r.28–30, 100, 102; `instagram_stories_prompt.md` r.116; `agent-poza.md` r.29; `agent-carusel.md` r.35; `agent-postare.md` r.37; `agent-reels.md` r.20, 40, 86; `content_strategy.md` r.26–48; `verificare.md` r.216.
- Câștigă: `CLAUDE.md` r.58 + preferinte 14.11 (T1–T3). Corectură: în fiecare loc, «iei următorul item … sau ceri un plan nou» → «dacă planul nu e pe pauză; în pauză, doar ce cere ea»; «Pasul următor … din plan» → propunere care nu cere item din plan; `CLAUDE.md` r.61 «propui un plan nou» → doar «la cererea ei / după reluare».

**3. Stories: contradicție internă**
- `agent-stories.md` r.13, 16, 44 și `instagram_stories_prompt.md` r.14, 17, 78: Stories apar în plan, propuse de director. Dar `agent-stories.md` r.46 și `instagram_stories_prompt.md` r.110: «Stories nu marchează itemi din plan_continut.md (planul acoperă doar postările din feed)».
- Câștigă: preferinte 14.11 «Stories doar în plan» (X1–X11). Corectură: șterse r.46 / r.110; itemul Stories din plan se marchează «făcut» ca orice item.

**4. Studio: volum și număr de slide-uri**
- Limita: `studio_campanie.md` r.73 și `content_agent/CLAUDE.md` r.135: «1–2 pe săptămână» (Andreea, 14.11, U2–U3) vs `orchestrator.md` r.51 «max 1 carusel Studio/săptămână» și `director_marketing.md` r.84 «cel mult 1 carusel/saptamana». Câștigă 1–2. Corectură: cele două locuri.
- Slide-uri: `studio_campanie.md` r.10 și `instagram_carousel_prompt.md` r.50 «fără minim/maxim» (14.11) vs `studio_campanie.md` r.19, `REGULI-COMUNE.md` r.38, `creative-director.md` r.17, `orchestrator.md` r.47: «3–5 slide-uri». Câștigă «fără minim/maxim» (14.11, mai nou; preferinte 721 a inclus Studio). Corectură: scos «3–5» din cele patru locuri (panorama = exact 3 slide-uri rămâne caz separat).

**5. Rămășițe vechi în fișiere din lot**
- `profilul_meu.md` r.93 «Fără Story Instagram» (vs RC r.18, profil §8); r.94 «4–5 postări» (loc unic: 4, `content_strategy.md` r.11); r.99 «Trăsăturile feței nu se schimbă niciodată» (înlocuit 14.11, J1–J3: `identitate_vizuala.md` regula 7); r.100 «Reels: doar când le cer eu» (vs profil §8 r.56 și `content_strategy.md` r.7: se propun în plan).
- `content_strategy.md` r.159 «reels rar» (preferinte 14.11: «fără Reels rare»); r.7 și r.22 «Carusele + poze rămân formatele de bază / principale» vs `abordare-noua/01` §6 (Reels 35%).
- `audience.md` r.31: «formatele principale, nu reels-urile» (aceeași contradicție cu 01 §6).
- `brand.md` r.74: «ea nu postează Story» (vs Stories în plan).
- `tone_of_voice.md` r.31: «scriptul de voiceover» la Reels; Reels sunt fără voce generată (`agent-reels.md` r.31, `instagram_reels_prompt.md` r.46). Idem `auditor-copywriting.md` r.17 («text pe ecran și voiceover»). `tone_of_voice.md` r.3: «3 tipuri de conținut» (sunt 5 + Studio).
- `unelte.md` r.20: TikTok «photo mode — … fără video» (vs Reels în plan; neconfirmat dacă se postează video pe TikTok; `plan_continut.md` r.125 menționează un reel pe TikTok).
- `verificare.md` r.197: «Coperta cu fața ei are prioritate la ce se postează pe IG» (test) vs `04-identitate…` și 01 §7 («nu mai folosim aproape exclusiv același chip»; unele postări doar despre produs). Recomandare: scos sau marcat depășit.
- `instagram_brand_strategy_profile.md` r.60 (§9): propoziția despre ce rămâne interzis la Studio e dublată în aceeași linie (pot diverge).

**6. Ordinea de citire: `00-CITESTE-ma.md` lipsește din fișe**
- `content_agent/CLAUDE.md` r.7: pasul 2 = `00-CITESTE-ma.md`, «citit de toți agenții»; `00-CITESTE-ma.md` r.3: «directorul și toți agenții». Dar `REGULI-COMUNE.md` r.3 și r.24 (ordine: GRESELI → RC → fișă) și prima frază din 13 fișe (`agent-*`, `verificator-*`, `auditor-*`, `research`, `arbitru`, `creative-director`, `visual-designer`) nu o pomenesc; doar `director-marketing.md` r.65 o citește. Câștigă `CLAUDE.md` (R1–R2, 14.11). Corectură: RC r.3 și §4 + prima propoziție din fiecare fișă: «GRESELI → `abordare-noua/00-CITESTE-ma.md` → RC → fișa».

**7. «Tip» — trei sensuri, MIXT dispărut din plan**
- `director_marketing.md` r.82 (planul): tip = «educațional, părere personală sau Studio» (fără MIXT); r.105 (brief): «Tip: creștere / brand»; r.123: TIP DE CONTINUT = EDUCATIONAL / EXPERIENTA / STUDIO / MIXT. `director-marketing.md` r.52 (tip = creștere/brand) vs r.53 (tip = cel din rubrică→format→tip). Preferinte 14.11 («Da lasă și MIXT și lasă EXPERIENȚĂ») cere MIXT și EXPERIENȚĂ. Corectură: în plan, tip = EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO; «creștere/brand» redenumit (ex. «Obiectiv»).
- `director-marketing.md`: regulile 25 și 26 apar de două ori (r.53–56); referința «regulile 25–26» e ambiguă.

**8. Rămășițe neaplicate din auditul anterior de azi** (`director_marketing.md`): r.21 numește rapoartele `.logica.md`, `.verificare.md` (convenția din `orchestrator.md` r.59: `fapte`, `arbitru`, `imagini`, `audit-copywriting`); r.57 «3 observații + 1 recomandare, nu mai multe» vs șablonul săptămânal r.62–72 (top 3, recomandări la B, C, F) — textul nu spune că r.57 e doar pentru raportul pe o postare.

**9. `00-CITESTE-ma.md` și antetele din `abordare-noua/`**
- `00-CITESTE-ma.md` r.11 enumeră «piloni» în 01, iar preferinte 14.11 spune «Pilonii dispar»; r.13: «Nu se aplică încă: rescrierea `identitate_vizuala.md`, a profilului strategic» — deja aplicate (identitate_vizuala r.35–36, profil §2, §3, §7). Antetele `03` r.3 și `04` r.3 («nu modifică `identitate_vizuala.md` până nu spune ea») sunt depășite de N1–N3, J1–J3, O1.
- Notă: 01 (verbatim) păstrează pilonii 30/25/20/15/10 și formatele 40/35/25; deciziile ulterioare («fără procente fixe», pilonii dispar) fac din ele istoric. Corectură: o linie în `00-CITESTE-ma.md` («pilonii și procentele din 01 sunt înlocuite de rubrici; 14.11»), fără a atinge textul ei.

**10. `plan_continut.md` — reguli vechi în corpul istoric**
- r.9 «reels și „dau note” nu se propun»; r.19 conflict «imagini generice la EDUCAȚIONAL» (înlocuit 12/14.11); r.94, r.110 «Fără Story/Threads/reels/„dau note”», «personale doar Sa/Du». Andreea a cerut să rămână planurile, nu abordările vechi (preferinte 14.11 «am șters prea mult»). Corectură: banner la început: «corpul de mai jos e istoric; regulile din el nu sunt active», fără ștergerea planurilor.

**11. Rubrică vs categorie; log fără rubrică**
- `content_strategy.md` r.99: rubricile sunt «singura structură», dar `CLAUDE.md` (nerepetare, r.~64), `instagram_*_prompt.md` («categoria din content_strategy.md») și «Rotatie de teme» folosesc categorii; `orchestrator.md` r.27 nu cere rubrica în `log.md`, deși `director_marketing.md` r.52 numără rubricile din log. Corectură: rândul de log primește câmpul «Rubrica»; se precizează că «categoria» = unghi de conținut, nu structură.

### Grupa 2 — neconfirmate
- Dacă regula «personale doar sâmbăta/duminica» (13.10, reconfirmată 03.11) mai e activă: apare doar în corpul din `plan_continut.md`; `content_strategy.md` r.15 (M1–M5, 14.11) nu o pomenește.
- Dacă `agent-postare.md` r.54 și `instagram_post_prompt.md` r.60 («`agent-poza` scrie promptul imaginii» vs «scrie TU promptul») sunt rămășițe: Y1–Y4 (14.11) spune că în postări promptul îl scrie `agent-postare`, dar «poza singură cu text» (22.10) e ambiguă între «postare» și «poză singură».
- Dacă `STARE.md` conține reguli vechi (necitit).

### Grupa 3 — ipoteze
- Rămășițele din pct. 2, 5, 7 provin probabil din aplicarea pe fișiere alese (Q/S/T/X/Y), fără trecerea prin toate fișierele cu aceeași formulare.
- `unelte.md` r.20 probabil e învechit (reels pe TikTok apar în log), nedemonstrat.

### Grupa 4 — decizii care aparțin Andreei
1. Pct. 1 (BLOCANT): poza lipsă — se cere de la ea sau nu.
2. Stories (`01` §8: «Story cu întrebare/sondaj», «Story personal») independente vs `instagram_stories_prompt.md` r.25–41 («nu sunt conținut nou, pornesc dintr-un conținut existent»); `01` e «neaprobat ca plan».
3. Procentele din `01` (piloni, formate 40/35/25) — rămân sau «fără procente fixe» le înlocuiește definitiv.
4. Prețuri: rubricile («Merită sau nu prețul?», «buget de 200 lei», «prețuri diferite» în 01 §5) vs GRESELI 7 «Fără prețuri pe imagini» și RC §1 (prețuri neinventate). Când poate apărea un preț/buget dat de ea pe imagine?
5. Beauty Stories («povești în care produsele devin parte dintr-un moment») vs excepția RC §1 r.8 (experiență nespusă = propusă + «da» la fiecare postare) vs Studio (povești imaginare aprobate prin decizia finală). Mecanismul pentru rubrica 01, în afara Studio.
6. Dacă «personale doar Sa/Du» se mai aplică (Grupa 2).
7. Dacă TikTok primește și video (Reels), pentru `unelte.md`.

## B. Fișiere citite

**Integral:** `GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `REGULI-COMUNE.md` r.1–44; `content_agent/CLAUDE.md` (text primit în context + grep pentru numere de rând); `/CLAUDE.md` (în context); `orchestrator.md` r.1–65; `verificare.md` r.1–224; `unelte.md` r.1–29; `context/instagram_brand_strategy_profile.md` r.1–69; `context/abordare-noua/00–05` (integral); toate cele 8 din `prompts/` (README, director_marketing, carousel, photo, post, reels, stories, studio_campanie); toate cele 14 fișe din `.claude/agents/`; din `context/`: audience, brand, content_strategy, identitate_vizuala, reguli_imagini, tone_of_voice, plan_continut, limba_romana_beauty, hashtaguri, haine_folosite; `knowledge/profilul_meu.md`; `audit/2026-11-14-audit-reguli-dupa-aplicare.md` (pentru comparație); cererea.
**Parțial:** `context/preferinte.md` r.706–868 + grep pe tot fișierul (r.1–705 necitite integral).
**Necitite (motiv):** `STARE.md` (nu e pe listă); `outputs/` (interzis); `.claude/agents-retrase/` (retrase, doar existența); alte rapoarte din `audit/` și cereri din `delegari/` (nu sunt reguli); `knowledge/` în afară de `profilul_meu.md` (nu e în lot).
**Citit în plus:** `audit/2026-11-14-audit-reguli-dupa-aplicare.md`.

## C. Reguli verificate
- Contradicții în lot: ✗ (pct. 1, 3, 4, 5, 7, 8)
- Reguli învechite: ✗ (pct. 2, 5, 9, 10)
- Ordine de prioritate indicată: ✓ (pct. 2–9); pct. 1 nu se poate rezolva
- Dubluri care pot diverge: ✗ (pct. 5 profil §9, 7, 11)
- Trimiteri rupte: ✓ (niciuna găsită)
- Reguli imposibile: ✗ pct. 1 (Andreea nu face poze, dar se cere poza)
- Sursă și statut: ✓ pentru deciziile 14.11 din preferinte; NEVERIFICAT textul aplicat = textul aprobat
- Aceeași sarcină, instrucțiuni diferite: ✗ (pct. 1, 3, 4)
- Pasul 0 (tip → surse): ✓ fără conflict; STUDIO lipsește din enumerările de tip din unele prompturi (minor)
- BLOCANT marcat: ✓ (pct. 1)
- Nu am modificat reguli / n-am atins `outputs/`: ✓
- Citire integrală: ✓ pentru listă, exceptând `preferinte.md` (la nevoie) → verificare parțial incompletă pe (a)–(d)

## D. Pentru orchestrator
CONFLICTE, 1 BLOCANT (pct. 1: poza lipsă a produsului), verificare parțial incompletă (git, preferinte r.1–705, STARE). Aplică corecturile doar după aprobarea Andreei pe textul exact; rulez din nou după aplicare.
