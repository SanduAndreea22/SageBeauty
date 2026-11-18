# Comparația 37: `.claude/agents/auditor-reguli.md` vs. abordarea nouă (18.11.2026)

Cerere: `delegari/cereri/2026-11-18-2000-auditor-reguli-comparatie-37-auditor-reguli.md`. Nu am modificat nicio regulă; nu am atins `outputs/`.

**Verdict: CONFLICTE (4 contradicții cu abordarea nouă, 1 cu o decizie 14.11 de confirmat). Verificare completă pe ce s-a cerut; vezi «Evidența citirii».**

## Evidența citirii
- **Integral:** `.claude/agents/auditor-reguli.md` (rd. 1–87); `context/abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`; `.claude/agents/arbitru.md` (model de formulări aliniat); `content_agent/CLAUDE.md` (primit în context).
- **Parțial:** `context/preferinte.md` rd. 690–1162 (de la rd. 690, înainte de prima intrare din 14.11 de la rd. 708, până la sfârșit; fără goluri în 14.11–18.11). Rd. 1–689 NU citite (anterioare lui 14.11; nu se cer).
- **Doar grep:** `REGULI-COMUNE.md` (titlul §4, rd. 23); nu l-am citit integral (nu se cere pentru comparația cu abordarea nouă). Nu am deschis `GRESELI`, `orchestrator.md`, `verificare.md`, `unelte.md`, `prompts/`, restul `.claude/agents/` și `context/` (comparația e fișă vs. abordarea nouă; fișele aliniate azi le-am luat ca model doar prin `arbitru.md`; `auditor-copywriting.md` și `agent-*.md` NU citite, doar descrise în `preferinte.md` rd. 1143–1162).
- **NEVERIFICAT:** nu am verificat textul exact al fișelor aliniate `auditor-copywriting.md`/`agent-*.md` ca model; formulările propuse mai jos urmează `arbitru.md` rd. 7, 21 și `preferinte.md` rd. 1144–1162.

## Constatări confirmate direct în sursă (contradicții cu abordarea nouă)

**1. «La diferență câștigă fișierul-sursă» fără excepție (fișa rd. 7)**
- Fișa rd. 7: «La diferență câștigă fișierul-sursă.»
- Referința: `abordare-noua/00` rd. 5: «Unde un fișier vechi spune altceva decât acest folder (…), câștigă acest folder»; `preferinte.md` rd. 1051 (17.11): câștigă abordarea nouă, fără aprobare; rd. 1144 (18.11): excepția la «câștigă fișierul-sursă» se aplică și celorlalte fișe.
- Text propus (ca în `arbitru.md` rd. 7): «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă.»
- Fișier: `.claude/agents/auditor-reguli.md`, rd. 7.

**2. Conflictul între două reguli se pune mereu BLOCANT, fără excepția 14.11 (fișa rd. 41, 42, 84)**
- Fișa rd. 41: «Nu alegi singur între două reguli care se contrazic. Dacă se bat cap în cap, scrii „BLOCANT — CONFLICT REGULI: …”»; rd. 42 și 84 (§6 pct. 6) la fel pentru «conflict nerezolvabil».
- Referința: `abordare-noua/00` rd. 5 (câștigă abordarea nouă, fișierul vechi se actualizează «fără să-i mai cerem confirmare pentru fiecare diferență»); `CLAUDE.md` «Prioritate la conflict» (excepția 14.11: se anunță doar conflictele între reguli la fel de noi sau neacoperite de ea); `preferinte.md` rd. 1050–1051 («de ce mă întrebi de aprobare?»); aplicat la `arbitru.md` rd. 21, 31 (rd. 1159).
- Text propus la rd. 41 (adăugat la sfârșit): «Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; o raportezi cu fișierul vechi de actualizat. BLOCANT scrii doar între reguli la fel de noi sau neacoperite de ea.» La rd. 42: «…după ordinea de prioritate și excepția din 14.11…».
- Fișier: `auditor-reguli.md`, rd. 41–42 (și rd. 84).

