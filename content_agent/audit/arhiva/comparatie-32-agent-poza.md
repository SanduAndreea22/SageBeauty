# Comparația 32: `.claude/agents/agent-poza.md` cu abordarea nouă (18.11.2026)

Cerere: `delegari/cereri/2026-11-18-1500-auditor-reguli-comparatie-32-agent-poza.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă. Nu am modificat nicio regulă și n-am atins `outputs/`.

**Verdict: CONFLICTE (10 contradicții confirmate, nicio BLOCANT).** În toate câștigă abordarea nouă și deciziile ei din 14.11+ (`abordare-noua/00` r.5; `CLAUDE.md`, «Prioritate la conflict»). «Fără eyeliner grafic» NU e contradicție confirmată: decizia e a ei (grupa C). Formulările propuse urmează modelul deja aplicat în `instagram_photo_prompt.md` (comparația 25), `agent-carusel.md` (30) și `agent-postare.md` (31).

## Evidența citirii
- **Integral:** `agent-poza.md` (r.1–103); `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `abordare-noua/00`–`06`; cererea; `audit/lista-comparatie-abordare-noua.md`; `audit/comparatie-25-photo.md`; `audit/comparatie-31-agent-postare.md`; `knowledge/profil_frumusete.md` (r.1–32); `content_agent/CLAUDE.md` (din contextul sesiunii).
- **Parțial:** `context/preferinte.md` r.700–1147 (de la intrarea din 13.11, înainte de prima din 14.11 la r.708, până la sfârșit, fără goluri; r.1–699 necitite, anterioare cerinței); `identitate_vizuala.md` r.1–70; `reguli_imagini.md` r.1–60 (restul doar titluri); `prompts/instagram_photo_prompt.md` r.56–85 + grep; `haine_folosite.md` r.1–15; `agent-carusel.md` doar grep (model de formulări); `verificare.md` doar grep («eyeliner», «machiaj»).
- **Necitite:** restul `CLAUDE.md`-urilor/fișelor/prompturilor din lista standard (`orchestrator.md`, `unelte.md`, profilul strategic, `tone_of_voice.md`, `content_strategy.md`, `limba_romana_beauty.md`, `brand.md`, `good_posts.md`, `log.md`): cererea limitează domeniul la fișa 32 față de abordarea nouă. NEVERIFICAT: ce înseamnă etichetele «A6» (r.44) în `preferinte.md` r.1–699 (apare la r.311 și r.353, conținut necitit).
- Verificare completă pentru domeniul cerut. Nu am verificat dacă textele din `preferinte.md` au fost aplicate corect în alte fișiere.

## A. Confirmate direct în sursă (contradicții)

**1. «La diferență câștigă fișierul-sursă», fără excepție (k)**
- Fișă r.7: «La diferență câștigă fișierul-sursă.»
- Referință: `abordare-noua/00` r.5: «Unde un fișier vechi spune altceva decât acest folder […], câștigă acest folder»; `preferinte.md` r.1144: excepția se aplică și celorlalte fișe.
- Corectură, r.7: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă.»

**2. Lista de citit fără `abordare-noua/01`–`06` (l)**
- Fișă r.7 și r.64–78: doar `00-CITESTE-ma.md`; `01`–`06` lipsesc.
- Referință: `abordare-noua/00` r.3: «Se citesc înainte de orice conținut sau plan (directorul și toți agenții)»; `REGULI-COMUNE.md` r.3 și §4.
- Corectură: r.7 «…`00-CITESTE-ma.md` (și `01`–`06` înainte de orice conținut sau plan)»; în «Obligatoriu, integral» (r.65) adaugi `content_agent/context/abordare-noua/01-strategie-de-crestere.md` … `06-brief-seria-studio.md`, ca în `agent-carusel.md` r.79.

**3. Fișa de surse fără RUBRICA (d)**
- Fișă r.16: «identifici tipul (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și scrii „Fișa de surse” (tip / surse folosite cu rol / surse excluse)».
- Referință: `abordare-noua/00` r.7 și r.9 (rubrica = seria editorială, numele exacte); `preferinte.md` r.949 (rubrica fără brief: propusă de executant în Fișa de surse), r.1123, r.1126, r.1143.
- Corectură, r.16: «…surse excluse / RUBRICA: din brief; fără brief, propusă de tine, una din cele 5 din `abordare-noua/02`).» STUDIO nu se adaugă (v. C.2).

