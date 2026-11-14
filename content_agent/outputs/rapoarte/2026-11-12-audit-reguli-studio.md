# Audit reguli, lot «seria Studio» (12.11.2026), `auditor-reguli`, după aplicare (protocol, pasul 9)

**VERDICT: CONFLICTE.** 2 BLOCANT (cu domeniu limitat, vezi pct. 1 și 2), 9 probleme de aplicat, 4 observații.
**VERIFICARE INCOMPLETĂ** (vezi «Ce NU am citit»): nu dau CURAT.
Nu am modificat nicio regulă și n-am atins `outputs/` în afara acestui raport.
Raport anterior din aceeași zi: NU există (glob `outputs/rapoarte/*audit*2026-11*` = gol; pasul 3 al protocolului, căutarea pe lot înainte de aplicare, nu a lăsat raport). Toate punctele sunt deci NOU; nu pot marca REZOLVAT/PARȚIAL. Notă de ordine: intrarea din `preferinte.md` (rd. 650) a fost scrisă înaintea acestui audit, deși protocolul pune notarea (pasul 10) după verificare (pasul 9).

Notă de citare: `CLAUDE.md` = `content_agent/CLAUDE.md`; `studio` = `content_agent/prompts/studio_campanie.md`; rândurile sunt cele din citirea de azi.

---

## A. Cele 4 puncte cerute

### (1) Excepția «Studio» vs «să nu arate ca reclamă» vs «imagini cu produse reale doar la EXPERIENȚĂ/MIXT»

**(1a) «Nu ca reclamă»: excepția e aplicată corect unde există regula.** Profilul §7 (rd. 44) și §9 (rd. 59) au excepția cu trimitere la `studio`; `identitate_vizuala.md` pct. 5 (rd. 27) la fel. Câștigă profilul (prioritate), iar `studio` rd. 7 e în acord cu el («DOAR la vizual»). ✓
- Trimitere inexactă: `studio` rd. 7 citează `reguli_imagini.md` ca loc al regulii «să nu arate ca reclamă»; în `reguli_imagini.md` cuvântul «reclamă» nu apare deloc (nu e nimic de exceptat acolo). Corectură: scos `reguli_imagini.md` din lista de la `studio` rd. 7, sau pus acolo o trimitere reală (vezi pct. 5).
- Neclar pentru pct. 5 din `identitate_vizuala.md` (rd. 27–28): excepția stă în fața unui articol care conține și «Fără produse plutind în aer» și «realism, nu aspect de reclamă retușată» (rd. 32). Nu se vede dacă excepția acoperă și interdicția produselor plutind (estetici ca «Cinematic Product Photography»). Propunere: o frază în `identitate_vizuala.md` pct. 5: «excepția Studio acoperă tot punctul 5, inclusiv produse plutind, dacă conceptul o cere; rămân obligatorii pct. 6–7 (realism al pielii, trăsăturile feței)».

**(1b) «Imagini cu produse reale doar la EXPERIENȚĂ/MIXT»: excepția e pusă într-un singur loc, iar copiile au rămas neactualizate.**
- Pusă doar în `reguli_imagini.md` rd. 52, ca paranteză în §5b, secțiune intitulată «La EDUCAȚIONAL» și care continuă cu «Imaginile cu produse/obiecte sunt generice … fără poză de referință de produs». Citit pe rând, paragraful se contrazice pe sine (excepția Studio, apoi «generice, fără poză de referință»).
- Rămase fără excepție Studio (aceeași regulă, copii care vor diverge):
  - `CLAUDE.md` rd. 126 (tabelul «Loc unic»): «Imagini cu produse reale doar la EXPERIENTA/MIXT (exceptie: «X vs Y» …)»;
  - `identitate_vizuala.md` rd. 62: «se aplică doar la EXPERIENȚĂ/MIXT; la EDUCAȚIONAL … generice»;
  - `verificare.md` rd. 175: «Doar la tipul EXPERIENTA/MIXT … La EDUCATIONAL … generice»;
  - `.claude/agents/agent-carusel.md` rd. 60 (regula 26) și `prompts/instagram_carousel_prompt.md` rd. 98;
  - `.claude/agents/verificator-imagini.md` rd. 29 (regula 1: la EDUCAȚIONAL «nu compari cu poze reale»).
  Prioritate: `reguli_imagini.md` câștigă la imagini, dar nimeni nu spune ce se aplică la STUDIO în aceste fișe. `agent-carusel` și `verificator-imagini` sunt chiar agenții pe care Studio îi folosește (pașii 04 și final).
