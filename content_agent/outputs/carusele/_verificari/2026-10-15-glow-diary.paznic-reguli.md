# Paznic reguli — Glow Diary (carusel 15.10) — o singură trecere

**VERDICT: NERESPECTAT** (2 defecte reale, mici; niciun BLOCANT sigur). Verificare **incompletă** pe un punct: mesajul orchestratorului către Andreea nu mi-a fost dat, deci nu l-am putut verifica.

## Fișiere citite
Integral: `.claude/agents/paznic-reguli.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `content_agent/CLAUDE.md`, `verificare.md`, `orchestrator.md`, `outputs/carusele/2026-10-15-glow-diary.md`, rapoartele `…glow-diary.director.md`, `.evaluator-romana.md`, `.corector-logica.md`, `context/haine_folosite.md`.
Parțial / țintit: `context/tone_of_voice.md` (rânduri 28–90, tot „Caption IG” și „Hook-uri”), `context/brand.md` (rânduri 55–83, bio), `context/preferinte.md` (căutare „bio”), `context/plan_continut.md` (rândurile 1–23, 55, căutare), `knowledge/despre_mine.md` (secțiunea Glow Diary), `outputs/log.md` (căutare „Confesiv”).
**Nu am citit:** mesajul către Andreea (nedat), `reguli_imagini.md`, `limba_romana_beauty.md`, `instagram_brand_strategy_profile.md`, capturile `knowledge/poze/glowdiary/` (decupajele le-a măsurat corectorul), logul integral.

## Defecte (de reparat)

**D1 — „Link în bio” pe TikTok nu e confirmat; `brand.md` spune contrariul. (GRESELI 6: fără fapte inventate)**
- Citat din conținut: TikTok caption: „…dacă l-aș mai cumpăra. Link în bio.”; slide 5 (comun IG + TikTok): „Glow Diary — link în bio.”
- Ce arată sursele: intrarea din `preferinte.md` din 29.09 („Da, pune-l în plan cu link în bio”) și `brand.md` r. 81 („Link in bio (aprobat 2026-09-29): https://glowdiary.pythonanywhere.com/”) confirmă link-ul **doar în bio-ul Instagram** (r. 61–67). `brand.md` r. 71: „**TikTok (@andreea.sandu22) — bio (link-urile nu sunt inca disponibile pe TikTok)**”, cu bio-ul TikTok „IG: andreea.sandu22”. În `preferinte.md` nu există nicio intrare care să spună că TikTok are acum link. Deci confirmarea cerută („Instagram și TikTok, intrarea 29.09”) **nu se verifică pentru TikTok**.
- Corectură (fără întrebare de fapt): în caption-ul TikTok se scoate „Link în bio.” (bio-ul TikTok trimite deja la IG). Pentru slide 5, comun ambelor platforme, orchestratorul alege fără să o întrebe de fapt: ori îl păstrează ca text valabil pe IG și o informează în mesaj (afirmație, nu întrebare) că pe TikTok link-ul din bio nu e confirmat, ori îi spune că, dacă link-ul e deja pe TikTok, nu e nimic de schimbat. **Dacă nu se poate decide fără ea, asta e BLOCANT-CONFLICT posibil: `verificare.md` §5b („Imaginile sunt aceleași”) vs GRESELI 6 (fără fapte neconfirmate) vs GRESELI 5 (fără întrebări de fapt). Nu aleg eu; orchestratorul o anunță.**

**D2 — Tipul hook-ului „Poziție” nu e în tabelul din `tone_of_voice.md`. (`verificare.md` §2: hook „dintr-un tip din `tone_of_voice.md`”)**
- Citat: „(Poziție; din hero-ul site-ului)” și „(Poziție; din «De ce Glow Diary?»)” la variantele 3 și 5; directorul: „Eticheta nu e în tabel”.
- E o problemă reală numai ca etichetă, nu de conținut („Poziție, nu atac” e o regulă de ton, nu un tip). Hook-ul ales e bun.
- Corectură: se schimbă eticheta în fișier și în log în tipuri existente, fără să se atingă textul: hook-ul ales = **Confesiv** (recunoaște deschis ceva din experiența ei) sau **Detaliu concret** (jurnal, nu e plătită). „Confesiv” apare în log doar la un rând vechi (30.09), nu în ultimele 2 (Prea scump = „Înainte să faci X”, primer = educațional); deci nu se repetă.

## Reguli GRESELI-CARE-NU-SE-REPETA.md (1–17)
1. Logică: ✓ (hook → dovadă → metodă → exemplu → invitație; fiecare decurge din cel dinainte; numele „Glow Diary” e prezentat pe slide 2 prin siglă, înainte de slide 3; confirmat de corector).
2. Prietenă care povestește: ✓ (slide 2–4 = cuvintele ei; coperta și slide 5 simple).
3. Fără aplicare mecanică: ✓ (ex. captura 08 exclusă pentru preț, nu mecanic).
4. Recitit ca un cititor nou: ✓ în conținut; mesajul către Andreea nu l-am primit (vezi sus).
5. Fără întrebări de fapt: ✓ în fișier. Atenție: „Note pentru Andreea” conține „Dacă preferi imagini generate și acolo, spune-mi…” și „îl corectezi întâi pe site”; în mesajul final să nu apară ca întrebare (metoda a fost decisă în plan), ci cel mult ca informație.
6. Experiențe doar în vocea ei, fără fapte inventate: ✓ pentru texte (slide 2–4 nemodificate; hook, caption IG, TikTok reformulează „Nu iau bani…” / „le cumpăr cu banii mei”, fără experiență nouă) — **✗ doar la „Link în bio” pe TikTok (D1)**.
7. Fără prețuri pe imagini, fără limită de cuvinte: ✓ (decupajul slide 4 se oprește înainte de „Pe scurt”, marjă ~11 px — ținta lui: verifică vizual la decupare; caseta „Pe scurt” = prețul; captura 08 exclusă).
8. O singură trecere: ✓ (director, evaluator, corector cu reverificare; fiecare a dat toate defectele deodată).
9. Fără agenți pentru lucruri mici: ✓.
10. Fără „Urmează…”: ✓ (nicăieri pe imagini; nici în prompturi).
11. Flux simplu: ✓ (≥5 hook-uri: 6; director a ales și a dat aviz; evaluator; un corector; acum paznic). Rămâne „citit de orchestrator” — nu am dovadă în fișier, dar nu e verificabil de mine.
12. Paznic rulat înainte de a-i da Andreei: ✓ (acesta). Nu se trimite nimic cu ✗ nerezolvat.
13. Română naturală: ✓ (evaluator: reparațiile aplicate în fișier — caption IG „cu banii mei”, `#makeupromania`, caption TikTok, alt text 1/3/5; „Îl recumpăr”, „cum s-a simțit produsul” rămase pentru că sunt cuvintele/eticheta ei).
14. Etapă separată de fluență: ✓ (evaluator-romana a rulat înainte de corector).
15. Sens și context păstrate: ✓ (nicio clarificare cerută).
16. Dezvolți, nu copiezi: ✓ (nicio experiență, motiv sau preferință nouă; fraza „nimeni nu mă plătește” = „Nu iau bani ca să spun că-mi place”).
17. Fișa de surse: ✓ (TIP: EXPERIENȚĂ/culise; surse folosite cu rol; surse excluse: prețuri, „Dau note”, PR, cifre, părerile cititoarelor; notele ei = sursa principală; nu s-au combinat surse fără rol).

