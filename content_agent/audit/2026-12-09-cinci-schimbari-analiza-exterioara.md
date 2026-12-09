# Audit de reguli (protocol, pasul 1): 5 schimbări cerute de Andreea după o analiză din exterior — 09.12.2026

Cerere: `delegari/cereri/2026-12-09-auditor-reguli-5-schimbari-analiza-exterioara.md` (cuvintele ei, nemodificate). Agent: `auditor-reguli`. Nu am modificat nicio regulă și n-am atins `outputs/`. Scriu doar acest raport.

## VERDICT: CONFLICTE — verificare INCOMPLETĂ (NEVERIFICAT: vezi «Evidența», pct. C)

Rezumat în 8 rânduri:
1. Niciuna dintre cele 5 schimbări nu se poate aplica așa cum e scrisă fără decizii ale Andreei; pentru fiecare dau mai jos textul exact propus (cu locurile unde o decizie lipsește marcate `[DE DECIS: …]`).
2. Schimbarea 1 (doar 4 surse de adevăr) lovește direct în regula ei din 14.11 (abordarea nouă și deciziile din 14.11+ câștigă) și rupe ~15 rânduri «loc unic». Partea cu arhiva se poate face fără conflict (cu o întrebare: ce înseamnă «vechi»).
3. Schimbarea 2: `09` se declară singur «nu e încă direcția în vigoare» și conține reguli care se bat cu reguli aprobate de ea (diacritice, doar beauty vs postări personale, fără PR vs obiectiv PR, întrebare în fiecare postare). Cererea ei spune «Instagram … 766 urmăritori»; `09` spune TikTok, ~920; în repo nu există nicăieri 766. Nu am sursă pentru «766».
4. Schimbarea 3: «0 comentarii / 0 salvări 3 postări la rând» nu se poate formula fără 6 decizii; se bate cu «un punct de date nu e tipar» (director, 06.10, prag confirmat de ea) și cu `09` («compară pe cel puțin o săptămână»); aplicată literal, ar opri imediat «poza singură» (0 salvări la 4 postări, `content_strategy.md` rd. 57).
5. Schimbarea 4: «Canva» e interzis de decizia ei din 19.11 (`preferinte.md`) și permis doar ca test 07.12 (`reguli_imagini.md` §6); «maxim 2 rânduri pe slide» se bate cu GRESELI 7 și `identitate_vizuala.md` pct. 4; «editor-carusel ultima verificare» se bate cu «`auditor-copywriting` = ULTIMUL control înainte de Andreea» (CLAUDE.md rd. 143, 145; GRESELI rd. 17–18).
6. Schimbarea 5: «caption-ul nu repetă slide-urile» există deja (GRESELI 22; `tone_of_voice.md` rd. 41): dublură, nu text nou. «Scurtează» se bate cu GRESELI 7 («fără limită de cuvinte»).
7. Aceste conflicte sunt între reguli vechi ale ei și cererea ei din 09.12; conform fișei (3.6), fișierul vechi se actualizează dacă ea aprobă, deci nu sunt BLOCANT. Sunt BLOCANT doar cele între reguli la fel de noi (07.12 vs 09.12), marcate mai jos.
8. Mai multe puncte cer, ca ea să poată aproba text exact, răspunsul la întrebările din secțiunea «Întrebări pentru Andreea».

---

## 1. Schimbarea 1 — «Simplifică sistemul: sursă de adevăr doar REGULI-COMUNE, GRESELI, tone_of_voice, skill editor-carusel; auditurile și delegările vechi în arhivă»

### 1a. Ce spun regulile acum (surse)
- Ce fișiere sunt «sursă» și «loc unic»: tabelul «Loc unic pentru reguli repetate», `CLAUDE.md` rd. 105–137. Doar o parte trimite la cele 4 fișiere ale cererii: «Hashtag-uri max 5, emoji, lungimea caption» → `tone_of_voice.md` (rd. 107); «Ce se inventează / platforme / public / citire integrală» → `REGULI-COMUNE.md`; «NEVERIFICAT» → GRESELI 23–24. Restul trimite în **alte** fișiere: `context/reguli_imagini.md` (rd. 116, «Retusul», «Cine compară imaginile», «Imagini cu produse reale»), `context/content_strategy.md` (ritm rd. 126; postări personale rd. 128; rotația de teme), `prompts/instagram_carousel_prompt.md` (numărul de slide-uri), `prompts/studio_campanie.md`, `verificare.md` (cele 11 puncte, rd. 134), skill-urile `verificator-fapte` și `auditor-copywriting`, `.claude/agents/arbitru.md`, `orchestrator.md` («Limite de rol»), `CLAUDE.md` însuși (Pasul 0, Rutare, tipul 6 «X vs Y»).
- Ordinea de citire: `CLAUDE.md` rd. 7 (GRESELI → `00-CITESTE-ma.md` → REGULI-COMUNE → fișa agentului → profil → restul). `00-CITESTE-ma.md` rd. 3 și 5: «Fișierele 01–05 și 07 … sunt direcția în vigoare»; «Unde un fișier vechi spune altceva decât acest folder … se actualizează». GRESELI rd. 3 (excepția 14.11): «dacă o regulă din oricare fișier spune altceva decât `context/abordare-noua/` sau o decizie a ei din 14.11 încoace … fișierul vechi se actualizează».
- Skill-ul `editor-carusel` e o **copie** a regulilor altor fișiere: «Locul unic al fiecărei reguli e sursa citată, nu acest bloc» (SKILL.md rd. 18); `CLAUDE.md` rd. 136: «skill-ul e copie; la schimbarea unei surse listate, blocul se actualizează».
- Auditurile și delegările: `audit/` = rapoartele `auditor-reguli` (CLAUDE.md rd. 195); `delegari/cereri/` = cererile ei cuvânt cu cuvânt, `jurnal-delegari.md` (rd. 196; `orchestrator.md` rd. 8 și 13: cererea se salvează în `delegari/cereri/`, un rând de jurnal la fiecare delegare). Fișa `auditor-reguli` (rd. 36, 56, 67, 83) scrie în `audit/` și primește cererea din `delegari/cereri/`.

### 1b. Confirmat direct în sursă: auditurile și delegările NU sunt la citit obligatoriu nicăieri
Am căutat în `CLAUDE.md`, `REGULI-COMUNE.md`, `orchestrator.md`, `unelte.md`, `verificare.md`, toate fișele din `.claude/agents/`, skill-uri, prompturi, `context/*.md` și `abordare-noua/00–07`: niciun fișier nu pune `audit/` sau `delegari/` pe o listă de citit. Singurele mențiuni care nu sunt rolul de scriere al auditorului sunt trimiteri informative (`STARE.md` rd. 17, 19, 30; `PLAN-IMBUNATATIRE-PROIECT.md` rd. 3, 5; `beauty-editorial-strategy-v2.0.md` rd. 3, 364; `preferinte.md`, ~zeci de trimiteri la rapoarte). Deci «nu le mai pui la citit obligatoriu» e **deja adevărat**; cererea se reduce la mutarea fizică.