- Corectură (după aprobare): un singur loc, `reguli_imagini.md` (secțiune nouă «5c. Seria Studio»), iar celelalte copii primesc doar «(+ Studio, vezi `reguli_imagini.md` §5c)». Nu mai multe parafraze.

**(1c) Tensiune cu decizia ei din 12.11 pentru planul următor** (`preferinte.md` rd. 646): «numele produselor doar pe ambalaj, nu în textul postării». `studio` rd. 10/13 și `verificare.md` rd. 52 / §5b-IG (rd. 192: prima frază din caption cu produsele) cer denumirea exactă, dar nu spun dacă produsul se numește în caption. Propunere: `studio` să spună explicit unde apare numele (doar ambalaj, conform rd. 646, sau și în caption). Decide Andreea; de aici scoase din BLOCANT, e doar neclar.

**(1d) Fără poză, «se cere poza de la Andreea» (`studio` rd. 11) vs regulile existente.**
- `identitate_vizuala.md` rd. 59 și 67 și `verificare.md` rd. 175: lipsește produsul → «alegi alt produs sau alt unghi, fără să o întrebi».
- `reguli_imagini.md` rd. 11: «Andreea nu face poze noi».
- GRESELI 5 (rd. 11): nu-i pui întrebări de fapt (cererea unei poze nu e în lista de excepții); GRESELI 18 (rd. 24) permite cererea doar după căutare în `log.md`, `outputs/rapoarte/` și capturile salvate.
- `preferinte.md` rd. 646 (12.11): pozele/capturile paginii de produs «le trimite ea sau le propune echipa și ea confirmă». Asta e decizia cea mai nouă și susține cererea de poză, dar nu a fost scrisă ca excepție în regulile de mai sus.
- Corectură: în `studio` rd. 11, «se cere poza» devine «după căutarea din GRESELI 18 (`knowledge/poze/`, `log.md`, capturi), orchestratorul cere o captură a paginii de produs, nu o fotografie nouă»; iar în `identitate_vizuala.md` rd. 59/67 și `verificare.md` rd. 175 se adaugă «(excepție Studio: se cere poza, `studio` rd. 11)». Nu e BLOCANT: prioritatea (Andreea 12.11, rd. 646 › restul) rezolvă, dar textele vechi trebuie actualizate (`CLAUDE.md` rd. 56: la aplicarea unei decizii recente se actualizează și textul vechi).

### (2) Tipul STUDIO în «Selecția informațiilor după tipul de conținut» (Pasul 0 / Fișa de surse)

**LIPSEȘTE.** `CLAUDE.md` rd. 46–52 definește Pasul 0 cu trei tipuri (EXPERIENȚĂ, EDUCAȚIONAL, MIXT) + punctul 6 «X vs Y». Nu există STUDIO. `studio` rd. 6 îl numește «tip NOU de conținut», dar nu spune ce `TIP:` se scrie în Fișa de surse. Efectul, în lanț:
- `agent-carusel` rd. 16 (resp. 1), `agent-postare`, `agent-poza`, `director_marketing.md` (câmpul «TIP DE CONTINUT», rd. 114), `verificare.md` §0 rd. 18 («Tipul e corect (EXPERIENȚĂ / EDUCAȚIONAL / MIXT)»), `paznic-reguli` rd. 39/40, `verificator-fapte` rd. 15 și rd. 28 cer unul din trei tipuri.
- Dacă agentul scrie **EXPERIENȚĂ**: notele ei devin sursă principală, deci contrazice `studio` rd. 12 («părerile ei NU intră»).
- Dacă scrie **EDUCAȚIONAL**: notele nu se citesc și imaginile sunt generice (CLAUDE.md pct. 6, `verificare.md` rd. 175), deci contrazice `studio` rd. 11 (produse reale cu poză de referință); iar `creative-director.md` rd. 7 (citește `produse_incercate.md` «doar produsele, ingredientele și descrierile paginilor») nu are acoperire în `CLAUDE.md`, unde excepția de citire există doar la «X vs Y».
- Dacă scrie **TIP: NECLAR**: orchestratorul o întreabă pe Andreea la fiecare campanie (GRESELI 17), exact ce ea nu vrea (GRESELI 5).
- `tone_of_voice.md` rd. 9 (persoana I doar la EXPERIENȚĂ/MIXT; fără «eu» la EDUCAȚIONAL) și rd. 79 (lista hook-urilor permise la EDUCAȚIONAL): Studio nu spune care se aplică. `studio` rd. 13 cere «prietenă care povestește», `studio` rd. 12 exclude părerile ei: cum povestește fără «eu»? Nedefinit.
- `REGULI-COMUNE.md` §1 (rd. 7, 10–11): excepția permanentă a experiențelor propuse se aplică «la EXPERIENȚĂ, MIXT și postări personale»; Studio nu e menționat. Implicit nu se aplică (ca la EDUCAȚIONAL), dar nu e scris.
- Corectură propusă (`CLAUDE.md`, «Selecția informațiilor», punct nou 7): «**STUDIO** (seria din `prompts/studio_campanie.md`): sursele = brief-ul + `studio` + denumirile și poza produsului (`knowledge/poze/`, `produse_incercate.md` DOAR numele, listele de ingrediente și descrierile paginilor, ca la punctul 6) + `research` cu URL; notele și părerile ei EXCLUSE (decât dacă cere ea); fără «eu»/experiență (ca la EDUCAȚIONAL); imaginile cu produse reale permise (poza ei = referință); hook-urile ca la EDUCAȚIONAL; fără experiențe propuse.» Apoi, după aprobare: pointer «+ STUDIO» în `verificare.md` §0, tabelul «Loc unic» (rd. 123), `REGULI-COMUNE.md` §1 (rd. 10: «la EDUCAȚIONAL și STUDIO nimic inventat»), fișele `agent-carusel`, `paznic-reguli`, `verificator-fapte`, `verificator-imagini`, `director_marketing.md`, `tone_of_voice.md` (rd. 9, 79).

