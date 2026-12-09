# A1, varianta CURATĂ: texte care înlocuiesc sau șterg, pasaje depășite (auditor-reguli, 24.11.2026)

Cererea: `content_agent/delegari/cereri/2026-11-24-auditor-reguli-a1-varianta-curata.md` (Andreea: «Părerea mea încă e ca trebuie efectiv sters ce se contrazice sau rescris»; «E prea haos in tot. Reguli noi...reguli vechi pe care nu stiu de ce le ținem ca oricum nu se mai aplica»). Doar propun. N-am modificat nicio regulă și n-am atins `outputs/`; am scris doar acest fișier în `content_agent/audit/`. Nimic de mai jos nu se aplică fără aprobarea ei pe fișier (`CLAUDE.md`, «Protocolul de gestionare a regulilor», pașii 2–4). Nu propun reguli noi: fiecare text aliniază sau șterge ce există deja.

## VERDICT: CONFLICTE (fără BLOCANT) — VERIFICARE INCOMPLETĂ

- Nu dau «CURAT». Am recitit integral fișierele lotului care cuprind textele de schimbat (vezi §6). NEVERIFICAT rămân: `prompts/instagram_carousel_prompt.md` și `instagram_post_prompt.md` (doar Grep; G12), `identitate_vizuala.md`, `reguli_imagini.md`, `abordare-noua/01–07` (D8; rândurile le iau din raportul A1 de azi, nerecitite acum), `tone_of_voice.md`, `studio_campanie.md`, celelalte fișe din `.claude/agents/`.
- Niciun BLOCANT nou: la fiecare diferență una dintre reguli e o intrare din 14.11+ (fișa mea, §3 pct. 7) sau lipsește decizia ei (marcat «decizia ei»).
- Pasajele depășite din §3 includ **8 lucruri noi față de raportul A1** (marcate «NOU»).

## 1. Cum am făcut varianta curată (fără excepții pentru decizii)

- Textul vechi care se contrazice **se înlocuiește pe loc** (propoziția nouă ia locul celei vechi) sau **se șterge**. Nu adaug «(24.11)», «vezi X5», «excepție…» lângă regula veche.
- Din fragmentele pe care le înlocuiesc scot și atribuirile cu dată care țineau de varianta veche (provența rămâne în `context/preferinte.md`). Excepție: `GRESELI-CARE-NU-SE-REPETA.md`, fișierul ei, unde păstrez datele existente și nu adaug altele.
- Citatele «text actual» sunt ancore exacte (începutul și sfârșitul fragmentului de înlocuit), la rândul din fișier de azi.
- Unde depinde de decizia ei (X5, X6, X7, D-PAUZĂ), dau **două variante complete** `[a]` / `[b]`, fără text decis. Alegerea nu e a mea.

## 2. Texte curate, pe fișier (G1–G18)

### G1. `content_agent/CLAUDE.md`

**G1.1 — rd. 143, începutul fluxului simplu.** Se înlocuiește de la «Fluxul **simplu** pentru un carusel/postare (Andreea, 2026-10-11)…» până la «→ **DACA textul contine o experienta/recenzie PROPUSA**» cu:
> Fluxul **simplu** pentru un carusel/postare: (la EDUCATIONAL/MIXT: `research` ruleaza inainte de scris) **executantul propune intai minimum 5 variante de hook, in fisierul lui** (`agent-carusel` pentru carusel, `agent-postare` pentru postare) → **`director-marketing` alege hook-ul si da avizul** → **executantul scrie textul pe hook-ul ales** (orchestratorul NU scrie textele de pe imagini; citeste intai `GRESELI-CARE-NU-SE-REPETA.md`; argument in 3 propozitii, fraze intregi ca o prietena, fara note lungi in fisier) → **DACA textul contine o experienta/recenzie PROPUSA**
- Câștigă: `preferinte.md`, «2026-11-18 — Ordinea fluxului…» (rd. 1218–1219). Dispar «(regula veche, confirmata de Andreea 2026-10-13, A9)» și citatul ei.

**G1.2 — rd. 143, finalul paragrafului.** «(scriere de către executant → director: hook + aviz → citire → …» →
> (hook-uri propuse de executant → director: hook + aviz → scriere de către executant → citire → `verificator-fapte` → `auditor-copywriting`)
- Ținta «~5–6 apeluri» din aceeași propoziție: X4 (§5).

**G1.3 — rd. 143, auditorul.** Fragmentul «sugestiile i se arata Andreei integral; 23.10: dupa ce aplici doar sugestiile alese de ea, NU il mai rulezi a doua oara; 27.10: propozitiile schimbate astfel primesc doar control mecanic Grep;» →
> sugestiile (preferintele editoriale) le decide echipa: executantul, cu directorul la nevoie, cu motivul scris in fisier; orchestratorul i le raporteaza Andreei dupa, scurt; ale ei raman doar cuvantul ales explicit de ea si experienta propusa; `[a]` dupa ce executantul aplica doar sugestiile optionale, nu mai rulezi auditorul a doua oara, iar propozitiile schimbate primesc doar control mecanic Grep; `[b]` (nimic mai mult: propozitia se opreste dupa «experienta propusa»;)
- Câștigă: `preferinte.md` rd. 1278–1280. `[a]`/`[b]` = X5 (§5).

**G1.4 — rd. 143, Partea B.** «si **Partea B, reguli** — pe tot fisierul: fiecare regula» →
> si **Partea B, reguli** — pe textele publicate (textul slide-urilor si caption-urile), cu acces la tot fisierul pentru Fisa de surse: fiecare regula
- Câștigă: `preferinte.md` rd. 1286.

**G1.5 — rd. 145, prima propoziție.** «și îi spune **ce constată** (ce înțelege, ce nu se leagă, ce întreabă un cititor).» →
> și notează **ce constată** (ce înțelege, ce nu se leagă, ce întreabă un cititor).
- Ultima propoziție a alineatului (aplicată deja) rămâne; acum prima ei jumătate se contrazicea cu ea. `(24.11)` din ultima propoziție se poate șterge odată cu aprobarea (nu ajută).

**G1.6 — rd. 146.** «ruleaza `verificator-imagini` (compara cu pozele reale, `context/reguli_imagini.md` §5) inainte sa spuna „bun”.» →
> ruleaza `verificator-imagini` (compara cu pozele reale, `context/reguli_imagini.md` §5) si transmite verdictul lui.
- Câștigă: `preferinte.md` rd. 1289 («Verific» = orchestratorul verifică direct).

**G1.7 — rd. 146, «Agentii noi» (NOU, ștergere).** Se șterge propoziția: «Agentii noi: `verificator-imagini`, `verificator-fapte`, `auditor-reguli` (2026-10-04), `research` (2026-10-06).» Motiv: dublează lista agenților din «Echipa ca agenti separati» (rd. 141–142) și are doar valoare de istoric.

**G1.8 — rd. 56, «Prioritate la conflict» (NOU, rescriere de claritate).** Paragraful are două reziduuri care se bat în același text: ordinea veche (`preferinte.md` pe ultimul loc) vs. decizia ei din 13.10 (A13: o intrare datată se aplică peste orice text mai vechi, «nu mai e ultima in lant»). Rescriere, aceeași substanță, fără reziduuri datate:
> **Prioritate la conflict.** 1) Ce spune Andreea acum: `context/abordare-noua/` și intrările din 14.11 încoace din `context/preferinte.md`; câștigă fără întrebare peste orice fișier mai vechi, iar fișierul vechi se actualizează pe loc. 2) Profilul `context/instagram_brand_strategy_profile.md`. 3) `context/reguli_imagini.md`, la imagini. 4) Acest fișier. O intrare datată din `preferinte.md` mai veche de 14.11 se aplică peste orice text mai vechi decât ea (din acest fișier, din prompturi sau din fișe), dar nu bate profilul și nu bate o intrare și mai nouă; când o aplici, actualizezi și textul vechi. Un conflict real între două reguli la fel de noi sau neacoperite de ea se anunță Andreei; nu se alege pe tăcute.
- Aprobarea ei pe acest text e separată (e paragraful pe care se sprijină tot restul). Dacă nu o vrea, G1.8 se omite; nu afectează G1.1–G1.7.

