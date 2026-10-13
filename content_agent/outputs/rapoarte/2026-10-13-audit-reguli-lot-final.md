# Audit PE LOT (a patra trecere) al regulilor — 2026-10-13 (`auditor-reguli`, protocol pasul 9, pe lot)

**REZULTAT: CONFLICTE** (5 conflicte reale de anunțat, dintre care 3 NOI după modificările din 13.10; C1–C14 din raportul anterior: 9 rezolvate, 5 parțiale/rămășițe). Nu am modificat nicio regulă. Citări = `fișier:rând` pe starea de acum. „Câștigă X” = doar propunere după `CLAUDE.md:55`; decide Andreea. Niciun conflict nu e BLOCANT în sens de oprire a fluxului: toate se pot rezolva în siguranță după ordinea de prioritate (decizia ei din 13.10 e cea mai nouă), dar conform mesajului ei „dacă se bat cap în cap, se anunță pe Andreea”, orchestratorul le arată pe toate.

---

## 0. Ce am citit (și ce nu)

**Citite integral, la capăt** (fișierele lungi în bucăți cu offset/limit, fără sărituri):
- `/home/user/SageBeauty/CLAUDE.md` (rădăcină, 27 r.), `content_agent/CLAUDE.md` (203 r.), `GRESELI-CARE-NU-SE-REPETA.md` (23 r.), `verificare.md` (151 r.), `unelte.md` (25 r.), `orchestrator.md` (34 r.)
- `content_agent/context/` (11 din 11): `preferinte.md` (351 r., COMPLET, în 3 bucăți: 1-150, 151-270, 271-351), `instagram_brand_strategy_profile.md`, `brand.md`, `audience.md`, `tone_of_voice.md`, `content_strategy.md`, `identitate_vizuala.md`, `reguli_imagini.md`, `plan_continut.md`, `haine_folosite.md`, `limba_romana_beauty.md`
- `content_agent/prompts/` (7 din 7): `README.md`, `director_marketing.md`, `instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`
- `.claude/agents/` (14 din 14): `auditor-reguli`, `director-marketing`, `paznic-reguli`, `evaluator-romana`, `agent-postare`, `agent-carusel`, `agent-poza`, `agent-reels`, `agent-stories`, `verificator`, `corector-logica`, `verificator-fapte`, `verificator-imagini`, `research`
- `outputs/planuri/INDEX.md`, `outputs/arhiva/INDEX.md`, `outputs/idei_in_asteptare.md` (111 r.), `outputs/retro/2026-10-13.md`
- Raportul anterior `outputs/rapoarte/2026-10-13-audit-reguli-final3.md` (186 r., integral)

**Verificări făcute prin glob/grep (nu citire integrală):** existența tuturor căilor `outputs/...` citate din fișierele ACTIVE de reguli (rapoarte, briefuri, carusele, planuri, arhiva, retro, idei); existența `knowledge/produse_incercate.md`, `profil_frumusete.md`, `despre_mine.md`, `analiza_ten.md`, `profilul_meu.md`, `curs/notite.md` (326 r., cât scriu prompturile); numărul fișelor cu clauza „NU se citește la fiecare cerere” (11); toate ocurențele „aviz final”, „directorul o întreabă”, `auditor-reguli`, `lifestyleshot`, trimiteri la numere de rând.

**NU am citit, cu motiv:**
- `outputs/*` (carusele, postări, briefuri, `log.md`, rapoarte vechi, arhive de plan, `_verificari/`, `PROPUNERE-arhivare-2026-10-13.md`): fișa mea interzice verificarea conținutului din `outputs/`. Am verificat doar existența/căile. **Nu pot confirma că cele 151 de fișiere mutate au rămas nemodificate**, nici că cele 14 rapoarte de verificare au căile actualizate: n-am deschis rapoartele (doar fișierele ACTIVE de reguli).
- `knowledge/*` (necitit integral): nu sunt fișiere de reguli; conținutul nu se verifică.
- `outputs/log.md`: nevăzut (nu pot spune dacă e completat).
- **Verificare incompletă pe:** fișierele mutate (conținut), `log.md`, `knowledge/`. Pe TOATE fișierele de reguli din lot: citire integrală. Pot da verdict pe reguli, nu pe conținut.

