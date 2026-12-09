# Audit fișier cu fișier, nr. 19: `content_agent/prompts/README.md` (17.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-17-2130-auditor-reguli-fisier-19-prompts-readme.md` (cuvintele Andreei: «Vreau sa stergi tot ce tine de vechea abordare», «verifice fișierele unul câte unul», «Aleg A», «Da, pornește README.md» pentru folderul prompts). Domeniul: doar acest fișier (64 de rânduri), comparat cu `content_agent/context/abordare-noua/` (câștigă la conflict) și cu locurile unice. N-am modificat nicio regulă, n-am atins `outputs/`, n-am rulat git. Rapoartele anterioare nu sunt suprascrise.

Numerotare: rândurile sunt cele din `content_agent/prompts/README.md` (r.1–64), citit cu `Read`.

## VERDICT: CONFLICTE (0 BLOCANT). Verificare incompletă (NEVERIFICAT pentru fișierele necitite, secțiunea C); fără verdictul CURAT

- **Niciun BLOCANT.** Fiecare punct are un câștigător clar (loc unic sau regulă a ei).
- **Față de vechea abordare:** grep în README pe `Threads|Canva|pilon|piloni|80/20|comentariu fix|Story obligatoriu|Glow Diary|procent` = 0 rezultate. README nu cere nimic din vechea abordare (piloni, procente, ritm fix, Story obligatoriu, Threads, Canva, poză reală ca rezervă). Stories apar corect: la cererea ei (r.27, r.30–31), în acord cu `REGULI-COMUNE.md` r.18 și cu `instagram_stories_prompt.md` r.14 și r.17. Planul pe pauză nu e pomenit, deci nu se bate cu `CLAUDE.md` r.58.
- Nepotrivirile sunt: copii ale regulilor din locuri unice care au rămas în urmă (ordinea de citire, ordinea „pachetului”, lista întrebărilor permise, Studio), o secțiune care ocolește protocolul de reguli (r.49–52) și două secțiuni învechite sau fără sursă (r.54–56, r.58–64).

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. r.3: ordinea de citire e scrisă altfel decât în locul unic**
- `prompts/README.md` r.3: «> Citește întâi `content_agent/GRESELI-CARE-NU-SE-REPETA.md`, apoi `content_agent/context/abordare-noua/00-CITESTE-ma.md`, apoi `content_agent/CLAUDE.md` (ordinea unică de citire; orchestratorul îl citește integral, agenții din `.claude/agents/` urmează lista din fișa lor).»
- `content_agent/CLAUDE.md` r.7: ordinea unică = 1. GRESELI → 2. `00` → 3. `REGULI-COMUNE.md` (citit de toți agenții) → 4. fișa agentului și lista ei (din `CLAUDE.md`, «orchestratorul și `auditor-reguli` îl citesc integral») → 5. profilul → 6. restul; `orchestrator.md` imediat după `00`; `STARE.md` la început de sesiune. `REGULI-COMUNE.md` r.3: aceeași ordine.
- Rezultat: README sare pasul 3 (`REGULI-COMUNE.md`), pune `CLAUDE.md` în locul lui și nu pomenește `auditor-reguli` (citește `CLAUDE.md` integral). Cine citește doar README nu ajunge la `REGULI-COMUNE.md`. Rândul «Ordinea unică» din `CLAUDE.md` spune că celelalte fișiere doar trimit acolo.
- Câștigă: `content_agent/CLAUDE.md` r.7 (loc unic).
- Corectură propusă, `prompts/README.md` r.3: «> Ordinea de citire: `content_agent/CLAUDE.md`, primul bloc, «Ordinea unică de citire» (loc unic; GRESELI → `abordare-noua/00` → `REGULI-COMUNE.md` → fișa ta).» (Trimitere fără listă: nu mai poate rămâne în urmă.)

