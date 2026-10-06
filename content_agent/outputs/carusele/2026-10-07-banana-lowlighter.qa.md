# QA (F, `qa-text`) — Carusel 07.10.2026, Rodial Banana Lowlighter — RUNDA 3 (re-verificare după avizul lui C: hook A)

> Autor: F, 06.10.2026. Rescris peste raportul din runda 2. Verific doar ce s-a schimbat după `.aviz.md` + coerența text–imagine–prompt. Nu aleg hook-ul și nu dau avizul strategic.
> **Citit integral în runda 3:** `2026-10-07-banana-lowlighter.md` (D), `.vizual.md` (E), `.aviz.md` (C), `.hook-ales.md`, raportul meu anterior (`.qa.md` runda 2), `knowledge/produse_incercate.md` (391 rânduri, ambele pagini).
> **Citit parțial (Grep):** `context/reguli_imagini.md` (doar „rând/treime/cuvinte”, fără regulă explicită de rânduri), `outputs/rapoarte/2026-10-06-strategia-de-crestere-draft.md` (doar E1, r.44), `outputs/log.md` (doar „Banana”; linia e prea lungă, nu am recitit tipurile de hook, mă bazez pe runda 2 și pe `.hook-ales.md`).
> **Nereverificate în runda 3 (neschimbate de la runda 2, rămân verdictele de acolo):** haine (`haine_folosite.md`), `preferinte.md`, `despre_mine.md`, `analiza_ten.md`, profilul strategic. **Imaginile generate nu există** (le verifică `verificator-imagini`); prompturile le-am verificat doar textual. Poza `glow-produse-01.jpg` nu a fost redeschisă acum (descrierea ei din runda 2 + `.vizual.md` §0).

## VERDICTE (runda 3)
| Trecere | Verdict |
|---|---|
| 1. REGULI / format | **RESPINS** (1 punct nou, mic și rapid de rezolvat: titlul hook A are 5 cuvinte, E1 cere 6–7; vezi N1). Restul modificărilor trece. |
| 2. FAPTE / cifre | **CORECT** (toate frazele personale au sursă; vezi tabelul). |
| 3. LOGICA / claritate | **CLAR** pentru textul slide-urilor (L1 și L5 rezolvate). 1 corectură de note interne ale lui D (N3), fără efect asupra postării. |

Nu pot declara fluxul liber către Poarta 2 până la N1 (decide C; nu îl rezolv eu). Blocantele `[DE APROBAT]` / `[CONTRADICTIE]` de la final rămân active.

---
## Starea problemelor din runda 2
| # | Problemă veche | Stare | Dovadă |
|---|---|---|---|
| L5 | Slide 2 nu numea produsul pe imagine cu 5 produse | **REZOLVAT** | `.md` r.13: „Banana Lowlighter la mine: concealer și iluminator.”; identic în `.vizual.md` slide 2 (prompt r.47 și text r.43) |
| L1 | Titlul promitea un motiv, slide 3 nu îl livra | **REZOLVAT** (prin decizia lui C, hook A) | Titlu „Banana Lowlighter: 9,5, nu 10.” nu promite motiv; slide 3 „9,5 la mine = «foarte bun, dar nu perfect».” = exact ce spune coperta. `.aviz.md` r.24–29 |
| F6 | Culorile flacoanelor mici în alt text | **REZOLVAT** | `.md` r.65, r.67: „unul cu lichid maro, celălalt cu lichid auriu” |
| R12 | Placeholder „[BLOC DE FIDELITATE…]” în prompturi | **REZOLVAT** | `.vizual.md` r.39, 54, 64, 68: blocul integral în fiecare prompt (slide 1, 3, 4 pereche 1, 4 pereche 2); fiecare pereche de la slide 4 e prompt complet |
| R13 | Lumina slide 4 „de la dreapta” | **REZOLVAT** | `.vizual.md` r.64, 68: „de la stânga” |
| R3 | Produs mare pe copertă (E1) | **NEREZOLVAT, BLOCAT** (decizie Andreea; C: „E1 parțial” dacă rămâne cu 5 produse, `.aviz.md` r.16–20, r.68) | `.vizual.md` r.37 |
| R4 | Întrebarea doar pe slide 4 | **TRANȘAT de C ca excepție E1** (strategia 4b > fișă 5), în pachetul de confirmare al Andreei (`.aviz.md` r.45, r.66) | confirmarea Andreei = încă lipsă |
| R5 | Fără „câte slide-uri” pe copertă; fără rezumat | **Număr slide-uri: excepție E1 tranșată de C; rezumat la 4 slide-uri: decide Andreea** (default „da, excepție”, `.aviz.md` r.46–47, r.66) | confirmarea Andreei = încă lipsă |
| R9 | Melodia repetă 03.10 | **Schimbat default la „sunet original”** (propunere C), dar rămâne `[DE APROBAT]` (vezi N2) | `.md` r.60 |
| F7/F8, L6/L7 | Slide 4 / BelleBox | neschimbate; vezi tabelul de fapte | — |

