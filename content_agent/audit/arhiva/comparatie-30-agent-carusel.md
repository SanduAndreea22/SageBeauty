# Comparația 30: `.claude/agents/agent-carusel.md` față de abordarea nouă

Cerere: `delegari/cereri/2026-11-18-1300-auditor-reguli-comparatie-30-agent-carusel.md`. Criteriu (Andreea): se raportează doar ce e în CONTRADICȚIE cu abordarea nouă. Nu am modificat nicio regulă și n-am atins `outputs/`. Rânduri = rândurile fișei `agent-carusel.md` (117 rânduri), dacă nu e alt fișier numit.

**Verdict: CONFLICTE** (8 puncte; niciun BLOCANT: în toate câștigă abordarea nouă sau o decizie datată a ei, aplicată deja în `instagram_carousel_prompt.md` pe 17.11 și aprobată de ea; fără conflict între două reguli la fel de noi). Punctele 9–11 sunt minore sau de decis de Andreea.

## Contradicții (referința câștigă; fișa se corectează)

**1. «Caruselul se potrivește mai ales categoriilor libere» (punctul i)**
- Fișă r.37: «9. Caruselul se potrivește mai ales categoriilor libere: sfat practic, mit demontat, întrebare frecventă.»
- Câștigă: `abordare-noua/00` r.7 («oricare rubrică poate folosi oricare format și oricare tip»); `preferinte.md` r.1123 (17.11: același text șters din `instagram_carousel_prompt.md`, r.39–40).
- Corectură: șters r.37 (regula 9 întreagă); regulile următoare se renumerotează. Trimiterile «regulile 12 și 21» din r.111 rămân valabile doar după verificarea numerotării.

**2. «Rolul agentului» fără domeniu (punctul b)**
- Fișă r.40: «10. Limba: … Din fiecare notă: sens → opinie naturală → verifici că păstrează exact experiența ei.»
- Câștigă: `preferinte.md` r.1039 (17.11: domeniul = EXPERIENȚĂ/MIXT/postări personale, nu EDUCAȚIONAL; Studio: `REGULI-COMUNE.md` §6); `GRESELI` r.12 (regula 6); `REGULI-COMUNE.md` r.12 (formularea de experiențe doar la EXPERIENȚĂ/MIXT/postări personale).
- Corectură (r.40, la sfârșit): «(La EXPERIENȚĂ/MIXT și postări personale, unde notele ei sunt sursa. La EDUCAȚIONAL nu sunt note de dezvoltat; procesul „sens → frază” rămâne. Studio: `REGULI-COMUNE.md` §6.)»

**3. Încheierea «o singură acțiune» necondiționată (punctul j)**
- Fișă r.47: «17. O singură acțiune în încheiere (cea din „Rolul postării” din brief). Salvarea apare doar dacă e acțiunea principală din brief.» (r.51 spune corect «cum cere brief-ul».)
- Câștigă: `preferinte.md` r.994 (15.11: «ultimul slide încheie firesc, acțiunea doar dacă o pune brief-ul»); `preferinte.md` r.1123 (17.11, aplicat în prompt r.68).
- Corectură (r.47): «17. Încheierea e firească (concluzie, verdict sau întrebare, după brief). Un pas de urmat apare doar dacă brieful îl pune, iar atunci e o singură acțiune; salvarea doar dacă e acțiunea din brief.»

