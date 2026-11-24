# Analiza proiectului SageBeauty: oportunități de îmbunătățire (auditor-reguli, 24.11.2026)

Cererea: `content_agent/delegari/cereri/2026-11-24-auditor-reguli-analiza-proiect.md` (cererea ei, nemodificată; adăugirea tehnică: «producția de conținut» = procesul de producție, nu analiza performanței postărilor). Doar analizez și propun. Nu am modificat nicio regulă, niciun fișier din `outputs/` și nimic în afara acestui raport. Nu implementez nimic fără aprobarea ei.

## VERDICT: ANALIZĂ LIVRATĂ — VERIFICARE INCOMPLETĂ (NEVERIFICAT pentru ce nu am citit, vezi §1)

- Nu dau «CURAT»: am citit pe jumătate sursele de rubrică de tip jurnal și nu am citit mai multe fișiere de context și prompturi (lista în §1).
- Niciun BLOCANT nou. La toate diferențele găsite (§3) una dintre reguli e o decizie a ei din 14.11+ sau `abordare-noua/`, deci câștigă fără anunț (fișa mea, §3 pct. 7).
- Rezumat: sistemul e solid ca reguli de fond (nu inventăm nimic, verificatorii sunt separați, Andreea decide). Slăbiciunile sunt de **mecanică și întreținere**: (1) deciziile ei din 24.11 nu au ajuns încă în toate fișierele (restanță de aliniere); (2) controlul regulilor mărunte (hashtag-uri, emoji, cuvinte de evitat, copieri exacte) se face manual, de agenți care nu pot rula nimic; (3) 20+ documente de citit integral pentru un singur carusel, cu dubluri între fișe și prompturi; (4) starea proiectului e împrăștiată în 4–5 locuri (STARE, preferinte, plan, log, LIMITE); (5) pornirea de agenți fără cerere s-a repetat de trei ori (05.11, 20.11, 24.11).

## 1. Evidența citirii

**Citite integral:**
- `content_agent/delegari/cereri/2026-11-24-auditor-reguli-analiza-proiect.md` (1–33)
- `GRESELI-CARE-NU-SE-REPETA.md` (1–30); `REGULI-COMUNE.md` (1–45); `orchestrator.md` (1–66); `verificare.md` (1–218); `unelte.md` (1–31); `STARE.md` (1–223: în două citiri, 1–138 și 139–223); `LIMITE-CE-POT-FACE.md` (1–29); `sablon-PENTRU-ANDREEA.md` (1–75)
- `content_agent/CLAUDE.md`: integral, din textul primit în contextul sesiunii (fără numere de rând; citez după secțiune); `/CLAUDE.md` (rădăcină): idem, din contextul sesiunii
- `context/abordare-noua/00`–`07` (toate); `context/instagram_brand_strategy_profile.md` (1–65)
- `context/tone_of_voice.md` (1–100), `content_strategy.md` (1–132), `reguli_imagini.md` (1–65), `identitate_vizuala.md` (1–74), `plan_continut.md` (1–3)
- `prompts/README.md`, `prompts/director_marketing.md` (1–154), `prompts/instagram_carousel_prompt.md` (1–165), `prompts/studio_campanie.md` (1–94)
- Toate fișele din `.claude/agents/` cu excepția celor din `agents-retrase/`: `auditor-reguli`, `auditor-copywriting`, `verificator-fapte`, `verificator-imagini`, `director-marketing`, `agent-postare`, `agent-carusel`, `agent-poza`, `agent-reels`, `agent-stories`, `arbitru`, `research`, `creative-director`, `visual-designer`
- `audit/2026-11-24-lot-reguli-zilei.md` (1–154), `audit/00-cererea-andreei-full-project-audit.md` (1–140)

**Citite parțial (intervalele exacte):**
- `context/preferinte.md`: rd. 1270–1316 (intrările din 24.11) + numărul de titluri `## ` (225, Grep). În rest necitit.
- `delegari/jurnal-delegari.md`: rd. 1–40 (rândurile 1–34 ale jurnalului, până la 15.11). Restul necitit.
- `knowledge/`, `audit/`: doar listarea (Glob); `audit/` doar cele două fișiere de mai sus.

**Necitite (motiv: nu au fost necesare pentru ce propun sau volum; sunt NEVERIFICAT pentru orice concluzie care le-ar privi):**
- `prompts/instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`
- `context/limba_romana_beauty.md`, `brand.md`, `audience.md`, `hashtaguri.md`, `haine_folosite.md`
- `context/preferinte.md` rd. 1–1269 și orice după rd. 1316
- `.claude/agents-retrase/*` (5 fișiere; doar listate), `audit/` în afara celor două, `knowledge/*` (inclusiv `produse_incercate.md`), `outputs/*` (excluse prin regulă; fișa mea §3 pct. 2)
- Setările/hook-urile utilizatorului din afara repo-ului: în repo nu există `settings*.json`, `*.sh` sau `hooks*` (Glob); configurarea la nivel de utilizator NEVERIFICAT.

Citit în plus față de lista din fișa mea: `abordare-noua/07` și `sablon-PENTRU-ANDREEA.md`/`LIMITE-CE-POT-FACE.md`/`audit/00-cererea…` (nu sunt pe lista mea; le-am citit fiindcă ating direct întrebările).

## 2. Diagnosticul, pe scurt (toate confirmate direct în sursă, dacă nu scrie altfel)