**2. r.34–37: ordinea „pachetului” fără excepția 22.10**
- `prompts/README.md` r.36–37: «Poți cere și mai multe deodată ("vreau tot pachetul pentru ideea X"; definiția „pachet”: `content_agent/CLAUDE.md`, «Rutare») — atunci rulează agenții ceruți, în ordine: poză → postare → reel/carusel → stories.»
- `content_agent/CLAUDE.md` r.38–41: aceeași ordine, plus «excepție, 22.10: la o poză singură cu text scurt pe ea, textul îl scrie `agent-postare`, deci ordinea e postare → poză».
- Rezultat: README dă ordinea fără excepție, deși chiar rândul din «Loc unic» (r.121) spune că README «doar trimite». Definiția „pachet” e corect delegată (r.36), ordinea nu.
- Câștigă: `content_agent/CLAUDE.md` «Rutare» (loc unic).
- Corectură propusă, r.35–37: după «conform `content_agent/CLAUDE.md`, «Rutare»» propoziția cu „mai multe deodată” devine: «Poți cere și mai multe deodată («tot pachetul pentru ideea X»); definiția „pachet”, ordinea și excepțiile: `content_agent/CLAUDE.md`, «Rutare».»

**3. r.47: lista întrebărilor permise diferă de locul unic și conține una fără sursă**
- `prompts/README.md` r.47: «Claude te intreaba doar daca tipul continutului (experienta / educational / mixt) e neclar, pentru aprobarea unei experiente propuse de agent (21.10), pentru alegerea ideii sau pentru acordul de generare; altfel nu iti pune intrebari de fapt.»
- `GRESELI-CARE-NU-SE-REPETA.md` r.11 (regula 5, listă): planul nou / aprobarea planului; aprobarea unei experiențe PROPUSE; tipul neclar; formatul cererii neclar; alegerea ideii; poza lipsă a unui produs real; sensul unei note imposibil de stabilit; delegarea neclară; excepția Studio (ea nu e întrebată între pași, doar punctual). `orchestrator.md` r.24 (pct. 4): aceeași listă. Întrebările le pune doar orchestratorul, nu «Claude».
- Rezultat: „acordul de generare” nu apare în nicio altă listă (nici GRESELI r.11, nici `orchestrator.md` r.24; grep pe «acord|generare» în GRESELI, `orchestrator.md`, `CLAUDE.md`, `verificare.md` nu găsește o întrebare de acest fel); README adaugă o excepție pe care locul unic nu o are și omite cinci care există (plan, format neclar, poza lipsă, sens imposibil, delegare neclară) plus Studio.
- Câștigă: GRESELI r.11 (regula 5) și `orchestrator.md` r.24 (loc unic).
- Corectură propusă, r.47: «Dacă nu dai destule detalii, nu ți se pun întrebări de fapt; ce se poate întreba (și doar prin orchestrator) e în lista din `GRESELI-CARE-NU-SE-REPETA.md`, regula 5.» **Text de aprobat de ea** (scoate o regulă din README; dacă „acordul de generare” este o cerință reală a ei, trebuie să apară în GRESELI 5, nu în README: decizia ei, Grupa 4, pct. 1).