### (3) Fluxul din `studio` vs «Echipa ca agenți separați»

**BLOCANT-lite pentru implementare, vezi pct. 2 de mai jos.** Constatări:
- **Doi agenți scriu aceleași prompturi de imagine.** `visual-designer.md` rd. 10, 13–16: «art direction și prompturi complete de imagine, un paragraf pe slide». `agent-carusel.md` rd. 20 (resp. 5) și rd. 56–63, plus `instagram_carousel_prompt.md` rd. 77–85 («Descrierea imaginii, gata de copy-paste»): scrie promptul fiecărui slide și îl obligă la `reguli_imagini.md` §2B, 4:5, «o singură imagine». Aceeași sarcină, instrucțiuni diferite (fișa auditorului, secțiunea 2, pct. 9).
- **Ordine circulară pe text.** `studio` rd. 21: pasul 03 (visual-designer, prompt cu text) vine ÎNAINTEA pasului 04 (agent-carusel, care scrie textul). `visual-designer.md` rd. 15 pune «[TEXT de la agent-carusel]». Cine îl completează în prompt, la sfârșit? Nedefinit (și textul trebuie să treacă prin evaluator-romana înainte de imagini, GRESELI 13/14).
- **Locul fișierului.** `studio` rd. 22: `outputs/studio/AAAA-LL-ZZ-nume-campanie.md`; `agent-carusel.md` rd. 96 (ieșire): `outputs/carusele/…`. În `outputs/studio/` ajung deja 3 fișiere (concepte, art-direction, campanie), iar paznicul (rd. 48, pct. 14) cere «un singur fișier de conținut actual». Nu e stabilit care e fișierul de conținut verificat.
- **Pași din fluxul simplu nelistați în `studio`:** minimum 5 hook-uri + alegerea lui de către `director-marketing` (aici directorul apare doar cu «loc în plan, ritm, aviz, măsurare»), citirea orchestratorului ca cititor nou, testul de înțelegere (limba_romana 4c / orchestrator 3b), etapele evaluatorului. «Verificări ca la carusele» le acoperă implicit, dar prima propoziție de flux nu le spune; propun o linie «hook-uri, aviz, citire, test de înțelegere: ca la carusel».
- **«Ideea vine din planul aprobat» (CLAUDE.md rd. 59–61; `agent-carusel.md` rd. 35 regula 7):** Studio spune corect «doar din planul aprobat, după 17.11» (rd. 17), dar succesiunea «Andreea alege conceptul» → «loc în plan» → «agent-carusel cere item din plan activ» nu e scrisă. Cine pune itemul în plan înaintea lui visual-designer? (Concepte sunt propuse la cerere, rd. 18; planul se aprobă doar de ea.)
- **Lista agenților lipsește.** `CLAUDE.md` rd. 144 enumeră rolurile din `.claude/agents/` și nu conține `creative-director` și `visual-designer`; rd. 144 spune și că executanții trimit la «fișierul lor din `prompts/`» (aici: `studio_campanie.md`, care nu e prompt de agent, ci regulile seriei; acceptabil, dar neprecizat). Rd. 26 («Cinci tipuri de continut», tabel) nu are Studio; arborele de la rd. 154–204 nu conține `prompts/studio_campanie.md` și nici `outputs/studio/`. `prompts/README.md` și `orchestrator.md` rd. 6 (lista de rutare) nu au Studio (acceptabil, trimit la CLAUDE.md, dar README promite «poză / postare / reel / carusel / stories»).
- **Limita de ~9 apeluri/postare** (`CLAUDE.md` rd. 146) și «o trecere + O reverificare pe agent»: Studio adaugă `research`, `creative-director`, `visual-designer` (≥12 apeluri). Nu e conflict de text, dar limita nu e actualizată; propun «Studio: limita nu se aplică la pașii 01–03, care nu sunt verificări».
- **Rutarea pe cuvântul «studio».** `CLAUDE.md` rd. 38 rutează «campanie»/«studio»/«concept creativ». «TikTok Studio» apare constant în cererile cu statistici (`STARE.md`, `log.md`: «capturi TikTok Studio»), care sunt rutate la director («raport»/statistici). Risc real de rutare greșită. Propunere: rutare pe «seria Studio», «campanie creativă», «concept creativ», nu pe «studio» singur; la ambiguitate, se întreabă (regula existentă pentru cerere ambiguă). Prioritate explicită când cererea numește și «carusel» («carusel campanie Dior»): Studio.

