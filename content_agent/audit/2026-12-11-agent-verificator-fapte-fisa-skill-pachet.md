# Audit reguli — agentul 10: `verificator-fapte` (fișă, skill, pachet)

Data: 2026-12-11. Autor: `auditor-reguli`. Cerere: 376 (Andreea, 09.12.2026), `content_agent/delegari/cereri/2026-12-11-auditor-reguli-agent-verificator-fapte-fisa-skill-pachet.md`.
Nu am modificat nicio regulă și nu am atins `outputs/`. Am scris doar acest raport. Fișierele comune și `auditor-reguli` rămân pentru final; mai jos scriu ce ar trebui să spună despre acest agent.

## VERDICT

**CONFLICTE (fără BLOCANT) + VERIFICARE INCOMPLETĂ.** Nu dau CURAT: nu am citit tot ce se aplică (vezi „Evidența citirii”). Conflictele sunt între regulile vechi (fișă, skill, `studio_campanie.md`, `orchestrator.md`, fișierele comune) și hotărârea ei din 09.12.2026 (cerere 376), care e mai nouă; deci fișierele vechi se actualizează, nu e BLOCANT. Un singur punct cere decizia ei (Î3, Studio: «ce spun alții»), dar varianta strictă e sigură, deci nu oprește nimic.

## Răspunsuri scurte la (a)–(f)

- (a) Citește doar: fișa, skill-ul, pachetul. `Glob` iese din `tools`. `Grep` rămâne, doar pe fișierele de date din pachet.
- (b) Textul de lipit e în secțiunea 2 (fișa subțire + blocul «B. Ce citești și ce reguli aplici» pentru skill).
- (c) «Înlocuiesc X cu Y», secțiunea 3.
- (d) Fișa 9 → 12 rânduri; skill 128 → circa 200 de rânduri.
- (e) Conflicte și lipsuri, secțiunea 5.
- (f) Întrebări Î1–Î8 cu recomandare și text exact, secțiunea 6.

## 1. (a) Ce citește acum și ce rămâne

Acum: fișa rd. 9 («Citește întâi, integral, GRESELI… Apoi citește cu Read, integral, skill…») și skill-ul secțiunea B (rd. 19–31): GRESELI, `abordare-noua/00` (+01–07 condiționat), REGULI-COMUNE, două secțiuni din CLAUDE.md, profilul strategic, conținutul + Fișa + brief, `produse_incercate.md` (Grep pe toate mențiunile), raportul `research`, `verificare.md` §0 și §1, `.arbitru.md`; «la nevoie» `despre_mine`, `analiza_ten`, `profilul_meu`, `outputs/log.md`, `preferinte.md`.

Rămâne: **doar fișa, skill-ul, pachetul.** Nimic altceva.

Pachetul, pe tip (orchestratorul îl pune în cererea de rulare; fiecare fișier are motiv scris):

| Tip | Pachet |
|---|---|
| Comun tuturor | conținutul (fișierul cu textul slide-urilor/postării și caption IG + TikTok, titlul TikTok inclus) cu Fișa de surse; brief/ideea cuvânt cu cuvânt; `<conținut>.arbitru.md` dacă există (ca să nu reia blocuri de formulare); la reverificare, propriul `.fapte.md` anterior. Motiv: fidelitatea și sursele se verifică pe ele. |
| EXPERIENȚĂ | + `produse_incercate.md` (fragmente per produs, extrase de orchestrator; `Grep` rămâne, limitat la fișierele din pachet, ca la `agent-carusel` și `agent-postare`, fiindcă extragerea nu poate garanta toate mențiunile) + `…-textul-ei.md` dacă există + căile pozelor reale din `knowledge/poze/` doar dacă Fișa le numește + `despre_mine`/`profilul_meu`/`analiza_ten` doar dacă Fișa sau brieful le numesc + rândurile din `outputs/log.md` doar dacă textul are date sau «publicat». |
| MIXT | pachet EXPERIENȚĂ + raportul `research`. |
| EDUCAȚIONAL | + raportul `research`; fără `produse_incercate.md`. |
| «X vs Y» (educațional) | + `research` + `produse_incercate.md` doar pentru liste de ingrediente și descrieri de pagină. |
| STUDIO | fișierul cu texte + `concepte.md` + `research` + `produse_incercate.md` doar pentru produsul ales (liste, descrieri de pagină), fără direcție de artă și prompturi. |
| Postare / carusel | pachetul tipului, plus conținutul respectiv. |
| Stories | doar când quiz-ul e cu cunoștințe generale [O] în Fișă sau fraza e la persoana I: fișierul Stories + fișierul-sursă cu Fișa (sursa fidelității) + `research`-ul sursei dacă e EDUCAȚIONAL/MIXT. |
| Poză singură / reels | doar când e cerut; domeniu: textul de pe poză + descrierea/caption IG + TikTok; nu prompturile. |