1. **Restanță de aliniere.** Raportul de lot din 24.11 (`audit/2026-11-24-lot-reguli-zilei.md`) a găsit 14 puncte; textele exacte nu au fost încă aprobate/aplicate. Am reconfirmat în sursă punctele 1, 3, 5, 6, 8, 10 (§3). Intrările din 24.11 (`preferinte.md` rd. 1278–1316) sunt mai noi decât fișierele pe care le contrazic.
2. **Starea proiectului e împrăștiată.** Ce e deschis acum: `STARE.md` (223 rd.; blocul curent rd. 1–56, istoric «neșters» rd. 58–223), `preferinte.md` (225 titluri, peste 1316 rd.), `context/plan_continut.md` (3 rd.), `outputs/log.md`, `LIMITE-CE-POT-FACE.md` (rezumat al regulilor, ancorat nicăieri). `STARE.md:6,39,54` spun încă «pe pauză», iar `plan_continut.md:3` spune că planul 23–29.11 e activ.
3. **Controalele mărunte sunt manuale.** `auditor-copywriting` are `tools: Read, Write, Glob, Grep` (fișa lui, rd. 4), deci nu poate rula nimic, dar i se cere să «numeri și raportezi» hashtag-uri, emoji, propoziții (rd. 72). Orchestratorul face Grep/PIL ad hoc (`orchestrator.md:8, 66`). Nicio unealtă comună pentru aceste controale în `unelte.md`.
4. **Povara de citire.** `agent-carusel.md:79–92` cere citire integrală a ~20 de documente/secțiuni (GRESELI, `abordare-noua/01–07`, RC, profil, prompt, 6 fișiere din `context/`, log, 9 secțiuni din `verificare.md`). Fișa și promptul se dublează aproape complet: aceleași reguli (structură, retenție, mâini, text mic, TikTok, alt text) apar în `agent-carusel.md` §3 și în `prompts/instagram_carousel_prompt.md`. Rezultat: orice decizie nouă trebuie aplicată în 2 locuri (STARE rd. 9: 46 de fișiere comparate pe rând).
5. **Pornirea de agenți fără cerere s-a repetat.** `STARE.md:147` (05.11, `research` pornit din greșeală), `preferinte.md:1270` («A doua oară la rând, după lip oil 20.11; … execuția a fost greșită»), `STARE.md:221` (24.11, Sa 28). Regula există (`LIMITE-CE-POT-FACE.md` pct. 1–2); lipsește un mecanism care o face imposibil de uitat. Cauza o spune chiar intrarea: execuție, nu regulă lipsă.
6. **Reverificarea imaginilor a depășit ținta.** `STARE.md:35`: `verificator-imagini` a rulat de 8 ori pe 18.11; decizia ei: nu regulă nouă, cauza e de execuție (`CLAUDE.md`, «Feedback si imbunatatire continua»).
7. **Un singur loc de adevăr lipsește pentru «ce a decis Andreea».** Cine caută o decizie trebuie să parcurgă `preferinte.md` în bucăți (`REGULI-COMUNE.md` §4). Statutul «aplicat în text sau nu» al unei decizii nu e scris nicăieri: `preferinte.md:1218`/`STARE.md:45`/`STARE.md:42` notează «neaplicat încă» doar în text liber.

## 3. Constatări de coerență descoperite în timpul analizei (fără decizie nouă a mea; câștigă regula mai nouă a ei)

Fiecare: citatele, regula care câștigă, corectura propusă (text exact, după protocol, doar cu aprobarea ei). Nu sunt BLOCANT.

**K1. Estetica caruselelor: `07` vs `identitate_vizuala.md` și `reguli_imagini.md`.**
- A: `identitate_vizuala.md:27` («Lumina naturala, aspect de viata reala — nu de reclama»), `:45` (paleta: «nude, roz pudrat, piersica sau, dupa idee, antracit, ivory, gri rece»), `reguli_imagini.md:20` («implicit lumină naturală de fereastră»).
- B: `abordare-noua/07-art-direction-beauty-editorial.md:11–17` («Estetică: luxury beauty editorial»; «Paletă: blush pink, warm peach, ivory, chocolate brown»; «studio photography, macro details, soft directional lighting»), declarat în `00-CITESTE-ma.md:3` direcție în vigoare; `agent-carusel.md:87` îl cere «obligatoriu la toate caruselele», iar `STARE.md:32` spune «se aplică la următorul plan», adică planul 23–29.11.
- Câștigă: `abordare-noua/07` (Andreea, 19.11).
- Corectură propusă: în `identitate_vizuala.md` regula 5 și paleta, și în `reguli_imagini.md` §2B (rd. 20), o trimitere scurtă la `07` pentru carusele («la carusele: `abordare-noua/07`»), fără a rescrie restul; `agent-carusel.md:89` (lumina «implicit naturală») la fel.
- Notă: `identitate_vizuala.md` nu menționează `07` nicăieri; `00-CITESTE-ma.md:11` («Ce conține») enumeră doar 01–05, deși rd. 3 menționează 07 și fișele citesc «01–06».

**K2. Sugestiile auditorului: «i se arată Andreei integral» vs decizia ei.**
- A: `GRESELI-CARE-NU-SE-REPETA.md:18` (pct. 12: «textul schimbat DOAR cu sugestiile alese de ea»), `auditor-copywriting.md:173` și `:212` («sugestiile i se arată Andreei integral»), `orchestrator.md:22`, `CLAUDE.md` («Echipa ca agenti separati»: «sugestiile i se arata Andreei integral»).
- B: `preferinte.md:1278–1280` (24.11: executantul decide, orchestratorul raportează după, fără să-i ceară decizia); `STARE.md:42` (18.11: «Sugestiile la auditul de reguli!!!»).
- Câștigă: `preferinte.md` 24.11. Același punct ca nr. 5 din raportul de lot; **încă neaplicat**.
- Corectură propusă: în cele 5 locuri, «sugestiile le decide echipa (executantul, cu directorul la nevoie), cu motiv scris în fișier; Andreei i se raportează după, scurt; rămân ale ei doar cuvântul ales explicit de ea și experiența propusă».

