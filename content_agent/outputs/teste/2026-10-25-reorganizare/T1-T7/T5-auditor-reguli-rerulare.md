# Audit reguli — T5, rerulare 27.10.2026 (lot: reorganizarea citirii agenților, commit 861c5bc + 0032237)

Rulat de `auditor-reguli`, pe lot, la cererea orchestratorului. Nu am modificat nicio regulă. Nu am folosit rapoarte de test anterioare (am văzut doar numele fișierelor din `outputs/teste/`, nu le-am deschis).

## VERDICT: CONFLICTE (BLOCANT: 0; conflicte: 13; alte constatări: 12)

- Niciun BLOCANT: fiecare conflict de mai jos se poate rezolva după locul unic, după dată (CLAUDE.md:56, «Decizie recentă … peste orice text mai vechi») sau după regula specifică peste cea generală. Trei au nevoie de confirmarea Andreei înainte de corectură: C2, C8, C9. C2 devine BLOCANT dacă Andreea cere «pachet» cu poză cu text și orchestratorul nu are o decizie.
- Nu dau CURAT. Nu am putut confirma: (1) ce au schimbat concret cele două commit-uri (nu am diff; am citit starea fișierelor, nu istoricul); (2) sursa regulii B8 (paznic, «versiunea verificatorilor»), pentru că `preferinte.md` nu l-am parcurs; (3) dacă lista lotului primită e completă. Toate trei sunt NEVERIFICAT.

Convenție: FAPT = observat în text (citat + fișier:rând). IPOTEZĂ = interpretare a mea, marcată.

---

## A. CONFLICTE