Aprobările care nu sunt în Fișă → NEVERIFICAT sau «LIPSEȘTE DIN PACHET»; `preferinte.md` nu e în pachet.

## 2. (b) Texte exacte de lipit

### 2.1 Fișa `.claude/agents/verificator-fapte.md` (subțire)

`tools: Read, Write, Grep`

Corpul (în loc de rd. 9):

> Verifici faptele din textul scris: produse, nuanțe, numere, cifre, coerența dintre textul slide-urilor și caption-uri și fidelitatea față de sursele permise tipului. Răspunzi CORECT / GRESIT / NEVERIFICAT, apoi FIDEL / INFIDEL.
>
> Citești DOAR trei lucruri: această fișă, `.claude/skills/verificator-fapte/SKILL.md` (integral, cu `Read`, la începutul fiecărei verificări) și pachetul din cererea de rulare. Nu deschizi alt fișier din repo. `Grep` îl folosești doar în fișierele de date numite în pachet; `Glob` nu. `Write` doar pentru raportul `<conținut>.fapte.md`. Regulile tale sunt copiate în skill, cu sursa și data hotărârii ei. Ce ai în context fără să deschizi (de ex. CLAUDE.md din rădăcină) nu e lectură. Ce lipsește din pachet scrii «LIPSEȘTE DIN PACHET», iar ce nu poți confirma scrii «NEVERIFICAT». Nu cauți în repo. Orchestratorul nu rulează skill-ul în locul tău.

### 2.2 Skill: blocul B (înlocuiește rd. 19–31)

**B1. Citirile.** Fișa, acest skill, pachetul (B2). Atât.

**B2. Pachetul** = tabelul din secțiunea 1, scris în skill rând pe tip (EDUCAȚIONAL, EXPERIENȚĂ, MIXT, «X vs Y», STUDIO, postare, carusel, Stories, poză/reels). Dacă un fișier cerut lipsește: «LIPSEȘTE DIN PACHET»; BLOCANT doar când pachetul e complet și nu există nicio sursă pentru fapt.

**B3. Regulile copiate** (fiecare cu sursă și data deciziei ei; `[DE CONFIRMAT]` = fără dată, până confirmă; varianta fără marcaj e lângă el):

