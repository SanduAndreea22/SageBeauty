# Audit de reguli, pasul 1 din protocol: «un pas final» la carusele

Data: 2026-12-07. Autor: `auditor-reguli`. Cererea: `content_agent/delegari/cereri/2026-12-07-auditor-reguli-pas-final.md` (citită integral, nemodificată). Cuvintele ei: «as zice sa spunem un pas final».
**Nu am modificat nicio regulă, fișă, plan sau fișier din `.claude/` și `outputs/`. Am scris doar acest raport.**

**VERDICT: CONFLICTE, fără BLOCANT acum.** Regula nouă intră în regulile existente cu 5 tensiuni, care cer decizia ei (secțiunea 3). Unul dintre cazuri (Studio) devine BLOCANT doar dacă ea vrea pasul și acolo. **Verificare incompletă** (secțiunea 6): nu dau CURAT.

## 0. Pe scurt
1. Am găsit **22 de locuri** care spun sau implică «pasul/întrebarea nu e obligatorie» sau «apare doar dacă brief-ul îl pune» (secțiunea 1). 12 sunt la carusele sau trebuie atinse la carusele; restul sunt pentru varianta «și la postare/reel/stories».
2. Textul exact, vechi → nou, e în secțiunea 2 (S1–S22), cu regula: un singur pas final la carusel; locul (ultimul slide SAU prima linie din caption) rămâne al directorului; un pas = o singură acțiune.
3. Păstrate fără schimbare: «nu există un loc obligatoriu pentru întrebare» la celelalte formate, fără comentariu fixat pe TikTok, caption TikTok 1–2 propoziții, «numărul de întrebări nelimitat» (14.11; vezi tensiunea T2).
4. Plan 7–13.12: planul aprobat (06.12, «lasam asa planul») are la Jo 10 **o poză cu întrebare (rubrica 05), nu un carusel**; carusele sunt Mi 9 și Vi 11. Secțiunea 4.

## 1. Locurile care spun «nu e obligatoriu» / «doar dacă brief-ul îl pune» (confirmate direct în sursă)

**A. La carusele (se ating în orice variantă):**
| # | Fișier:rând | Text curent (fragmentul relevant) |
|---|---|---|
| L1 | `context/tone_of_voice.md`:39 | «**nu există un loc obligatoriu pentru întrebare.** Unde stă (copertă / prima linie de caption / ultimul slide / nicăieri) alege **directorul … la brief** … Fraza de trimitere rămâne OPȚIONALĂ peste tot … ultimul slide încheie firesc (concluzie, verdict sau întrebare, după brief).» (loc unic) |
| L2 | `context/tone_of_voice.md`:35 | «unde stă întrebarea, dacă există, alege directorul la brief; fraza din caption poate fi chiar întrebarea, dacă brief-ul o pune în caption» |
| L3 | `context/tone_of_voice.md`:38 | «Caption TikTok: 1-2 propozitii; intrebarea, daca brief-ul o pune in caption, INTRA in ele» |
| L4 | `context/tone_of_voice.md`:41 | «întrebarea poate apărea unde pune brief-ul, fără limită de număr (Andreea, 14.11.2026)» |
| L5 | `verificare.md`:47 (§2 «Rolul postării») | «un pas de urmat apare doar dacă brief-ul îl pune („Ce produce”), iar atunci e o singură acțiune» |
| L6 | `verificare.md`:65–66 (§3 «Firul») | «intrebarea (daca brief-ul o pune) numeste exact la ce raspunzi … ultimul slide incheie firesc (concluzie, verdict sau intrebare, dupa brief)» |
| L7 | `verificare.md`:67 (§3 «Retentie») | «Intrebarea: locul il alege brief-ul (14.11.2026); auditorul verifica doar ca respecta brief-ul» |
| L8 | `verificare.md`:71 (§3 «Re-hook») | «ultimul slide încheie firesc (… acțiunea, dacă brief-ul o pune)» |
| L9 | `verificare.md`:189 (§5b-IG) | «Fraza de trimitere: optionala» |
| L10 | `prompts/instagram_carousel_prompt.md`:17 | penultimul slide (rezumat): «fără altă cerere peste întrebare; salvarea apare doar dacă e acțiunea principală din brief» |
| L11 | `prompts/instagram_carousel_prompt.md`:18 | «Ultimul slide — încheiere, cum cere brief-ul (concluzie, verdict sau întrebare; locul întrebării, dacă există, îl alege directorul)» |
| L12 | `prompts/instagram_carousel_prompt.md`:23, 59, 66, 71 | «întrebarea (dacă brief-ul o pune)»; «marchează … ÎNTREBAREA, dacă brief-ul o pune»; «Fraza de trimitere: [opțională …]»; TikTok «întrebarea, dacă brief-ul o pune în caption, intră în ele» |
| L13 | `prompts/director_marketing.md`:96, 106, 120, 143 | «Obligatorii: … Întrebarea de final»; «Ce produce: … un pas de urmat doar daca il vrei in postare»; «Intrebarea de final: [DIRECTORUL ALEGE locul … coperta / prima linie de caption / ultimul slide / nicaieri]»; «un pas de urmat doar daca il vrei in postare» |
| L14 | `.claude/agents/director-marketing.md`:39 | «Întrebarea de final (ALEGI tu locul: copertă / prima linie de caption / ultimul slide / nicăieri, cu motivul …)» |
| L15 | `.claude/agents/agent-carusel.md`:20 | «fraza de trimitere (opțională)» |
| L16 | `.claude/skills/editor-carusel/SKILL.md`:34, 57, 98 și `.claude/agents/editor-carusel.md`:33 | eticheta `PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri`; «Dacă linia spune «nicăieri», partea (b) nu se aplică»; 6.5 «La «nicăieri» ai scris «nu se aplică»» |
| L17 | `.claude/skills/auditor-copywriting/SKILL.md`:73 (pasul 2.5(d)) | «întrebarea (dacă brief-ul o pune; locul îl alege brief-ul, tu verifici doar că îl respectă)» |
| L18 | `CLAUDE.md`:112, 123, 146 | rând «Caption TikTok (… intrebarea, daca brief-ul o pune in caption, intra in ele)»; rând «Intrebarea (locul il alege directorul la brief) + fraza de trimitere»; «Citirea orchestratorului»: «întrebarea (dacă brief-ul o pune) răspunde la ce s-a văzut și nu e reluată?» |
| L19 | `GRESELI-CARE-NU-SE-REPETA.md`:28 (regula 22) | «aduc altceva (contextul, motivul de salvat; întrebarea, doar dacă brief-ul o pune în caption)» |

