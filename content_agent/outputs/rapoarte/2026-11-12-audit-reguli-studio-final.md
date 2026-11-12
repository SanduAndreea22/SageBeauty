# Audit reguli, validarea FINALĂ a arhitecturii «Studio» (autonomie creativă), 12.11.2026, `auditor-reguli`

**VERDICT: CONFLICTE. 0 BLOCANT real. 4 conflicte de text de aplicat/confirmat înainte de prima campanie (A1–A4), 7 goluri de flux sau de atribuții (B1–B7), 6 fals-defecte posibile la verificatori (C1–C6), restul minore.**
**VERIFICARE INCOMPLETĂ (NEVERIFICAT: punctul 8, `git diff`; vezi secțiunea F).** Nu dau CURAT.
Nu am modificat nicio regulă și n-am atins `outputs/` în afara acestui raport. Raportul anterior oprit a fost ignorat, cum ai cerut; l-am folosit doar pe cel din `...-studio-integrare.md` ca punct de comparație (secțiunea E).
Abrevieri: `studio` = `content_agent/prompts/studio_campanie.md`; `RC` = `REGULI-COMUNE.md`; `CD` = `creative-director`; `VD` = `visual-designer`; `orch` = `orchestrator.md`.

---

## 0. Răspunsuri scurte la cele 9 puncte

