# Comparația 41: `.claude/agents/verificator-fapte.md` cu abordarea nouă (19.11.2026)

Cerere: `delegari/cereri/2026-11-19-0000-auditor-reguli-comparatie-41-verificator-fapte.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă (`context/abordare-noua/00–06` + deciziile din `preferinte.md` 14.11–18.11). Rândurile fără fișier sunt din fișa auditată (113 rânduri). Nu am modificat nicio regulă și nu am atins `outputs/`.

**Verdict: CONFLICTE (3 contradicții). Fără BLOCANT** (în toate, abordarea nouă / deciziile 14.11+ câștigă, fișa se actualizează). Verificare completă doar pentru fișierul nr. 41; unele numere de rând din `content_agent/CLAUDE.md` sunt NEVERIFICATE pe fișier (vezi D).

## A. Contradicții cu abordarea nouă (confirmate direct în sursă)

**1. «La diferență câștigă fișierul-sursă» și BLOCANT de conflict, fără excepția 14.11 (punctul a)**
- Fișa rd. 7: «La diferență câștigă fișierul-sursă.»; rd. 96: «La conflict între reguli: „BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>”, fără să alegi; conflictul nerezolvabil oprește etapa, iar orchestratorul i-l arată Andreei.»; rd. 104: «Prioritate la conflict: lanțul din `content_agent/CLAUDE.md` doar propune rezolvarea; orice conflict real se anunță Andreei.»
- Câștigă: `abordare-noua/00-CITESTE-ma.md` rd. 5 («Unde un fișier vechi spune altceva decât acest folder ... câștigă acest folder»); `GRESELI-CARE-NU-SE-REPETA.md` rd. 3 (excepția 14.11: câștigă abordarea nouă, fără anunț; se anunță doar conflictele între reguli la fel de noi sau neacoperite); `preferinte.md` rd. 1144 («Excepția la „câștigă fișierul-sursă” se aplică și celorlalte fișe»), rd. 1159, 1168.
- Text propus (`verificator-fapte.md`):
  - rd. 7, ultima propoziție: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+ din `preferinte.md`, care câștigă.»
  - rd. 96: «... fără să alegi; conflictul nerezolvabil oprește etapa, iar orchestratorul i-l arată Andreei. Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea.»
  - rd. 104: «Prioritate la conflict: lanțul din `content_agent/CLAUDE.md` doar propune rezolvarea; conflictele reale între reguli la fel de noi sau neacoperite de ea se anunță Andreei; dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea.»

**2. Lista de citit: nicio trimitere la `abordare-noua/01`–`06` (punctul b)**
- Fișa rd. 7: «Citește întâi, integral: ..., content_agent/context/abordare-noua/00-CITESTE-ma.md, ...»; lista «Obligatoriu, integral» (rd. 70–79) nu pomenește folderul; rd. 81: «Restul din `CLAUDE.md` și `verificare.md` nu îl citești.»
- Câștigă: `REGULI-COMUNE.md` rd. 3 și §4 rd. 24 («`00-CITESTE-ma.md` (și `01`–`06` înainte de orice conținut sau plan)»); `abordare-noua/00` rd. 3 («Se citesc înainte de orice conținut sau plan»); `preferinte.md` rd. 1057, 1144–1174 (aplicat la fișele 30–40).
- Text propus (rd. 71–73, lista «Obligatoriu, integral», după `REGULI-COMUNE.md`): «`content_agent/context/abordare-noua/00`–`06` (în special `01` publicul prioritar, `02` rubricile editoriale, `06` brieful seriei Studio)».
- Decizie a Andreei: integral (ca fișele 30–39) sau selectiv (ca `research`, fișa 40). Textul propus urmează varianta selectivă aprobată la 40; verificatorul nu scrie conținut.

**3. Intrarea «brief-ul lui», cu planul pe pauză (punctul c)**
- Fișa rd. 34: «Citești fișierul de conținut și brief-ul lui.»; rd. 74: «conținutul de verificat, cu Fișa de surse și brief-ul»; rd. 84: «Fișierul de conținut, brief-ul lui și Fișa de surse.»; rd. 16: «EDUCAȚIONAL: fără note/păreri ale ei decât dacă brief-ul le cere». Fișa nu spune nicăieri că, cât planul e pe pauză, cererea poate veni din ideea ei, fără brief.
- Câștigă: `preferinte.md` rd. 744–745 (14.11: planul pe pauză, «doar ce cere ea explicit»), rd. 873–874 (clauza de pauză în fișe și prompturi), rd. 754 (la EDUCAȚIONAL notele ei intră doar dacă le cere ea pe item); `content_agent/CLAUDE.md`, «Calendar/plan: PAUZA ACTIVA». Model aliniat: `agent-carusel.md` / `agent-postare.md` («pornind de la brief sau de la ideea ei»; `preferinte.md` rd. 1144, 1147).
- Text propus:
  - rd. 34: «Citești fișierul de conținut și brief-ul lui (dacă există; cât planul e pe pauză, cererea poate veni din ideea ei, dată de orchestrator, fără brief).»
  - rd. 16: «... fără note/păreri ale ei decât dacă le cere ea explicit pe acel material (prin brief sau prin cererea ei)».
  - rd. 74 și rd. 84: «... cu Fișa de surse și brief-ul (dacă există)».
- Notă: interpretarea pauzei (fișa nu o contrazice explicit; ea presupune un brief pe care pauza îl poate lipsi). Decide Andreea dacă o consideră contradicție.

## B. Fără acoperire în cuvintele ei (propus pentru ștergere sau adăugare; nu sunt contradicții)
- **Adnotări istorice despre agenți retrași (punctul d), șterse la fișele 30–39:** rd. 3 «(fosta etapa 2 a evaluatorului, 13.11.2026)»; rd. 11 «; din 13.11.2026 `editor` și `paznic-reguli` sunt retrași»; rd. 13 «(fosta etapă 2 a `evaluator-romana`)»; rd. 28 «(verificare preluată din `corector-logica`, retras; 13.11)»; rd. 55 «(13.11.2026; fosta etapă 2 a `evaluator-romana`)»; rd. 61 «(nu mai există un raport separat `.fidelitate.md`)». Propus: se șterg parantezele; regulile rămân (ex. rd. 11 se termină la «ultimul control»). Rd. 12 (citatul ei din 13.11 «da, scurtăm la două verificări») și rd. 13 (citatul «da și la scoaterea de agenți») sunt decizii datate ale ei, nu adnotări: rămân.
- **Etichete de reguli vechi (punctul e):** rd. 20 «N4, 2026-10-13» și rd. 108 «A12» (`REGULI-COMUNE.md` §4 o păstrează încă). Propus: se șterg etichetele din fișă. Celelalte trimiteri vechi din listă (E7, N2, A4, piloni, Valori/Culise/Ziua 3/Obiecții/Funcția de încredere/Diagnostic/Îndoiala, «ten gras», Threads, Canva, comentariu fixat, Story): 0 apariții.
- **Fișa de surse fără RUBRICA (punctul i):** rd. 16 verifică «Fișa de surse» și cele două tipuri, fără câmpul RUBRICA și fără STUDIO; `verificare.md` rd. 17–18 le cuprinde. Verificarea câmpului RUBRICA e a lui `auditor-copywriting` (Partea B); rd. 16 doar nu intră în conflict. Propus (opțional): «TIP (EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO) și sursele lui; rubrica o verifică `auditor-copywriting`».
- **Tenul în conținut (punctul e):** rd. 35 citește `analiza_ten.md` la EXPERIENȚĂ/MIXT, fără regula din 16.11 (`preferinte.md` rd. 1009): în conținut tenul = «ten mixt (variază între uscat, gras și sensibil)», detaliile rămân în `analiza_ten.md`. Propus: o frază la rd. 35 sau 20, ca verificatorul să nu marcheze GRESIT «ten mixt» față de detaliile din analiză.

## C. Verificate, fără contradicție
- (a/arbitru) Rd. 61 (F6) și rd. 103: a doua picare doar de formulare/fidelitate → `arbitru`; fapt lipsă/fără sursă → BLOCANT către Andreea; corespunde `preferinte.md` rd. 1159 (fișa 35). Excepția 14.11 de la rd. 96/104 este la A1.
- (f) Sursele pe tip: rd. 16, 29, 35–36, 38, F1–F2 corespund `CLAUDE.md` pct. 1–6 și `preferinte.md` rd. 754 (EXPERIENȚĂ/MIXT: notele ei; EDUCAȚIONAL: fapte cu sursă de la `research`, nu notele ei; «X vs Y» doar liste și pagini). STUDIO: F1 trimite la `concepte.md` + `research` (diferență posibilă între fișiere, nu cu abordarea nouă; `REGULI-COMUNE.md` §6 nu se judecă acum). Rubrica nu e folosită la rutarea surselor (corect: `abordare-noua/00` rd. 7). Dovada pe tipuri: fișa nu o pomenește; nu contrazice.
- (g) Produse reale, pozele ei, fața ei: fișa nu le tratează ca regulă proprie; verifică doar numele din «prompturile de imagine» (rd. 43); fără «Andreea nu face poze», fără regulă «produse reale doar la EXPERIENȚĂ/MIXT». Vezi totuși E (ipoteză).
- (h) Hashtag-uri max 5, hook, întrebarea: fișa verifică doar coerența hashtag-urilor cu textul (rd. 21), nu numărul, locul sau forma întrebării. Nu contrazice.
- (j) Cele 3 reguli noi: rd. 24 le trimite corect la `verificare.md` §1 rd. 25–27 (fără afirmații medicale; plauzibil și verificabil; «de verificat» = NEVERIFICAT).
- Dezvoltarea observațiilor: rd. 20 ✓ cu `REGULI-COMUNE.md` §1 și GRESELI 16. Excepția permanentă 21–22.10: rd. 49–53 ✓ cu `REGULI-COMUNE.md` §1.
- Trimiteri: `orchestrator.md` «## Rapoarte de verificare și executanți» există (rd. 59); `verificare.md` «## 0. Tip de conținut și surse» (rd. 13) și «## 1. Adevar» (rd. 24) există; `CLAUDE.md` «## Reguli de continut (obligatoriu, pentru toti agentii)» și «## Echipa ca agenti separati» există (după textul primit în context).

## D. Evidența citirii
- **Citite integral:** cererea; `.claude/agents/verificator-fapte.md` (113 rd.); `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `abordare-noua/00`–`06`; `context/preferinte.md` rd. 700–1174 (de la intrarea din 13.11 de dinaintea primei intrări din 14.11, rd. 708, până la sfârșitul fișierului, fără goluri); `audit/comparatie-40-research.md` (model de raport).
- **Primit în context, nu deschis ca fișier:** `content_agent/CLAUDE.md` (integral); numerele de rând din el nu sunt verificate pe fișier.
- **Citite parțial:** `verificare.md` rd. 13–35 (§0 și §1) și titlurile `##` (Grep); `orchestrator.md` doar titlul «## Rapoarte de verificare și executanți» (Grep, rd. 59).
- **Necitite:** `preferinte.md` rd. 1–699 (anterior 14.11); `audit/lista-comparatie-abordare-noua.md` (nr. 41 = `.claude/agents/verificator-fapte.md`, stabilit din cerere); restul fișierelor din lista fișei (profilul strategic, `produse_incercate.md`, `studio_campanie.md` etc.): comparația e doar cu abordarea nouă. NEVERIFICAT: dacă alte fișiere repetă formulările fișei nr. 41.

