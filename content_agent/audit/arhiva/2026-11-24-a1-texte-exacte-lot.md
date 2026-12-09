# A1: texte exacte pentru lotul «închiderea restanței» (auditor-reguli, 24.11.2026)

Cererea: `content_agent/delegari/cereri/2026-11-24-auditor-reguli-a1-texte-exacte.md` («Hai sa începem o luam cu A1 ?»; adăugire tehnică: texte exacte, fișier, rând, text actual, text propus, grupate pe fișier; recitire la zi; D3, D4, D8 marcate separat). Doar propun. N-am modificat nicio regulă și n-am atins `outputs/`; am scris doar acest fișier în `content_agent/audit/`. Nimic de mai jos nu se aplică fără aprobarea ei pe textul exact (`CLAUDE.md`, «Protocolul de gestionare a regulilor», pașii 2–4).

## VERDICT: CONFLICTE (fără BLOCANT) — VERIFICARE INCOMPLETĂ (NEVERIFICAT pentru ce nu am citit; vezi §8)

- Nu dau «CURAT». Textele de mai jos sunt scrise pe starea de AZI a fișierelor din lot (recitite direct, cu numere de rând). Restul listei din fișa mea (prompturi photo/post/reels/stories, câteva fișe, 6 fișiere din `context/`, `abordare-noua/01, 02, 05, 06`) nu l-am citit integral; conflictele cu ele nu sunt excluse.
- Niciun BLOCANT nou: la fiecare diferență una dintre reguli e o decizie a ei din 14.11+ (fișa mea, §3 pct. 7). Două puncte nu au text propus fiindcă răspunsul îi aparține (§5).
- **7 lucruri noi față de rapoartele mele de azi** (marcate «NOU»): locuri suplimentare cu «sugestiile alese de ea» (GRESELI 18, `auditor-copywriting.md:211`, `orchestrator.md:9, 29`), `verificare.md:200` și `:218`, `prompts/instagram_stories_prompt.md:110` («planul e acum pe pauza»), sursa K9 doar în `STARE.md`, o ambiguitate nouă la reverificarea după sugestii, ținta «~5–6 apeluri» față de ordinea nouă a hook-ului, gaura Studio din șablon.

## 1. Ce s-a aplicat deja azi (recitit, confirmat; nu mai cere text)

- `CLAUDE.md:58` («Calendar/plan: planul activ e cel indicat in `context/plan_continut.md` (acum: planul 23–29.11, aprobat de Andreea 22.11); pauza din 14.11 s-a incheiat la aprobarea planului») și `CLAUDE.md:166` («acum: planul 23–29.11»). ✓ (lot 9, parțial)
- `CLAUDE.md:145`, ultima propoziție («Constatările intră în mesajul către Andreea doar dacă cer decizia ei; altfel rămân salvate în `_verificari/` și se dau la cerere (24.11)»). ✓ (lot 6, partea B)
- `orchestrator.md:7`, «Limite de rol» pct. 1: «Dacă o sarcină nu are agent desemnat sau agentul nu e clar, orchestratorul se oprește și o întreabă pe Andreea.» ✓ (restaurat; `LIMITE-CE-POT-FACE.md:7`, rd. 1b, e în acord)
- `LIMITE-CE-POT-FACE.md` pct. 5 (sugestiile le decide echipa) și pct. 8 (reverificare pe tot textul) sunt deja aliniate cu intrările din 24.11. ✓

Neschimbate (încă de corectat): toate cele de mai jos.

## 2. Hartă: punctele cerute → ce text urmează

| Punct | Unde în §3 | Stare |
|---|---|---|
| Lot 1 (`verificator-fapte.md:29`) | G7 | text propus |
| Lot 2 (alt text, hashtag-uri, titlu TikTok) + K3 (a doua parte) | §5, D3 | DECIZIE (variante) |
| Lot 3 + K4 («tot fișierul» vs «textele publicate») | G3, G4, G7, G8 | text propus |
| Lot 4 (Studio: grep pe prompturi) | §5, X1 | DECIZIE (variante) |
| Lot 5 + K2 (sugestiile) | G1, G2, G4, G5, G8 (+ NOU: GRESELI 18, auditor 211, orch. 9 și 29) | text propus |
| Lot 6 + K5 (citirea orchestratorului) | G1, G4, G5 (+ NOU: `verificare.md:200`) | text propus |
| Lot 7 (necitit/NEVERIFICAT în mesaj) | §5, X2 | DECIZIE (variante) |
| Lot 8 + K6 (ordinea hook → text) | G1, G2, G4, G6, G9, G10, G11, G12 | text propus + 2 detalii deschise (X4, X5) |
| Lot 9 + K7 («pauza») | G5, G13, G14, G15 (STARE: evidență) | text propus; `abordare-noua/00:13`, `02:3` = D4 (§5) |
| Lot 10 + K8 (ancore, intrări în jurnal) | G1, G5, G16, G17 | text propus; depinde de X7 (registrul A2) |
| Lot 11 (`LIMITE` «Ce nu face niciodată singur») | G5 | text propus (2 variante) |
| Lot 12 (`PENTRU-ANDREEA`, Studio) | G4, G18 | text propus |
| Lot 13 (`preferinte.md` rd. 1267) | G17 | marcaj propus |
| Lot 14 («spune bun») | G1, G4, G5 (+ NOU: `verificare.md:218`) | text propus |
| K1 (estetica caruselelor: `07` vs vechi) | §5, D8 | DECIZIE (variante) |
| K9 (cine salvează raportul) | G4, G7, G8, G19, G20 | text propus, sursă de confirmat (X6) |

## 3. Texte exacte, grupate pe fișier

Format: **ID — rând — text actual (citat exact; la paragrafe foarte lungi doar fragmentul care se schimbă) → text propus.** «Câștigă» = regula/decizia care câștigă după `CLAUDE.md`, «Prioritate la conflict».

### G1. `content_agent/CLAUDE.md`

**G1.1 (lot 8, K6) — rd. 143, începutul fluxului simplu.**
- Actual: «Fluxul **simplu** pentru un carusel/postare (Andreea, 2026-10-11): **textul il scrie executantul** (la EDUCATIONAL/MIXT: `research` ruleaza inainte de scris; `agent-carusel` pentru carusel, `agent-postare` pentru postare; orchestratorul NU scrie textele de pe imagini — Andreea, 2026-10-19; citeste intai `GRESELI-CARE-NU-SE-REPETA.md`; argument in 3 propozitii, fraze intregi ca o prietena, fara note lungi in fisier; **minimum 5 variante de hook**) → **`director-marketing` alege hook-ul si da avizul** (regula veche, confirmata de Andreea 2026-10-13, A9) → **DACA textul contine o experienta/recenzie PROPUSA»
- Propus: «Fluxul **simplu** pentru un carusel/postare (Andreea, 2026-10-11; ordinea hook-ului: 18.11, «Întâi era ca se propun hook urile, dupa se alege hook ul dupa se generează postarea si dupa urmează verificările»): (la EDUCATIONAL/MIXT: `research` ruleaza inainte de scris) **executantul propune intai hook-urile (minimum 5 variante, in fisierul lui; `agent-carusel` pentru carusel, `agent-postare` pentru postare)** → **`director-marketing` alege hook-ul si da avizul** → **executantul scrie textul pe hook-ul ales** (orchestratorul NU scrie textele de pe imagini — Andreea, 2026-10-19; citeste intai `GRESELI-CARE-NU-SE-REPETA.md`; argument in 3 propozitii, fraze intregi ca o prietena, fara note lungi in fisier) → **DACA textul contine o experienta/recenzie PROPUSA»
- Câștigă: `preferinte.md` «2026-11-18 — Ordinea fluxului…» (rd. 1218–1219) față de regula din 13.10 (A9, `preferinte.md:319`). Se șterge «(regula veche, confirmata de Andreea 2026-10-13, A9)», înlocuită.

