# Audit (auditor-copywriting, Partea B adaptată la plan/raport strategic) — strategie creștere + ciornă calendar 30 zile

Fișiere verificate: `outputs/rapoarte/2026-11-14-strategie-crestere-instagram.md` (RAPORT) și `outputs/planuri/2026-11-16_12-15-ciorna-calendar-30-zile.md` (CAL).
Tip: documente de planificare, nu postări. Partea A «orbă pe ecrane» NU s-a rulat (decizia orchestratorului); limba și logica s-au verificat pe textul fișierelor.

**Citit integral:** GRESELI-CARE-NU-SE-REPETA.md, REGULI-COMUNE.md, CLAUDE.md (primit în context), cele două fișiere de verificat, ambele brief-uri ale ei, `limba_romana_beauty.md` («Cuvinte de evitat», «Cuvinte ale Andreei»), `produse_incercate.md` (prin grep pe fiecare citat/produs/preț), `raport-saptamanal 13.11` (rândurile 14–74, tabelul TikTok).
**Citit parțial / prin grep:** `outputs/log.md` (grep pe cifre; rândurile lungi au fost verificate prin grep țintit, nu citite integral), `audience.md` (grep), `despre_mine.md`/`profilul_meu.md` (grep), `knowledge/poze/` (listă de fișiere).
**NU citit:** `tone_of_voice.md`, `brand.md`, `profilul strategic`, `verificare.md` (nu s-au cerut pentru această sarcină; regulile «Cuvinte de evitat» au fost luate din `limba_romana_beauty.md`), `plan_continut.md`, `STARE.md` (doar grep), ultimele 7 rânduri din log pe coloana «Sfaturi/idei spuse» (sondaj insuficient).

## VERDICT: DE REPARAT

## A. ERORI OBIECTIVE (de reparat)

**E1. Cifră greșită: «10 postări = ≈4.700 viz.».** RAPORT §2.1 («10 postări cu cifre = 4 urmăritori noi la ≈4.700 viz.») și §2.3 («1 comentariu real la ≈4.700 viz.») și §5 («4 la ≈4.700»). Tabelul din raportul 13.11 (cele 10 postări) însumează 285+570+320+646+882+244+380+615+257+257 = **4.456**; cifra 4.212 din raportul 13.11 e suma a 9 (fără postarea-întrebare de 244). RAPORT folosește 4.212 în rezumat și 4.700 în §2/§5: inconsistent intern. Corecție: 4.456 (10 postări) sau 4.212 (9), peste tot la fel. Raportul de 0,9 urmăritori la 1.000 rămâne valabil (4/4.456 = 0,9).

**E2. Mediana sec./viz. la carusele greșită.** RAPORT §5, rândul «Sec./viz. carusel (mediană)»: «mediană 7,3 (4,2–12,2)». Din tabelul 13.11, cele 6 carusele au 11,8; 7,3; 4,7; 10,2; 4,2; 12,2 → mediana este **8,75**, nu 7,3 (7,3 e doar finisajele). Consecință: pragul «≥8» e deja depășit de baza reală, deci nu mai e țintă de creștere. Același tip de eroare: §7 «carusele: 320–882 (mediană ≈ 570)»; mediana celor 6 carusele este 592,5 (≈ 590). Și «4 carusele ≈ 2.300 viz. vs 3 poze ≈ 800»: cele 3 poze = 758 ✓, dar nicio combinație de 4 carusele din tabel nu dă 2.300 (cele mai apropiate: 320+646+882+380 = 2.228; 380+615+646+882 = 2.523) → de refăcut cu seturi numite.

**E3. Cifre TikTok depășite.** RAPORT §2.5: «fond 2.612», «Note mici 1.362». În log, captura profilului TikTok din 12.11 dă **«Fondul tău dispare 2.783, O notă mică 1.368»**. Cifrele 2.612/1.362 sunt dintr-o intrare mai veche (log, același loc cu «organic 1.545»). Trebuie folosite cele din 12.11 (sau scris explicit de ce se păstrează cele vechi). Afectează și §2.5 «a doua după fond 2.612».

**E4. «100% urmăritori la 6 din ultimele 6 postări».** RAPORT §2.1. Raportul 13.11 spune 97,6–100% (ex. Avant 97,6–97,8%). Corecție: «97,6–100% urmăritori».