**3. Ordinea de prioritate: deciziile 14.11+ din `preferinte.md` sunt în ultimul rang (fișa rd. 22)**
- Fișa rd. 22: «Andreea acum, inclusiv `context/abordare-noua/` › profil › `reguli_imagini.md` la imagini › `CLAUDE.md` › `preferinte.md` cea mai nouă».
- Referința: `abordare-noua/00` rd. 5: primul rang = «acest folder + `context/preferinte.md`, intrările din 14.11». Aplicat în `CLAUDE.md` (rd. 56, 15.11, `preferinte.md` rd. 957).
- Text propus: «Andreea acum (inclusiv `context/abordare-noua/` și intrările din 14.11+ din `preferinte.md`) › profil › `reguli_imagini.md` la imagini › `CLAUDE.md` › `preferinte.md` mai vechi de 14.11 (intrarea cea mai nouă o înlocuiește pe cea veche)». La rd. 40 (§3 pct. 6) același adaos: «`abordare-noua/` și deciziile ei din 14.11+».
- Fișier: `auditor-reguli.md`, rd. 22 și 40.

**4. «Story» listat ca referință învechită (fișa rd. 21)**
- Fișa rd. 21: «referințe la ceva oprit sau schimbat (Threads, **Story**, Canva, …)».
- Referința: `preferinte.md` rd. 850 (14.11, «Stories doar în plan», Andreea: «Da, doar în plan»); rd. 790; `abordare-noua/01` §6, §8 (Stories în program/strategie). Stories sunt format activ, propus în plan; doar Threads rămâne exclus.
- Un auditor care urmează fișa ar semnala greșit Stories ca regulă învechită.
- Text propus: scos «Story»: «(Threads, Canva, comentariu fixat, poză reală ca rezervă, cifre/concluzii corectate ulterior ca „plătite”)».
- Fișier: `auditor-reguli.md`, rd. 21.

**5. Lista de citit nu cuprinde `abordare-noua/01`–`06` (fișa rd. 7, 54)**
- Fișa rd. 7: citește doar `abordare-noua/00-CITESTE-ma.md`; rd. 54 «`content_agent/context/` cu excepția `preferinte.md`» (nu numește `abordare-noua/`; ambiguu dacă subfolderul intră).
- Referința: `CLAUDE.md` (ordinea unică de citire, rd. 7): «înainte de orice conținut sau plan, directorul și executanții citesc și `01`–`06`»; `preferinte.md` rd. 1057 (aplicat 17.11), rd. 1144–1162 (aliniat la celelalte fișe). Fiind referința cu care compari regulile, auditorul are nevoie de ele.
- Text propus rd. 7: «…`context/abordare-noua/00-CITESTE-ma.md` (și `01`–`06`) …»; rd. 54: adăugat «tot `content_agent/context/abordare-noua/` (`00`–`06`)» la lista integrală.
- Fișier: `auditor-reguli.md`, rd. 7 și 54.

## De confirmat de Andreea (decizie 14.11 vs. fișă; neconfirmat că regula e generală)
**6. Când rulează auditorul**
- Fișa rd. 38 (§3 pct. 4): «Rulezi la cererea Andreei (audit complet) sau pe lot (la sfârșitul unei serii de schimbări aprobate …)»; rd. 46 (pct. 12) și rd. 65: rulări pe lot și după aplicare; rd. 69 (§5 pct. 1): «Rulezi doar când te pornește orchestratorul, cu cererea ei nemodificată».
- Referința: `preferinte.md` rd. 781: «Lăsăm auditorul când spun eu. Că mai am de modificat.»; rd. 787 și 790: «Auditorul: doar când spune ea».
- Rd. 69 e compatibil (orchestratorul pornește cu cererea ei). Rd. 38/46 pot fi citite ca rulare automată «la sfârșitul unei serii». Nu pot confirma dacă «doar când spun eu» e regulă generală sau a fost doar pentru Etapa 3 (14.11); ulterior ea a cerut audituri (15.11, 17–18.11) și protocolul din `CLAUDE.md` (rd. 97, pașii 1 și 5) cheamă încă auditorul.
- Text propus (dacă Andreea confirmă că e generală), rd. 38: «Rulezi doar când spune Andreea (14.11: „Lăsăm auditorul când spun eu”), prin cererea ei nemodificată; domeniul e cel din cerere …». Decizia îi aparține ei.
- Fișier: `auditor-reguli.md`, rd. 38 (și 46).