### 1c. Conflicte și probleme
- **1c-1. CONFLICT (nu BLOCANT, fișier vechi de actualizat după aprobare): «doar 4 surse de adevăr» vs regula ei din 14.11.** `00-CITESTE-ma.md` rd. 3–5 și GRESELI rd. 3 spun că `abordare-noua/` (01–05, 07) și deciziile 14.11+ sunt direcția în vigoare și câștigă. Cele 4 fișiere ale cererii nu includ `abordare-noua/`, deci rubricile (`02`), strategia (`01`), analiza de duminică (`05`) ar rămâne fără statut de sursă. Dacă ea vrea să schimbe regula 14.11, ea decide; eu nu aleg.
- **1c-2. Trimiteri rupte dacă «doar 4» devine literal:** tabelul din `CLAUDE.md` rd. 105–137 are ~15 rânduri cu loc unic în afara celor 4 fișiere (listate la 1a); `reguli_imagini.md` se declară «SURSA UNICĂ» (rd. 1, `CLAUDE.md` rd. 57); GRESELI 22–23 trimit la `reguli_imagini.md` §5 și la `tone_of_voice.md`. Nu pot propune text care «păstrează 4 surse» fără să spun ce face cu aceste rânduri: **decizie a ei** (vezi Întrebarea 1.1).
- **1c-3. Inversare de loc unic:** skill-ul `editor-carusel` e copie (rd. 18). Dacă devine «sursă de adevăr», regulile copiate în el (public, hook, caption, GRESELI 7, 10, 22…) ar avea două surse care pot diverge, exact cazul pe care `CLAUDE.md` rd. 105+ îl interzice («Dubluri care pot diverge»). Decizie a ei: sursă de adevăr **pentru ce**? (doar pentru comportamentul editorului sau pentru regulile de carusel în general).
- **1c-4. Deja deschis la ea:** `STARE.md` rd. 21: «simplificarea listelor de citit ale agenților («ca fiecare să citească ce are nevoie»)» (`preferinte.md` 07.12) e un punct deschis; schimbarea 1 îl atinge.
- **1c-5. Mutarea fizică cere aprobarea ei pe lot numit.** `orchestrator.md` rd. 12 (pct. 6): nicio mutare/arhivare fără aprobarea ei explicită, pe fișier sau lot numit. `PLAN-IMBUNATATIRE-PROIECT.md` rd. 12 are deja «B6 (arhivare `audit/`)» cu «aprobare explicită pe fișier». «Vechi» nu e definit (dată-limită? tot ce nu e din ultimele 7 zile?).
- **1c-6. Puncte deschise ale ei în rapoartele care ar fi arhivate:** `STARE.md` rd. 30: «Așteaptă de la ea: deciziile B2–B7 din `audit/2026-12-02-curatenie-reguli-invechite.md`; punctele 5 și 6 din `audit/2026-12-02-pe-lot-dupa-skill-complet.md`» și rd. 17, 19 (`audit/2026-12-07-pas-final-carusele.md` «se refă pe formularea finală»). Dacă se arhivează, ele ar ieși din vedere. Propun: aceste 3–4 rapoarte NU se arhivează până la decizia ei, sau trimiterile din `STARE.md` se actualizează la noua cale.
- **1c-7. Dosarul `delegari/cereri/` nu poate fi mutat integral:** `orchestrator.md` rd. 8 și fișa `auditor-reguli` rd. 67 cer ca cererea curentă (inclusiv aceasta) să stea în `delegari/cereri/`. Se mută doar cererile încheiate. (`cereri/README.md` rd. 1: «Fișierele nu se editează după trimitere»; mutarea nu le editează.)

### 1d. Text exact propus (Varianta A: doar arhiva; fără conflict cu regulile existente; `[DE DECIS]` marchează ce lipsește)
1. **`content_agent/CLAUDE.md`, structura proiectului, rd. 195–196.** Înlocuiesc:
   `├── audit/                 ← rapoartele `auditor-reguli` (audituri de reguli), 14.11`
   `├── delegari/              ← `cereri/` (cererile Andreei, cuvânt cu cuvânt, trimise agenților) + `jurnal-delegari.md`, 14.11`
   cu:
   `├── audit/                 ← rapoartele `auditor-reguli` în curs; cele încheiate sunt în `audit/arhiva/` (Andreea, 09.12.2026); nu fac parte din nicio listă de citit`
   `├── delegari/              ← `cereri/` (cererile în curs, cuvânt cu cuvânt) + `jurnal-delegari.md`; cele încheiate sunt în `delegari/arhiva/` (Andreea, 09.12.2026); nu fac parte din nicio listă de citit`
2. **Mutare (doar cu aprobarea pe lot, `orchestrator.md` rd. 12):** `audit/*` încheiat înainte de `[DE DECIS: data-limită]` → `audit/arhiva/`; `delegari/cereri/*` încheiat înainte de aceeași dată → `delegari/arhiva/cereri/`. Fără ștergeri. Excepție: rapoartele de la 1c-6, până decide ea.
3. **`STARE.md` rd. 17, 19, 30** și **`PLAN-IMBUNATATIRE-PROIECT.md` rd. 3, 5, 12:** actualizez căile pentru fișierele mutate (sau marchez «în `audit/arhiva/`»). `preferinte.md` (jurnal datat) nu se rescrie; se adaugă o intrare: «rapoartele citate mai sus pot fi în `audit/arhiva/`».
4. **`auditor-reguli.md`**: nu cere schimbare (rd. 36, 56, 67 rămân valabile pentru raportul curent); la «După aplicare» (rd. 63) «raportul anterior din aceeași zi» rămâne în `audit/`.

### 1e. Varianta B («doar 4 surse de adevăr»): NU propun text până la răspunsul la Întrebările 1.1–1.3. Efectele, dacă ea o vrea literal, sunt cele de la 1c-1…1c-3.

---

## 2. Schimbarea 2 — regulile din 07.12 (`abordare-noua/09`) în vigoare + publicul

### 2a. Status și surse
- `09` rd. 3: «**Nu e încă direcția în vigoare.** Salvat neschimbat; NU a trecut prin protocolul de reguli … Conține puncte care se bat cu reguli existente … Agenții nu îl citesc până nu e aprobat.» Cererea de azi pornește protocolul (pasul 1). `preferinte.md` rd. 1574 (07.12): «Neaplicat: se bate cu reguli existente (diacritice, rubrica 04 personale, obiectivul comentarii vs like-uri, întrebarea în fiecare postare)».
- Statut necesar: `preferinte.md` rd. 1575 (07.12): «Lasam asa. Saptamana asta. Dar dupa ultima postare vreau analiza serioasa»; `STARE.md` rd. 9: «blocul `abordare-noua/09` neaplicat, de trecut prin protocol după analiză, la cererea ei». Cererea de azi e a ei, deci protocolul poate porni; **data de aplicare** (acum, în plin plan 7–13.12, sau după 13.12) nu e spusă: Întrebarea 2.5. Și `preferinte.md` rd. 1594 (07.12): regulile noi se aplică de la conținutul următor; ce e deja făcut nu se redeschide.
- Ce spune `09` despre cont/public: rd. 6: «contul ei de beauty de pe **TikTok**: @andreea.sandu22 ("Andreea | Beauty Insights", aproximativ **920** de urmaritori)». **`09` nu spune nimic despre vârstă, gen sau țară.**
- Ce spun celelalte fișiere: public «femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente» în `REGULI-COMUNE.md` rd. 21 (loc unic), `01-strategie…` rd. 25, profil rd. 15, `audience.md` rd. 11, `content_strategy.md` rd. 108, `director_marketing.md` rd. 13, fișa `director-marketing` rd. 33, skill `editor-carusel` rd. 20. **Publicul e deja aliniat peste tot.** Ce lipsește/diferă: contul și numărul.
- Cont și numere în repo: `brand.md` rd. 47: «Utilizator: **andreea.sandu22** · nume afișat: **„Andreea | beauty fără filtru”**»; rd. 50–51: TikTok `@andreea.sandu22`, «la 29.09: 914 urmăritori», «Același handle ca pe Instagram»; `01-strategie…` rd. 13: **Instagram 840 urmăritori** (Insights 15 oct–13 nov); `09` rd. 6: TikTok ~920. **«766» nu apare în nicio sursă din repo** (căutare în tot repo-ul în afară de cererea ei; rezultatul căutării a fost trunchiat de limita de timp, dar toate fișierele de reguli și `context/` au fost acoperite).

### 2b. Conflictele dintre `09` (punctele din cerere și restul) și regulile existente
Cererea numește 4 puncte («comunitate, doar beauty, fără Luxury Life / tech, întrebare A / B») dar spune «pune în vigoare regulile mele din 7 dec din `09`». Nu pot stabili dacă e tot fișierul sau doar cele 4 (fișa, 3.4: ambiguu → raportez): **Întrebarea 2.1.** Conflictele pe care le-am găsit, pentru **tot** fișierul (marcate ce intră doar dacă e tot):