**4. Stilul pozei ales după tipul ideii (autentic / editorial / lifestyle), nu după rubrică (c)**
- Fișă r.11: «alege stilul vizual potrivit fiecărui tip de postare»; r.18: «Alegi deliberat stilul (autentic / editorial / lifestyle)»; r.42: «review sincer sau experiență personală = autentic (lumină naturală, cadru real); look, machiaj sau transformare = editorial (lumină puternică de revistă, fundal simplu); poveste personală sau rutină = lifestyle».
- Referință: `abordare-noua/03` r.5–12 (direcție vizuală pe rubrică: Beauty Stories «fotografie cinematică, atmosferă, storytelling»; The Honest Verdict «fundal curat, produs clar, verdict vizibil»; Beauty Face-Off «două produse, contrast, comparație»; The Beauty Club «întrebări mari, text puțin, alegeri clare»; Beauty Diaries fără stil descris); `preferinte.md` r.1093 (stilul de poză după rubrică; scoase «autentic / editorial / lifestyle»), r.1021 (lumina după rubrică și paletă, implicit naturală), r.1126 (aplicat în `instagram_photo_prompt.md` r.60–69, r.60: «Stilul si lumina se aleg dupa rubrica itemului […] implicit lumina naturala»).
- Corectură: r.11 «alege stilul vizual potrivit rubricii itemului»; r.18 «Alegi deliberat stilul și lumina după rubrica itemului (`abordare-noua/03`) și după brief; implicit lumină naturală, aspect de viață reală; Beauty Diaries nu are stil descris, îl alegi după idee»; r.42 înlocuit cu: «Stilul și lumina se aleg după rubrica itemului (`abordare-noua/03-directie-vizuala-pe-rubrici.md`) și după brief; implicit lumină naturală (`identitate_vizuala.md`, regula 5). Dacă Andreea cere un stil, îl respecți. Etalonul editorial rămâne pentru portretele „wow” (regula 16).» Titlul r.13 din punctul 6 al validării nu se schimbă.

**5. «Mereu prompt… (Andreea nu face poze)» (b)**
- Fișă r.53: «Mereu prompt pentru ChatGPT (Andreea nu face poze). Excepție: poza reală fără produs (loc sau moment, ex. Kong) se postează ca atare, fără prompt».
- Referință: `preferinte.md` r.879 (15.11, primul swatch făcut de ea), r.949 (poze reale făcute de ea se postează când directorul le pune în plan și ea aprobă), r.1024 (17.11: «Andreea nu face poze» înlocuit); `GRESELI` r.11; `reguli_imagini.md` §1 r.9.
- Corectură, r.53: «Fiecare poză se livrează ca prompt pentru ChatGPT. Excepții: poza reală fără produs (loc sau moment, ex. Kong) și pozele noi făcute de ea (ex. swatch-uri), puse în plan de director și aprobate de ea (`reguli_imagini.md` §1); la acelea nu scrii prompt.» Șters «(Andreea nu face poze)».

**6. `produse_incercate.md` interzis la EDUCAȚIONAL, dar produsele reale cerute la orice tip**
- Fișă r.28: «`knowledge/produse_incercate.md` […] se citesc doar la EXPERIENȚĂ/MIXT»; r.79: «`produse_incercate.md` (doar EXPERIENȚĂ/MIXT […])». Dar r.54: «Produs real al ei (la orice tip, inclusiv EDUCAȚIONAL, din `produse_incercate.md`)».
- Referință: `preferinte.md` r.727 și r.832 (14.11: produse reale pe imagini și la EDUCAȚIONAL; regula veche ștearsă); r.1126 (comparația 25) și r.1129 (comparația 26): «la EDUCAȚIONAL se consultă din `produse_incercate.md` doar lista și pozele, nu părerile».
- Corectură, r.28 și r.79: adaugi «; la EDUCAȚIONAL, pentru produsele de pe imagini, consulți doar lista și pozele, nu părerile ei».

**7. «Dezvoltarea din notele ei» fără domeniu (f, «Rolul agentului»)**
- Fișă r.30: «Textul de descriere: experiențele și părerile le dezvolți din notele ei» (nu spune la ce tip; r.26 interzice notele la EDUCAȚIONAL).
- Referință: `preferinte.md` r.1039 (17.11: «Rolul agentului» = EXPERIENȚĂ/MIXT/postări personale; nu la EDUCAȚIONAL), r.1123, r.1126 (r.128 din photo prompt).
- Corectură, r.30: «La EXPERIENȚĂ/MIXT și postări personale: experiențele și părerile le dezvolți din notele ei; la EDUCAȚIONAL nu sunt note de dezvoltat și nu apar păreri ale ei. Experiență nespusă de ea…».