## E. Constatările pe grupe
- **Confirmate direct în sursă:** A1 (rd. 7, 96, 104 fără excepție), A2 (lipsa din lista rd. 70–81), A3 (citatele «brief-ul lui»), B (adnotările, etichetele, lipsa câmpului RUBRICA și a regulii tenului).
- **Neconfirmate:** numerele de rând din `content_agent/CLAUDE.md`.
- **Ipoteze:** A3 (interpretare a pauzei); tensiune internă, nu raportată ca contradicție: rd. 18 cere ca fiecare nume de produs să existe în `produse_incercate.md` sau să fie confirmat de Andreea, în timp ce rd. 29 compară la EDUCAȚIONAL cu `research`, iar `produse_incercate.md` nu se citește acolo; cu produse reale la orice tip (`preferinte.md` rd. 727) și la Studio (produsul ales din pozele din `knowledge/poze/`) rd. 18 poate marca greșit nume corecte. E diferență între rânduri ale aceleiași fișe, nu text din abordarea nouă; de judecat dacă ea o vrea corectată.
- **Decizii care îi aparțin Andreei:** citire integrală sau selectivă a `01`–`06` (A2); dacă pauza e contradicție (A3); dacă se șterg adnotările și etichetele din B; dacă se adaugă frazele despre RUBRICA/STUDIO și ten mixt; dacă rd. 18 se precizează pe tipuri. A1 urmează deciziile ei deja luate (14.11, rd. 1144).