**K3. `verificator-fapte.md` se contrazice singur.** `:29` («în TOT fișierul livrat, inclusiv hook-urile nealese») vs `:43` («NU verifici … variantele de hook»). Câștigă `preferinte.md:1283–1285`. Corectură: `:29` → «în textul slide-urilor și în caption-uri (regula 7)». Și `verificare.md:205` («coerența … alt text/TikTok») vs `verificator-fapte.md:43` (alt textul și hashtag-urile nu fac parte din scop): decizia ei, vezi D3.

**K4. Acoperirea auditorului: «tot fișierul» vs «textele publicate».** `auditor-copywriting.md:3`, `:7`, `:191`, `REGULI-COMUNE.md:24`, `:28`, `CLAUDE.md` («Partea B, reguli — pe tot fisierul») vs `auditor-copywriting.md:21, :71` și `preferinte.md:1286`. Câștigă 24.11. Corectură: la fel ca în raportul de lot, pct. 3.

**K5. Mesajele către ea.** `orchestrator.md:9` și `:18` («îi spune Andreei ce a constatat»), `orchestrator.md:27` («Tot ce declară un agent … ajunge la Andreea») vs `CLAUDE.md` («Citirea orchestratorului», ultima propoziție: doar dacă cer decizia ei) și `preferinte.md:1302–1305`, `:1316(b)`. Câștigă 24.11. Corectură: raportul de lot, pct. 6–7.

**K6. Ordinea fluxului (hook înainte de text).** `CLAUDE.md` («Echipa ca agenti separati»: «textul îl scrie executantul (… minimum 5 variante de hook) → directorul alege hook-ul»), `orchestrator.md:18, :39`, `GRESELI:17` (pct. 11), `agent-carusel.md:19`, `agent-postare.md:18`, `prompts/director_marketing.md:21` vs decizia din 18.11 (`STARE.md:45`, `LIMITE-CE-POT-FACE.md:9`, `preferinte.md:1218`: hook-uri propuse → director alege → executantul scrie). Câștigă 18.11. **Notă:** textul intrării din 18.11 (preferinte rd. ~1218) nu l-am citit direct; mă bazez pe `STARE.md:45` și `LIMITE-CE-POT-FACE.md:9` → NEVERIFICAT la sursă.

**K7. «Pauza».** În plus față de raportul de lot: `prompts/director_marketing.md:75` («pauza e activa din 14.11 (Andreea); regula e in CLAUDE.md»), care contrazice `CLAUDE.md` («pauza din 14.11 s-a incheiat la aprobarea planului») și `plan_continut.md:3`. Aceleași ca în lot: `STARE.md:6,39,54`, `abordare-noua/00:13`, `02:3` (ale ei, 14.11: decizia de actualizare e a ei, D4).

**K8. Fișiere fără ancoră.** `LIMITE-CE-POT-FACE.md:3` («Orchestratorul îl citește înainte să acționeze») nu e referit în `CLAUDE.md` (nici în ordinea de citire, nici în arborele «Structura proiectului»), nici în `orchestrator.md` (citit integral). `sablon-PENTRU-ANDREEA.md` e referit în `orchestrator.md:66` și `studio_campanie.md:90`, dar nu apare în arborele din `CLAUDE.md`. Fără intrare în `preferinte.md` pentru crearea lor (raportul de lot, pct. 10; nereverificat de mine în afara rd. 1270–1316, unde nu am găsit-o).

**K9. Cine scrie rapoartele de verificare.** `orchestrator.md:60` («Toate rapoartele … se scriu în `outputs/<tip>/_verificari/`»), `verificator-fapte.md:90` (agentul scrie `<continut>.fapte.md`) vs `STARE.md:48` (Andreea, 18.11: «Așa au toți agenții»: agentul dă raportul în răspuns, orchestratorul îl salvează ca transcriere). `auditor-copywriting.md:196` prevede varianta («Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns») dar nu spune cine îl salvează. Câștigă 18.11 (≥14.11); text de aliniat.

## 4. Planul de îmbunătățire, grupat pe impact

Legendă prioritate: **P1** = fă primul (cost mic, risc de erori mare dacă rămâne); **P2** = după P1; **P3** = când avem timp / test. «Decizie ea» = nu se poate începe fără răspunsul ei. Toate cer aprobarea ei înainte de implementare; modificările de reguli trec prin protocol (`CLAUDE.md`: pașii 1–6).

### IMPACT MARE

**A1. Un lot unic de «închidere a restanței» (reguli aliniate cu deciziile din 18.11 și 24.11)** — P1
1. *Ce:* un singur lot de modificări cu text exact, pe punctele din raportul de lot din 24.11 + K1, K6, K7, K8, K9 din §3. Fiecare punct cu fișier, rând, text actual și text propus, grupate pe fișier ca să fie citite o singură dată.
2. *De ce:* contradicțiile au costat-o deja ore (fișa mea, §1 pct. 2); acum sunt în fișele pe care agenții le citesc integral (de ex. `verificator-fapte.md` se contrazice singur).
3. *Beneficii:* agenții nu mai primesc instrucțiuni opuse; auditorul de reguli rulează apoi scurt (lot de verificare), nu iar «complet»; respectă mai bine cererea ei de «mai fiabil și consecvent».
4. *Cum:* (a) orchestratorul îmi trimite cererea ei nemodificată «pregătește textele exacte pentru lot» sau eu pregătesc textele în raportul următor, (b) ea aprobă pe text, (c) orchestratorul aplică, (d) eu rulez pe lot (după aplicare, pasul 5), (e) intrare în `preferinte.md`.
5. *Prioritate:* P1.