**8. «Dovada de încredere» arătată de poză, fără limită (regula 17)**
- Fișă r.46: «când brieful are „Dovada de încredere”, poza o arată dacă se poate».
- Referință: `preferinte.md` r.802 (14.11: imaginile generate din poze reale «nu se prezintă ca dovadă/rezultat real»), r.994 (EDUCAȚIONAL: dovada doar din fapte cu sursă), r.1024 (ilustrații de stil, nu dovadă); aplicat în `instagram_photo_prompt.md` r.16 (comparația 25).
- Corectură, r.46: «…poza o arată dacă se poate: produsul ei real din poza de referință; imaginea generată e ilustrație, nu dovadă sau rezultat real (`reguli_imagini.md` §1); la EDUCAȚIONAL dovada vine doar din fapte cu sursă».

**9. Descrierea: «fără întrebare structurată la final»**
- Fișă r.35: «Nu e caption complet de postare: fără întrebare structurată la final, fără hashtag-uri pe rând separat.»
- Referință: `preferinte.md` r.718–719 și r.735 (14.11: «Hai să ștergem și regula cu întrebările»; locul întrebării îl alege directorul la brief, poate fi «nicăieri»), r.1012 (17.11); aplicat în `instagram_photo_prompt.md` r.121: «intrebarea, daca brief-ul o pune, e dupa `tone_of_voice.md`».
- Corectură, r.35: «Nu e caption complet de postare: fără hashtag-uri pe rând separat; întrebarea, dacă brieful o pune, e după `tone_of_voice.md` („Intrebarea finala si fraza de trimitere”).»

**10. Planul: frontmatter, «item din plan», `plan_continut.md`, marcarea itemului (m)**
- Fișă r.3 (frontmatter): «pentru un item din plan, pornind de la brief»; r.10: «pentru un item din plan»; r.17: «Citești brieful directorului și ideea itemului din plan»; r.79: «`plan_continut.md` (itemul tău)»; r.82: «itemul din `plan_continut.md`»; r.86: «marcarea itemului „făcut”».
- Referință: `preferinte.md` r.745 (planul pe pauză: doar ce cere ea explicit), r.1035 (în `plan_continut.md` a rămas doar ghidul de pauză; planurile sunt arhivate), r.1132, r.1138 (marcarea itemului doar dacă există plan activ), r.1144 (frontmatter la `agent-carusel`).
- Corectură: frontmatter «…pornind de la brief sau de la ideea ei.»; r.10 «pentru un item din plan, când există brief, sau pentru ideea ei»; r.17 «Citești brieful directorului (`outputs/briefuri/`) sau ideea dată de Andreea»; r.79 și r.82 «`plan_continut.md` (itemul tău, doar dacă există plan activ)»; r.86 «marcarea itemului „făcut” (doar dacă există plan activ)».

## B. Fără acoperire în cuvintele ei (propus pentru ștergere, scurt)
- r.44 «; A6» (cod de decizie; aceeași practică aprobată la fișierele 1, 3, 5, 10, 29: `preferinte.md` r.976, 982, 1018, 1141). Propun: șters, regula rămâne («decizia Andreei 29.09; nu „tonuri calde”»).

## C. Neconfirmate / decizii ale Andreei (nu sunt contradicții cu abordarea nouă)
1. **«Fără eyeliner grafic» (r.44 și r.98; și `verificare.md` r.166, `knowledge/profil_frumusete.md` r.24) — DECIZIA EI.**
   - `abordare-noua/04` r.12–13: «Compozițiile, unghiurile, machiajul, expresiile și scenele pot varia». Nu pomenește eyeliner-ul. Regula limitează un element al machiajului, nu interzice variația; deci nu o contrazice direct.
   - Sursa regulii: cuvintele ei dinainte de 14.11: `profil_frumusete.md` r.6–7 și r.24 («preferinta ei»), `produse_incercate.md` r.42 și r.57 («nu sunt fana de eyeliner», ABH Liquid Liner 1/10), `knowledge/profilul_meu.md` r.63. Cuvântul «grafic» e al agenților.
   - Nu apare în `prompts/` (grep) și nici în alte fișe din `.claude/agents/`; apare doar în `agent-poza.md` (2 locuri), `verificare.md` și `profil_frumusete.md`.
   - Opțiuni: (a) rămâne (preferință personală, machiajul variază în rest) — recomandarea mea, fără contradicție; (b) o scoți din cele patru locuri dacă vrea machiaj liber și cu eyeliner. Nu aleg eu; decide Andreea.
