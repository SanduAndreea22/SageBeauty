# Comparația 42: `.claude/agents/verificator-imagini.md` cu abordarea nouă (19.11.2026)

Cerere: `delegari/cereri/2026-11-19-0100-auditor-reguli-comparatie-42-verificator-imagini.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă (`context/abordare-noua/00–06` + deciziile din `preferinte.md` 14.11 încoace). Rândurile fără fișier sunt din fișa auditată (99 de rânduri). Nu am modificat nicio regulă și nu am atins `outputs/`. Agenții retrași nu au fost verificați.

**Verdict: CONFLICTE (2 contradicții). Fără BLOCANT** (în ambele, abordarea nouă și deciziile 14.11+ câștigă, fișa se actualizează). Verificare completă doar pentru fișierul nr. 42; vezi D pentru ce nu s-a citit.

## A. Contradicții cu abordarea nouă (confirmate direct în sursă)

**1. «La diferență câștigă fișierul-sursă» și BLOCANT de conflict, fără excepția 14.11 (punctul a)**
- Fișa rd. 7: «La diferență câștigă fișierul-sursă.»; rd. 32: «Conflict nerezolvabil: pui o linie „BLOCANT — CONFLICT REGULI: …” în rezultat; orchestratorul oprește etapa și i-o arată Andreei. Nu alegi singur între două reguli care se contrazic.»
- Câștigă: `abordare-noua/00-CITESTE-ma.md` rd. 5 («Unde un fișier vechi spune altceva decât acest folder ... câștigă acest folder»); `GRESELI-CARE-NU-SE-REPETA.md` rd. 3 (excepția 14.11: se anunță doar conflictele între reguli la fel de noi sau neacoperite); `preferinte.md` rd. 1144, 1159, 1168 (aceeași excepție aplicată la fișele 30–41).
- Text propus (`verificator-imagini.md`):
  - rd. 7, ultima propoziție: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+ din `preferinte.md`, care câștigă.»
  - rd. 32, la sfârșit: «Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea.»

**2. Lista de citit: nicio trimitere la `abordare-noua/01`–`06` (punctul b)**
- Fișa rd. 7: «Citește întâi, integral: GRESELI..., content_agent/context/abordare-noua/00-CITESTE-ma.md, REGULI-COMUNE.md ...»; lista «Obligatoriu, integral» (rd. 62–68) nu pomenește folderul; rd. 70: «Restul din `CLAUDE.md` și `verificare.md` nu îl citești.»
- Câștigă: `REGULI-COMUNE.md` rd. 3 și §4 (`00` plus `01`–`06` înainte de orice conținut sau plan); `abordare-noua/00` rd. 3 («Se citesc înainte de orice conținut sau plan»); `preferinte.md` rd. 1057, 1066, 1144–1174 (aplicat la fișele 30–41).
- Text propus (lista «Obligatoriu, integral», după `content_agent/REGULI-COMUNE.md`): «`content_agent/context/abordare-noua/00`, apoi `03` (direcția vizuală pe rubrici) și `04` (recunoaștere, fața ei); `01`, `02`, `05`, `06` doar dacă imaginile verificate le ating (selectiv, ca la `research`)».
- Decizie a Andreei: integral (ca fișele 30–39) sau selectiv (ca fișele 40–41). Textul propus urmează varianta selectivă aprobată la 40–41.

## B. Fără acoperire în cuvintele ei (propus; nu sunt contradicții, decide Andreea)
- **Pozele reale făcute de ea (swatch-uri), postate în plan (punctul e):** fișa vorbește doar de «imagine generată» (rd. 12, 35, 36); rd. 35 («Dacă imaginea sau poza reală lipsește ... NU dai verdict „BUN”») și rd. 55 («Nu spui „bun” fără comparația cu poza reală») nu spun ce faci când imaginea postată ESTE poza reală (`reguli_imagini.md` §1: se postează ca atare; `abordare-noua/01` §7). Nu contrazice abordarea nouă, dar poate duce la NEVERIFICAT fără ieșire. Propus (dacă ea vrea): o regulă scurtă, ex. «Poza reală făcută de ea, postată ca atare (§1), nu se compară cu un prompt; verifici doar ce text/adaos apare pe ea, dacă există». Formularea exactă nu e în cuvintele ei: nu o inventez.
- **Fața ei (punctul f):** rd. 41: «spui doar ce vezi comparabil (păr, ochi, culori)». `abordare-noua/04` rd. 12–13: trăsăturile rămân fidele; machiajul, expresiile, unghiurile, scenele pot varia; unele postări sunt doar despre produs. Fișa nu o contrazice (nu respinge variația), dar nu spune că variația de machiaj/expresie/scenă nu e diferență. Propus (opțional): «trăsăturile (nu machiajul, expresia, unghiul sau scena, care pot varia)».
- **Studio (imagini AI, etichete native), Reels (colaj 5×3), Stories (fundal 9:16), scene de aplicare/swatch/texturi generate:** fișa vorbește doar de «slide» cu produse numărate (rd. 12, 19, 45) și nu le menționează. `reguli_imagini.md` §2B2 și §2 (Studio) le acoperă pentru prompturi, nu pentru verificare; `preferinte.md` rd. 792, 802. Nu e contradicție; lipsă de acoperire. Decide Andreea dacă verificarea lor se scrie în fișă (în special colajul de 15 casete la Reels).
- **Pasul 0 (rd. 28–31):** enumeră EDUCAȚIONAL, «X vs Y», EXPERIENȚĂ/MIXT; STUDIO lipsește (`CLAUDE.md`, «Selecția informațiilor», pct. 7; `preferinte.md` rd. 1177 pentru fișa 41). Doar lipsă, fără contradicție.
- Nu am găsit adnotări istorice despre agenți retrași, etichete vechi (A12, N4, N2, E7, A4 etc.) sau trimiteri la Threads/Canva/Story/piloni: 0 apariții în fișă (Grep).

## C. Verificate, fără contradicție
- (c) Planul pe pauză: fișa nu pomenește plan, brief sau «item din plan»; primește de la orchestrator imaginile, pozele reale, fișierul de conținut și decupajele (rd. 72–76). Nimic de aliniat.
- (e) Produse reale la orice tip: rd. 29 (EDUCAȚIONAL, «Andreea, 12.11/14.11», compari cu poza reală), rd. 12, rd. 42 ✓ cu `reguli_imagini.md` §5b și `preferinte.md` rd. 727, 832. «Andreea nu face poze»: 0 apariții. Poza lipsă: fișa spune doar că lipsa pozei reale blochează «BUN» (rd. 35, 55), fără a propune poza ca rezervă (rd. 54) ✓ (§4, §5b).
- (g) Textul pe imagini: litera cu litera, diacritice, decupaje ≥2x, «NEVERIFICAT ≠ BUN» (rd. 37–38, 45, 97–98) ✓ cu `reguli_imagini.md` §5 și GRESELI 23–24. Limba română nu e contrazisă (rd. 20 compară cu textul din conținut).
- (h) Stilul/lumina după rubrică, paleta: nu sunt în rolul verificatorului; fundalul = aceeași suprafață pe set, nimic în plus (rd. 40) ✓ cu `reguli_imagini.md` §2C și `abordare-noua/04` (nu contrazice recognoscibilitatea).
- (i) Prețuri pe imagini: fișa nu le pomenește; «nimic în plus pe imagine» (rd. 40) nu contrazice `preferinte.md` rd. 907.
- (j) Registrul de haine: nu e în fișă (îl face orchestratorul, `preferinte.md` rd. 1029); rd. 41 nu verifică haine ✓.
- (k) A doua generare → BLOCANT (imagini): rd. 91 («spui clar și o dată ce rămâne greșit ... decide Andreea») și rd. 89 («orice BLOCANT») ✓ cu `reguli_imagini.md` §4 și `CLAUDE.md`; excepția 14.11 nu se aplică imaginilor (nu sunt conflict între reguli), deci nu am propus-o aici.
- (l) Trimiteri vechi: «## 4. Poza / portret» și «## Imagini generate» există în `verificare.md` (rd. 160, 216); «## Rapoarte de verificare și executanți» în `orchestrator.md` (rd. 59); `reguli_imagini.md` §2, §3, §4, §5 există; `CLAUDE.md`, «Selecția informațiilor», pct. 6 există. Numele raportului `<nume-continut>.imagini.md` în `outputs/<tip>/_verificari/` corespunde `orchestrator.md` rd. 60. Nicio regulă ștearsă la 17.11 nu e citată.
- Pasul 0 (rd. 28–31): EDUCAȚIONAL cu produse reale, «X vs Y» ca EXPERIENȚĂ/MIXT: ✓ cu `CLAUDE.md` pct. 6 și `reguli_imagini.md` §5b.

## D. Evidența citirii
- **Citite integral:** cererea; `.claude/agents/verificator-imagini.md` (99 rd.); `abordare-noua/00`–`06`; `context/reguli_imagini.md` (65 rd.); `context/preferinte.md` rd. 708–1177 (de la prima intrare din 14.11 până la sfârșitul fișierului, fără goluri; fișierul nu conține intrări din 19.11); `audit/comparatie-41-verificator-fapte.md` (model de raport). `content_agent/CLAUDE.md` a fost primit în context (integral); numerele de rând din el nu sunt verificate pe fișier.
- **Citite parțial:** `verificare.md` rd. 160–175 și 216–218 (§4 și «Imagini generate»), plus titlurile `##` (Grep); `orchestrator.md` rd. 59–63 și titlurile `##` (Grep).
- **Necitite:** `preferinte.md` rd. 1–707 (anterior 14.11); `GRESELI-CARE-NU-SE-REPETA.md` și `REGULI-COMUNE.md` (nu s-au redeschis; citate prin raportul 41 și `preferinte.md` rd. 1062–1066; NEVERIFICAT pe fișier); `audit/lista-comparatie-abordare-noua.md` (nr. 42 stabilit din cerere); `identitate_vizuala.md`, profilul strategic, `knowledge/poze/` (comparația e doar cu abordarea nouă). NEVERIFICAT: dacă alte fișiere repetă formulările fișei nr. 42.