---
## 1. REGULI / format — RESPINS (1 punct nou)

**Ce trece, cu dovadă (doar partea modificată):**
- Titlu coperță = titlu TikTok = hook A, identic: `.md` r.9 și r.54; `.vizual.md` r.35 și prompt r.39 (text identic „Banana Lowlighter: 9,5, nu 10.”).
- Hook: o propoziție, un singur mesaj (nota), o singură acțiune (comentariu); tip Specific + contrast, ultima oară 29.09 (`.hook-ales.md` r.8, `.aviz.md` r.26).
- Caption IG: o frază (`.md` r.41); cuvinte-cheie în prima frază („Rodial Banana Lowlighter, concealer și iluminator ambele”); 0 emoji; 5 hashtag-uri (r.51); fără „ilustrație AI”, Threads, Story, comentariu fixat.
- TikTok: titlu = hook, caption 2 propoziții (r.56–57), 4 hashtag-uri (r.59), trimitere la slide-ul 3 coerentă cu IG; fără comentariu fixat.
- Alt text pentru toate cele 4 slide-uri; alt text 1 conține titlul A; alt text 2 conține „concealer și iluminator” (r.65, 67).
- Diacritice cu virgulă în toate textele de pe imagini (ș, ț, ă): verificat în r.8–31 și în prompturile E.
- Coerență text `.md` ↔ prompturi `.vizual.md`: slide 1 (titlu identic), slide 2 (rând 1 și rând 2 identice), slide 3 (identic), slide 4 perechile 1 și 2 (identice cu variantele D). Toate promptul-urile păstrează: „o singură imagine, nu un colaj”, 4:5, textură reală a pielii, bloc de fidelitate (slide 1/3/4), „Schimbă DOAR fundalul”/„păstrezi DOAR produsele”, același blat de stejar și același perete pe set, „niciun alt cod, număr sau text”, fără Canva, fără poză reală ca rezervă, fără `[POZA MEA]`.
- Fără „Îl folosesc, dar nu mereu” pe slide 3 (`.md` r.21, r.95).

**Probleme:**
| # | Citat | Regula / sursa | Corectura propusă |
|---|---|---|---|
| N1 | Coperta: „Banana Lowlighter: 9,5, nu 10.” — `.md` r.8 „6 cuvinte”; `.aviz.md` r.24 „(6 cuvinte)” | Strategia 06.10, E1 (r.44): „titlu de 6–7 cuvinte”; ierarhia 4b. Numărat (separat prin spații): Banana · Lowlighter: · 9,5, · nu · 10. = **5 cuvinte**. (Hook B avea 7: De ce Banana Lowlighter n-a primit 10.) | Decide C (hook-ul e al lui): (a) confirmă o convenție de numărare care dă 6 (ex. „9,5” = 2 cuvinte) și o notează; (b) acceptă 5 ca excepție E1, notată în `log.md`; (c) variantă de 6–7 cuvinte fără motiv promis. Eu nu propun fapte noi. Fără această decizie, cifra „6 cuvinte” din `.md` r.8, `.vizual.md`, `.aviz.md` e inexactă |
| N2 | `.md` r.60: „Melodie: sunet original (default…)” | Checklist F: „exista varianta TikTok (… melodie reală `[DE APROBAT]`)”; `.aviz.md` r.64 propune sunetul original ca default | Nu e încălcare de fond (C propune, D aplică), dar „sunet original” nu e o melodie reală: rămâne `[DE APROBAT]` pentru Andreea (activ, blochează Poarta 2). Notez doar că default-ul a schimbat regula „melodie reală” fără decizia ei |
| N4 | Slide 2: rând 1 ~52 caractere + rând 2 ~43 = ~95 caractere (numărat; D scrie ~51 pentru rândul 1, E scrie ~92 total) | `.vizual.md` §2: text „max 1/3 din imagine, 1–2 rânduri”; E însuși: „la limită” (r.43, r.84 pct. 5) | Nu e respingere (încadrarea o verifică `verificator-imagini` pe imaginea generată). Dacă nu încape, decide D, nu E; reformulare scurtă posibilă fără fapt nou: „Banana Lowlighter la mine: concealer și iluminator.” (păstrat) + rând 2 neschimbat, mărime mai mică |
| N5 | Titlu TikTok: `.md` r.54 „(30 caractere…)” | Numărat: „Banana Lowlighter: 9,5, nu 10.” = 31 caractere | Corectură de mărime în notă (D); nu există limită încălcată |