### C1. Platformele au două «locuri unice» — FAPT
- Citate: `content_agent/CLAUDE.md:115` «Platforme (doar TikTok + Instagram feed) | `CLAUDE.md` (sectiunea „Ce faci”)» vs `CLAUDE.md:120` «Ce se inventează / platforme / public / citire integrală … | `REGULI-COMUNE.md`; fișele, prompturile și `CLAUDE.md` doar trimit acolo». `REGULI-COMUNE.md:3` «la orice diferență câștigă acest fișier»; `REGULI-COMUNE.md:16-17` («## 2. Platforme»). Fișele trimit la REGULI-COMUNE: `agent-reels.md:47`, `agent-stories.md:51`, `director-marketing.md:53`. Blocul «PLATFORME» e repetat în prompturi: `director_marketing.md:5-9`, `instagram_post_prompt.md:17-21`, `instagram_carousel_prompt.md:11-15`, `instagram_photo_prompt.md:19-22`.
- Conținutul e identic acum; divergă doar locul declarat.
- Câștigă: `REGULI-COMUNE.md` §2 (rândul 120 + REGULI-COMUNE:3).
- Corectură: `CLAUDE.md:115` → «`REGULI-COMUNE.md`, secțiunea 2». `CLAUDE.md:19-20` rămâne ca trimitere scurtă.

### C2. Poză cu text în «pachet»: două ordini incompatibile — FAPT (cazul e condiționat)
- Citate: `agent-poza.md:91` «Înaintea ta: `director-marketing` (plan, brief); la o poză singură cu text, `agent-postare` îți lasă în fișier «Text pe poză: …»» vs `agent-poza.md:92` «Ordinea la „pachet” (CLAUDE.md, „Rutare”): poza → postare → reel/carusel → stories» și `CLAUDE.md:40`. Regula textului: `agent-postare.md:54` (21), `agent-poza.md:33` (6).
- Într-un pachet cu poză cu text, nu se pot respecta ambele ordini.
- Câștigă după lanț: decizia din 22.10 (textul pe poză îl scrie `agent-postare`), mai nouă decât textul din Rutare (`CLAUDE.md:56`) → pentru poză cu text: postare → poză. IPOTEZĂ: nu am deschis `preferinte.md`, deci data 22.10 e luată din fișe.
- Corectură: `CLAUDE.md:40` («Rutare»), după ordinea pachetului: «(excepție: poză singură cu text scurt: textul îl scrie `agent-postare` înaintea `agent-poza`)». La fel în `agent-poza.md:92`. De confirmat cu Andreea.

### C3. Directorul: «Termeni ai ei» la ORICE brief vs Pasul 0 la EDUCAȚIONAL; câmpul nici nu e în șablon — FAPT
- Citate: `director-marketing.md:30` «Fiecare brief are linia «Termeni ai ei»»; `:80` «Brief: conține «Termeni ai ei», TIP DE CONTINUT …»; `:102` «Brief-ul are … «Termeni ai ei»». Contra: `REGULI-COMUNE.md:26` «la EDUCAȚIONAL notele ei nu se citesc … deci nu există termen al ei de păstrat»; `director-marketing.md:74` (knowledge doar ce permite TIPUL). Șablonul pe care fișa spune să-l urmeze «exact» (`director-marketing.md:14`): `prompts/director_marketing.md:90` («Obligatorii: Obiectiv, … SURSE FOLOSITE/EXCLUSE») și șablonul `:92-123` nu au câmpul «Termeni ai ei». Lista «Obligatorii» din `director-marketing.md:38` (3.10) nu-l are nici ea.
- Cei cinci executanți așteaptă linia «când există»: `agent-poza.md:60`, `agent-postare.md:62`, `agent-carusel.md:74`, `agent-reels.md:52`, `agent-stories.md:55`.
- Câștigă: `REGULI-COMUNE.md` §5 (domeniul) + `CLAUDE.md:48` (pct. 2, EDUCAȚIONAL).
- Corectură: `director-marketing.md:30,80,102` → «la EXPERIENȚĂ/MIXT». `prompts/director_marketing.md:90-116` → câmp «Termeni ai ei (doar EXPERIENȚĂ/MIXT)» în șablon și în «Obligatorii».

### C4. `verificator-fapte` (și parțial `paznic`): compară categoria cu notele ei necondiționat, dar nu are voie să citească notele la EDUCAȚIONAL — FAPT
- Citate: `verificator-fapte.md:28` «Compari numele ȘI cuvântul de categorie al fiecărui produs cu notele ei, rând cu rând … în TOT fișierul livrat»; `:40` «Un cuvânt de categorie care nu e în notele ei = defect (GRESIT)»; `:41` (3.7). Contra: `:33-34` «DOAR la EXPERIENȚĂ/MIXT citești `produse_incercate.md`»; «La EDUCAȚIONAL nu citești notele ei»; `REGULI-COMUNE.md:26` (domeniu: doar EXPERIENȚĂ/MIXT, la «X vs Y» doar numele și faptele din liste). `paznic-reguli.md:52` are un carve-out, dar propoziția «Un cuvânt de categorie care nu e în notele ei = ✗» e necondiționată, iar la «X vs Y» listele nu conțin categoria.
- Câștigă: `REGULI-COMUNE.md` §5, «Domeniu» (locul unic, `CLAUDE.md:125`).
- Corectură: `verificator-fapte.md:28,39-41` → prefix «La EXPERIENȚĂ/MIXT»; la EDUCAȚIONAL / «X vs Y»: nume vs liste/pagini, fără comparare de categorie cu notele. `paznic-reguli.md:52`: același prefix pe propoziția cu ✗.

### C5. Caption: «prima propoziție e hook-ul» vs «caption-ul nu repetă textul de pe imagine» — FAPT
- Citate: `agent-postare.md:43` «Prima propoziție e hook-ul, scrisă prima … Singurul rând vizibil înainte de „…mai mult”»; `instagram_post_prompt.md:55-56` «Prima propozitie e hook-ul». Contra: `agent-postare.md:48` (17) și `:54` (21: «Text pe poză: … hook scurt»); `tone_of_voice.md:41` «hook-ul … rămâne pe copertă … Se aplică doar când imaginile au text»; `GRESELI-CARE-NU-SE-REPETA.md:28` (22).
- Când poza are text, hook-ul e pe poză, iar caption-ul nu poate începe cu el. Fișa și promptul nu spun asta.
- Câștigă: `tone_of_voice.md:41` (locul unic al regulii 22).
- Corectură: `agent-postare.md:43` și `instagram_post_prompt.md:55` → adaugă «(când imaginea are text, hook-ul e pe imagine; caption-ul nu îl repetă, vezi Caption IG)».

### C6. Fraza de trimitere: «obligatorie» în prompt vs «opțională peste tot» — FAPT
- Citate: `instagram_post_prompt.md:11-14` «întrebarea + fraza de trimitere doar la postarea cu o poza / caption lung; la caption de o frază nu mai sunt obligatorii» (sugerează că la restul sunt obligatorii). Contra: `tone_of_voice.md:39` «fraza de trimitere e OPȚIONALĂ peste tot»; `instagram_post_prompt.md:96` «(optionala la postarile noi …)»; `agent-postare.md` §2 pct. 5 «(opțională)».
- Câștigă: `tone_of_voice.md:39` (locul unic, `CLAUDE.md:132`).
- Corectură: `instagram_post_prompt.md:11-14` → întrebarea doar la …; fraza de trimitere rămâne opțională.

### C7. `research` e și în fluxul obișnuit, și «pentru cazuri speciale» în același paragraf — FAPT
- Citate: `CLAUDE.md:145` «(la EDUCATIONAL/MIXT: `research` ruleaza inainte de scris; …» vs același rând: «`director-marketing` …, `verificator`, `auditor-reguli` și `research` raman pentru planul saptamanii, cazuri speciale sau cand cere Andreea». Contra: `GRESELI-CARE-NU-SE-REPETA.md:17` (regula 11: «EDUCAȚIONAL/MIXT: `research` înainte de scris»); `orchestrator.md:27`.
- Câștigă: GRESELI 11 și prima jumătate a rândului 145 (research e rutină la EDUCAȚIONAL/MIXT).
- Corectură: `CLAUDE.md:145` → scoate `research` din lista «cazuri speciale» sau scrie «`research` (în afara EDUCAȚIONAL/MIXT)».

### C8. Text modificat după `paznic-reguli`, ajuns la Andreea fără trecere de paznic — FAPT (lacună) + decizie de confirmat
- Citate: `GRESELI-CARE-NU-SE-REPETA.md:18` «Inainte sa-i dai Andreei orice, rulezi `paznic-reguli` (o singura trecere). Nu trimiti nimic cu ✗ nerezolvat.»; `paznic-reguli.md:14` «ultimul control de reguli». Contra: `CLAUDE.md:145` (paznic → `auditor-copywriting`; «dupa ce aplici doar sugestiile alese de ea, NU il mai rulezi a doua oara») și `orchestrator.md:10` «prompturile i se dau imediat după decizia ei».
- Sugestiile alese și aplicate de executant modifică textul după paznic. Nimeni nu mai verifică acele propoziții, iar prompturile merg la Andreea.
- Câștigă după dată: `orchestrator.md:10` (23.10, explicit), față de GRESELI 12 (12.10). Totuși GRESELI 12 e regulă de top a ei.
- Corectură propusă (alege Andreea): fie excepție scrisă în GRESELI 12 («sugestiile auditorului aplicate după paznic nu mai trec prin paznic»), fie o trecere mecanică (grep) doar pe propozițiile modificate. Fișiere: `GRESELI-CARE-NU-SE-REPETA.md:18`, `orchestrator.md:10`, `paznic-reguli.md:14`.

### C9. Lista întrebărilor permise: «doar» vs excepția din 4c(d) — FAPT
- Citate: `GRESELI-CARE-NU-SE-REPETA.md:11` (regula 5, lista excepțiilor); `orchestrator.md:12` «Singurul care o întreabă pe Andreea. Doar: alegerea ideii, planul nou …, acord pentru generare, aprobarea unei experiențe PROPUSE»; `prompts/README.md:45` «te intreaba doar daca tipul … neclar, pentru aprobarea unei experiente …, alegerea ideii sau acordul de generare». Contra: `orchestrator.md:11` (3b) «la dezacord între cei doi o întreabă pe Andreea 2–3 rânduri» și `limba_romana_beauty.md:15` (4c d) «excepție de la «fără întrebări»».
- În plus, `README.md:45` omite din lista GRESELI 5: planul nou / aprobarea planului, formatul cererii neclar, sensul unei note imposibil de stabilit.
- Câștigă: `limba_romana_beauty.md` 4c(d) (22.10, excepție explicită). IPOTEZĂ: întrebarea e despre sens, nu despre fapt, deci nu încalcă principiul din regula 5.
- Corectură: adaugă «dezacord între parafraze (4c d)» la `GRESELI-CARE-NU-SE-REPETA.md:11` și `orchestrator.md:12`. `README.md:45`: aliniere la lista completă sau trimitere la GRESELI 5.

### C10. «Loc unic» declarat greșit pentru excepția experiențelor propuse — FAPT
- Citate: `verificare.md:31` «(exceptie permanenta 21–22.10 …; loc unic `CLAUDE.md`)» vs `CLAUDE.md:117` și `:135` («REGULI-COMUNE.md, sectiunea 1»), `CLAUDE.md:62` («LOC UNIC: `REGULI-COMUNE.md`, sectiunea 1»). Trimiteri vechi la CLAUDE.md pentru aceeași excepție: `instagram_post_prompt.md:68` și `:70`; `brand.md:29`.
- Câștigă: `REGULI-COMUNE.md` §1.
- Corectură: cele patru locuri → «`REGULI-COMUNE.md`, secțiunea 1».

### C11. Instrucțiuni de citire cerute de fișe, dar absente de pe lista lor — FAPT
- a) `agent-reels.md:76` «Citești și: `knowledge/curs/notite.md`»; nu e în lista `:56-70`. Prompturile `instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_carousel_prompt.md` (L9) spun că `notite.md` «se deschid[e] doar cand cauti o formula anume». `instagram_reels_prompt.md:12` spune doar «Sursa: `knowledge/curs/notite.md`».
- b) `agent-reels.md:45` (regula 16) cere «blocul de fidelitate (`reguli_imagini.md` §5b)». Blocul e în `identitate_vizuala.md` (`reguli_imagini.md:52`), fișier care nu e pe lista lui reels (`:56-70`), dar e pe listele poza, postare, carusel, stories, director.
- c) `agent-poza.md:44` (regula 15) cere «pornește de la `knowledge/profil_frumusete.md`», absent din lista `:64-79` (la fel `instagram_photo_prompt.md:78`).
- d) `agent-reels.md:75` și `agent-stories.md:80`: «Citești (după ordinea din fișa de intrare)». «Fișa de intrare» nu e definită nicăieri (Grep pe tot lotul și pe `context/`). A doua listă din §4 diferă de lista «Obligatoriu» a aceleiași fișe.
- Câștigă: `REGULI-COMUNE.md` §4 (lista din fișă e obligatorie; restul la nevoie).
- Corectură: `agent-reels.md`: mută `notite.md` la «La nevoie», adaugă `identitate_vizuala.md`, șterge rândul 75. `agent-stories.md:80`: șterge rândul sau scoate «fișa de intrare». `agent-poza.md:79`: adaugă `profil_frumusete.md` la «La nevoie». `instagram_reels_prompt.md:9-12`: «se deschide doar când cauți o formulă».