**E5. «Singurul preț plătit declarat: YSL cushion 350 lei».** CAL, Lu 14. Contrazice RAPORT conflict **n** (care citează «Kylie 163 lei, YSL 350 lei» ca prețuri date de ea; Kylie 163 lei confirmat de ea 14.11, `produse_incercate.md` r. 437). Corecție: «prețuri declarate de ea: YSL 350 lei, Kylie highlighter 163 lei» sau fără «singurul».

**E6. Hook-urile NU sunt doar direcții: conțin cuvinte/păreri ale ei, deși Fișa de surse le exclude.** Ambele Fișe de surse spun că notele ei sunt excluse din hook-uri («direcțiile de hook nu conțin păreri ale ei»), dar:
- CAL Ma 01, (A): «de la «nu-mi place culoarea» la 100/10» = verdictul și cuvintele ei despre ABH.
- CAL Ma 24, (A): «blush frumos în sticlă, dar nu pe tine?» = nota ei despre Rodial transformată în copertă; (B) «nota și motivul ei».
- CAL Ma 15 (A) «5/10, de ce»; Ma 24/Ma 01 (B) «verdict direct».
Mai mult, mai multe «direcții» sunt formulate ca titluri aproape finale, între ghilimele: Lu 23 «ai ales după preț sau după potrivire?», Vi 27 «e reducere, dar chiar o recumperi?» și «înainte să dai click pe coș…», Jo 03 «un produs, șapte rânduri, un verdict», Ma 01 «ai avut un produs care nu ți-a plăcut din prima?». Cerința 3: hook-uri = doar direcții, fără texte finale. Corecție: direcții descriptive (ex. «surpriză: prima impresie contrazisă de rezultat» fără citat din ea; «întrebare despre potrivire vs preț»), iar formularea o fac `agent-carusel`/`agent-postare`. (Subiectele cu verdictul ei, în coloana «Subiect», sunt în regulă: sunt la EXPERIENȚĂ și există în note.)

**E7. Săptămâna 2: două zile fără postare, necontrolate.** CAL tabelul săpt. 2: **Jo 26 lipsește complet** (nici item, nici «LIBER»), iar Du 29 e «singura zi liberă». Rezultat: 2 zile fără postare, contra limitei ei «max 1 zi liberă/săpt.» (CAL «Reguli verificate» semnalează ✗ doar pentru săpt. 3, nu și pentru săpt. 2). În plus, nota «Video … pentru Ma 24, Jo 26.11» trimite la o zi care nu are item. Corecție: item sau «LIBER» pe Jo 26, plus mențiune în «Reguli verificate»; RAPORT §9 spune «Joi = Glow Diary», deci Jo 26 e candidata naturală.

**E8. Varianta MIN contrazice RAPORT §7 și nu e de 3 postări în săpt. 4.** CAL: săpt. 4 are **un singur** rând MIN (Lu 07), nu 3. Săpt. 3 are MIN pe Lu 30, Jo 03, Sa 05 (fără niciun Court), iar nota «MIN (în loc de Lu 30 sau Ma 01)» la Jo 03 e ambiguă (Lu 30 e deja MIN). RAPORT §7 spune că minima = «1 carusel educațional + 1 carusel Court + 1 poză personală» și că «rămân Court și un X vs Y»; în săpt. 3 și 4 niciun Court nu e MIN. Corecție: marcat MIN exact 3 rânduri/săpt., cu un Court.

**E9. Ziua fixă pe rubrică încălcată în calendar, deși CAL Rezumat o afirmă.** CAL Rezumat: «Lu Investigation, Ma Court, Jo Glow Diary, Vi Shopping Intelligence, Sa Real Beauty Life, Mi Studio». În calendar: Vi 11 = R2 Investigation (nu R4); Lu 14 = R4 (nu R2). Vi 04 nu are item. (Deviații permise dacă sunt declarate; acum sunt nedeclarate, iar RAPORT §9 le prezintă ca zile fixe.)

**E10. Număr de imagini/săpt. contradictoriu.** RAPORT §7 și CAL Rezumat: completă ≈19–21 imagini/săpt.; CAL «Efort imagini»: ≈22 / ≈22 / ≈21–22. MIN: RAPORT ≈11–12, CAL «≈11–13». De aliniat.