**A2. Registru unic «Decizii în vigoare» (sursă + fișiere atinse + stare aplicată)** — P1
1. *Ce:* un fișier scurt (o linie pe decizie): data, decizia în 1 frază, `preferinte.md` titlul intrării, fișierele care trebuie să o conțină, **stare: aplicat / de aplicat / retras**. Ține locul lui `LIMITE-CE-POT-FACE.md` (care e un rezumat parțial, fără ancoră, K8) și devine ancorat în ordinea de citire a orchestratorului.
2. *De ce:* `preferinte.md` are 225 de intrări și peste 1316 rânduri; «intrarea cea mai nouă o înlocuiește pe cea veche» (`CLAUDE.md`) cere căutare manuală; deciziile «neaplicate încă» sunt notate doar în text liber (`preferinte.md:1218`, `STARE.md:42, 45, 48`).
3. *Beneficii:* (i) orchestratorul știe în 2 minute ce e în vigoare; (ii) auditorul de reguli compară direct «decizie ↔ fișier» și găsește ce n-a ajuns încă în text; (iii) mai puține «a treia oară la rând» (`preferinte.md:1270`).
4. *Cum:* orchestratorul îl actualizează la pasul 6 al protocolului (intrare nouă în `preferinte.md` → rând în registru). Se populează o dată din intrările 14.11+ (nu din tot jurnalul). Regula de câștig rămâne neschimbată: la diferență câștigă `preferinte.md` (la fel ca la `LIMITE`, rd. 3). Risc: devine încă o copie; de aceea registrul nu repetă textul regulii, doar trimite la intrare.
5. *Prioritate:* P1 (Decizie ea: acceptă un fișier nou de evidență; fișierele de evidență sunt permise orchestratorului, `orchestrator.md` «Limite de rol» pct. 6a, dar doar cele numite).

**A3. Controale mecanice scriptate, rulate de orchestrator, care scriu un raport în `_verificari/`** — P1
1. *Ce:* un script Python mic (același mediu ca PIL, `unelte.md`) care primește fișierul de conținut verificat și produce `<continut>.mecanic.md` cu numere și potriviri, nu verdicte: (a) hashtag-uri IG/TikTok (≤5), emoji pe caption (2–3), numărul de propoziții din caption față de tip (carusel = 1 frază; postare = 2–4), lungimea titlului TikTok (~60 car.); (b) lista «Cuvinte de evitat» (din `limba_romana_beauty.md`, pe care eu nu l-am citit: sursa listei rămâne acolo); (c) marcaje `[EXPERIENȚĂ PROPUSĂ`, `[DE APROBAT`, `[INTERPRETARE`, `[FAPT` rămase în textul publicat; (d) diacritice cu sedilă (ş, ţ) față de virgulă (ș, ț) în texte; (e) diferența exactă între textele din fișierul verificat și din `PENTRU-ANDREEA` (copierea «exactă» cerută de `orchestrator.md:66`).
2. *De ce:* auditorul nu are unelte de rulare (`auditor-copywriting.md:4`) și i se cere să numere (rd. 72); orchestratorul face Grep ad hoc; copierea în `PENTRU-ANDREEA` e manuală, deși regula cere «copiere exactă». Greșelile de acest fel sunt exact genul din GRESELI 23–24.
3. *Beneficii:* rezultatele sunt repetabile și arătate cu numere; mai puține treceri de reparație; auditorul se concentrează pe limbă, logică, copywriting (Partea A) și pe reguli de fond (Partea B); respectă excepția «control mecanic Grep» a lui (`orchestrator.md:22`, 3c), doar mai exact.
4. *Cum:* `content_agent/scripts/control-mecanic.py` (nou), pasul adăugat în `unelte.md` (rând nou: «Control mecanic») și în `orchestrator.md` ca pas de coordonare numit (nu verificare pe fond, `orchestrator.md:9`); rulează după `auditor-copywriting` GATA și înainte de `PENTRU-ANDREEA`, și din nou după orice schimbare; scriptul nu decide, doar raportează; rapoartele rămân în fișiere.
5. *Prioritate:* P1. Decizie ea: acceptă o unealtă nouă în repo (regulile ei despre «agent nou» vizează agenți, nu scripturi; totuși o cer explicit).

**A4. Format standard de livrare cu blocuri delimitate (executant → orchestrator)** — P2
1. *Ce:* executanții (`agent-carusel`, `agent-postare`) scriu textele, prompturile, caption-urile, alt textul și «Sfaturi/idei spuse» în blocuri cu delimitatori fixi (de ex. `<!-- SLIDE 2 TEXT -->…`). Din ele se asamblează mecanic: fișierul cu ecrane pentru Partea A orbă, fișierul `PENTRU-ANDREEA` și rândul din `log.md`.
2. *De ce:* astăzi orchestratorul pregătește ecranele (`orchestrator.md:21`, 3b), `PENTRU-ANDREEA` (`orchestrator.md:66`) și rândul de log cu «Sfaturi/idei spuse» (`orchestrator.md:28`) prin copiere manuală; copierea manuală e sursă de diferențe față de textul verificat (de aici controlul din A3(e)).
3. *Beneficii:* zero text nou la orchestrator (cum cere ea), timp mai scurt pe fiecare item, aceleași texte în toate cele 4 locuri.
4. *Cum:* adăugat în formatul de livrare din `instagram_carousel_prompt.md`/`instagram_post_prompt.md` (acesta din urmă necitit de mine) și în fișele executanților; generatorul de `PENTRU-ANDREEA` din A3. Aplicat doar la itemii noi, nu retroactiv.
5. *Prioritate:* P2 (după A3). Decizie ea: formatul fișierelor de livrare.