---
## 2. FAPTE / cifre — CORECT

Verificat în tot `.md` (r.9–72) față de `produse_incercate.md`: fără preț, fără „cu banii mei”, fără „preferat/zilnic/mereu”, fără cifre despre piele, fără promisiuni medicale, fără înainte/după, fără mod de aplicare sau durată de folosire. „Rodial” apare în caption/alt text, nu pe ambalaj (nu e promis ca text pe ambalaj în prompturi).

Modificările de acum:
- Slide 2 rând 1 „Banana Lowlighter la mine: concealer și iluminator.” = r.387 („E concealer și iluminator ambele.”) + „la mine” (ca ea). Corect.
- Slide 3 neschimbat, fără „Îl folosesc, dar nu mereu”: corect, fără afirmație neacoperită.
- Caption IG: „are 9,5, nu 10, la mine” = nota 9,5 (r.385) și 0,5 neacordate (r.386). Corect, nu inventează motiv.
- Titlu: „9,5, nu 10” = r.385–386. Corect.
- Coerență între slide-uri, caption, alt text, TikTok: nota 9,5/10 și numele „Banana Lowlighter” coincid peste tot; „ce înseamnă 9,5” trimite la slide 3, care o conține.

Observații minore (nu blochează):
| # | Citat | Sursa | Corectura |
|---|---|---|---|
| F9 | Alt text 1–2 (`.md` r.65–68): „tubul Rodial Banana Lowlighter”; `.vizual.md` r.83: „tubul Banana Lowlighter” | `.vizual.md` §0: „pe ambalaj nu apare «Rodial»”; brandul Rodial = r.41 (tabel) | Brandul în alt text e identificare corectă a produsului (nu o afirmație despre ambalaj). Să rămână unitar între cele două fișiere; pentru alt text luăm formularea lui D (cu Rodial), fără fapt nou |
| F7 | Slide 4 var. 2 / caption TikTok „MAC și Estée au 10” | r.390; nume exact MAC `[DE CONFIRMAT]` | Neschimbat; blocant doar dacă se alege varianta 2 cu numele produsului |

### Lista frazelor la persoana I / afirmațiilor personale, cu sursă (actualizată)
| Fraza din postare | Sursă | Status |
|---|---|---|
| „Banana Lowlighter: 9,5, nu 10.” (titlu) | tabel 23.09 + r.385 (nota rămâne valabilă) + r.386 (0,5 neacordate) | OK |
| „Banana Lowlighter la mine: concealer și iluminator.” (slide 2) | r.387 | OK |
| „Acoperire bună, se așază frumos sub ochi.” (slide 2) | r.386 | OK |
| „9,5 la mine = «foarte bun, dar nu perfect».” (slide 3) | r.386 + acord citate r.389; „=” în loc de „transmite” (parafrază minoră în afara ghilimelelor) | OK |
| „Uniformizează zona fără să pară încărcat.” (slide 3) | r.386 | OK |
| „Rodial Banana Lowlighter, concealer și iluminator ambele, are 9,5, nu 10, la mine…” (caption IG) | r.385, 386, 387 | OK |
| „din cutia BelleBox din septembrie” (TikTok) | r.385, r.389 | OK |
| „La mine, MAC și Estée au 10” (doar var. 2) | r.390; nume MAC `[DE CONFIRMAT]` | OK (condiționat) |
| Întrebarea finală (var. 1 sau 2) | var. 1 fără sursă personală; var. 2 are sursă parțială | `[DE APROBAT]` activ |
| (opțional, scos) „Îl folosesc, dar nu mereu.” | r.385 | Nu mai apare |