**G1.2 (lot 8) — rd. 143, finalul paragrafului.**
- Actual: «pașii fluxului simplu (scriere de către executant → director: hook + aviz → citire → `verificator-fapte` → `auditor-copywriting`) sunt cerți»
- Propus: «pașii fluxului simplu (hook-uri propuse de executant → director: hook + aviz → scriere de către executant → citire → `verificator-fapte` → `auditor-copywriting`) sunt cerți»
- Lângă ea, ținta: «tinta, 13.11: ~5–6 apeluri de agent pe postare, fara reverificari — executant, director, …» — cu ordinea nouă executantul e chemat de două ori; vezi X4 (nu o modific fără decizia ei).

**G1.3 (lot 5, K2) — rd. 143, auditorul.**
- Actual: «sugestiile i se arata Andreei integral; 23.10: dupa ce aplici doar sugestiile alese de ea, NU il mai rulezi a doua oara; 27.10: propozitiile schimbate astfel primesc doar control mecanic Grep;»
- Propus: «sugestiile (preferintele editoriale) le decide echipa: executantul, cu directorul la nevoie, cu motiv scris in fisier; Andreei i se raporteaza dupa, scurt (24.11; raman ale ei doar cuvantul ales explicit de ea si experienta propusa); 23.10: dupa ce executantul aplica doar sugestiile optionale, NU il mai rulezi a doua oara (vezi X5); 27.10: propozitiile schimbate astfel primesc doar control mecanic Grep;»
- Câștigă: `preferinte.md` rd. 1278–1280 (24.11 seara). Detaliu NOU: «alese de ea» apare și în G2, G4, G8.

**G1.4 (lot 3, K4) — rd. 143, Partea B.**
- Actual: «si **Partea B, reguli** — pe tot fisierul: fiecare regula»
- Propus: «si **Partea B, reguli** — pe textele publicate (textul slide-urilor si caption-urile; 24.11), cu acces la tot fisierul pentru Fisa de surse: fiecare regula»
- Câștigă: `preferinte.md` rd. 1286 («Nu trebuie tot fișierul»).

**G1.5 (lot 6, K5) — rd. 145, prima propoziție.**
- Actual: «și îi spune **ce constată** (ce înțelege, ce nu se leagă, ce întreabă un cititor).»
- Propus: «și notează **ce constată** (ce înțelege, ce nu se leagă, ce întreabă un cititor).»
- Câștigă: `CLAUDE.md:145` ultima propoziție (deja aplicată) + `preferinte.md` rd. 1302–1305, 1316 (b). Acum aceeași alineat se contrazice singur.

**G1.6 (lot 14) — rd. 146.**
- Actual: «orchestratorul le copiaza langa continut si ruleaza `verificator-imagini` (compara cu pozele reale, `context/reguli_imagini.md` §5) inainte sa spuna „bun”.»
- Propus: «… inainte sa transmita verdictul lui `verificator-imagini` (BUN / DE REFACUT / NEVERIFICAT).»
- Câștigă: `preferinte.md` rd. 1289 («Verific» = orchestratorul verifică direct; altfel spui exact ce faci).

**G1.7 (lot 10, K8) — rd. 7 (ordinea unică de citire), ancoră.**
- Actual (finalul): «`STARE.md` (ce e deschis acum) se citește la început de sesiune, după `00`, de sesiunea principală (`CLAUDE.md` din rădăcină).»
- Propus (se adaugă după): «`LIMITE-CE-POT-FACE.md` (rezumatul limitelor orchestratorului, cu trimiteri la intrările din `preferinte.md`; la diferență câștigă intrarea) se citește de orchestrator imediat după `orchestrator.md`, «Limite de rol».»
- Depinde de X7 (dacă ea alege registrul nou A2, ancora se mută pe acela).

**G1.8 (lot 10, K8) — rd. 155 (arborele proiectului).**
- Actual: «├── STARE.md               ← ce e deschis acum (starea planului, ce așteaptă de la ea)»
- Propus (se adaugă două rânduri după): «├── LIMITE-CE-POT-FACE.md  ← rezumat al limitelor orchestratorului (24.11; nu regulă nouă; la diferență câștigă `context/preferinte.md`)» și «├── sablon-PENTRU-ANDREEA.md ← șablonul fișierului «PENTRU-ANDREEA» (24.11; `orchestrator.md`, «Fișierul PENTRU-ANDREEA»)».

### G2. `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (fișierul ei de reguli scurte: schimbare doar cu «da» explicit pe text)

**G2.1 (lot 8, K6) — rd. 17, pct. 11.**
- Actual: «executantul scrie (min. 5 hook-uri; orchestratorul NU scrie textele, 19.10) → directorul alege hook-ul și dă avizul → (dacă are experiență/recenzie PROPUSĂ: întrebi aprobarea, 21.10) → citești tu →»
- Propus: «executantul propune hook-urile (min. 5, 18.11) → directorul alege hook-ul și dă avizul → executantul scrie textul pe hook-ul ales (orchestratorul NU scrie textele, 19.10) → (dacă are experiență/recenzie PROPUSĂ: întrebi aprobarea, 21.10) → citești tu →»

**G2.2 (lot 5, NOU) — rd. 18, pct. 12.**
- Actual: «Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): textul schimbat DOAR cu sugestiile alese de ea din raportul auditorului nu mai trece prin auditor;»
- Propus: «Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): textul schimbat DOAR cu sugestiile opționale din raportul auditorului, aplicate de executant (24.11), nu mai trece prin auditor (vezi X5);»

### G3. `content_agent/REGULI-COMUNE.md`

**G3.1 (lot 3, K4) — rd. 24, §4.**
- Actual: «Excepție: `auditor-copywriting`, în Partea A, citește orb, doar textele de publicat, fără note, `knowledge/`, Fișa de surse sau brief (fișa lui, 13.11.2026); Partea B citește tot fișierul.»
- Propus: «… (fișa lui, 13.11.2026); Partea B are acces la tot fișierul (Fișa de surse, rapoarte), dar auditează doar textele publicate: textul slide-urilor și caption-urile (Andreea, 24.11).»

**G3.2 (lot 3, K4) — rd. 28, §5.**
- Actual: «`auditor-copywriting` (Partea B) face controlul mecanic (grep pe tot fișierul) și raportează diferențele, fără să decidă singur o contradicție factuală.»
- Propus: «`auditor-copywriting` (Partea B) face controlul mecanic (grep pe textele publicate: textul slide-urilor și caption-urile) și raportează diferențele, fără să decidă singur o contradicție factuală.»

### G4. `content_agent/orchestrator.md`

**G4.1 (lot 6) — rd. 9, «Limite de rol» pct. 3.**
- Actual: «(a) citirea textului ca un cititor nou, înainte să-l dea Andreei, și raportarea a ce constată; (b) controlul mecanic Grep doar pe propozițiile modificate cu sugestiile alese de ea (cuvinte din «Cuvinte de evitat», marcaje rămase, limite de format);»
- Propus: «(a) citirea textului ca un cititor nou, înainte să-l dea Andreei, și notarea a ce constată (ajunge la ea doar dacă cere decizia ei; 24.11); (b) controlul mecanic Grep doar pe propozițiile modificate cu sugestiile opționale aplicate de executant (cuvinte din «Cuvinte de evitat», marcaje rămase, limite de format);»