---

## 1. CONFLICTE DE REGULI (se anunță Andreei)

### K1. NOU (efect al deciziei din 13.10 „preferinte.md nu se mai citește la fiecare cerere”) — prompturile încă o cer
- **Regula nouă:** `preferinte.md:19`: „NU se citeste la fiecare cerere — agentii citesc `GRESELI` si `CLAUDE.md`, iar acest fisier se deschide … doar cand cauti de unde vine o decizie”; `CLAUDE.md:159` („nu se citeste la fiecare cerere”); clauza din 11 fișe (ex. `agent-postare.md:14`, `agent-carusel.md:14`, `director-marketing.md:16`, `verificator-fapte.md:26`, `research.md:17` etc.: „NU se citeste la fiecare cerere; il deschizi … doar cand cauti de unde vine o decizie”).
- **Regula veche, încă activă:** `instagram_post_prompt.md:25` (lista de citit include `preferinte.md`) și `:74` („Verifica `preferinte.md` pentru orice feedback de stil … si aplica-l”); `instagram_carousel_prompt.md:19` și `:109`; `instagram_reels_prompt.md:16` și `:53`; `instagram_stories_prompt.md:25`; `director_marketing.md:11-12` („citeste: tot `context/` … plan_continut, preferinte”) și `:18` („intrebi/verifici in `preferinte.md`”). În plus, `verificator-fapte.md:14` și `verificator.md:10` numesc `preferinte.md` ca sursă obișnuită, în aceeași fișă cu clauza „nu se citește”.
- **Efect:** fiecare executant primește două instrucțiuni opuse în aceeași sarcină (fișa: „urmează exact promptul” + clauza: „nu citești preferinte”; promptul: „citește/verifică preferinte”). Exact tipul de situație care a produs „verificare incompletă”.
- **Câștigă:** decizia Andreei din 13.10 (`preferinte.md:19`, intrarea de la `preferinte.md:351`) > prompturi (`CLAUDE.md:55`, A13).
- **Corectură propusă (cu aprobarea ei):** în cele 4 prompturi + `director_marketing.md:11-12,18,119` scoți `preferinte.md` din lista de citire și înlocuiești „Verifica `preferinte.md` pentru feedback …” cu „Feedbackul permanent de stil e deja în `tone_of_voice.md`/`verificare.md`/`identitate_vizuala.md`; `preferinte.md` doar când cauți originea unei decizii”. În `verificator-fapte.md:14` și `verificator.md:10`: „preferinte.md doar pentru o confirmare anume”. Risc de golul: o decizie datată care n-a fost propagată în fișiere nu e văzută de agenți (păzit doar de auditor, care îl citește integral).

### K2. REMANENT (C7 din raportul anterior) — „auditor pe LOT” vs „auditor după orice schimbare / pe fiecare modificare”
- **Decizia ei (13.10, `preferinte.md:343`) și textul aplicat:** `CLAUDE.md:104`: „rulezi `auditor-reguli` pe LOT … nu pe fiecare modificare” (pașii 3 și 9).
- **Încă în vigoare, contrazic:** `CLAUDE.md:139` („`auditor-reguli` ruleaza dupa orice schimbare de regula”); `orchestrator.md:17` („`auditor-reguli` pe modificare, apoi aplicare”) și `:26` („rulează după orice schimbare de regulă (pe modificarea propusă, apoi după aplicare)”); `auditor-reguli.md:3` (descrierea: „Ruleaza dupa orice schimbare de regula”) și `:23` (punctul 8 „Modificare propusă … inainte s-o aplice”); `plan_continut.md:31` („protocolul cere `auditor-reguli` pe modificarea propusă înainte să ți-o prezint”).
- **Câștigă:** decizia ei din 13.10 / `CLAUDE.md:104`. **Corectură:** `CLAUDE.md:139`, `orchestrator.md:17,26`, `auditor-reguli.md:3,23`, `plan_continut.md:31` → „pe lot, la sfârșitul unei serii de modificări aprobate, cu lista fișierelor atinse; plus la 2 săptămâni”. (Punctul 8 din fișa mea poate rămâne ca „dacă orchestratorul cere explicit verificarea unei propuneri înainte de aplicare”.)