| # | `09` (rd.) | Regula existentă (fișier:rd.) | Statut |
|---|---|---|---|
| C1 | «Obiectiv acum: comunitate, adică oameni care comentează și revin» (rd. 16) | Profil rd. 21: «mai mult engagement real, în special like-uri și comentarii»; rd. 22: indicatori 14.11, «comunitate» pe locul **5**; `STARE.md` rd. 13 / `preferinte.md` 07.12: «aprecierile (like-uri) pe primul loc» (neaplicat) | **BLOCANT — CONFLICT REGULI:** `09` (07.12) vs «KPI: like-uri pe primul loc» (07.12, neaplicat) vs ordinea 14.11. Trei formulări ale obiectivului, două din aceeași zi: ea decide ce e obiectivul. |
| C2 | «Doar beauty … Fără postări din alte teme (ploaie, "Luxury Life", tech, afaceri)» (rd. 17) | `content_strategy.md` rd. 15: personale, inclusiv fără beauty (drumuri, gânduri), sâmbăta, în Beauty Diaries; `brand.md` rd. 25: «Postările personale nu se „corectează” spre beauty»; profil rd. 12; `02-rubrici` 04; `STARE.md` rd. 190, 236: ea a aprobat postări «Luxury Life» (13.11) | Cererea ei (09.12) e mai nouă decât 14.11 → **fișierele vechi se actualizează dacă aprobă (nu BLOCANT):** `content_strategy.md` rd. 15, `brand.md` rd. 18–25, `04 Beauty Diaries` (rubrica cu «momente personale» rămâne? Întrebarea 2.3), fișa `director-marketing` rd. 53 (pct. 24). Decizie a ei: se mai fac postări personale în Beauty Diaries (cu beauty)? |
| C3 | «Fără colaborări cu branduri și fără pitch catre branduri deocamdata» (rd. 16) | `brand.md` rd. 12 («Pachete PR = obiectiv pe termen lung»); profil rd. 19–20; `content_strategy.md` rd. 96–110 (Pachete PR, invitația la contact); bio IG «📩 PR: DM» (`brand.md` rd. 59) | `09` (07.12) vs reguli de 06.10: dacă intră tot fișierul, **reguli vechi de actualizat**; cere decizie (bio-ul include «PR: DM»). Nu e în cele 4 puncte numite. |
| C4 | «Romana, fara diacritice» (rd. 8, «pentru orice text») | `verificare.md` rd. 57 («Diacritice corecte»); skill `editor-carusel` 0.2b pct. 13; `reguli_imagini.md` §5 (litere ă â î ș ț); GRESELI 23; `preferinte.md` rd. 1575 (07.12): «rămân regulile existente (inclusiv diacritice)» | **BLOCANT — CONFLICT REGULI** (dacă intră tot `09`): `09` rd. 8 vs `verificare.md` rd. 57 / GRESELI 23 / decizia ei 07.12 din aceeași zi. Nu e în cele 4 puncte numite. |
| C5 | «Fiecare postare are o întrebare pentru public» (rd. 20) | `tone_of_voice.md` rd. 39: «nu există un loc obligatoriu pentru întrebare … directorul alege … **nicăieri**»; `preferinte.md` rd. 1589–1593 (07.12): carusele = îndemn + întrebare | Contradicție în 3 reguli, 2 din 07.12: **BLOCANT** până spune ea dacă întrebarea e obligatorie la toate formatele sau doar la carusele. |
| C6 | **«A sau B» scrisă pe ecran, 3–4 postări: «Nu e inca o regula»** (rd. 31) | Cererea de azi o scrie ca regulă în vigoare («întrebare A / B») | `09` rd. 31 spune explicit că e test; cererea o ia ca regulă. Contradicție între cele două texte ale ei: **Întrebarea 2.2** (regulă sau test de o săptămână, la 3–4 postări, cu comparație?). |
| C7 | «Fara clienti, povesti sau experiente inventate»; «Nu scrie ca a incercat un produs … decat daca ea a spus asta» (rd. 11, 18) | `REGULI-COMUNE.md` rd. 8–9 (exceptia permanentă 21–22.10: experiență propusă și aprobată) și §6 (Studio: povești imaginare aprobate); GRESELI 16 | Compatibil cu «ce spune ea» doar fără excepția; dacă `09` e tot, **conflict cu RC §1 rd. 8 și §6**; Studio e deja propus de ea. |
| C8 | «Daca nu esti sigur de ceva, intreaba inainte sa faci» (rd. 6) | GRESELI 5, 20; `orchestrator.md` rd. 28: agenții **nu** o întreabă (orchestratorul o face, doar categorii permise) | Conflict de proces: agenții nu pot întreba direct. Cere formulare: «întreabă = scrie întrebarea în fișier, o pune orchestratorul». |
| C9 | «Momentan se lucreaza cu imagini si text. Nu filmeaza … nu propune formate care cer filmare» (rd. 19) | `content_strategy.md` rd. 21 și `brand.md` rd. 13: Reels cu AI din colaj, fără filmare, propuse în plan (14.11) | Reels AI nu cer filmare: **compatibil**; dar «doar imagini și text» ar putea exclude Reels AI: Întrebarea 2.4. |
| C10 | «Cate postari pe zi are timp … Intreaba-o inainte sa faci un plan» (rd. 32) | `content_strategy.md` rd. 11 (4/săptămână, 14.11); `preferinte.md` rd. 1573 (07.12): «postări pentru fiecare zi» | Ritmul are acum 3 formulări. Nu e în cele 4 puncte; o semnalez. |
| C11 | «Maximum 5 hashtaguri (limita TikTok), toate din beauty» (rd. 20) | `tone_of_voice.md` rd. 14: «Se aleg liber, cu condiția să aibă legătură cu contul (15.11)» | Compatibil în număr; «toate din beauty» e mai strict. Dacă ea vrea, `tone_of_voice.md` rd. 14. |
| C12 | Nume afișat «Andreea \| Beauty Insights»; bio «Ghiduri, comparatii si opinii personale. Beauty dincolo de trenduri si reclame.» (rd. 6) | `brand.md` rd. 47, 50: «Andreea \| beauty fără filtru»; bio-uri aprobate rd. 55–66 | Două nume și două bio-uri pentru același handle: **decizie a ei** (care e valabil, pe ce platformă). |
| C13 | Platforma: contul de TikTok (rd. 6); «TikTok Studio» (rd. 27) | `REGULI-COMUNE.md` rd. 18 (TikTok + Instagram); `preferinte.md` rd. 1572 (07.12): «doar pe tiktok … să lăsăm puțin Instagramul» (sens neprecizat); cererea de azi: «Instagram @andreea.sandu22» | **BLOCANT — CONFLICT REGULI:** cererea ei de azi (Instagram) vs `09` și `preferinte.md` 07.12 (TikTok). Aceeași persoană, aceeași săptămână, trei variante. |

### 2c. Publicul: ce se aliniază de fapt
- Deja identic peste tot: «femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente» (RC rd. 21 + 7 locuri). **Nimic de schimbat la vârstă/gen/țară.**
- De decis: platforma («Instagram» din cerere vs TikTok din `09` și 07.12) și **numărul de urmăritori**. «766» nu are sursă în repo (840 IG la 14.11; 914 TikTok la 29.09; ~920 TikTok la 07.12). Regula directorului («doar cifre din capturi, nimic estimat», `director_marketing.md` rd. 14; GRESELI 18) cere captura. Un număr de urmăritori într-o regulă se învechește; `REGULI-COMUNE.md` §3 spune deja «Cifrele măsurate rămân doar ca date, nu ca țintă» (rd. 21), iar `audience.md` rd. 7 are un loc pentru cifre măsurate.

### 2d. Text exact propus (Varianta minimă: cele 4 puncte numite + cont/public; condiționat de răspunsurile 2.1–2.5)
1. **`context/abordare-noua/09-reguli-agenti-cont-beauty-07-12.md`, rd. 3:** înlocuiesc notița «Nu e încă direcția în vigoare …» cu:
   «> **În vigoare de la `[DE DECIS: data]` (Andreea, 09.12.2026), doar pentru punctele: obiectiv comunitate; doar beauty (fără „Luxury Life”, tech, afaceri); întrebare «A sau B». Restul fișierului rămâne neaplicat până decide ea (raport: `audit/2026-12-09-cinci-schimbari-analiza-exterioara.md`). Textul ei de mai jos e păstrat nemodificat.**»
2. **`REGULI-COMUNE.md`, secțiune nouă (după §3):**
   «## 3b. Cont beauty: reguli din 07.12.2026 (Andreea, aprobate 09.12.2026, în vigoare de la `[DE DECIS: data]`)
   - **Obiectiv acum:** comunitate, adică oameni care comentează și revin. `[DE DECIS 2.6: relația cu like-uri primul loc și cu ordinea KPI din 14.11]`
   - **Doar beauty:** recenzii, comparații, păreri sincere. Fără postări din alte teme (de exemplu «Luxury Life», tech, afaceri). `[DE DECIS 2.3: postările personale din Beauty Diaries]`
   - **Întrebare «A sau B»:** `[DE DECIS 2.2: regulă sau test]` o întrebare de tip «A sau B», scrisă și pe ecran, nu doar în caption.
   - **Cont și public:** `@andreea.sandu22` (`[DE DECIS 2.4: Instagram / TikTok / ambele]`); public prioritar: vezi §3 (neschimbat).»