**B. Doar dacă regula se extinde și la postare / reel / stories / poză (varianta V2, secțiunea 2.B):**
| # | Fișier:rând | Text curent |
|---|---|---|
| L20 | `prompts/instagram_post_prompt.md`:12, 17, 55, 78, 86, 91; `.claude/agents/agent-postare.md`:19, 44, 45, 55 | «un pas de urmat apare doar dacă brief-ul îl pune»; «O intrebare, DOAR daca brief-ul o pune in caption»; «Fraza de trimitere (optionala …)» |
| L21 | `prompts/instagram_reels_prompt.md`:11; `.claude/agents/agent-reels.md`:34; `prompts/instagram_stories_prompt.md`:10; `.claude/agents/agent-stories.md`:33, 43 | «un pas de urmat doar dacă brief-ul îl pune»; la stories «sticker-ul din frame 1, doar dacă brief-ul îl pune» |
| L22 | `prompts/instagram_photo_prompt.md`:120; `.claude/agents/agent-poza.md`:35; `CLAUDE.md`:30, 33; `context/tone_of_voice.md`:30 | «intrebarea, daca brief-ul o pune»; «sticker … daca brief-ul il pune»; «Postare: intrebarea (daca brief-ul o cere)» |

**Nu se ating (verificat):** cele 11 puncte de copywriting (`verificare.md` §3b, copia din skill-ul auditorului, pasul 5): sunt cuvintele ei din 22.10. Punctul 7 («concluzie sau un motiv de interacțiune») și punctul 10 («CTA-uri … natural») sunt compatibile cu un pas obligatoriu și nu cer schimbare. `abordare-noua/01` rd. 43 («Carusele: … concluzie; CTA natural») susține deja ideea. `arbitru.md`:32 («fraza de trimitere aprobată de ea») rămâne. `REGULI-COMUNE.md`:44 (Studio) rămâne (D2).

## 2. Textul exact propus (vechi → nou)

**Regula, în cuvinte simple (de aprobat de ea):** fiecare carusel cu text pe imagini are un singur pas final = o singură acțiune cerută cititoarei (salvează, trimite unei prietene, comentează sau altă acțiune). Unde stă (ultimul slide SAU prima linie din caption) alege directorul la brief, cu motivul. Nu se cere un al doilea pas. Nu se cere un pas de cumpărare. Se aplică la seria Studio doar dacă spune ea (D2).

### 2.A Varianta V1: doar la carusele (cea din cerere)

**S1. `tone_of_voice.md` rd. 39, începutul.** Vechi: «**nu există un loc obligatoriu pentru întrebare.** Unde stă (copertă / prima linie de caption / ultimul slide / nicăieri) alege **directorul de marketing la brief, pentru fiecare item, cu motivul**»
Nou: «**nu există un loc obligatoriu pentru întrebare, în afara caruselului cu text pe imagini (regula «Pasul final la carusel», următorul punct).** La celelalte formate, unde stă (copertă / prima linie de caption / ultimul slide / nicăieri) alege **directorul de marketing la brief, pentru fiecare item, cu motivul**»

**S2. `tone_of_voice.md`, rând NOU imediat după rd. 39 (loc unic al regulii nou-născute).**
«- **Pasul final la carusel (Andreea, 07.12.2026: «as zice sa spunem un pas final»; locul unic):** fiecare carusel cu text pe imagini are **un singur pas final**: o singură acțiune cerută cititoarei (salvează, trimite unei prietene, comentează sau altă acțiune; nu un îndemn de cumpărare). Unde stă (**ultimul slide** SAU **prima linie din caption**) alege directorul la brief, cu motivul; pasul stă într-un singur loc și nu se cere un al doilea pas (salvează + urmărește + intră pe link în același carusel = pică). Întrebarea (alegere simplă sau întrebare de părere/experiență) poate fi pasul «comentează»; atunci ea este acel pas, nu o cerere în plus. Un hook de pe copertă scris ca întrebare nu e pas. La seria Studio nu se aplică (structura o dă `creative-director`; `REGULI-COMUNE.md` §6).»

**S3. `tone_of_voice.md` rd. 39, fraza de trimitere.** Vechi: «Fraza de trimitere rămâne OPȚIONALĂ peste tot; nu se adaugă alte cereri peste ele»
Nou: «Fraza de trimitere rămâne OPȚIONALĂ la celelalte formate; la carusel ea este pasul final când acțiunea aleasă e «trimite unei prietene», nu o cerere în plus; nu se adaugă alte cereri peste ele»

**S4. `tone_of_voice.md` rd. 39, testul copertă + ultimul slide.** Vechi: «ultimul slide încheie firesc (concluzie, verdict sau întrebare, după brief).»
Nou: «ultimul slide încheie firesc (concluzie, verdict sau întrebare, după brief; la carusel, pasul final îl poartă ultimul slide sau prima linie din caption, după brief).»