### K3. NOU/REMANENT — `plan_continut.md` (draft 15–21.10) se contrazice singur și reia o premisă declarată greșită
- `plan_continut.md:1` („refăcut cu ritm 7/săptămână (A1)”), `:14` și `:16` („ritmul real al contului e **7 postări pe săptămână**, nu 4–5 … Prima variantă … pleca de la «1 din 5 în 07–13.10», dedus dintr-un log incomplet”) **vs** `:49`: „Ritm: 4 postări (1 poză + 3 carusele), ales cu intenție. [F] în 07–13.10 s-a publicat 1 din 5 planificate” — exact premisa pe care `:16` o declară greșită; tabelul `:40-47` are 4 zile de postare (Jo 15, Sa 17, Lu 19 fără item) deși `:46` spune că sâmbăta e „zi obișnuită în ritm”.
- `plan_continut.md:42`: „mix ~80/20 (29.09): 1 personală din 4–5” **vs** `content_strategy.md:16` („una–două personale” la 7).
- `plan_continut.md:77`: „Da/nu la cele 3 ajustări din revizia (N)” **vs** `:30` (ajustările sunt marcate ISTORIC: 1 și 3 aplicate, 2 înlocuită de A1) — i se cere un răspuns la ceva deja rezolvat.
- `plan_continut.md:3`: banner „Pauza calendarului a fost scoasă” (informativ, nu mai e regulă; `CLAUDE.md:57` o ține condiționat).
- **Câștigă:** `content_strategy.md:11` (loc unic ritm: 7/săpt., „țintă, nu obligație”) și `:16`. Planul cu 4 postări nu încalcă „țintă, nu obligație”, dar textul lui spune două lucruri opuse. **Corectură (planul e draft neaprobat, deci o vede ea oricum):** `:1` și `:14` să spună clar „propun 4 din 7 posibile, decizia ta”; `:49` fără premisa „1 din 5”; `:42` aliniat la „una–două”; `:77` fără punctul 3 (sau marcat închis); `:31` aliniat la K2.

### K4. REMANENT (G10) — cine scrie postările personale: „agentul de postare” vs „orchestratorul”
- `brand.md:26` („agentul de postare le scrie, trec prin fluxul simplu”), `content_strategy.md:18` („agentul de postare le scrie”), `agent-postare.md:21` („scrii si postarile personale”)
- **vs** `CLAUDE.md:136` („orchestratorul scrie textul”) și `orchestrator.md:33` („Executanții … se folosesc doar la cererea explicită … în fluxul simplu textul îl scrie orchestratorul”).
- Cazul general e acum clar în `orchestrator.md:33`; rămâne divergența la postările personale (brand/content_strategy spun „agentul scrie”). **Câștigă:** `CLAUDE.md:136` + `orchestrator.md:33` (loc unic de flux). **Corectură:** `brand.md:26`, `content_strategy.md:18`, `agent-postare.md:21` → „le scrie orchestratorul în fluxul simplu (executantul doar la cererea ei)”.

### K5. VECHI, NEPRINS PÂNĂ ACUM — `verificator` compară imagini vs „verificator nu le compară”
- `verificator.md:10`: „Cand ti se dau si imagini generate + pozele reale ale produselor, le comparezi dupa `reguli_imagini.md` §5”
- **vs** `CLAUDE.md:117` (tabelul „Loc unic”: „orchestratorul ruleaza `verificator-imagini` … (`verificator` nu le compara)”), `verificare.md:138`, `reguli_imagini.md` §5 (orchestratorul).
- **Câștigă:** `CLAUDE.md:117` (loc unic). **Corectură:** scoasă propoziția din `verificator.md:10`.