3. **`context/audience.md`, rd. 7** (cifre măsurate, doar ca date): adaug, **numai după ce ea trimite captura**: «Instagram: `[766]` urmăritori (Andreea, 09.12.2026; captură: `[DE PRIMIT]`)». Nu în `REGULI-COMUNE.md` §3 (loc de reguli, nu de cifre).
4. **La aprobare, fișierele vechi de actualizat** (fiecare cu textul exact pe care îl pregătesc după răspunsuri): `content_strategy.md` rd. 15 (personale non-beauty), `brand.md` rd. 18–25, `tone_of_voice.md` rd. 39 (întrebarea), `verificare.md` rd. 47 («Rolul postării»), fișa `director-marketing` rd. 53, `00-CITESTE-ma.md` rd. 11 (lista de ce e în vigoare), `CLAUDE.md` rd. 7 și 105–137 dacă se adaugă 09 în lista de citit (acum agenții nu îl citesc).

---

## 3. Schimbarea 3 — «bucla de date» (24h: Views, Likes, Saves, Comments; 0 comentarii / 0 salvări la 3 postări la rând → nu mai repeți formatul)

### 3a. Reguli existente despre statistici (surse)
- Judecare la **48h**, nu la ore: `content_strategy.md` rd. 54 («Rezultatele se judecă la ~48h»); `director_marketing.md` rd. 14; fișa `director-marketing` rd. 34 (pct. 5). În practică: «două citiri per postare, la ~24h și la ~48h (praguri la 48h)» (`STARE.md` rd. 180, 06.11; notat în `log.md`). Această regulă practică nu e scrisă în niciun fișier de reguli (doar în `STARE.md`).
- Cine vede statisticile: `unelte.md` rd. 31: «Nu vede statisticile contului — le primește doar ca screenshot-uri de la Andreea». Deci «la 24h notezi» nu poate fi făcut de un agent din proprie inițiativă: depinde de capturile ei. `orchestrator.md` rd. 32: în log intră «statisticile din capturi (cifre reale)», nu estimări; «cu excepția postărilor personale (doar „publicat”, fără statistici)».
- **Postările personale**: fără statistici, fără citiri 24h/48h, fără raport; nu intră în comparații (`content_strategy.md` rd. 19; `CLAUDE.md` rd. 128, 02.12 «B»). Cererea: «după **fiecare** postare».
- Praguri de concluzie: `director_marketing.md` rd. 53 (3c): «O corelație rămâne [H] până apar cel puțin 3 postări cu același tipar (prag confirmat de Andreea, 2026-10-06)»; rd. 69: «nu trage concluzii dintr-o singură postare … nu recomanda schimbări radicale pe date insuficiente». `09` rd. 28: «Nu schimba planul pe baza unui singur video. Compară pe cel puțin o săptămână.»
- Ce metrici notează `09` (rd. 27): «vizionari, aprecieri, comentarii, urmaritori noi, din TikTok Studio». Cererea: Views, Likes, Saves, Comments (adaugă salvări, scoate urmăritori noi). Prioritățile ei din 14.11 (profil rd. 22; director rd. 44): vizualizări de la non-urmăritori, femei, **distribuiri și salvări**, vizite → urmăritori, comunitate. Cererea nu pomenește distribuiri, % non-urmăritori, vizite în profil.
- Date existente (`content_strategy.md` rd. 57, 59): «postările cu O poză … 244–285 viz., **0 salvări**»; «1 comentariu real la 4.212 viz.»; `STARE.md` rd. 56–58: multe postări cu 0 salvări și 0 comentarii (Jo 19 sprâncene, Vi 20 Kylie, Sa 21 Luxury Life).

### 3b. Conflicte și imposibilități
- **3b-1. BLOCANT — CONFLICT REGULI: «3 postări la rând cu 0/0 → nu mai repeți formatul» vs «o corelație e [H] până la ≥3 postări cu același tipar» + `09` rd. 28 «compară pe cel puțin o săptămână».** «3 la rând» coincide numeric cu pragul din 06.10, dar acela spune doar că tiparul rămâne ipoteză; regula nouă îl transformă în interdicție. Cu 4 postări/săptămână (sau zilnic, `preferinte.md` 07.12), 3 postări pot cădea în <1 săptămână, contra lui `09` rd. 28. Ambele sunt decizii ale ei din 06.10 și 07.12 (apoi 09.12): ea alege.
- **3b-2. Efect imediat al regulii, dacă «0 comentarii ȘI 0 salvări» sau «SAU»:** cu datele din `content_strategy.md` rd. 57, formatul «poză singură» (4 postări consecutive cu 0 salvări; comentarii ~0) ar fi oprit pe loc; cu «SAU», aproape orice format ar fi oprit (comentarii 0 la majoritatea). Asta intră în conflict cu `content_strategy.md` rd. 14 («Postare cu O POZĂ + câteva fraze» e format aprobat), rd. 20 («formatul se alege per item»), `studio_campanie.md` (proba de 4 săptămâni, «fără obligația de a publica») și cu faptul că Reels/Stories «se propun în plan» (14.11). Nu pot spune dacă ea vrea efect retroactiv: Întrebarea 3.4.
- **3b-3. «Format» nu e definit.** În repo «format» = carusel / poză / reel / stories (`CLAUDE.md` «Ce faci»); separat: **rubrică** (5), **tip** (EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO), **tip de hook** (~20). Nu pot scrie «nu mai repeți formatul» fără să știu pe care axă (Întrebarea 3.1).
- **3b-4. «Postări personale fără statistici»** vs «după fiecare postare»: Întrebarea 3.3.
- **3b-5. Regula imposibilă pentru agenți (`unelte.md` rd. 31):** nimeni din echipă nu poate nota cifre fără capturile ei. Propun ca notarea să o facă orchestratorul în `outputs/log.md` când ea trimite capturile (cum se face deja, `STARE.md` rd. 180–195), nu «agentul».
- **3b-6. Duplicare cu practica existentă:** citirile 24h/48h și pragurile («Experiment 1b», «prag ≥2 comentarii») sunt în `STARE.md`, `log.md` și planuri, nu în reguli; regula nouă trebuie să le înlocuiască/completeze într-un singur loc, altfel divergă (`CLAUDE.md` rd. 105+).
- **3b-7. Platforma:** cererea spune doar «notezi»; `09` rd. 27 doar TikTok Studio; practica notează TikTok **și** Instagram (`STARE.md` rd. 180–195). Cu 07.12 «doar TikTok»: Întrebarea 2.4.
- **3b-8. Denumirile:** «Views / Likes / Saves / Comments» (engleză) vs `log.md` și rapoartele în română («vizualizări, aprecieri, salvări, comentarii»), `director_marketing.md` rd. 64. Propun termenii în română, ca în restul.
- **3b-9. 24h vs 48h:** `content_strategy.md` rd. 54 și fișa director pct. 5 spun «48h». Nu e conflict dacă 24h e doar notare, iar judecata rămâne la 48h; dacă ea vrea ca decizia să se ia la 24h, cele două rânduri se schimbă.
- **3b-10. Comentarii «reale»:** `STARE.md` rd. 175, 214: pragul numără comentarii «de la ne-prietene». Regula nouă nu spune dacă numără comentariile ei sau ale prietenelor.