**G1.9 — rd. 58 și 166 (NOU, ștergerea mențiunii care se învechește).** Rd. 58: «planul activ e cel indicat in `context/plan_continut.md` (acum: planul 23–29.11, aprobat de Andreea 22.11); pauza din 14.11 s-a incheiat la aprobarea planului.» →
> planul activ e cel indicat in `context/plan_continut.md`.
Rd. 166: «(acum: planul 23–29.11)» → se șterge. Motiv: «acum…» dublează indicatorul și va diverge la următorul plan; «pauza s-a încheiat» e notă lângă regulă. (Ambele fragmente au fost aplicate azi noaptea cu aprobarea ei; ștergerea cere o aprobare nouă.) Restul pauzei: D-PAUZĂ (§5).

**G1.10 — rd. 7, ancora (X7).** `[a]` (se păstrează `LIMITE-CE-POT-FACE.md`): după «…de sesiunea principală (`CLAUDE.md` din rădăcină).» se adaugă «`LIMITE-CE-POT-FACE.md` (rezumatul limitelor orchestratorului; la diferență câștigă intrarea din `preferinte.md`) se citește imediat după «Limite de rol» din `orchestrator.md`.» `[b]` (se mută conținutul în `orchestrator.md` și se șterge `LIMITE-CE-POT-FACE.md`): nimic la rd. 7. Vezi X7.

**G1.11 — rd. 155 (arbore), după X7.** `[a]`: după rândul `STARE.md` se adaugă «├── LIMITE-CE-POT-FACE.md  ← rezumat al limitelor orchestratorului (la diferență câștigă `context/preferinte.md`)» și «├── sablon-PENTRU-ANDREEA.md ← șablonul fișierului «PENTRU-ANDREEA» (`orchestrator.md`, «Fișierul PENTRU-ANDREEA»)». `[b]`: doar rândul cu șablonul.

### G2. `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (schimbare doar cu «da» explicit pe text)

**G2.1 — rd. 17, pct. 11.** «executantul scrie (min. 5 hook-uri; orchestratorul NU scrie textele, 19.10) → directorul alege hook-ul și dă avizul → (dacă are experiență/recenzie PROPUSĂ: întrebi aprobarea, 21.10) → citești tu →» →
> executantul propune hook-urile (min. 5) → directorul alege hook-ul și dă avizul → executantul scrie textul pe hook-ul ales (orchestratorul NU scrie textele, 19.10) → (dacă are experiență/recenzie PROPUSĂ: întrebi aprobarea, 21.10) → citești tu →

**G2.2 — rd. 18, pct. 12 (NOU).** Excepția «Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): textul schimbat DOAR cu sugestiile alese de ea din raportul auditorului nu mai trece prin auditor; orchestratorul face un control mecanic (Grep) … Fără agent nou.»:
- `[a]` → «Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): textul schimbat DOAR cu sugestiile opționale din raportul auditorului, aplicate de executant, nu mai trece prin auditor; orchestratorul face un control mecanic (Grep) doar pe propozițiile modificate: cuvinte din «Cuvinte de evitat», marcaje `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` rămase, limitele de format (hashtag-uri, emoji, propoziții). Fără agent nou.»
- `[b]` → se șterge întreaga propoziție «Excepție (…) Fără agent nou.» (rămâne «(Excepție 22.10: …) …» de la începutul pct. 12).
- Decizia ei: X5.

### G3. `content_agent/REGULI-COMUNE.md`

**G3.1 — rd. 24, §4.** «; Partea B citește tot fișierul.» →
> ; Partea B are acces la tot fișierul (Fișa de surse, rapoarte), dar controlează doar textele publicate: textul slide-urilor și caption-urile.

**G3.2 — rd. 28, §5.** «(grep pe tot fișierul)» →
> (grep pe textele publicate: textul slide-urilor și caption-urile)

### G4. `content_agent/orchestrator.md`

**G4.1 — rd. 9, «Limite de rol» pct. 3.** «(a) citirea textului ca un cititor nou, înainte să-l dea Andreei, și raportarea a ce constată; (b) controlul mecanic Grep doar pe propozițiile modificate cu sugestiile alese de ea (…)» →
> (a) citirea textului ca un cititor nou, înainte să-l dea Andreei, și notarea a ce constată; (b) `[a]` controlul mecanic Grep doar pe propozițiile modificate cu sugestiile opționale aplicate de executant (cuvinte din «Cuvinte de evitat», marcaje rămase, limite de format); `[b]` (punctul (b) se șterge, (c) și (d) se renotează (b) și (c));

**G4.2 — rd. 18, «Ce face» pct. 2.** Se înlocuiește întreg:
> 2. **Pornește executantul** (`agent-carusel` / `agent-postare`) **întâi pentru hook-uri**: minimum 5 variante în fișier; `director-marketing` alege hook-ul și dă avizul; **apoi executantul scrie textul pe hook-ul ales** (orchestratorul NU scrie textele de pe imagini); apoi (dacă textul are o experiență PROPUSĂ: întrebarea de aprobare din pasul 4, înainte de verificatori) orchestratorul îl citește ca un cititor nou și notează ce a constatat.

**G4.3 — rd. 22, pasul 3c.** Fragmentul de la «iar sugestiile (preferințele editoriale) i se arată integral, din raportul lui.» până la «Fără agent nou.» (inclusiv «prompturile i se dau imediat după decizia ei», care contrazice rd. 66) →
> iar sugestiile (preferințele editoriale) le decide echipa: executantul le aplică sau nu, cu motivul scris în fișier, iar orchestratorul îi raportează după, scurt. `[a]` După ce executantul aplică doar sugestiile opționale, NU mai rulez auditorul a doua oară; orchestratorul face un control mecanic (Grep) doar pe propozițiile modificate: cuvinte din «Cuvinte de evitat», marcaje `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` rămase, limitele de format (hashtag-uri, emoji, propoziții). Fără agent nou. `[b]` (nimic).
- Restul pasului 3c (propoziția «Ordine (Andreea, 24.11): …») rămâne; se poate scoate «(Andreea, 24.11)».

**G4.4 — rd. 27, pct. 5 (ține de X2).** `[a]` rămâne «Tot ce declară un agent ca nerespectat sau necitit ajunge la Andreea în același mesaj.» `[b]` «Conflictele de reguli și abaterile (ale agenților sau ale orchestratorului) se anunță Andreei în același mesaj. Ce declară un agent ca necitit sau NEVERIFICAT oprește «gata» (GRESELI 24) și se repară de echipă; ajunge la Andreea doar dacă cere decizia ei sau rămâne BLOCANT.»

**G4.5 — rd. 29, pct. 7.** `[a]` «(excepție, 27.10: textul schimbat doar cu sugestiile alese de ea din raportul auditorului primește control mecanic Grep, nu auditor; vezi 3c)» → «(excepție: textul schimbat doar cu sugestiile opționale aplicate de executant primește control mecanic Grep, nu auditor; vezi 3c)». `[b]` se șterge parantezele.

**G4.6 — rd. 39, «Fluxul simplu».** «- **Scrie textul:** executantul … cu minimum 5 variante de hook; directorul alege hook-ul și dă avizul de hook/idee.» →
> - **Hook-uri și text:** executantul (`agent-carusel` / `agent-postare`) propune întâi minimum 5 variante de hook; directorul alege hook-ul și dă avizul de hook/idee; apoi executantul scrie textul pe hook-ul ales. Textul nu îl scrie orchestratorul.

**G4.7 — rd. 42.** «orchestratorul rulează `verificator-imagini` (compară cu pozele reale), apoi spune „bun” — dar nu peste un «NEVERIFICAT» (GRESELI 23–24); a doua cheie e ochiul ei înainte de postare (22.10).» →
> orchestratorul rulează `verificator-imagini` (compară cu pozele reale) și transmite verdictul lui; nu transmite «bun» peste un «NEVERIFICAT» (GRESELI 23–24); a doua cheie e ochiul ei înainte de postare.