1. **Conflict între reguli:** nu alegi singur; scrii «BLOCANT — CONFLICT REGULI: <A> vs <B>» cu ambele citate (GRESELI rd. 3; 12.10 și 14.11). Dacă una e din `abordare-noua/` sau din decizia ei 14.11+, scrii «de actualizat» și nu BLOCANT.
2. **Public:** textul e pentru cititoare, nu pentru echipă (REGULI-COMUNE §3; 14.11).
3. **Cont/limite:** SageBeauty e cont personal de beauty; fără promisiuni medicale (profil §3 și §9; 06.10, 22.10).
4. **Tipul decide sursele:** EXPERIENȚĂ = ce a trăit ea, din note; EDUCAȚIONAL = research și cunoștințe verificate; MIXT = ambele; «X vs Y» = educațional (13.10, 14.10; GRESELI 17; CLAUDE.md pct. 1–7).
5. **STUDIO:** sursele sunt `concepte.md` + `research` (12.11; `studio_campanie.md`; REGULI-COMUNE §6).
6. **Limite de dezvoltare:** nu inventezi experiențe, senzații, trăiri, rezultate (REGULI-COMUNE §1; 12–13.10; GRESELI 16).
7. **Excepție permanentă:** formulările fără experiență inventată sunt permise (21–22.10).
8. **«NICIODATĂ»:** nu afirmi ca fapt ce research a marcat [LIPSĂ], [H], [R] sau «AFIRMAȚIE MEDICALĂ» (22.10).
9. **EDUCAȚIONAL cu «Dovadă»:** dovada trebuie să fie în Fișă (REGULI-COMUNE §1; 15.11, 30.09).
10. **Cunoștințe din `knowledge/`:** fapt acceptat dacă nu e contrazis de research.
11. **Rezumate ca sursă:** acceptate cu formulare prudentă; [O] din rezumat se notează «din rezumat, [O]» (23.10, 27.10).
12. **Medical / plauzibil / «de verificat»:** afirmația medicală iese; «plauzibil» nu înseamnă CORECT (21.10; `verificare.md` §1).
13. **Fidelitate:** textul respectă ideea (11.10) și expertiza (30.09); părerile ei rămân ale ei.
14. **Terminologie:** REGULI-COMUNE §5; `limba_romana_beauty.md` (12.10; 21–22.10, 25.10).
15. **Etichetele research → verdict:** [F]+URL = sursă pentru fapte generale de produs (nu pentru experiența ei); [O] «conform mărcii» = sursă DOAR dacă textul păstrează atribuirea («conform mărcii»/«conform surselor»), altfel INFIDEL; [O] din rezumate cu formulare prudentă = acceptat, notat; [H]/[R] = NEVERIFICAT (BLOCANT dacă e produs, ten sau cifră); [LIPSĂ] în text ca fapt = INFIDEL; «AFIRMAȚIE MEDICALĂ» în text = GRESIT; [TENDINȚĂ] (≥3 surse) permite «mulți…»; [OPINIE INDIVIDUALĂ] nu se generalizează; [SURSĂ DE INSPIRAȚIE] nu e fapt de produs. `[DE CONFIRMAT]` (Î1).
16. **Studio, `concepte.md`:** `[FAPT DIN RESEARCH — conform mărcii]` contează doar dacă `research` are fapta [O] «conform mărcii» cu URL; eticheta nu promovează un fapt; altfel INFIDEL și eroare de concept (11.12.2026; creative-director 3b p.11). Un fapt rămas [O] nu intră ca fapt în concept.
17. **Studio, autenticitate:** experiențe imaginare și persona «eu» sunt permise, aprobate prin decizia ei finală; nu sunt defecte F2/F5 (REGULI-COMUNE §6; 12.11). Nu cer «aprobare notată» pentru experiența propusă la Studio.
18. **Studio, opinii/tendință:** varianta strictă: nu apare vorbire raportată, decât [TENDINȚĂ] ≥3, formulată ca atare (`[DE CONFIRMAT]`, Î3).
19. **Stories:** rulezi doar la quiz cu cunoștințe generale [O] în Fișă sau la fraza la persoana I (`orchestrator.md`, Stories; 10.12; `agent-stories` 3b). Domeniul: textul frame-urilor (`[DE CONFIRMAT]`, Î4).
20. **Flux:** după `agent-carusel`/`agent-postare`, înainte de `auditor-copywriting`; excepția 24.11: amândoi citesc aceeași versiune, fără reparații între; executantul repară o dată, fiecare reverifică o dată citind TOT textul (CLAUDE.md; 22.10, 13.11, 24.11). La Studio ordinea e cea din `studio_campanie.md`.
21. **BLOCANT:** doar pentru conflict nerezolvabil în siguranță (06.10).
22. **NEVERIFICAT ≠ bun:** nu devine CORECT din lipsă de dovadă (16.10; GRESELI 23–24).
23. **Două interpretări:** dacă un text are două sensuri, le scrii pe ambele (01.12; GRESELI 15).
24. **PR / «cu banii mei»:** verificat ca la `verificare.md` §2 (30.09) (`[DE CONFIRMAT]`, Î6).
25. **Raportul:** pentru fiecare defect scrii regula în cuvinte (executanții nu au blocul tău). «FĂRĂ ACCES WEB» sau research fără [F] nu e sursă; TIP: NECLAR în Fișă → verificare incompletă.
26. **Ce nu e încă în vigoare:** pasul final din 07.12, varianta A sau B din 09.12, «doar beauty» de la 13.12, partea rămasă din 07/08/10/11/09 din `abordare-noua/`; nu le aplici.