**S5. `tone_of_voice.md` rd. 35 (caption carusel).** Vechi: «unde stă întrebarea, dacă există, alege directorul la brief; fraza din caption poate fi chiar întrebarea, dacă brief-ul o pune în caption; Andreea, 14.11.2026)»
Nou: «pasul final stă pe ultimul slide SAU în prima linie din caption, la alegerea directorului la brief («Pasul final la carusel», mai jos); fraza din caption poate fi chiar pasul final (de ex. întrebarea), dacă brief-ul îl pune în caption; Andreea, 14.11.2026 și 07.12.2026)»

**S6. `tone_of_voice.md` rd. 38 (TikTok).** Vechi: «intrebarea, daca brief-ul o pune in caption, INTRA in ele, nu se adauga peste (aici e locul unic).»
Nou: «intrebarea sau pasul final (la carusel), daca brief-ul le pune in caption, INTRA in ele, nu se adauga peste (aici e locul unic).»

**S7. `verificare.md` rd. 47.** Vechi: «un pas de urmat apare doar dacă brief-ul îl pune („Ce produce”), iar atunci e o singură acțiune.»
Nou: «un pas de urmat apare doar dacă brief-ul îl pune („Ce produce”), iar atunci e o singură acțiune; **excepție: la caruselul cu text pe imagini pasul final e obligatoriu, unul singur, pe ultimul slide SAU în prima linie din caption, la alegerea directorului (`tone_of_voice.md`, «Pasul final la carusel»; Andreea, 07.12.2026)**.»

**S8. `verificare.md` rd. 65–66.** Vechi: «intrebarea (daca brief-ul o pune) numeste exact la ce raspunzi. Test de intelegere: coperta + ultimul slide se inteleg singure si promit acelasi lucru; ultimul slide incheie firesc (concluzie, verdict sau intrebare, dupa brief).»
Nou: «pasul final (cel din brief) numeste exact ce faci si, daca e intrebare, la ce raspunzi. Test de intelegere: coperta + ultimul slide se inteleg singure si promit acelasi lucru; ultimul slide incheie firesc (concluzie, verdict sau intrebare, dupa brief), iar pasul final apare o singura data, pe ultimul slide sau in prima linie din caption.»

**S9. `verificare.md` rd. 67.** Vechi: «Intrebarea: locul il alege brief-ul (14.11.2026); auditorul verifica doar ca respecta brief-ul (`context/tone_of_voice.md`, «Intrebarea finala si fraza de trimitere»).»
Nou: «Pasul final: exista un singur pas, la locul ales de brief (ultimul slide sau prima linie din caption; 14.11.2026, 07.12.2026); auditorul verifica ca exista, ca e unul singur si ca sta la locul din brief (`context/tone_of_voice.md`, «Pasul final la carusel»).»

**S10. `verificare.md` rd. 71.** Vechi: «(vezi punctul despre ultimul slide; acțiunea, dacă brief-ul o pune).»
Nou: «(vezi punctul despre ultimul slide; pasul final, dacă brief-ul îl pune pe ultimul slide).»

**S11. `verificare.md` rd. 189.** Vechi: «Fraza de trimitere: optionala (`tone_of_voice.md`, „Intrebarea finala si fraza de trimitere”); la caption-urile deja aprobate ramane la final.»
Nou: «Fraza de trimitere: optionala (`tone_of_voice.md`, „Intrebarea finala si fraza de trimitere”); la carusel este pasul final doar daca brief-ul alege «trimite unei prietene»; la caption-urile deja aprobate ramane la final.»

**S12. `prompts/instagram_carousel_prompt.md` rd. 17.** Vechi: «fără altă cerere peste întrebare; salvarea apare doar dacă e acțiunea principală din brief (o singură acțiune; `verificare.md`, „Rolul postării”).»
Nou: «fără altă cerere peste pasul final; invitația de a salva apare doar dacă «salvează» e pasul final ales în brief (un singur pas; `tone_of_voice.md`, „Pasul final la carusel”) și atunci stă pe ultimul slide sau în caption, nu și pe rezumat.»

**S13. `prompts/instagram_carousel_prompt.md` rd. 18.** Vechi: «(concluzie, verdict sau întrebare; locul întrebării, dacă există, îl alege directorul la brief: `context/tone_of_voice.md`, „Intrebarea finala si fraza de trimitere”)»
Nou: «(concluzie, verdict sau întrebare; dacă brief-ul pune pasul final pe ultimul slide, el e aici, o singură acțiune; dacă îl pune în caption, ultimul slide încheie fără el: `context/tone_of_voice.md`, „Pasul final la carusel”)»

**S14. `prompts/instagram_carousel_prompt.md` rd. 23, 59, 66, 71.**
- rd. 23. Vechi: «întrebarea (dacă brief-ul o pune) numește exact la ce răspunzi». Nou: «pasul final numește exact ce faci; dacă e întrebare, numește exact la ce răspunzi».
- rd. 59. Vechi: «REZUMAT și ÎNTREBAREA, dacă brief-ul o pune)». Nou: «REZUMAT și PASUL FINAL, dacă brief-ul îl pune pe ultimul slide)».
- rd. 66. Vechi: «Fraza de trimitere: [opțională; `tone_of_voice.md`, „Intrebarea finala si fraza de trimitere”]». Nou: «Pasul final (obligatoriu, unul singur): [o acțiune; locul din brief: ultimul slide SAU prima linie din caption; textul exact; `tone_of_voice.md`, „Pasul final la carusel”] / Fraza de trimitere: [este pasul final doar dacă acțiunea e «trimite»; altfel nu se adaugă]».
- rd. 71. Vechi: «întrebarea, dacă brief-ul o pune în caption, intră în ele». Nou: «pasul final, dacă brief-ul îl pune în caption, intră în ele».