**G4.8 — rd. 60 (X6).** Sub rezerva confirmării cuvintelor ei (X6), după «(26.10, loc unic).**» se adaugă:
> **Dacă un agent nu poate scrie fișierul, își dă raportul COMPLET în răspuns, iar orchestratorul îl salvează neschimbat la aceeași cale.**

**G4.9 — rd. 61–62.** Rd. 61: «… fișierul îi dă acces la tot conținutul, la Fișa de surse și la rapoartele existente.» →
> … fișierul îi dă acces la tot conținutul, la Fișa de surse și la rapoartele existente; auditează doar textele publicate (textul slide-urilor și caption-urile).
Rd. 62: «(2) pentru Partea B calea fișierului de conținut întreg (cu Fișa de surse),» →
> (2) pentru Partea B calea fișierului de conținut (cu Fișa de surse),

**G4.10 — rd. 66, «Fișierul PENTRU-ANDREEA».** «Îl completezi tu prin copiere exactă din fișierul verificat al executantului, fără text nou; nu se creează un agent pentru el (decizia orchestratorului, permisă de ea, 24.11);» →
> Textele de publicat și prompturile le copiezi exact din fișierul verificat al executantului, fără text nou; secțiunea «Ce ai de făcut» o completezi tu după șablon (ordinea, ora din plan, citirile, sunetul propus de director); nu se creează un agent pentru el;
- Motiv: șablonul (`sablon-PENTRU-ANDREEA.md:11–16`) cere text care nu e în fișierul executantului; regula «fără text nou» nu se putea respecta. Câștigă `preferinte.md` rd. 1295–1300. Dispare «(decizia orchestratorului, permisă de ea, 24.11)» (sursă confuză: o decizie a orchestratorului nu e sursă de regulă; sursa e rd. 1293–1300).

**G4.11 — rd. 47 și 52 (pauza).** Vezi D-PAUZĂ (§5).

### G5. `content_agent/LIMITE-CE-POT-FACE.md` (după X7: dacă `[b]`, conținutul se mută în `orchestrator.md` și fișierul se șterge)

**G5.1 — rd. 3, antet.** «> **Creat 24.11.2026, la cererea Andreei** («Il poti crea si in repo si pe main»). **Rezumat al limitelor, nu regulă nouă.**» →
> > **Rezumat al limitelor orchestratorului, nu regulă nouă.**
- Motiv: citatul nu există în `preferinte.md` (Grep: «Il poti crea» fără rezultat). Restul antetului rămâne.

**G5.2 — rd. 10, pct. 4.** →
> 4. Ordinea fluxului: hook-uri propuse, directorul alege, executantul scrie, verificările; sugestiile se aplică de la verificări; după cele două verificări, reparația se face o singură dată, apoi fiecare reverifică tot textul publicat. → «2026-11-18 — Ordinea fluxului: hook înainte de text; sugestiile verificărilor se aplică în buclă»; «2026-11-24 (noaptea) — Reverificarea după reparații se face pe TOT textul publicat»; «2026-11-24 (noaptea) — Modificări aprobate de ea («Aprob tot»): verificatorii pe aceeași versiune…».

**G5.3 — rd. 30, «Ce nu face niciodată singur» (rândul n-are sursă pentru «nu ridică o pauză»).**
- Variantă A: «Nu postează; nu extinde o sarcină (→ «2026-11-24 (noaptea) — Formulări precise…»); nu pornește agenți pe o idee care nu e în planul aprobat (→ «2026-11-20 — Agenții se pornesc doar pentru ce e aprobat în plan»; «2026-11-24 — O idee nouă a ei nu pornește agenți…»); nu decide strategia editorială (ce se postează, când, cu ce unghi).»
- Variantă B: se șterge secțiunea «Ce nu face niciodată singur» (rândurile ei sunt acoperite de pct. 1, 2, 3).
- «nu ridică o pauză»: depinde de D-PAUZĂ; nu apare în nicio variantă până decide ea.

### G6. `content_agent/prompts/director_marketing.md`

**G6.1 — rd. 21.** «- **Aviz de hook si idee (2026-10-13), INAINTE de verificatori** (fluxul simplu): alegi hook-ul din cele minimum 5 variante propuse in text (…)» →
> - **Aviz de hook si idee, INAINTE de scrierea textului si de verificatori** (fluxul simplu): alegi hook-ul din cele minimum 5 variante propuse de executant (dupa `tone_of_voice.md`, „Hook-uri”, cu motivul intr-o fraza) si confirmi ca ideea/brief-ul se potrivesc planului.
(restul rândului, «Nu dai un al doilea aviz…», rămâne.)

**G6.2 — rd. 75.** «> **Calendar/plan:** pauza e activa din 14.11 (Andreea); regula e in `CLAUDE.md` («Calendar/plan»).» →
> > **Calendar/plan:** regula e in `CLAUDE.md` («Calendar/plan»).

### G7. `.claude/agents/verificator-fapte.md`

**G7.1 — rd. 29, §2 pct. 4.** «… în TOT fișierul livrat, inclusiv hook-urile nealese. La EDUCAȚIONAL …» →
> … în textul slide-urilor și în caption-uri (regula 7). La EDUCAȚIONAL …
- Câștigă: `preferinte.md` rd. 1283–1285; același fișier, rd. 43: «NU verifici … variantele de hook».

**G7.2 — rd. 90, «Ieșiri» (NOU: contradicție internă).** «un singur raport final, la reverificare se suprascrie; cele vechi trec în `outputs/<tip>/_verificari/`).» (se suprascrie, dar cele vechi trec în același folder; `orchestrator.md:60`: «nu se adaugă -r2/-r3») →
> un singur raport final; la reverificare se suprascrie). `[X6]` Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale.
- Partea `[X6]` apare doar după confirmarea cuvintelor ei (X6); ștergerea «cele vechi trec…» nu depinde de X6.

**G7.3 — rd. 43, regula 7 (NOU, notă lipită).** «7. Acoperire (Andreea, 24.11, scopul rolului: «verifici strict corectitudinea factuală a textului care apare efectiv pe slide-uri și a descrierilor asociate postărilor (caption-uri)»; înlocuiește varianta din 25.10 «tot fișierul»): verifici DOAR» →
> 7. Acoperire: verifici DOAR
- Fraza «Hashtag-urile, titlul TikTok și alt textul nu fac parte din scop decât dacă cererea ei le cere.»: D3 (§5).

**G7.4 — rd. 34 (pauza).** D-PAUZĂ.

### G8. `.claude/agents/auditor-copywriting.md`

**G8.1 — rd. 3 (descrierea).** «PARTEA B (reguli, tot fișierul):» → «PARTEA B (reguli, pe textele publicate):».

**G8.2 — rd. 7.** «Partea A e ORBĂ (doar ecranele), Partea B primește tot fișierul.» → «Partea A e ORBĂ (doar ecranele), Partea B are acces la tot fișierul, dar auditează doar textele publicate.»

**G8.3 — rd. 79.** «**preferințe editoriale** (sugestii; nu blochează verdictul; le decide Andreea sau, la Studio, `creative-director`).» →
> **preferințe editoriale** (sugestii; nu blochează verdictul; le decide echipa: executantul, cu directorul la nevoie, cu motivul scris în fișier; la Studio, `creative-director`; ale ei rămân doar cuvântul ales explicit de ea și experiența propusă).

**G8.4 — rd. 173 (cele 11 puncte, «Cum le aplici», pct. 11).** «Preferințele editoriale nu blochează verdictul, dar sugestiile i se arată Andreei integral, din raportul tău (23.10).» → «Preferințele editoriale nu blochează verdictul; sugestiile le decide echipa.»

**G8.5 — rd. 191.** «fișierul de conținut întreg, cu Fișa de surse;» → «fișierul de conținut (acces la tot, cu Fișa de surse; auditezi doar textele publicate);»

**G8.6 — rd. 196 (X6).** «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns. Nu modifici niciun alt fișier.» → «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale. Nu modifici niciun alt fișier.»