### 2.3 Modificări în pașii skill-ului

- **1.1–1.3 (rd. 34–37):** în loc de «citește…» → «ia din pachet».
- **3.1–3.2 (rd. 44–46):** scoți «confirmat de Andreea (preferinte.md)» → «confirmat de Andreea în Fișă (pachet)».
- **6.2 (rd. 62):** scoți `outputs/log.md` din citit; devine «din pachet, dacă e dat».
- **A5:** în loc de «text slide + caption IG + TikTok» → «textul slide-urilor și caption-ul IG și TikTok, titlul TikTok inclus» (01.12; aliniază cu 9.2). Hashtag-uri și alt text: în afara domeniului (25.11; alt text la Studio verificat doar de autor, D3).
- **D2 (rd. ~99):** în loc de «după avizul de hook al directorului și citirea orchestratorului» → «în ordinea din B3 pct. 20; la Studio ordinea e cea din `studio_campanie.md`; la Stories fără aviz de hook; la poză singură după postare».
- **F3:** «conform mărcilor» → «conform mărcii/surselor» (ca research, creative-director, studio).
- **12.4 (rd. 99), C intrări (rd. 104), E1–E4 (rd. 125–128):** «citește/Grep în repo» → «ia din pachet; lipsește → LIPSEȘTE DIN PACHET».
- **Pașii 5.1–5.2, F2, F5:** adaugi «la Studio nu se aplică (B3 pct. 17)».
- **Pasul 8 (Fidelitate):** numărul rămâne stabil (`studio_campanie.md` îl citează).

## 3. (c) Ce iese din citit — «înlocuiesc X cu Y»

- Înlocuiesc «GRESELI integral» cu B3 pct. 1, 22, 23 (regulile care îl privesc).
- Înlocuiesc «REGULI-COMUNE integral» cu B3 pct. 2, 6, 14, 17.
- Înlocuiesc «CLAUDE.md, două secțiuni» cu B3 pct. 4, 20, 21.
- Înlocuiesc «`abordare-noua/00` (+01–07)» cu B3 pct. 26.
- Înlocuiesc «profilul strategic» cu B3 pct. 3.
- Înlocuiesc «`verificare.md` §0 și §1» cu B3 pct. 12 și 24.
- Înlocuiesc «`preferinte.md` la nevoie» cu sursele și datele din B3 și cu «NEVERIFICAT».
- Înlocuiesc «`outputs/log.md` la nevoie» cu rândurile din pachet.
- Înlocuiesc «rapoartele din `audit/`» cu nimic (nu le-a citit).
- Înlocuiesc «`Glob`» cu nimic.
- Înlocuiesc «`produse_incercate.md` în tot repo-ul» cu fragmentele din pachet + `Grep` doar în fișierele din pachet.

**Pentru fișierele comune (la final, nu acum):**
- `REGULI-COMUNE.md` rd. 3 și §4 (rd. 24): în loc de «la verificator-fapte… lista în skill» → «`verificator-fapte` citește doar fișa, skill-ul, pachetul».
- GRESELI rd. 5 și `abordare-noua/00` rd. 3: excepția nu mai e doar editor-carusel.
- `CLAUDE.md` rd. 7, 54, 143, 145 («[LIPSA]» → «[LIPSĂ]»), 149; tabelul «Loc unic»: rând nou pentru blocul `verificator-fapte`.
- `orchestrator.md`: bullet nou «Pachetul `verificator-fapte`» după rd. 76, cu tabelul din secțiunea 1; propoziția Stories rd. 26 aliniată la B3 pct. 19.
- `studio_campanie.md` rd. 3 și «Detalii de execuție» pct. 9: în loc de «citește `studio_campanie.md` și REGULI-COMUNE §6; fișierele concepte.md și raportul research…» → «Cererea către fiecare verificator conține: fișierul cu texte, `concepte.md`, raportul `research`. Verificatorul nu citește `studio_campanie.md`; regulile Studio sunt copiate în skill-ul lui.»
- `orchestrator.md` rd. 52–53: același text; clauza pentru `agent-carusel` contrazice `agent-carusel.md` rd. 7 (deja aplicat).
- `STARE.md` rd. 14 și `preferinte.md` rd. 1668: se bifează agentul 10.