**E11. Logică: «numărul de postări nu a mișcat urmăritorii; formatul da».** CAL Rezumat, bullet 3. Conform RAPORT §2.1–2.2 și raportului 13.11, formatul (caruselul de alegere) a mișcat vizualizările și salvările (bronzer 12 salvări), **nu urmăritorii** (bronzer 0 urmăritori; educaționalul 0–1). Fraza afirmă ceva ce propriul raport infirmă. La fel, RAPORT Rezumat pct. 2 «nici vizualizările medii, nici urmăritorii, formatul da» e ambiguu (formatul a mișcat ce?). Rescriere: «numărul de postări nu a mișcat nici vizualizările medii, nici urmăritorii; formatul a mișcat vizualizările și salvările».

**E12. Estimare de timp neetichetată.** CAL Jo 10: «o fișă … pe care o completează ea în 20 min». RAPORT spune că «timpul pe imagine: [LIPSĂ]» și etichetează restul estimărilor ([C estimare]); aici cifra nu are nicio etichetă și nu vine din nicio sursă. Se scoate sau se marchează [H].

**E13. Diacritice.** RAPORT §4, pct. 3: «Sagetătorul» → «Săgetătorul».

**E14. Conflicte: numărătoare/etichetare.** RAPORT §8 are litere a–u fără **q** și cu e1/e2 separate (21 de rânduri); Rezumat spune «21 de conflicte/note de reguli (a–u)». Numărul 21 e corect ca rânduri, dar «a–u» sugerează 21 litere (a–u fără q = 20 + e2 = 21 — corect doar prin coincidență). Redenumit q→(sărit) sau «a–u, fără q». Nu schimbă fondul (preferință în §B dacă o consideri cosmetică).

## B. PREFERINȚE EDITORIALE (sugestii opționale, nu blochează)

1. **Metaforă / calc:** RAPORT §2.6 «fiecare postare e un bilet separat» → «fiecare postare are o șansă separată». «Un punct, nu tipar», «puncte de date» (calc din «data point») → «un singur caz, nu o regularitate».
2. **«Grila din curs»** (RAPORT §2.1 titlu și raportul 13.11) — jargon neexplicat; Andreea îl cunoaște, dar «grila din curs» nu spune ce e.
3. **«Pasul următor: aprobi în ordinea a → l → n/r → b»** — Andreea trebuie să decodeze litere. Orchestratorul ar trebui să o pună în cuvinte (ex. «publicul», «Beauty Court și X vs Y», «prețuri», «Reels»). Mai ales că a spus «nu am timp»: 21 de conflicte e o încărcare mare; sugestie: orchestratorul prezintă doar cele 5 care blochează calendarul (a, l, n/r, b, e2) și varianta completă/minimă; restul rămân la dispoziție.
4. **Română:** «dens vizual» (CAL Sa 28), «ancoră de comparație» (CAL Vi 11), «se pierde omul» (RAPORT §2.1 titlu) sunt formulări de tip jargon/figurat; variante: «cu multă imagine», «punct de comparație», «unde se pierde cititoarea».
5. **Lungimea:** RAPORT începe cu Fișa de surse și un «Rezumat (max 15 rânduri)» de 4 puncte dense (GRESELI 21: scurt întâi). Pentru Andreea ajunge ce sugerează orchestratorul în ≤10 rânduri, fără litere de conflict.
6. **Nume în engleză** (Beauty Shopping Intelligence etc.): deja notat de director la conflictul s; nu se re-raportează ca eroare.
7. **«Verificare incompletă»** din ambele fișiere: cu acest audit devine «auditat; vezi erorile». Nu mai e nevoie să rămână în textul final.

## C. Reguli verificate — GRESELI-CARE-NU-SE-REPETA.md (1–24)