**G4.2 (lot 6, lot 8, K6) — rd. 18, «Ce face» pct. 2.**
- Actual: «**Trimite textul la scris executantului** (`agent-carusel` / `agent-postare`; orchestratorul NU scrie textele de pe imagini, Andreea 19.10), cu minimum 5 variante de hook în fișier; `director-marketing` alege hook-ul și dă avizul; apoi (dacă textul are o experiență PROPUSĂ: întrebarea de aprobare din pasul 4, înainte de verificatori) orchestratorul îl citește ca un cititor nou și îi spune Andreei ce a constatat.»
- Propus: «**Pornește executantul** (`agent-carusel` / `agent-postare`) **întâi pentru hook-uri**: minimum 5 variante în fișier; `director-marketing` alege hook-ul și dă avizul; **apoi executantul scrie textul pe hook-ul ales** (orchestratorul NU scrie textele de pe imagini, Andreea 19.10; ordinea hook-ului: 18.11); apoi (dacă textul are o experiență PROPUSĂ: întrebarea de aprobare din pasul 4, înainte de verificatori) orchestratorul îl citește ca un cititor nou și notează ce a constatat (ajunge la Andreea doar dacă cere decizia ei).»

**G4.3 (lot 5, NOU) — rd. 22, pasul 3c.**
- Actual: «iar sugestiile (preferințele editoriale) i se arată integral, din raportul lui. **După ce aplic doar sugestiile alese de ea, NU mai rulez auditorul a doua oară (Andreea, 23.10, `preferinte.md`); prompturile i se dau imediat după decizia ei.** Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): textul schimbat DOAR cu sugestiile alese de ea din raportul auditorului nu mai trece prin auditor;»
- Propus: «iar sugestiile (preferințele editoriale) le decide echipa: executantul le aplică sau nu, cu motiv scris în fișier (Andreea, 24.11), iar mie îmi raportează după, scurt. **După ce executantul aplică doar sugestiile opționale, NU mai rulez auditorul a doua oară (Andreea, 23.10, `preferinte.md`; vezi X5); fișierul PENTRU-ANDREEA se întocmește imediat după aceea.** Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): textul schimbat DOAR cu sugestiile opționale aplicate de executant nu mai trece prin auditor;»
- Observație: textul actual spune și «prompturile i se dau imediat», dar `orchestrator.md:66` și 24.11 spun că i se dă fișierul PENTRU-ANDREEA la final; propunerea le aliniază.

**G4.4 (lot 7) — rd. 27, pct. 5: DECIZIE X2, vezi §5.**

**G4.5 (lot 5, NOU) — rd. 29, pct. 7.**
- Actual: «(excepție, 27.10: textul schimbat doar cu sugestiile alese de ea din raportul auditorului primește control mecanic Grep, nu auditor; vezi 3c)»
- Propus: «(excepție, 27.10: textul schimbat doar cu sugestiile opționale aplicate de executant primește control mecanic Grep, nu auditor; vezi 3c)»

**G4.6 (lot 8, K6) — rd. 39, «Fluxul simplu».**
- Actual: «- **Scrie textul:** executantul (`agent-carusel` / `agent-postare`), NU orchestratorul (Andreea, 19.10), cu minimum 5 variante de hook; directorul alege hook-ul și dă avizul de hook/idee.»
- Propus: «- **Hook-uri și text:** executantul (`agent-carusel` / `agent-postare`) propune întâi minimum 5 variante de hook; directorul alege hook-ul și dă avizul de hook/idee; apoi executantul scrie textul pe hook-ul ales. Textul nu îl scrie orchestratorul (Andreea, 19.10; ordinea hook-ului: 18.11).»

**G4.7 (lot 14) — rd. 42.**
- Actual: «- **După ce Andreea trimite imaginile:** orchestratorul rulează `verificator-imagini` (compară cu pozele reale), apoi spune „bun” — dar nu peste un «NEVERIFICAT» (GRESELI 23–24); a doua cheie e ochiul ei înainte de postare (22.10).»
- Propus: «… orchestratorul rulează `verificator-imagini` (compară cu pozele reale), apoi transmite verdictul lui — dar nu un «bun» peste un «NEVERIFICAT» (GRESELI 23–24); a doua cheie e ochiul ei înainte de postare (22.10).»

**G4.8 (K9) — rd. 60, «Rapoarte de verificare».** Sursă: X6.
- Actual (finalul primei propoziții): «**Toate rapoartele de verificare (fapte, arbitru, imagini, auditor-copywriting; `auditor-reguli` scrie în `content_agent/audit/`) se scriu în `outputs/<tip>/_verificari/` (26.10, loc unic).**»
- Propus (se adaugă după): «**Dacă un agent nu poate scrie fișierul, își dă raportul COMPLET în răspuns, iar orchestratorul îl salvează neschimbat la aceeași cale, ca transcriere (Andreea, 18.11: «Așa au toți agenții»); numele fix rămâne.**»

**G4.9 (lot 3) — rd. 61–62.**
- Actual (rd. 61): «Pentru Partea B (abia după ce el a scris Partea A) fișierul îi dă acces la tot conținutul, la Fișa de surse și la rapoartele existente.»
- Propus: «… fișierul îi dă acces la tot conținutul, la Fișa de surse și la rapoartele existente, dar auditează doar textele publicate (textul slide-urilor și caption-urile; 24.11).»
- Actual (rd. 62): «(2) pentru Partea B calea fișierului de conținut întreg (cu Fișa de surse),»
- Propus: «(2) pentru Partea B calea fișierului de conținut (cu Fișa de surse; acces, nu scop: auditează textele publicate),»

**G4.10 (lot 12) — rd. 66, «Fișierul PENTRU-ANDREEA».**
- Actual: «Îl completezi tu prin copiere exactă din fișierul verificat al executantului, fără text nou;»
- Propus: «Textele de publicat și prompturile le copiezi exact din fișierul verificat al executantului, fără text nou; secțiunea «Ce ai de făcut» o completezi tu după șablon (ordinea, ora din plan, citirile, sunetul propus de director);»
- Câștigă: `preferinte.md` rd. 1295–1300 (copiere exactă) + șablonul `sablon-PENTRU-ANDREEA.md:11–16`, care nu se poate respecta altfel.

### G5. `content_agent/LIMITE-CE-POT-FACE.md`

**G5.1 (lot 8) — rd. 10, pct. 4.**
- Actual: «4. Ordinea fluxului: hook-uri propuse, directorul alege, executantul scrie, verificările; sugestiile se aplică în buclă. → «2026-11-18 — Ordinea fluxului: hook înainte de text; sugestiile verificărilor se aplică în buclă».»
- Propus: «4. Ordinea fluxului: hook-uri propuse, directorul alege, executantul scrie, verificările; sugestiile se aplică de la verificări, iar reparația după cele două verificări se face O SINGURĂ DATĂ (24.11). → «2026-11-18 — Ordinea fluxului: hook înainte de text; sugestiile verificărilor se aplică în buclă»; «2026-11-24 (noaptea) — Reverificarea după reparații se face pe TOT textul publicat».»
- Am evitat «agentul care le-a dat reverifică» (formularea din rd. 1219 e parafraza orchestratorului; vezi X5).

**G5.2 (lot 10) — rd. 3, antet.** Propus, după «Orchestratorul îl citește înainte să acționeze»: «(ancora: `CLAUDE.md`, ordinea unică de citire)» (după aprobarea G1.7).