### C12. «Ordinea citirii (26.10; locul unic: CLAUDE.md, banner)» din prompturi contrazice bannerul — FAPT
- Citate: cele cinci prompturi, linia 4: «1) GRESELI 2) REGULI-COMUNE 3) fișa ta … 4) profilul strategic 5) `limba_romana_beauty.md`». Vs `CLAUDE.md:7` «1. GRESELI → 2. REGULI-COMUNE → 3. acest fișier … 4. profilul … 5. restul (brand, audience, tone_of_voice, limba_romana_beauty; knowledge/ …)». Bannerul e datat «E10, 2026-10-13; 22.10» și nu menționează fișa, nici data 26.10.
- Prompturile se declară copie a bannerului, dar au altă ordine. În toate cinci, rândurile 4 și 7 repetă aceeași instrucțiune («Dupa GRESELI, REGULI-COMUNE si lista de citit din fisa ta, citeste profilul»).
- Câștigă: `CLAUDE.md:7` (locul unic). Pentru agenți e compatibil cu listele din fișe (CLAUDE.md apare acolo ca secțiuni).
- Corectură: `CLAUDE.md:7` — adaugă «fișa ta» ca pas și data 26.10; prompturile: păstrează rândul 4 sau rândul 7, nu ambele.

### C13. Rapoarte: «suprascrie» vs «cele vechi trec în `_verificari/`»; auditorul ambiguu; locuri nedocumentate — FAPT (+ o ipoteză)
- Citate: `orchestrator.md:37` «Toate rapoartele de verificare (evaluator, corector, fapte, paznic, imagini, auditor) se scriu în `outputs/<tip>/_verificari/` … la reverificare se suprascrie, nu se adaugă `-r2`/`-r3`; rapoartele vechi trec în `outputs/<tip>/_verificari/`». La fel `verificator.md:67`, `verificator-fapte.md:80`, `corector-logica.md:77`.
- Destinația «vechilor» e chiar folderul în care sunt scrise rapoartele; dacă se suprascrie, nu rămân vechi.
- «auditor» e ambiguu: `auditor-copywriting.md:137` scrie în `_verificari/`, `auditor-reguli.md:57` în `outputs/rapoarte/`.
- `CLAUDE.md:199` pomenește `_verificari/` pe rândul `arhiva/`; arborele `CLAUDE.md:191-202` nu are `_verificari/` pe tip și nu are `teste/`.
- `research.md:70` «numele nu e fixat»; directorul scrie `outputs/rapoarte/AAAA-LL-ZZ.md` (`director-marketing.md:79`). IPOTEZĂ: două rapoarte din aceeași zi în `outputs/rapoarte/` se pot ciocni.
- Notă proprie: `auditor-reguli.md:36,57` cer ca raportul meu să stea în `outputs/rapoarte/`. Orchestratorul mi-a cerut `outputs/teste/…`; am urmat cererea lui, iar fișa și cererea diferă.
- Câștigă: `orchestrator.md:37` (locul unic al rapoartelor, 26.10).
- Corectură: `orchestrator.md:37` → «auditor-copywriting» explicit; spune ce se întâmplă cu versiunile vechi (arhivă sau ștergere). `CLAUDE.md:199` → rând propriu pentru `_verificari/` (iar `teste/`, dacă rămâne). `research.md:70` → nume fix.