## Rămășițe, nu contradicții cu abordarea nouă (cerute la punctul (e) din cerere)
- **Trimiteri la pașii protocolului** (rd. 46 «pasul 3», «pasul 9», «pașii 7, 8, 10»; rd. 65 «pasul 9»): `CLAUDE.md` descrie acum 6 pași (auditorul la pasul 1 și 5). Propus: «pasul 1 … și pasul 5 … Nu aplici tu pașii 3, 4, 6» (verificat în `CLAUDE.md`, «Protocolul de gestionare a regulilor»).
- **Descrierea (rd. 3):** «conformitatea … cu strategia aprobată» → «cu abordarea nouă și profilul» (abordarea nouă = direcția în vigoare, `00` rd. 3). Cosmetic.

## Fără acoperire în cuvintele ei (propus pentru ștergere, scurt)
- Niciun text propus pentru ștergere în afara punctelor 1–5. Fișa NU are adnotări despre `editor`/`paznic-reguli`/`evaluator`, nici E7/N2/A4, «categoria/unghiul», «Andreea nu face poze», piloni sau pauza planului (căutat cu grep; 0 apariții).
- Exemple din rd. 20 («editare» vs «prompt complet din nou»; «caption 3-5 propoziții» vs «o frază») sunt ilustrații; nu contrazic abordarea nouă (TikTok: caption 1–2 propoziții în `tone_of_voice.md`); rămân.

## Ipoteze / neconfirmate
- «Rapoarte scurte»: din `preferinte.md` 14.11–18.11 nu reiese o cuvântare a Andreei despre rapoarte scurte (apare doar în cererea orchestratorului). Fișa cere raport cu liste ✓/✗, evidență și patru grupe (rd. 58–63, 79–86); nu contrazice abordarea nouă, dar e mai lung decât «scurt». Nu o judec; decizia îi aparține ei.
- «Audituri în paralel»: fișa nu le cere (rd. 71: «Lucrăm pe rând»), deci nu contrazice «un fișier pe rând» (✓).
- Citirea parțială a `preferinte.md` (rd. 55: «la nevoie»): fișa nu o contrazice; notez doar că rd. 39 cere deciziile 14.11+ pe primul loc, iar sursa lor e `preferinte.md`. Nu judec.
- Metoda nouă de comparație (doar contradicții cu abordarea nouă, un fișier pe rând) nu e descrisă în fișă; nu e contradicție, doar lipsă; de adăugat dacă vrea ea să devină regulă permanentă.

## Reguli verificate (fișa vs. referință)
- ✓ r.39 (ordinea, formula «abordare-noua + 14.11+ pe primul loc»): aliniat.
- ✗ r.7 «câștigă fișierul-sursă» fără excepție (pct. 1).
- ✗ r.22, r.40 ordinea de prioritate (pct. 3).
- ✗ r.41–42, 84 BLOCANT la orice conflict (pct. 2).
- ✗ r.21 «Story» ca învechit (pct. 4).
- ✗ r.7, 54 lista de citit fără `01`–`06` (pct. 5).
- ? r.38, 46, 65, 69 momentul rulării (pct. 6, decizie Andreea).
- ✓ r.14, 35 «Le corectează orchestratorul doar după aprobare»: aliniat cu «aprob textele» (rd. 1053).
- ✓ r.71 «Lucrăm pe rând»; ✓ r.69 cerere nemodificată.
- ✓ r.30 (Pasul 0): nu pomenește rubrica ca sursă; neutru față de «rubricile nu sunt tipuri» (rd. 775).
- ✓ Adnotări istorice (agenți retrași, E7/N2/A4), «Andreea nu face poze», piloni, pauza planului: nu apar în fișă.
- ✓ Nu am modificat nicio regulă; am scris doar în `content_agent/audit/`.