**G5.3 (lot 11) — rd. 30, «Ce nu face niciodată singur».**
- Actual: «Nu postează; nu ridică o pauză; nu extinde o sarcină; nu decide strategia editorială (ce se postează, când, cu ce unghi); nu pornește agenți pe o idee care nu e în planul aprobat.»
- Variantă A (cu citare, fără «nu ridică o pauză»): «Nu postează (`CLAUDE.md`, «Nu publici nimic direct»); nu extinde o sarcină (→ «2026-11-24 (noaptea) — Formulări precise…»); nu pornește agenți pe o idee care nu e în planul aprobat (→ «2026-11-20 — Agenții se pornesc doar pentru ce e aprobat în plan»; «2026-11-24 — O idee nouă a ei nu pornește agenți…»); nu decide strategia editorială (ce se postează, când, cu ce unghi): `orchestrator.md`, «Limite de rol» pct. 1 și 8.»
- Variantă B: ștergerea rândului (dacă nu vrea nimic fără sursă).
- Motiv: «nu ridică o pauză» nu are intrare; azi pauza a fost ridicată de ea (rd. 1276, `preferinte.md`: «Pauza din plan se ridică doar pentru acest lanț»). Nu e BLOCANT, e text neacoperit.

### G6. `content_agent/prompts/director_marketing.md`

**G6.1 (lot 8, K6) — rd. 21.**
- Actual: «- **Aviz de hook si idee (2026-10-13), INAINTE de verificatori** (fluxul simplu): alegi hook-ul din cele minimum 5 variante propuse in text (dupa `tone_of_voice.md`, „Hook-uri”, cu motivul intr-o fraza) si confirmi ca ideea/brief-ul se potrivesc planului.»
- Propus: «- **Aviz de hook si idee (2026-10-13; ordinea: 18.11), INAINTE de scrierea textului si de verificatori** (fluxul simplu): alegi hook-ul din cele minimum 5 variante propuse de executant (dupa `tone_of_voice.md`, „Hook-uri”, cu motivul intr-o fraza) si confirmi ca ideea/brief-ul se potrivesc planului.»

**G6.2 (lot 9, K7) — rd. 75.**
- Actual: «> **Calendar/plan:** pauza e activa din 14.11 (Andreea); regula e in `CLAUDE.md` («Calendar/plan»).»
- Propus: «> **Calendar/plan:** planul activ e cel din `context/plan_continut.md`; regula e in `CLAUDE.md` («Calendar/plan»).»

### G7. `.claude/agents/verificator-fapte.md`

**G7.1 (lot 1, K3) — rd. 29, §2 pct. 4.**
- Actual: «… (`REGULI-COMUNE.md`, secțiunea 5; punctele 5–7 de la „Regulile specifice”), în TOT fișierul livrat, inclusiv hook-urile nealese. La EDUCAȚIONAL …»
- Propus: «… (`REGULI-COMUNE.md`, secțiunea 5; punctele 5–7 de la „Regulile specifice”), în textul slide-urilor și în caption-uri (regula 7). La EDUCAȚIONAL …»
- Câștigă: `preferinte.md` rd. 1283–1285. Contradicția: rd. 29 vs rd. 43 din aceeași fișă («NU verifici … variantele de hook»).

**G7.2 (K9) — rd. 90, «Ieșiri».** Sursă: X6.
- Actual (finalul): «un singur raport final, la reverificare se suprascrie; cele vechi trec în `outputs/<tip>/_verificari/`).»
- Propus (se adaugă): «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale, ca transcriere (18.11).»

**G7.3 — rd. 3, 10, 21 și 43 (alt text, hashtag-uri, titlu TikTok): DECIZIE D3, vezi §5.**

### G8. `.claude/agents/auditor-copywriting.md`

**G8.1 (lot 3, K4) — rd. 3 (descrierea).**
- Actual: «PARTEA B (reguli, tot fișierul): fiecare regulă din GRESELI-CARE-NU-SE-REPETA.md …»
- Propus: «PARTEA B (reguli, pe textele publicate): fiecare regulă din GRESELI-CARE-NU-SE-REPETA.md …»

**G8.2 (lot 3) — rd. 7.**
- Actual: «Partea A e ORBĂ (doar ecranele), Partea B primește tot fișierul.»
- Propus: «Partea A e ORBĂ (doar ecranele), Partea B are acces la tot fișierul, dar auditează doar textele publicate (24.11).»

**G8.3 (lot 5, lot 6) — rd. 79.**
- Actual: «**preferințe editoriale** (sugestii; nu blochează verdictul; le decide Andreea sau, la Studio, `creative-director`).»
- Propus: «**preferințe editoriale** (sugestii; nu blochează verdictul; le decide echipa: executantul, cu directorul la nevoie, cu motiv scris în fișier; la Studio, `creative-director`; rămân ale ei doar cuvântul ales explicit de ea și experiența propusă; 24.11).»

**G8.4 (lot 5) — rd. 173, punctul 11 din «Cum le aplici».**
- Actual: «Preferințele editoriale nu blochează verdictul, dar sugestiile i se arată Andreei integral, din raportul tău (23.10).»
- Propus: «Preferințele editoriale nu blochează verdictul; sugestiile le decide echipa (24.11): tu le dai în raport, cu ESENȚIAL vs OPȚIONAL.»

**G8.5 (lot 3) — rd. 191.**
- Actual: «**PARTEA B (abia după ce Partea A e scrisă în raport):** fișierul de conținut întreg, cu Fișa de surse;»
- Propus: «**PARTEA B (abia după ce Partea A e scrisă în raport):** fișierul de conținut (acces la tot, cu Fișa de surse; auditezi doar textele publicate);»

**G8.6 (K9) — rd. 196.** Sursă: X6.
- Actual: «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns. Nu modifici niciun alt fișier.»
- Propus: «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale, ca transcriere (18.11). Nu modifici niciun alt fișier.»

**G8.7 (lot 5, NOU) — rd. 211.**
- Actual: «- Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): după ce se aplică doar sugestiile alese de ea din raportul tău, nu mai ești rulat a doua oară;»
- Propus: «… după ce executantul aplică doar sugestiile opționale din raportul tău (24.11), nu mai ești rulat a doua oară (vezi X5);»

**G8.8 (lot 5) — rd. 212.**
- Actual: «- Orchestratorul nu-i dă Andreei prompturile și nu-i spune «poți genera» până nu ești GATA (23.10). Sugestiile i se arată integral, din raportul tău.»
- Propus: «- Orchestratorul nu-i dă Andreei prompturile și nu-i spune «poți genera» până nu ești GATA (23.10). Sugestiile opționale le decide echipa (24.11).»

**G8.9 — rd. 73 (Studio, grep pe prompturi): DECIZIE X1, vezi §5.**

### G9. `.claude/agents/agent-carusel.md`

**G9.1 (lot 8, K6) — rd. 19, §2 pct. 4.**
- Actual: «4. Scrii minimum 5 variante de hook; coperta poartă hook-ul ales de director.»
- Propus: «4. Întâi propui minimum 5 variante de hook, în fișierul de livrare, înainte de text; după ce directorul alege hook-ul (prin orchestrator), scrii textul pe hook-ul ales; coperta poartă hook-ul ales. (La Studio coperta o alege `creative-director`.)»

**G9.2 (lot 8) — rd. 106, §5 «După tine, în ordine».**
- Actual: «- **După tine, în ordine:** `director-marketing` alege hook-ul și dă avizul → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → …»
- Propus: «- **După hook-uri, în ordine:** `director-marketing` alege hook-ul și dă avizul → tu scrii textul pe hook-ul ales → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → …»

### G10. `.claude/agents/agent-postare.md`