## F. Reguli verificate
- ✗ «Câștigă fișierul-sursă» / BLOCANT / prioritate la conflict cu excepția 14.11 (A1: rd. 7, 96, 104)
- ✗ Lista de citit fără `abordare-noua/01`–`06` (A2)
- ✗ Intrarea «brief-ul lui», cu planul pe pauză (A3, interpretare)
- ✓ Sursele pe tip (EXPERIENȚĂ/MIXT notele ei; EDUCAȚIONAL research; X vs Y); Pasul 0 fără rubrica ca sursă de rutare
- ✓ Cele 3 reguli noi din `verificare.md` §1 trimise corect (rd. 24)
- ✓ Arbitru la a doua picare, doar fapte/fidelitate (rd. 61, 103)
- ✓ Fără piloni, Valori/Culise/Ziua 3/Obiecții/Funcția de încredere/Diagnostic/Îndoiala, «ten gras», Threads, Canva, comentariu fixat, «Andreea nu face poze», regula veche cu produse reale doar la EXPERIENȚĂ/MIXT
- Nu se aplică: rubricile și vizualul, analiza de duminică, ritmul, hook-ul, întrebarea, hashtag-urile max 5 (nu sunt în rolul verificatorului)

Verificări: nicio regulă modificată; nu am atins `outputs/`; am scris doar în `content_agent/audit/`.
