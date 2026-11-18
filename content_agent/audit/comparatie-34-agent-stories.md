# Comparația 34: `.claude/agents/agent-stories.md` față de abordarea nouă

Cerere: `delegari/cereri/2026-11-18-1700-auditor-reguli-comparatie-34-agent-stories.md`. Criteriu (Andreea): se raportează doar ce e în CONTRADICȚIE cu abordarea nouă. Nu am modificat nicio regulă și n-am atins `outputs/`. Model de formulări: `agent-reels.md` (aliniat 18.11), `comparatie-28-stories.md`, `preferinte.md` r.1123–1153.

**Verdict: CONFLICTE** (6 puncte, toate minore; niciun BLOCANT: în toate câștigă abordarea nouă sau o decizie datată a ei, fără conflict între două reguli la fel de noi). Verificare completă pentru fișierul 34 față de referință; limitările sunt la «Evidența citirii».

Aliniat deja: Stories doar în plan (propuse de director) sau la cererea ei, dintr-un conținut deja generat (r.11–13, 29–30, 44, 77); «Beauty Stories» nu apare ca cerere de Stories; fără hashtag-uri (Stories); fără E7/N2/A4, fără Valori/Culise/Ziua 3/Obiecții/Diagnostic/Funcția de încredere/pilon, fără «categoria/unghiul» (grep); fără adnotări despre agenți retrași; rubrica în log = a sursei (r.92); «Andreea nu face poze» nu apare; fața ei: blocul de fidelitate cu poza de referință (r.48); fără text în imagine, textul și sticker-ul în Instagram (r.37; `unelte.md` r.19).

## Contradicții (referința câștigă; fișierul se corectează)

**1. «Câștigă fișierul-sursă» fără excepție (punctul g)**
- Fișier: r.7: «La diferență câștigă fișierul-sursă.»
- Câștigă: `abordare-noua/00` r.5 (abordarea nouă câștigă peste orice fișier mai vechi, fără întrebare); `preferinte.md` r.826 (14.11) și r.1050 (17.11: «câștigă abordarea nouă»); formularea aplicată la `agent-reels.md` r.7, `agent-carusel`, `agent-postare`, `agent-poza` (r.1144, 1147, 1150, 1153).
- Corectură (r.7): «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă.»

**2. Lista de citit fără `abordare-noua/01`–`06` (punctul g)**
- Fișier: r.7: «`abordare-noua/00-CITESTE-ma.md` …» (doar `00`); r.58–72, lista «Obligatoriu, integral»: nu conține `abordare-noua/01`–`06`.
- Câștigă: `abordare-noua/00` r.3 («Se citesc înainte de orice conținut sau plan … toți agenții»); `REGULI-COMUNE.md` r.3 și §4 (rd. 24: «`00` … (și `01`–`06` înainte de orice conținut sau plan)»); `preferinte.md` r.1057, r.1066 (aliniat la 17.11), r.1153 (agent-reels).
- Corectură (r.7): după «`abordare-noua/00-CITESTE-ma.md`» se adaugă «(și `01`–`06` înainte de orice conținut sau plan)»; (r.59, în lista «Obligatoriu, integral»): se adaugă `content_agent/context/abordare-noua/01-strategie-de-crestere.md` … `06-brief-seria-studio.md` și `content_agent/context/haine_folosite.md` (punctul 6 de mai jos), cum la `agent-reels.md` r.55.

**3. Fișa de surse fără RUBRICA (punctul b)**
- Fișier: r.18: «scrii la începutul fișierului „Fișa de surse” (TIP / SURSE FOLOSITE cu rol / SURSE EXCLUSE).»
- Câștigă: `abordare-noua/00` r.7 și r.9 (rubrica = serie editorială cu nume exacte, axă separată de tip și format); `preferinte.md` r.949 (rubrica o propune executantul în Fișa de surse), r.1138 (Stories: rubrica = a conținutului sursă); `prompts/instagram_stories_prompt.md` r.5 (aliniat); locul unic `content_agent/CLAUDE.md`, «Selecția informațiilor după tipul de conținut» (TIP / SURSE FOLOSITE / SURSE EXCLUSE / RUBRICA).
- Corectură (r.18): «… (TIP / SURSE FOLOSITE cu rol / SURSE EXCLUSE / RUBRICA: aceeași ca a conținutului sursă)». La Stories rubrica nu se alege din nou: o moștenește de la sursă (cum spune deja r.92 și promptul).