**G8.7 — rd. 211.** `[a]` «- Excepție (Andreea, 23.10 pentru auditor; 27.10 pentru controlul mecanic): după ce se aplică doar sugestiile alese de ea din raportul tău, nu mai ești rulat a doua oară;» → «- După ce executantul aplică doar sugestiile opționale din raportul tău, nu mai ești rulat a doua oară;» (restul rândului, controlul Grep și «Fără agent nou», rămâne). `[b]` se șterge tot rândul.

**G8.8 — rd. 212.** «Sugestiile i se arată integral, din raportul tău.» → «Sugestiile opționale le decide echipa.»

**G8.9 — rd. 21, 42, 68, 71 (NOU, note lipite).** Se scot atribuirile și «înlocuiește»:
- rd. 21: «(textele publicate; Andreea, 24.11: «nu trebuie tot fișierul»; nu auditezi prompturile, hook-urile nealese și notele de lucru)» → «(textele publicate; nu auditezi prompturile, hook-urile nealese și notele de lucru)».
- rd. 42: «(textul slide-urilor și caption-urile; Andreea, 24.11: «nu trebuie tot fișierul»)» → «(textul slide-urilor și caption-urile)».
- rd. 68: «(nu din hook-urile nealese, prompturi sau note de lucru; Andreea, 24.11)» → «(nu din hook-urile nealese, prompturi sau note de lucru)».
- rd. 71: «**Acoperire: textele publicate (Andreea, 24.11: «nu trebuie tot fișierul»; înlocuiește varianta din 25.10 «pe tot fișierul»).**» → «**Acoperire: textele publicate.**»

**G8.10 — rd. 73 (Studio, grep pe prompturi): X1.** **rd. 213 (țintă): X4.**

### G9. `.claude/agents/agent-carusel.md`

**G9.1 — rd. 19, §2 pct. 4.** «4. Scrii minimum 5 variante de hook; coperta poartă hook-ul ales de director.» →
> 4. Întâi propui minimum 5 variante de hook, în fișierul de livrare, înainte de text; după ce directorul alege hook-ul, scrii textul pe hook-ul ales; coperta poartă hook-ul ales.
- La Studio coperta o alege `creative-director` e deja la rd. 32 (pct. 6): nu se repetă aici.

**G9.2 — rd. 106, §5.** «- **După tine, în ordine:** `director-marketing` alege hook-ul și dă avizul → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → …» →
> - **După hook-uri, în ordine:** `director-marketing` alege hook-ul și dă avizul → tu scrii textul pe hook-ul ales → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → …

**G9.3 — rd. 107 (NOU, aliniere).** «- Dacă un agent găsește defecte, tu repari și același agent reverifică o singură dată; nu o buclă nouă; a doua picare: vezi …» →
> - Dacă `verificator-fapte` și `auditor-copywriting` găsesc defecte, tu repari o singură dată, cu defectele ambilor; apoi fiecare reverifică o dată, citind tot textul publicat; a doua picare: vezi «Problema importanta = BLOCANT» din `content_agent/CLAUDE.md`.
- Câștigă: `CLAUDE.md` rd. 147 (aplicat 24.11 cu aprobarea ei). Încredere medie: nu e contradicție directă, e fișă incompletă față de perechea de verificatori.

### G10. `.claude/agents/agent-postare.md`

**G10.1 — rd. 18, pct. 3.** →
> 3. Întâi propui minimum 5 variante de hook, în fișier, înainte de caption; după ce directorul alege hook-ul, scrii postarea pe hook-ul ales; hook-ul e una, cel mult două propoziții scurte, la începutul caption-ului.

**G10.2 — rd. 93.** «- **După tine, în ordine:** `director-marketing` alege hook-ul din cele 5 și dă avizul → orchestratorul o întreabă …» →
> - **După hook-uri, în ordine:** `director-marketing` alege hook-ul din cele 5 și dă avizul → tu scrii postarea pe hook-ul ales → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → …

### G11. `.claude/agents/director-marketing.md`

**G11.1 — rd. 92.** «- Primești de la orchestrator cererea, capturile, textul executantului cu minimum 5 hook-uri (la aviz) și, la cerere, rapoartele verificatorilor.» → «- Primești de la orchestrator cererea, capturile, variantele de hook ale executantului (minimum 5, înainte de text; la aviz) și, la cerere, rapoartele verificatorilor.»

**G11.2 — rd. 96.** «- Avizul de hook și idee vine ÎNAINTE de verificatori;» → «- Avizul de hook și idee vine ÎNAINTE de scrierea textului și de verificatori;»

### G12. `prompts/instagram_carousel_prompt.md` rd. 117 și `instagram_post_prompt.md` rd. 75 (NEVERIFICAT)

Ambele au «VARIANTE HOOK (minimum 5, directorul alege): [1…5]» în șablon. Nu le-am citit integral acum (doar Grep pe rândurile 117 și 75); nu dau text decât după citirea integrală. Dacă șablonul pune hook-urile înaintea textului, nu e nimic de schimbat; dacă le pune după, se mută. NEVERIFICAT.

### G13. `content_agent/verificare.md`

**G13.1 — rd. 200.** «… slide cu slide; constatarile ii sunt spuse Andreei la livrare; firul nu se leaga → inapoi la agent.» → «… slide cu slide; constatarile se noteaza in `_verificari/` si ajung la Andreea doar daca cer decizia ei; firul nu se leaga → inapoi la agent.»

**G13.2 — rd. 206 și 218.** Rd. 206: «… cu pozele reale (cand exista imagini) inainte sa se spuna „bun”.» → «… cu pozele reale (cand exista imagini), iar orchestratorul transmite verdictul lui.» Rd. 218: «INAINTE ca orchestratorul sa spuna „bun” (§5)» → «INAINTE ca orchestratorul sa transmita verdictul lui (§5)».

**G13.3 — rd. 205 (coerența alt text/TikTok): D3.**

### G14. `prompts/instagram_stories_prompt.md` rd. 110

«doar daca exista plan activ (planul e acum pe pauza).» → «doar daca exista plan activ.» Restul «pauza» din fișier (rd. 14, 115): D-PAUZĂ.

### G15. `content_agent/STARE.md` (evidență a orchestratorului; nu cere aprobare, `orchestrator.md` pct. 6a; dau textul)

- rd. 6: «**PLANUL E PE PAUZĂ**; nu există plan activ.» → «Planul activ: vezi `context/plan_continut.md`.»
- rd. 39: «(acum: pe pauză)» → se șterge.
- rd. 54: «- La reluarea planului: pauza e activă; planul 16–22.11 e aprobat, dar pus pe pauză.» → se șterge.
- rd. 41–42 («Pentru următorul audit de reguli … sugestiile») și rd. 44–45 («Ordinea fluxului … de aliniat»): se șterg după aplicarea G1–G11, nu se marchează «[APLICAT]» (e notă lângă regulă). La fel rd. 47–48 («Rapoarte de verificare scrise de agenți») după G4.8/G7.2/G8.6/G18, dacă X6 se confirmă.
- rd. 35–36 («Ținta din `CLAUDE.md` (~5–6 apeluri…) a fost depășită»): după X4.
- «Istoric (neșters)» (rd. 58→): nu se atinge; Andreea, 14.11, n-a cerut ștergerea planurilor și a postărilor.

### G16. Șablon și rădăcină

**G16.1 — `content_agent/sablon-PENTRU-ANDREEA.md`, comentariul de sus (rd. 1–7).** Comentariul repetă regula din `orchestrator.md` rd. 66 și are citat nesursat («Da, fă-l acum»: nu e în `preferinte.md`). Înlocuire:
> `<!-- ȘABLON pentru fișierul «PENTRU-ANDREEA». Cum se folosește: `orchestrator.md`, «Fișierul PENTRU-ANDREEA». Structura vine din fișierele de joi 26 și sâmbătă 28. Se șterge acest comentariu din fișierul final. Fără note meta în fișierul final. Pentru o postare sau o poză singură: se scot secțiunile care nu se aplică (ex. «Text alternativ» pe imagine, «Imaginea N» multiple). La TIP: STUDIO: după prompturi se adaugă secțiunile de context cerute de `prompts/studio_campanie.md`, iar imaginile se generează după decizia ei finală. Textul de mai jos: {{...}} = de completat. -->`
- Fraza «Fără comentariu fixat.» din rd. 54 al șablonului: D-INTERZIS (§5).
- Câștigă: `studio_campanie.md` la Studio (`REGULI-COMUNE.md` §6).