---

## 2. Statutul C1–C14 din raportul anterior (după textul final)

| # | Subiect | Stare | Dovadă (text final) |
|---|---|---|---|
| C1 | „Analiză” = MIXT vs educațional | **REZOLVAT** | `director_marketing.md:109` „Demonstratie / Raspuns … «Analiza» = forma MIXT, nu la educational pur”; `plan_continut.md:44` „Demonstrație (nu «Răspuns» … nu «Analiză» … MIXT)”. **Rămășiță mică:** `instagram_post_prompt.md:14` încă „forma din brief (Demonstrație / Analiză / Răspuns)” |
| C2 | profil „le cere ea” vs „brief-ul include” | **REZOLVAT în mare** | `CLAUDE.md:49` „brief-ul o poate include doar dacă ea a cerut-o”; `director_marketing.md:115` „DA, ceruta explicit de Andreea”. **Rămășiță:** `GRESELI:23` (regula 17) „decât dacă le cere explicit sau brief-ul le include clar” e mai larg decât profilul `:49` și `CLAUDE.md:49`; prompturile/fișele/`verificare.md:19` zic „brief-ul le cere explicit” (compatibil) |
| C3 | al doilea aviz al directorului | **REZOLVAT** | `director_marketing.md:23` „Nu dai un al doilea aviz: avizul final = verdictul `paznic-reguli`”; `director-marketing.md:10`; `CLAUDE.md:136`, `GRESELI:17`, `orchestrator.md:7` aliniate. Nicio ocurență activă de „aviz final DUPĂ paznic” |
| C4 | ElevenLabs în lista de întrebări | **REZOLVAT în mare** | `GRESELI:11` include „acordul pentru generare (ElevenLabs …)”. **Rămășiță:** `orchestrator.md:9` rămâne listă închisă („Doar: alegerea ideii, tip neclar, format neclar, sens imposibil”) fără ElevenLabs, deși `orchestrator.md:25` o cere |
| C5 | când rulează `verificator-fapte` | **REZOLVAT** | `orchestrator.md:22` „doar la MIXT sau la cererea ei (C5)”; `CLAUDE.md:136`, `verificare.md:137` aliniate |
| C6 | „directorul o întreabă” | **REZOLVAT** | toate cele 6 locuri → „orchestratorul o întreabă” (`content_strategy.md:20`, `brand.md:27`, `agent-postare.md:23`, `director_marketing.md:87`, `instagram_stories_prompt.md:41`). **Rămășiță mică:** `director_marketing.md:18` „intrebi/verifici in `preferinte.md`” (neclar cine e întrebat; vezi K1) |
| C7 | auditor pe lot | **NEREZOLVAT** (rămășițe) | vezi K2: `CLAUDE.md:104` spune lot, `CLAUDE.md:139`, `orchestrator.md:17,26`, `auditor-reguli.md:3,23`, `plan_continut.md:31` spun per modificare |
| C8 | `plan_continut.md` contradicții | **PARȚIAL** | rezolvate: `:20` BLOCANT dispărut, `:22` marcat REZOLVAT A2. Rămase: K3 (`:1/:14/:16` vs `:49`, `:42`, `:77`, `:3`) |
| C9 | `agent-postare.md` vs F4 | **REZOLVAT** | `agent-postare.md:10` „promptul de poza il scrii tu … nu pornesti alt agent; F4” |
| C10 | `paznic-reguli.md` „o singură dată” | **REZOLVAT** | `paznic-reguli.md:10` „o singura trecere … reverifici O data; a doua picare = BLOCANT” |
| C11 | salvare vs o singură acțiune | **REZOLVAT** | `instagram_carousel_prompt.md:58-59` „salvarea apare doar daca e actiunea principala din brief (o singura actiune)” |
| C12 | retro lipsă din citirea directorului/arbore | **REZOLVAT** | `director-marketing.md:9` (fișa) citește ultimul fișier din `retro/`; `CLAUDE.md:188` arborele listează `retro/`; `limba_romana_beauty.md` în arbore (`CLAUDE.md:156`). Notă: promptul `director_marketing.md:11-14` nu listează `retro/` (fișa o acoperă) |
| C13 | banner `preferinte.md` nemarcat | **PARȚIAL** | marcaje inline adăugate (`:38,50,52,53,54,68,73,267,…`). Rămas nemarcat: bannerul `:10` (regula 6 „o singură întrebare scurtă, apoi execută” vs `GRESELI:11`), `:143` („agentul/orchestratorul … o întreabă”), `:224` (`plan_istoric.md`, mutat) |
| C14 | mici | **PARȚIAL** | rezolvat: `unelte.md:16` („melodie propusă … [DE APROBAT]”). Rămas: `director_marketing.md:90` lista „Obligatorii” (11 câmpuri) nu include TIP/SURSE, deși `:3` și `:113` cer TIP în fiecare brief; `corector-logica.md:45-48` două vocabulare de verdict; `tone_of_voice.md:59-60` exemple cu experiența ei vs `:69` (vezi M4); `evaluator-romana.md:22` la MIXT nu spune ce face pe partea educațională |