1. Logică — ✗ (E11; plus fraza «Chiar și minima…» e ok). Clasificare: FORMULARE.
2. Ton de prietenă — nu se aplică (document intern); ok.
3. Regulă mecanică — ✓.
4. Recitit — ✓ (am recitit ambele fișiere; erorile de mai sus rezultă din recitire).
5. Întrebări de fapt către Andreea — ✓ cu observații: «Pasul următor» (aprobarea planului) e excepție permisă; cererea de 8 capturi (RAPORT §1 «Date lipsă») și de poze/2 fraze (CAL) vin după căutare în log/rapoarte (căutarea în `outputs/arhiva/rapoarte/` nu e menționată; REGULĂ 18). Orchestratorul nu trebuie să le transmită ca întrebări de fapt; la conflictul l, «Tu = ea sau cititoarea?» e o întrebare de sens (permisă, regula 15), dar să fie pusă o singură dată.
6. Experiențe/păreri doar la EXPERIENȚĂ/MIXT, în limitele 16 — ✓ pe subiecte (nicio experiență nouă nespusă: Ma 08 TEST, Sa 05 astrologie, Sa 12 sunt marcate [DE APROBAT]/[LIPSĂ]); ✗ la hook-uri (E6).
7. Fără prețuri pe imagini — ✓ (nicio cifră de lei într-un hook; n/r/o tratate).
8. O singură trecere — ✓ (nu se aplică).
9. Nu pornești agenți degeaba — ✓ (RAPORT/CAL declară că nu au pornit alții).
10. Fără «Urmează…»/«în slide-ul următor» — ✓ (grep: 0 apariții).
11. Flux simplu — nu se aplică (plan); ambele fișiere declară că `auditor-copywriting` nu a rulat — acum rulat.
12. Auditorul înainte de Andreea — ✓ (acesta). Mesajul orchestratorului către Andreea: NU l-am primit → NEVERIFICAT (nu pot confirma regula 12/10 din Partea B pe mesaj).
13. Română naturală — ✗ minor (B.1, B.4; E13). FORMULARE.
14. Fluența și logica la auditor — vezi 1 și 13.
15. Sens/terminologie — ✓ (produsele numite cum le-a numit ea: «Highlighter Salted Caramel», «Blush Drops Apricot Sorbet», «Brow Powder Duo Ash Brown», «Lipstick Not Sorry», «Pink Dew Gel Cleanser», «Reddition Body Cleanser»).
16. Dezvoltă, nu copia / limitele — ✓ (nicio experiență, preț de produs sau cifră de produs inventată); ✗ E12 (20 min neetichetat).
17. Fișa de surse — ✓ ca structură (TIP: plan; folosite/excluse); ✗ în aplicare la hook-uri (E6: surse excluse apar în hook-uri). REGULĂ ÎNCĂLCATĂ.
18. Cauți înainte să ceri — ✓ (log, STARE, rapoarte, plan, `produse_incercate.md`); observație: `outputs/arhiva/rapoarte/` nu apare în Fișă.
19. Citești ce spune — ✓.
20. Nu repeți întrebări — ✓ (aceeași propunere «aprobi a→l→n/r→b» apare în ambele fișiere, dar e una singură pentru ea).
21. Scurt întâi — ✗ preferință (B.5), nu eroare.
22. Caption/descriere vs imagini — nu se aplică.
23. Imagini mărite — nu se aplică.
24. NEVERIFICAT declarat — parțial ✓ (RAPORT declară: zile libere 30.11–01.12, origine 659 viz./1.129 viz., India 13,9%, timp/imagine). Rămân **NEVERIFICAT nedeclarate** (vezi D): spectatori care revin 32–43% (medie ≈37%); «reach-ul TikTok se consumă în prima zi» (log 13.11 sprijină: «tot ce contează în primele ore, apoi plat», deci ✓ pentru Avant; extinderea «fiecare postare» e [H]); față 320–882 vs produse 380–615 (raport 13.11 nu l-am regăsit complet); ultimele 7 postări din log pe idei.

## D. Verificarea citatelor atribuite ei (grep în `knowledge/produse_incercate.md`) și a fișierelor de poze

| Citat în fișiere | Sursa | Rezultat |
|---|---|---|
| Kylie Highlighter Salted Caramel 2/10; «nu l-aș recumpăra»; 163 lei | r. 52, 436–437 | ✓ |
| Rodial Blush Drops Apricot Sorbet 3/10, «nu rezonează cu tenul meu» | r. 45 («nu rezoneaza cu tenul meu») | ✓ |
| ABH Brow Powder Duo Ash Brown 100/10, «inițial nu mi-a plăcut deloc culoarea… m-am îndrăgostit» | r. 46 | ✓ (fără diacritice în sursă; sensul identic; elipsa «…» ok) |
| Kylie Lipstick Not Sorry 5/10 | r. 51 | ✓ |
| ABH liner 1/10 (RAPORT §2.5) | r. 42 | ✓ |
| YSL cushion 350 lei, 9/10 | r. 64, 225 | ✓ |
| Pink Dew 90 lei, «recumpăr: Da» | r. 26 (Sephora, 90 lei; Da) | ✓ (CAL spune «preț … e pe site-ul ei»: sursa din note e «Sephora, 90 lei»; existența pe site-ul Glow Diary NEVERIFICAT, nu am deschis site-ul) |
| Terre de Mars Reddition: miros, textură, «recumpăr: nu neapărat» | r. 25 («Nu neaparat») | ✓ |
| Banana: nota, textură, aplicare, finish (RAPORT conflict m) | r. 41 | ✓ |
| Dior Rosy Glow Stick din haul 08.11, verdict nespus | r. 433, log r. 119 | ✓ |
| Săgetător (zodia ei) | `despre_mine.md` r. 12 | ✓ |
| «Pijamalele mele» + 3 poze pijama | `despre_mine.md` r. 22; 4 poze în `poze/personal/` | ✓ |
| Singurul verdict real la «nu l-aș recumpăra» e Kylie highlighter (RAPORT conflict p) | Terre de Mars are «nu neapărat» (aproape) | ✓ cu nuanță (nu e «nu recumpăr» ferm) |

