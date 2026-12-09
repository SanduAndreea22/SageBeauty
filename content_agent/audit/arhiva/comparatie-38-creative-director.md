# Comparația 38: `.claude/agents/creative-director.md` cu abordarea nouă (18.11.2026)

Cerere: `delegari/cereri/2026-11-18-2100-auditor-reguli-comparatie-38-creative-director.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă. Nu am modificat nicio regulă și nu am atins `outputs/`.

**Verdict: CONFLICTE (3 contradicții). Fără BLOCANT** (toate trei: abordarea nouă / deciziile 14.11+ câștigă, fișa se actualizează).

## A. Contradicții cu abordarea nouă

**1. «La diferență câștigă fișierul-sursă» fără excepția din 14.11 (punctul a)**
- Fișa, rd. 7: «Sursa de adevăr pentru regulile seriei: content_agent/prompts/studio_campanie.md. La diferență câștigă fișierul-sursă.»
- Fișa, rd. 39: «Dacă două reguli se bat cap în cap, nu alegi: «BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>».»
- Câștigă: `abordare-noua/00-CITESTE-ma.md` rd. 5 («Unde un fișier vechi spune altceva decât acest folder ... câștigă acest folder») + `GRESELI-CARE-NU-SE-REPETA.md` rd. 3 (excepția 14.11: câștigă abordarea nouă fără anunț; se anunță doar conflictele între reguli la fel de noi sau neacoperite) + `preferinte.md` rd. 1050–1051, 1144 («Excepția la „câștigă fișierul-sursă” se aplică și celorlalte fișe»).
- Corectură propusă (în `creative-director.md`, formule din fișele aliniate):
  - rd. 7, ultima propoziție: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+ din `preferinte.md`, care câștigă.»
  - rd. 39: «Dacă două reguli se bat cap în cap, nu alegi: «BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>». Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea.»
  - rd. 28, ultima propoziție («un conflict de reguli îl marchezi BLOCANT»): aceeași excepție prin trimitere la rd. 39.

**2. Lista de citit fără `abordare-noua/01`–`06` (punctul b)**
- Fișa, rd. 7: «Citește întâi, integral: GRESELI ..., content_agent/context/abordare-noua/00-CITESTE-ma.md, content_agent/REGULI-COMUNE.md ... și această fișă». Rd. 31 («Citești:») nu cuprinde nici `01`–`05`, nici `06` (brieful Studio).
- Câștigă: `abordare-noua/00` rd. 3 («Se citesc înainte de orice conținut sau plan (directorul și toți agenții)»); `REGULI-COMUNE.md` rd. 3 și §4 rd. 24 (`01`–`06` înainte de orice conținut sau plan, de director și executanți); `preferinte.md` rd. 1057 (lista de citit cu `01`–`06`, aplicată la `CLAUDE.md`) și rd. 1144 (aplicată la fișele deja comparate).
- Corectură propusă: rd. 31, la «Citești:» se adaugă `content_agent/context/abordare-noua/01`–`06` (în special `04` recognoscibilitate și `06` brieful seriei Studio), ca în `agent-carusel.md`.

**3. Rubrica Studio lipsește din Pasul 0 al fișei (punctul c)**
- Fișa, rd. 16: «Pasul 0 (`TIP: STUDIO`, Fișa de surse)»; rd. 33 (Scrii): lista conținutului din `concepte.md` nu cuprinde rubrica. Nicăieri în fișă nu apare «RUBRICA».
- Câștigă: `REGULI-COMUNE.md` rd. 39 («RUBRICA o propune `creative-director` din cele 5 rubrici») și rd. 41; `preferinte.md` rd. 979 (D3: Studio are rubrică) și rd. 982 (AS5: rubrica la Studio o propune `creative-director`); `abordare-noua/00` rd. 7 și `02` (numele exacte; rubrica nu e tip și nu e format).
- Corectură propusă (în `creative-director.md`):
  - rd. 16 (Rularea 1) după «Fișa de surse»: «cu RUBRICA propusă din cele 5 (numele exacte: `context/abordare-noua/02-rubrici-editoriale.md`; ea spune ce serie e postarea, nu tipul și nu formatul)».
  - rd. 33: la început, «Fișa de surse (TIP: STUDIO, surse folosite/excluse, RUBRICA)».
  - rd. 36, în lista de verificări de la «Validarea»: «rubrica e una din cele 5, cu numele exact?».

## B. Lipsă sau fără acoperire în cuvintele ei (propuse spre decizie, nu contradicții)

- **Pauza planului (punctul d).** Fișa nu spune că, cât planul e pe pauză, Studio pornește doar la cererea ei explicită (`studio_campanie.md` rd. 23 și 73; `CLAUDE.md`, «Calendar/plan»; `preferinte.md` rd. 744). Rd. 16 («Poți propune și direcții sezoniere») și rd. 27 («propunerile sezoniere merg la orchestrator (→ `director-marketing`)») nu sunt în conflict direct, dar fără clauză un agent ar putea ghici că propunerile intră în plan. Propus: la rd. 27, adăugat «Cât planul e pe pauză (Andreea, 14.11), pornești doar la cererea ei explicită; propunerile sezoniere rămân în fișierul tău, nu intră în plan.» Frontmatter «item din plan»: nu există în fișă (nimic de șters).
- **Trăsăturile ei fidele (punctul g).** Fișa nu pomenește fața; vizualul îl decide `visual-designer`. Opțional, la rd. 24 sau rd. 13: «Dacă fața ei apare, trăsăturile rămân fidele (`identitate_vizuala.md`, regula 7)». Nu e contradicție; ține de `visual-designer`.
- **Recognoscibilitatea (punctul j, D1).** Fișa cere vizual «neașteptat» (rd. 17, 33). `abordare-noua/04` cere recognoscibilitate, dar Studio e exceptat prin D1 (`preferinte.md` rd. 979; `identitate_vizuala.md` regula 8). Nicio modificare necesară.

## C. Verificate, fără contradicție cu abordarea nouă
- (e) Adnotări istorice despre agenți retrași: nu există în fișă.
- (f) Panorama: fișa nu fixează «3 slide-uri» (o lasă lui `visual-designer`, rd. 13).
- (h) Metricile probei și hashtag-urile: absente din fișă. Imaginile AI: rd. 24 «fără mențiuni AI în texte», conform `studio_campanie.md` Limite pct. 3.
- (i) Trimiteri vechi (E7, N2, A4), reguli șterse la 17.11, «categoria/unghiul», «Andreea nu face poze», rubrici ca axe separate de tip/format: absente. «Unghi» în fișă (rd. 16, 17) înseamnă unghiul creativ al campaniei, nu «categoria».
- (j) Povești imaginare la Studio (D4): rd. 11 și 23 corespund deciziei ei din 12.11, păstrate prin `preferinte.md` rd. 979. Nu se șterge nimic.
- Poza de referință lipsă (rd. 22: «nu ceri poza la Andreea») e în ordine: Studio neschimbat (`preferinte.md` rd. 871).

## D. Evidența surselor
- **Citite integral:** cererea; `.claude/agents/creative-director.md` (44 rd.); `GRESELI-CARE-NU-SE-REPETA.md` (30 rd.); `abordare-noua/00`–`06`; `REGULI-COMUNE.md`; `prompts/studio_campanie.md`; `context/identitate_vizuala.md`; `context/preferinte.md` rd. 700–1165 (de la prima intrare din 14.11, rd. 708, până la ultimul rând al fișierului, fără goluri).
- **Primit în context, nu deschis ca fișier:** `content_agent/CLAUDE.md` (text dat în contextul sesiunii); trimiterile la rândurile lui sunt luate din `preferinte.md`, nu verificate pe fișier.
- **Necitite (nu țin de comparație):** `preferinte.md` rd. 1–699 (anterior 14.11); `orchestrator.md`, `verificare.md`, `unelte.md`, profilul strategic, restul prompturilor și fișelor, `context/` fără `identitate_vizuala.md` (comparație pe un singur fișier, conform cererii). Pentru comparația 38 nu a fost nevoie de ele; nu declar verificat nimic în afara fișierului nr. 38.

## E. Constatările pe grupe
- **Confirmate direct în sursă:** A1, A2, A3 (citate cu rând din ambele părți); B, pauza (lipsa clauzei confirmată prin căutare în fișă).
- **Neconfirmate:** numerele de rând din `content_agent/CLAUDE.md` (nu l-am deschis ca fișier).
- **Ipoteze:** B, trăsăturile fidele (utilă, nu cerută de ea); B, propunerile sezoniere în pauză (interpretarea mea a pauzei).
- **Decizii care îi aparțin Andreei:** dacă se adaugă clauza de pauză și linia despre fața ei (B); celelalte corecturi (A1–A3) urmează deciziile ei deja luate.

## F. Reguli verificate
- ✗ «Câștigă fișierul-sursă» / BLOCANT cu excepția 14.11 (A1)
- ✗ Lista de citit cu `abordare-noua/01`–`06` (A2)
- ✗ RUBRICA propusă de `creative-director` (A3)
- ✓ Doar produse reale din repo, fără poză = alt produs
- ✓ Povești imaginare la Studio (D4), cu limitele din autenticitate
- ✓ Fără logo/slogan/mențiuni AI; nume de marcă permise
- ✓ Copertă aleasă de `creative-director`; fără calendar
- ✓ Numărul de slide-uri fără minim/maxim
- ✓ Fără piloni, «categoria», Threads, agenți retrași, E7/N2/A4
- Nu se aplică: metrici ale probei, hashtag-uri, panoramă, trăsături (ținta lui `visual-designer`/`agent-carusel`)

Verificări: nicio regulă modificată; nu am atins `outputs/`; am scris doar în `content_agent/audit/`.