**4. «O singură acțiune» necondiționată (punctul c) — minoră**
- Fișier: r.43 (regula 15): «Structura din curs: hook → valoare → re-hook → payoff → o singură acțiune».
- Câștigă: `preferinte.md` r.719, r.844 (14.11: locul întrebării îl alege directorul, poate fi «nicăieri»), r.1012, r.1093; `preferinte.md` r.1138 (corectura aplicată în `instagram_stories_prompt.md` r.10) și aceeași corectură la `agent-reels.md` r.34, `agent-carusel`, `agent-postare` (r.1123, 1147, 1153); `abordare-noua/01` r.56 (Story-uri interactive, CTA-uri care invită la opinii) — sticker-ul interactiv rămâne permis.
- Corectură (r.43): «… → payoff → încheiere firească (un pas de urmat, sticker-ul din frame 1, doar dacă brief-ul îl pune)», ca în `instagram_stories_prompt.md` r.10.
- Notă: r.42 («CTA = un pas simplu», «o alegere») și regula 5 (r.33, sticker în frame 1) nu contrazic direct, sunt în spiritul `abordare-noua/01` §8–9; vezi «Decizii».

**5. Lumina/fundalul fără rubrică (punctul d) — minoră**
- Fișier: r.37 (regula 9): «lumină naturală (temperatura după idee) … un element vizual real (piele de aproape, produs pe blat, textură, mână care aplică; … nu fundal gol)».
- Câștigă: `abordare-noua/03` r.5–12 (direcție vizuală pe rubrici: cinematic la Beauty Stories, fundal curat și produs clar la The Honest Verdict, contrast la Beauty Face-Off, text puțin la The Beauty Club); `preferinte.md` r.817 (paleta flexibilă, după idee), r.1020 (17.11: lumina, atmosfera și culoarea după rubrică și paletă, implicit lumină naturală), r.1138 (aplicat în `instagram_stories_prompt.md` r.64–66), r.1123/1126/1129.
- Corectură (r.37): «… lumina după rubrica conținutului sursă și brief (`abordare-noua/03`), implicit naturală (temperatura după idee) …». «Nu fundal gol» poate rămâne ca regulă de spațiu pentru text/sticker; la rubricile cu fundal curat elementul real = produsul clar (formularea exactă o alege ea; vezi `comparatie-28-stories.md` pct. 3).

**6. Imaginile: produse reale doar la EDUCAȚIONAL; poza lipsă, haine, excepția pozelor reale absente (punctul e)**
- Fișier: r.48 (regula 20): «La EDUCAȚIONAL imaginile arată produse reale (Andreea, 12.11/14.11); când apare fața ei, poza de referință + blocul de fidelitate … Promptul se scrie din poza încărcată; nu propui poza reală ca rezervă.»
- Câștigă: `preferinte.md` r.727, r.1021 (§5b rescris: «Produse reale pe imagini, la orice tip»; poza lipsă o dată, scurt, prin orchestrator, sau itemul se mută; produs în afara listei: alt produs, fără întrebare), r.871/916 (poza lipsă), r.802/949 (swatch-uri, scene cu fața ei generate din pozele reale; pozele noi făcute de ea intră când directorul le pune în plan și ea aprobă), r.1030 (registrul de haine: articol ȘI culoare, la livrarea draftului, de orchestrator, nu la Studio), `abordare-noua/04` r.12–13 (fața: trăsături fidele, scenele variază, unele postări doar despre produs); aplicat la `agent-reels.md` r.43.
- Corectură (r.48): «Imagini: înainte de orice prompt de imagine citești `reguli_imagini.md`. Fiecare fundal nou = prompt pentru ChatGPT, scris din poza încărcată; excepții: poza reală fără produs și pozele noi făcute de ea, puse în plan și aprobate (`reguli_imagini.md` §1); nu propui poza reală ca rezervă. Produsele reale pe imagini, la orice tip (`reguli_imagini.md` §5b); fața ei poate sau nu să apară; când apare: poza de referință + blocul de fidelitate (`identitate_vizuala.md`). Dacă poza produsului lipsește: `reguli_imagini.md` §5b (marchezi în raport; orchestratorul o cere o dată). Haina (articol ȘI culoare) nu se repetă din `haine_folosite.md`, când fața ei apare; o înscrie orchestratorul la livrarea draftului; nu se aplică la Studio.»