**G10.1 (lot 8) — rd. 18, pct. 3.**
- Actual: «3. Scrii minimum 5 variante de hook; hook-ul e una, cel mult două propoziții scurte, la începutul caption-ului.»
- Propus: «3. Întâi propui minimum 5 variante de hook, în fișier, înainte de caption; după ce directorul alege hook-ul, scrii postarea pe hook-ul ales; hook-ul e una, cel mult două propoziții scurte, la începutul caption-ului.»

**G10.2 (lot 8) — rd. 93.**
- Actual: «- **După tine, în ordine:** `director-marketing` alege hook-ul din cele 5 și dă avizul → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → …»
- Propus: «- **După hook-uri, în ordine:** `director-marketing` alege hook-ul din cele 5 și dă avizul → tu scrii postarea pe hook-ul ales → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → …»

### G11. `.claude/agents/director-marketing.md`

**G11.1 (lot 8) — rd. 92, §5.**
- Actual: «- Primești de la orchestrator cererea, capturile, textul executantului cu minimum 5 hook-uri (la aviz) și, la cerere, rapoartele verificatorilor.»
- Propus: «- Primești de la orchestrator cererea, capturile, variantele de hook ale executantului (minimum 5, înainte de text; la aviz) și, la cerere, rapoartele verificatorilor.»

**G11.2 (lot 8) — rd. 96.**
- Actual: «- Avizul de hook și idee vine ÎNAINTE de verificatori;»
- Propus: «- Avizul de hook și idee vine ÎNAINTE de scrierea textului și de verificatori;»

### G12. `content_agent/prompts/instagram_carousel_prompt.md` și `instagram_post_prompt.md` (opțional, încredere mai mică)

- `instagram_carousel_prompt.md:117` și `instagram_post_prompt.md:75`: «VARIANTE HOOK (minimum 5, directorul alege): [1…5]» — neschimbat ca text; propun doar o notă în șablon: «(se scriu primele, înainte de text; textul se scrie după alegerea directorului; 18.11)». Am citit din prompturi doar rd. 28–47 (carusel) și rezultate Grep; alte locuri cu ordinea veche în ele NU sunt excluse (NEVERIFICAT).

### G13. `content_agent/verificare.md`

**G13.1 (lot 6, NOU) — rd. 200, §6.**
- Actual: «- [ ] **Citirea orchestratorului ca un om care vede postarea prima oara** (Andreea, 2026-09-30): slide cu slide; constatarile ii sunt spuse Andreei la livrare; firul nu se leaga → inapoi la agent.»
- Propus: «… slide cu slide; constatarile se noteaza (`_verificari/`) si ajung la Andreea doar daca cer decizia ei (24.11); firul nu se leaga → inapoi la agent.»

**G13.2 (lot 14, NOU) — rd. 218.**
- Actual: «… INAINTE ca orchestratorul sa spuna „bun” (§5).»
- Propus: «… INAINTE ca orchestratorul sa transmita verdictul lui (§5).»

**G13.3 — rd. 205 (coerența alt text/TikTok): D3, vezi §5.**

### G14. `content_agent/prompts/instagram_stories_prompt.md` (NOU)

- rd. 110. Actual: «Itemul Stories din plan se marcheaza „facut” ca orice item, doar daca exista plan activ (planul e acum pe pauza).»
- Propus: «Itemul Stories din plan se marcheaza „facut” ca orice item, doar daca exista plan activ.»
- Câștigă: `plan_continut.md:3` + `CLAUDE.md:58`. Nu apărea în rapoartele de azi; apare doar la rd. 110 (restul «pauza» din prompturi sunt condiționale: «cât planul e pe pauză …», adevărate, nu se aplică acum; nu cer modificare).

### G15. `content_agent/STARE.md` (fișier de evidență al orchestratorului; `orchestrator.md`, pct. 6a: nu cere aprobare, dar dau textul)

- rd. 6: «**PLANUL E PE PAUZĂ**; nu există plan activ.» → «Planul activ: `outputs/planuri/2026-11-23_11-29-plan.md` (23–29.11, aprobat de ea 22.11; indicator în `context/plan_continut.md`).»
- rd. 39: «(acum: pe pauză)» → «(acum: planul 23–29.11)».
- rd. 54: «- La reluarea planului: pauza e activă; planul 16–22.11 e aprobat, dar pus pe pauză.» → ștergere (depășit; planul 23–29.11 e activ).
- rd. 42 («Regula «sugestiile `auditor-copywriting` i se arată Andreei integral» … se bate cu decizia ei din 18.11 …») și rd. 45 («încă spun «text cu 5 hook-uri, apoi directorul alege»: de aliniat…»): după aplicarea lotului, se marchează «[APLICAT <data>]». Nu schimb cuvintele ei.

### G16. Fișiere cu dublu rol: șablon și rădăcină

**G16.1 (lot 12) — `content_agent/sablon-PENTRU-ANDREEA.md`, comentariul de sus (rd. 5).**
- Actual: «Se șterge acest comentariu din fișierul final. Fără note meta în fișierul final. Pentru o postare sau o poză singură: se scot secțiunile care nu se aplică (ex. «Text alternativ» pe imagine, «Imaginea N» multiple).»
- Propus (se adaugă): «La TIP: STUDIO: după secțiunea de prompturi se adaugă secțiunile de context cerute de `prompts/studio_campanie.md` («Predări», ultimul rând: produsul ales și de ce, cercetarea pe scurt, conceptele, povestea, rezultatele verificărilor, reminderul pentru eticheta nativă AI, «EXPERIENȚE PROPUSE (în vocea ta)»); la «Ce ai de făcut», pasul 1 (generarea imaginilor) vine după decizia ei finală (aprobă / respinge / cere ajustări), nu înainte.»
- Motiv: șablonul spune că ea generează imaginile imediat; `studio_campanie.md:22–23, 90` spun că decide întâi final. Nu e BLOCANT: la Studio câștigă `studio_campanie.md` (`REGULI-COMUNE.md` §6).

**G16.2 (lot 10, K8) — `/CLAUDE.md` (rădăcină), rd. 8.**
- Actual: «… și `content_agent/orchestrator.md`, în special «Limite de rol», imediat după `00`, înainte să delegi sau să modifici fișiere.»
- Propus: «… și `content_agent/orchestrator.md`, în special «Limite de rol», imediat după `00`, și `content_agent/LIMITE-CE-POT-FACE.md`, înainte să delegi sau să modifici fișiere.»
- Depinde de X7.

### G17. `content_agent/context/preferinte.md` (jurnal; orchestratorul scrie intrările, pasul 6)

- **Marcaj la rd. 1267** (lot 13), la sfârșitul intrării: «[ÎNLOCUIT de intrarea «2026-11-24 (noaptea) — Modificări aprobate de ea («Aprob tot»): fișierul PENTRU-ANDREEA, șablon, la final»: formatul stă în `sablon-PENTRU-ANDREEA.md`]» (același stil ca «[RETRAS]» de la rd. 1272 și 1321).
- **Marcaje la rd. 1213 și 1219:** după aplicarea G1–G11, «[APLICAT <data> în …]» (acum scriu «Neaplicat încă în text»).
- **Intrări noi (lot 10), propuse ca schelet; cuvintele ei exacte le confirmă orchestratorul din conversație** (eu le-am luat din antetele fișierelor, nu din jurnal; grep pe `preferinte.md`: «Il poti crea» și «Da, fă-l acum» nu apar):
  - «## 2026-11-24 (noaptea) — `LIMITE-CE-POT-FACE.md` creat la cererea ei (Andreea: «Il poti crea si in repo si pe main») — Rezumat al limitelor orchestratorului, cu trimiteri la intrările datate; nu regulă nouă; la diferență câștigă intrarea. Fișier: `content_agent/LIMITE-CE-POT-FACE.md`.»
  - «## 2026-11-24 (noaptea) — Șablonul `sablon-PENTRU-ANDREEA.md` creat la cererea ei (Andreea: «Da, fă-l acum») — Structura din fișierele Jo 26 și Sa 28; completat de orchestrator la final; vezi intrarea «Modificări aprobate de ea («Aprob tot»)».»