**G16.2 — `/CLAUDE.md` (rădăcină) rd. 8 (X7).** `[a]` «… `content_agent/orchestrator.md`, în special «Limite de rol», imediat după `00`, înainte să delegi sau să modifici fișiere.» → «… `content_agent/orchestrator.md`, în special «Limite de rol», imediat după `00`, și `content_agent/LIMITE-CE-POT-FACE.md`, înainte să delegi sau să modifici fișiere.» `[b]` nimic.

### G17. `content_agent/context/preferinte.md`

Jurnalul nu se propune pentru ștergere. După aplicare, intrarea datată (pasul 6) o scrie orchestratorul. Marcajele «[ÎNLOCUIT…]»/«[APLICAT…]» din raportul A1 (rd. 1267, 1213, 1219) NU le mai propun: sunt note lângă text, iar jurnalul e al cuvintelor ei; dacă vrea marcaje, decide ea separat. Intrările noi «LIMITE creat» și «Șablon creat» (cu citate pe care Grep nu le-a găsit) NU le mai propun; doar dacă ea confirmă cuvintele.

### G18. `.claude/agents/verificator-imagini.md` rd. 81 și `arbitru.md` rd. 46 (X6)

- `verificator-imagini.md:81`: «(un singur raport final; la reverificare se suprascrie). Conține:» → «(un singur raport final; la reverificare se suprascrie). Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale. Conține:»
- `arbitru.md:46`: după «NU îl suprascrii: adaugi o secțiune nouă» … la sfârșitul primei propoziții a paragrafului: «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale.»
- Aplicabile doar după confirmarea X6.

## 3. Pasaje care nu se mai aplică (depășite), cu propunere de ștergere/rescriere

Pentru fiecare: fișier:rând, citatul, ce l-a înlocuit, propunerea. Cele marcate «= Gx» au textul curat mai sus.

| # | Fișier:rând | Citat | Înlocuit de | Propunere |
|---|---|---|---|---|
| P1 | `CLAUDE.md:143` | «**minimum 5 variante de hook**) → **`director-marketing` alege hook-ul si da avizul** (regula veche, confirmata de Andreea 2026-10-13, A9)» | `preferinte.md` rd. 1218–1219 (18.11) | = G1.1 |
| P2 | `CLAUDE.md:143` | «NU il mai rulezi a doua oara; 27.10: …» | `preferinte.md` rd. 1278–1280 | = G1.3 (cu X5) |
| P3 | `CLAUDE.md:145` | «și îi spune **ce constată**» | `CLAUDE.md:145` ultima propoziție; rd. 1302–1305 | = G1.5 |
| P4 | `CLAUDE.md:146` | «inainte sa spuna „bun”»; «Agentii noi: …» | rd. 1289; lista agenților de la rd. 141 | = G1.6, G1.7 |
| P5 | `CLAUDE.md:56` | «ordinea de mai jos … preferinte.md (intrarea cea mai noua o inlocuieste pe cea veche)» vs «A13 … NU mai e „ultima in lant”» | A13 (13.10), în același paragraf | = G1.8 (NOU) |
| P6 | `CLAUDE.md:58, 166` | «(acum: planul 23–29.11, …); pauza din 14.11 s-a incheiat …» | `plan_continut.md` (indicatorul) | = G1.9 (NOU) |
| P7 | `GRESELI:17, 18` | «executantul scrie (min. 5 hook-uri …) → directorul alege»; «sugestiile alese de ea» | rd. 1219; rd. 1279 | = G2.1, G2.2 |
| P8 | `orchestrator.md:9, 18, 22, 29, 39, 42` | «sugestiile alese de ea»; «cu minimum 5 variante de hook în fișier»; «i se arată integral»; «prompturile i se dau imediat după decizia ei»; «spune „bun”» | rd. 1213, 1219, 1278–1280, 1289; `orchestrator.md:66` | = G4.1–G4.7 |
| P9 | `orchestrator.md:66` | «Îl completezi tu prin copiere exactă …, fără text nou; … (decizia orchestratorului, permisă de ea, 24.11)» | `sablon-PENTRU-ANDREEA.md:11–16`; rd. 1295–1300 | = G4.10 |
| P10 | `REGULI-COMUNE.md:24, 28` | «Partea B citește tot fișierul»; «grep pe tot fișierul» | rd. 1286 | = G3 |
| P11 | `verificator-fapte.md:29` vs `:43` | «în TOT fișierul livrat, inclusiv hook-urile nealese» | rd. 1283–1285 | = G7.1 |
| P12 | `verificator-fapte.md:90` | «la reverificare se suprascrie; cele vechi trec în `outputs/<tip>/_verificari/`» (NOU) | `orchestrator.md:60` («nu se adaugă -r2/-r3») | = G7.2 |
| P13 | `verificator-fapte.md:43`, `auditor-copywriting.md:21, 42, 68, 71` | «înlocuiește varianta din 25.10 «tot fișierul»»; «(Andreea, 24.11, scopul rolului: …)» (NOU) | înseși regulile rescrise | = G7.3, G8.9 |
| P14 | `auditor-copywriting.md:3, 7, 79, 173, 191, 211, 212` | «tot fișierul»; «le decide Andreea»; «i se arată Andreei integral»; «sugestiile alese de ea» | rd. 1278–1286 | = G8.1–G8.8 |
| P15 | `agent-carusel.md:19, 106`; `agent-postare.md:18, 93`; `director-marketing.md:92, 96`; `prompts/director_marketing.md:21` | ordinea veche hook → text | rd. 1218–1219 | = G9–G11, G6.1 |
| P16 | `agent-carusel.md:107` | «tu repari și același agent reverifică o singură dată» | `CLAUDE.md:147` | = G9.3 (NOU, încredere medie) |
| P17 | `verificare.md:200, 206, 218` | «constatarile ii sunt spuse Andreei la livrare»; «inainte sa se spuna „bun”» | rd. 1302–1305, 1289 | = G13.1, G13.2 |
| P18 | `prompts/director_marketing.md:75`; `instagram_stories_prompt.md:110` | «pauza e activa din 14.11»; «(planul e acum pe pauza)» | planul activ (`plan_continut.md`) | = G6.2, G14 |
| P19 | `STARE.md:6, 39, 54, 41–45, 47–48` | «**PLANUL E PE PAUZĂ**; nu există plan activ.»; «(acum: pe pauză)»; «La reluarea planului: pauza e activă …» | plan 23–29.11 aprobat 22.11 | = G15 |
| P20 | `LIMITE-CE-POT-FACE.md:3, 10, 30` | «Creat 24.11.2026 … («Il poti crea si in repo si pe main»)»; «sugestiile se aplică în buclă»; «nu ridică o pauză» | nu există sursă pentru citat și pentru «ridică o pauză» | = G5 |
| P21 | `sablon-PENTRU-ANDREEA.md:2–5` | «(creat 24.11.2026, la cererea ei: «Da, fă-l acum»)»; «(nu agent nou, decizia lui, permisă de ea)»; «ceri generarea imaginilor» fără excepția Studio | `studio_campanie.md` (Studio); `orchestrator.md:66` | = G16.1 |
| P22 | `verificare.md:54` | «Caption-urile deja aprobate pentru 02.10, 03.10 și 05.10 rămân neschimbate.» (NOU) | postări trecute; nu mai cer verificare | **ștergere** (decizia ei: ține de conținut vechi) |
| P23 | `verificare.md:48` | «Excepție: postările pe care Andreea le-a vrut explicit fără persoana I (ex. calendar 05.10, buze 02.10) — brief „niciuna — decizia Andreei”.» (NOU) | `director-marketing.md:39` (lista câmpurilor obligatorii nu mai are «Dovada de încredere»; `verificare.md:48` o presupune) | **ștergerea excepției**, rămâne regula (dovadă cu sursă) fără exemple din calendare trecute; decizia ei dacă păstrează câmpul «Dovada de încredere» |
| P24 | `prompts/instagram_carousel_prompt.md:65` | «caption-ul IG pentru carusele noi = **o singură frază** (Andreea, 2026-10-01; înlocuiește „3-5 propoziții” din 30.09)» (NOU) | regula este deja `tone_of_voice.md`, «Caption IG» (loc unic, `CLAUDE.md` tabel) | se șterge «(Andreea, 2026-10-01; înlocuiește „3-5 propoziții” din 30.09)»; verific dublura cu `tone_of_voice.md` după ce citesc fișierul (NEVERIFICAT acum) |
| P25 | `CLAUDE.md:87` (Revizie periodică) | «DOAR la cererea explicită a Andreei … NU se face automat la un plan nou» | `CLAUDE.md:56`/rd. 146 și fișa `auditor-reguli`: același lucru în 3 locuri | **dublare** (nu depășită): propun locul unic la «Echipa ca agenti separati» (rd. 146), iar rd. 87 doar trimite; decizia ei |