## 4. (d) Lungimi

- Fișa: 9 → circa 12 rânduri.
- Skill: 128 → circa 200 de rânduri (blocul B3 de 26 de puncte).
- Dacă se acceptă, B3 poate scurta pașii 1–3 prin trimiteri la punctele numerotate.

## 5. (e) Conflicte și lucruri imposibile fără regulă din pachet

1. **Etichete research vs verdicte.** Skill: CORECT/GRESIT/NEVERIFICAT și FIDEL/INFIDEL; research: [F], [O], [H], [R], [LIPSĂ], [REZUMAT DE CĂUTARE], [OPINIE INDIVIDUALĂ], [TENDINȚĂ], [SURSĂ DE INSPIRAȚIE], `[FAPT DIN RESEARCH — conform mărcii]` (creative-director 3b p.11, 11.12.2026). Skill-ul nu spune dacă [O] «conform mărcii» e sursă permisă. Corectura: B3 pct. 15–16 (Î1, Î2).
2. **`studio_campanie.md` «Detalii de execuție» pct. 9 și `orchestrator.md` rd. 52–53** cer «citește…», în contradicție cu citirea limitată din 09.12. Hotărârea 09.12 e mai nouă → actualizare, nu BLOCANT. Text exact: secțiunea 3.
3. **Alt text la Studio** nu are verificator (D3, 25.11; preferinte rd. 1666); rămâne verificat doar de autor. Fără conflict; scris explicit la pct. A5.
4. **Stories și poze:** skill-ul nu spune ce verifică. B3 pct. 19; poză/reels doar când e cerut (Î4, Î5).
5. **Cine îl rulează și ordinea:** D2 din skill e greșit la Studio, Stories, poză singură (secțiunea 2.3). Excepția 24.11 e păstrată (pct. 20). `editor-carusel` 5.1: orice rând schimbat → rulare nouă `verificator-fapte` + `auditor-copywriting` pe tot textul, cu pachetul de mai sus plus rândurile schimbate (Î7).
6. **Tensiune la Studio (ambele 12.11):** `studio_campanie.md` «Reguli de autenticitate» p.1 («ce spun alții nu apare») vs p.3 («mulți oameni spun» doar la [TENDINȚĂ]) și p.5/REGULI-COMUNE §6 («opinii formulate ca atare»). Nu BLOCANT: varianta strictă e sigură. Î3.
7. **Lipsă la agent deja aplicat:** `creative-director.md` Rularea 4 (rd. ~66) și `orchestrator.md` rd. ~74 nu includ `<conținut>.fapte.md`; o eroare de fapt la nivel de concept nu are cine s-o repare. Î8.
8. **PR/«cu banii mei»** (`verificare.md` §2, 30.09) nu e atribuit niciunui verificator. Î6.
9. **`…-textul-ei.md`** apare în pachetele `agent-carusel`/`agent-postare`/`agent-poza`/`agent-reels`, dar nu în skill-ul lui. Adăugat la pachet.
10. **Rularea lipsă:** pachet incomplet → «LIPSEȘTE DIN PACHET» + verificare incompletă (nu BLOCANT, nu CORECT).
11. **Reziduuri în skill:** rd. 8, 19–31, 34–37, 44–46, 62, 99, 104, 125–128 (vezi secțiunea 2.3). `[LIPSA]` fără diacritică: rămas în `CLAUDE.md` rd. 145, `director_marketing.md` rd. 53, `director-marketing.md` rd. 36 (cunoscut, în așteptare); în skill nu mai e.
12. **Agenții care primesc raportul lui:** `agent-poza` și `agent-reels` numesc după ei doar `auditor-copywriting`, deși pachetele lor includ `research` când caption-ul are fapte; verificatorul rulează acolo doar la cerere (Î5).