---

## 3. Efectele noilor schimbări din 13.10 (text final citit)

| Schimbare | Verdict | Detalii |
|---|---|---|
| Rolul lui `preferinte.md` scris la început (`:19`) | **CLAR în sine, dar creează K1** | propoziția e coerentă cu `CLAUDE.md:159`; problema e cu prompturile (K1). Nu se mai citește la fiecare cerere, deci deciziile recente nepropagate (A13) nu sunt văzute de executanți; auditorul le acoperă |
| Clauza „NU se citește” în fișe | **11 fișe, nu 12/14** | `agent-poza/-postare/-carusel/-reels/-stories`, `verificator`, `corector-logica`, `verificator-fapte`, `verificator-imagini`, `research`, `director-marketing` = 11 (grep). `preferinte.md:351` spune „12 fișe”; `CLAUDE.md:121` „aceeași clauză în cele 14 fișe, cu variante minore” — `auditor-reguli` (citește TOT, corect), `paznic-reguli` și `evaluator-romana` (fără `preferinte`) au variante diferite. Diferență numerică de corectat, nu conflict |
| `orchestrator.md` complet | **REZOLVAT în mare** | acoperă rutare, flux simplu, cine întreabă, conflicte la începutul mesajului, evidență, retro, nume rapoarte, executanți doar la cerere, `verificator-imagini`, `research`, auditor. Goluri mici: (a) nu spune că orchestratorul adaugă rândul „draft” în `log.md` după livrare (prompturile spun asta; `orchestrator.md:11` acoperă doar „publicat”); (b) lista „Doar” de la `:9` fără ElevenLabs (C4); (c) K2 (`:17,26`) |
| `outputs/arhiva/`, `_verificari/` | **Trimiteri OK, arbore incomplet** | `CLAUDE.md:180-190` (arborele) nu listează `outputs/arhiva/`, `outputs/idei_in_asteptare.md` (apare doar la `:203`) și subfolderele `_verificari/`; `outputs/briefuri/` e descris „brief-urile directorului” (corect pentru cele noi, 2 au rămas). Corectură: o linie pentru `arhiva/` și `_verificari/` |
| Mutarea a 151 de fișiere | **Nicio cale ruptă în fișierele ACTIVE de reguli** | am verificat prin glob existența: `rapoarte/2026-09-29-instagram-30zile.md`, `…-plan-crestere-instagram.md`, `…-tiktok-28zile.md`, `…10-06-concluzie-analiza-6-zone.md`, `…10-06-conturi-referinta-ipoteze.md`, `…10-07-masuratori.md`, `…2026-09-29-content-strategy-statistici-arhiva.md`, `carusele/2026-10-05-calendar-sephora-prompturi-coperta.md`, `carusele/2026-10-13-primer-educational.md`, `briefuri/2026-10-09-trusa…`, `briefuri/2026-09-30-test-limba…`, `arhiva/briefuri/2026-10-02-obiectie-prea-scump.md`, `…2026-09-25-item-5.md`, `…2026-09-27-item-5a-sprancene.md`, `arhiva/rapoarte/2026-10-02-audit-piloni.md`, `planuri/INDEX.md` + cele 4 arhive de plan. Toate există. `plan_istoric.md`: doar în jurnalul `preferinte.md:224` (istoric, necontrolat). Conținutul fișierelor mutate și al celor 14 rapoarte modificate: **necitit** (vezi §0) |