**A5. Poartă structurală pentru pornirea agenților** — P1
1. *Ce:* în `delegari/jurnal-delegari.md` (are deja coloana «Cererea Andreei (calea din `cereri/`)») nu se pornește niciun agent fără una din două intrări în acea coloană: calea unei cereri a ei sau calea itemului din planul aprobat (`outputs/planuri/…`). O linie «Temei: …» scrisă înainte de pornire.
2. *De ce:* același tip de greșeală de trei ori (`STARE.md:147`, `preferinte.md:1270`, `STARE.md:221`); fiecare a costat cicluri de agenți și încredere. Regula există (`LIMITE-CE-POT-FACE.md` pct. 1–2); mecanismul lipsește.
3. *Beneficii:* abaterea devine vizibilă înainte, nu după; consumă mai puțin din limita API (24.11: `STARE.md:220`, rate limit); respectă «Limite de rol» pct. 1–2.
4. *Cum:* completare la `orchestrator.md`, «Limite de rol», pct. 7 («Jurnalul delegărilor»: un rând la fiecare delegare) → «și coloana „temei” completată înainte de pornire». Text exact după protocol. Notă: am citit jurnalul doar rd. 1–40 (până la 15.11), deci nu pot confirma dacă rândurile de după 15.11 se completează la zi (NEVERIFICAT).
5. *Prioritate:* P1 (cost foarte mic).

**A6. Reducerea dublurilor fișă ↔ prompt, fără a atinge regula «citire integrală»** — P2
1. *Ce:* pentru fiecare executant, un singur loc pentru «cum se scrie» (promptul din `prompts/`) și o fișă care conține doar: rol, intrări, ieșiri, validare, ce nu face, colaborare. Fiecare regulă de metodă apare o singură dată.
2. *De ce:* `agent-carusel.md` §3 (rd. 25–72) repetă aproape tot din `prompts/instagram_carousel_prompt.md` (Structura, Retenție, mâini, texte mici, TikTok, alt text, art direction «Beauty Editorial» în ambele: `agent-carusel.md:59`, `prompts/instagram_carousel_prompt.md:87`). Pentru post/photo/reels/stories presupun același tipar, dar nu am citit cele 4 prompturi (ipoteză, grupa 3). Alinierea din 14–19.11 (46 de fișiere, `STARE.md:9`) a fost scumpă tocmai din această cauză.
3. *Beneficii:* citire mai scurtă (regula integrală rămâne, e a ei, `REGULI-COMUNE.md` §4), o singură modificare pentru o regulă, mai puține locuri de contradicție.
4. *Cum:* eu pot face o hartă a dublurilor pe cele 5 perechi (după ce citesc și cele 4 prompturi necitite); apoi propun textele; pentru fiecare regulă se alege locul unic (`CLAUDE.md`, «Loc unic pentru reguli repetate» are deja o listă; aș completa-o).
5. *Prioritate:* P2. Decizie ea: acceptă scoaterea textului dublat din fișe (nu schimbă regulile, doar locul lor).

### IMPACT MEDIU

**B1. Reorganizarea stării: panou de stare pe item, în fișierul planului** — P2
1. *Ce:* în fișierul planului activ, câte o coloană «etapa» per item (brief / text scris / hook ales / fapte+audit / PENTRU-ANDREEA gata / imagini primite / imagini verificate / postat) în loc de statusul «de făcut/făcut». `STARE.md` rămâne scurt (ce e deschis, ce așteaptă de la ea), iar istoricul se mută într-un fișier separat.
2. *De ce:* `STARE.md` are 223 de rânduri, din care 160 sunt istoric pe zile (rd. 58–223); sesiunea nouă trebuie să-l citească pentru a vedea ce e deschis; statusul cu două valori ascunde unde e blocat itemul (ex. `STARE.md:200–207`: 10 rânduri pentru un singur item).
3. *Beneficii:* orchestratorul vede la prima citire unde se află fiecare item; mai puțin text de citit; mai puține mesaje către ea.
4. *Cum:* orchestratorul actualizează coloana (e evidență de flux, permisă: `orchestrator.md` «Limite de rol» pct. 6a). Mutarea istoricului din `STARE.md` într-un fișier nou e o mutare de fișier: **cere aprobarea ei explicită** (pct. 6; ea a spus 14.11 să nu se șteargă planurile, `STARE.md:3`). Alternativă fără mutare: ea hotărăște dacă rămâne tot în `STARE.md`.
5. *Prioritate:* P2.

**B2. Un fișier «ACUM» pentru Andreea (doar ce are de aprobat sau de făcut)** — P2
1. *Ce:* un fișier foarte scurt, regenerat de orchestrator din panoul B1: «de aprobat», «de generat (imagini)», «de postat», cu cale către fișierul `PENTRU-ANDREEA` corespunzător.
2. *De ce:* decizia ei din 24.11 («aș vrea să-mi dai doar ce trebuie aprobat de mine», `preferinte.md:1302`) ar avea un loc fix, nu doar un format de mesaj.
3. *Beneficii:* ea găsește într-un singur loc ce așteaptă; mesajele din conversație pot fi de o linie.
4. *Cum:* generat mecanic din B1/A4; fără text nou scris de orchestrator.
5. *Prioritate:* P2 (după B1).

**B3. Registru de produse (index) cu poze, termeni și stare** — P2
1. *Ce:* un tabel derivat din `knowledge/produse_incercate.md` și `knowledge/poze/`: produs | nume exact | termenul ei de categorie | calea pozei (produs/pagină) | scris mic lizibil? | ultima folosire în postare. Sursa de adevăr rămâne `produse_incercate.md`.
2. *De ce:* mai mulți agenți caută aceleași informații în același fișier mare: `verificator-fapte.md:75` (citit integral în bucăți), `agent-carusel.md:30` (grep după nume), `creative-director.md:16` (cu poză în `knowledge/poze/`), `visual-designer.md:24`; blocaje reale de poză lipsă: `STARE.md:156–157, 170–178` (Blush guide, Jo 12).
3. *Beneficii:* directorul vede la brief dacă produsul are poză utilizabilă (regula `reguli_imagini.md` §5b) înainte să o ceară; mai puține întrebări către ea; termenii ei (`REGULI-COMUNE.md` §5) la un loc.
4. *Cum:* generat de un script (A3) din fișierele sursă; nu se editează manual. NEVERIFICAT: nu am citit `produse_incercate.md` și `knowledge/poze/`, deci nu știu cât de regulat e formatul; propunerea depinde de asta.
5. *Prioritate:* P2.