**Contradicții de sursă active (nerezolvate de mine):** `[CONTRADICTIE — DE APROBAT]` culoarea machiajului (calde vs. neutru-rece), `.vizual.md` §4; „preferat” (23.09) vs „preferat rămâne scos” (r.389): postarea respectă „scos”.

---
## 3. LOGICA / claritate — CLAR

Citit ca un străin, slide cu slide:
1. Coperta: „Banana Lowlighter: 9,5, nu 10.” Se înțelege în 2 secunde: produs + notă + „nu perfect”. Nu promite un motiv (L1 rezolvat).
2. Slide 2: se înțelege singur (produs, ce e, ce observă), nu mai depinde de copertă (L5 rezolvat). Săgeata = motiv de swipe.
3. Slide 3: livrează exact ce spune coperta: ce înseamnă 9,5 pentru ea. Nu pretinde un motiv/lipsă concretă. Lista „Ce nu am putut rezolva” a lui D (r.101) rămâne corectă ca limită.
4. Slide 4: întrebarea se răspunde ușor (un nume). Var. 2 reia firul 9,5/10 și spune că ea are deja două 10, deci mai clară decât var. 1 (propunerea lui C; decide Andreea).

| # | Citat | Problema | Corectura propusă |
|---|---|---|---|
| N3 | `.md` r.35: „pe slide 2 și 3 produsul nu e numit, ca textul să încapă în o treime” și „«9,5/10» pe slide 2” | Notă internă a lui D rămasă veche: slide 2 numește acum produsul și nu mai conține „9,5/10”. Firul real acum: nota „9,5/10” pe copertă și slide 3 (și 4 var. 2), „10” pe slide 4; „Banana Lowlighter” pe copertă, slide 2 (și 4 var. 2); slide 2 nu are nici „9,5”, nici „10” | D actualizează nota (nu postarea): „Banana Lowlighter” pe slide 1–2, nota pe 1, 3, 4. Nu afectează textul publicat |
| N6 | `.md` r.36, r.102 „Abatere de la fișă, de decis (R4/R5 … nerezolvate de mine)” | Veche: C a tranșat între timp excepțiile E1 (întrebare doar pe slide 4, fără număr de slide-uri); rezumatul la 4 slide-uri rămâne la Andreea | D actualizează nota în `.md` după decizia Andreei; până atunci rămân deschise pentru Poarta 2 |

---
## Ce rămâne deschis (blochează Poarta 2; neschimbat de mine)
1. **N1** — titlul A are 5 cuvinte vs. E1 6–7: decide C (nou).
2. Întrebarea finală: var. 1 sau var. 2 (slide 4 + caption TikTok) `[DE APROBAT]`.
3. Melodia TikTok: sunet original (default C) sau „Put Your Records On” – Corinne Bailey Rae `[DE APROBAT]` (N2).
4. Poza doar cu Banana (E1 complet) sau acord pentru coperta cu 5 produse („E1 parțial”, `.aviz.md` r.68); alt text 1–2 condiționate de imaginea finală.
5. `[CONTRADICTIE — DE APROBAT]` culoarea machiajului.
6. Confirmarea Andreei pentru pachetul de excepții E1 / 4 slide-uri (`.aviz.md` r.66); întrebarea opțională „lipsește ceva concret la cele 0,5?” (`.aviz.md` r.29).
7. (Dacă var. 2 și numele produsului) nume exact MAC `[DE CONFIRMAT]`.
8. `.hook-ales.md` încă arată hook B (r.5) la momentul citirii: C îl actualizează în paralel; **neverificat** că l-a aliniat la A. De re-verificat după actualizare.

## Pentru C — eticheta AI a platformei
Nu decid eu. Semn neschimbat: fața Andreei e generată AI pe slide 1, 3, 4; `preferinte.md` r.149 (01.10) notează eticheta automată pusă de Instagram pe un story. Textul/alt textul nu conțin „ilustrație AI” (corect). `.aviz.md` r.51–56: aviz Poarta 3 = NU până răspunde Andreea.

## Ce trebuie făcut
- C: N1 (și să actualizeze `.hook-ales.md`).
- D: N3, N5, N6 (note interne; postarea nu se schimbă); N4 doar dacă `verificator-imagini` raportează depășirea.
- Andreea: punctele 2–7.

Verifică după postare că descrierea a apărut pe fiecare platformă.
