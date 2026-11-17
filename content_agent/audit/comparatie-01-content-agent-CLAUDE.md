# Comparație 01: `content_agent/CLAUDE.md` față de abordarea nouă (17.11.2026)

Cererea: `delegari/cereri/2026-11-18-0010-auditor-reguli-comparatie-01-content-agent-CLAUDE.md`. Fișier comparat: nr. 1 din listă, doar acesta. Nu am modificat nicio regulă și n-am atins `outputs/`.

**Verdict: CONFLICTE (4 contradicții, 3 mici și 1 de ales de Andreea). Niciun BLOCANT.** Pentru fiecare contradicție, regula care câștigă este abordarea nouă. Verificarea e completă pentru acest fișier; limitele sunt la sfârșit.

## Contradicții

### 1. Locul unic bate orice, dar abordarea nouă câștigă și peste locul unic
- **Referință:** `abordare-noua/00-CITESTE-ma.md` r.5: «Unde un fișier vechi spune altceva decât acest folder […] câștigă acest folder». `preferinte.md` r.1050–1051 (17.11): «Nu câștigă tone of voice..câștigă abordarea nouă!!!»; regula e deja în `CLAUDE.md`, iar orchestratorul nu mai cere aprobare. Aceeași intrare: abordarea nouă câștigă «peste orice fișier mai vechi și peste locul unic».
- **Fișier:** `CLAUDE.md` r.103: «**La orice diferenta intre o copie si locul unic, castiga locul unic**; `auditor-reguli` semnaleaza diferenta, iar corectura se face prin protocol.» Mai jos, r.135: «`context/abordare-noua/` si profilul strategic castiga si fata de locul unic».
- **Problema:** r.103 e absolută, iar excepția apare doar în r.135, sub tabel. În r.135 lipsesc deciziile din 14.11+ din `preferinte.md`, iar profilul e pus la același nivel cu abordarea nouă. Dar r.56 și 00 r.5 spun că deciziile ei din 14.11+ bat profilul.
- **Text propus pentru r.103:** «La orice diferență între o copie și locul unic, câștigă locul unic, **cu excepția cazului în care `context/abordare-noua/` sau o decizie a Andreei din 14.11 încoace din `context/preferinte.md` spune altceva: atunci câștigă ele, iar locul unic se actualizează**; `auditor-reguli` semnalează diferența.»
- **Text propus pentru r.135:** «`context/abordare-noua/` și deciziile ei din 14.11 încoace din `preferinte.md` câștigă și față de locul unic (vezi „Prioritate la conflict”).» Profilul se scoate din propoziție, pentru că el e sub ele.

### 2. Protocolul cere aprobare pe text exact pentru orice aliniere, deși ea a spus că nu mai vrea
- **Referință:** `abordare-noua/00` r.5: «fișierul vechi se actualizează […] fără să-i mai cerem confirmare pentru fiecare diferență». `preferinte.md` r.1051: «Orchestratorul nu mai cere aprobare pentru ce ea a spus deja»; r.826: «scot tot ce contrazice abordarea nouă».
- **Fișier:** `CLAUDE.md` r.97 (protocolul): «3. **Așteaptă aprobarea Andreei pe textul exact.** 4. Orchestratorul aplică numai textul aprobat, fără rescrieri.» Pașii se aplică la „orice regulă nouă sau modificată”, fără excepție pentru alinierea la ce a spus deja. Ordinea de la r.56 are excepția, dar protocolul nu.
- **Notă:** 00 r.5 spune și «se actualizează când o cere ea». Nu e limpede dacă alinierea fără întrebare cere un «fă» al ei sau se face singură. Intră la decizii (grupa 4).
- **Text propus (adăugat după r.97, ca propoziție nouă):** «Excepție (Andreea, 14.11 și 17.11): alinierea unui fișier vechi la `context/abordare-noua/` sau la o decizie din 14.11+ din `preferinte.md` nu cere aprobare nouă pe textul exact; se aplică, se notează în `preferinte.md`, iar `auditor-reguli` verifică pe lot.» Se aplică doar după ce decide Andreea.

### 3. „Imaginile cu produse reale” la Studio sunt încă scrise ca „excepție”
- **Referință:** `preferinte.md` r.726 și r.832 (14.11): produsele reale pe imagini, inclusiv la EDUCAȚIONAL, înlocuiesc regula veche. R.979 (15.11): produsele reale pe imagini nu mai sunt «excepție doar Studio». R.1020 (17.11): `reguli_imagini.md` §5b «Produse reale pe imagini, la orice tip».
- **Fișier:** `CLAUDE.md` r.52 (punctul 7, STUDIO): «Imaginile cu produse reale sunt permise (excepție aprobată).»
- **Problema:** regula generală permite deja produsele reale la orice tip. „Excepție” sugerează că în rest e interzis.
- **Text propus:** «Imaginile cu produse reale sunt permise (`context/reguli_imagini.md` §5b, la orice tip).»

### 4. „Categoria/unghiul” a rămas la nerepetare
- **Referință:** `preferinte.md` r.937 (15.11): «„Categoria din content_strategy.md” → „rubrica (din abordare-noua/02) și unghiul”». Titlul „Rotație de teme” precizează că categoria e unghi, nu structură.
- **Fișier:** `CLAUDE.md` r.65: «**Nu repeta categoria/unghiul folosit recent** — verifica `outputs/log.md`…»
- **Text propus:** «Nu repeta rubrica/unghiul folosit recent». Regula de fond (TEMA, nu frazele) rămâne neschimbată.