**7. Planul pe pauză: «item din planul aprobat» (punctul h) — minoră**
- Fișier: r.13 (regula 3 din §1): «Lucrezi DOAR pentru un item Stories din planul aprobat sau la cererea explicită a Andreei (14.11.2026).»; r.77: «Primești: itemul Stories din plan sau cererea explicită».
- Câștigă: `preferinte.md` r.744 și `content_agent/CLAUDE.md` («Calendar/plan: PAUZA ACTIVĂ», 14.11), r.1036 (în `plan_continut.md` e doar ghidul de pauză; nu există plan activ), r.1138 (marcarea doar dacă există plan activ); aplicat la `agent-reels.md` r.14, r.20, r.38.
- Corectură (r.13): «… din planul ACTIV și aprobat sau la cererea explicită a Andreei; cât timp planul e pe pauză (`CLAUDE.md`, «Calendar/plan»), doar la cererea ei». (r.77 aliniat la fel.)

## Ce lipsește sau n-are acoperire în cuvintele ei (propus pentru decizie; nu contradicții)
- Cuvântul «Beauty Stories» (rubrica 01, `abordare-noua/00` r.9 și `02` r.7) nu e menționat în fișă; fișa nu greșește (nu-l confundă), dar nici nu avertizează că el nu e o cerere de Stories (loc unic: `content_agent/CLAUDE.md`, «Rutare»). Propus: nimic, rămâne la locul unic.
- r.18 (Pasul 0) listează doar EXPERIENȚĂ / EDUCAȚIONAL / MIXT; nu spune ce se întâmplă când sursa e un carusel STUDIO (Stories pentru Studio: neacoperit în `studio_campanie.md` r.41 din RC §6, unde `agent-poza` nu se folosește, fără mențiune pentru `agent-stories`). Decide ea dacă se fac Stories pentru Studio.
- r.43 «Structura din curs», r.42 «Story picant» (curs 30.09): vin din `knowledge/curs/`, lăsat neatins de ea (`preferinte.md` r.1045); fără conflict.
- r.33 (regula 5): numărul 2–3 frame-uri și sticker interactiv obligatoriu în frame 1: ea a scos numărul fix doar la slide-urile caruselului (`preferinte.md` r.718, r.720); neacoperit, nu contradicție.
- r.83: «Sursele nu definesc un nume sau un fișier separat pentru raportul de autoverificare…» nu are nicio legătură cu abordarea nouă (identic în `agent-reels.md` r.78); propus pentru decizie la finalul comparațiilor, nu acum.

## Puncte verificate fără contradicție
- (a) Stories doar în plan/la cerere, din conținut existent: r.11–13, 29–30, 44, 77, 91. (f) «Mereu prompt»: nu apare; «Andreea nu face poze»: nu apare; text pe imagini: fundalul fără text, textul în Instagram (r.37). (i) Agenți retrași: nu apar. (j) E7/N2/A4, «categoria/unghiul», reguli șterse la 17.11: nu apar (grep). (k) Hashtag-uri: niciunul (Stories de regulă fără). Rubrica în log = a sursei: r.92. Nerepetarea pe tipul de sticker, nu pe categorie: r.22–23, 39. Excepția la «Terminologia produselor» (r.54) trimite la `REGULI-COMUNE.md` §5: aliniat.