**4. r.49–52: „Când actualizezi contextul” ocolește protocolul de reguli**
- `prompts/README.md` r.51–52: «Daca schimbi produse incercate sau reguli de ton, editezi fisierul din `content_agent/context/` sau `content_agent/knowledge/` aici, in repo — repo-ul ramane sursa de adevar.»
- `content_agent/CLAUDE.md` r.97 (protocol, 6 pași): auditorul, raport integral către ea, aprobarea pe textul exact, aplicare doar a textului aprobat, auditorul după aplicare, notare în `preferinte.md`. `orchestrator.md` r.12 (pct. 6): «Nicio modificare, ștergere, mutare sau arhivare de fișiere fără aprobarea ei explicită»; r.33: nu aplică modificări de reguli fără protocol. `/CLAUDE.md` r.9: deciziile ei se salvează în `context/preferinte.md`.
- Rezultat: README spune că regulile de ton se schimbă prin editarea directă a fișierului, fără protocol, fără aprobare pe text exact și fără notare în `preferinte.md`. Un agent care îl ia literal ar sări peste pașii 1–6. Formularea e și ambiguă: cine „schimbă” (Andreea nu editează fișiere).
- Câștigă: `content_agent/CLAUDE.md` r.97 (protocol) și `orchestrator.md` pct. 6.
- Corectură propusă (text de aprobat), două variante: **V1 (recomandată, „curățenie”):** secțiunea r.49–52 se șterge (nu aduce regulă pe care `CLAUDE.md` și `/CLAUDE.md` nu o au). **V2:** înlocuită cu «Deciziile ei se salvează la locul din `/CLAUDE.md` (decizii datate: `context/preferinte.md`); regulile se schimbă doar prin protocolul din `content_agent/CLAUDE.md`, «Protocolul de gestionare a regulilor».»

**5. r.54–56: titlu învechit „Ce e automatizat prin Chrome”**
- `prompts/README.md` r.54: «## Ce e automatizat prin Chrome»; r.56: «**Reels:** nimic nu se genereaza prin Chrome; colajul se genereaza in ChatGPT, iar videoul in Gemini sau CapCut AI, de catre Andreea.»
- `unelte.md` r.17–18: colajul = ChatGPT (Andreea), video = Gemini sau CapCut AI (Andreea); `orchestrator.md` r.42: «orchestratorul nu generează în aplicații». Grep pe `Chrome` în tot repo-ul, fără `audit/` și `outputs/`: apare doar în acest fișier (r.54, r.56). Nicio unealtă activă nu e „prin Chrome”.
- Rezultat: titlul promite o automatizare care nu există și nicio regulă activă nu mai folosește Chrome; singurul rând de sub el repetă `unelte.md` r.17–18 (nu contrazice).
- Câștigă: `unelte.md` (loc pentru unelte).
- Corectură propusă (text de aprobat): șterge secțiunea r.54–56 (conținutul e în `unelte.md`), sau titlul devine «## Ce face Andreea manual (Reels)» cu trimitere «`unelte.md`». Recomandare: ștergere.

**6. r.58–64: „Ce nu e construit inca” dublează `unelte.md` și `CLAUDE.md`, plus „Buffer/Meta API” fără sursă**
- `prompts/README.md` r.60–62: «Postare directa pe Instagram — agentii genereaza doar continutul, nu publica nimic automat. Publicarea ramane manuala (copy-paste) sau printr-un instrument separat (Buffer/Meta API), daca se decide ulterior.»; r.63–64: «Generare efectiva de imagine — echipa produce doar promptul text; imaginea o genereaza Andreea in ChatGPT (regulile: `context/reguli_imagini.md`).»
- `content_agent/CLAUDE.md` r.211–214 («Roadmap real»): aceleași două puncte, fără Buffer/Meta API. `unelte.md` r.25–29 («Ce NU poate face agentul»): nu publică, nu generează imagini. `CLAUDE.md` r.69: «Nu publici nimic direct».
- Rezultat: aceeași informație în trei locuri (poate diverge). „Buffer/Meta API” nu apare în nicio altă regulă activă (grep, fără `audit/`): e o sugestie de instrument fără decizie a ei, într-un fișier citit ca instrucțiune. Nu contrazice „nu publici”, dar introduce o opțiune pe care ea nu a aprobat-o.
- Câștigă: `unelte.md` r.25–29 și `CLAUDE.md` r.69 (locuri unice).
- Corectură propusă (text de aprobat): secțiunea r.58–64 se șterge sau se reduce la «Nu e construit: publicare directă și generare de imagine; vezi `unelte.md`, «Ce NU poate face agentul».» Dacă păstrează paragraful, se scoate «sau printr-un instrument separat (Buffer/Meta API), daca se decide ulterior».