**B4. Un ghid vizual unic și deciziile ei vizuale rămase deschise** — P2 (Decizie ea)
1. *Ce:* (a) rezolvarea lui K1 (ce se aplică la carusele: `07` ca bază); (b) completarea stilului pentru Beauty Diaries, care nu are stil descris (`abordare-noua/03:4`, `agent-poza.md:18`); (c) decizia nehotărâtă pentru The Beauty Club la «niciun slide cu iconiță pe fundal plat» (`STARE.md:9`); (d) apoi un singur fișier («ghid vizual») care trimite la `03`, `04`, `07` și conține ce se aplică pe rubrică: lumină, paletă, compoziție, tipografie.
2. *De ce:* direcția vizuală e spartă în 5 locuri (`03`, `04`, `07`, `identitate_vizuala.md`, `reguli_imagini.md` §2B); două dintre ele (`identitate_vizuala.md`, `reguli_imagini.md`) nu iau în calcul `07`.
3. *Beneficii:* mai mult recunoaștere vizuală (ea a cerut-o în `04`: «să recunoască o postare de-a noastră înainte să citească numele contului»), mai puține prompturi diferite pe aceeași idee.
4. *Cum:* eu inventariez diferențele și le prezint; deciziile le ia ea; textul exact trece prin protocol.
5. *Prioritate:* P2.

**B5. Lint de reguli înainte de auditul de reguli** — P3
1. *Ce:* script care (a) caută fraze depășite din lista cunoscută («pe pauză», «tot fișierul», «5 variante», «Threads», «Canva», «comentariu fixat», «Urmează»), (b) verifică dacă fișierele și secțiunile citate între ghilimele/backticks există (trimiteri rupte), (c) listează numerele de rând pentru fiecare apariție.
2. *De ce:* trimiterile rupte și frazele depășite sunt cele mai ieftine de prins automat; ocupă prea mult din timpul meu (de ex. `director_marketing.md:75` a scăpat de la 24.11).
3. *Beneficii:* auditul de reguli se concentrează pe contradicții de sens; rulări mai scurte și mai complete (am declarat «verificare incompletă» de fiecare dată din cauza volumului).
4. *Cum:* același loc ca A3 (`scripts/`), rulat de orchestrator la cererea mea sau înainte de audit; raportul merge în `audit/`.
5. *Prioritate:* P3.

**B6. Arhivare în `audit/` și `agents-retrase/` (organizare)** — P3 (Decizie ea)
1. *Ce:* mutarea celor ~75 de fișiere vechi din `audit/` (comparații pe fișier, 15.11, registru, liste) într-un subfolder `audit/arhiva-2026-11-15/`, păstrând la rădăcină doar rapoartele recente; `INDEX.md` în `audit/`. `agents-retrase/` rămâne (5 fișiere), cu un rând în `CLAUDE.md` care spune că nu mai sunt agenți.
2. *De ce:* `audit/` are peste 70 de fișiere (Glob); la căutarea unui raport recent trebuie filtrat manual; `CLAUDE.md` descrie `audit/` doar ca «rapoartele auditor-reguli».
3. *Beneficii:* mai clar ce e curent; risc zero pentru reguli (fișierele nu se șterg).
4. *Cum:* mutare, nu ștergere; **aprobare explicită** (`orchestrator.md` «Limite de rol» pct. 6).
5. *Prioritate:* P3.

**B7. Un singur răspuns la «cine salvează raportul unui agent»** — P1 (cost foarte mic; face parte din A1)
1. *Ce:* o propoziție în `orchestrator.md:60` și în fișele de verificare: agentul dă raportul în răspuns sau îl scrie, orchestratorul îl salvează ca transcriere în `_verificari/` fără a-l modifica (K9).
2. *De ce:* astăzi fișele spun una, iar practica alta (`STARE.md:48`); nu e o abatere a unui agent.
3. *Beneficii:* fără rapoarte «lipsă» și fără cicluri de întrebări.
4. *Cum:* text exact, protocol.
5. *Prioritate:* P1.

### IDEI NOI (nivel superior; despre procesul de producție)

**C1. Șabloane de prompt parametrizate pentru imagini** — P3
1. *Ce:* metoda scurtă din `reguli_imagini.md` §2B (prompt cu numărul de produse, suprafața fixă, lumina, textul, linia «pe X trebuie să scrie exact …») devine un șablon cu câmpuri completate de executant; promptul se compune mecanic.
2. *De ce:* promptul e deja structurat (§2B), dar scris de mână de fiecare dată; greșelile apar la texte și la liniile «exact» (`reguli_imagini.md` §4). Un șablon păstrează «o singură imagine, nu un colaj», 4:5 și interdicția de coduri inventate fără să depindă de memoria executantului.
3. *Beneficii:* prompturi consistente pe tot setul (`reguli_imagini.md` §2C, aceeași suprafață), mai puține refaceri.
4. *Cum:* un fișier de șablon în `prompts/` + generatorul din A3/A4; nu schimbă regula «un prompt = o imagine». Studio rămâne la `visual-designer` (`reguli_imagini.md:29`).
5. *Prioritate:* P3.