---

## 4. Rămășițe, divergențe minore, învechite (pentru curățenie, nu pentru decizie)

- **M1 (C2).** `GRESELI:23` „sau brief-ul le include clar” vs `CLAUDE.md:49` / profil `:49`: strânge la „decât dacă le cere ea”.
- **M2.** `verificare.md:43`: „Întrebarea de final și fraza de trimitere … rămân doar la postarea cu o poză / caption lung” poate fi citită ca „caruselul nu are întrebare finală”, deși `tone_of_voice.md:39` o pune pe ultimul slide; fraza de trimitere e opțională peste tot (`:118`). Claritate.
- **M3.** `/lifestyleshot`: `reguli_imagini.md:52` și `unelte.md:12` îl permit fără prompt scris, dar `identitate_vizuala.md:53-54` („fără excepție la slide-urile cu produse”) și `verificare.md:101` („Fiecare imagine cu produse e un prompt complet”) nu menționează exceptia. Câștigă `reguli_imagini.md` (la imagini). Corectură: o propoziție în cele două.
- **M4.** `tone_of_voice.md:59-60`: rândurile „Înainte să faci X” și „Toată lumea spune X” sunt permise la EDUCAȚIONAL (`:69`), dar exemplele folosesc experiența ei („Eu o pun doar pe frunte”); rândul `:59` are nota „NU la educațional pur”, `:60` nu. Alege exemple neutre sau nota la ambele.
- **M5.** `content_strategy.md:88` („carusel cu poze reale/prompturi”) și `:161` („Dovada vizuală = poze/capturi reale ale ei”) vs `reguli_imagini.md:10` („Poze reale cu fața ei nu se introduc”) și profil §7. Învechit în literă (capturile de rezultate sunt altceva); clarificare: „capturi”, nu „poze reale cu fața”.
- **M6.** `CLAUDE.md:136`: propoziția ruptă „nu se rula in 12 trecere” (sensul e în `GRESELI:14`); `CLAUDE.md:140` (locul unic pentru „Citire integrală + dovadă”) conține doar „fiecare citește integral CLAUDE.md, verificare.md și fișa lui” — nu textul din fișe (lista citite, „verificare incompletă”); „la diferență câștigă acest fișier” nu are ce să câștige. Propunere: textul complet o dată în `CLAUDE.md`, în fișe 2 rânduri + trimitere.
- **M7.** `instagram_post_prompt.md:14` „Analiză” la educațional (C1). `director_marketing.md:18` „intrebi/verifici” (cine?). `director_marketing.md:90` lista „Obligatorii” fără TIP/SURSE (C14).
- **M8.** Cine scrie în `preferinte.md`: prompturile `instagram_post_prompt.md:112`, `instagram_carousel_prompt.md:160`, `instagram_reels_prompt.md:103`, `instagram_stories_prompt.md:125` pun executantul să adauge rândul; `CLAUDE.md:104` pasul 10 și `orchestrator.md:17` pun notarea la orchestrator. Câștigă `CLAUDE.md:104`.
- **M9.** Nume rapoarte: `orchestrator.md:32` dă convenția `<continut>.<verificator>.md`; `director_marketing.md:23` enumeră `.review.md` (nicio fișă nu produce `.review`); `verificator.md`, `evaluator-romana.md` nu spun cum numesc fișierul; `paznic-reguli.md:29` `.paznic.md` ✓, `corector-logica` `.logica.md` ✓, `verificator-fapte` `.fapte.md` ✓, `verificator-imagini` `.imagini.md` ✓. Completare: numele pentru `verificator` și `evaluator-romana`.
- **M10.** `identitate_vizuala.md:27` etichetează decizia luminii „A6”, dar A6 în `preferinte.md:311` e despre tonurile de machiaj (decizia luminii, `:313`, n-are cod). Trimitere greșită.
- **M11.** `haine_folosite.md:23`: „`[DE APROBAT]`” rămas la rândul 07.10 (marcaj scos de la păreri). `instagram_photo_prompt.md:88` „paleta de bază crem/neutru” vs `identitate_vizuala.md:44` „nude, roz pudrat, piersică” (ambele „direcție”, fără conflict real).
- **M12.** `outputs/idei_in_asteptare.md` — antetul `:3` acoperă `[DE APROBAT]` și „scop = PR”. Rămân nemarcate: `:10` „Relax time (în citire finală)”; `:13` „poze după 1h/6h doar dacă le face ea real” vs `reguli_imagini.md:11` (Andreea nu face poze noi); `:32` „scopul contului rămâne PR” (acoperit de antet).
- **M13.** `outputs/` clutter: `outputs/PROPUNERE-arhivare-2026-10-13.md` (propunere executată); `outputs/rapoarte/` păstrează 6 rapoarte de audit din aceeași zi (acum 7 cu acesta), iar `director_marketing.md:14` îl trimite pe director la „rapoartele anterioare din `outputs/rapoarte/`”. Propunere: auditurile vechi în `outputs/arhiva/rapoarte/` sau excluse explicit din citirea directorului.
- **M14.** `outputs/retro/2026-10-13.md:7` („de decis: auditor pe fiecare modificare sau doar lot”) e acum decis (lot, `preferinte.md:343`); `orchestrator.md:29` îl face citire obligatorie pentru director → rândul e depășit. Istoric în `outputs/` — nu l-am modificat.
- **M15.** Trimiteri la numere de rând: `instagram_carousel_prompt.md:32` „blocul 380-385” din `knowledge/produse_incercate.md` (acum rândurile 382–385, încă valabil, fragil); jurnalul `preferinte.md` (intrări istorice) are mai multe „r.NN” care nu se mai pot urmări (neatins, jurnal).
- **M16.** Duble care pot diverge (identice acum): rutare + „pachet” în `/CLAUDE.md:21-24`, `prompts/README.md:33-37`, `content_agent/CLAUDE.md:38-43` (`CLAUDE.md:125` le numește „doar trimit”); paragraful bold „Dezvoltare, nu invenție” în ~16 locuri; clauza „Citire integrală” în 14 fișe cu 3 variante. Locuri unice propuse: rutare → `content_agent/CLAUDE.md`; „dezvoltare” → `CLAUDE.md:61` (fișele doar trimit); clauza → `CLAUDE.md` + 2 rânduri în fișe.