## `verificare.md` / `CLAUDE.md`, punctele din cerere (EXPERIENȚĂ/culise)
- Fișa de surse completă: ✓.
- Fără prețuri pe imagini: ✓ (de verificat vizual la decupajul slide 4, marjă mică).
- O singură acțiune: ✓ (intră pe Glow Diary; caption IG fără întrebare/trimitere; TikTok fără alte cereri).
- Caption IG o frază, max 5 hashtag-uri, max 2–3 emoji: ✓ („Glow Diary e jurnalul meu de beauty, în care scriu sincer ce cred despre produsele pe care le cumpăr cu banii mei 🤍”; 5 hashtag-uri; 1 emoji). Fraza de trimitere opțională, lipsă: ✓.
- TikTok: ✓ titlu hook (~60 caractere), caption 2 propoziții, 4 hashtag-uri, sunet original, fără comentariu fixat; ✗ doar „Link în bio.” (D1). Caption-ul nu conține întrebarea de la slide 5 („cu întrebarea în ele” din plan): observație, nu defect (ar fi a treia propoziție).
- Hook din tabel: ✗ D2 (eticheta „Poziție”). Problemă reală doar ca etichetă; se repară fără să se schimbe hook-ul.
- Niciun fapt inventat: ✓ cu excepția D1. „Link în bio” pe **Instagram** e confirmat (preferinte 29.09 + `brand.md` r. 81).
- Alt text pe fiecare slide: ✓. Diacritice: ✓ (prompturile cer ș/ț cu virgulă).
- Haină nouă (albastru-petrol, decolteu rotund): ✓ nu apare în `haine_folosite.md` (cele apropiate: albastru-marin 24.09, denim albastru mediu 06.10, albastru-cer 01.10, gri-albăstrui 07.10 — nuanță diferită). De trecut în registru după aprobare, cu data 15.10, postarea „Glow Diary”.
- Prompturi 1 și 5: ✓ o singură imagine, 4:5, realism, textură reală a pielii, „nu schimba trăsăturile”, referința încărcată (`andreea-referinta-fata.jpg`), „niciun alt cuvânt/cifră/logo”, fără produs în cadru. Slide 2–4 = capturi decupate cu coordonate corectate de corector (160–1510; 330–1680; 493–1843).
- Conflict posibil, dar rezolvat de decizia ei: `verificare.md` §3 („fiecare slide are imagine reală, nu fundal plat”; „compoziții diferite, nu același tip de două ori la rând”) vs slide 2–4 trei capturi de site la rând. Planul aprobat de ea pe 13.10 cere explicit „capturi reale ale site-ului” pentru Jo 15; decizia ei explicită are prioritate, deci nu escaladez; orchestratorul poate pomeni într-o jumătate de frază.
- Fișiere: ✓ un singur fișier de conținut actual (`2026-10-15-glow-diary.md`); `2026-10-01-glow.md` și `…prompt-A.txt` sunt altă postare (01.10), nu o versiune contradictorie.