- **Intrare de aplicare a lotului A1:** după aprobare și aplicare, pasul 6 al protocolului (intrare datată cu ce s-a aprobat, pe fișiere).

### G18. Verificările imaginilor și rapoarte (K9, completare)

- `.claude/agents/verificator-imagini.md:81` («**Livrezi:** raportul `<nume-continut>.imagini.md`, în `outputs/<tip>/_verificari/` (un singur raport final; la reverificare se suprascrie).») → se adaugă: «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat (18.11).» Sursă: X6.
- `.claude/agents/arbitru.md:46` («Fișierul `content_agent/outputs/<tip>/_verificari/<conținut>.arbitru.md`.») → aceeași propoziție adăugată. Sursă: X6.

## 4. Grupa «decizii cu text deja propus» (nu cer decizie nouă, dar le semnalez)

- X4 — **Ordinea nouă a hook-ului vs ținta «~5–6 apeluri» (NOU).** `CLAUDE.md:143`: «tinta, 13.11: ~5–6 apeluri de agent pe postare, fara reverificari — executant, director, `research` …». Cu ordinea din 18.11 executantul e chemat de două ori (hook-uri, apoi text). Nu e conflict de reguli (e țintă, nu obligație), dar cifra nu mai e adevărată. Variante pentru ea: (a) ținta numără agenți, nu apeluri (text: «~5–6 agenți pe postare»); (b) ținta devine «~6–7 apeluri» (executantul de două ori). Nu am propus text; după decizia ei se schimbă o frază în `CLAUDE.md:143` și în `director-marketing.md`/`agent-carusel.md` unde apare ținta (necitite în acest punct: NEVERIFICAT).
- X5 — **Reverificarea după sugestii (NOU, ambiguitate).** `GRESELI:18`, `CLAUDE.md:143`, `orchestrator.md:22`, `auditor-copywriting.md:211` spun (23.10, 27.10): după ce se aplică DOAR sugestiile opționale, auditorul NU se mai rulează, doar Grep. `preferinte.md` rd. 1219 (18.11) spune: «sugestiile verificărilor se aplică în aceeași buclă, de executant, iar agentul care le-a dat reverifică». În același rând, cuvintele ei verbatim sunt «Inclusiv sugestiile se aplică de la verificările!!», fără «reverifică»; partea «reverifică» pare parafraza orchestratorului. Dacă e a ei, 18.11 câștigă (mai nouă) și excepția 23.10/27.10 cade; dacă nu e, nu e conflict. Am scris propunerile (G1.3, G2.2, G4.3, G8.7, G5.1) fără să aleg: păstrează excepția cu trimitere «vezi X5». De decis: după sugestii opționale aplicate de executant, auditorul reverifică sau doar Grep?

## 5. Ce depinde de o decizie a ei (fără text propus sau cu variante)

**D3 (alt text, hashtag-uri, titlu TikTok în scopul verificatorilor).** Locuri: `verificator-fapte.md:3, 10, 21` («coerența dintre slide-uri, caption, alt text și TikTok»; «… varianta TikTok, alt text, hashtag-uri») și `verificare.md:205` («coerenta intre slide-uri/caption/alt text/TikTok») vs `verificator-fapte.md:43` («Hashtag-urile, titlul TikTok și alt textul nu fac parte din scop decât dacă cererea ei le cere») și `preferinte.md` rd. 1283 (scopul: textul slide-urilor + descrierile/caption-urile; nu numește alt textul și hashtag-urile). 24.11 nu acoperă punctul: neacoperit, nu conflict între reguli la fel de noi.
- **Varianta A («în scop»):** `verificator-fapte.md:43`: «Hashtag-urile, titlul TikTok și alt textul nu fac parte din scop decât dacă cererea ei le cere.» → «Titlul TikTok, hashtag-urile și alt textul fac parte din descrierile asociate postărilor și se verifică factual (nume de produs, nuanță, cifre), împreună cu caption-urile.»; tabelul de acoperire (§6 pct. 5) primește aceleași elemente; `auditor-copywriting.md` pct. 19 (rd. 71): «caption-urile (caption IG, caption TikTok)» → «caption-urile (caption IG, caption TikTok), titlul TikTok și hashtag-urile». Rd. 3, 10, 21 și `verificare.md:205` rămân.
- **Varianta B («în afara scopului»):** rd. 3 → «coerenta intre textul slide-urilor si caption-uri (IG si TikTok)»; rd. 10 → «coerența dintre textul slide-urilor și caption-uri (IG și TikTok)»; rd. 21 → «4. **Coerența între texte:** același fapt apare identic în slide-uri, caption IG și caption TikTok.»; `verificare.md:205` → «coerenta intre textul slide-urilor si caption-uri (IG si TikTok)». Rd. 43 rămâne.
- Sub-întrebare: titlul TikTok (pe ecran la public) intră sau nu. Eu nu aleg.

**D4 (cuvintele ei din 14.11: «Planul e pe pauză»).** `abordare-noua/00:13` («**Aplicate cu aprobarea ei (14–15.11):** … Planul e pe pauză.»), `00:12` («planul pe PAUZĂ (reia ea)»), `02:3` («Planul e pe pauză; nu schimbă planul până reia ea.»). Sunt datate 14.11; azi planul 23–29.11 e activ. Câștigă pentru conflict `abordare-noua/` (nu se bate cu regula nouă, e istoric), dar un cititor nou le ia ca stare. Variante: (a) lăsate ca atare, cu dată («14.11»); (b) se adaugă după propoziție «(pauza s-a încheiat la aprobarea planului 23–29.11, 22.11)»; (c) rescrise. Fără text în `02` (verbatim ei). Pe lângă: `00:11` («**Ce conține:** 01 … 05 analiza de duminică») nu menționează `06` și `07`, deși `00:3` menționează `07`: propun doar adăugarea indexului «· 06 brieful seriei Studio · 07 art direction pentru carusele (19.11)» după aprobarea ei (este fișierul-index, nu cuvintele ei verbatim).