## 5. Goluri

- G-a. Nimeni nu e responsabil să propage o decizie din `preferinte.md` în fișierele active după ce agenții nu-l mai citesc (cade pe orchestrator, `CLAUDE.md:55`, și pe auditor). Nu e scris explicit în `orchestrator.md`.
- G-b. `orchestrator.md` nu spune că adaugă rândul „draft” după livrare (M-orchestrator, §3).
- G-c. `evaluator-romana.md:22` (etapa 2 la MIXT) nu spune ce face pe partea educațională; `verificator`/`evaluator` fără nume de fișier de raport (M9).

## 6. Trimiteri rupte (căi, secțiuni)

Nicio cale ruptă în fișierele ACTIVE de reguli (lista verificată în §3). Secțiunile citate există: „Prioritate la conflict”, „Selecția informațiilor după tipul de conținut”, „Echipa ca agenți separați”, „Caption IG”, „Hook-uri”, „Reguli de continut”, `reguli_imagini.md` §1/§2B/§5/§5b/§7, `verificare.md` §0/§5b-IG. `plan_istoric.md` apare doar în jurnalul `preferinte.md:224` (istoric, neatins). Numere de rând: M15.

## 7. Reguli verificate (✓/✗)

- ✗ Citirea `preferinte.md`: K1 (prompturi vs decizia 13.10)
- ✗ Protocol auditor pe lot: K2 (`CLAUDE.md:104` vs `:139`, `orchestrator.md`, fișa auditorului)
- ✗ Plan activ: K3 (`plan_continut.md` intern); ritmul loc unic ✓ (`content_strategy.md:11`)
- ✗ Cine scrie textul: K4 (postări personale); K5 (`verificator` vs `verificator-imagini`)
- ✓ GRESELI 1–4, 7–8, 10, 13–16: fără conflict nou
- ✓ GRESELI 5 (întrebări): ElevenLabs în excepții; rămășiță `orchestrator.md:9` (C4)
- ✓ GRESELI 6/16 (dezvoltare) și interdicția de a inventa: aceeași formulare în fișe, prompturi, `verificare.md:27`, `tone_of_voice.md:25`
- ✓ GRESELI 9, 11, 12 (flux, limită runde, paznic): `CLAUDE.md:136` = `GRESELI:17` = `orchestrator.md:7,21`; aviz unic (C3)
- ✓ GRESELI 17 / Pasul 0: tip → surse coerent; rămășiță de formulare M1
- ✓ Caption (carusel o frază, o poză 2–4, TikTok 1–2), hashtag max 5, emoji 2–3: `tone_of_voice.md` loc unic, prompturi aliniate
- ✓ Imagini la EDUCAȚIONAL (A7): `reguli_imagini.md:44-45`, fișe, `verificator-imagini.md:8`; M3, M5 mici
- ✓ Lumina nu mai e obligatoriu caldă (N1): `reguli_imagini.md:22`, prompturi, `identitate_vizuala.md:27,44`
- ✓ Comentariu fixat, Story, Threads, Canva, poza reală ca rezervă, „puteți inventa”, „pot fi inventate”, limită de cuvinte: scoase din fișierele active
- ✓ Prioritate la conflict (N8/A13): `CLAUDE.md:55` coerent cu `preferinte.md:13`
- ✓ Ordine unică de citire (E10): `CLAUDE.md:7` + 5 prompturi + `README.md:3` + `/CLAUDE.md:8`
- ✓ Profilul strategic: §8 educațional (N7) cu sursă; nicio contradicție nouă cu el, în afară de formularea M1
- ✓ Sursă și statut: modificările din 13.10 au sursă (Andreea + dată) în `preferinte.md:275-351`; lista „text concret al clauzei A12 formulat de orchestrator” confirmată de ea (`preferinte.md:341`)
- ✓ Trimiteri rupte către fișiere mutate: nicio cale ruptă în fișierele active
- Nu se aplică: verificarea conținutului din `outputs/` (interzis de fișa mea)
- **Verificare incompletă pe:** conținutul fișierelor mutate/actualizate din `outputs/`, `log.md`, `knowledge/*`. Toate fișierele de reguli: citite integral.

## 8. Numărătoare

| Categorie | Număr |
|---|---|
| Conflicte reale de anunțat (K1–K5) | 5 (3 noi sau neprinse până acum: K1, K3-parțial, K5; 2 rămășițe: K2=C7, K4=G10) |
| C1–C14 din raportul anterior | 9 REZOLVATE (C1, C2*, C3, C4*, C5, C6, C9, C10, C11, C12), 4 PARȚIAL/NEREZOLVAT (C7, C8, C13, C14) (* cu rămășiță mică) |
| Rămășițe/divergențe minore (M1–M16) | 16 |
| Trimiteri rupte (căi) | 0 în fișierele active; 1 fragilă (numere de rând) |