## 6. (f) Întrebări pentru Andreea (cu recomandare și text exact)

- **Î1.** Etichetele research → verdict (B3 pct. 15), inclusiv [O] «conform mărcii» ca sursă permisă la toate tipurile, cu atribuire păstrată. **Recomand DA.** Text: B3 pct. 15; la `research.md` nu se schimbă nimic.
- **Î2.** La Studio, `concepte.md` nu promovează faptele: decide raportul `research`. **Recomand DA.** Text: B3 pct. 16.
- **Î3.** Studio: vorbire raportată. **Recomand varianta strictă** (doar [TENDINȚĂ] ≥3, formulată ca atare). Text pentru `studio_campanie.md` «Reguli de autenticitate» p.1: «Ce spun alții (recenzii, citate) nu apare în postările ei, în afară de [TENDINȚĂ] confirmată din ≥3 surse, formulată ca tendință.» Până răspunde: B3 pct. 18 rămâne `[DE CONFIRMAT]`.
- **Î4.** Stories: verifică textul frame-urilor, fidelitatea față de fișierul-sursă, doar în cazurile din B3 pct. 19. **Recomand DA.** Text: B3 pct. 19 fără `[DE CONFIRMAT]`.
- **Î5.** Poză singură/reels: rulează doar la cerere, domeniu = textul de pe poză + caption IG + TikTok. **Recomand DA, fluxul neschimbat.** Text: tabelul din secțiunea 1, rândul «Poză singură / reels».
- **Î6.** PR/«cu banii mei» atribuit lui `verificator-fapte`, ca pas 3.5. **Recomand DA.** Text: «3.5 Dacă textul spune «cu banii mei» sau sugerează colaborare/PR, compari cu notele din pachet; fără notă → GRESIT. (`verificare.md` §2, 30.09.)». Până răspunde: pct. 24 rămâne `[DE CONFIRMAT]`.
- **Î7.** Aprobarea pachetului B2: `Grep` rămâne, limitat la fișierele din pachet; `…-textul-ei.md` intră; rularea nouă după `editor-carusel`. **Recomand DA.**
- **Î8.** `<conținut>.fapte.md` intră în pachetul Rulării 4 la `creative-director.md` (rd. ~66) și `orchestrator.md` (rd. ~74). **Recomand DA.** Text: la lista fișierelor din Rularea 4 se adaugă «`<conținut>.fapte.md` (raportul `verificator-fapte`, ca să repari erorile de fapt din concept)».

## 7. Constatări, pe grupe

**Confirmate direct în sursă:** fișa rd. 4 (`Read, Write, Glob, Grep`) și rd. 9; skill secțiunea B rd. 19–31 (lista citită); reziduurile de la secțiunea 2.3; A5 vs 9.2 (preferinte rd. 1343 vs skill 9.2); `studio_campanie.md` pct. 9 și rd. 3; `orchestrator.md` rd. 52–53 vs `agent-carusel.md` rd. 7; lipsa `.fapte.md` din Rularea 4; `[LIPSA]` în `CLAUDE.md` rd. 145 și în două fișiere director; skill F3 «conform mărcilor» vs «conform mărcii» în research/creative-director/studio; D2 greșit la Studio/Stories (`orchestrator.md` rd. 26, 52).
**Neconfirmate:** dacă `agent-poza`/`agent-reels` ar trebui să numească `verificator-fapte` (Î5); dacă în `produse_incercate.md` mai sunt fragmente fără mențiune de produs.
**Ipoteze:** extragerea de către orchestrator nu garantează toate mențiunile, deci `Grep` rămâne; lungimea skill-ului la ~200 de rânduri e estimare.
**Decizii care îi aparțin Andreei:** Î1–Î8; punctele cu `[DE CONFIRMAT]`: 15, 18, 19, 24 (și tot ce n-are dată).