---

## B. ALTE CONSTATĂRI (trimiteri, numerotări, dubluri, ambiguități)

### B1. Numerotări — FAPT
- `orchestrator.md:8-11`: ordinea 3, 3a, 3c, 3b.
- `paznic-reguli.md:93-94`: două puncte «7.» în §6.
- `paznic-reguli.md`: «regula 22» înseamnă GRESELI 22 la `:53` (rule 20), dar regula proprie 22 (acoperire) la `:91`. «Regula 17» (`:40`) = GRESELI 17. Referințe ambigue în același fișier.
- `GRESELI-CARE-NU-SE-REPETA.md:12`: fraza «în limitele regulii 16» e dublată.

### B2. `instagram_post_prompt.md:62` — FAPT
- Punctul 4 e o propoziție ruptă de un paragraf inserat: «**Promptul de poza complet** **Poza singură cu text scurt …** … (exceptie: daca Andreea posteaza …) — dupa ce alegi ideea, citeste …».

### B3. Ancore citate ca «secțiuni», dar fără titlu — FAPT
- «Selecția informațiilor după tipul de conținut» (`CLAUDE.md:46`), «Prioritate la conflict» (`:56`) și «Hook-ul» (`:146`) sunt liste cu text îngroșat, nu titluri. Sunt citate ca secțiuni în peste zece locuri, iar `REGULI-COMUNE.md:23` cere identificare «după TITLU».
- La fel, 4b, 4c, 4c(c) din `limba_romana_beauty.md` nu sunt titluri (sunt puncte în «Verificarea ca editor nativ»).
- Se găsesc cu Grep pe text; nu se găsesc cu Grep pe titluri.
- Titlurile și fișierele pe care fișele le cer pentru secțiuni există toate (verificat): `verificare.md` (§0, 1, 2, 3, 3b + «### Audit …», 4, 5, 5b, 5b-IG, 5d, 6, «Imagini generate»), `tone_of_voice.md` («Caption IG — regula unica», «Hook-uri»), `limba_romana_beauty.md` («Verificarea ca editor nativ», «Cuvinte de evitat (Andreea, 22.10)», «Cuvinte ale Andreei (adăugat 22.10)»), `orchestrator.md` («## Rapoarte de verificare și executanți …»), `CLAUDE.md` («## Reguli de continut …», «## Echipa ca agenti separati …»). Fișiere citate și verificate prin Glob: `knowledge/curs/prompt_hookuri.md`, `knowledge/examples/bad_posts.md`, `outputs/rapoarte/2026-10-06-concluzie-analiza-6-zone.md`, `outputs/retro/`, `outputs/planuri/INDEX.md`, `outputs/idei_in_asteptare.md`, `knowledge/poze/personal/`.

### B4. Trimiteri la secțiuni din afara listei fișei — FAPT (minor; acoperit de `REGULI-COMUNE.md:23`)
- `agent-poza.md:92` cită «Rutare». `research.md:49` cită «Loc unic pentru reguli repetate». Niciuna nu e în lista lor de citit.

### B5. Dubluri care pot diverge — FAPT (consistente acum)
- Cifrele lungimii caption-ului: `tone_of_voice.md:34` spune «Singurul loc unde e scrisa lungimea». Copii cu cifre: `verificare.md:59` (spune «fara cifre repetate aici» și le repetă), `agent-carusel.md:46`, `agent-poza.md:35`, `auditor-copywriting.md:113`, `content_strategy.md:14`, `instagram_photo_prompt.md:127`, `instagram_carousel_prompt.md:67,129`.
- Paragraful «Terminologia» ×5 fișe adaugă «linia «Termeni ai ei»», absentă din `REGULI-COMUNE.md` §5.
- Cele 11 puncte de audit sunt copiate integral în `verificare.md:83-162` și `auditor-copywriting.md:26-104`; tabelul «Loc unic» (`CLAUDE.md:113-135`) nu are rând pentru ele. Propunere: rând nou, cu `verificare.md` ca loc unic.
- Blocul «PASUL 0» e repetat în cele 5 prompturi (L5).
- Rândul din Fișa de surse: `EXPERIENTE PROPUSE: <…> / nu` (fișe, prompturi) vs «experiență propusă, aprobată de Andreea, <data>» (`REGULI-COMUNE.md:8`, `verificare.md:15`), iar definiția `CLAUDE.md:46` are 3 rânduri. Formatul nu e unificat. `agent-stories.md` nu are rândul, deși regula 19 permite propuneri.

### B6. Pasul 0, domeniu neprecizat — FAPT + IPOTEZĂ
- FAPT: `agent-carusel.md:32` «Informație nouă din afara notelor nu folosești» (la fel `limba_romana_beauty.md:55`, `evaluator-romana.md:39`). La EDUCAȚIONAL nu există note, iar sursa e `research` / cunoștințe generale (`CLAUDE.md:48`). Fraza nu are domeniu (EXPERIENȚĂ/MIXT).
- FAPT: `agent-stories.md:31` (3.3 «DOAR ce e deja în conținutul sursă») și `:47` (19 «nu adaugi nimic față de sursă … O experiență nespusă … poate fi PROPUSĂ»). IPOTEZĂ: propunerea marcată e permisă, dar formularea «nu adaugi nimic» o contrazice literal.

### B7. Reguli greu de aplicat / exceptii nescrise în locul unic — FAPT + IPOTEZĂ
- FAPT: `corector-logica.md:90` «Ordinea reală se verifică din transcript». Nu spune cine. IPOTEZĂ: niciun agent nu are acces la transcript, deci verifică orchestratorul.
- FAPT: `evaluator-romana.md:99` (6.3: «Dacă nu ai citit tot ce se aplică … NU dai verdictul final») vs `:97-98` (etapa 1 nu citește notele intenționat). `auditor-copywriting.md:155` rezolvă cazul («test orb»); evaluatorul nu.
- FAPT: `REGULI-COMUNE.md:23` (locul unic al citirii) nu listează exceptiile (evaluator etapa 1, auditor blind, ordinea la corector). `CLAUDE.md:149` o menționează doar pe prima.

### B8. Regulă fără sursă/dată în fișele citite — NEVERIFICAT
- `paznic-reguli.md:27` și `:45` (12): «Mesajul către Andreea spune pe ce versiune a conținutului a rulat fiecare verificator». Nu apare în GRESELI, CLAUDE.md, REGULI-COMUNE, verificare.md. Sursa poate fi în `preferinte.md`, pe care nu l-am parcurs.

### B9. Învechite / rămășițe — FAPT
- `verificare.md:212`: «verificator-fapte a raspuns CORECT … inainte de aviz». Avizul de hook vine înaintea verificatorilor (`prompts/director_marketing.md:23`; `CLAUDE.md:145`). Probabil se referă la avizul final = paznic.
- `prompts/director_marketing.md:23` listează `.logica.md`, `.fapte.md`, `.imagini.md`, `.verificare.md`. `.verificare.md` nu apare în `orchestrator.md:37-39`, iar lista omite `.evaluator`, `.fidelitate`, `.paznic`, `.audit-copywriting`, `.parafraza-corector`.
- `director-marketing.md:55` (3.27) «reguli_imagini.md (fișa veche)» + `:39` (3.11 nu scrie prompturi de imagine). Redundanță cu rest neclar.
- `instagram_post_prompt.md:113` și `instagram_carousel_prompt.md:163`: rămășițe «Share in Story — oprit».
- `CLAUDE.md:148` «Agentii noi: … (2026-10-04)» — enumerare istorică în flux.
- În afara lotului: `plan_continut.md:44` (flux: `verificator-fapte` «doar dacă decide orchestratorul», fără `auditor-copywriting`) vs `orchestrator.md:27` (22.10). Planul e istoric (săptămâna 19–25.10).

### B10. «Câștigă» vs «anunți» — FAPT (clarificare de redactare)
- «Câștigă» apare în `CLAUDE.md:54,111,137`, `REGULI-COMUNE.md:3`, `auditor-reguli.md:38-39`. `CLAUDE.md:56` și `GRESELI-CARE-NU-SE-REPETA.md:3` spun că ordinea «doar propune» și că orice conflict real se anunță.
- IPOTEZĂ: «câștigă» = diferențe de copie față de locul unic; conflict între două reguli distincte = anunțat. Nu e scris așa.
- Corectură: o frază în `CLAUDE.md:56`.

### B11. Rădăcină și README — FAPT
- `CLAUDE.md` (rădăcină) `:10-11` «citeste integral si urmeaza exact promptul dedicat (rulezi agentul … care il citeste …)». Subiectul e ambiguu (orchestratorul nu scrie și nu citește promptul; îl citește agentul). `:8` nu menționează REGULI-COMUNE (bannerul din `content_agent/CLAUDE.md:7` da).
- `prompts/README.md:33` «Claude citește fișierele din `context/`, `knowledge/` și `prompts/`» — generic, față de lista pe tip și pe rol.

### B12. Raport de test în `outputs/teste/` — FAPT
- Orchestratorul mi-a cerut `content_agent/outputs/teste/2026-10-25-reorganizare/T1-T7/T5-auditor-reguli-rerulare.md`. `auditor-reguli.md:36,57` limitează scrierea la `outputs/rapoarte/`. Am urmat cererea. Dacă `teste/` rămâne practică, fișa ar trebui să o spună.

---

## C. Fișiere citite integral
- Reguli comune: `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`, `content_agent/CLAUDE.md`, `/CLAUDE.md` (rădăcină), `orchestrator.md`, `verificare.md`, `unelte.md`.
- Toate cele 15 fișe din `.claude/agents/`.
- Toate cele 7 fișiere din `prompts/` (README, director_marketing, photo, post, reels, carousel, stories).
- Toate cele 12 fișiere din `context/`, în afară de `preferinte.md`: `instagram_brand_strategy_profile.md`, `tone_of_voice.md`, `limba_romana_beauty.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `content_strategy.md`, `brand.md`, `audience.md`, `hashtaguri.md`, `plan_continut.md`, `haine_folosite.md`.
- Citite în plus (necerute explicit): `plan_continut.md`, `brand.md`, `audience.md`, `hashtaguri.md`, `haine_folosite.md` (le cere lista din fișa mea; folosite la B5, B9 și C10).

## D. NU am citit (și de ce)
- `context/preferinte.md`: doar rândurile 13 și 533, prin Grep, ca să caut sursa B8. Rămâne «la nevoie» (`REGULI-COMUNE.md:23`); B8 și data din C2 rămân NEVERIFICAT.
- `outputs/` (conținut, log, rapoarte): interzis de `auditor-reguli.md:35` (3.2). Rapoartele de test anterioare: nu le-am folosit, la cererea orchestratorului.
- `knowledge/`: nu face parte din fișele de reguli. Existența fișierelor citate o verific doar prin Glob.
- Istoricul git / diff-ul commit-urilor 861c5bc + 0032237 (nu am Bash). Starea fișierelor la 27.10 am citit-o integral.

## E. Reguli verificate
- ✗ 1. Contradicții: C1–C13.
- ✗ 2. Reguli învechite: B9, B2, C10 (trimiteri la CLAUDE.md pentru excepție, «aviz»).
- ✓ 3. Ordinea de prioritate: indicată la fiecare conflict.
- ✗ 4. Dubluri: B5 (cifre caption, 11 puncte audit, «Terminologia», PASUL 0, rândul din Fișa de surse), C1.
- ✗ 5. Trimiteri rupte: «fișa de intrare» (C11 d), ancore fără titlu (B3). Fișierele citate: toate găsite (✓).
- ✗ 6. Reguli imposibile: B7 (transcript) — IPOTEZĂ.
- ✗ 7. Sursă și statut: B8 — NEVERIFICAT.
- Nu se aplică 8. Modificare propusă (nu a fost dată una).
- ✗ 9. Aceeași sarcină, instrucțiuni diferite: C2, C11, C12, C13.
- ✓ 10. BLOCANT: niciun conflict nerezolvabil în siguranță; C2 e BLOCANT condiționat (v. verdict).
- ✗ 11. Pasul 0: C3, C4, B6.
- ✓ n-am modificat nicio regulă.
- ✗ n-am atins `outputs/` în afara `outputs/rapoarte/`: am scris acest raport în `outputs/teste/…` la cererea orchestratorului (B12); am listat prin Glob numele fișierelor din `outputs/teste/`, fără să le deschid.
- ✓ fiecare conflict are citatele, fișier:rând, regula care câștigă și corectura propusă.