| # | Punct | Răspuns |
|---|---|---|
| 1 | Contradicții RC §6 / `studio` / `orch` / fișe CD, VD; ordinea fluxului | Ordinea fluxului e **aceeași** peste tot și **fără circularități**: CD(produs + ipoteze) → research → CD(unghi, experiență, poveste, 3 concepte, ALES, structură) → agent-carusel → CD(copertă) → citirea orchestratorului → VD → verificări → decizia Andreei → generare → verificator-imagini. Rămân: A5 (loc de scriere a copertei), B1 (resync doar în `orch`), B2/B3 (pași de verificare cu întrebări către ea), B4 (evaluator etapa 2), B5 (ajustări după decizie), B6 (alt text înaintea VD). Wording minor: `studio` pasul 6 (A-minor 1). |
| 2 | Atribuții fără suprapuneri | Tabelul «Atribuții» (`studio` rd. 47–54) e coerent pe research / agent-carusel / VD / director / orchestrator. **Suprapuneri reale: CD ↔ VD** (estetică, format, «poveste vizuală», număr de slide-uri vs panoramă: A6/B7) și **alt text** (B6). Zona «atmosferă» e rezolvată corect (CD cuvinte, VD decizii vizuale). |
| 3 | Autonomie vs reguli generale | «Nimic nu se publică fără aprobarea ei» ✓ compatibil. Conflicte de text neactualizate: **GRESELI 5 + `orch` pct. 4** (A2), **A9 / «Hook-ul» în `CLAUDE.md`** (A3), **profil §9** (A1). Limita ~9 apeluri: depășită structural, nu e conflict de text (C5). Bucla de reparație/BLOCANT: se aplică, dar nemapată pe agenții Studio (B5). RC §1 vs §6: compatibile pe fond, cu 2 formulări de strâns (A1, C3). |
| 4 | Autenticitate aplicabilă de verificatori | Aplicabilă în principiu prin RC §6 rd. 41; **3 reguli nu au verificator desemnat** și `concepte.md` (cu etichetele fapt/interpretare) nu e pe nicio listă de intrări (C3). |
| 5 | Fără nume comerciale vs RC §5, `hashtaguri.md`, verificatori | Fără conflict cu RC §5 (domeniul lui e EXPERIENȚĂ/MIXT) și cu `hashtaguri.md` (seturile nu conțin #marcă). Goluri: alt text și titlu/caption TikTok nu sunt nominalizate în regula 4; nimeni nu face grep-ul de nume la Studio; seturile de hashtag-uri «recenzii» nu se potrivesc (C4). |
| 6 | research / agent-carusel | **research:** rezolvat suficient prin RC §6 + `studio` («observă, nu creează»), cu condiția ca cererea să-i spună să citească `studio` (B3-bis) și cu o diferență de citate (atribuit autoarei vs «fără nume de persoane»). **agent-carusel:** rezolvat prin RC §6 + cererea detaliată din `orch` rd. 35; rămâne riscul din punctele de audit 4/6/9 (C1). |
| 7 | Proba | Consecventă: `studio` rd. 57, `director_marketing.md` rd. 77, `CLAUDE.md` (rând «Loc unic»). Fără conflict cu «Ritm 7/săptămână, țintă» (`content_strategy.md` rd. 11): doar observații (O2). |
| 8 | Fluxul obișnuit neatins; 15 fișe nemodificate | Prin Grep: în `.claude/agents/` «Studio/STUDIO/studio_campanie/creative-director/visual-designer» apare DOAR în `creative-director.md` (12) și `visual-designer.md` (14); în `prompts/` doar `README.md` (1), `director_marketing.md` (1), `studio` (27); `verificare.md` rd. 15 are doar un pointer. **`git diff`: NEVERIFICAT** (n-am Bash). |
| 9 | verificare.md vs TIP: STUDIO | 8 puncte cu risc de fals defect; RC §6 acoperă 3, lasă descoperite 5 (tabel în C6). |

---

## A. Conflicte de text (citate, fișier:rând, câștigă, corectură)

### A1. Profil §9 (experiențe inventate) vs experiențe imaginare la Studio — NU e BLOCANT, cere pointer + «da» de la Andreea
- Profil `instagram_brand_strategy_profile.md` rd. 60: «experiențe sau rezultate inventate care **nu au fost aprobate de Andreea**… Prețuri, produse, ce conține produsul, cifre, afirmații medicale și păreri ale altora nu se inventează deloc, nici cu aprobare.»
- `studio` rd. 36–37: «**Experiențe creative (imaginare):** povești, scenarii, ritualuri… recognoscibile ca ficțiune»; RC §6 rd. 37: «o poveste, un scenariu sau un ritual imaginat NU e o „experiență a Andreei” (RC §1 nu se aplică lor)».
- Pointerul din profil există doar la «reclamă» (rd. 44 și 59), nu și la experiențe imaginare. Profilul câștigă față de RC/`studio`/preferinte (`CLAUDE.md`, «Prioritate la conflict»: «NU bate profilul strategic»); singurul care îl bate e «Andreea acum» (12.11 «Asta e oficial», `preferinte.md` rd. 666). Rezolvarea e sigură (decizia ei explicită e de partea Studio), deci nu BLOCANT, dar fără pointer în profil un agent care citește profilul (obligatoriu pentru toți) vede interdicție.
- Corectură minimă, `instagram_brand_strategy_profile.md` §9, la rd. 60, o propoziție: «Excepție doar pentru seria «Studio» (Andreea, 12.11): povești/scenarii imaginare recognoscibile ca ficțiune, fără persoana I, fără prezentare ca experiență a ei; `prompts/studio_campanie.md`, RC §6. Interdicțiile pentru prețuri, produse, ce conține produsul, cifre, medical rămân.» Prin protocol, cu «da» al ei.
- Legat: RC §1 rd. 9 «păreri sau cuvinte INVENTATE puse în gura altor persoane» (NICIODATĂ, nici cu aprobare). Un scenariu cu personaj ficțional care «spune» ceva nu e o opinie a unei persoane reale, dar RC §6 nu o spune. Corectură, RC §6 rd. 37, adăugat: «…(personajele ficționale nu sunt «persoane reale»; replici atribuite unor persoane reale rămân interzise)».

### A2. GRESELI 5 / `orch` pct. 4 («doar», «niciodată întrebări de fapt») vs «informație esențială pe care numai ea o poate furniza»
- `GRESELI-CARE-NU-SE-REPETA.md` rd. 11 (pct. 5): «Nu-i pui Andreei întrebări de fapt… Întrebările către ea le pune doar orchestratorul» (listă închisă de excepții, fără «informație esențială»).
- `orch` rd. 12 (pct. 4): «**Singurul care o întreabă… Doar:** [listă]… Niciodată întrebări de fapt.»
- vs `studio` rd. 6 și 22, RC §6 rd. 36, `orch` rd. 37, CD fișa rd. 28: «dacă lipsește o informație esențială pe care numai ea o poate furniza, orchestratorul o întreabă punctual».
- Câștigă: «Andreea acum» (`preferinte.md` rd. 668, 12.11, cuvintele ei) față de GRESELI (11.10) și `orch`; nu e BLOCANT. Dar `CLAUDE.md` («Prioritate la conflict», A13) cere ca la aplicarea unei decizii recente să se actualizeze și textul vechi: «cand o aplici, actualizezi si textul vechi». GRESELI 18 e deja respectat de `studio` rd. 22 («după ce a căutat în `knowledge/`, `outputs/log.md`, `context/preferinte.md`»).
- Corectură: `orch` pct. 4, la «Doar:» adăugat «(+ la TIP: STUDIO: informație esențială pe care numai ea o poate furniza, punctual, o singură dată, după căutarea din GRESELI 18; `studio`, RC §6)»; GRESELI 5, la lista excepțiilor, aceeași paranteză (fișier al ei: doar cu aprobarea ei, prin protocol).
- Reziduu: `orch` rd. 11 (pct. 3b) și `limba_romana_beauty.md` 4c(d): «la dezacord între cei doi o întrebi pe Andreea 2–3 rânduri» = încă o întrebare între pași, neacoperită la Studio; vezi B2.

### A3. «Hook-ul: executantul propune, directorul alege» (A9) vs «CD alege varianta de copertă» la Studio
- `CLAUDE.md`, «Echipa ca agenți separați»: «**`director-marketing` alege hook-ul și dă avizul** (regula veche, confirmată de Andreea 2026-10-13, A9)»; paragraful «Hook-ul (2026-09-30, Andreea)»: «directorul o alege pe cea mai bună»; `preferinte.md` rd. 319 («hai să fie ca regula veche»). Și fișa `director-marketing.md` rd. 13 și 22, `orch` rd. 7 (pct. 2).
- vs `studio` rd. 19 și 71 («la Studio nu o alege `director-marketing`»), RC §6 rd. 39 (CD = varianta de copertă; director «nu alege… hook-ul»), `director_marketing.md` rd. 77.
- Câștigă pentru TIP: STUDIO: RC §6 + principiul de autonomie (12.11, mai nou decât 13.10). **Atenție la statut:** nicio intrare datată din `preferinte.md` rd. 640–668 nu spune că ea a stabilit «CD alege coperta»; e o decizie a orchestratorului, fără «de confirmat» explicit (spre deosebire de «research nu propune ajustarea», rd. 664). Trebuie arătată Andreei odată cu arhitectura.
- Corectură: `CLAUDE.md`, paragraful «Hook-ul» și rândul «Alegerea hook-ului» din «Loc unic», o paranteză: «(la TIP: STUDIO copertă o alege `creative-director`, RC §6; fără aviz de hook al `director-marketing`)»; `director_marketing.md` rd. 23 («Aviz de hook… (fluxul simplu)») e deja limitat la fluxul simplu, deci rămâne.

### A4. `CLAUDE.md` pct. 7: două propoziții care se bat în aceeași linie
- `CLAUDE.md`, «Selecția informațiilor», punct 7: «Notele și părerile ei **NU intră decât la cererea ei explicită**; notele și părerile ei **NU se folosesc**…».
- vs `studio` rd. 26 (regula 2): «Notele și părerile personale ale Andreei nu se folosesc (nu e recenzia ei)» (fără excepție), CD fișa rd. 23.
- Câștigă `studio` (loc unic) și excepția absentă din fișe. Corectură, `CLAUDE.md` pct. 7: șters «decât la cererea ei explicită»; rămâne «nu se folosesc». (Dacă ea vrea totuși excepția, trebuie scrisă în `studio`, nu doar în `CLAUDE.md`.)

### A5. Unde se scrie varianta de copertă aleasă (contradicție între 3 locuri)
- CD fișa rd. 18 (resp. 3): «o scrii **în fișierul textelor**»; CD fișa rd. 33 (Scrii): `outputs/studio/AAAA-LL-ZZ-concepte.md` … «apoi (rularea 3) varianta de copertă aleasă»; `studio` rd. 71: «alege varianta (linie în **același fișier**)»; `studio` rd. 74: «Un singur autor per fișier».
- Dacă CD scrie în fișierul `agent-carusel`, încalcă «un singur autor per fișier»; dacă scrie în `concepte.md`, VD (care primește «textele finale cu varianta aleasă», VD fișa rd. 34) trebuie să citească ambele fișiere.
- Câștigă: `studio` (loc unic) dar el însuși e ambiguu. Corectură: `studio` rd. 71 → «alege varianta într-o secțiune «COPERTĂ ALESĂ» din `concepte.md`»; CD fișa rd. 18 → «în `concepte.md`»; VD fișa rd. 34 → «și fișierul `concepte.md` (copertă aleasă)»; `orch` rd. 35 neschimbat.

### A6. CD «estetică, format, poveste vizuală» vs «CD nu decide formatul, paleta, compoziția, panorama»
- CD fișa rd. 12: conceptul definitiv are «**poveste vizuală**»; rd. 25 (regula 4): «3 concepte vizibil diferite (**estetică, format**, emoție)»; `studio` rd. 9: estetici nominalizate (Luxury, Pink Luxury, Cinematic…) sau «complet neașteptată».
- vs `studio` rd. 51 (CD NU face): «nu decide compoziția, paleta, **formatul**, panorama», rd. 51/54: atmosferă «cuvinte, nu specificații vizuale»; VD fișa rd. 17: VD decide formatul.
- Câștigă `studio` (CD dă emoția/atmosfera în cuvinte). Dar cerința «≥1 concept complet neașteptat» (Andreea 12.11) cere ceva vizual; fără regulă, CD fie încalcă tabelul, fie nu poate diferenția conceptele.
- Corectură: CD fișa rd. 25 → «vizibil diferite prin idee, poveste, emoție și registru (cuvinte: ex. «cinematic», «neașteptat»; fără paletă, compoziție sau format)»; rd. 12 «poveste vizuală» → «poveste (în cuvinte)». `studio` rd. 9/Atribuții: o frază «registrul estetic = cuvinte; execuția = VD».
- Variantă conexă (B7): CD fixează 3–5 slide-uri, VD alege panorama (3 panouri) și nimeni nu spune ce se întâmplă cu 4–5 slide-uri.

### Minor la wording (nu contează la prioritate)
- `studio` rd. 21: pasul 6 înșiră «Verificările… Andreea generează imaginile → `verificator-imagini`» înaintea paragrafului care pune decizia finală înainte de generare (rd. 22). `orch` rd. 35 are ordinea corectă. Corectură: `studio` rd. 21 → «…verificările → decizia ei finală → generare → `verificator-imagini`».
- `reguli_imagini.md` rd. 52 spune încă «imagini AI **marcate**» (decizia 12.11: declarare doar prin etichetele native; rd. 55 e corect). Propun «etichetate prin funcțiile native ale platformei».
- `orch` rd. 9 (pct. 3a) și rd. 52 («Fără note meta») nu menționează excepția Studio pentru conținutul `-PENTRU-ANDREEA.md` (reminder + cercetare + concepte); `orch` rd. 37 acoperă doar «fără istoricul verdictelor».

---

## B. Goluri de flux și de atribuții (intrări/ieșiri neclare)

**B1. Resincronizarea text → prompt e doar în `orch` rd. 36, nu în `studio` (loc unic).** Corectură: mutată în `studio` («după pasul 6, dacă o verificare schimbă un text: orchestratorul trimite la VD doar să actualizeze textul exact în prompturile afectate; reverifică `paznic-reguli` o dată»). `orch` doar trimite la `studio`.

**B2. Pași de verificare cu întrebare către Andreea, în contradicție cu «nu e întrebată între pași».**
- `orch` rd. 10 (pct. 3c): sugestiile auditorului «i se arată integral» și ea alege (23.10); `orch` rd. 11 (pct. 3b): la dezacordul parafrazelor «o întrebi pe Andreea».
- `studio` rd. 22: «Andreea nu e întrebată între pași»; excepțiile: doar informație esențială și BLOCANT.
- Corectură (RC §6): «la Studio, erorile obiective ale auditorului se repară; sugestiile editoriale le decide `creative-director` (sau le pune în pachetul final); la dezacord de parafraze `agent-carusel` reformulează, apoi o reverificare, apoi BLOCANT; nu se întreabă Andreea între pași».

**B3. Cererea către `research` nu spune «TIP: STUDIO, citește `studio` și RC §6».** `orch` rd. 35 o spune pentru `agent-carusel`, nu pentru research. Research citește RC integral (deci §6), dar `studio` nu e pe lista lui. Consecințe: (a) fișa research rd. 48 (regula 15: citat «atribuit autoarei lui») vs `studio` rd. 17 («citate… **fără nume de persoane**») — la Studio câștigă `studio`, dar nu are cum să afle; (b) etichetele `[OPINIE INDIVIDUALĂ]` / `[TENDINȚĂ]` nu sunt în setul închis din fișa lui (rd. 30–31: [F][H][R][LIPSA][O]); (c) «povești/perspective» e rezolvat prin «observă, nu creează» (RC §6 rd. 39). Corectură: `orch` rd. 35, în cererea către research: «TIP: STUDIO; citește `studio_campanie.md`; etichete [OPINIE INDIVIDUALĂ]/[TENDINȚĂ]; citate fără nume; povești = ce relatează sursele (cu URL), nu povești propuse». Fișa research rămâne nemodificată (decizia 12.11).

**B4. Evaluator etapa 2 nu e definită pentru STUDIO.** `studio` rd. 21 cere «evaluator-romana (2 etape)»; fișa lui (rd. 50–56) o definește doar la EXPERIENȚĂ/MIXT (note ale ei) și, la EDUCAȚIONAL, ca verificare «fără note/păreri + sursă din Fișa de surse». La Studio notele nu intră, deci etapa 2 nu are sursă. Corectură, RC §6 (o linie): «la Studio etapa 2 = fidelitate față de `concepte.md` (ALES) și raportul research; nu față de notele ei; ficțiunea nu se judecă ca fapt».

**B5. «Cere ajustări» și bucla de reparație nu sunt mapate pe agenții Studio.** `studio` rd. 22: decizia ei e «aprobă / respinge / cere ajustări», dar nu spune cine execută (text → `agent-carusel`; vizual → VD; concept → CD) și dacă ajustările cer reverificare ori sunt în afara limitei «o trecere + o reverificare» (`CLAUDE.md`, A10). Plus: `NICIO CAMPANIE ACEST WEEK` nu spune dacă se anunță Andreea. Corectură, `studio` după rd. 22: «ajustările cerute de ea ajung la agentul vizat; verificările se reiau doar pe partea schimbată; nu se numără la limita de runde; «NICIO CAMPANIE» = orchestratorul o anunță într-o linie».

**B6. Alt text înaintea VD.** `studio` rd. 19 pune alt textul la `agent-carusel` (pasul 4), dar alt textul descrie imaginea, iar imaginea o decide VD abia la pasul 5 (compoziție, panoramă). Risc de nepotrivire (corector-logica criteriul 4.6). Corectură: alt text scris de VD (în art direction) pe baza prompturilor, sau `agent-carusel` îl scrie după VD; trecut în tabelul «Atribuții».

**B7. Număr de slide-uri (CD, 3–5) vs panoramă (VD, 3 panouri).** Nimic nu spune dacă panorama acoperă tot caruselul sau 3 din 4–5 slide-uri, nici că VD nu schimbă numărul. Corectură, `studio` «Panorama»: «panorama acoperă 3 slide-uri consecutive din structura dată; VD nu schimbă numărul sau rolurile slide-urilor».

---

## C. Verificatori și false defecte la TIP: STUDIO

**C1. `auditor-copywriting` (puncte 4, 6, 9) + linia TIP.**
- `verificare.md` rd. 107–108: «cititoarea înțelege ce este produsul, **ce caracteristici are**»; rd. 119–123 (punct 6): «descriu caracteristici concrete (textura, finisajul, nuanța, ingredientele)… înlocuiește adjectivele generice»; rd. 141: «informații suficient de concrete pentru a… înțelege produsele». Fișa `auditor-copywriting.md` rd. 45–50, 60–64, 80–85 (copiate).
- vs `studio` rd. 28 («textele rămân despre idee, nu despre produs»), rd. 26–30, RC §6 rd. 38 (verificatorii nu cer nume de produs): RC §6 acoperă doar numele, nu caracteristicile. Auditorul ar da EROARE/SUGESTIE «adaugă textura/nuanța» (dar fișa lui rd. 114 îi interzice să propună fapte noi) ⇒ fals defect + presiune spre beneficii.
- `orch` rd. 48: pachetul are «TIP: EXPERIENȚĂ / EDUCAȚIONAL / MIXT»; fișa auditorului rd. 113: lipsă TIP ⇒ «TIP necunoscut: lungimea caption-ului NEVERIFICAT» ⇒ fals NEVERIFICAT la Studio.
- Corectură: RC §6, o linie: «`auditor-copywriting`: punctele 4, 6, 9 (caracteristici concrete ale produsului) nu se aplică la Studio; nu cere nume sau caracteristici; verifică doar că nu apar fapte nesusținute; caption IG = o frază, TikTok = 1–2 propoziții (`tone_of_voice.md`)». `orch` rd. 48: «TIP: STUDIO» acceptat în pachet. Aceeași linie vizează `agent-carusel` fișa rd. 44 (regula 14: aplică de la scriere punctele 4/6/9).

**C2. `corector-logica`: testul rezumatului.** Fișa lui rd. 44 (regula 5) și rd. 35 (4.9): «dacă testul rezumatului (teză → motiv → concluzie) nu poate fi scris, sau un verdict nu are propoziție-motiv, e DE REPARAT». O campanie de atmosferă/ritual (scurtă, emoțională) nu are teză-argument. Fals NECLAR probabil. Corectură, RC §6: «la Studio testul rezumatului = ce evocă/spune campania (fără teză-argument obligatorie)»; la fel `agent-carusel` fișa rd. 41 (argument în 3 propoziții, «Test argument»).

**C3. Autenticitate (RC §6 rd. 41): cine ce verifică.**
- Atribuit: `verificator-fapte` (afirmații despre produs în raport research; ficțiune recognoscibilă); `paznic-reguli` (fără persoana I despre produs; fără citate de recenzii).
- **Neatribuit:** (a) «opinie izolată prezentată ca tendință / «mulți oameni spun» doar la ≥3 surse» — `verificator-fapte` e cel logic, dar fișa lui nu spune; (b) «fapt vs interpretare separate» (etichetele sunt în `concepte.md`, iar fișierul **nu e pe nicio listă de intrări**: `verificator-fapte` rd. 74–77 «conținutul, brief-ul, Fișa de surse, raportul research»); (c) scurgerea unei etichete `[INTERPRETARE CREATIVĂ…]` în text (paznicul caută doar `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]`, fișa rd. 50).
- Plus ambiguitate: `studio` rd. 26 / rd. 42 («nu le atribui unor cumpărători reali») vs rd. 42 («mulți oameni spun…» la TENDINȚĂ). Citirea corectă: «nu inventezi și nu atribui»; «mulți spun» la tendință documentată e permis. Propun «nu le inventezi și nu le atribui» identic în ambele locuri.
- Plus RC §6 rd. 37: «RC §1 nu se aplică lor» e prea larg (pare să scoată și lista «NICIODATĂ»: prețuri, cifre, medical, ce conține produsul). Acoperit de `verificare.md` §1 (orice tip) și GRESELI 6–7, dar merită clarificat.
- Corectură: RC §6 rd. 41: «`verificator-fapte`: + tendința ≥3 surse; primește `concepte.md` și raportul research în pachet; `paznic-reguli`: + grep etichete `[…]` rămase și nume comerciale (C4)»; RC §6 rd. 37: «…(RC §1 «NICIODATĂ» rămâne valabil în scenarii)». `orch` rd. 35: pachetul verificatorilor = `concepte.md` + raport research + Fișa de surse STUDIO.

**C4. «Fără nume comerciale» (RC §6 rd. 38; `studio` rd. 28).**
- vs RC §5 rd. 26: domeniu EXPERIENȚĂ/MIXT (+ «X vs Y»), deci nu se aplică la Studio ✓ fără conflict; `verificator-fapte` fișa rd. 28 (compară termeni) și `paznic` rd. 52 (reg. 19) sunt tot condiționate de EXPERIENȚĂ/MIXT ✓.
- vs `hashtaguri.md` rd. 5–15: niciun set nu conține #marcă ✓. Dar seturile 1 și 4 («#HonestBeautyReviews», «#WorthTheHype», «#ProductReview») prezintă postarea ca recenzie, în contradicție cu `studio` rd. 26 («nu e recenzia ei»). Corectură: `studio` regula 4/6 → «hashtag-uri Studio: setul 3 din `hashtaguri.md` sau tematice; fără seturile de recenzii, fără #marcă, fără #AI».
- Regula 4 enumeră «caption, texte pe imagini, hashtag-uri»; **alt text** (agent-carusel rd. 31) și **titlu/caption TikTok** nu sunt nominalizate. Corectură: «caption IG, titlu/caption TikTok, texte pe imagini, alt text, hashtag-uri».
- GRESELI 13 («produsele se numesc explicit») și evaluator-romana rd. 17 («pe Rare Beauty» = elipsă) ar putea da fals defect; acoperit parțial prin RC §6 rd. 38 («verificatorii NU cer nume de produs»). Suficient dacă se adaugă și «nu marchează lipsa numelui ca elipsă».
- Nimeni nu face grep-ul de nume la Studio: de pus pe `paznic-reguli` (C3).

**C5. Limita «~9 apeluri de agent pe postare» (`CLAUDE.md`, «Echipa ca agenți separați») vs Studio.** Un Studio parcurge ≈ 13–14 apeluri (CD ×3, research, agent-carusel, VD, evaluator ×2, corector, fapte, paznic, auditor, verificator-imagini, + resync). E «țintă… fără reverificări», nu limită dură; nu e conflict, dar rămâne nerezolvat din auditul anterior. Corectură: `studio`, o frază: «Studio: ținta de ~9 apeluri nu se aplică; rămân limitele de runde pe agent».

**C6. `verificare.md` la TIP: STUDIO: ce dă fals defect și dacă RC §6 acoperă.**

| Loc | Text | Risc la Studio | RC §6 acoperă? |
|---|---|---|---|
| §0 rd. 19 | «Tipul e corect (EXPERIENȚĂ / EDUCAȚIONAL / MIXT)» | STUDIO nu e în listă | ✓ pointer rd. 15 + RC §6 rd. 35 |
| §0 rd. 21 / intro rd. 8 | «fără eu» / lista frazelor la persoana I «goală» | nu spune STUDIO | ✓ analog EDUCAȚIONAL (A4), de adăugat «STUDIO: lista goală» |
| §2 rd. 44 | hook = «situație reală a publicului (nu un subiect general)» | coperta de atmosferă/neașteptat ar pica | ✗ de nuanțat: la Studio hook = emoție/curiozitate înțeleasă pe prima imagine (criteriul (c), `studio` rd. 60) |
| §2 rd. 48 | «Rolul postării… cea din „Ce produce” din brief» | nu există brief de director | ✗ (vezi B8 mai jos) |
| §2 rd. 53 | «Produse și PR: numele produselor/mărcilor exacte» | cere nume | ✓ RC §6 rd. 38 |
| §3b pct. 4, 6, 9 | caracteristici concrete ale produsului | fals defect | ✗ C1 |
| §5b rd. 189 | «melodie propusă [DE APROBAT]» | `studio` rd. 19 nu o listează | ✗ minor: `agent-carusel` rd. 66 o scrie oricum; de adăugat în `studio` rd. 19 |
| §6 rd. 218 | «Ideea vine din `plan_continut.md`» | CD alege ideea | ✗ **B8** |
| §4 rd. 79–80, 167 | «o singură imagine, 4:5» | panorama 12:5 | ✓ RC §6 rd. 37 (panoramă), acoperit; prompturile 12:5 nu sunt nominalizate |

**B8 (legat de C6 și de «Ideea vine din plan»). Ideea nu vine din plan la Studio, dar regula generală o cere.** `CLAUDE.md` «Ideea vine din planul aprobat, nu se alege liber», `verificare.md` rd. 218, `agent-carusel.md` rd. 35 (regula 7) vs `studio` rd. 16 + autonomie. RC §6 nu are carve-out ⇒ `paznic-reguli` (verificare §6 e pe lista lui) ar da ✗. Corectură, RC §6, în lista «Excepții»: «ideea o alege `creative-director`; `director-marketing` rezervă doar slotul; «Ce produce», «Dovada», «Îndoiala» din brief = neaplicabile».

---

## D. Fapte confirmate (fără defect)

- **Ordinea fluxului** identică în `studio` rd. 16–22, `orch` rd. 35, CD fișa rd. 16–18 și 38, VD fișa rd. 34 și 39. Fără circularități: research nu depinde de concepte, CD(1) nu depinde de research; buclele rămân verificare → executant → același verificator, cu limita de runde.
- **Intrări/ieșiri**: tabelul `studio` rd. 66–73 e complet față de fișele CD/VD, cu excepțiile A5, B6, C3(b).
- **«Nimic nu se publică fără aprobarea ei»** (`CLAUDE.md`): compatibil; ea decide final și postează manual (`studio` rd. 22, RC §6 rd. 42).
- **GRESELI 18** (cauți înainte să ceri): respectat de `studio` rd. 22 și `orch` rd. 37.
- **GRESELI 5** (excepția aprobării experienței propuse): nu se aplică la Studio; RC §6 rd. 37 («RC §1 nu se aplică»). Compatibil.
- **RC §1 vs §6**: pe fond compatibile: RC §1 reglementează experiențe ale Andreei și păreri ale persoanelor reale; §6 ficțiune recognoscibilă fără persoana I. Strângeri: A1, C3.
- **Fișele research, agent-carusel**: rezolvate prin RC §3 («la orice diferență câștigă RC»), RC §6 rd. 37/39 și cererea orchestratorului; research nu primește «concepte», doar observă; agent-carusel scrie DOAR texte, 3–5 slide-uri, în `outputs/studio/`. Fișele lor nu s-au modificat (nicio apariție Studio în ele).
- **Proba** (7): `studio` rd. 57 = `director_marketing.md` rd. 77 = `CLAUDE.md` («Loc unic», rândul Studio). Compatibil cu «7 postări/săptămână, țintă, nu obligație» (`content_strategy.md` rd. 11) și cu «fără obligația de a publica».
- **Trimiteri existente:** `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md`, `…-exemplu-carusel-panoramic-dior-lip-glow/README.md`, `outputs/rapoarte/2026-11-12-retentie-si-follow.md`: există. Poze de produs în `knowledge/poze/`: există (pool suficient; nu am verificat produs cu produs că au și fapte).
- **Fără Threads, Story Instagram, Canva, comentariu fixat** în fișierele Studio.

**Observații (fără acțiune imediată):**
- O1. `reguli_imagini.md` rd. 52: paragraful rămâne greu de citit (excepția Studio înaintea «Imaginile… sunt generice»). Nu e conflict.
- O2. `director_marketing.md` rd. 76 / fișa rd. 46: «maximum 1–2 experimente per plan». Nu e spus dacă slotul Studio e experiment; `studio` rd. 57 nu leagă. Decide Andreea (nu blochează).
- O3. Profil §8 (tipuri de conținut) nu listează Studio; §2 («păreri sincere… experiența mea reală») și §6 (ton personal) se potrivesc cu Studio doar prin vocea ei și «tu». Observație.
- O4. Practic: unele site-uri de recenzii pot fi blocate de proxy (`unelte.md` rd. 16); research raportează [LIPSĂ]. Pragul ≥3 surse independente poate rămâne neatins; fără conflict de text.
- O5. Statut «de confirmat» de la orchestrator (nu ale ei): CD alege coperta (A3); director-marketing doar ziua/proba; ≥3 surse; fără citate; fără persoana I la povești. De arătat Andreei odată cu aprobarea arhitecturii (`orch` rd. 34 spune deja că nu se pornește nicio campanie fără aprobare).

---

## E. Statut față de raportul de integrare (`2026-11-12-audit-reguli-studio-integrare.md`)

| Punct din raportul anterior | Statut | Notă |
|---|---|---|
| 1.1 pct. 7 experiențe propuse vs RC §6 | REZOLVAT (cu reziduu A4) | parantezul a dispărut; a apărut contradicția internă din pct. 7 |
| 1.2 wordmark/logo/slogan nehotărât | REZOLVAT | decizia Andreei 12.11 («fără logo, wordmark, slogan, mențiuni AI») în `studio` rd. 27 |
| 1.3 «1/săptămână» duplicat în `CLAUDE.md` | REZOLVAT | e decis de ea; rămâne ca copie cu loc unic indicat |
| 1.4 resincronizare text → prompt | PARȚIAL | e în `orch`, lipsește în `studio` (B1) |
| 1.5 poză lipsă către Andreea vs GRESELI 5/18 | REZOLVAT | `studio` rd. 25: «nu se cere poza la Andreea; se alege alt produs»; compatibil cu `identitate_vizuala.md` rd. 59 |
| 1.6 circularitate research ↔ CD | REZOLVAT | CD alege produsul și ipotezele înaintea research |
| 2.1 agent-carusel prin RC §6 | REZOLVAT | cererea din `orch` rd. 35 conține tot |
| N3 liste de citit cu `studio` | REZOLVAT | CD rd. 31 și VD rd. 33 |
| N5 nume de fișiere neasignate | PARȚIAL | `studio` rd. 70, 72, 74 le asignează; rămâne A5 |
| A1c (nume produs în caption) | REZOLVAT | `studio` rd. 28, RC §6 rd. 38; goluri minore C4 |
| A12 (formulare «reproducere oficială») | PARȚIAL | `studio` rd. 29, 77: «AI nu e prezentată ca reproducere oficială», acum fără inversare; ok |
| M1 `reguli_imagini` citat greșit | REZOLVAT | rd. 7 din `studio` nu mai citează `reguli_imagini.md` ca loc al «reclamei»? (rd. 9 îl citează în lista de excepții; la rd. 52 excepția există) |
| M4 limita ~9 apeluri | NEREZOLVAT | C5 |
| M3 «Fără note meta» vs reminder | NEREZOLVAT | minor (A, wording) |
| M6 profil §8 fără Studio | NEREZOLVAT | O3 |
| Reziduu «imagini AI marcate» | PARȚIAL | rămâne la `reguli_imagini.md` rd. 52 |
| NOU în acest raport | NOU | A1, A2, A3, A5, A6, B2–B8, C1–C4, C6 (în mare parte legate de noul principiu de autonomie și de extinderea la experiențe imaginare) |

---

## F. Fișiere citite integral / ce NU am citit

**Citite integral:** `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `CLAUDE.md` (primit în context, integral); `prompts/studio_campanie.md`; `prompts/director_marketing.md`; `prompts/README.md`; `orchestrator.md`; `verificare.md`; `unelte.md`; `context/instagram_brand_strategy_profile.md`; `context/hashtaguri.md`; `.claude/agents/creative-director.md`, `visual-designer.md`, `research.md`, `agent-carusel.md`, `verificator-fapte.md`, `paznic-reguli.md`, `auditor-copywriting.md`, `evaluator-romana.md`, `corector-logica.md`, `verificator-imagini.md`, `director-marketing.md`; `outputs/rapoarte/2026-11-12-audit-reguli-studio-integrare.md`; `context/preferinte.md` rd. 640–668 (intrările din 12.11, inclusiv cele 3 despre experiență/autonomie).
**Citite parțial:** `context/identitate_vizuala.md` rd. 20–69; `context/reguli_imagini.md` rd. 48–56; `context/tone_of_voice.md` rd. 30–55; `context/preferinte.md` + Grep pentru «A9»; `content_strategy.md` doar Grep pe «Ritm».
**Doar Grep/Glob (necitite):** `limba_romana_beauty.md` (4c(d) doar din citate), `content_strategy.md` integral, `brand.md`, `audience.md`, `plan_continut.md`, `outputs/log.md`, `STARE.md`, `knowledge/examples/…brief…` și exemplul Dior, `knowledge/produse_incercate.md`.
**NU am citit:** `.claude/agents/agent-postare.md`, `agent-poza.md`, `agent-stories.md`, `agent-reels.md`, `verificator.md`, `auditor-reguli.md` (e propria fișă, primită în prompt); `prompts/instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_reels_prompt.md`, `instagram_carousel_prompt.md`, `instagram_stories_prompt.md` (doar Grep «Studio» = 0). Contradicții cu aceste fișe nu sunt raportate.
**NEVERIFICAT:**
- Punctul 8 prin `git diff`: n-am Bash. Dovada e doar prin Grep (secțiunea 0, rândul 8): nicio apariție Studio în cele 15 fișe și în cei 5 executanți; nu prinde ștergeri sau modificări fără cuvântul «Studio».
- Că eticheta nativă AI există pe ambele platforme (spune și `preferinte.md` rd. 658).
- Că fiecare produs din `knowledge/poze/` are și fapte în `knowledge/` (criteriul (a) din `studio`).
- Statutul de aprobare al deciziei «CD alege coperta» (A3): nu l-am găsit scris în `preferinte.md` rd. 640–668.

## G. Reguli verificate (✓/✗)
- ✓ Ordinea fluxului identică în toate cele 5 locuri; fără circularități.
- ✗ Intrări/ieșiri clare la fiecare predare: A5 (copertă), B6 (alt text), C3(b) (`concepte.md` neintrat în verificatori).
- ✗ Atribuții fără suprapuneri: A6 (CD ↔ VD), B6, B7.
- ✓ «Nimic nu se publică fără aprobarea ei»; ea decide final și postează manual.
- ✗ Orchestratorul «singurul care o întreabă»: A2, B2.
- ✗ «Hook-ul: executantul propune, directorul alege» vs CD copertă: A3.
- ✓ GRESELI 18; GRESELI 5 (excepția experiențelor): nu se aplică; ✗ GRESELI 5 (listă închisă) vs «informație esențială»: A2.
- ✗ Limita ~9 apeluri: C5 (țintă, nu BLOCANT).
- ✓ Bucla de reparație/BLOCANT se aplică; ✗ nemapată pe «ajustări» și pe agenții Studio: B5.
- ✓ RC §1 vs §6 compatibile pe fond; ✗ două formulări de strâns: A1, C3.
- ✗ Autenticitate aplicabilă de verificatori fără contrazicere de fișe: C3 (neatribuit), B4.
- ✓ RC §5 vs «fără nume comerciale»; ✓ `hashtaguri.md` fără #marcă; ✗ seturi «recenzii», alt text, grep nume: C4.
- ✓ research: fișa nu contrazice «observă, nu creează»; ✗ cerere fără «citește studio»: B3.
- ✓ agent-carusel: acoperit prin RC §6; ✗ punctele 4/6/9 de audit și testul argument: C1, C2.
- ✓ Proba, fără conflict cu `director_marketing.md` și `content_strategy.md` (observații O2).
- ✓ Fluxul obișnuit și 15 fișe neatinse prin Grep; NEVERIFICAT prin git.
- ✗/✓ `verificare.md` la STUDIO: C6 (5 puncte fără acoperire).
- ✓ Prioritate la conflict aplicată (Andreea acum › profil › `reguli_imagini.md` › `CLAUDE.md` › `preferinte.md`).
- ✓ Fără Threads/Story/Canva/comentariu fixat; trimiteri existente.
- ✓ N-am modificat nicio regulă; n-am atins `outputs/` în afara `outputs/rapoarte/`; n-am făcut git; n-am publicat.
- Nu se aplică: «Dezvoltarea observațiilor» (RC §1; regula 9 din fișa mea).