## Mici rămășițe, fără conflict clar (de aliniat la dorință)
- **r.118** (tabelul „Loc unic”) numește «Regulile de conținut (Valori, Dovada, Culise, obiecții)». Sunt numele pilonilor vechi. `preferinte.md` r.787 și r.789 (14.11): pilonii dispar, iar regulile rămân fără eticheta de pilon. Propus: «Regulile de conținut (valori, dovadă, culise, obiecții, fără etichetă de pilon)». NEVERIFICAT în `content_strategy.md` ce titlu are acum secțiunea.
- **r.176** (arbore): `analiza_ten.md` e descrisă «ten gras, deshidratat». `preferinte.md` r.1009 (16.11): în conținut tenul se numește «ten mixt (variază între uscat, gras și sensibil)»; «ten gras, dar deshidratat» nu se mai folosește ca formulare. Descrierea poate rămâne ca descriere a fișierului, dar riscă să fie copiată în texte. Propus: «analiza profesională a tenului ei (formularea în conținut: ten mixt)».
- **r.56**, începutul: «ordinea […] NU mai rezolva singura conflictele — orice conflict real […] se anunta Andreei». Excepția din finalul aceleiași propoziții acoperă cazul abordării noi, deci e acoperit. Singura nepotrivire e ordinea cuvintelor. Opțional: mutarea excepției la început.

## Ce lipsește din fișier față de referință (doar notat; nu e contradicție)
- **`abordare-noua/06`** (brief Studio) nu e în lista de citit de la r.7 (`01`–`05`). Poate fi intenționat, pentru că `studio_campanie.md` îl citează.
- **Poziționarea** «Beauty fără filtru. Testez machiaje și skincare și spun sincer ce merită.» (01 r.8) nu e în fișier. E în `brand.md` (preferinte r.1006). Probabil e bine așa.
- **Analiza de duminică** (05) lipsește din rutare (r.21–23) și din descrierea directorului. E în `director_marketing.md` (preferinte r.766, r.856).
- **Planul poate fi făcut de Andreea**, iar directorul îl verifică (preferinte r.972). `CLAUDE.md` r.21–23 și r.59–61 spun doar că directorul face planul.
- **r.32** (tabel, carusel): «imagine reala pe fiecare». Neclar față de preferinte r.802 și r.1024 (imaginile se generează din pozele reale de referință, ca prompt pentru ChatGPT). NEVERIFICAT în `instagram_carousel_prompt.md`. Propus: «imagine pe fiecare slide (din poza reală de referință, `reguli_imagini.md`)».
- **Fără acoperire în cuvintele ei:** tabelul „Loc unic” are rânduri cu «Studio 4 săptămâni» și «1–2/săptămână» (r.132). Acestea au sursă în preferinte r.838 (14.11), deci sunt acoperite.

## Evidența fișierelor citite
- **Integral:** `content_agent/CLAUDE.md` (r.1–215), `context/abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`, fișa cererii.
- **Parțial:** `context/preferinte.md`: r.644–651 și r.706–1051 (sfârșitul fișierului). Toate intrările datate 14.11–17.11 se află aici (am verificat prin Grep după datele 14–17.11). R.1–643 și r.652–705 necitite (intrări mai vechi de 14.11, în afara referinței cerute).
- **Necitite:** `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`, `orchestrator.md`, `verificare.md`, `unelte.md`, profilul, `prompts/`, `.claude/agents/` și restul `context/`, `knowledge/`. Motiv: cererea e doar pentru comparația fișierului nr. 1 cu referința (abordare-noua + preferinte 14–17.11), fără audit complet. Fiindcă nu am verificat conținutul fișierelor la care trimite `CLAUDE.md`, afirmațiile despre ce spun acelea (de ex. `content_strategy.md`, `reguli_imagini.md` §5b) sunt NEVERIFICATE.

## Constatările, în patru grupe
- **Confirmate direct în sursă:** punctele 1, 3 și 4, și rămășița de la r.118 (citate din ambele părți, cu rânduri). Punctul 2 pentru textul r.97 și 00 r.5.
- **Neconfirmate (NEVERIFICAT):** titlul actual al secțiunii din `content_strategy.md` (r.118); conținutul lui `instagram_carousel_prompt.md` (r.32).
- **Ipoteze:** r.7 omite `06` intenționat; r.176 e doar descriere de fișier.
- **Decizii care îi aparțin Andreei:** (a) punctul 2: alinierea la abordarea nouă se aplică singură sau după un „fă” al ei; (b) dacă „Valori/Dovada/Culise” rămân ca nume de reguli; (c) dacă planul făcut de ea intră în `CLAUDE.md`.

## Reguli verificate
- ✓ Abordarea nouă câștigă la conflict: verificat. Contradicție la r.103 (punctul 1).
- ✓ Rubricile (numele, nu sunt tipuri, educaționalul în orice rubrică): conform (r.37, r.45, r.52).
- ✓ Pauza planului: conform (r.58–61).
- ✓ Fața ei (04): conform (r.64).
- ✓ Reels cu AI, nu filmate de ea: conform (r.31).
- ✓ Stories doar în plan: conform (r.33, r.37).
- ✓ Public, ritm 4/săptămână, hashtag-uri max 5: conform prin trimitere.
- ✓ Regula întrebării și numărul de slide-uri: conform (r.32, r.124–125).
- ✓ Pilonii scoși: rămășiță la r.118.
- ✗ Produse reale la orice tip: r.52 (punctul 3).
- ✗ Rubrică în loc de categorie: r.65 (punctul 4).
- ✗ Protocol vs „fără confirmare” a ei: r.97 (punctul 2).
- ✗ Loc unic vs abordare nouă: r.103 și r.135 (punctul 1).
- Nu se aplică: verificarea de conținut din `outputs/`.
- Raport anterior din aceeași zi: nu există; nu se aplică comparația „după aplicare”.
