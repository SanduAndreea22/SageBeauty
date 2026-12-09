# Comparația 40: `.claude/agents/research.md` cu abordarea nouă (18.11.2026)

Cerere: `delegari/cereri/2026-11-18-2300-auditor-reguli-comparatie-40-research.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă (`context/abordare-noua/00–06` + deciziile din `preferinte.md` 14.11–18.11). Rândurile fără fișier sunt din fișa auditată (95 de rânduri). Nu am modificat nicio regulă și nu am atins `outputs/`.

**Verdict: CONFLICTE (3 contradicții). Fără BLOCANT** (în toate, abordarea nouă / deciziile 14.11+ câștigă, fișa se actualizează). Verificare completă doar pentru fișierul nr. 40.

## A. Contradicții cu abordarea nouă (confirmate direct în sursă)

**1. «La diferență câștigă fișierul-sursă» și BLOCANT, fără excepția 14.11 (punctul a)**
- Fișa rd. 7: «La diferență câștigă fișierul-sursă.»; rd. 52 (regula 17): «Nu alegi singur între două reguli care se contrazic. Scrii „BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>” în rezultat; orchestratorul oprește etapa și i-o arată Andreei.»
- Câștigă: `abordare-noua/00-CITESTE-ma.md` rd. 5 («Unde un fișier vechi spune altceva decât acest folder ... câștigă acest folder»); `GRESELI-CARE-NU-SE-REPETA.md` rd. 3 (excepția 14.11); `preferinte.md` rd. 1144 («Excepția la „câștigă fișierul-sursă” se aplică și celorlalte fișe»), rd. 1159, 1168.
- Text propus (`research.md`):
  - rd. 7, ultima propoziție: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+ din `preferinte.md`, care câștigă.»
  - rd. 52: «... orchestratorul oprește etapa și i-o arată Andreei. Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea.»

**2. Lista de citit: nicio trimitere la `abordare-noua/01`–`06` (punctul b)**
- Fișa rd. 7: «Citește întâi, integral: ..., content_agent/context/abordare-noua/00-CITESTE-ma.md, ...»; lista de la «4. Intrările și ieșirile» (rd. 56–65) nu mai pomenește folderul `abordare-noua/`.
- Câștigă: `REGULI-COMUNE.md` rd. 3 și §4 rd. 24 («`00-CITESTE-ma.md` (și `01`–`06` înainte de orice conținut sau plan)»); `abordare-noua/00` rd. 3 («Se citesc înainte de orice conținut sau plan»); `preferinte.md` rd. 1057 (aplicat la `CLAUDE.md`), rd. 1144–1168 (aplicat la fișele 30–39).
- Observație: `research` nu scrie conținut, deci rămâne de decis de Andreea dacă `01`–`06` se citesc integral sau selectiv (vezi E, decizii). Textul propus urmează modelul fișelor aliniate.
- Text propus (rd. 57–59, lista «Obligatoriu, integral», după `REGULI-COMUNE.md`): «`content_agent/context/abordare-noua/00`–`06` (în special `01` publicul prioritar, `02` rubricile editoriale, `06` brieful seriei Studio)».

**3. Cercetarea pornește doar din «brief-ul directorului», cu planul pe pauză (punctul c)**
- Fișa rd. 5: «Directorul cere cercetarea printr-un brief/fișier, iar orchestratorul te rulează»; rd. 62: «brief-ul directorului („de cercetat: …”)» (în lista obligatorie); rd. 68: «Primești de la orchestrator (după brief-ul directorului): subiectul de cercetat»; rd. 78: «Directorul (`director-marketing`) cere cercetarea printr-un brief/fișier ... Tu nu primești cereri direct»; rd. 80: «Rezultatul tău se citează în brief și în text». Fișa nu spune nicăieri nimic despre pauză sau despre ideea ei fără brief.
- Câștigă: `preferinte.md` rd. 744–745 (14.11: planul pe pauză, «fără brief-uri/texte/prompturi din plan ... doar ce cere ea explicit»), rd. 873–874 (clauza de pauză în fișe și prompturi); `CLAUDE.md` «Calendar/plan: PAUZA ACTIVA». Model aliniat: `agent-carusel.md` / `agent-postare.md` («pornind de la brief sau de la ideea ei», `preferinte.md` rd. 1144, 1147).
- Text propus:
  - rd. 5 (și rd. 78): «Directorul cere cercetarea printr-un brief/fișier („de cercetat: …”); cât planul e pe pauză (Andreea, 14.11), subiectul vine din ideea ei, prin orchestrator. Orchestratorul te rulează.»
  - rd. 62: «brief-ul directorului („de cercetat: …”), dacă există, sau ideea ei, dată de orchestrator».
  - rd. 68: «Primești de la orchestrator (după brief-ul directorului sau după ideea ei): subiectul de cercetat.»
  - rd. 80: «se citează în brief (dacă există) și în text».

## B. Ce lipsește sau n-are acoperire în cuvintele ei (propus, nu contradicții)
- **Studio (punctele c, g):** fișa nu pomenește Studio. Rd. 79: «La EDUCAȚIONAL/MIXT rulezi înaintea executantului» (Studio lipsește); rd. 30 are etichetele [F]/[H]/[R]/[LIPSA]/[O], fără [REZUMAT DE CĂUTARE], [OPINIE INDIVIDUALĂ], [TENDINȚĂ] (≥3 surse independente). Sursa regulii: `REGULI-COMUNE.md` rd. 38 și 41; `studio_campanie.md` rd. 66 și 84 (primești de la `creative-director` produsul ales + ce vrea să afle; observi, nu creezi); `preferinte.md` rd. 841 și 1141. Nu e în `abordare-noua/` (doar `06` brieful din 12.11), deci nu o raportez ca contradicție. Propus: un punct în fișă: «La TIP: STUDIO primești cererea de la `creative-director` și aplici `REGULI-COMUNE.md` §6 și `studio_campanie.md` (etichete [REZUMAT DE CĂUTARE], [OPINIE INDIVIDUALĂ], [TENDINȚĂ]); nu propui concepte, povești sau idei.»
- **«[A12, 2026-10-13]», rd. 89:** etichetă de regulă veche (ca E7, N2, A4 din fișele aliniate, șterse la `tone_of_voice.md`, `preferinte.md` rd. 1018). `REGULI-COMUNE.md` §4 rd. 24 o păstrează încă. Propus: se șterge eticheta din fișă.
- **Publicul (punctul f):** rd. 19 «pentru publicul din profil (`REGULI-COMUNE.md`, secțiunea 3)». Nu contrazice (profil §2 și `REGULI-COMUNE.md` §3 spun femei 24–35, România), dar trimiterea se poate scurta: «pentru publicul prioritar (femei 24–35 ani, din România; `REGULI-COMUNE.md` §3)». Fără acest lucru, «întrebări reale ale publicului» (descriere, rd. 2.2) poate fi citit ca publicul actual (83,8% bărbați, `abordare-noua/01` rd. 21).
- **Etichetă [LIPSA] fără diacritic** (fișa rd. 30, 4, 90) față de [LIPSĂ] în `prompts/director_marketing.md` (rd. 65). Diferență între fișiere, nu cu abordarea nouă: nu se aplică acum.

## C. Verificate, fără contradicție
- (d) Adnotări despre agenți retrași (`paznic-reguli`, `editor`, `evaluator`): 0 apariții în fișă.
- (e) E7, N2, A4, piloni, Valori/Culise/Ziua 3/Obiecții/Funcția de încredere, «categoria/unghiul», Threads, Canva, comentariu fixat: 0 apariții (singura etichetă veche: A12, la B).
- (g) Sursele pe tip: rd. 3, 20 (4), 64 («la EDUCAȚIONAL nu citești notele ei»), 68 (X vs Y cu URL) corespund `CLAUDE.md` pct. 2 și 6. Pasul 0, fără note/părerile ei în raport ✓.
- (h) Rubricile, Reels, TikTok, «Andreea nu face poze»: fișa nu le pomenește; platformele (rd. 2.2, 37) fără Threads. Nu contrazice.
- (i) Analiza de duminică, ritm: nu apar în fișă. Rd. 6: cifrele cer sursă citabilă; cifrele din Insights ale Andreei nu intră în rolul lui `research`.
- Dezvoltarea observațiilor: rd. 49 (regula 16) ✓ cu `CLAUDE.md` «Loc unic».
- Titlurile secțiunilor citate (`verificare.md` «## 0. Tip de conținut și surse», «## 1. Adevar ...»; `CLAUDE.md` «Reguli de continut», «Echipa ca agenti separati») există.

## D. Evidența citirii
- **Citite integral:** cererea; `.claude/agents/research.md` (95 rd.); `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `abordare-noua/00`–`06`; `context/preferinte.md` rd. 700–1171 (de la prima intrare din 14.11, rd. 708, până la ultimul rând, fără goluri); `audit/lista-comparatie-abordare-noua.md`; `audit/comparatie-39-director-marketing-fisa.md` (model).
- **Primit în context, nu deschis ca fișier:** `content_agent/CLAUDE.md` (numerele de rând din el nu sunt verificate pe fișier).
- **Citite parțial (doar verificări țintite):** `verificare.md` (doar titlurile «## 0.» și «## 1.», rd. 13 și 24); `prompts/director_marketing.md` (doar căutare după «3c» și «[LIPSĂ]»); `prompts/studio_campanie.md` (doar rândurile cu «research»: 5, 18, 32, 34, 51, 66, 84–86).
- **Necitite:** `preferinte.md` rd. 1–699 (anterior 14.11); restul fișierelor din lista fișei (`brand.md`, profilul strategic, `verificare.md` §0–1 integral): comparația e doar cu abordarea nouă. NEVERIFICAT: dacă alte fișiere repetă formulările fișei nr. 40.

## E. Constatările pe grupe
- **Confirmate direct în sursă:** A1, A2 (existența lipsei în fișă și regulile care câștigă), A3 (citatele din ambele părți).
- **Neconfirmate:** numerele de rând din `content_agent/CLAUDE.md`.
- **Ipoteze:** A3 e interpretare a pauzei (fișa nu o contrazice explicit; cere brief al directorului, pe care pauza îl oprește); B, Studio (extinderea regulilor din `REGULI-COMUNE.md` §6 în fișă).
- **Decizii care îi aparțin Andreei:** dacă `research` citește `01`–`06` integral sau selectiv (A2); dacă se adaugă punctele din B (Studio, eticheta A12, publicul prioritar). A1 și A3 urmează deciziile ei deja luate.

## F. Reguli verificate
- ✗ «Câștigă fișierul-sursă» / BLOCANT cu excepția 14.11 (A1)
- ✗ Lista de citit fără `abordare-noua/01`–`06` (A2)
- ✗ Cercetare doar din brief al directorului, cu planul pe pauză (A3)
- ✓ Fără piloni/Valori/Culise/E7/N2/Threads/agenți retrași; sursele pe tip (Pasul 0, EDUCAȚIONAL fără notele ei); X vs Y; dezvoltarea observațiilor nu se aplică; fără idei/plan/hook-uri; etichetele F/H/R/O/LIPSA cu URL la F; „De verificat de Andreea”
- Nu se aplică: rubricile, vizualul, analiza de duminică, ritmul (țin de director și executanți)

Verificări: nicio regulă modificată; nu am atins `outputs/`; am scris doar în `content_agent/audit/`.