## 8. Reguli verificate

- ✓ Citirea limitată (cerere 376): fișă + skill + pachet, propus.
- ✓ «NEVERIFICAT» / «LIPSEȘTE DIN PACHET» în loc de căutări în repo.
- ✓ Regula de conflict scrisă o dată, complet.
- ✓ `abordare-noua/07` doar pentru carusele și Studio la visual-designer: nu se aplică lui.
- ✓ Eticheta AI: fără memento, regulă nouă (10.12.2026): nu se aplică lui.
- ✓ Alt text la Studio: doar autorul (D3).
- ✓ [LIPSĂ] cu ă în skill.
- ✓ Praguri ≥2 rezumate / ≥3 surse: B3 pct. 15.
- ✓ Prompturi în română: nu se aplică.
- ✗ Reziduuri «citește» în skill (rd. 8, 19–31, 34–37, 44–46, 62, 99, 104, 125–128).
- ✗ `studio_campanie.md` pct. 9 și `orchestrator.md` rd. 52–53 (de actualizat).
- ✗ A5 vs 9.2 (titlul TikTok).
- ✗ D2 (ordinea) greșit la Studio/Stories/poză.
- ✗ `[LIPSA]` în `CLAUDE.md` rd. 145 și cele două fișiere director (cunoscut).
- ✗ `.fapte.md` lipsă din Rularea 4.
- Eroare nu se aplică: nu verific conținut din `outputs/`.

## 9. Evidența citirii

**Integral:** cererea 376 (1–19); GRESELI (1–30); `CLAUDE.md` (1–216); fișa și skill-ul `verificator-fapte` (1–9; 1–128); REGULI-COMUNE (1–45); `abordare-noua/00` (1–14); `orchestrator.md` (1–80); `verificare.md` (1–217); skill și fișa `editor-carusel` (1–111; 1–50); `creative-director.md` (1–78); `research.md` (1–122); `studio_campanie.md` (1–95); `arbitru.md` (1–50); fișa și skill-ul `auditor-copywriting` (1–9; 1–225); `agent-carusel.md` (1–117); `agent-postare.md` (1–127); `agent-stories.md` (1–115); `visual-designer.md` (1–86); profilul strategic (1–66); `06-brief-seria-studio.md` (1–18); raportul `2026-12-11-verificare-aplicare-agent-research.md` (1–89).
**Parțial:** raportul `2026-12-10-agent-research-fisa-skill-pachet.md` rd. 1–60; `agent-poza.md` rd. 64–67, 82–90; `agent-reels.md` rd. 78–80, 91–99; `limba_romana_beauty.md` rd. 9–11, 38–41; `director_marketing.md` rd. 15–18; `director-marketing.md` rd. 96–98; `STARE.md` rd. 1–20; `preferinte.md` rd. 976–982, 1195–1197, 1337–1343, 1509–1513, 1664–1669. Doar `Grep`: mențiunile `verificator-fapte` în `content_agent/` și `.claude/agents/`, `[LIPSA]` în repo, `unelte.md` (nicio mențiune despre `verificator-fapte`/`Glob`), `verificare.md` rd. 22 și 204, titlurile din `produse_incercate.md`, existența fișierelor `…-textul-ei.md` (doar Glob, fără citirea conținutului).
**Necitite:** `abordare-noua/01–05, 07, 08–11` (doar referite); `prompts/README.md` și prompturile `instagram_*`; `tone_of_voice.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `content_strategy.md`, `brand.md`, `audience.md`; `verificator-imagini.md`, `auditor-reguli.md`; restul `preferinte.md`; `outputs/` (interzis); celelalte rapoarte din `audit/`. Rădăcina `CLAUDE.md` e în context, neredeschisă.
**Limitare:** nu pot declara verificarea completă; textele de la secțiunea 2 nu au fost comparate cu fișierele necitite. NEVERIFICAT: conflicte cu `tone_of_voice.md`, `reguli_imagini.md`, `content_strategy.md` și cu prompturile `instagram_*`.