## 4. Rezumat pe categorii (ce se șterge, ce se rescrie)

- **Se înlocuiește (text vechi dispare):** P1–P4, P7–P21 (G1.1–G1.6, G2, G3, G4, G5.2, G6.1, G7.1, G8.1–G8.8, G9–G11, G13.1–G13.2).
- **Se șterge:** G1.7 («Agentii noi»), G1.9 (mențiunile «acum»), G7.2 («cele vechi trec»), G7.3, G8.9, G15 (rd. 6, 39, 54), P22, P24.
- **Se rescrie pentru claritate, fără schimbare de sens:** G1.8 (prioritatea la conflict), G16.1 (comentariul șablonului), G4.10.
- **Rămân pentru decizia ei:** X1–X7, D3, D4, D8, D-PAUZĂ, D-INTERZIS, P22, P23, P25 (§5).

## 5. Punctele care depind de decizia ei (variante, fără text decis)

**D3 (alt text, hashtag-uri, titlu TikTok în scopul verificatorilor).** Locuri: `verificator-fapte.md:3, 10, 21` și `verificare.md:205` («coerența dintre slide-uri, caption, alt text și TikTok»; «… varianta TikTok, alt text, hashtag-uri») vs `verificator-fapte.md:43` («Hashtag-urile, titlul TikTok și alt textul nu fac parte din scop decât dacă cererea ei le cere») și `preferinte.md` rd. 1283 (scopul: slide-uri + caption-uri). Câștigă rd. 1283 pentru caption-uri; 24.11 nu acoperă alt text/hashtag-uri/titlul TikTok: neacoperit, nu conflict între reguli la fel de noi.
- `[A]` în scop: rd. 43 → «Titlul TikTok, hashtag-urile și alt textul fac parte din descrierile asociate postărilor și se verifică factual (nume de produs, nuanță, cifre), împreună cu caption-urile.»; `auditor-copywriting.md` pct. 19: «caption-urile (caption IG, caption TikTok)» → «caption-urile (caption IG, caption TikTok), titlul TikTok și hashtag-urile»; rd. 3, 10, 21 rămân.
- `[B]` în afara scopului: rd. 3 → «coerenta intre textul slide-urilor si caption-uri (IG si TikTok)»; rd. 10 → «coerența dintre textul slide-urilor și caption-uri (IG și TikTok)»; rd. 21 → «4. **Coerența între texte:** același fapt apare identic în slide-uri, caption IG și caption TikTok.»; `verificare.md:205` → «coerenta intre textul slide-urilor si caption-uri (IG si TikTok)». Rd. 43 rămâne fără propoziția cu hashtag-uri (se șterge «Hashtag-urile, titlul TikTok și alt textul nu fac parte din scop decât dacă cererea ei le cere.» ca să nu rămână o excepție lângă regulă).

**D4 (cuvintele ei din 14.11: «Planul e pe pauză»).** `abordare-noua/00-CITESTE-ma.md:12` («planul pe PAUZĂ (reia ea)»), `:13` («Planul e pe pauză»), `02-rubrici-editoriale.md:3` («Planul e pe pauză; nu schimbă planul până reia ea»). Sunt cuvintele ei din 14.11; azi planul 23–29.11 e activ. Nu se bat cu o regulă nouă (sunt istoric), dar un cititor nou le ia ca stare.
- `[a]` rămân neatinse (cuvintele ei).
- `[b]` se șterg propozițiile despre pauză din `00` rd. 12–13 (nu din `02`, care e verbatim).
- `[c]` rescrise: «Planul e pe pauză» → «Planul se reia când spune ea.» (nu o fac fără aprobarea ei, sunt cuvinte de-ale ei.)
- Pe lângă: `00:11` («**Ce conține:** 01 … 05») nu menționează `06` și `07` deși `00:3` menționează `07`; propunerea: indexul din rd. 11 se completează cu «· 06 brieful seriei Studio · 07 art direction pentru carusele» (index, nu cuvintele ei).

**D8 (estetica caruselelor: `07` vs `identitate_vizuala.md` / `reguli_imagini.md` / `agent-carusel.md`).** Citate A: `identitate_vizuala.md:27` («Lumina naturala, aspect de viata reala — nu de reclama; …»), `:45` (paleta nude, roz pudrat, piersica…), `reguli_imagini.md:20` («implicit lumină naturală de fereastră»), `agent-carusel.md:58` («implicit lumină naturală, paleta din `identitate_vizuala.md` (flexibilă)»), profilul §7 rd. 43. Citate B: `abordare-noua/07:13–17` («Estetică: luxury beauty editorial»; paleta blush pink, warm peach, ivory, chocolate brown; «soft directional lighting»), `00:3`, `agent-carusel.md:59` (25a). Câștigă `07` (19.11) la carusele. (Rândurile din fișierele A le iau din raportul A1 de azi; nu le-am recitit acum: NEVERIFICAT.) Ce îi aparține: dacă «luxury editorial / studio photography» înlocuiește «viață reală» și la ce formate; Beauty Diaries (`03:3`); excepția The Beauty Club (`STARE.md:9`).
- **V1 (doar carusele; textul vechi se rescrie, nu primește notă):** `identitate_vizuala.md:27` începe cu «La carusele: estetica, paleta, fotografia și lumina din `abordare-noua/07-art-direction-beauty-editorial.md`. La restul formatelor: lumină naturală, aspect de viață reală — nu de reclamă; …» (continuarea veche neschimbată); `:45` la fel pentru paletă; `reguli_imagini.md:20`: «implicit lumină naturală de fereastră; la carusele, lumină direcțională moale (`abordare-noua/07`)»; `agent-carusel.md:58`: «la carusele estetica, paleta și lumina din `07` (punctul 25a); lumina naturală și paleta din `identitate_vizuala.md` doar unde `07` nu spune altceva».
- **V2 (`07` pentru tot feed-ul):** aceleași locuri, fără «la carusele»; atinge și profilul §7 («să nu arate ca reclamă»).
- **V3 (nu se atinge nimic):** conflictul rămâne în text; nu recomand, dar nu aleg.

**X1 (Studio: grep pe fișierul de prompturi).** `auditor-copywriting.md:73` (pct. 21) și `studio_campanie.md:34` (pct. 9): «control mecanic (grep) pe fișierul textelor ȘI pe fișierul de prompturi al `visual-designer`» vs `auditor-copywriting.md:21, 71` («nu auditezi prompturile»; «Nu cuprind prompturile») și rd. 1286. Câștigă rd. 1286 pentru regulă; nu numește Studio. `[a]` Studio rămâne cu grep și pe prompturi: se rescrie rd. 71 «Nu cuprind prompturile» → «Nu cuprind prompturile, cu excepția seriei Studio (pct. 21)». `[b]` se șterge «ȘI pe fișierul de prompturi al `visual-designer`» din rd. 73 și din `studio_campanie.md:34` (riscul rămâne la `verificator-imagini`). `visual-designer.md` nerecitit: NEVERIFICAT dacă are propria verificare a prompturilor.