### 3c. Text exact propus (condiționat; locul ales: un singur loc, `context/content_strategy.md`, «Ritm si mix de continut», după rd. 19)
«- **Bucla de date (Andreea, 09.12.2026).** La 24 de ore după fiecare postare `[DE DECIS 3.3: fără cele personale, cum e acum]`, din capturile trimise de ea (`[DE DECIS 2.4: TikTok Studio / Instagram Insights / ambele]`), orchestratorul notează în `outputs/log.md`: vizualizări, aprecieri, salvări, comentarii (cifre din capturi, nimic estimat; ce lipsește = [LIPSĂ] și cere captura). Judecata rămâne la ~48h (rândul de mai sus).
- **Oprire.** Un format `[DE DECIS 3.1: carusel / poză / reel / stories | rubrică | tip | tip de hook]` care are `[DE DECIS 3.2: 0 comentarii ȘI 0 salvări | 0 comentarii SAU 0 salvări]` la 3 postări consecutive `[DE DECIS 3.2: pe aceeași platformă; postări din același format, una după alta, fără alt format între ele]` nu se mai repetă `[DE DECIS 3.5: până când? permanent / până decide ea]`; directorul o scrie ca [R] în raport, iar decizia e a Andreei (`director_marketing.md` rd. 23).»
Fișiere de aliniat la aprobare: `director_marketing.md` rd. 14, 53 (3c); fișa `director-marketing` pct. 5, 7; `orchestrator.md` rd. 32 («Ține evidența la zi»); `STARE.md` (notare practică). Nu schimb `unelte.md` rd. 31 (rămâne adevărat).

---

## 4. Schimbarea 4 — regula Canva: carusel 1080 × 1350, 4:5, max 2 rânduri pe slide, font mare, margini libere sus/jos/dreapta; editor-carusel = ultima verificare (TRAGE / APROAPE / NU TRAGE)

### 4a. Surse existente
- Canva interzis: `preferinte.md` rd. 63 (29.09: «fără Canva!!! doar ChatGPT cu prompt!!»); rd. 1235–1236 (**19.11**: «Câștigă regula ta: textul se generează direct în prompt, împreună cu imaginea. Canva nu se folosește.»); `unelte.md` rd. 14 (text pe imagine = ChatGPT, textul în prompt); `reguli_imagini.md` rd. 60 (§6): «Canva (nicăieri), cu **excepția testului aprobat de Andreea la 07.12.2026**: imaginile unui carusel făcute în Canva din pozele ei reale; exportul PNG, câte unul pe pagină, se verifică la fel (§5)». `preferinte.md` rd. 1583 (07.12): Canva = «direcție de încercat (nu regulă)», test pe Mi 9, design de **1080×1440**; rd. 1584, 1598: ș/ț cu sedilă lăsate.
- Dimensiune: 4:5 cerut peste tot la prompturi (`instagram_carousel_prompt.md` rd. 33; `instagram_photo_prompt.md` rd. 74; `verificare.md` rd. 74; `agent-poza.md` rd. 51). **Nicio sursă nu are «1080 × 1350»; testul Canva a folosit 1080×1440 (3:4, nu 4:5)**. 1080×1350 = 4:5 exact. (Marja «margini libere sus/jos/dreapta» vine din `abordare-noua/10` rd. 25, «neverificat», «nu e direcția în vigoare», rd. 3; skill `editor-carusel` rd. 40 interzice să fie temei.) Cererea ei de azi o face acum cerință a ei: statut OK dacă aprobă, dar sursa tehnică (safe zones) rămâne neverificată.
- Text pe slide: GRESELI rd. 13 (pct. 7): «**Fără limită de cuvinte pe slide** (o treime din imagine = țintă, nu limită, vezi `identitate_vizuala.md` pct. 4, 22.10)»; `identitate_vizuala.md` rd. 24: «ținta, nu limita; dacă prin scurtare se pierde sensul, textul rămâne întreg, cu litere mari și clare»; skill `editor-carusel` rd. 25 (pct. 6 din 0.2b) și rd. 62 (pas 3, punctul 3): «Nu ceri tăieri … nu pui limită de cuvinte»; `agents-retrase/*` (retrase): același lucru, din 11.10 («lasă numărul de cuvinte, accent pe logică»).
- Editorul: skill rd. 36 (0.3 pct. 1): «Verdictul tău e **consultativ**: nu blochează fluxul și nu merge la `arbitru`»; fișa `editor-carusel` rd. 42 (5.3); `11-editor-carusel…` rd. 3: «Locul lui în lanț NU e decis: se rulează doar la cererea ei» (07.12); `STARE.md` rd. 17 (deschis: «trei verificări vs două»). Verdictul: skill rd. 77–81 (praguri), `11` rd. 43–47.
- «Ultimul control»: `CLAUDE.md` rd. 143 și 145 («`auditor-copywriting` … ULTIMUL control înainte de Andreea»); GRESELI rd. 17–18 (pct. 11–12); `orchestrator.md` rd. 33 («Nu spune „gata” înainte de `auditor-copywriting`»); `.claude/agents/auditor-copywriting.md` rd. 3, 7.

### 4b. Conflicte
- **4b-1. CONFLICT (nu BLOCANT; fișiere vechi de actualizat dacă aprobă): «Canva» vs «Canva nu se folosește» (19.11, ea).** Cererea de azi (09.12) și testul din 07.12 sunt mai noi decât 19.11. Fișiere vechi: `reguli_imagini.md` §6 rd. 60 (acum «nicăieri, cu excepția testului»), `unelte.md` rd. 14, `instagram_carousel_prompt.md` rd. 28 și 32 (textul în prompt; «fără aspect de template»), `verificare.md` rd. 74 («Fiecare prompt de imagine… o singură imagine»), `identitate_vizuala.md` rd. 52–66 («Toate imaginile = prompturi pentru ChatGPT»), `CLAUDE.md` rd. 136 (rând din tabel), skill `editor-carusel` rd. 25 și 44 (pozele din Canva), `agent-carusel.md` rd. 19 (pasul 5: prompturi).
- **4b-2. Fluxul se rupe dacă Canva devine regulă:** `agent-carusel` livrează prompturi de imagine (`instagram_carousel_prompt.md`, «Format de livrare»); `verificator-imagini` verifică imagini generate față de pozele reale (`reguli_imagini.md` §5); regula «poza reală nu se propune ca rezervă» (§4, rd. 40); în Canva, imaginile vin din pozele ei reale (`preferinte.md` rd. 1583). Cine face designul Canva? Echipa nu are acces la Canva (agenții au doar Read/Write/Glob/Grep; skill rd. 47: «un link Canva nu poate fi deschis»). **Regulă imposibilă pentru agenți** dacă «Canva» e instrucțiune pentru ei; trebuie să rămână «Andreea face designul, echipa verifică PNG-urile». Întrebarea 4.1 (cine face designul; când Canva, când ChatGPT; doar la educațional cum a spus 07.12?).
- **4b-3. CONFLICT (nu BLOCANT): «maxim 2 rânduri de text pe slide» vs GRESELI 7 + `identitate_vizuala.md` pct. 4 (22.10) + decizia din 11.10.** Dacă ea vrea limita în vigoare, GRESELI rd. 13, `identitate_vizuala.md` rd. 24 și skill rd. 25, 62 se actualizează; atenție: o limită de «rânduri» depinde de lățimea fontului, deci poate rupe «textul rămâne întreg dacă se pierde sensul». Întrebarea 4.2: se aplică la toate caruselele sau doar la cele din Canva? «Rând» = rând vizual sau propoziție?
- **4b-4. BLOCANT — CONFLICT REGULI: «editor-carusel = ultima verificare» vs «`auditor-copywriting` = ULTIMUL control înainte de Andreea» (CLAUDE.md rd. 143, 145; GRESELI 17–18).** Ordinea reală e posibilă (nu se exclud): auditorul rulează pe text, **înainte** de imagini (`orchestrator.md` rd. 26: «chiar înainte să-i spui Andreei că poate genera imaginile»), iar editorul judecă imaginile, deci vine **după** `verificator-imagini`: lanț propus: … → `auditor-copywriting` (GATA) → Andreea generează / face în Canva → `verificator-imagini` → `editor-carusel` → Andreea postează. Dar «ultimul control înainte de Andreea» apare în 4 fișiere; a doua parte din 4b-4: cererea spune «ultima verificare» fără să spună dacă verdictul editorului **decide** (skill rd. 36: consultativ; `preferinte.md` rd. 1585: locul în lanț «nedecis»). Dacă NU TRAGE blochează postarea, se bate cu «consultativ» și cu «nu merge la arbitru». Întrebarea 4.3. Din cele două reguli, `auditor-copywriting` ULTIMUL e din 23.10, cererea e din 09.12: fișierul vechi (rd. 143, 145 CLAUDE.md; GRESELI 17–18; `auditor-copywriting.md` rd. 3, 7) se actualizează dacă aprobă; deci nu BLOCANT dacă ea e de acord cu lanțul de mai sus; **BLOCANT** dacă vrea editorul înaintea imaginilor sau fără a se spune ce face auditorul.
- **4b-5. Platformă în editor:** skill rd. 21: editorul citește «TikTok (Photo Mode) întâi, apoi Instagram». Cererea de azi, punctul 2: «Instagram». Dacă Instagram devine principal, rd. 21 și fișa rd. 12 se aliniază (Întrebarea 2.4).
- **4b-6. Dimensiune:** «1080 × 1350» vs testul din 07.12 (1080×1440): propun 1080×1350 ca în cerere; 1440 nu e 4:5.