**7. r.33: „Claude citește fișierele din `context/`, `knowledge/` și `prompts/`” fără tipul conținutului**
- `prompts/README.md` r.33: «Claude citește fișierele din `context/`, `knowledge/` și `prompts/` direct din repo și rulează agentul potrivit».
- `content_agent/CLAUDE.md` r.46–50 și `REGULI-COMUNE.md` r.24: la EDUCAȚIONAL notele și părerile ei din `knowledge/` NU se citesc; `GRESELI` r.23 (regula 17): «Nu combini surse doar pentru că sunt disponibile». `REGULI-COMUNE.md` r.24: fiecare agent citește lista din fișa lui.
- Rezultat: propoziția descrie fluxul general, dar luată ca instrucțiune sugerează citirea întregului `knowledge/` la orice cerere. Nu e o contradicție directă (r.35 trimite la `CLAUDE.md`), e imprecizie.
- Câștigă: `content_agent/CLAUDE.md` («Reguli de continut», Pasul 0) și `REGULI-COMUNE.md` §4.
- Corectură propusă, r.33: «Claude rulează agentul potrivit (subagentul din `.claude/agents/`, care citește ce spune fișa lui; orchestratorul nu scrie textele, 19.10).» (Se scoate enumerarea folderelor.)

**8. r.39: Studio — copie incompletă a rutării**
- `prompts/README.md` r.39: «**Seria «Studio» (12.11):** pentru campanii creative cu produse reale spui «seria Studio» sau «campanie creativă»; regulile și fluxul sunt în `studio_campanie.md` (nu se amestecă cu cei 5 agenți de mai sus).»
- `content_agent/CLAUDE.md` r.37: cuvintele de rutare sunt «seria Studio» / «campanie creativă» / «concept creativ», cu excluderea «TikTok Studio» din cererile cu statistici; `REGULI-COMUNE.md` r.41: la Studio se folosesc `agent-carusel` (texte) și verificările existente, deci „nu se amestecă cu cei 5 agenți” nu e exact (e un flux separat care folosește unul dintre ei).
- Rezultat: README omite «concept creativ» și excluderea «TikTok Studio»; „cei 5 agenți” poate fi citit ca „niciun agent comun”.
- Câștigă: `content_agent/CLAUDE.md` r.37 (loc unic al rutării).
- Corectură propusă, r.39: «**Seria «Studio» (12.11):** cuvintele de rutare și fluxul: `content_agent/CLAUDE.md`, «Rutare», și `studio_campanie.md` (loc unic).»

### Rânduri comparate fără nepotrivire (verificate ✓)
- r.5–28 (exemple de cereri): „poză / postare / reel / carusel / stories” = cele cinci formate din `CLAUDE.md` r.25–33 ✓; cererile sunt ale ei, deci se aplică și Reels/Stories (RC §2: «Stories ... la cererea ei») ✓.
- r.30–31 («Stories se fac mereu dintr-un continut deja generat — daca nu spui pentru care, se ia cel mai recent din `outputs/log.md`») = `instagram_stories_prompt.md` r.25–36 ✓ (copie identică în substanță; același prompt adaugă „care nu are încă set de Stories” și cazul „nu există conținut” → orchestratorul întreabă, r.37–38; README e mai scurt, nu contrazice).
- r.39 trimiterea la `studio_campanie.md`: fișierul există (Glob) ✓.
- r.44 șablon „[Poza / Postare / Reel / Carusel / Stories] despre [idee]” ✓ cu `CLAUDE.md` r.25–33; nu cere „următorul item din plan” (planul e pe pauză, `CLAUDE.md` r.58) ✓.
- r.51 `content_agent/context/` și `content_agent/knowledge/` există ✓ (Glob). r.64 `context/reguli_imagini.md` există ✓ (Glob).
- r.56 „colaj în ChatGPT, video în Gemini sau CapCut AI, de Andreea” ✓ cu `unelte.md` r.17–18 și `orchestrator.md` r.42.
- r.60 „publicarea rămâne manuală” ✓ cu `unelte.md` r.19–20, `CLAUDE.md` r.69.
- r.63–64 „echipa produce doar promptul text; imaginea o generează Andreea în ChatGPT” ✓ cu `unelte.md` r.9, r.27.
- r.1 titlu, r.9 „Direct în Claude Code, pe acest repo”: nu intră în conflict cu nicio regulă citită ✓. `README.md` din rădăcină r.3 trimite la `prompts/README.md` pentru „folosire zilnică” ✓ (r.41 titlul există).
- Terminologie nouă: fișierul nu folosește „piloni”, „Story obligatoriu”, procente sau numele rubricilor ✓ (nu se aplică; rubricile nu sunt pomenite, `abordare-noua/00` r.7–9 neîncălcat).

