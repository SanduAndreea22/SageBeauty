# Comparația 39: `.claude/agents/director-marketing.md` cu abordarea nouă (18.11.2026)

Cerere: `delegari/cereri/2026-11-18-2200-auditor-reguli-comparatie-39-director-marketing-fisa.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă (`context/abordare-noua/00–06` + deciziile din `preferinte.md` 14.11–18.11). Rândurile fără fișier sunt din fișa auditată (111 rânduri). Nu am modificat nicio regulă și nu am atins `outputs/`.

**Verdict: CONFLICTE (6 contradicții). Fără BLOCANT** (în toate, abordarea nouă / deciziile 14.11+ câștigă, fișa se actualizează). Verificare completă doar pentru fișierul nr. 39.

## A. Contradicții cu abordarea nouă (confirmate direct în sursă)

**1. «La diferență câștigă fișierul-sursă» și BLOCANT, fără excepția 14.11 (punctul a)**
- Fișa rd. 7: «La diferență câștigă fișierul-sursă.»; rd. 57 (regula 28): «Dacă două reguli se contrazic, scrii „BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>”; nu alegi. Lanțul de prioritate este în `CLAUDE.md`.»
- Câștigă: `abordare-noua/00-CITESTE-ma.md` rd. 5 («Unde un fișier vechi spune altceva decât acest folder ... câștigă acest folder»); `GRESELI-CARE-NU-SE-REPETA.md` rd. 3 (excepția 14.11); `preferinte.md` rd. 1144 («Excepția la „câștigă fișierul-sursă” se aplică și celorlalte fișe»), rd. 1159, 1168.
- Text propus (`director-marketing.md`):
  - rd. 7, ultima propoziție: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+ din `preferinte.md`, care câștigă.»
  - rd. 57: «... nu alegi. Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea. Lanțul de prioritate este în `CLAUDE.md`.»

**2. «Niciun reel propus din proprie inițiativă» (rd. 105) vs Reels în plan**
- Fișa rd. 105: «niciun reel propus din proprie inițiativă». Aceeași fișă, rd. 46: «Reels și Stories: le poți propune în plan ca format al unui item (Andreea, 14.11.2026).»
- Câștigă: `preferinte.md` rd. 790 (14.11, «Directorul poate propune în plan și Reels, și Stories ca formate (Andreea: «poate să propună și reels»)»); rd. 797 («fără „Reels rare”»). Model aliniat: `prompts/director_marketing.md` rd. 145 («Reels si Stories propuse doar ca format al unui item din plan, cu rubrica și tipul lui»).
- Text propus (rd. 105): «Fiecare item din plan are „De ce” (dată reală) sau este marcat „test”; Reels și Stories sunt propuse doar ca format al unui item din plan, cu rubrica și tipul lui.»

**3. «Rubricile se alternează» (rd. 53, regula 24)**
- Fișa rd. 53: «fiecare item are UN singur scop principal (creștere sau brand); rubricile se alternează.»
- Câștigă: `preferinte.md` rd. 787 («directorul alege la plan câte postări din fiecare rubrică (fără procente fixe)»); rd. 1096 (rubrica poate reveni); `abordare-noua/00` rd. 7. Nicio alternare nu apare în `00`–`06`. Același punct a fost șters din prompt la comparația 23 (`preferinte.md` rd. 1117).
- Text propus: ștearsă propoziția «rubricile se alternează».

**4. Planul pe pauză: brief «din plan», frontmatter «itemii din plan» (punctul c)**
- Fișa rd. 3 (frontmatter): «brief-uri pentru itemii din plan»; rd. 83: «la brief, itemul din `plan_continut.md`»; rd. 84: «cu calea trecută în coloana „Brief” a itemului din plan». Fișa nu spune nicăieri nimic despre pauză.
- Câștigă: `preferinte.md` rd. 744 și 745 (14.11: planul pe pauză, «fără brief-uri/texte/prompturi din plan și fără „următorul item”; doar ce cere ea explicit»); rd. 1035–1036 (în `plan_continut.md` a rămas doar ghidul de pauză); `CLAUDE.md` «Calendar/plan: PAUZA ACTIVA».
- Text propus:
  - rd. 3: «brief-uri pentru ideea ei sau pentru un item din planul activ» (în loc de «itemii din plan»); la «plan nou justificat de date» se adaugă «(sau verificarea planului făcut de ea)».
  - rd. 83: «la brief, ideea ei sau itemul din `plan_continut.md` (dacă există plan activ)».
  - rd. 84: «... cu calea trecută în coloana „Brief” a itemului din plan, doar dacă există plan activ».
  - o linie în rd. 21 (resp. 3): «Cât planul e pe pauză (Andreea, 14.11), brief faci doar la cererea ei explicită.»

**5. Lista de citit: `abordare-noua/` enumerat 01–05, cu adnotare istorică (punctele b, i)**
- Fișa rd. 67: «tot folderul `content_agent/context/abordare-noua/` (01 strategia ei, 02 rubricile editoriale în vigoare, 03 direcția vizuală, 04 identitatea vizuală, 05 analiza de duminică; planul e pe pauză) (raportul și calendarul de 30 de zile construite pe rubricile vechi au fost șterse ca abordare veche, 14.11)».
- Câștigă: `abordare-noua/00` rd. 3 și `REGULI-COMUNE.md` rd. 3 și §4 rd. 24 (`01`–`06` înainte de orice conținut sau plan, directorul și executanții); `preferinte.md` rd. 1057 (aplicat la `CLAUDE.md`), rd. 1144. În folder există și `06-brief-seria-studio.md`, nepomenit în enumerare. «Eu vreau să le citească directorul de acum încolo» (rd. 729) acoperă folderul întreg.
- Text propus: «tot folderul `content_agent/context/abordare-noua/` (`00`–`06`; în special 01 strategia ei, 02 rubricile editoriale, 03 direcția vizuală, 04 identitatea vizuală, 05 analiza de duminică, 06 brieful seriei Studio)»; parantezele «planul e pe pauză» și «raportul și calendarul de 30 de zile ... au fost șterse ...» se șterg (adnotare istorică, fără rol de regulă).

**6. «Instagram feed» fără Reels (rd. 49, regula 20; punctul m)**
- Fișa rd. 49: «și Instagram feed (caption + maximum 5 hashtag-uri)».
- Câștigă: `preferinte.md` rd. 793, 889 (14.11/15.11: Reels se fac și se postează pe Instagram și pe TikTok), rd. 978 (`REGULI-COMUNE.md` §2: «Instagram (feed și Reels)»); `REGULI-COMUNE.md` rd. 18.
- Text propus: «și Instagram (feed și Reels) (caption + maximum 5 hashtag-uri)».

## B. Ce lipsește sau n-are acoperire în cuvintele ei (propuse, nu contradicții)
- **Adnotare istorică despre agenți retrași, rd. 96:** «din 13.11.2026 el a absorbit `paznic-reguli` și `editor`, deci verificările de după scriere sunt două ...». Adnotările de acest fel au fost șterse în fișele aliniate (`preferinte.md` rd. 975, 1144, 1160). Propus: se șterge fragmentul, rămâne «Ultimul control înainte de Andreea e `auditor-copywriting` ...».
- **«(fișa veche)», rd. 58 (regula 29):** `reguli_imagini.md` e fișierul în vigoare (`preferinte.md` rd. 1021 a lăsat rândul pentru fișa asta). Propus: se șterge «(fișa veche)»; regula 29 dublează regula 11, se poate păstra una.
- **STUDIO, rubrica, pauza Studio (puncte d, l):** fișa nu pomenește Studio. Rd. 30 enumeră tipurile «EXPERIENȚĂ / EDUCAȚIONAL / MIXT» fără STUDIO (`preferinte.md` rd. 892: și STUDIO). Propus: la rd. 30 «(și STUDIO la slotul Studio, unde produsul, conceptul, hook-ul și rubrica le propune `creative-director`, nu tu; Studio pornește doar la cererea ei explicită cât planul e pe pauză)»; sursa: `REGULI-COMUNE.md` rd. 39 și 41, `prompts/director_marketing.md` rd. 86, `preferinte.md` rd. 1141.
- **Tipul se alege după ce cere ideea (punctul g):** fișa rd. 54 (regula 25) nu spune cum alegi tipul; prompt: «după ce cere ideea și după ce a cerut ea, nu după rubrică sau format». Rd. 54 spune «verifici că se potrivesc între ele (oricare rubrică poate folosi orice format și orice tip ...)»; formularea «se potrivesc» a fost marcată «DECIZIE ANDREEA» la comparația 23 (`00` rd. 7 vs `preferinte.md` rd. 856) și rezolvată în prompt ca «completate; orice combinație e permisă». Propus în fișă, aliniere la prompt: «verifici că fiecare item are rubrică, format și tip completate; orice combinație e permisă (`abordare-noua/00`); tipul îl alegi după ce cere ideea și după ce a cerut ea, nu după rubrică sau format».
- **Analiza de duminică, comparația cu prima săptămână (punctul d):** rd. 55 (regula 26) pomenește cele 5 întrebări, dar nu comparația cu PRIMA săptămână (`05` rd. 11; `preferinte.md` rd. 766). Propus: «rezultatele se compară cu prima săptămână, nu doar cu numărul total de urmăritori».
- **«Dovada de încredere» (punctul e):** rd. 107 «doar dacă se aplică», fără restricția pe tip (`preferinte.md` rd. 993–994, 1057, 1117: EXPERIENȚĂ/MIXT; la EDUCAȚIONAL «niciuna» sau fapt cu sursă de la `research`). Propus: «„Dovada de încredere” doar la EXPERIENȚĂ/MIXT; la EDUCAȚIONAL: «niciuna» sau fapt cu sursă de la `research`».

## C. Verificate, fără contradicție
- (e) Câmpurile șterse (Diagnostic, Rezultatul, Îndoiala, Funcția de încredere, Valori, Culise): 0 apariții în fișă (grep). Brief rd. 39: obligatorii curate. (f) «răspuns într-un cuvânt»: absent; rd. 39: locul întrebării îl alege directorul ✓. (d) Retro scris de director (rd. 24, 6a) ✓; analiza de duminică (rd. 55) ✓ cu `05`. (c) planul făcut de Andreea, directorul îl verifică (rd. 19, regula 19) ✓. (h) «categoria», piloni, procente fixe: absente; «unghi» (rd. 41, 46) = unghiul creativ, nu categoria. (j) E7, N2, A4, «Ziua 3», avatar, Threads (doar «NU livrezi»), comentariu fixat (doar «fără»): OK. (k) «segmentul din audience.md»: absent. (m) hashtag-uri max 5 ✓. Public femei 24–35 RO (rd. 33) ✓; succes în ordinea ei (rd. 38) ✓; postări personale în Beauty Diaries (rd. 53) ✓; prețuri doar dacă le dă ea (rd. 59) ✓.

## D. Evidența citirii
- **Citite integral:** cererea; `.claude/agents/director-marketing.md` (111 rd.); `GRESELI-CARE-NU-SE-REPETA.md` (30 rd.); `REGULI-COMUNE.md` (45 rd.); `abordare-noua/00`–`06`; `context/preferinte.md` rd. 690–1168 (de la prima intrare din 14.11, rd. 708, până la ultimul rând, 1168, fără goluri); `prompts/director_marketing.md` (155 rd., ca model de formulări); `audit/comparatie-23-director-marketing.md` și `audit/comparatie-38-creative-director.md` (modele).
- **Primit în context, nu deschis ca fișier:** `content_agent/CLAUDE.md` (text dat în context); numerele de rând din el nu sunt verificate pe fișier.
- **Necitite:** `preferinte.md` rd. 1–689 (anterior 14.11); restul fișierelor fișei (`content_strategy.md`, `verificare.md`, profilul etc.): comparația e doar cu abordarea nouă, nu cu alte fișiere. NEVERIFICAT: dacă alte fișiere repetă aceleași formulări ale fișei nr. 39.

## E. Constatările pe grupe
- **Confirmate direct în sursă:** A1–A6 (citate cu rând din ambele părți).
- **Neconfirmate:** numerele de rând din `content_agent/CLAUDE.md`.
- **Ipoteze:** B, «se potrivesc» (interpretarea lui «coerență», dezlegată în prompt la comparația 23); B, clauza de pauză la Studio (interpretare a pauzei).
- **Decizii care îi aparțin Andreei:** dacă se adaugă punctele din B (adnotările de șters, STUDIO, comparația cu prima săptămână, «Dovada de încredere» pe tipuri). A1–A6 urmează deciziile ei deja luate.

## F. Reguli verificate
- ✗ «Câștigă fișierul-sursă» / BLOCANT cu excepția 14.11 (A1)
- ✗ Reels în plan vs «niciun reel din proprie inițiativă» (A2)
- ✗ «Rubricile se alternează» (A3)
- ✗ Pauza planului în frontmatter, sursa brief-ului și coloana Brief (A4)
- ✗ Lista de citit `abordare-noua/` (00–06) și adnotarea istorică (A5)
- ✗ «Instagram feed» fără Reels (A6)
- ✓ Câmpuri brief șterse; întrebarea (locul la director); retro la director; analiza de duminică (cele 5 întrebări); planul făcut de ea; hashtag-uri max 5; public 24–35 RO; Stories doar în plan; fără piloni/avatar/Threads/ten
- Nu se aplică: panorama, metrici Studio, trăsăturile ei (țin de executanți)

Verificări: nicio regulă modificată; nu am atins `outputs/`; am scris doar în `content_agent/audit/`.