**X2 (`orchestrator.md:27`, pct. 5).** Vezi G4.4 `[a]` / `[b]`.

**X3.** Ea a permis azi (rd. 1285–1286) modificări directe în fișele `verificator-fapte` și `auditor-copywriting`, fără pasul 1 al protocolului. Nu cere text; cere confirmarea că rămân așa.

**X4 (ținta «~5–6 apeluri»).** Apare în `CLAUDE.md:143`, `auditor-copywriting.md:213`, `studio_campanie.md:35` (NOU), `STARE.md:35`. Cu ordinea din 18.11 executantul e chemat de două ori. `[a]` «~5–6 agenți pe postare» (fraza se schimbă în cele 4 locuri). `[b]` «~6–7 apeluri de agent pe postare». `[c]` se șterge ținta din toate locurile (nu e obligație, nu o respectă nimeni; STARE rd. 36 arată că a fost depășită).

**X5 (reverificarea după sugestii opționale).** `[a]` Excepția 23.10/27.10 rămâne fără dată și fără «vezi X5» (textele `[a]` din G1.3, G2.2, G4.1, G4.3, G4.5, G8.7). `[b]` Excepția dispare (textele `[b]`). Date: `preferinte.md` rd. 1219 cuvintele ei verbatim sunt «Inclusiv sugestiile se aplică de la verificările!!», fără «reverifică»; partea «agentul care le-a dat reverifică» pare parafraza orchestratorului. Dacă e a ei, 18.11 câștigă (mai nouă) și excepția cade, adică `[b]`. Dacă nu, `[a]`.

**X6 (K9: sursa «Așa au toți agenții»).** Singura sursă e `STARE.md:48`; în `preferinte.md` Grep «au toți agenții» nu dă rezultat. G4.8, G7.2 (partea X6), G8.6, G18 se aplică doar după ce orchestratorul confirmă cuvintele ei din conversație și le trece în jurnal.

**X7 (A2 vs ancoră; LIMITE).** `[a]` se păstrează `LIMITE-CE-POT-FACE.md` ca rezumat: G1.10, G1.11, G16.2 cu ancora. `[b]` se mută în `orchestrator.md`, «Limite de rol», doar rândurile care nu sunt deja acolo (pct. 1 din LIMITE: agenți pornesc doar pentru ce e în plan; pct. 2: idee nouă nu pornește agenți; pct. 3: aprobarea nu se extinde; pct. 5–6: ce decide echipa; pct. 10: mesajele) și se șterge `LIMITE-CE-POT-FACE.md`: dispare fișierul-copie care diverge de jurnal. `[c]` registrul nou «Decizii în vigoare» (A2): G1.10, G1.11, G5.1, G16.2 se rescriu pentru acela. Nu aleg.

**D-PAUZĂ (NOU).** Clauze condiționale «cât planul e pe pauză…» (azi planul e activ): `CLAUDE.md:60–61` («(si planul NU e pe pauza)»; «Daca planul e pe pauza si cererea nu da o idee: nu iei niciun item»), `orchestrator.md:47, 52`, `agent-carusel.md:36`, `agent-postare.md:37`, `agent-poza.md:29`, `agent-reels.md:20, 26, 38`, `agent-stories.md:13`, `creative-director.md:27`, `director-marketing.md:21, 30, 75`, `research.md:15, 78`, `verificator-fapte.md:34`, `prompts/instagram_carousel_prompt.md:38, 165`, `instagram_photo_prompt.md:30, 136, 138`, `instagram_post_prompt.md:42, 111, 113`, `instagram_reels_prompt.md:30, 101, 103`, `instagram_stories_prompt.md:14, 115`, `verificare.md:210`, `content_strategy.md:32, 38`, `director_marketing.md:87` («sau «pe pauza»»), `plan_continut.md` indicator («pe pauza»). Între cuvintele ei: `preferinte.md` rd. 745 (14.11 «Planul pe PAUZĂ»), rd. 1207 (reluat 18.11), rd. 1276 («Pauza din plan se ridică doar pentru acest lanț») vs rd. 1316 («pauza din 14.11 s-a încheiat la aprobarea planului»); rd. 1316 spune explicit că punctele 1 și 3 despre «iei următorul item» NU s-au aplicat, fiindcă se sprijineau pe decizia retrasă. Nu pot alege: rd. 1276 presupune pauza încă posibilă, rd. 1316 spune că s-a încheiat; ambele sunt din aceeași zi, nici una nu o abrogă.
- `[a]` se șterg toate clauzele condiționale de pauză (fiecare propoziție se șterge sau fraza ei se reface fără «cât planul e pe pauză»: de ex. `agent-carusel.md:36` «Nu alegi ideea liber: iei următorul item „de făcut” din planul ACTIV aprobat (un plan draft nu e sursă) sau ceri un plan nou; doar ideea ei sau brieful are prioritate.» → «Nu alegi ideea liber: iei următorul item „de făcut” din planul ACTIV aprobat (un plan draft nu e sursă) sau ceri un plan nou. Brieful directorului are prioritate.»); `plan_continut.md` rămâne indicator fără «pe pauza».
- `[b]` clauzele rămân (pauza poate reveni dacă o cere ea; o pauză nouă se notează o dată, într-un singur loc: `plan_continut.md`).
- Dacă `[a]`, `LIMITE` pct. 30 «nu ridică o pauză» se șterge.

**D-INTERZIS (NOU).** Interdicții pentru lucruri oprite de ea, scrise în mai multe locuri, și nu ca reguli de făcut: «Fără comentariu fixat» (`agent-carusel.md:67`, `agent-postare.md:55`, `director-marketing.md:49`, `instagram_carousel_prompt.md:142`, `instagram_post_prompt.md:95`, `verificare.md:191`, `sablon-PENTRU-ANDREEA.md:54`), «Fără Threads» (`agent-carusel.md:67`, `agent-poza.md:57`; loc unic: `REGULI-COMUNE.md:18`), «Fără Canva» (`agent-carusel.md:60`, `agent-poza.md:55`, `unelte.md:14`, `reguli_imagini.md:60`; ea l-a repetat explicit, `preferinte.md` rd. 6, 64, 1237).
- `[a]` se păstrează interdicția doar la locul unic (`REGULI-COMUNE.md` §2 pentru Threads și comentariu fixat; `reguli_imagini.md` pentru Canva) și se șterg copiile din fișe, prompturi, `verificare.md` și șablon.
- `[b]` rămân ca acum. (Canva: ea l-a cerut ferm de mai multe ori; nu propun ștergerea lui în niciun fel fără cuvântul ei.)

**P22, P23, P25 (din §3).** Decizii ale ei: ștergerea excepției pentru caption-urile din 02/03/05.10; ștergerea excepției «fără persoana I» din `verificare.md:48`; locul unic pentru «revizia doar la cererea ei» (`CLAUDE.md:87`).

## 6. Evidența citirii

**Citite integral, la zi, în această rulare:**
- `delegari/cereri/2026-11-24-auditor-reguli-a1-varianta-curata.md` (1–10); `audit/2026-11-24-a1-texte-exacte-lot.md` (1–403)
- `GRESELI-CARE-NU-SE-REPETA.md` (1–30); `context/abordare-noua/00-CITESTE-ma.md` (1–13); `REGULI-COMUNE.md` (1–45)
- `content_agent/CLAUDE.md` integral din textul primit în contextul sesiunii (numerele de rând pentru 56, 58, 60–61, 87, 143, 145–147, 166 din Grep și din raportul A1)
- `/CLAUDE.md` (rădăcină): din textul primit în context
- `orchestrator.md` (1–66); `LIMITE-CE-POT-FACE.md` (1–30); `verificare.md` (1–218); `unelte.md` (1–31); `sablon-PENTRU-ANDREEA.md` (1–75)
- `.claude/agents/verificator-fapte.md` (1–113), `auditor-copywriting.md` (1–222), `agent-carusel.md` (1–119), `agent-postare.md` (1–103), `director-marketing.md` (1–110)