### 4c. Text exact propus (condiționat de 4.1–4.3)
1. **`context/reguli_imagini.md`, §6 rd. 60:** înlocuiesc «Canva (nicăieri), cu excepția testului aprobat de Andreea la 07.12.2026: imaginile unui carusel făcute în Canva din pozele ei reale (`preferinte.md`, 07.12); exportul PNG, câte unul pe pagină, se verifică la fel (§5).» cu «Canva doar `[DE DECIS 4.1: la caruselele alese de ea]` (Andreea, 09.12.2026), după §6b.» și adaug:
   «## 6b. Carusel în Canva (Andreea, 09.12.2026)
   - Dimensiune 1080 × 1350 px (4:5); câte un PNG pe pagină, în ordinea slide-urilor.
   - Maximum 2 rânduri de text pe slide `[DE DECIS 4.2: rând vizual sau propoziție]`, font mare; margini libere sus, jos și în dreapta (ca textul să nu fie acoperit de interfața platformei).
   - Designul îl face Andreea `[DE DECIS 4.1]`; echipa verifică exportul PNG la fel ca imaginile generate (§5, decupaje mărite).»
2. **`.claude/skills/editor-carusel/SKILL.md`, 0.2b:** pct. 6, rd. 25: după «aceeași suprafață/fundal pe toate slide-urile» adaug «La caruselul din Canva: 1080 × 1350, maximum 2 rânduri de text pe slide, font mare, margini libere sus, jos și în dreapta (`reguli_imagini.md` §6b; Andreea, 09.12.2026)» și, la pas 3, punctul 3, rd. 62, înlocuiesc «Nu ceri tăieri ca să intre într-un număr de cuvinte și nu pui limită de cuvinte (0.2b, punctul 6)» cu «Nu pui limită de cuvinte; la Canva verifici limita de 2 rânduri (0.2b, punctul 6)» `[DE DECIS 4.2]`. Regula: la schimbarea unei surse listate, blocul 0.2b se actualizează în același lot (`CLAUDE.md` rd. 136), iar `auditor-reguli` îl compară la pasul 5.
3. **`CLAUDE.md` rd. 143 și 145** (ultimul control) și **GRESELI rd. 17–18, `auditor-copywriting.md` rd. 3, 7, `orchestrator.md` rd. 26, 33**: «ULTIMUL control înainte de Andreea» → «ultimul control **pe text** înainte de imagini; după imagini, `editor-carusel` (consultativ / decisiv: `[DE DECIS 4.3]`)». Textul exact îl scriu după răspuns.
4. **`unelte.md` rd. 14:** «Text pe imagine | ChatGPT (textul în prompt)» + rând nou: «Carusel în Canva | Canva, la alegerea ei, din pozele ei reale | Andreea | `reguli_imagini.md` §6b; exportul PNG se verifică mărit (§5)».
5. **`CLAUDE.md` rd. 136** (rând «Faptele din regulile echipei copiate în skill-ul `editor-carusel`»): adaug sursa nouă «`reguli_imagini.md` §6b».

---

## 5. Schimbarea 5 — «Scurtează textele pe slide-uri: vorbește ca mine, scurt și direct, fără descrieri de magazin. Caption-ul nu repetă slide-urile.»

### 5a. Surse existente
- «Vorbește ca mine»: GRESELI rd. 8 (pct. 2: «o prietenă care povestește»), rd. 19 (13: româna naturală); `tone_of_voice.md` rd. 5–12 și 90–100; profil rd. 38 (06.10). **Dublură.**
- «Caption-ul nu repetă slide-urile»: GRESELI rd. 28 (pct. 22); `tone_of_voice.md` rd. 41 (loc unic); skill `editor-carusel` 0.2b pct. 4 (copie). **Dublură exactă.** Excepții scrise: caruselul de recenzie (`tone_of_voice.md` rd. 40, 35; confirmată 17.11); Mi 9 (excepție **datată** 08.12, `preferinte.md` rd. 1596–1597). Formularea cererii, fără excepții, ar contrazice excepțiile: dacă ea o vrea generală, ele se scot sau rămân; Întrebarea 5.3.
- «Fără descrieri de magazin»: apare doar la **Studio**: `REGULI-COMUNE.md` §6 rd. 43 («nu descrieri copiate din magazine»); `studio_campanie.md` rd. 45, 60, 67. În restul regulilor opusul e cerut: `verificare.md` §3b pct. 4 (rd. 99–104): «Asigură-te că cititoarea înțelege ce este produsul, ce caracteristici are»; pct. 6 (rd. 114–118): «descriu caracteristici concrete: textura, finisajul, acoperirea, nuanța, ingredientele»; `CLAUDE.md` tip 6 («afirmații ale mărcii: se scriu „conform mărcii”»). Copie în `auditor-copywriting/SKILL.md` (aceleași 11 puncte; `CLAUDE.md` rd. 134).
- «Scurtează»: GRESELI rd. 13 (pct. 7) și `identitate_vizuala.md` rd. 24 spun explicit «fără limită de cuvinte; dacă prin scurtare se pierde sensul, textul rămâne întreg» (22.10, ea). Contră: `verificare.md` §3b pct. 8 (rd. 127–132): «textul suficient de scurt pentru a fi citit confortabil pe telefon»; «Recomandă scurtări fără să elimini detalii importante».

### 5b. Conflicte
- **5b-1. CONFLICT (nu BLOCANT, vechi de actualizat dacă aprobă): «scurtează» vs GRESELI 7 / `identitate_vizuala.md` pct. 4 (22.10).** Fix necesar dacă «scurt» devine regulă: GRESELI rd. 13, `identitate_vizuala.md` rd. 24, skill `editor-carusel` rd. 25 și 62, `agents-retrase` (retrase, ignorabile). «Scurt» fără număr e fidel lui 22.10 (țintă, nu limită); «max 2 rânduri» (schimbarea 4) e limită: cele două schimbări ale ei (4 și 5) trebuie să spună același lucru; Întrebarea 4.2/5.1.
- **5b-2. Conflict între două reguli ale ei din 22.10 (fără 5b-3 definiție):** `verificare.md` §3b pct. 4, 6 (specificitate: textură, finisaj, acoperire) vs «fără descrieri de magazin». Se pot împăca doar dacă «descriere de magazin» = text de marketing al mărcii copiat/parafrazat (nu observațiile ei). Dacă ea înseamnă altceva, pct. 4 și 6 se bat cu cererea: **Întrebarea 5.2** (ce e o «descriere de magazin»).
- **5b-3. Duplicare:** a doua propoziție a cererii (caption) e deja regulă; a o scrie din nou creează a doua copie care poate diverge (`CLAUDE.md` rd. 105+). **Nu propun text nou** pentru ea.

### 5c. Text exact propus
1. **GRESELI-CARE-NU-SE-REPETA.md, rd. 13 (pct. 7):** înlocuiesc «**Fără prețuri pe imagini. Fără limită de cuvinte pe slide** (o treime din imagine = țintă, nu limită, vezi `context/identitate_vizuala.md` pct. 4, 22.10).» cu:
   «**Fără prețuri pe imagini. Text scurt și direct pe slide, în vocea ei, fără descrieri de magazin** (Andreea, 09.12.2026; `[DE DECIS 5.1/4.2: număr de rânduri? o treime din imagine rămâne țintă]`; `[DE DECIS 5.2: definiția „descrierii de magazin”]`).»
2. **`context/identitate_vizuala.md`, rd. 24 (pct. 4):** înlocuiesc «(Andreea, 22.10: țintă, nu limită; dacă prin scurtare se pierde sensul, textul rămâne întreg, …)» cu «(Andreea, 09.12.2026: text scurt și direct; `[DE DECIS 4.2]`)». Păstrez restul propoziției (peste imagine, contrast, zonă liniștită).
3. **Skill `editor-carusel`**, 0.2b pct. 6 (rd. 25): aliniat cu pct. 1 și cu 4c-2.
4. **Caption:** niciun text nou. `[DE DECIS 5.3: excepțiile din tone_of_voice rd. 35, 40 rămân?]`