2. **Studio:** fișa nu spune că la TIP: STUDIO `agent-poza` nu se folosește (`REGULI-COMUNE.md` §6, r.41: «`agent-poza` nu se folosește»). Lipsă, nu contradicție; propus: o propoziție în Colaborare («La TIP: STUDIO nu ești folosit: poza o fac `creative-director` și `visual-designer`»).
3. **Poza lipsă a unui produs real** (`preferinte.md` r.871, 916; `reguli_imagini.md` §5b): fișa (r.54) spune doar «încarcă și poza produsului». Propus: «dacă poza produsului lipsește: `reguli_imagini.md` §5b», ca în photo prompt r.74.
4. **Registrul de haine:** r.40 și r.86 sunt aliniate în fond (orchestratorul înscrie haina). Propus, ca model `agent-carusel.md` r.57: «o înscrie orchestratorul la livrarea draftului; nu se aplică la seria Studio» (`haine_folosite.md` r.4; `preferinte.md` r.1030).
5. **Textul de pe imagini în română** (`preferinte.md` r.1021): r.33 pune textul primit «EXACT»; limba textului nu e pomenită. Lipsă, fără contradicție (r.18 privește limba promptului).
6. **Ipoteză:** r.20 «minim de elemente în fundal» față de Beauty Stories («fotografie cinematică, atmosferă», `abordare-noua/03` r.6). Aceeași formulare e în `instagram_photo_prompt.md` r.77 și a fost lăsată la comparația 25; nu o raportez ca contradicție.

## D. Verificate fără contradicție
- Public (`REGULI-COMUNE.md` §3): fișa nu vorbește despre public; ✓. Platforme: r.57 «Fără Threads; Stories doar dacă itemul din plan sau Andreea le cere» = `REGULI-COMUNE.md` §2 ✓.
- Fața ei: r.19 și r.54 (trăsături fidele, fața poate apărea sau nu, blocul de fidelitate din `identitate_vizuala.md`) = `abordare-noua/04` r.12–13 ✓.
- Paleta flexibilă, nu roz obligatoriu (r.20, r.40): = `abordare-noua/03` r.19, `preferinte.md` r.817 ✓. Haine: «articol și culoare» (r.40) ✓.
- Rolul agentului (poza singură; la postări și caruseluri prompturile le scriu `agent-postare` și `agent-carusel`): = `preferinte.md` r.856 ✓. Planul pe pauză (r.29): ✓.
- Hashtag-uri (r.35): fără număr, trimitere la `tone_of_voice.md` ✓. «Ten gras»: nu apare ✓. «Ten mixt»: nu apare, nu contrazice. E7/N2/A8, «răspuns într-un cuvânt», Valori/Culise/Ziua 3/Obiecții/Funcția de încredere/pilon/Îndoiala: nu apar ✓. Agenți retrași (`editor`, `paznic-reguli`): nu apar ✓.
- Poza reală ca rezervă / Canva / «ilustrație AI» (r.55): = `reguli_imagini.md` §4, §6 ✓.
- Nerepetarea pe idei (r.36) = `CLAUDE.md`, «Reguli de continut» ✓.

## Grupe de constatări
- **Confirmate direct în sursă:** A.1–A.10 (citate și rânduri verificate în ambele părți).
- **Neconfirmate:** sensul etichetei «A6» (r.44; `preferinte.md` r.1–699 necitit).
- **Ipoteze:** C.6; că «grafic» are un sens precis pentru ea (C.1).
- **Decizii care îi aparțin Andreei:** C.1 (eyeliner). Punctele A.4 și A.9 urmează modelul deja aprobat de ea la fișierele 25, 30 și 31.

## Reguli verificate
✗ (k) formula «câștigă fișierul-sursă» (A.1) · ✗ (l) lista fără `01`–`06` (A.2) · ✗ (d) Fișa de surse fără RUBRICA (A.3) · ✗ (c) stil pe tip, nu pe rubrică (A.4) · ✗ (b) «Andreea nu face poze»/«mereu prompt» (A.5) · ✗ `produse_incercate.md` la EDUCAȚIONAL (A.6) · ✗ (f) dezvoltare fără domeniu (A.7) · ✗ Dovada (A.8) · ✗ întrebare în descriere (A.9) · ✗ (m) plan/item/frontmatter (A.10) · ✓ (e) E7/N2/A8 absente; «A6» la B · ✓ (g) fără «ten gras» · ✓ (h) registrul de haine (completare la C.4) · ✓ (i) reguli șterse la 17.11 · ✓ (n) fața ei, produse reale la orice tip · ? (a) eyeliner: decizia ei (C.1) · nu se aplică (o): Studio (fișa nu menționează, C.2); text pe imagini în română (poza singură nu are text propriu).

Scris doar în `content_agent/audit/`; nicio regulă modificată; `outputs/` neatins.