## E. Constatările pe grupe
- **Confirmate direct în sursă:** A1 (rd. 7 și 32 fără excepție), A2 (lista rd. 62–68 fără `01`–`06`), lipsa din B (fișa nu pomenește poze reale făcute de ea, Reels/Stories/Studio, STUDIO în Pasul 0), 0 apariții de etichete vechi.
- **Neconfirmate:** numerele de rând din `content_agent/CLAUDE.md`, `GRESELI` și `REGULI-COMUNE.md` (nedeschise ca fișiere).
- **Ipoteze:** că rd. 35/55 ar bloca verificarea unei poze reale postate ca atare (fișa nu o spune explicit; interpretare).
- **Decizii care îi aparțin Andreei:** citire integrală sau selectivă a `01`–`06` (A2); dacă se adaugă regula pentru pozele reale făcute de ea, pentru Reels/Stories/Studio și precizarea de la fața ei (B). A1 urmează deciziile ei deja luate (14.11, `preferinte.md` rd. 1144).

## F. Reguli verificate
- ✗ «Câștigă fișierul-sursă» / BLOCANT cu excepția 14.11 (A1: rd. 7, 32)
- ✗ Lista de citit fără `abordare-noua/01`–`06` (A2)
- ✓ Planul pe pauză; fără brief/item din plan în fișă
- ✓ Produse reale la orice tip, fără «Andreea nu face poze»; poza reală nu e propusă ca rezervă
- ✓ Text pe imagini: litera cu litera, ≥2x, NEVERIFICAT ≠ BUN
- ✓ A doua generare: spui o dată ce rămâne greșit, decide Andreea (imagini, fără excepția 14.11)
- ✓ Fundal/set coerent; nimic în plus pe imagine
- ✓ Trimiteri la secțiuni existente (`verificare.md`, `orchestrator.md`, `reguli_imagini.md`, `CLAUDE.md`); fără etichete vechi și agenți retrași
- Nu se aplică: rubricile și stilul (nu sunt în rolul verificatorului), registrul de haine, prețurile, paleta, analiza de duminică, ritmul

Verificări: nicio regulă modificată; nu am atins `outputs/`; am scris doar în `content_agent/audit/`.