## Evidența citirii
**Integral:** `.claude/agents/agent-stories.md` (r.1–103); `GRESELI-CARE-NU-SE-REPETA.md` (r.1–30); `abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`; `REGULI-COMUNE.md` (r.1–45); cererea (r.1–15); `context/preferinte.md` r.700–1153 (de la intrarea din 13.11 la r.701, prin prima intrare din 14.11 de la r.708, până la sfârșitul fișierului; fără goluri); `audit/comparatie-28-stories.md` (r.1–59); `.claude/agents/agent-reels.md` (r.1–99, model); `content_agent/CLAUDE.md` (din contextul sesiunii, integral).
**Parțial:** `prompts/instagram_stories_prompt.md`: doar rândurile găsite prin grep (r.4, 5, 10, 22, 47, 53, 58, 66–67, 74, 110); `unelte.md`: doar rândurile 19 și 25 (grep «Stories»/«Story»).
**Necitite:** `reguli_imagini.md`, `identitate_vizuala.md`, `tone_of_voice.md`, `verificare.md`, `haine_folosite.md`, profilul strategic, `orchestrator.md`, restul fișelor din `.claude/agents/`, restul `prompts/`, `knowledge/`: cererea limitează domeniul la fișierul 34 față de abordarea nouă. NEVERIFICAT: textul exact al `reguli_imagini.md` §5b, `identitate_vizuala.md` și `haine_folosite.md` (citate din `preferinte.md` și din fișa `agent-reels.md`, nu din citire directă). Nu am citit `preferinte.md` r.1–699 (decizii mai vechi de 14.11, nu pot suprascrie abordarea nouă).

## Grupe de constatări
- **Confirmate direct în sursă:** 1, 2, 3, 4, 5, 6, 7 (citate verificate în fișă și în referință; textul de pe `agent-reels.md` și `instagram_stories_prompt.md` verificat direct).
- **Neconfirmate:** conținutul exact al `reguli_imagini.md` §5b, `identitate_vizuala.md`, `haine_folosite.md` (necitite direct); că `orchestrator.md` înscrie haina la livrarea draftului pentru Stories (nu am citit).
- **Ipoteze:** 4 și 5 (că «o singură acțiune» și «lumina naturală» sunt rămășițe ale formulărilor generale, nu cerințe specifice Stories); 7 (că r.13 «planul aprobat» nu include un plan activ viitor; se citește ca plan activ).
- **Decizii care îi aparțin Andreei:** dacă sticker-ul interactiv din frame 1 rămâne mereu obligatoriu (r.33, și în promptul r.47) sau doar când brief-ul îl pune; numărul de frame-uri (2–3); dacă se fac Stories pentru conținut STUDIO; cât din «nu fundal gol» se păstrează la rubricile cu fundal curat; ce se face cu r.83 (meta-linia despre autoverificare).

## Reguli verificate
✓ Stories doar în plan sau la cererea ei, din conținut existent · ✓ «Beauty Stories» nu e confundat cu Stories · ✓ fără «Andreea nu face poze» / «mereu prompt» · ✓ fără hashtag-uri · ✓ fără E7/N2/A4 · ✓ fără reguli șterse la 17.11 · ✓ rubrica în log = a sursei · ✓ fără «categoria/unghiul» · ✓ fără agenți retrași · ✓ fundal 9:16 fără text în imagine · ✗ «câștigă fișierul-sursă» fără excepție, r.7 (pct. 1) · ✗ lista de citit fără `abordare-noua/01`–`06`, r.7 și r.59–72 (pct. 2) · ✗ Fișa de surse fără RUBRICA, r.18 (pct. 3) · ✗ «o singură acțiune», r.43 (pct. 4, minoră) · ✗ lumina fără rubrică, r.37 (pct. 5, minoră) · ✗ produse reale doar la EDUCAȚIONAL; poza lipsă, haine, excepția pozelor reale, r.48 (pct. 6) · ✗ «planul aprobat» cu planul pe pauză, r.13 și r.77 (pct. 7, minoră) · nu se aplică: «Rolul agentului», Studio, «Dau note», hashtag-uri.

Scris doar în `content_agent/audit/`; nicio regulă modificată; `outputs/` neatins.