---

## Întrebări pentru Andreea (toate se pun printr-o singură întrebare scurtă a orchestratorului; nu le-am rezolvat eu)

**Schimbarea 1**
- 1.1. «Sursă de adevăr» = (a) fișierele care câștigă când două texte se bat, (b) singurele fișiere pe care agenții trebuie să le citească, sau (c) singurele unde mai pot fi scrise reguli? Rămân `abordare-noua/` (rubrici, strategie) și `reguli_imagini.md` (sursa unică pentru imagini) în afara celor 4? Ce se întâmplă cu rândurile «loc unic» către alte fișiere?
- 1.2. Skill-ul `editor-carusel` e sursă de adevăr pentru ce: doar pentru ce face editorul sau pentru regulile caruselului?
- 1.3. «Vechi» = anterior cărei date? Rapoartele cu decizii deschise (`audit/2026-12-02-curatenie-reguli-invechite.md`, `…-pe-lot-dupa-skill-complet.md`, `…-2026-12-07-pas-final-carusele.md`) se arhivează sau rămân până răspunde ea?

**Schimbarea 2**
- 2.1. Intră tot `09` în vigoare sau doar cele 4 puncte (comunitate, doar beauty, fără Luxury Life / tech, întrebare A / B)? Dacă tot: ce se întâmplă cu «fără diacritice» (se bate cu diacritice corecte, decizia 07.12), «fără colaborări / fără pitch» (se bate cu obiectivul PR și bio «PR: DM»), «fiecare postare are o întrebare», «nu propune filmare», «întreabă înainte»?
- 2.2. «Întrebare A / B»: regulă în vigoare sau test de o săptămână la 3–4 postări (`09` rd. 31 spune «nu e încă o regulă»)? Scrisă și pe ecran?
- 2.3. «Doar beauty»: postările personale din Beauty Diaries (cu sau fără beauty, sâmbăta) mai există? Postările «Luxury Life» aprobate de ea în noiembrie rămân, ca excepție, sau se opresc?
- 2.4. Platforma: Instagram (cererea) / TikTok (`09`, 07.12) / ambele (RC §2)? Contul cu 766 urmăritori e cel de Instagram? Pot primi captura Insights (sursă, dată) ca să o treacă orchestratorul în `audience.md`? Fără captură, nu pun numărul în nicio regulă.
- 2.5. Data intrării în vigoare: acum (plan 7–13.12 aprobat) sau după 13.12, cum a spus 07.12 («Lasam asa. Saptamana asta»)? Se aplică doar conținutului următor (07.12: «ce e făcut nu se redeschide»)?
- 2.6. Obiectivul acum: comunitate (09.12 / 07.12) sau like-uri pe primul loc (07.12) sau ordinea KPI din 14.11 (non-urmăritori primul)?
- 2.7. Numele afișat și bio-ul contului: «Andreea | Beauty Insights» + bio din `09`, sau cele din `brand.md` (aprobate 29.09–16.11)?

**Schimbarea 3**
- 3.1. «Format» = carusel / poză / reel / stories? sau rubrică, tip, tip de hook?
- 3.2. «0 comentarii / 0 salvări»: ȘI sau SAU? «3 la rând»: pe aceeași platformă? 3 postări consecutive din același format, fără alt format între? Comentariile: toate sau doar de la ne-prietene?
- 3.3. Postările personale (fără statistici, 02.12) rămân în afara buclei? Studio, Reels, Stories intră?
- 3.4. Regula se aplică și retroactiv (poza singură: 4 postări cu 0 salvări) sau doar de la postările de acum?
- 3.5. «Nu-l mai repeți»: permanent, sau până decide ea? Cine decide reluarea: directorul propune, ea hotărăște?
- 3.6. Decizia la 24h sau notarea la 24h și judecata la 48h (cum e acum)? Se păstrează prioritățile din 14.11 (non-urmăritori, distribuiri, vizite în profil) alături de cele 4 metrici?

**Schimbarea 4**
- 4.1. Cine face designul în Canva (ea, cum a făcut la Mi 9)? Canva la toate caruselele sau doar la educațional (cum a spus 07.12)? Dispare ChatGPT pentru carusele?
- 4.2. «Maxim 2 rânduri pe slide»: rând vizual sau propoziție? La toate caruselele sau doar la Canva? Se aplică și pe imaginile generate în ChatGPT?
- 4.3. Editorul = ultima verificare înainte să posteze, **după** `verificator-imagini`? Verdictul NU TRAGE blochează sau rămâne consultativ? Auditorul rămâne ultimul control pe **text**, înainte de imagini?

**Schimbarea 5**
- 5.1. «Scurtează»: țintă (cum e acum, 22.10) sau limită (rândurile din 4.2)?
- 5.2. «Descriere de magazin» = text de marketing al mărcii (copiat sau parafrazat) sau orice descriere a produsului (textură, finisaj, acoperire)?
- 5.3. «Caption-ul nu repetă slide-urile»: rămân excepțiile (recenzie de produs; Mi 9)?

---

## Evidența fișierelor (fișa, 2.12 și 6.1)

### A. Citite integral (cu `Read`)
- `.claude/agents/auditor-reguli.md`; `delegari/cereri/2026-12-09-auditor-reguli-5-schimbari-analiza-exterioara.md`; `delegari/cereri/README.md`
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md`; `content_agent/REGULI-COMUNE.md`; `content_agent/orchestrator.md`; `content_agent/verificare.md`; `content_agent/unelte.md`
- `context/abordare-noua/00-CITESTE-ma.md`, `01-strategie-de-crestere.md`, `02-rubrici-editoriale.md`, `05-analiza-de-duminica.md`, `09-reguli-agenti-cont-beauty-07-12.md`, `10-sfaturi-carusele-tiktok-07-12.md`, `11-editor-carusel-beauty-prompt-si-skill-07-12.md`
- `context/instagram_brand_strategy_profile.md`; `context/audience.md`; `context/brand.md`; `context/tone_of_voice.md`; `context/content_strategy.md`; `context/reguli_imagini.md`; `context/identitate_vizuala.md`
- `prompts/instagram_carousel_prompt.md`; `prompts/director_marketing.md`
- `.claude/agents/editor-carusel.md`, `director-marketing.md`, `agent-carusel.md`; `.claude/skills/editor-carusel/SKILL.md`
- `content_agent/CLAUDE.md`: **conținutul integral mi-a fost dat în context de sistem** (nu l-am deschis cu `Read`); am folosit Grep numai pentru numerele de rând (7, 57, 95, 105–137, 143, 145, 195–196).

### B. Citite parțial (intervale exacte)
- `context/preferinte.md`: rd. 1233–1236, 1572–1598 (citite); în rest, doar rezultate de căutare (Grep) pe «Canva», «24h/48h/două citiri», «audit/», «diacritic», «Luxury», «urmăritori»; cu rânduri lungi omise de unealtă (afișate «Omitted long matching line»), deci conținutul acelor rânduri **nu** l-am citit.
- `STARE.md`: rd. 1–60 (citite); rd. 99–231 doar prin Grep (rânduri 24h/48h).

### C. Necitite sau doar prin căutare (NEVERIFICAT; din acest motiv: «verificare incompletă», fără verdict CURAT)
- Prompturi: `instagram_post_prompt.md`, `instagram_photo_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `studio_campanie.md`, `README.md` (doar rezultate Grep: 4:5, magazin; fără citire integrală).
- Fișe: `agent-postare.md`, `agent-poza.md`, `agent-stories.md`, `agent-reels.md`, `verificator-fapte.md`, `verificator-imagini.md`, `research.md`, `auditor-copywriting.md`, `arbitru.md`, `creative-director.md`, `visual-designer.md` (doar Grep).
- Skill-uri: `.claude/skills/auditor-copywriting/SKILL.md`, `.claude/skills/verificator-fapte/SKILL.md` (doar Grep).
- `abordare-noua/03`, `04`, `06`, `07` (obligatorii; nelecturate) și `08` (ne-obligatoriu; doar Grep).
- `context/limba_romana_beauty.md`, `hashtaguri.md`, `haine_folosite.md`, `plan_continut.md`, `beauty-editorial-strategy-v2.0.md` (doar Grep), `sablon-PENTRU-ANDREEA.md`, `PLAN-IMBUNATATIRE-PROIECT.md` (doar Grep), `delegari/jurnal-delegari.md`.
- `.claude/agents-retrase/*` (retrase; doar Grep).
- Motiv: volumul (nu am putut citi tot în această rulare). Consecință: pot exista alte locuri cu reguli despre text pe slide, caption, public, Canva, statistici sau «ultimul control» în fișierele de mai sus, pe care nu le-am văzut. **Lista fișierelor de actualizat din acest raport nu e exhaustivă.** Nu am citit nimic din `outputs/` (inclusiv `log.md`): datele despre postări (0 salvări, 0 comentarii) sunt cele din `content_strategy.md` și `STARE.md`.