### Grupa 2 — neconfirmate
- Dacă „Agent 1–5” și cuvintele de rutare din prompturi sunt identice cu r.33–37 din README: prompturile (în afară de `instagram_stories_prompt.md` r.1–45) nu le-am citit; sunt fișierele 20–26 din registru.
- Dacă „ordinea poză → postare → reel/carusel → stories” (r.37) mai e copiată în fișele agenților (fișele 27–40): necitite.
- Dacă `context/plan_continut.md` (ghid de pauză din 17.11) spune ceva despre rutare sau despre README: necitit; README nu pomenește planul, deci nu e vizibilă o contradicție.

### Grupa 3 — ipoteze
- README nu pomenește ruta către `director-marketing` (raport / plan nou / brief / statistici; `CLAUDE.md` r.21–23). Titlul „Cum se folosește content_agent” ar acoperi-o; omisiunea nu contrazice nimic. Nu o cer ca defect; ea poate decide dacă o vrea (Grupa 4).
- Punctele 1, 2, 3, 7, 8 vin din aceeași cauză ca în rapoartele 3 și 4: decizia s-a aplicat în fișierele numite în aprobare (`preferinte.md` r.922: «`prompts/README.md` și `CLAUDE.md` rădăcină aliniate» privește doar ordinea de citire, iar rândul de pe r.3 a rămas fără `REGULI-COMUNE.md`, adăugat la ordinea unică după 22.10), nu în toate locurile cu aceeași idee. Nu pot spune din `preferinte.md` citit doar prin grep dacă aliniarea a fost discutată pe textul exact de acum.
- Pct. 4 (editarea directă): probabil o urmă din prima formă a repo-ului (2026-09), dinainte de protocolul din 06.10 (`CLAUDE.md` r.95); nu am dovada datei, fișierul nu are sursă datată.

### Grupa 4 — decizii care aparțin Andreei
1. Pct. 3: „acordul de generare” (r.47) e o regulă a ei care trebuie mutată în GRESELI 5 sau o urmă fără sursă care se șterge? (Nu am găsit sursa în regulile citite.)
2. Pct. 4: secțiunea r.49–52 se șterge (V1) sau se înlocuiește cu trimiterea la protocol (V2)?
3. Pct. 5 și 6: secțiunile „Chrome” și „Ce nu e construit inca” se șterg complet sau se păstrează scurt cu trimitere la `unelte.md`; „Buffer/Meta API” rămâne sau se scoate?
4. Direcția README: rămâne un ghid de utilizare cu exemple (r.5–47) sau se reduce la exemple și trimiteri, fără nicio copie de regulă (în linia „curățenie” și a rândului «Rutarea» din „Loc unic”)? Recomandarea mea: a doua variantă (README = exemple de cereri + trimiteri).
5. Grupa 3: dacă vrea în README o linie către director (raport, plan nou, brief).
6. Textele exacte de la pct. 1, 2, 3, 4, 5, 6, 7, 8 cer aprobarea ei înainte de aplicare (protocolul, pașii 2–4).