## Sensul fiecărei fraze (cititor care n-o cunoaște)
Slide 1: se înțelege singur. Slide 2: „Nu iau bani… fără produse primite gratuit pentru recenzie” continuă hook-ul. Slide 3: continuă („de ce Glow Diary?” → metoda). Slide 4: arată concret „dacă l-aș mai cumpăra” → „Îl recumpăr”. Slide 5: „ce am încercat… și ce părere am despre fiecare” leagă de hook. Nimic folosit înainte să fie prezentat. Nicio afirmație fără legătură cu produsul.

## Ce trebuie făcut înainte să i se dea Andreei
1. D2: relabel hook (Confesiv sau Detaliu concret) în fișier și în log, fără să se schimbe textul.
2. D1: scos „Link în bio.” din caption-ul TikTok; pentru slide 5 spus lui Andreea ca informație (nu întrebare) că link-ul din bio e confirmat pe Instagram, iar pe TikTok `brand.md` spune „link-urile nu sunt încă disponibile”. Dacă orchestratorul nu poate decide, scrie „CONFLICT DE REGULI” la începutul mesajului.
3. Mesajul către ea: scurt, fără istoricul verdictelor, fără „gata” înainte de reverificarea mea, cu memento-ul „verifică dacă descrierea a apărut pe fiecare platformă”, fără întrebări de fapt. Mi-l trimiți și îl verific (o singură reverificare a acestor 2 puncte).