**4. Fișa de surse fără RUBRICA și fără STUDIO; rolul la Studio nescris (punctul c)**
- Fișă r.17: «Pasul 0: identifici tipul (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și scrii „Fișa de surse” (tip / surse folosite cu rol / surse excluse).» Nimic despre Studio (grep: «Studio», «RUBRICA», «rubric» lipsesc din fișă).
- Câștigă: `abordare-noua/00` r.7 și r.9 (rubrica = serie editorială, 5 nume exacte, axă separată); `preferinte.md` r.949 (rubrica fără brief: propusă de executant în Fișa de surse) și r.892 (tipuri: EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO); `REGULI-COMUNE.md` §6 r.39, r.41 («`agent-carusel` = DOAR textele, fără prompturi de imagine»; `visual-designer` scrie prompturile și alt textul; Fișa la Studio are RUBRICA propusă de `creative-director`); `CLAUDE.md` «Hook-ul» (la Studio coperta o alege `creative-director`).
- Corectură (r.17): «…tipul (EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO) și scrii „Fișa de surse” (tip / surse folosite cu rol / surse excluse / RUBRICA: din brief; fără brief, propusă de tine, una din cele 5 din `abordare-noua/02`).»
- Regulă nouă propusă la «Surse și tip» (după r.28): «La TIP: STUDIO scrii DOAR textele; prompturile de imagine și alt textul le scrie `visual-designer`, coperta o alege `creative-director` dintre variantele tale; rubrica o propune `creative-director`. Regulile 5, 24, 25, 29 și 31 (prompturi, alt text) și lista frazelor la persoana I cu sursa nu se aplică la Studio (`REGULI-COMUNE.md` §6; `prompts/studio_campanie.md`).» Rolul de la r.10 («promptul imaginii pentru fiecare slide… textul alternativ») și r.19 («coperta poartă hook-ul ales de director») rămân corecte pentru tipurile obișnuite.

**5. Lista de citit fără `abordare-noua/01`–`06` (punctul l)**
- Fișă r.7 și r.78–91: se citește doar `abordare-noua/00-CITESTE-ma.md`; lista «Obligatoriu, integral» nu conține `01`–`06`.
- Câștigă: `abordare-noua/00` r.3 («Se citesc înainte de orice conținut sau plan (directorul și toți agenții)»); `REGULI-COMUNE.md` r.3 și §4; `content_agent/CLAUDE.md` r.7 («înainte de orice conținut sau plan, directorul și executanții citesc și `01`–`06`»); `preferinte.md` r.1066.
- Corectură: în lista «Obligatoriu, integral» (după r.79) se adaugă: «`content_agent/context/abordare-noua/01-strategie-de-crestere.md` … `06-brief-seria-studio.md`»; în r.7: «…`abordare-noua/00-CITESTE-ma.md` (și `01`–`06`)…».

**6. Lumina «naturală» obligatorie în fiecare prompt (punctul j)**
- Fișă r.58: «24. Fiecare prompt repetă elementele fixe: 4:5, lumină naturală, paleta din `identitate_vizuala.md`, realism…»
- Câștigă: `abordare-noua/03` r.5–12 (direcție vizuală pe rubrică: Beauty Stories «fotografie cinematică, atmosferă», Honest Verdict «fundal curat, produs clar, verdict vizibil» etc.); `preferinte.md` r.1021 (17.11: lumina «după rubrică și paletă», implicit lumină naturală de fereastră) și r.1123 (aplicat în prompt r.88–89); `preferinte.md` r.823 (direcțiile de rubrică se transmit prin brief).
- Corectură (r.58): «…4:5, lumina după rubrică și brief (`abordare-noua/03`), implicit lumină naturală, paleta din `identitate_vizuala.md` (flexibilă), realism…»

**7. Slide «înainte/după» și «greșit vs corect» fără limita din 14.11 (punctul din 24, pct. 7)**
- Fișă r.50: «„Înainte/după” sau „greșit vs corect” doar unde se potrivește ideii.»
- Câștigă: `preferinte.md` r.802 (14.11: imaginile generate din poze reale «nu se prezintă ca dovadă/rezultat real»); `preferinte.md` r.1123 (17.11: în prompt, «ilustrație de stil, nu dovadă»); `preferinte.md` r.1024 (`identitate_vizuala.md`).
- Corectură (r.50, la sfârșit): «Imaginea e ilustrație de stil, nu dovadă sau rezultat real (`reguli_imagini.md` §1; `identitate_vizuala.md`).»

**8. «Fiecare slide are prompt» fără excepția pozelor reale făcute de ea și fără textul în română (punctul a)**
- Fișă r.21 («promptul imaginii pentru fiecare slide… în română, pentru ChatGPT»), r.56 («Promptul se scrie din poza încărcată») și r.63 («un prompt, o imagine»). Formula «Andreea nu face poze»/«mereu prompt» nu apare ca atare (grep), dar excepția lipsește.
- Câștigă: `preferinte.md` r.949 și r.879 (15.11: pozele reale făcute de ea, de ex. swatch-uri, se postează când directorul le pune în plan și ea aprobă); `GRESELI` r.5; `preferinte.md` r.1021 (17.11: textul de pe imagini în română); aplicat în `instagram_carousel_prompt.md` r.82–83 (`preferinte.md` r.1123).
- Corectură (r.56, după prima propoziție): «Excepție: pozele reale făcute de ea (ex. swatch-uri), puse în plan de director și aprobate de ea (`reguli_imagini.md` §1); la acelea nu scrii prompt. Textul de pe imagini este în română.» «Nu propui poza reală ca rezervă» rămâne.

## Minore / de decis de Andreea (nu contradicții clare)

**9. Hook-ul «o propoziție scurtă»** (r.45). `preferinte.md` r.1012 (17.11, varianta B): «una, cel mult două propoziții scurte» (`tone_of_voice.md`). Corectură propusă: «o propoziție scurtă (cel mult două)». Fișa e mai strictă, deci nu rupe regula, dar nu mai e identică cu locul unic.

**10. Registrul de haine lipsește** (punctul f). Nu e contradicție, ci o aplicare decisă și neîncheiată: `preferinte.md` r.1030 (17.11: «o linie de trimitere la registru în `agent-carusel.md`, `agent-postare.md`, `agent-reels.md`»); `agent-postare.md` r.81 îl are în lista «La nevoie». Text propus (regula 23, la sfârșit): «Haina (articol ȘI culoare) din imaginile cu fața ei nu se repetă: `context/haine_folosite.md`; o înscrie orchestratorul la livrarea draftului; nu se aplică la seria Studio.» și `haine_folosite.md` în lista «La nevoie» (r.92).

**11. «La diferență câștigă fișierul-sursă»** (r.7). Față de `abordare-noua/00` r.5 și `CLAUDE.md` «Prioritate la conflict» (abordarea nouă și deciziile din 14.11+ câștigă peste orice fișier mai vechi): formularea e standard în toate fișele (și în a mea), deci o decizie pentru toate odată. Corectură propusă: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă.»

## Ce n-are acoperire în cuvintele ei (propus pentru ștergere sau decis de ea)
- r.105: «din 13.11.2026 înlocuiește `editor` și `paznic-reguli`» (adnotare istorică despre agenți retrași). Aceleași adnotări au fost șterse din alte fișiere (`preferinte.md` r.856, r.976, r.1141). Propus pentru ștergere.
- r.31: «prima frază din caption conține cuvintele pe care le-ar căuta publicul, **doar din faptele ei**»: la EDUCAȚIONAL notele ei nu intră (`GRESELI` r.23, regula 17). Neconfirmat dacă «faptele ei» înseamnă și faptele aprobate pentru tip; formulare posibilă: «doar din faptele permise tipului (Fișa de surse)». Decide ea.
- Frontmatter, `description`: «pentru un item din plan, pornind de la brief». Planul e pe pauză (`preferinte.md` r.745); regula 7 din fișă acoperă pauza. Propus: «…pornind de la brief sau de la ideea ei». Minor.

## Puncte verificate fără contradicție
- (d) Hashtag-uri: r.30 «max 5» ca în `tone_of_voice.md` (17.11); «3–5» și «2–3» nu apar. (Regula de alegere liberă nu e repetată în fișă: nu e contradicție.)
- (e) Trimiteri vechi: «E7», «N2», «A4», «răspuns într-un cuvânt», «o singură întrebare», «fără reluare» nu apar (grep). Trimiterea la «Intrebarea finala si fraza de trimitere» (r.53) e corectă; secțiunile din `verificare.md` citate (§0–§5d, «Audit de copywriting pentru carusele») există (grep titluri).
- (g) «ten gras»: nu apare în fișă.
- (h) Reguli șterse la 17.11 (Valori, Culise, Ziua 3, Obiecții, Funcția de încredere, pilon, Dovadă, Diagnostic, Rezultatul, Îndoiala): niciuna nu apare (grep).
- (i) «Unghiul» generic la r.26 («alt unghi») e uz firesc; «categoria/unghiul» nu apare.
- Numărul de slide-uri (r.50: «fără minim sau maxim»), întrebarea (locul la director, r.52–53, 66), produsele reale la orice tip (r.60, aliniat cu `reguli_imagini.md` §5b și poza lipsă), fața ei (r.58, r.61: fără impunere), planul pe pauză (r.35), Stories în plan (r.66), Threads/Canva (r.59, r.66, `REGULI-COMUNE.md` §2), fără «Urmează…» (r.52, GRESELI 10).
- (k) Planul pe pauză, retro: fișa nu conține retro; adnotarea despre agenți retrași: vezi «Ce n-are acoperire».

## Evidența citirii
**Integral:** `.claude/agents/agent-carusel.md` (r.1–117); `GRESELI-CARE-NU-SE-REPETA.md` (r.1–30); `abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`; `REGULI-COMUNE.md` (r.1–45); `context/preferinte.md` r.700–1141 (de la intrarea din 13.11 până la sfârșit; toate intrările din 14.11–18.11 de la prima, r.708, fără goluri; r.1142 gol); `audit/comparatie-24-carusel.md` (model de formulări); cererea din `delegari/cereri/`; `content_agent/CLAUDE.md` (din contextul sesiunii, nu recitit de pe disc).
**Parțial:** `prompts/instagram_carousel_prompt.md` doar prin grep (r.5, 60, 67, 81, 138; modelul de formulări vine din raportul 24 și din `preferinte.md` r.1123); `verificare.md` doar grep pe titluri (r.13–216); `.claude/agents/` doar grep «haine_folosite» (`agent-postare.md` r.81, `agent-poza.md` r.40, r.77, r.82, r.86).
**Necitite:** `preferinte.md` r.1–699 (mai vechi de 14.11); `audit/lista-comparatie-abordare-noua.md`, `orchestrator.md`, `unelte.md`, `tone_of_voice.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `limba_romana_beauty.md`, `studio_campanie.md`, profilul strategic, `comparatie-25…29`: cererea limitează domeniul la fișa nr. 30 față de abordarea nouă; formulările din `tone_of_voice.md` și `reguli_imagini.md` le-am luat din `preferinte.md` și raportul 24, deci **NEVERIFICAT** direct în ele: textul exact al hook-ului (pct. 9) și al lui `reguli_imagini.md` §1 (pct. 7–8). Verificare completă a fișei nr. 30 față de referință: da; verificare completă a întregului sistem de reguli: nu.

## Grupe de constatări
- **Confirmate direct în sursă:** 1, 2, 3, 4, 5, 6, 7 (citate și rânduri verificate în ambele părți); 8 pentru absența excepției în fișă (citat), iar textul regulii ei din `preferinte.md` r.949.
- **Neconfirmate:** că `reguli_imagini.md` §1 și `tone_of_voice.md` au exact formularea citată în `preferinte.md` (citite doar prin intrările de jurnal).
- **Ipoteze:** 9 (fișa stricter = nu conflict), 11 (formularea se aplică la sursă mai veche decât 14.11).
- **Decizii care îi aparțin Andreei:** 11 (formula standard din toate fișele), `r.31 «faptele ei»`, hook-ul «o propoziție», ștergerea adnotării de la r.105, `description`.

## Reguli verificate
✗ r.37 (pct. 1) · ✗ r.40 (pct. 2) · ✗ r.47 (pct. 3) · ✗ r.17 + lipsă Studio (pct. 4) · ✗ r.7/r.78–91 (pct. 5) · ✗ r.58 (pct. 6) · ✗ r.50 (pct. 7) · ✗ r.56/r.21 (pct. 8) · ✓ hashtag-uri max 5 · ✓ număr slide-uri fără minim/maxim · ✓ locul întrebării la director · ✓ produse reale la orice tip · ✓ fața ei fără obligativitate · ✓ fără «Urmează…» · ✓ pauza planului · ✓ fără reguli șterse la 17.11 · ✓ fără «ten gras» · ✓ fără E7/N2/A4 · ✓ Stories doar în plan · ✓ Terminologia (r.74, trimitere la RC §5) · nu se aplică: retro, Sprint comunitate.

Scris doar în `content_agent/audit/`; nicio regulă modificată; `outputs/` neatins.