**D8 (K1: estetica caruselelor: `07` vs `identitate_vizuala.md` / `reguli_imagini.md` / `agent-carusel.md`).**
- Citate A: `identitate_vizuala.md:27` («Lumina naturala, aspect de viata reala — nu de reclama; temperatura luminii … se alege dupa idee»), `:45` («nude, roz pudrat, piersica sau, dupa idee, antracit, ivory, gri rece»), `reguli_imagini.md:20` («implicit lumină naturală de fereastră»), `agent-carusel.md:58` («implicit lumină naturală, paleta din `identitate_vizuala.md` (flexibilă)»), profilul `§7:43` («naturală, curată, premium, dar să nu arate ca reclamă»).
- Citate B: `abordare-noua/07:13–17` («Estetică: luxury beauty editorial»; «Paletă: blush pink, warm peach, ivory, chocolate brown»; «studio photography, macro details, soft directional lighting»), `00-CITESTE-ma.md:3` (07 = direcție în vigoare), `agent-carusel.md:59` (25a, obligatoriu la toate caruselele).
- Câștigă: `07` (19.11), la carusele; mai nouă decât `03`/`04` (14.11) și decât profilul (06.10). Ce nu e clar și îi aparține: dacă «luxury editorial / studio photography» înlocuiește «viață reală» și la ce formate, stilul pentru Beauty Diaries (`03:3` — fără stil) și excepția The Beauty Club la «niciun slide cu iconiță» (`STARE.md:9`).
- **Varianta V1 (trimitere minimă, doar carusele; se deduce din ordinea de prioritate):** `identitate_vizuala.md` rd. 27, începutul regulii 5: se adaugă «(La carusele: estetica, paleta, fotografia și lumina din `abordare-noua/07-art-direction-beauty-editorial.md`, Andreea 19.11, au prioritate; mai jos, restul formatelor.)»; rd. 45 (paleta) la fel: «La carusele paleta e cea din `07` (blush pink, warm peach, ivory, chocolate brown); mai jos, restul.»; `reguli_imagini.md:20`: «implicit lumină naturală de fereastră» → «implicit lumină naturală de fereastră; la carusele, «soft directional lighting» (`abordare-noua/07`)»; `agent-carusel.md:58`: «implicit lumină naturală, paleta din `identitate_vizuala.md` (flexibilă)» → «la carusele estetica, paleta și lumina din `07` (punctul 25a); lumina naturală și paleta din `identitate_vizuala.md` rămân doar unde `07` nu spune altceva».
- **Varianta V2 (`07` pentru tot conținutul de feed):** aceleași locuri, fără «la carusele»; mută și profilul §7 («să nu arate ca reclamă»): mai mare, cere decizia ei.
- **Varianta V3 (nu se atinge nimic, doar nota «de decis» în `STARE.md`):** conflictul rămâne în text, dar `agent-carusel.md` (25a) îl rezolvă în practică. Nu recomand: cititorii fișelor vechi îl pierd.
- Nu propun text pentru Beauty Diaries și Beauty Club (decizii de conținut vizual ale ei).

**X1 (lot 4, Studio: grep pe fișierul de prompturi).** A: `auditor-copywriting.md:73` (punctul 21) și `studio_campanie.md:34` (pct. 9): «control mecanic (grep) pe fișierul textelor ȘI pe fișierul de prompturi al `visual-designer`». B: `auditor-copywriting.md:71` («Nu cuprind prompturile»), `:21` («nu auditezi prompturile»), `preferinte.md` rd. 1286. Câștigă 24.11 (rd. 1286), dar nu menționează Studio. Variante: (a) Studio rămâne excepție (se scrie în `auditor-copywriting.md:71`: «Excepție Studio: grep și pe fișierul de prompturi al `visual-designer` (`studio_campanie.md`, «Detalii de execuție» pct. 9)»); (b) se șterge «ȘI pe fișierul de prompturi …» din `:73` și din `studio_campanie.md:34` (nimeni nu mai caută logo/slogan/«AI» în prompturi; riscul rămâne la `verificator-imagini`). `visual-designer.md` nu l-am citit integral: NEVERIFICAT dacă are propria verificare a prompturilor.

**X2 (lot 7, `orchestrator.md:27`, pct. 5).** Actual: «Tot ce declară un agent ca nerespectat sau necitit ajunge la Andreea în același mesaj.» Rd. 1302–1305 păstrează «conflictele de reguli și orice abatere»; «necitit» e abatere de la `REGULI-COMUNE.md` §4 sau nu? Variante: (a) rămâne ca acum (necitit = abatere = se anunță), fără modificare; (b) «Conflictele de reguli și abaterile (ale agenților sau ale orchestratorului) se anunță Andreei în același mesaj. Ce declară un agent ca necitit sau NEVERIFICAT oprește «gata» (GRESELI 24) și se repară de echipă; ajunge la Andreea doar dacă cere decizia ei sau rămâne BLOCANT.»

**X3 (lot D6).** Ea a permis azi (rd. 1285–1286) modificări directe în fișele `verificator-fapte` și `auditor-copywriting`, fără pasul 1 al protocolului. Nu cere text; cere doar confirmarea că rămân așa.

**X6 (K9, sursa).** Singura sursă a deciziei «Așa au toți agenții» (18.11) este `STARE.md:48`, care o citează; în `preferinte.md` nu există (Grep: «au toți agenții» apare doar în `STARE.md`). Textele G4.8, G7.2, G8.6, G18 se pot aplica doar după ce orchestratorul confirmă cuvintele ei din conversație și le trece în jurnal; până atunci rămân propuneri.

**X7 (A2 vs ancora lui `LIMITE`).** Dacă ea aprobă registrul nou «Decizii în vigoare» (A2, D2 din raportul de analiză), G1.7, G1.8, G5.2, G16.2 se rescriu pentru acel fișier. Altfel se aplică ca mai sus. Nu cere text acum.

## 6. Verificarea textelor propuse față de regulile existente

- Nicio propunere nu cere o regulă nouă: toate aliniază text vechi la o intrare mai nouă (`preferinte.md` 18.11, 24.11) sau repară o referință. Excepțiile (G5.3, G16.1, G17 intrările noi, G18) sunt marcate cu motiv.
- G1.1/G2.1/G4.2/G4.6/G6.1/G9/G10/G11 (ordinea hook → text) nu se bat cu `tone_of_voice.md:90` («Executantul propune minimum 5 variante; directorul o alege») și nici cu `CLAUDE.md:144` («Hook-ul»): le confirmă.
- G1.3/G4.3/G8.4/G8.8 nu contrazic GRESELI 5 («Formularea o decide echipa»); confirmă rd. 1213 și 1279.
- G1.5/G4.1/G4.2/G13.1 nu contrazic «Limite de rol» pct. 5 (raportul cerut explicit de ea se dă integral): vizează constatările de citire din fluxul postărilor.
- Pot interfera: G1.2/X4 (ținta de apeluri) și X5 (reverificare). Marcate.
- `orchestrator.md:66` și G4.10: nu extind rolul orchestratorului (copiere exactă); secțiunea «Ce ai de făcut» nu e text de publicat.

## 7. Ordinea de aplicare și lista fișierelor atinse (pentru auditul pe lot, pasul 5)

Dacă aprobă tot ce are text: 1) GRESELI (G2); 2) `CLAUDE.md` (G1, G1.7–G1.8 după X7); 3) `REGULI-COMUNE.md` (G3); 4) `orchestrator.md` (G4); 5) `LIMITE-CE-POT-FACE.md` (G5); 6) fișele: `verificator-fapte.md`, `auditor-copywriting.md`, `agent-carusel.md`, `agent-postare.md`, `director-marketing.md` (G7–G11), `verificator-imagini.md`, `arbitru.md` (G18); 7) `verificare.md` (G13); 8) prompturile `director_marketing.md`, `instagram_stories_prompt.md` (G6, G14), opțional `instagram_carousel_prompt.md`, `instagram_post_prompt.md` (G12), `studio_campanie.md` (X1, dacă b); 9) `sablon-PENTRU-ANDREEA.md` (G16.1); 10) `/CLAUDE.md` (G16.2); 11) `STARE.md` (G15); 12) `preferinte.md` (G17). Pentru fiecare, text exact aprobat; fără rescrieri (protocol, pasul 4). Apoi pornesc din nou, la cererea ei, pe lot: `audit/2026-11-24-a1-texte-exacte-lot-dupa-aplicare.md`.

## 8. Evidența citirii

