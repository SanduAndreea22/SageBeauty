# Audit reguli dupa schimbarile aprobate de Andreea la 2026-10-06 — G (auditor-reguli)

**Verdict: CONFLICTE** (10 constatari: 3 serioase, 4 medii, 3 minore). Nu am modificat nicio regula. Nu am citit continutul din `outputs/` (am listat doar numele fisierelor ca sa verific trimiterile).

Schimbarile verificate: (1) feedbackul devine regula doar cu aprobarea ei; (2) scos „cea mai noua regula castiga"; (3) arhitectura A–H, cate un agent pe litera.

## Ce a iesit curat
- **Ramasite din regula veche „cea mai noua castiga":** nu mai exista ca regula activa. Aparitiile „cea mai noua" din `CLAUDE.md:41`, `reguli_imagini.md:6`, `preferinte.md:13` si din fisele agentilor sunt formularea NOUA („NU castiga automat cea mai noua").
- **„notez SINGUR":** apare doar in `preferinte.md:83`, marcat explicit „ÎNLOCUITĂ la 2026-10-06, rămâne ca istoric". Corect.
- **„devine punct nou":** `CLAUDE.md:84` e deja corectat („se PROPUNE Andreei ... dupa aprobarea ei explicita"). Citatul vechi mai apare doar in `preferinte.md:194`, ca descriere a ce a fost inlocuit. Corect.
- **Feedback → regula:** `CLAUDE.md:42`, `ai_system_manager.md:112` si `preferinte.md:194` spun acelasi lucru; nu se contrazic.
- **Fisele A–H:** responsabilitatile si limitele din `ai_system_manager.md` Partea II sunt in fisele B, C, D, E, F (la sectiunea „Completari aprobate", `qa-text.md:24-27`), G si H. Pentru A, vezi pct. 7.
- **Trimiteri rupte:** nu am gasit. Exista: `ai_system_manager.md`, `haine_folosite.md`, `despre_mine.md`, `produse_incercate.md`, `profilul_meu.md`, `knowledge/curs/*` (notite, prompturi_ziua2, hook-lab-20), `knowledge/poze/`, toate cele 7 rapoarte `2026-10-06-*` citate de agenti, `outputs/log.md`, `outputs/idei_in_asteptare.md`. Singura trimitere neclara: pct. 6.

## Constatari

### 1. [SERIOS] Ordinea de prioritate difera intre fisiere, iar `preferinte.md:195` afirma ceva neadevarat
- Varianta noua (cu `ai_system_manager.md` pe locul 2): `preferinte.md:195`; `research.md:18`, `strategie-editorial.md:18`, `creare-continut.md:18`, `continut-vizual.md:18`, `auditor-reguli.md:18`, `analiza-crestere.md:18`.
- Varianta veche (fara `ai_system_manager.md`): `CLAUDE.md:41`, `reguli_imagini.md:5-6`, `preferinte.md:13` (regula 9 de sus), `director-marketing.md:17`, `verificator.md:16`, `agent-carusel.md:16`, `agent-postare.md:19`, `agent-poza.md:16`, `agent-stories.md:16`, `agent-reels.md:15`, `corector-logica.md:45`, `qa-text.md:22`, plus fisele supersedate `strategie-analiza.md:28` si `continut.md:25`. `verificator-fapte.md` si `verificator-imagini.md` nu au deloc linia de prioritate.
- `preferinte.md:195` citat: „Actualizat în `CLAUDE.md`, `reguli_imagini.md`, regula 9 de sus și în fișele tuturor agenților." Nu e adevarat pentru niciuna dintre aceste locuri.
- `CLAUDE.md:42` se contrazice cu `CLAUDE.md:41`: spune ca specificatia A–H „are prioritate fata de instructiunile operationale", dar lista de prioritate de pe linia 41 n-o contine.
- **Castiga:** `ai_system_manager.md:3` (prioritate la schimbari structurale) + `preferinte.md:195` (aprobat de Andreea 06.10) + `CLAUDE.md:42`. Ordinea corecta: Andreea acum › `ai_system_manager.md` (schimbari structurale) › `reguli_imagini.md` (imagini) › `CLAUDE.md` › `preferinte.md`.
- **Corectura:** definesti ordinea o singura data in `CLAUDE.md:41` (varianta din `preferinte.md:195`). In `reguli_imagini.md:5-6`, `preferinte.md:13` si in fiecare fisa, inlocuiesti lista cu trimitere: „ordinea: vezi `CLAUDE.md`, sectiunea Reguli de continut". Fisele vechi si `qa-text.md:22` primesc si „CONFLICT REGULI: ..." si „nu isi acorda singur permisiuni" (le lipsesc la `qa-text`).
- **Fisiere:** `CLAUDE.md`, `reguli_imagini.md`, `preferinte.md`, `.claude/agents/*` (cele listate mai sus).

### 2. [SERIOS] Lungimea caption-ului IG: trei reguli diferite, doua chiar in acelasi fisier
- `instagram_post_prompt.md:8-9`: „Limita de 3-5 propoziții rămâne". `instagram_post_prompt.md:50`: „O SINGURA FRAZA din 2026-10-01". Se bat in acelasi prompt (`agent-postare`).
- `preferinte.md:152`: caption o singura fraza la carusele noi. `preferinte.md:154`: „caption 3-5 propoziții rămâne limita". `preferinte.md:153` + `content_strategy.md:36`: postarea cu o singura poza are 2-4 propozitii.
- `verificare.md:52`: „O SINGURA FRAZA pentru postarile noi", fara distinctie carusel / postare cu o poza, deci contrazice 153 pentru postarile single-photo. `instagram_reels_prompt.md:64` cere 3-5 propozitii (reels doar la cerere; neutru).
- **Castiga:** intre intrari din `preferinte.md` (152 vs 154) NU se alege dupa data. Se opreste fluxul afectat si se cere decizia Andreei. Propunere de intrebare: „Caption IG = o fraza la carusele; 2-4 propozitii la postarea cu o singura poza. Confirmi?" (asta e deja sensul `preferinte.md:153`).
- **Corectura dupa decizie:** `instagram_post_prompt.md:8-9` si `:50` aliniate; `verificare.md:52` cu doua cazuri; `preferinte.md:154` marcat „valabil pana la 01.10, inlocuit de 152/153".

### 3. [SERIOS] Aceeasi sarcina, instructiuni diferite: cine scrie promptul de imagine
- `creare-continut.md:12` (D): „Promptul de imagine NU il scrii tu: il scrie `continut-vizual` (E)". `continut-vizual.md:13` (E): livreaza `<nume>.vizual.md` cu prompturi complete.
- Dar D are ca sabloane (`creare-continut.md:9`) `instagram_carousel_prompt.md`, `instagram_post_prompt.md`, `instagram_photo_prompt.md`, iar acestea cer prompt de imagine in livrare: `instagram_carousel_prompt.md:117` („Imagine: [prompt complet in romana pentru ChatGPT]"), `instagram_post_prompt.md:57` („Promptul de poza complet ... O postare fara imagine nu e continut publicabil — nu livra doar caption-ul"), si tabelul `CLAUDE.md:24-27`.
- Agentii vechi (`agent-carusel`, `agent-postare`) il scriu in acelasi fisier cu textul; `verificare.md:70,85` verifica prompturile in continut. In fluxul nou, ele sunt in `.vizual.md`.
- **Castiga:** nicio regula de rang superior nu decide (ambele sunt la nivel de fisa/prompt). Decizie pentru Andreea / coordonator.
- **Corectura propusa:** o nota in fisa lui D: „Din sabloane, sectiunile 'Imagine/prompt de poza' le ignori; le face E." Si, in `verificare.md:70,85`, „(in fluxul nou: in `.vizual.md`)". Nu modific sabloanele, ca agentii vechi raman intacti.

### 4. [MEDIU] Alegerea hook-ului si avizul strategic final nu au responsabil in fluxul A–H
- `CLAUDE.md:100` si `preferinte.md:92`: executantul propune min. 5 hook-uri, **directorul** il alege. `CLAUDE.md:98`: directorul da avizul final strategic.
- Fluxul nou (`CLAUDE.md:103`): B → C → D → E → F, fara pas de alegere a hook-ului sau de aviz final. `creare-continut.md:11` propune min. 5 variante, dar nimeni nu alege. `continut.md:20` (supersedat) spunea „din care alege strategia", dar agentul `strategie-analiza` e supersedat.
- **Castiga:** `preferinte.md:92` ramane valabila pentru fluxul vechi (cel folosit la livrare, `CLAUDE.md:103`). Pentru fluxul nou e o responsabilitate neacoperita (`ai_system_manager.md:58` cere sa fie semnalata).
- **Corectura propusa (cere aprobare, schimba rolul unui agent):** in `strategie-editorial.md` (C) „alege hook-ul dintre cele 5 ale lui D si da avizul strategic final"; sau o nota in `CLAUDE.md:103`.

### 5. [MEDIU] Cercetare pe web: regula Andreei vs fisele noi
- `preferinte.md:46` (Andreea, 27.09): ce se afla public (cum se foloseste un produs) agentul cauta singur pe web, cu sursa. Fisele: `creare-continut.md:10` „fara web", `strategie-editorial.md:10` „fara web", `research.md:10` web doar pentru cercetare aprobata explicit.
- Rezultat: in fluxul nou nimeni nu poate cauta singur o informatie generala fara aprobare de fiecare data.
- **Castiga:** `preferinte.md:46` a fost spusa de Andreea, dar pe aprobarea cercetarii B s-a stabilit separat (zona 3-4, `2026-10-06-audit-zonele-3-4-cercetare-publica.md`; nu l-am citit). Cer decizie.
- **Corectura propusa:** o linie in `research.md`/`creare-continut.md`: „Informatii generale despre produse: le ceri lui B (cu sursa) sau le marchezi `[DE CAUTAT]`; nu inventezi."

### 6. [MEDIU] Referinte la agenti supersedati si ambiguitati de agenti
- `qa-text.md:18`: „raportul merge la `continut` (corecturi)". `continut` e SUPERSEDAT (`continut.md:7`, `CLAUDE.md:103`). Corect: `creare-continut` (D) pentru text si `continut-vizual` (E) pentru prompturi. **Fisier:** `.claude/agents/qa-text.md`.
- `CLAUDE.md:93` listeaza doar agentii vechi + 3 noi si spune „Fiecare fisa trimite la fisierul lui din `prompts/`"; fisele B–H nu trimit la `prompts/` (D si E doar la sabloane). `CLAUDE.md:102`: „Agentii noi (2026-10-04): `verificator-imagini`, `verificator-fapte`, `auditor-reguli`", dar agentii cu adevarat noi sunt cei de la `CLAUDE.md:103`. **Corectura:** `CLAUDE.md:93,102` aliniate la `CLAUDE.md:103`.
- `preferinte.md:192` descrie arhitectura cu 5 agenti si crearea `strategie-analiza`/`continut`; `preferinte.md:196` o inlocuieste, dar `:192` nu are marcajul „ÎNLOCUITĂ". **Corectura:** marcaj de istoric, ca la `:83`.
- `verificare.md:118-122` cere explicit `corector-logica`, `verificator-fapte` (agenti vechi), fara a mentiona `qa-text` (F), care ruleaza deja in test paralel (`qa-text.md:7`). Daca `qa-text` e rulat, `verificare.md` ii cere o verificare pe care o face alt agent. **Corectura:** o nota in `verificare.md` §6: „sau `qa-text`, in fluxul nou".
- `analiza-crestere.md:13` trimite la „`outputs/log.md`-ul de performanta": nu exista un fisier de performanta separat (in `outputs/` exista doar `log.md` si `idei_in_asteptare.md`). Neclar; **corectura:** „randul din `outputs/log.md`" sau fisier indicat explicit.

### 7. [MEDIU] Agentul A (coordonator) nu are responsabilitati si limite scrise in niciun fisier operational
- `ai_system_manager.md:273-276` (A) are responsabilitati si limite („Nu își acordă singur permisiuni noi"). `CLAUDE.md:103` il numeste „rol in sesiune, fara fisier agent"; `CLAUDE.md:95-99` descrie orchestratorul doar ca cel care „repara ce e cazul, face git". Singura limita explicita pentru el e `CLAUDE.md:42`/`:104`.
- Conflict de litere: `CLAUDE.md:71-79` (ACTION: A=Aim, C=Context, T, I, O, N) foloseste aceleasi litere ca A–H (`CLAUDE.md:103`: A coordonator, C strategie etc.). „Litera C" e ambigua.
- **Corectura propusa:** in `CLAUDE.md:103` o fraza: „A = coordonatorul; responsabilitatile si limitele lui: `ai_system_manager.md` Partea II, A (nu implementeaza schimbari structurale fara aprobare)"; si „ACTION" redenumit „cadrul ACTION" cu litere scrise ca „ACTION-A" etc. sau renuntat la litere in text.

### 8. [MINOR] Poarta G „inainte de aplicarea oricarei modificari de regula" nu e in niciun pas operational
- `CLAUDE.md:103` spune „G la cerere si inainte de aplicarea oricarei modificari de regula"; `auditor-reguli.md:11` pct. 4 la fel. `verificare.md:129` (cand se schimba o regula) si `CLAUDE.md:84` (revizie periodica) nu prevad pasul. Schimbarile de azi au fost aplicate si abia apoi auditate (acest raport).
- **Corectura:** in `verificare.md:129` si in „Revizie periodica" (`CLAUDE.md:81-84`): „inainte de aplicare: `auditor-reguli` compara propunerea cu regulile existente".

### 9. [MINOR] Reguli si cifre invechite, nemarcate (neatinse de schimbarile de azi, dar G le cauta)
- Comentariu fixat TikTok: `plan_continut.md:29` inca cere „randul 'Toate notele mele sunt pe IG' in comentariul fixat TikTok"; anulat de Andreea la `preferinte.md:77` (30.09). La `plan_continut.md:111` e taiat corect, la `:29` nu.
- Cifre platite folosite ca dovada: `preferinte.md:44` („rata de like de 4-11 ori mai mare ... Coincide cu datele"), `plan_continut.md:48` („'Dau note' 9,3% like vs carusele-sfat 0,8-1,6%") si `:147` („9,3% like"). Andreea a corectat la `preferinte.md:166` si `content_strategy.md:99`: aceste cifre sunt in mare parte platite si nu se mai folosesc ca dovada. `content_strategy.md:99` are nota de corectura, celelalte nu.
- Intrari invechite fara marcaj in `preferinte.md`: `:40` (share in Story obligatoriu) si `:45`/`:42` (Varianta Threads) — inlocuite la `:47`, dar nemarcate; `:94` si `:99` (varianta B, poze reale preferate; respinse la 04.10 si inlocuite de `reguli_imagini.md`, cum recunoaste `verificare.md:87`), spre deosebire de `:169-170` care sunt marcate. `unelte.md:14` „Publicare Instagram (feed, Stories)" (Story oprit, `unelte.md:18` il mentioneaza ca istoric).
- **Corectura:** marcaje „ÎNLOCUITĂ ..." (ca la `preferinte.md:83`) si o nota de corectura la cifre; `plan_continut.md:29` taiat. Doar cu aprobarea ei.

### 10. [MINOR] Dubluri care pot diverge — propunere de loc unic
- **Ordinea de prioritate:** scrisa in ~20 de locuri (pct. 1). Loc unic: `CLAUDE.md:41`.
- **„Platforme TikTok + IG, fara Threads/Story/comentariu fixat":** repetata in antetul fiecarui prompt din `prompts/` (ex. `instagram_post_prompt.md:11-15`, `instagram_carousel_prompt.md:6-9`, `instagram_photo_prompt.md:15-18`, `director_marketing.md:4-7`, `instagram_stories_prompt.md:12-15`), in fiecare fisa veche, in `CLAUDE.md:13`, `verificare.md:11`, `unelte.md:18`, `plan_continut.md:34`. Loc unic: `CLAUDE.md:13`.
- **Reguli de imagini:** corect deja centralizate in `reguli_imagini.md`; dar `CLAUDE.md:44`, `unelte.md:10-12`, `verificare.md:133-136`, `preferinte.md:186` le repeta partial. Acceptabil (sunt trimiteri), atat timp cat nu adauga text normativ propriu.
- **Profilul strategic:** `CLAUDE.md:43` spune ca profilul castiga fata de `brand.md`, `audience.md`, `content_strategy.md`, dar nu spune unde sta fata de `CLAUDE.md` si `preferinte.md`; `continut.md:16` spune doar „la conflict castiga profilul". Locul lui in ordinea de prioritate e nedefinit. **Corectura:** o fraza in `CLAUDE.md:41`.

## Reguli imposibile
Nu am gasit reguli care sa ceara ce echipa nu poate face (generarea de imagini, imagini netrimise, publicare). Doua observatii mici: (a) D nu are web (`creare-continut.md:10`) dar trebuie sa propuna melodii „reale" (`:13`): se rezolva prin `[DE APROBAT]` + cautarea ei in TikTok (`preferinte.md:128`), deci acceptabil; (b) `CLAUDE.md:26` mentioneaza generare ElevenLabs prin Chrome, dar reels sunt doar la cererea ei, deci neutru.

## Ordinea de rezolvare recomandata (propunere pentru coordonator → Andreea)
1. Pct. 1 (prioritate) — corectura mecanica, cu aprobare.
2. Pct. 2 si 3 — cer decizia ei (o intrebare scurta fiecare).
3. Pct. 4, 5, 7 — propuneri de schimbare de rol/fisa: se prezinta si se asteapta aprobarea.
4. Pct. 6, 8, 9, 10 — curatenie; dupa aprobare, o singura trecere.

## Limite ale auditului
Am citit integral: `CLAUDE.md` (content_agent), `ai_system_manager.md`, `preferinte.md`, `verificare.md`, `unelte.md`, `reguli_imagini.md`, `prompts/README.md`, `instagram_post_prompt.md` (randurile 1-100) si fisele: research, strategie-editorial, creare-continut, continut-vizual, qa-text, auditor-reguli, analiza-crestere, strategie-analiza, continut, director-marketing, verificator, agent-carusel, corector-logica, verificator-fapte, verificator-imagini. Pentru restul (promptul director, reels, stories, photo, carousel, `tone_of_voice.md`, `content_strategy.md`, `plan_continut.md`, `identitate_vizuala.md`, `brand.md`, `audience.md`, profilul strategic, fisele `agent-postare`, `agent-poza`, `agent-stories`, `agent-reels`) am folosit cautari pe cuvinte-cheie, nu lectura integrala: pot exista contradictii acolo pe care nu le-am vazut. Randurile lungi omise de unealta de cautare (ex. `plan_continut.md:52,54,96`, `content_strategy.md:36`) nu au fost verificate integral.