**Fișiere de poză citate:** `rodial-blush-drops-apricot-sorbet.jpg` ✓, `abh-brow-powder-duo-ash-brown-si-brow-wiz.jpg` ✓, `kylie-lipstick-not-sorry.jpg` ✓, `personal/pijama-roz-tricou-matcha.jpg` ✓ (+3 pijama), `poze/buze/…01–04` ✓, `personal/astro/` ✓ (10 fișiere), haul 08.11 ✓, Dior blush pagina produs ✓, Rare Beauty blush ✓, Merit ✓, YSL cushion ✓, MUP fond ✓. Declarate [LIPSĂ] și într-adevăr absente: Glow Recipe toner, Tatcha, Pink Dew, Terre de Mars Reddition (există doar Terre de Mars shampoo 044, alt produs), Rare Beauty fond, Huda Easy Blur ✓.

Nicio păreră, produs, citat sau preț inventat de agent; citatele ei nu sunt modificate.

## E. Cifre din RAPORT §1 (sondaj, 20 verificate)

| Cifră | Rezultat |
|---|---|
| 4.123 = 2.994 + 1.129; 27,4% non-urmăritori | ✓ calcul |
| 2.400+818+246 = 3.464; 659 lipsă = 16% | ✓ |
| 547 → 776 = +41,9% | ✓ (547: log r. 47) |
| 3.773 + 1.476 = 5.249 → 4.123 = −21,5%; 5.781 → −28,7% | ✓ (log r. 47) |
| 10,6 → 5,3 viz./spectator | ✓ |
| −20,6% urmăritori; −23,5% non-urmăritori; 28,1% → 27,4% | ✓ |
| 846 → 840 = −6; 6 noi − 12 = −6 | ✓ (846: log r. 55; 840: brief; 842 la 12.11 din log r. 156) |
| Reclamă: 9,87 RON, 478 viz., 444 atinși, 3 urmăriri, 3,29 RON/urm.; 651 organici (−56%) | ✓ (log r. 57). Notă: log r. 55 spune «2 atribuite reclamei» (captură intermediară), r. 57 final spune 3 → folosirea lui 3 e corectă |
| Reel Alix: 120 viz. IG, 100% non-urmăritori, Iran 42,9% | ✓ (log r. 69); Alix TikTok 285 ✓ |
| YSL 546 (13.10) / portret 503 / 571 și 524 (brief) | ✓ |
| 2.612 / 1.545 organic; 1.362 | ✓ în log, dar depășite de 2.783 / 1.368 din 12.11 (E3) |
| 882 viz., 12 salvări bronzer | ✓ (raport 13.11) |
| 922 urmăritori TikTok, +7 net, 70 vizite, 10,1K viz., 0,7% | ✓ (log r. 158–162) |
| 99 interacțiuni/30 zile (plafon) | ✓ (log r. 47) |
| 83% bărbați la urmăritori TikTok | ✓ |
| România 77,3% / Moldova 13,4% (29.09) | ✓ (`audience.md`) |
| 84,7% / 67,1% / 73,5% (29.09) | ✓ (`audience.md`) |
| ≈4.700 viz. (10 postări) | ✗ → 4.456 (E1) |
| mediană sec./viz. 7,3 | ✗ → 8,75 (E2) |
| 6/6 postări 100% urmăritori | ✗ → 97,6–100% (E4) |
| India ≈117 conturi (13,9% × 840) | ✓ calcul; originea NEVERIFICAT (declarat) |
| Spectatori care revin 32–43%, medie ≈37% | NEVERIFICAT (nu l-am regăsit în sursele deschise) |
| 12 piese publicate 27.10–14.11: 6 educ. / 3 opinia ei | ✓ plauzibil din tabelul 13.11 + haul/rutină; rutina de dimineață și haul nu sunt în tabel → NEVERIFICAT |