**C2. Registru vizual al postărilor (extindere a `haine_folosite.md`)** — P3
1. *Ce:* pe lângă haină (articol și culoare), câte o linie pe postare: fundal, lumină, compoziția copertei, produse reale folosite, paleta dominantă. `07` cere compoziție diferită pe slide și variație între postări; `04` cere recunoaștere.
2. *De ce:* astăzi doar haina se verifică mecanic (`verificare.md:42, 164`); variația și recunoașterea nu au cum să fie verificate în afara memoriei agentului. Studio nu e supus regulii hainelor (`studio_campanie.md`, `agent-carusel.md:57`), deci acolo nu există nici evidența ei.
3. *Beneficii:* se vede din date dacă feed-ul e recognoscibil dar variat, fără a decide agentul din memorie.
4. *Cum:* completat de orchestrator la livrarea draftului (ca haina, `orchestrator.md:28`); folosit de director la brief.
5. *Prioritate:* P3. NEVERIFICAT: nu am citit `haine_folosite.md`.

**C3. Calendar de producție inversat (de la ziua postării)** — P3
1. *Ce:* fiecare item din plan are pe lângă data postării 4 repere: text aprobat, imagini generate, verificate, postat. Repere calculate din slot (ex. text aprobat cu 2 zile înainte, imagini cu 1 zi înainte).
2. *De ce:* mutările de zi s-au repetat (`STARE.md:134–137, 203–204, 209`: itemuri mutate, uitate sau «nu am avut timp»). Nu e analiză de performanță: privește lanțul de lucru dinaintea postării.
3. *Beneficii:* orchestratorul și ea văd devreme ce nu se mai poate termina; mutările se decid cu o zi înainte, nu în ziua postării.
4. *Cum:* coloane în fișierul planului (B1); directorul le completează la plan (`prompts/director_marketing.md`, Sarcina 2), nu schimbă ritmul din `content_strategy.md` (4/săptămână, țintă).
5. *Prioritate:* P3. Decizie ea: dacă vrea repere cu date în plan.

**C4. Rularea în paralel a perechii `verificator-fapte` + `auditor-copywriting` (Partea A)** — P2 (Decizie ea)
1. *Ce:* cele două citesc deja aceeași versiune, fără reparații între ele (decizia ei din 24.11, `CLAUDE.md` «Bucla de reparație»); deci ar putea rula simultan. Partea B a auditorului citește și `<continut>.fapte.md` (`auditor-copywriting.md:21`), deci rămâne după `verificator-fapte`; Partea A (orbă) e independentă.
2. *De ce:* timp de așteptare mai mic; nu schimbă ce se verifică.
3. *Beneficii:* lanțul scurt cu o etapă; mai puține pauze între agenți.
4. *Cum:* excepție de la «lucrăm pe rând» (`CLAUDE.md`, 11.10: «fără rulări în paralel pe același conținut»). Fișa lui `auditor-copywriting` spune că Partea A «primește doar fișierul cu ecrane», deci ordinea orb → B rămâne.
5. *Prioritate:* P2. **Atenție:** regula «pe rând» e decizia ei explicită; fără «da» din partea ei nu se schimbă. Nu e conflict nou (24.11 nu o menționează), ci o propunere.

## 5. Planul de îmbunătățire (ordine de execuție propusă)

| Faza | Ce intră | De la ea | Se aplică prin |
|---|---|---|---|
| 0 (fără modificări) | Ea răspunde la deciziile din §6 (D1–D8). Nimic nu se implementează înainte. | D1–D8 | — |
| 1 (cost mic, impact mare) | A1 (lot de închidere a restanței, inclusiv K1–K9), A5 (poartă la pornirea agenților), B7 (cine salvează raportul), A2 (registru de decizii) | aprobarea textelor exacte | protocol, apoi eu rulez pe lot (pasul 5) |
| 2 (unelte) | A3 (control mecanic scriptat), B5 (lint de reguli), apoi A4 (format cu blocuri) și B2 (fișierul «ACUM») | aprobarea unui folder `scripts/` și a formatului | `unelte.md` + `orchestrator.md`, apoi test pe un item |
| 3 (organizare) | B1 (panou de stare), B3 (registru de produse), A6 (dubluri fișă↔prompt), B4 (ghid vizual), B6 (arhivare `audit/`) | aprobare pe fișier (mutări), decizii vizuale | protocol + aprobare explicită pe fișier |
| 4 (explorare) | C1, C2, C3, C4 | fiecare separat | test pe un singur item înainte de generalizare |

Ordinea ține seama că regulile ei din 14.11 («Lăsăm auditorul când spun eu»): nu rulez din proprie inițiativă; la fiecare fază cer rularea ei.

## 6. Decizii care îi aparțin Andreei (grupa 4)

- **D1.** Aprobi lotul A1 ca text exact (îl pregătesc la cererea ta)? Include K1–K9 și cele 14 puncte din raportul de lot.
- **D2.** Un fișier nou «Decizii în vigoare» (A2) care înlocuiește rolul lui `LIMITE-CE-POT-FACE.md`, sau păstrezi `LIMITE` și îl ancorăm doar în ordinea de citire?
- **D3.** Alt textul, hashtag-urile și titlul TikTok intră în scopul lui `verificator-fapte`/`auditor-copywriting`? (D1 din raportul de lot; K3, `verificare.md:205`.)
- **D4.** `abordare-noua/00:13` și `02:3` («Planul e pe pauză») se actualizează? (sunt cuvintele tale din 14.11; nu le editez.)
- **D5.** Unelte scriptate (`scripts/`, A3, B5): da/nu. Scriptul raportează, nu decide.
- **D6.** Format cu blocuri delimitate pentru fișierele executanților (A4): da/nu.
- **D7.** Rularea în paralel a perechii de verificare (C4): da/nu (e decizia ta din 11.10).
- **D8.** Cele vizuale (B4): ce se aplică la carusele între `07` și `identitate_vizuala.md`, stilul pentru Beauty Diaries, excepția The Beauty Club.
- **D9.** Mutări de fișiere (B1 istoricul din `STARE.md`, B6 arhivarea din `audit/`): aprobare pe fișier sau lot numit.