## B. Ordinea de prioritate pe punct (`content_agent/CLAUDE.md`, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `content_agent/CLAUDE.md` r.7; `REGULI-COMUNE.md` r.3 | loc unic (ordinea de citire) |
| 2 | `content_agent/CLAUDE.md` «Rutare» r.38–41 | loc unic (r.121) |
| 3 | `GRESELI-CARE-NU-SE-REPETA.md` r.11 (regula 5); `orchestrator.md` r.24 | loc unic; Andreea 15.10 / 22.10 |
| 4 | `content_agent/CLAUDE.md` r.97 (protocol); `orchestrator.md` r.12 | Andreea 06.10 / 14.11 |
| 5 | `unelte.md` r.17–18 | loc pentru unelte |
| 6 | `unelte.md` r.25–29; `CLAUDE.md` r.69 | loc unic |
| 7 | `content_agent/CLAUDE.md` r.45–50; `REGULI-COMUNE.md` §4 | loc unic |
| 8 | `content_agent/CLAUDE.md` r.37 | loc unic al rutării |
`abordare-noua/` (00–06) nu contrazice niciun rând din README; nu a fost nevoie de ea ca să câștige vreun punct.

## C. Fișiere citite
**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/prompts/README.md` r.1–64 (fișierul auditat).
- `content_agent/delegari/cereri/2026-11-17-2130-auditor-reguli-fisier-19-prompts-readme.md` r.1–57.
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–45; `content_agent/CLAUDE.md` r.1–215.
- `content_agent/orchestrator.md` r.1–65; `content_agent/unelte.md` r.1–29.
- `content_agent/context/abordare-noua/01-strategie-de-crestere.md` r.1–64; `.../02-rubrici-editoriale.md` r.1–49.
- `content_agent/audit/fisier-03-content-agent-CLAUDE.md` r.1–172; `content_agent/audit/fisier-04-CLAUDE-radacina.md` r.1–113; `content_agent/audit/00-registru-fisier-cu-fisier.md` r.1–56.
- Fișa mea (`auditor-reguli`): primită integral în mesajul de pornire (nu cu `Read`).

**Parțial (intervale exacte):**
- `content_agent/prompts/instagram_stories_prompt.md` r.1–45 (`Read`).
- `content_agent/context/preferinte.md`: doar rezultatele grep-urilor pe `README`, `Threads|Canva|Chrome|...` (r.190, 880, 922 și liniile afișate); liniile lungi omise de grep nu le-am citit; r.1–939 în rest necitite (fișier „la nevoie”).
- Grep-uri în tot repo-ul (fără `audit/`, fără `outputs/` la `Chrome|Buffer|Meta API`) pe `Threads|Canva|Chrome|pilon|piloni|80/20|comentariu fix|Story obligatoriu|Buffer|Meta API`; grep pe `acord|generare` în GRESELI, `orchestrator.md`, `verificare.md`, `CLAUDE.md`, `studio_campanie.md`; grep pe `README` în repo; Glob pe `prompts/`, `context/`, `abordare-noua/`, `audit/`, `.claude/agents/`.

**Necitite (motiv):** `content_agent/verificare.md`, `context/instagram_brand_strategy_profile.md`, `context/tone_of_voice.md`, `context/limba_romana_beauty.md`, `context/reguli_imagini.md`, `context/identitate_vizuala.md`, `context/content_strategy.md`, `context/plan_continut.md`, `STARE.md`, `/CLAUDE.md` rădăcină (primit în mesajul de pornire, nu citit cu `Read`; cunoscut din raportul 4), `abordare-noua/03–06`, `prompts/` (în afară de `instagram_stories_prompt.md` r.1–45), tot `.claude/agents/` (în afară de fișa mea din mesaj) și `.claude/agents-retrase/`: cererea e pe un singur fișier (README, 64 de rânduri), comparat cu `abordare-noua/` (00–02 citite, 03–06 nu), GRESELI, REGULI-COMUNE, `CLAUDE.md`, `orchestrator.md`, `unelte.md`. Din lista obligatorie a fișei mele n-am citit tot, deci **verificare incompletă**: nu dau CURAT. Comparația README cu locurile citite integral e completă; **NEVERIFICAT**: README față de `verificare.md`, profilul strategic, `plan_continut.md` (ghidul de pauză) și `content_strategy.md`, față de `abordare-noua/03–06` și față de prompturile din folder (trimiterile din README la ele au fost verificate doar ca existență a fișierelor). `outputs/` neatins. `knowledge/` nu se aplică.

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ (pct. 4: r.49–52 vs protocol; pct. 3: r.47 vs GRESELI r.11)
- Reguli învechite: ✗ (pct. 5 titlul „Chrome”; pct. 6 „Buffer/Meta API”); ✓ pe termenii vechii abordări (grep 0: Threads, Canva, piloni, procente, Story obligatoriu, comentariu fixat)
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ (pct. 1 ordinea de citire; pct. 2 ordinea „pachetului”; pct. 3 lista întrebărilor; pct. 6 „ce nu e construit”; pct. 8 Studio)
- Trimiteri rupte: ✓ (fișierele citate există: `studio_campanie.md`, `reguli_imagini.md`, `context/`, `knowledge/`, `outputs/log.md`, `content_agent/CLAUDE.md` titlul «Rutare»); NEVERIFICAT: secțiunile titlurilor din prompturile la care README nu trimite explicit
- Reguli imposibile: ✓ (nicio regulă nu cere ceva ce echipa nu poate face)
- Sursă și statut: ✓ pentru ce are dată în text (Studio 12.11, 19.10, 21.10, 22.10…); ✗ pct. 3 („acordul de generare”) și pct. 4 (r.49–52) nu au sursă datată
- Aceeași sarcină, instrucțiuni diferite: ✗ (pct. 1 ordinea de citire, pct. 2 ordinea „pachetului”, pct. 4 cum se schimbă o regulă)
- Pasul 0 (tip → surse): nu se aplică (README nu conține Pasul 0; pct. 3 pomenește doar „tipul neclar”, compatibil cu `CLAUDE.md` r.45)
- Aliniere la `abordare-noua/` (00–02 citite): ✓ nicio cerință a vechii abordări; `abordare-noua/03–06`: NEVERIFICAT
- Reguli noi/schimbate cu sursă și statut: ✓ regulile datate au Andreea + dată; ✗ pct. 3 și 4 (vezi mai sus)
- BLOCANT marcat: ✓ (niciun conflict nerezolvabil în siguranță)
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓

## E. Pentru orchestrator
CONFLICTE, 0 BLOCANT. Verificare completă doar pentru `prompts/README.md` față de GRESELI, REGULI-COMUNE, `content_agent/CLAUDE.md`, `orchestrator.md`, `unelte.md`, `abordare-noua/00–02` (toate citite integral); NEVERIFICAT: fișierele din secțiunea C necitite.

- Texte exacte de aprobat de ea înainte de aplicare: pct. 1, 2, 3, 7, 8 (înlocuire cu trimiteri), pct. 4 (V1/V2), pct. 5 și 6 (ștergere sau trimitere). Decizii ale ei: Grupa 4, pct. 1–5.
- Recomandare de proces: după aplicare, grep în tot repo-ul pe formulările vechi din README («Chrome», «Buffer/Meta API», «acordul de generare», «editezi fisierul din `content_agent/context/`») și pe copii ale ordinii „poză → postare → reel/carusel → stories” (rândul «Rutarea» din „Loc unic”, `CLAUDE.md` r.121, spune că README «doar trimite»); apoi rulez pe lotul atins.