---

## Constatările pe grupe (fișa, 2.12)

### 1. Confirmate direct în sursă
- `09` rd. 3 se declară «nu e încă direcția în vigoare»; rd. 6 = TikTok, ~920, «Andreea | Beauty Insights»; rd. 8 «fără diacritice»; rd. 16–20, 27–28, 31 (conținutul regulilor).
- `verificare.md` rd. 57 «Diacritice corecte»; `tone_of_voice.md` rd. 39 întrebarea poate fi «nicăieri»; GRESELI rd. 13 (fără limită de cuvinte); `identitate_vizuala.md` rd. 24; `reguli_imagini.md` rd. 60; `preferinte.md` rd. 1235–1236, 1572–1575, 1583, 1589–1594; `unelte.md` rd. 14, 31; `CLAUDE.md` rd. 143, 145 (ultimul control); skill `editor-carusel` rd. 21, 25, 36, 62.
- «766» nu apare în nicio sursă a repo-ului citită (căutare în tot repo-ul, fără `audit/`; rezultatul a fost marcat de unealtă ca posibil incomplet, dar fișierele de reguli și `context/` au fost acoperite); 840 IG (`01` rd. 13), 914 TikTok (`brand.md` rd. 51), ~920 TikTok (`09` rd. 6).
- Nicio listă de citit obligatorie nu include `audit/` sau `delegari/` (căutare în toate fișierele de reguli și fișele din `.claude/agents/`).
- «Caption-ul nu repetă slide-urile» există deja: GRESELI rd. 28; `tone_of_voice.md` rd. 41.

### 2. Neconfirmate
- Că analiza «din exterior» (sursa schimbărilor) există în repo: nu e salvată; nu am putut-o consulta. Precedent: `preferinte.md` rd. 1596 (08.12) a notat că textele dintr-o «părere lipită de la alt asistent» «NU sunt temei» pentru fapte neverificate. Aici ea cere explicit schimbările, deci decizia e a ei; faptele din analiză (766, «Instagram») rămân neverificate.
- Că restul fișierelor necitite (secțiunea C) nu conțin alte conflicte.
- Dacă «TikTok Studio»/Insights oferă pe fiecare postare exact cele 4 metrici (Views, Likes, Saves, Comments): nu am capturi pe acest punct în fișierele citite; `beauty-editorial-strategy-v2.0.md` rd. 423 (ciornă, necitită integral) pune întrebarea.

### 3. Ipoteze
- Intenția «comunitate» (cererea) = «oameni care comentează și revin» (`09` rd. 16) și nu înlocuiește ordinea KPI din 14.11.
- «Doar beauty» exclude postările personale din Beauty Diaries (altfel `content_strategy.md` rd. 15 se bate). [Ipoteză; răspuns la Întrebarea 2.3.]
- «Format» din bucla de date = carusel / poză / reel / stories (cel mai probabil); neconfirmat.
- Lanțul propus în 4b-4 (auditor pe text → imagini → `verificator-imagini` → editor) respectă fluxul actual; neconfirmat de ea.

### 4. Decizii care îi aparțin Andreei
Toate întrebările 1.1–5.3 de mai sus; în plus: data intrării în vigoare (2.5); dacă 766 intră în vreo regulă (2.4); cele 4 conflicte marcate BLOCANT mai jos (cele 2.6, 2.1/C4, C5, C13/2.4, 3b-1, 4b-4 în varianta cu editorul înaintea imaginilor).

---

## BLOCANT — rezumat (pentru orchestrator)
1. **BLOCANT — CONFLICT REGULI: obiectiv «comunitate» (cererea/09, 07.12) vs «like-uri pe primul loc» (`preferinte.md` 07.12, `STARE.md` rd. 13) vs ordinea KPI 14.11 (profil rd. 22).** Flux afectat: schimbarea 2.
2. **BLOCANT — CONFLICT REGULI: «Instagram @andreea.sandu22, 766 urmăritori» (cerere 09.12) vs `09` rd. 6 (TikTok, ~920) vs `preferinte.md` rd. 1572 (07.12: «doar TikTok»).** Flux afectat: schimbările 2, 3, 4 (editorul citește TikTok întâi, skill rd. 21).
3. **BLOCANT — CONFLICT REGULI (dacă intră tot `09`): «Romana, fara diacritice» (`09` rd. 8) vs «Diacritice corecte» (`verificare.md` rd. 57; GRESELI 23; decizia 07.12, `preferinte.md` rd. 1575).** Flux afectat: toate textele de pe imagini.
4. **BLOCANT — CONFLICT REGULI: «fiecare postare are o întrebare» (`09` rd. 20) vs «întrebarea poate lipsi, alege directorul» (`tone_of_voice.md` rd. 39) vs «îndemn + întrebare la carusele» (`preferinte.md` rd. 1589–1593).** Flux afectat: schimbarea 2 și 4.
5. **BLOCANT — CONFLICT REGULI: «3 postări la rând cu 0/0 → nu mai repeți formatul» (cerere) vs «corelație [H] până la ≥3 postări cu același tipar» (`director_marketing.md` rd. 53) vs «compară pe cel puțin o săptămână» (`09` rd. 28).** Flux afectat: schimbarea 3. Plus întrebările 3.1–3.5 fără răspuns.
6. **BLOCANT — CONFLICT REGULI (doar în varianta «editorul înaintea imaginilor» sau «NU TRAGE blochează»): «editor-carusel = ultima verificare» vs «`auditor-copywriting` = ULTIMUL control înainte de Andreea» (`CLAUDE.md` rd. 143, 145; GRESELI rd. 17–18) și «verdict consultativ» (skill rd. 36).** În varianta lanțului din 4b-4 (editor după imagini, doar consultativ) nu e BLOCANT: fișierele vechi se actualizează.
7. **BLOCANT (neacoperit de ea): data intrării în vigoare** (acum vs după 13.12, `preferinte.md` rd. 1575, 1594; `STARE.md` rd. 9).

Conflicte NE-BLOCANT (fișier vechi de actualizat după aprobare, fișa 3.6): «doar 4 surse» vs 14.11 (1c-1); «doar beauty» vs postări personale (C2); «fără PR» (C3, dacă intră tot `09`); Canva vs 19.11 (4b-1); «max 2 rânduri» și «scurtează» vs GRESELI 7 (4b-3, 5b-1).

## Reguli verificate
- ✓ Nu am modificat nicio regulă; am scris doar `content_agent/audit/2026-12-09-cinci-schimbari-analiza-exterioara.md`.
- ✓ N-am atins `outputs/` și n-am citit conținut din `outputs/`.
- ✓ Fiecare conflict are cele două citate cu fișier:rând și o corectură propusă (sau o întrebare când corectura cere decizia ei).
- ✓ BLOCANT marcat doar între reguli la fel de noi sau neacoperite (fișa, 3.6); restul trecute ca «fișier vechi de actualizat».
- ✓ Constatările separate în 4 grupe; evidența A/B/C.
- ✗ **Verificare completă: NU.** Secțiunea C (necitite): NEVERIFICAT; fără verdict CURAT.
- ✓ Nu am rezolvat eu niciun conflict între reguli scrise.
- ✓ Regula 22 / caption: dublură semnalată, fără text nou.
- ✓ Regula «Dezvoltarea observațiilor»: nu se aplică fișei mele (fișa 3.8).
- ✓ Pasul 0 (tip → surse): nu l-am văzut atins de cele 5 schimbări; `09` rd. 11–12 («Nu spune despre Andreea lucruri care nu vin din ce a spus ea») se discută la C7.
- Nu se aplică: git, publicare (nu le-am făcut).