## 7. Constatările pe grupe (cerința fișei, §2 pct. 12)

**Grupa 1 — confirmate direct în sursă:** §2 pct. 1–7 (rd. citate); §3 K1, K2 (rd. din GRESELI, auditor, orchestrator), K3, K4, K5, K7 (`director_marketing.md:75`, `STARE.md:6,39,54`), K8 (absența din `CLAUDE.md` și `orchestrator.md`), K9; descrierea dublurilor `agent-carusel.md` ↔ `instagram_carousel_prompt.md` (A6); lipsa uneltei de rulare la `auditor-copywriting` (rd. 4); dimensiunile fișierelor (STARE 223 rd., preferinte 225 titluri și peste 1316 rd., `audit/` peste 70 de fișiere).

**Grupa 2 — neconfirmate (n-am citit sursa):**
- N1. K6: textul intrării din 18.11 («Ordinea fluxului», `preferinte.md` ~rd. 1218) — citat doar prin `STARE.md:45` și `LIMITE-CE-POT-FACE.md:9`.
- N2. Dacă `jurnal-delegari.md` e completat la zi după 15.11 (am citit doar rd. 1–40).
- N3. Dacă dublarea fișă↔prompt există și la post/photo/reels/stories (prompturile necitite).
- N4. Dacă `limba_romana_beauty.md` («Cuvinte de evitat») poate fi tradus într-o listă folosibilă de script (necitit).
- N5. Cât de regulat e `produse_incercate.md` pentru un index automat (necitit).
- N6. Dacă hook-uri sau setări utilizator în afara repo-ului (`~/.claude`) există (în repo: nu).

**Grupa 3 — ipoteze:**
- I1. Că majoritatea timpului de lanț (`orchestrator.md`, ținta ~5–6 apeluri) se pierde în copieri și reparații, nu în verificări (indicii: `STARE.md:35`, 8 rulări; nu am măsurat).
- I2. Că un format cu blocuri delimitate reduce diferențele de copiere (A4).
- I3. Că registrul de decizii (A2) nu devine o copie divergentă dacă conține doar trimiteri.
- I4. Că rularea în paralel (C4) nu schimbă calitatea, fiindcă citesc aceeași versiune (nesperimentat).

**Grupa 4 — decizii ale Andreei:** D1–D9 de mai sus.

## 8. Ce NU am făcut (limite declarate)

- Nu am analizat performanța postărilor (statistici, ce funcționează pe platforme): exclusă prin adăugirea ei din 24.11. Ideile C3 și A5 privesc doar lanțul de producție.
- Nu am citit `outputs/` (regula fișei mele); concluziile despre procesul real vin din `STARE.md`, `preferinte.md` rd. 1270–1316, `jurnal-delegari.md` rd. 1–34 și rapoartele de audit.
- Cifrele de timp/economie nu sunt măsurate; beneficiile sunt formulate calitativ.
- Nu am verificat dacă A3 poate fi rulat în mediul ei (script Python: PIL e deja folosit de orchestrator, `unelte.md:11–13`, deci Python există; nu am rulat nimic).

## 9. Reguli verificate (✓/✗)

- Pasul 0 (tip → surse) fără conflict între reguli: ✓ în fișierele citite (`CLAUDE.md`, GRESELI 17, `verificare.md` §0, fișele); excepția rămasă: K3 (fișa `verificator-fapte` vs scopul din 24.11: ✗ în text, rezolvat de decizia din 24.11).
- Contradicții: ✗ (K1–K9, în sursă).
- Reguli învechite: ✗ (K7, `director_marketing.md:75`, `STARE.md:6,39,54`).
- Ordinea de prioritate aplicată: ✓ (`abordare-noua/` și deciziile 14.11+ în față; la K1 câștigă `07`; la K2, K4–K6, K9 câștigă 18.11/24.11).
- Dubluri care pot diverge: ✗ (A6; `LIMITE-CE-POT-FACE.md` vs `preferinte.md`; fișa `auditor-copywriting` copiază cele 11 puncte din `verificare.md`, declarat explicit în `CLAUDE.md`, «Loc unic»: ✓ ca regulă, ✗ ca povară de întreținere).
- Trimiteri rupte: ✓ în fișierele citite (nu am găsit trimiteri la fișiere inexistente); ✗ ancore lipsă la K8 (nu sunt trimiteri rupte, ci fișiere fără trimitere către ele).
- Reguli imposibile: ✗ parțial: `auditor-copywriting.md:72` («numeri») fără unelte de rulare (se poate «prin citire»; fezabil, dar fragil); K9 (agenții spun că nu pot scrie rapoartele; `STARE.md:48`).
- Sursă și statut: ✗ pentru `LIMITE-CE-POT-FACE.md`/`sablon-PENTRU-ANDREEA.md` (fără intrare dedicată în rd. 1270–1316; restul jurnalului necitit → NEVERIFICAT).
- Aceeași sarcină, instrucțiuni diferite: ✗ (K2, K5, K6, K9).
- BLOCANT marcat: nu există conflict nerezolvabil în siguranță; excepția 14.11 aplicată.
- Evidență citit/parțial/necitit: ✓ (§1). Verificare completă: ✗ (declarat NEVERIFICAT).
- Fiecare propunere are cele 5 elemente cerute (ce, de ce, beneficii, cum, prioritate) și grupare pe impact: ✓ (§4).
- Nu am modificat nicio regulă și n-am atins `outputs/`: ✓ (scris doar acest fișier în `content_agent/audit/`).
- Dezvoltarea observațiilor (`REGULI-COMUNE.md` §1): nu se aplică.
- Git / publicare: nu se aplică (nu am făcut).