## F. Calendar: coerență internă

- **Zilele săptămânii** pentru toate datele 16.11–15.12.2026 (16.11 = luni): Lu 16, Ma 17, Mi 18, Jo 19, Vi 20, Sa 21, Du 22; Lu 23, Ma 24, Mi 25, (Jo 26), Vi 27, Sa 28, Du 29; Lu 30, Ma 01.12, Mi 02, Jo 03, (Vi 04), Sa 05, Du 06; Lu 07, Ma 08, Mi 09, Jo 10, Vi 11, Sa 12, Du 13; Lu 14, Ma 15 — **toate corecte** ✓. Black Friday = vineri 27.11 ✓ (vineri după a patra joi). 30.11 luni, 01.12 marți, 06.12 duminică ✓. 30 de zile = 16.11–15.12 ✓. Testul Dior 02–08.12 = 7 zile ✓.
- **Literele de conflict citate în CAL** (a, b/c, l, m, n, o, p, r, f): corespund rândurilor din RAPORT §8 ✓ (o = presupune ceva despre cititoare, folosit la Vi 27 ✓; m = Glow Diary la Jo 03 ✓; r/n la Vi 27 ✓).
- **Mix (15 piese 23.11–15.12):** Court 4, Investigation 4, Glow Diary 2, Shopping 2, Real Beauty Life 3 = 15 ✓; personale 3/15 = 20% ✓; personale doar Sa ✓, niciodată două la rând ✓. (Notă: CAL Rezumat spune Investigation «4–5» — 4 în tabel + rezerva.)
- **Limitele ei de ritm:** ora 14–16 ✓ (declarată); max 1 zi liberă — ✗ săpt. 2 și 3 (E7, plus semnalarea deja existentă la săpt. 3); 4 postări în săpt. 2 și 3 vs «5/săpt. completă» (de declarat); personale doar Sa/Du ✓.
- **Nerepetare:** Lu 23 fond / Lu 16 fond-BB la 7 zile și Lu 07 fond: riscuri declarate în CAL ✓; nu e un șir de 3 zile ✓. Verificarea pe coloana «Sfaturi/idei spuse» din ultimele 7 rânduri de log: **nefăcută complet → NEVERIFICAT**.

## G. «Cuvinte de evitat» — grep pe tot fișierul (ambele fișiere)

- «hidratantă» singur: 0 apariții ✓. - «fără SPF»: 0 apariții ✓. - titluri-notiță / adjective substantivate în titluri: 0 apariții ✓ (subiectele sunt fraze sau sintagme complete; rubricile sunt titluri alese de ea) . - «cine câștigă» în hook: apare doar ca exemplu respins (CAL «Rezerve», conflict l) ✓. - «Urmează…»/«slide-ul următor»: 0 ✓. - `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]`: 1 apariție, CAL Sa 28 (propunere în plan, nu text publicat) ✓ permis la plan. - Hook-uri nealese: nu există variante nealese (2 direcții/item) — toate verificate în E6. - «makeup artiști»: nu apare.

## H. Limite de format
Nu se aplică (nu sunt caption-uri/postări): hashtag-uri, emoji, propoziții caption = 0 relevant.

## I. NEVERIFICAT (rămase în verdict)
1. Mesajul orchestratorului către Andreea (nu l-am primit).
2. Spectatori care revin 32–43% / medie ≈37%.
3. Rutina de dimineață + haul în numărătoarea celor 12 piese (nu sunt în tabelul 13.11).
4. Coloana «Sfaturi/idei spuse» din ultimele 7 rânduri de log (nerepetare pe idei).
5. Prețul Pink Dew 90 lei «pe site-ul ei» (nota spune Sephora; site-ul Glow Diary nu l-am deschis).
6. Zilele libere legale 30.11–01.12 (declarat deja de director; cunoștință generală, corect după știința mea, dar fără sursă din repo).
7. Cifra «4 carusele ≈ 2.300 viz.» (E2: nu se reconstituie).
8. Faptul că cifrele din brief (Insights 15.10–13.11) sunt corecte: sunt date ale ei, neverificabile în repo.

## ESENȚIAL (de modificat de director)
E1, E2, E3, E4, E5, E6, E7, E8, E9, E10, E11, E12, E13 (RAPORT și CAL, locurile exacte de mai sus). E14 la alegere.

## OPȚIONAL
Secțiunea B (1–7).