**S15. `prompts/director_marketing.md` rd. 96, 106, 120, 143 (șablonul de brief).**
- rd. 96. După «Intrebarea de final» adaugă: «(la carusel, în loc de ea: Pasul final)».
- rd. 106 («Ce produce»). După «raspunde la intrebare)» adaugă: «; la carusel pasul final e obligatoriu, vezi câmpul «Pasul final (carusel)»».
- rd. 120. Vechi: «Intrebarea de final: [DIRECTORUL ALEGE locul …». Nou: «Intrebarea de final (la celelalte formate; la carusel se completează «Pasul final» de mai jos): [DIRECTORUL ALEGE locul …» (restul rândului neschimbat). Rând NOU imediat după el: «Pasul final (carusel, OBLIGATORIU; Andreea, 07.12.2026): [UN pas = o singură acțiune: salvează / trimite unei prietene / comentează (cu întrebarea exactă, ușor de răspuns) / altă acțiune; locul, ales de tine cu motivul: ultimul slide SAU prima linie din caption; acțiune diferită de cea din ultimele 2 carusele din `log.md` (`verificare.md` §3b, punctul 10: același CTA nu se repetă); regula unică: `context/tone_of_voice.md`, «Pasul final la carusel»; la TIP: STUDIO nu se completează]».
- rd. 143. După «un pas de urmat doar daca il vrei in postare)» adaugă: «; la carusel, «Pasul final» completat (un singur pas, ultimul slide sau caption)».

**S16. `.claude/agents/director-marketing.md` rd. 39.** Vechi: «Întrebarea de final (ALEGI tu locul: copertă / prima linie de caption / ultimul slide / nicăieri, cu motivul; `tone_of_voice.md`, «Intrebarea finala si fraza de trimitere»)»
Nou: «Întrebarea de final (ALEGI tu locul: copertă / prima linie de caption / ultimul slide / nicăieri, cu motivul; la carusel înlocuită de «Pasul final»: UN pas, pe ultimul slide SAU în prima linie din caption, alegi tu, cu motivul; `tone_of_voice.md`, «Pasul final la carusel»)»

**S17. `.claude/agents/agent-carusel.md` rd. 20.** Vechi: «prima frază, fraza de trimitere (opțională), alt text (câte unul pe imagine).»
Nou: «prima frază, pasul final din brief (un singur pas, la locul din brief: ultimul slide SAU prima linie din caption; fraza de trimitere e pasul final doar dacă brief-ul alege «trimite»), alt text (câte unul pe imagine).»

**S18. `.claude/skills/editor-carusel/SKILL.md` (înlănțuirea cu eticheta; ar trebui să devină «ultimul slide / caption»).**
- rd. 34 (1.1, punctul 3). Vechi: «(3) linia `PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri` (doar eticheta, fără brief și fără motiv)». Nou: «(3) linia `PAS FINAL: ultimul slide / caption` (doar eticheta locului, fără brief și fără motiv)».
- rd. 57 (5, partea b). Vechi: «(cel din linia `PAS FINAL CERUT DE BRIEF`). Dacă linia spune «nicăieri», partea (b) nu se aplică: notezi «nu se aplică» și judeci doar (a); nu ceri un pas și nu propui unul. Dacă pasul e cerut într-un loc și apare în altul, sau apare în ambele, sau sunt două acțiuni (ex. «salvează + urmărește + intră pe link»), e defect: un singur pas (`verificare.md` §2, «Rolul postării»).» Nou: «(cel din linia `PAS FINAL`). Dacă pasul lipsește, e defect: caruselul are mereu un pas final. Dacă pasul e cerut într-un loc și apare în altul, sau apare în ambele, sau sunt două acțiuni (ex. «salvează + urmărește + intră pe link»), e defect: un singur pas (`tone_of_voice.md`, «Pasul final la carusel»).»
- rd. 74 (4.2, punctul 2). Vechi: «Face pasul de la final: da / poate / nu / nu se aplică, de ce.» Nou: «Face pasul de la final: da / poate / nu, de ce (la TIP: STUDIO: nu se aplică).»
- rd. 98 (6.5). Vechi: «Pasul final: ai judecat după linia `PAS FINAL CERUT DE BRIEF`? La «nicăieri» ai scris «nu se aplică» și nu ai cerut pas?» Nou: «Pasul final: ai judecat după linia `PAS FINAL`? Ai verificat că e unul singur și la locul din linie (la TIP: STUDIO: «nu se aplică»)?»
- `.claude/agents/editor-carusel.md` rd. 33. Vechi: «`PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri` (doar eticheta, fără brief)». Nou: «`PAS FINAL: ultimul slide / caption` (doar eticheta, fără brief)».
- Rd. 13 (0.1: «La TIP: STUDIO pasul final … nu se aplică») rămâne.

**S19. `.claude/skills/auditor-copywriting/SKILL.md` rd. 73 (2.5(d)) și rd. 108 (4.16).**
- rd. 73. Vechi: «întrebarea (dacă brief-ul o pune; locul îl alege brief-ul, tu verifici doar că îl respectă) are legătură cu mesajul». Nou: «pasul final (la carusel: obligatoriu, unul singur, la locul din brief; la celelalte formate: dacă brief-ul îl pune; tu verifici că există, că e unul singur și că respectă locul din brief) are legătură cu mesajul».
- rd. 108 (4.16). Vechi: «titlul TikTok diferit de copertă.» Nou: «titlul TikTok diferit de copertă, pașii finali la carusel (exact 1, la locul din brief).»
- Clasificare (0.4): pasul final lipsă/dublu = REGULĂ ÎNCĂLCATĂ (limită de format), nu FORMULARE; nu merge la `arbitru`.

**S20. `GRESELI-CARE-NU-SE-REPETA.md` rd. 28 (regula 22).** Vechi: «aduc altceva (contextul, motivul de salvat; întrebarea, doar dacă brief-ul o pune în caption)»
Nou: «aduc altceva (contextul, motivul de salvat; pasul final sau întrebarea, doar dacă brief-ul le pune în caption)»

**S21. `CLAUDE.md` rd. 123 (Loc unic), rând NOU după el.** «| Pasul final la carusel (unul singur, obligatoriu; ultimul slide SAU prima linie din caption, alege directorul; 07.12) | `context/tone_of_voice.md` («Pasul final la carusel») |» Rândul 112 (TikTok): vechi «(1-2 propozitii, intrebarea, daca brief-ul o pune in caption, intra in ele)» → nou «(1-2 propozitii, intrebarea sau pasul final la carusel, daca brief-ul le pune in caption, intra in ele)».

**S22. `CLAUDE.md` rd. 146 («Citirea orchestratorului»).** Vechi: «întrebarea (dacă brief-ul o pune) răspunde la ce s-a văzut și nu e reluată?» Nou: «pasul final (la carusel obligatoriu și unul singur; la postare, dacă brief-ul îl pune) răspunde la ce s-a văzut, apare într-un singur loc și nu e reluat?»

**Neaplicat din raportul anterior** (`audit/2026-12-07-propunere-editor-carusel.md`, secțiunea 4, punctul 6): bullet-ul pentru `orchestrator.md` și rândurile pentru `CLAUDE.md` (Rutare, Echipa) folosesc eticheta veche `PAS FINAL CERUT DE BRIEF: … / nicăieri`. Dacă intră, se scriu cu `PAS FINAL: ultimul slide / caption`. Ciornele din `audit/propunere-editor-carusel/` păstrează eticheta veche (istoric; nu le atinge nimeni).

### 2.B Varianta V2: și la postare, reel, stories, poză (nu decid; ce implică)
- **Fișiere în plus:** L20–L22 (secțiunea 1.B): `instagram_post_prompt.md` (6 locuri), `agent-postare.md` (4), `instagram_reels_prompt.md`, `agent-reels.md`, `instagram_stories_prompt.md`, `agent-stories.md` (2), `instagram_photo_prompt.md`, `agent-poza.md`, `CLAUDE.md` rd. 30 și 33, `tone_of_voice.md` rd. 30. La V2, S7 (`verificare.md` rd. 47) se scrie fără «excepție la carusel»: «un pas de urmat, unul singur, e obligatoriu la orice postare».
- **Ce se schimbă ca înțeles, nu doar ca text:** la **stories** pasul ar fi sticker-ul din frame 1 (azi «doar dacă brief-ul îl pune»); la **reel** pasul ar sta în caption sau pe video (reelul nu are slide-uri; «ultimul slide» nu există, deci locul «ultimul slide SAU caption» nu se aplică ca atare); la **poza singură** cu text pe ea (ex. Jo 10) pasul e deja întrebarea; la **postările personale** (rubrica 04, «fără statistici, citiri, raport»; `content_strategy.md`) un pas obligatoriu ar atinge decizia ei din 02.12 (nu am citit «Postări personale» integral: NEVERIFICAT); la **Studio** vezi D2.
- **Locuri pe care V2 le face să se bată cu «doar dacă brief-ul»:** dacă se aplică V2 și se uită un fișier din lista L20–L22, rămâne regula veche în acel fișier (aceeași regulă în ~20 de locuri; risc de divergență, motiv pentru care S2 e locul unic și celelalte doar trimit).
- **V1 are** două regimuri (carusel obligatoriu, restul după brief), scrise în aceleași fișiere (S7, S15); **V2 are** un singur regim, dar atinge de ~2 ori mai multe fișiere.

## 3. Conflicte și tensiuni (cu citate din ambele reguli)

**Nu am găsit niciun BLOCANT acum.** Motiv: regula ei din 07.12 e cea mai nouă, iar fișierele vechi care o contrazic sunt actualizate prin S1–S22 (excepția din 14.11: fișierul vechi se actualizează). Ce rămâne cere decizia ei, nu e conflict între reguli la fel de noi.

**T1 (nu BLOCANT, de actualizat): «nu există un loc obligatoriu pentru întrebare» (14.11) vs «un singur pas final» la carusel (07.12).**
- A: «**nu există un loc obligatoriu pentru întrebare.** Unde stă (copertă / prima linie de caption / ultimul slide / nicăieri) alege **directorul** …» (`tone_of_voice.md` rd. 39; decizia 14.11, `preferinte.md` rd. 717–718).
- B: «un singur pas final … (ultimul slide SAU prima linie de caption) … un pas = o singură acțiune» (cererea, 07.12).
- Ce se schimbă: la carusele dispar «copertă» și «nicăieri» ca loc pentru pas; «nu e obligatoriu loc» rămâne pentru celelalte formate. Rezolvat în S1–S2. Se păstrează: directorul alege locul (nu un loc fix).

**T2 (decizia ei, D3): «numărul de întrebări și repetarea lor nu sunt limitate» (14.11) vs «un singur pas».**
- A: «Numărul de întrebări și repetarea lor nu sunt limitate (Andreea, 14.11.2026)» (`tone_of_voice.md` rd. 39) și «fără limită de număr» (rd. 41). În `00-CITESTE-ma.md` rd. 13: regula «o singură întrebare, fără reluare» este ștearsă (14.11); `preferinte.md` rd. 718 («O singură întrebare per postare, fără reluare») e intrarea de jurnal, mai veche în aceeași zi, depășită.
- B: «nu se cere un al doilea pas».
- Nu se bat dacă «pas» = acțiune (nu întrebare): o întrebare repetată cere aceeași acțiune. Textul propus (S2) lasă 14.11 neatins și spune că întrebarea poate fi pasul și că un hook-întrebare de pe copertă nu e pas. Dacă ea vrea o singură întrebare pe tot caruselul, se adaugă în rd. 39/41 «la carusel, o singură întrebare» (nu l-am scris: ar anula 14.11).

**T3 (decizia ei, D4): pasul în caption vs prima frază cu cuvinte-cheie vs caption de o frază.**
- A: «o singura fraza» (`tone_of_voice.md` rd. 35); «Prima frază din caption: [conține cuvintele pe care le-ar căuta publicul …]» (`prompts/instagram_carousel_prompt.md` rd. 65; `verificare.md` rd. 188); caption-ul nu repetă imaginile și aduce «contextul, motivul de salvat» (GRESELI 22, rd. 28).
- B: pasul stă în «prima linie de caption».
- La caruselul cu caption de o frază, pasul din caption ocupă singura frază: ea trebuie să aibă și cuvintele-cheie și contextul. Se poate (ex. o întrebare cu produsul numit), dar e strâns. **La caruselul de recenzie** (2 propoziții: prima = întrebarea căutată de cititoare, a doua = ce primește; `tone_of_voice.md` rd. 35, 40) ambele propoziții au deja rol; pasul din caption n-are loc, deci practic pasul ar sta pe ultimul slide. Nu aleg: ea decide dacă (a) la recenzie pasul stă mereu pe ultimul slide, (b) întrebarea din prima propoziție e pasul «comentează», (c) altceva.

**T4 (decizia ei, D5): pas obligatoriu la fiecare carusel vs «Evită repetarea aceluiași CTA la fiecare postare».**
- A: «Evită repetarea aceluiași CTA la fiecare postare.» (`verificare.md` §3b, punctul 10, rd. 144; copiat în skill-ul auditorului, pasul 5, punctul 10; cuvintele ei din 22.10).
- B: pas final obligatoriu pe fiecare carusel.
- Se împacă dacă acțiunea variază (salvează / trimite / comentează). S15 pune în brief «acțiune diferită de cea din ultimele 2 carusele» (după modelul regulii pentru hook). Dacă nu vrea această legătură, se scoate din S15; punctul 10 rămâne oricum în vigoare.

**T5 (decizia ei, D2): Studio.** «ultimul slide = acțiune» e fals-defect la Studio (`REGULI-COMUNE.md` §6, rd. 44: ««slide 2 = răspuns util complet» și «ultimul slide = acțiune» (structura o dă `creative-director`)»), iar `editor-carusel` SKILL rd. 13 îl exceptează deja. Regula ei din 07.12 nu pomenește Studio. Textul propus păstrează excepția. **Dacă ea spune «și la Studio»: BLOCANT — CONFLICT REGULI: `REGULI-COMUNE.md` rd. 44 («ultimul slide = acțiune» fals-defect la Studio, 12.11) vs «fiecare carusel are un pas final» (07.12)**; ea nu a acoperit Studio, iar regula Studio e aprobată de ea.

**T6 (fără conflict, de știut): GRESELI 5 / 10 / 22, «Swipe →», anunțuri.**
- GRESELI 5 (rd. 11): «Întrebările către ea le pune doar orchestratorul». Pasul îl alege directorul la brief; nu cere nicio întrebare către ea. ✓
- GRESELI 10 (rd. 16): «Fără „Urmează…” / „în slide-ul următor” pe imagini … Doar săgeata „→” sau nimic.» Pasul final nu e anunț de slide și nu anunță o postare viitoare (cf. `preferinte.md` rd. 179, 04.10: «NU pune invitația „Mâine: …Urmărește-mă…” pe ultimul slide»). Un pas de tip «urmărește pentru partea 2» ar fi anunț de postare viitoare, deci nu e permis ca pas. `abordare-noua/10` rd. 10 («Swipe ->») și rd. 31 («Dar asta nu e tot…») nu sunt aplicate; rămân în conflict cu GRESELI 10 dacă cineva le aplică. ✓ cu avertisment.
- GRESELI 22 (rd. 28): dacă pasul stă pe ultimul slide, caption-ul nu-l repetă; dacă stă în caption, nu apare pe imagine. «Un singur loc» din S2 respectă 22. Fără S20, litera lui 22 («întrebarea, doar dacă brief-ul o pune în caption») nu acoperă «trimite unei prietene» în caption. ✓ cu S20.

**T7 (tensiune cu fișierul aprobat azi): `editor-carusel`.** Ea a aprobat agentul și skill-ul la 07.12 cu «pasul final = după brief (nu obligatoriu)» (`preferinte.md` rd. 1585). S18 schimbă un fișier aprobat de ea; deci S18 intră doar cu aprobarea ei pe text. `STARE.md` rd. 17 («Deschis: pasul final obligatoriu sau după brief») se actualizează după decizie (orchestrator).

## 4. Efectul asupra planului 7–13.12 (fără să aleg)

Context: «Lasam asa. Saptamana asta» (`preferinte.md` rd. 1575); «lasam asa planul» (rd. 1581): planul aprobat 06.12 rămâne; ciorna de revizie (Jo 10 carusel, Ma 8, Sâ 12 carusel) NU e aprobată. Datele din plan le-am citit din `outputs/planuri/2026-12-07_12-13-plan.md` rd. 38–77 (plan, nu conținut); conținutul din `outputs/carusele/` nu l-am citit (regula fișei).

**Fapt care schimbă premisa din cerere:** în planul aprobat **Jo 10 = poză cu text scurt și întrebare (05 The Beauty Club)**, nu carusel (rd. 48). Doar la V2 (și la ciorna de revizie, neaprobată) ar fi atins.

| Zi | Item (plan aprobat) | Atins la V1? | Atins la V2? | Cost dacă regula intră ACUM |
|---|---|---|---|---|
| Ma 8 | liber | nu | nu | nimic |
| **Mi 9** | carusel Honest Verdict (GATA, verificat) | **da** | da | **NEVERIFICAT** dacă brief-ul/textul are deja un singur pas (am citit doar planul, rd. 44: «întrebarea finală poate adăuga comentarii, locul îl aleg la brief»). (a) Pas deja prezent, unul singur: doar o bifare, fără refacere. (b) Pas lipsă sau dublu, de pus în **caption**: se schimbă caption IG + TikTok; `verificator-fapte` + `auditor-copywriting` reverifică tot textul publicat (`CLAUDE.md`: perechea, o singură dată), fără imagini noi; actualizare `…-PENTRU-ANDREEA.md`. (c) Pas de pus pe **ultimul slide**: text nou pe imagine, deci imagine nouă (ea generează 08.12; varianta Canva `DAHdE0iR9OI` e paralelă) + `verificator-imagini` pe ea + reverificările din (b). Rulările `editor-carusel` de pe Mi 9 (APROAPE, 3,3) n-ar fi atinse de regulă, doar eticheta. |
| Jo 10 | poză + întrebare (nu carusel) | nu | da, dar întrebarea e ideea itemului; brief nescris | la V2: nimic dacă briefului i se adaugă pasul «comentează»; la V1: nimic |
| **Vi 11** | carusel 7 slide-uri, EDUCAȚIONAL, condiționat (BB/CC) | **da** | da | Brief încă nescris (brief-ul Mi 9 pornește 08.12). Dacă regula intră **înainte** de brief: directorul pune pasul în brief, **cost zero**. Dacă după brief/text: ca la Mi 9 (b)/(c). Baza de text e `outputs/carusele/2026-11-26-fond-vs-bb-cc.md` (din 26.11; în plan: «lanțul de verificare rulează din nou»): ce pas are acolo, **NEVERIFICAT**. |
| Sa 12 | personală, opțional | nu (poze fără text sau carusel de poze reale = postare, `tone_of_voice.md` rd. 36) | posibil | la V2, de văzut cu decizia ei din 02.12 pentru postările personale |
| Du 13 | analiză | nu | nu | nimic |

**Fapt, nu alegere:** regulile existente permit deja directorului să pună un pas în brief (`tone_of_voice.md` rd. 39, `verificare.md` rd. 47: «dacă brief-ul îl pune»). Deci pentru Vi 11 (și Mi 9, dacă se redeschide) pasul se poate pune la brief fără nicio schimbare de reguli. Regula obligatorie și S1–S22 pot aștepta până după analiza de după 13.12 («Lasam asa. Saptamana asta») fără ca ceva din plan să fie încălcat; pe `editor-carusel`, eticheta veche `PAS FINAL CERUT DE BRIEF` continuă să funcționeze săptămâna asta.

## 5. Decizii care îi aparțin Andreei
- **D1 (domeniul):** doar carusele (V1) sau și postare/reel/stories/poză (V2). Cuvintele ei nu spun «la carusele»; domeniul vine din cererea de delegare (mesajul orchestratorului: «un singur pas final, la carusele»).
- **D2:** Studio: da/nu (T5).
- **D3:** pot rămâne mai multe întrebări pe carusel (14.11) alături de pasul final? (T2)
- **D4:** pasul în caption vs prima frază cu cuvinte-cheie; recenzia de produs (T3).
- **D5:** acțiunea variază între carusele (T4); și ce înseamnă «altă acțiune a ei»: cine o alege, directorul la brief sau ea.
- **D6:** momentul: acum sau după analiza de după 13.12 (§4).
- **D7:** textul exact S1–S22 (protocol pasul 3), cu S18 pe fișierele aprobate azi.
- După aprobare: pasul 5 al protocolului = rulez din nou pe lot, cu lista: `context/tone_of_voice.md`, `verificare.md`, `prompts/instagram_carousel_prompt.md`, `prompts/director_marketing.md`, `.claude/agents/director-marketing.md`, `.claude/agents/agent-carusel.md`, `.claude/agents/editor-carusel.md`, `.claude/skills/editor-carusel/SKILL.md`, `.claude/skills/auditor-copywriting/SKILL.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `CLAUDE.md` (rd. 112, 123, 146); la V2, fișierele din L20–L22. `preferinte.md` (intrare datată) și `STARE.md` rd. 17 le face orchestratorul.

## 6. Evidența citirii și ce NU am putut verifica

**Citite integral (cu `Read`):** cererea; `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00`; `REGULI-COMUNE.md`; `.claude/agents/auditor-reguli.md` (fișa mea); `audit/2026-12-07-propunere-editor-carusel.md`; `context/tone_of_voice.md`; `verificare.md`; `prompts/instagram_carousel_prompt.md`; `prompts/director_marketing.md`; `.claude/agents/agent-carusel.md`; `.claude/agents/editor-carusel.md`; `.claude/skills/auditor-copywriting/SKILL.md`; `.claude/skills/editor-carusel/SKILL.md`; `abordare-noua/11` (rd. 1–57, tot fișierul). `content_agent/CLAUDE.md`: textul integral mi-a fost dat în context (nu l-am deschis cu `Read`); numerele de rând din el vin din `Grep`.
**Citite parțial:** `context/preferinte.md` rd. 708–723, 1556–1586 (+ `Grep` pe «întrebar|CTA|pas final|un pas|loc obligatoriu», primele 80 de rezultate: restul rezultatelor nu l-am parcurs); `abordare-noua/01` rd. 38–64 (+ `Grep`); `abordare-noua/10` (doar `Grep`: rd. 10, 12, 31); `orchestrator.md` rd. 23–26 (+ `Grep` «editor»); `.claude/agents/director-marketing.md` rd. 37–40; `outputs/planuri/2026-12-07_12-13-plan.md` rd. 38–77 (+ `Grep`); `…-plan-revizie-ciorna.md` (doar `Grep`); `STARE.md` (doar `Grep`: rd. 6, 14, 17–19); `content_strategy.md` rd. 108 (+ `Grep`).
**Doar `Grep` pe cuvinte-cheie (necitite integral):** `agent-postare.md`, `agent-reels.md`, `agent-stories.md`, `agent-poza.md`, `arbitru.md`, `instagram_post_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `instagram_photo_prompt.md`, `studio_campanie.md`, `limba_romana_beauty.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `abordare-noua/02–07`.
**Necitite:** `abordare-noua/08, 09`; `unelte.md`; `instagram_brand_strategy_profile.md`; restul fișelor din `.claude/agents/` și `.claude/skills/verificator-fapte/`; restul `prompts/` (README); `context/` în afară de cele de mai sus; `knowledge/`. Motiv: cererea a dat o listă țintită; fișa mea cere citirea integrală la un audit complet, nu la o comparație pe o schimbare propusă. `outputs/` (conținut): nu citesc (regula 3.2 a fișei mele).
**NEVERIFICAT:**
1. Dacă textul Mi 9 (GATA) și brief-ul lui au deja un singur pas și unde (nu citesc `outputs/carusele/`).
2. Ce pas are baza de text a lui Vi 11 (`2026-11-26-fond-vs-bb-cc.md`).
3. Dacă `Grep` a prins toate locurile (am căutat «doar dacă brief», «dacă brief-ul o pune», «pas de urmat», «nicăieri», «fraza de trimitere», «Intrebarea finala/de final», «loc obligatoriu», «PAS FINAL»); o formulare cu alte cuvinte în fișiere necitite integral (ex. `studio_campanie.md`, `limba_romana_beauty.md`, `unelte.md`, fișele celorlalți agenți) poate lipsi.
4. Cum ar interacționa V2 cu `content_strategy.md`, «Postări personale» (citit doar rd. 108 și `Grep`).
5. Dacă `verificare.md` §3b și copia din skill-ul auditorului au același text rând cu rând (nu le-am comparat; nu le modific oricum).
6. Sensul lui «altă acțiune a ei» din cerere (D5).

## 7. Constatările, pe grupe
**Confirmate direct în sursă:** L1–L22 (secțiunea 1, cu rând și text); punctele 7 și 10 din cele 11 sunt compatibile și punctul 10 cere variație a CTA-ului (`verificare.md` rd. 144); `00-CITESTE-ma.md` rd. 13 șterge «o singură întrebare, fără reluare»; planul aprobat are Jo 10 poză (rd. 48) și Vi 11 carusel de 7 slide-uri (rd. 56); Studio e exceptat de la «ultimul slide = acțiune» (`REGULI-COMUNE.md` rd. 44); editorul de carusel are deja eticheta cu «nicăieri» (`SKILL.md` rd. 34, 57, 98).
**Neconfirmate:** secțiunea 6, punctele 1–6.
**Ipoteze:** (1) cuvintele ei «un pas final» pot însemna «pas obligatoriu pe fiecare carusel» (citirea din cerere, pe care textul propus o urmează) sau «dacă e pas, să fie unul»; nu o pot confirma din citat. (2) «altă acțiune a ei» = altă acțiune aleasă de ea sau la brief; neconfirmat. (3) Că pasul în caption la carusel de o frază nu strică prima frază cu cuvinte-cheie e plauzibil, nu testat.
**Decizii ale Andreei:** D1–D7 (secțiunea 5).

## 8. Reguli verificate (✓ / ✗ / nu se aplică)
- GRESELI 1–4 (logică, ton, sens, recitire): ✓ textele propuse sunt propoziții întregi; nu am verificat conținut.
- GRESELI 5 (întrebări către ea): ✓ (T6; pasul îl alege directorul).
- GRESELI 6 / REGULI-COMUNE §1: ✓ (nu inventez nimic; «dezvoltarea observațiilor» nu se aplică fișei mele).
- GRESELI 7 (fără limită de cuvinte): ✓ (nu pun limite).
- GRESELI 8 (o trecere, toate defectele deodată): ✓ (toate locurile într-un raport).
- GRESELI 10 (fără «Urmează…»): ✓ cu avertisment (T6).
- GRESELI 11–12, 14 (lanțul, auditorul ultimul): ✓ (neatinse); S19 doar adaugă un număr verificat de auditor.
- GRESELI 22 (caption nu repetă imaginile): ✓ cu S20 (T6) și T3 (decizie).
- GRESELI 23–24: ✓ (NEVERIFICAT scris în secțiunea 6).
- `REGULI-COMUNE.md` §2 (platforme; fără comentariu fixat pe TikTok): ✓ (pasul stă pe slide sau caption).
- `REGULI-COMUNE.md` §3 (public): nu se aplică.
- `REGULI-COMUNE.md` §4 (citire + dovadă): ✗ pentru «integral» (listele de necitit din secțiunea 6); de aceea «verificare incompletă».
- `REGULI-COMUNE.md` §6 (Studio): ✓ păstrat; T5.
- `tone_of_voice.md` («Caption IG», «Intrebarea finala»): ✓ cu S1–S6; T2, T3 de decis.
- `verificare.md` §2, §3, §3b (punctul 10), §5b-IG: ✓ cu S7–S11; T4 de decis.
- Protocolul de reguli (`CLAUDE.md`): pasul 1 = acest raport; pașii 2–6 aparțin orchestratorului; nu am aplicat nimic: ✓.
- Nu am modificat nicio regulă și nu am atins `outputs/` sau `.claude/`; am scris doar în `content_agent/audit/`: ✓.