**Citite integral, la zi, în această rulare:**
- `delegari/cereri/2026-11-24-auditor-reguli-a1-texte-exacte.md` (1–7); `GRESELI-CARE-NU-SE-REPETA.md` (1–30); `context/abordare-noua/00-CITESTE-ma.md` (1–13), `03` (1–19), `04` (1–13), `07` (1–47); `REGULI-COMUNE.md` (1–45); `.claude/agents/auditor-reguli.md` (1–86)
- `content_agent/CLAUDE.md` rd. 1–179 direct; restul (arborele de la rd. 180, Roadmap) din textul primit în contextul sesiunii; `/CLAUDE.md` (1–29)
- `orchestrator.md` (1–66); `verificare.md` (1–218); `unelte.md` (1–31); `LIMITE-CE-POT-FACE.md` (1–30); `sablon-PENTRU-ANDREEA.md` (1–75); `context/plan_continut.md` (1–3)
- `.claude/agents/verificator-fapte.md` (1–113), `auditor-copywriting.md` (1–222), `agent-carusel.md` (1–119), `agent-postare.md` (1–103), `director-marketing.md` (1–110)
- `context/instagram_brand_strategy_profile.md` (1–65), `context/identitate_vizuala.md` (1–74), `context/reguli_imagini.md` (1–65)
- `prompts/studio_campanie.md` (1–94), `prompts/director_marketing.md` (1–154)
- `audit/2026-11-24-analiza-proiect-imbunatatiri.md` (1–274), `audit/2026-11-24-lot-reguli-zilei.md` (1–154)

**Citite parțial (intervale exacte):**
- `context/preferinte.md`: rd. 1205–1321 (sfârșitul fișierului); în rest doar rezultate Grep (cuvintele «pauz», «Il poti crea», «Da, fă-l acum», «au toți agenții», «alese de ea», «LIMITE-CE-POT-FACE»).
- `STARE.md`: rd. 1–70; 71–223 doar Grep.
- `prompts/instagram_carousel_prompt.md`: rd. 28–47 + Grep; `instagram_post_prompt.md`: doar Grep; `instagram_stories_prompt.md`: rd. 105–115 + Grep; `instagram_photo_prompt.md`, `instagram_reels_prompt.md`: doar Grep.
- `abordare-noua/02`: rd. 1–8.
- `.claude/agents/arbitru.md`: rd. 38–52; `verificator-imagini.md`: rd. 76–100; `visual-designer.md`, `creative-director.md`, `research.md`, `agent-poza.md`, `agent-reels.md`, `agent-stories.md`: doar Grep («pauz», «sugesti», rapoarte).

**Necitite (motiv: nu au fost necesare punctelor din lot sau volum; NEVERIFICAT pentru orice concluzie care le-ar privi):**
- `abordare-noua/01, 05, 06`; `context/tone_of_voice.md` (doar rd. 90 din Grep), `content_strategy.md` (Grep), `limba_romana_beauty.md`, `brand.md`, `audience.md`, `hashtaguri.md`, `haine_folosite.md`; `knowledge/`; `outputs/` (regula fișei, §3 pct. 2); `preferinte.md` rd. 1–1204; `.claude/agents/agents-retrase/`.
- Citite în plus față de lista din fișa mea: `STARE.md` (rd. 1–70), `sablon-PENTRU-ANDREEA.md`, `LIMITE-CE-POT-FACE.md`, `abordare-noua/07` (necesare textelor).

## 9. Constatările, pe grupe

**Grupa 1 — confirmate direct în sursă:** toate citatele «text actual» din §3, la numerele de rând din ziua aceasta; lipsa lui `LIMITE-CE-POT-FACE.md` și `sablon-PENTRU-ANDREEA.md` din `CLAUDE.md` și `/CLAUDE.md`; lipsa intrărilor «Il poti crea» și «Da, fă-l acum» din `preferinte.md`; lipsa cuvintelor «Așa au toți agenții» din `preferinte.md`; locurile NOI: `GRESELI:18`, `auditor-copywriting.md:211`, `orchestrator.md:9, 29`, `verificare.md:200, 218`, `instagram_stories_prompt.md:110`; faptul că `LIMITE-CE-POT-FACE.md` pct. 8 e deja aliniat; restaurarea `orchestrator.md:7`; aplicarea `CLAUDE.md:58, 145, 166`.

**Grupa 2 — neconfirmate:** (N1) textul verbatim al intrării din 18.11 dincolo de «Întâi era ca se propun hook urile, … Inclusiv sugestiile se aplică de la verificările!!» (partea «agentul care le-a dat reverifică», X5); (N2) dacă `instagram_carousel_prompt.md` și `instagram_post_prompt.md` conțin și alte locuri cu ordinea veche; (N3) dacă `visual-designer.md` verifică singur prompturile (X1); (N4) dacă ținta «~5–6 apeluri» apare și în alte fișe (X4); (N5) re-aprobarea lui `studio_campanie.md` pct. 9 la 18.11; (N6) cuvintele ei exacte pentru crearea lui `LIMITE-CE-POT-FACE.md` și a șablonului.

**Grupa 3 — ipoteze:** (I1) că G15 (STARE) poate fi aplicat de orchestrator ca evidență fără protocol (`orchestrator.md`, pct. 6a); (I2) că «ordinea nouă a hook-ului» (G1–G11) se aplică și la `agent-poza`/`agent-reels`/`agent-stories`, care n-au variante de hook în fișa citită (nu le-am citit integral); (I3) că X5 se rezolvă cu «Grep, nu auditor», ca azi, dacă ea confirmă.

**Grupa 4 — decizii care îi aparțin Andreei:** D3 (§5), D4 (§5), D8 (§5, variante V1–V3), X1 (Studio, grep pe prompturi), X2 (necitit în mesaj), X3 (confirmare modificări directe 24.11), X4 (ținta de apeluri), X5 (reverificarea după sugestii), X6 (confirmarea cuvintelor 18.11 pentru K9), X7 (registrul A2 vs ancoră); plus aprobarea textelor G1–G18 pe fișier.

## 10. Reguli verificate (✓/✗)

- Citire obligatorie integrală: ✗ parțial (vezi §8); declarat NEVERIFICAT, fără verdict CURAT.
- Contradicții (cu cele două citate, fișier:rând, regula care câștigă, corectura): ✓ pentru fiecare punct din §3 și §5.
- Reguli învechite: ✗ găsite (G14, G15, G6.2, `abordare-noua/00:13`, `02:3`).
- Ordinea de prioritate: ✓ aplicată (`abordare-noua/` și intrările 14.11+ primele; locul unic doar ca loc al regulii).
- Dubluri care pot diverge: ✗ (ordinea hook-ului scrisă în 8+ locuri; «sugestiile alese de ea» în 8 locuri; propun, după aprobare, locul unic pentru ordinea fluxului: `CLAUDE.md`, «Echipa ca agenti separati», cu celelalte doar trimiteri; nu e în lot).
- Trimiteri rupte: ✓ în lotul recitit; ✗ ancore lipsă (`LIMITE`, șablon).
- Reguli imposibile: nu se aplică acestui lot (K9: agenții nu pot scrie fișierul → G4.8 etc.).
- Sursă și statut: ✗ `LIMITE-CE-POT-FACE.md`, șablon, K9 (X6).
- Aceeași sarcină, instrucțiuni diferite: ✗ (G1–G11 pentru ordinea fluxului; G1.3 pentru sugestii).
- Pasul 0 (tip → surse): ✓ nu e atins de nicio propunere.
- BLOCANT marcat: nu există conflict nerezolvabil în siguranță; X5 e ambiguitate, nu conflict între cuvintele ei.
- Fiecare punct: fișier, rând, text actual, text propus: ✓ (excepție: D3/D4/D8/X1/X2, unde dau variante, nu text unic).
- N-am modificat nicio regulă și n-am atins `outputs/`; am scris doar acest fișier în `content_agent/audit/`: ✓.
- Dezvoltarea observațiilor (`REGULI-COMUNE.md` §1): nu se aplică. Git/publicare: nu se aplică.