### (4) Fișele noi vs ordinea unică de citire

`creative-director.md` și `visual-designer.md` NU respectă ordinea unică (`CLAUDE.md` rd. 7; `REGULI-COMUNE.md` §4):
- Prima linie are forma «GRESELI, REGULI-COMUNE, `studio` și această fișă», dar lipsește structura obligatorie «apoi documentele din lista de la «4. Intrările și ieșirile» … La diferență câștigă fișierul-sursă» și lipsesc secțiunile «4. Intrările și ieșirile» și «6. Validarea» (au doar «Rolul / Reguli / Livrare»).
- **Profilul strategic lipsește din lista ambelor fișe**, deși `CLAUDE.md` rd. 54 spune «Toți agenții îl citesc înainte de orice sarcină» (și toate celelalte fișe îl au, la ordinea 4). Aici contează în plus: profilul are excepția Studio la vizual.
- Lipsesc secțiunile din `CLAUDE.md` «Reguli de conținut» și «Echipa ca agenți separați» (regula 3 din `REGULI-COMUNE.md` §4: «nicio regulă nu se ignoră doar pentru că documentul ei nu e pe lista ta»; fișele celorlalți agenți le au pe listă).
- `visual-designer` nu citește `identitate_vizuala.md` (blocul de fidelitate a feței, regulile de compoziție, paleta ca direcție) și nici `tone_of_voice.md`; `creative-director` nu citește `tone_of_voice.md` (regula 5: «vocea postării va fi a Andreei») și nici `identitate_vizuala.md`/`reguli_imagini.md`.
- Validarea (`REGULI-COMUNE.md` §4): «lista fișierelor citite integral, ce NU ai citit, «verificare incompletă», NEVERIFICAT» (și GRESELI 24) lipsește; fișele cer doar lista «Reguli verificate» ✓/✗.
- Nu spun «Nu faci git, nu publici», «nu pui întrebări Andreei» (GRESELI 5; doar orchestratorul), «comunici doar prin fișiere», «nu alegi între două reguli» (au doar «marchezi BLOCANT dacă două reguli se bat»). Absența e acoperită parțial de REGULI-COMUNE, dar celelalte fișe le repetă.
- `creative-director.md` rd. 7: «apoi `knowledge/produse_incercate.md` (doar produsele, ingredientele și descrierile paginilor, NU părerile ei)». Fișierul amestecă produsele cu notele ei, iar excepția de citire parțială există în `CLAUDE.md` doar la «X vs Y» (vezi pct. (2)); `REGULI-COMUNE.md` §4: la EDUCAȚIONAL nu citești notele ei.
- `creative-director.md` rd. 10 și 19 spun «produse REALE **ale Andreei**»; `studio` rd. 10 și fluxul 01 (rd. 21: `research` «descoperă produse/lansări reale») cer doar produse reale (orice marcă). Contradicție de domeniu: produs al ei sau produs real oarecare? Impact: `verificare.md` rd. 174 («Produsele din imagini sunt produsele reale ale Andreei») și rd. 52/«Produse și PR» (PR marcat). Dacă produsul nu e al ei, nu există poză a ei și rd. 11 din `studio` cere poza.