**Citite parțial (intervale exacte):**
- `STARE.md`: rd. 1–138 (rd. 139–223 necitite acum; au fost citite doar prin Grep «pauz»)
- `context/preferinte.md`: rd. 1210–1324; rest doar Grep («pauz», «Canva», «Threads», «comentariu fix», «nu se creeaz|agent nou»)
- `prompts/director_marketing.md`: rd. 18–25, 72–89 + Grep «hook»
- `prompts/instagram_stories_prompt.md`: rd. 8–17, 104–117 + Grep «pauz»
- `.claude/agents/verificator-imagini.md`: rd. 78–91; `arbitru.md`: rd. 40–53
- `prompts/instagram_carousel_prompt.md`, `instagram_post_prompt.md`: doar Grep («hook», «apeluri», «VARIANTE HOOK», «pauz»); `instagram_photo_prompt.md`, `instagram_reels_prompt.md`, `studio_campanie.md`: doar Grep («pauz», «5–6»)
- `.claude/agents/agent-poza.md`, `agent-reels.md`, `agent-stories.md`, `creative-director.md`, `research.md`: doar Grep («pauz», «Threads», «Canva», «comentariu fix»)
- `context/content_strategy.md`, `reguli_imagini.md`, `abordare-noua/02, 07`: doar Grep

**Necitite (motiv):**
- `abordare-noua/01–07` (afară de `00`), `context/instagram_brand_strategy_profile.md`, `identitate_vizuala.md`, `tone_of_voice.md`, `limba_romana_beauty.md`, `brand.md`, `audience.md`, `hashtaguri.md`, `haine_folosite.md`, `plan_continut.md`, `knowledge/`, restul din `.claude/agents/` (inclusiv `auditor-reguli.md`, `visual-designer.md`), `prompts/README.md`, `preferinte.md` rd. 1–1209: nu au fost necesare textelor propuse sau volum; NEVERIFICAT pentru orice concluzie care le-ar privi.
- `outputs/`: nu l-am citit (regula fișei, §3 pct. 2).

Declar în plus: am citit în plus față de lista din fișă `STARE.md`, `LIMITE-CE-POT-FACE.md`, `sablon-PENTRU-ANDREEA.md`, `verificator-imagini.md` și `arbitru.md` (parțial), `unelte.md`.

## 7. Constatările, pe grupe

**Grupa 1 — confirmate direct în sursă:** toate citatele «text actual» din §2, la rândurile din fișierele citite azi (la `CLAUDE.md` după raportul A1 și Grep pe numărul de rând); contradicțiile P12 (`verificator-fapte.md:90` vs `orchestrator.md:60`), P11, P16 (încredere medie), P5 (paragraful «Prioritate la conflict» își conține singur reziduul); lipsa citatelor «Il poti crea» și «Da, fă-l acum» (A1) din `preferinte.md`; ținta «~5–6 apeluri» în 4 locuri; clauzele de pauză din D-PAUZĂ după Grep.

**Grupa 2 — neconfirmate:** (N1) cuvintele ei exacte pentru «Așa au toți agenții» (X6); (N2) dacă `instagram_carousel_prompt.md` și `instagram_post_prompt.md` au ordinea hook → text în șablon; (N3) dacă `tone_of_voice.md` dublează rd. 65 din `instagram_carousel_prompt.md` (P24); (N4) rândurile `identitate_vizuala.md:27, 45` și `reguli_imagini.md:20` (D8): luate din raportul A1; (N5) dacă `visual-designer.md` verifică prompturile (X1); (N6) dacă ținta «~5–6» apare și în alte fișe necitite.

**Grupa 3 — ipoteze:** (I1) G15 (STARE) se poate aplica de orchestrator ca evidență (`orchestrator.md` pct. 6a); (I2) ordinea nouă a hook-ului se aplică la `agent-carusel`/`agent-postare`; `agent-poza`/`agent-reels`/`agent-stories` au altă structură și nu le-am atins; (I3) că ștergerea mențiunilor datate din textele pe care le rescriu nu pierde nimic, provenința rămânând în `preferinte.md`.

**Grupa 4 — decizii ale Andreei:** X5, X6, X7, X4, X2, X3, X1, D3, D4, D8, D-PAUZĂ, D-INTERZIS, P22, P23, P25; aprobarea textelor G1–G18 pe fișier; aprobarea separată a G1.8 și G1.9.

## 8. Reguli verificate (✓/✗)

- Citire obligatorie integrală: ✗ parțial (§6); declarat NEVERIFICAT, fără verdict CURAT.
- Contradicții (cele două citate, fișier:rând, regula care câștigă, corectura): ✓ pentru P1–P25 (citate în §3 și §2).
- Reguli învechite: ✗ găsite (P6, P18, P19, P20, P21, P22, P24 și clauzele de pauză).
- Ordinea de prioritate: ✓ aplicată (`abordare-noua/` și intrările 14.11+ primele; locul unic doar ca loc al regulii); la P5 «Prioritate la conflict» are o contradicție internă pe care o semnalez.
- Dubluri care pot diverge: ✗ (ordinea hook-ului în 8+ locuri; «sugestiile alese de ea» în 8 locuri; ținta «~5–6» în 4; interdicțiile din D-INTERZIS în 7; propun un singur loc pentru ordinea fluxului: `CLAUDE.md`, «Echipa ca agenti separati», celelalte trimit acolo).
- Trimiteri rupte: ✓ în fișierele recitite (excepție: ancorele lipsă pentru `LIMITE` și șablon, X7).
- Reguli imposibile: nu se aplică (K9: agenții nu pot scrie fișierul, X6).
- Sursă și statut: ✗ LIMITE (citat nesursat), șablon (citat nesursat), K9 (X6), «decizia orchestratorului» în `orchestrator.md:66`.
- Aceeași sarcină, instrucțiuni diferite: ✗ (hook; sugestii; reverificare; P16).
- Pasul 0 (tip → surse): ✓ nu e atins de nicio propunere.
- BLOCANT marcat: niciun conflict nerezolvabil în siguranță (la fiecare diferență există o intrare din 14.11+ sau lipsește decizia ei, marcată).
- Fiecare punct: fișier, rând, citat, text curat: ✓ (excepții: G12, D3/D4/D8/X/D-PAUZĂ/D-INTERZIS = variante).
- Nu propun reguli noi: ✓ (fiecare text aliniază, înlocuiește sau șterge ce există).
- N-am modificat nicio regulă și n-am atins `outputs/`; am scris doar acest fișier în `content_agent/audit/`: ✓.
- Dezvoltarea observațiilor (`REGULI-COMUNE.md` §1): nu se aplică. Git/publicare: nu se aplică.

## 9. Ordinea de aplicare și lista fișierelor atinse (pentru auditul pe lot, pasul 5)

Dacă aprobă: 1) `GRESELI-CARE-NU-SE-REPETA.md` (G2); 2) `CLAUDE.md` (G1.1–G1.9; G1.10–G1.11 după X7); 3) `REGULI-COMUNE.md` (G3); 4) `orchestrator.md` (G4); 5) `LIMITE-CE-POT-FACE.md` (G5, sau ștergere la X7 `[b]`); 6) fișele: `verificator-fapte.md`, `auditor-copywriting.md`, `agent-carusel.md`, `agent-postare.md`, `director-marketing.md` (G7–G11), apoi `verificator-imagini.md`, `arbitru.md` (G18, după X6); 7) `verificare.md` (G13; P22, P23 după decizia ei); 8) prompturi: `director_marketing.md`, `instagram_stories_prompt.md` (G6, G14), `instagram_carousel_prompt.md` rd. 65 (P24, după citire), opțional G12 după citire; 9) `sablon-PENTRU-ANDREEA.md` (G16.1); 10) `/CLAUDE.md` (G16.2, după X7); 11) `STARE.md` (G15); 12) `preferinte.md`: doar intrarea de aplicare (pasul 6). Apoi, la cererea ei, rulez pe lot: `audit/2026-11-24-a1-varianta-curata-dupa-aplicare.md`.