Ordinea în sine (GRESELI → REGULI-COMUNE → fișă): respectată ca prim pas; restul lipsește (vezi mai sus).

---

## B. Lista numerotată a problemelor

**1. BLOCANT — CONFLICT REGULI: `studio` rd. 15 (regula 6: «Caption-ul se încheie cu o linie clară (ex. «Imagine generată cu AI, concept creativ»)») vs `tone_of_voice.md` rd. 35 («Carusel CU TEXT PE IMAGINI: o singura fraza … max 2-3 emoji») și rd. 38 (TikTok: «1-2 propozitii; intrebarea finala INTRA in ele»).**
- Citate: cele de mai sus; plus `studio` rd. 13 (rd. «întrebare la final conform regulii»). Locul unic al lungimii e `tone_of_voice.md` («Caption IG — regula unică»; `CLAUDE.md` rd. 116).
- Efect: caption IG = frază unică + linie AI = 2 propoziții; `paznic-reguli` regula 23 (numără propozițiile) dă ✗, `auditor-copywriting` și `agent-carusel.md` rd. 46 (regula 16: «o singură frază») la fel; fluxul Studio pică la fiecare campanie.
- Prioritate: Andreea 12.11 («Imaginile AI sunt marcate corespunzător») cere marcare, dar nu a spus unde și în câte propoziții; `tone_of_voice.md` (restul lanțului) nu are excepție. Nu se poate rezolva în siguranță fără ea.
- Variante de decis (decide Andreea): (a) linia de marcare nu se numără la limita de propoziții (marcarea = etichetă, nu text de caption); (b) marcarea doar prin eticheta din aplicație + o formulă fixă în alt text; (c) Studio primește caption de 2 propoziții (a doua = marcarea). Corectura se scrie în `tone_of_voice.md` («Caption IG»), nu în `studio`.

**2. BLOCANT (doar pentru varianta «panoramă pe 3 panouri», opțională) — CONFLICT REGULI: `visual-designer.md` rd. 14 și `studio` rd. 6 (panoramă) vs `verificare.md` rd. 166 («4:5 pentru feed»), rd. 78 («o singura imagine, nu colaj, 4:5») / `agent-carusel.md` rd. 58 / `unelte.md` rd. 9 («un prompt = o cerere = o imagine») / `reguli_imagini.md` rd. 55 («Canva (nicăieri)»).**
- Panorama (exemplul: 3 imagini late 2000×667, fiecare cu 3 panouri) se taie în 3 slide-uri. Taierea nu e asignată: `unelte.md` rd. 11–12 acordă orchestratorului PIL doar pentru retușul unei litere și pentru decupajele de verificare; Canva e interzis; ChatGPT nu iese în 4:5 pe panouri. Nu e clar nici dacă 3 panouri într-o imagine = «colaj» sub regula «o singură imagine, nu colaj».
- Prioritate: nu se poate rezolva după ordinea lanțului (nu e decizie a ei, nu e în profil). Studio fără panoramă (slide-uri separate 4:5) nu e afectat.
- Corectură: decide Andreea dacă panorama se folosește; dacă da, se adaugă în `unelte.md` (PIL taie panoul, orchestratorul) și o excepție 4:5 în `reguli_imagini.md` §5c; `verificator-imagini.md` primește verificarea «cusăturii» (acum are doar regulile pe slide). Până atunci, `visual-designer.md` rd. 14 se restrânge la «fără panoramă, până la decizia ei».

**3. Excepția AI-marcată vs «nicio mențiune AI» (Andreea, 30.09) — text vechi neactualizat.**
- Nou: `studio` rd. 15 (marcare obligatorie). Vechi: `reguli_imagini.md` rd. 55 («Ce NU se mai face: Imagini AI cu mențiunea „ilustrație AI"»); `verificare.md` rd. 56 («fără mențiune „ilustrație AI” în postare sau alt text»); `content_strategy.md` rd. 162; `preferinte.md` rd. 139 («nicio mențiune … nicăieri în postare (nici în alt text)»).
- Prioritate: decizia ei din 12.11 e mai nouă decât cea din 30.09 și profilul (care o conține, rd. 44) câștigă la `reguli_imagini.md`; deci rezolvabil, nu BLOCANT. Dar `CLAUDE.md` rd. 56: la aplicarea unei decizii recente se actualizează și textul vechi, ca să nu rămână două versiuni.
- Corectură: la `reguli_imagini.md` §6 și `verificare.md` rd. 56 se adaugă «(excepție, Andreea 12.11: seria Studio se marchează, `studio` rd. 15)»; `content_strategy.md` rd. 162 la fel. Orchestratorul îi menționează Andreei că excepția anulează pentru Studio decizia din 30.09 (conflict real, deși decis de ea; `CLAUDE.md` rd. 56).
- NEVERIFICAT: existența etichetei de conținut AI în aplicațiile Instagram/TikTok (`studio` rd. 15 o presupune). Nu am putut confirma din fișiere.

**4. Tip STUDIO lipsă în Pasul 0** — vezi A(2). Fișiere: `CLAUDE.md` rd. 46–52, rd. 123; `verificare.md` rd. 18; fișele agenților. Câștigă `CLAUDE.md` (loc unic al Pasului 0). Corectura de acolo.

**5. Slide-uri 3–5 (`studio` rd. 6, `creative-director.md` rd. 22, `visual-designer.md` rd. 14) vs 4–8.** Citate: `CLAUDE.md` rd. 33 («carusel … 4-8 slide-uri»); `agent-carusel.md` rd. 50 (regula 18: «Doar carusel cu text pe imagini, 4–8 slide-uri»); `instagram_carousel_prompt.md` rd. 51; `tone_of_voice.md` rd. 35 («aici se aplică și ghidul de 4-8 slide-uri»). Un Studio de 3 slide-uri nu e carusel sub regulile existente și nici postare (are text pe imagini). Câștigă `CLAUDE.md`/prompt (loc unic al formatului) până la decizie. Corectură: în `CLAUDE.md` rd. 33, «(Studio: 3–5 slide-uri, `studio`)», sau Studio la 4–5. Nu e BLOCANT (nu se pierde nimic; dar agentul-carusel ar refuza 3).

**6. Doi executanți pe aceleași prompturi + ordine circulară pe text + loc de fișier** — vezi A(3). Fișiere: `studio` rd. 21–22; `agent-carusel.md` rd. 20, 56–63, 96; `visual-designer.md` rd. 13–15. Propunere (după aprobare): `studio` să stabilească un singur proprietar al prompturilor: **visual-designer** scrie art direction-ul și DOAR schema prompturilor (fără text); **agent-carusel** scrie textele și caption-ul și le trece în prompturi după ce directorul alege hook-ul și evaluatorul le verifică; cine finalizează fișierul `outputs/studio/…-campanie.md` (propun agent-carusel, ca la orice carusel) și o notă în `agent-carusel.md` că la Studio nu scrie el art direction-ul. Sau invers; decide Andreea/orchestratorul.

**7. Fișele noi nu respectă ordinea unică de citire** — vezi A(4). Corectură: ambele fișe în formatul standard («Citește întâi, integral: GRESELI, REGULI-COMUNE și această fișă; apoi lista de la «4. Intrările și ieșirile»…») cu profilul strategic, secțiunile din `CLAUDE.md`, `tone_of_voice.md` (la creative-director), `identitate_vizuala.md` (la visual-designer), «6. Validarea» cu lista fișierelor citite.

**8. «Produse reale» vs «produse ale Andreei»** (`creative-director.md` rd. 10, 19; `studio` rd. 10; fluxul 01 la `studio` rd. 21; `verificare.md` rd. 174). Propunere: în `studio`, una din două: (a) doar produse din `produse_incercate.md`/cu poză în `knowledge/poze/`; (b) orice produs real cu poză (primită, capturi de pagină), caz în care se scrie că nu se presupune PR/colaborare (profilul §3: «nu presupune colaborări/PR») și că postarea nu o prezintă ca testat de ea. Decide Andreea; fără asta, creative-director poate propune produse ale căror fotografii nu există.

**9. Sursă și statut** (fișa auditorului, secțiunea 2, pct. 7). `preferinte.md` rd. 650 spune că rd. 5 (fără wordmark/logo/slogan) și rd. 8 (1 postare/săptămână în probă) sunt «decizii ale orchestratorului, de confirmat de ea». În `studio` apar ca «Reguli (toate obligatorii)», fără marcaj «de confirmat»; la fel formularea marcării AI din rd. 6 (formula «Imagine generată cu AI, concept creativ» și «eticheta din aplicație» nu sunt ale ei; ea a spus doar «marcate corespunzător»). Corectură: marcaj «[DE CONFIRMAT de Andreea]» la rd. 5, 6 (formula), 8 până la «da».

**10. Dubluri care pot diverge.** Excepția Studio e scrisă în 6 locuri: `CLAUDE.md` rd. 38 și 136, profil rd. 44 și 59, `identitate_vizuala.md` rd. 27, `reguli_imagini.md` rd. 52, plus agenții. Profilul rd. 44 repetă o parte din reguli («vocea rămâne a ei, produse reale, fotografiile ei ca referință, imagini AI marcate»); în acord acum. Propunere: profilul și celelalte rămân doar pointer scurt; lista regulilor rămâne doar în `studio` (loc unic, cum deja anunță `CLAUDE.md` rd. 136). Exemplu: `CLAUDE.md` rd. 136 repetă și «1/saptamana in proba», care e doar în `studio` rd. 17.

**11. Ritm/experiment.** `studio` rd. 17 («1 postare Studio pe săptămână, în probă, după 17.11») vs `content_strategy.md` rd. 11 (loc unic al ritmului: 7/săptămână; Studio nu e menționat) și `director_marketing.md` rd. 76 (max 1–2 experimente per plan, limită aprobată 06.10; STARE/`log.md` au deja «Experiment 3»). Dacă Studio e «probă», e un experiment și intră în limita de 1–2 (director_marketing.md rd. 76); nu e scris. Corectură: o frază în `studio` rd. 17: «contează ca experiment al planului, conform `director_marketing.md`, regula experimentelor».

**12. Formulare posibil inversată în controlul de calitate.** `studio` rd. 25: «Ambalajul nu e prezentat ca reproducere fidelă?»; brief-ul (`knowledge/examples/2026-11-12-brief-beauty-creative-studio.md` rd. 8) cere să verifici că ambalajul E prezentat ca reproducere fidelă. În același timp `studio` rd. 11 cere forma/etichete neschimbate. Propunere: «Ambalajul e reprodus fidel față de poza de referință (nume mari exacte; scrisul mic listat separat, `reguli_imagini.md` §3)?» Dacă intenția era alta (ex. să nu se promită fidelitate pe scrisul mic), se scrie asta.

**13. Reminder în `-PENTRU-ANDREEA.md`.** `studio` rd. 15 pune în fișier «reminder să activeze eticheta de conținut AI»; `orchestrator.md` (secțiunea PENTRU-ANDREEA) cere format curat, «Fără note meta», cu memento-ul în mesaj, nu în fișier. Corectură: reminderul în «Pachet de postare» ca pas de postare (nu notă), sau în mesajul orchestratorului. Minor.

**14. `studio` rd. 3, «Părerile ei NU intră … (ca la EDUCAȚIONAL)»** în `studio` rd. 12 e acord cu regula 17. Dar «fapte din descrierile paginilor oficiale (conform mărcii, [O])» și «listele de ingrediente date de ea» sunt excepția din punctul 6 «X vs Y» ca să funcționeze; fără tipul STUDIO (pct. 4), citirea lor de către creative-director e fără bază. Rezolvat odată cu pct. 4.

**Observații (fără acțiune imediată).**
- O1. `studio` rd. 4 și GRESELI 22: caption nu repetă imaginile ✓ (rd. 14 cere asta).
- O2. Trimiterile din `studio` către fișiere (brief 12.11, exemplul Dior, raportul `2026-11-12-retentie-si-follow.md`) există ✓. `outputs/studio/` nu există încă (se creează la prima rulare; trebuie și în arborele din `CLAUDE.md`).
- O3. Excepția Studio nu intră în profil §8 (tipuri de conținut, rd. 48–56) și §1 (subiecte). Profilul e sursa de referință; Studio e un tip nou de postare, deci e de adăugat acolo, prin protocol, cu «da» de la ea.
- O4. `studio` rd. 17 «măsurată … 24h/48h»; `director_marketing.md` rd. 20: «rezultate la 48h, nu la ore». Compatibil dacă 24h e doar citire intermediară; nu e conflict.

---

## C. Fișiere citite integral
`GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `CLAUDE.md`; `orchestrator.md`; `verificare.md`; `unelte.md`; `context/instagram_brand_strategy_profile.md`; `context/identitate_vizuala.md`; `context/reguli_imagini.md`; `context/tone_of_voice.md`; `context/brand.md`; `context/content_strategy.md`; `prompts/studio_campanie.md`; `prompts/README.md`; `prompts/director_marketing.md`; `prompts/instagram_carousel_prompt.md`; `.claude/agents/auditor-reguli.md`; `creative-director.md`; `visual-designer.md`; `agent-carusel.md`; `director-marketing.md`; `paznic-reguli.md`; `research.md`; `verificator-imagini.md`; `verificator-fapte.md`; `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md`; `knowledge/examples/2026-11-12-exemplu-carusel-panoramic-dior-lip-glow/README.md`; `/home/user/SageBeauty/CLAUDE.md` (primit în context).
Citite parțial: `context/preferinte.md` (rd. 640–650 + căutări după «12.11», «Studio», «ilustrație AI»).

## Ce NU am citit (de aceea: VERIFICARE INCOMPLETĂ, fără CURAT)
- `.claude/agents/`: `agent-postare.md`, `agent-poza.md`, `agent-stories.md`, `agent-reels.md`, `verificator.md`, `corector-logica.md`, `evaluator-romana.md`, `auditor-copywriting.md` (doar grep după «EXPERIENȚĂ / EDUCAȚIONAL / MIXT»: `agent-poza` și `agent-postare` cer unul din trei tipuri; ceilalți nu).
- `prompts/`: `instagram_photo_prompt.md` (doar numărat), `instagram_post_prompt.md`, `instagram_stories_prompt.md`, `instagram_reels_prompt.md`.
- `context/`: `audience.md`, `limba_romana_beauty.md` (secțiunea «Verificarea ca editor nativ» și «Cuvinte de evitat», relevante pentru textele Studio), `hashtaguri.md`, `haine_folosite.md`, `plan_continut.md` (nu am confirmat că «după 17.11» corespunde planului), `preferinte.md` (citit parțial).
- `STARE.md`, `outputs/log.md`, rapoartele `research` pe produse (nu intră la audit, `outputs/`).
- Ce n-am putut confirma: existența etichetei AI în aplicații (pct. 3); dacă `knowledge/poze/` conține pozele produselor pentru care se vor cere concepte.
Efect: contradicții ale Studio cu fișele necitite (în special `evaluator-romana`, `auditor-copywriting`, `agent-postare`) pot exista și nu sunt raportate.

## Reguli verificate
- ✓ Prioritate la conflict (Andreea › profil › reguli_imagini › CLAUDE.md): aplicată la pct. 1, 2, 3 și la A(1d).
- ✗ Ordinea unică de citire pentru fișele noi: pct. 7.
- ✗ Pasul 0 acoperă toate tipurile: lipsește STUDIO (pct. 4).
- ✗ «Imagini cu produse reale doar la EXPERIENȚĂ/MIXT»: copii fără Studio (A(1b)).
- ✓ Excepția «nu ca reclamă» scoasă în profil §7/§9 și `identitate_vizuala.md` pct. 5; ✗ ambiguă la produse plutind (A(1a)).
- ✗ «Nicio mențiune AI» (30.09): neactualizat (pct. 3).
- ✗ Caption o singură frază / 1–2 propoziții TikTok vs linia AI (pct. 1, BLOCANT).
- ✗ 4:5, o singură imagine, fără Canva vs panoramă (pct. 2, BLOCANT doar pentru panoramă).
- ✗ Carusel 4–8 slide-uri vs Studio 3–5 (pct. 5).
- ✗ Aceeași sarcină, instrucțiuni diferite (prompturi de imagine: visual-designer vs agent-carusel; pct. 6).
- ✓ «Loc unic»: tabelul din `CLAUDE.md` rd. 136 trimite la `studio`; ✗ pointerii din rd. 126 și Pasul 0 (rd. 123) fără Studio.
- ✓ Trimiteri din `studio` la fișiere existente; ✗ `studio` rd. 7 citează `reguli_imagini.md` pentru o regulă care nu e acolo.
- ✓ Excepția permanentă a experiențelor propuse: nu se aplică la Studio (implicit; de scris, pct. 4).
- ✓ Fără Threads/Story/Canva/comentariu fixat în fișele noi.
- ✓ «Nu publici, nu faci git» pentru raportul meu; n-am modificat nicio regulă și n-am atins `outputs/` în afara acestui fișier.
- ✗ Sursă și statut: rd. 5, 6, 8 din `studio` sunt decizii ale orchestratorului, prezentate ca obligatorii (pct. 9).
- Nu se aplică (nu e despre reguli): «Dezvoltarea observațiilor» (REGULI-COMUNE §1, regula 9 din fișa mea).
