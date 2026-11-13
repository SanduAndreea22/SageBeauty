# Audit reguli, lot «arbitru» (13.11.2026)

**VERDICT: CONFLICTE** (niciun BLOCANT nerezolvabil în siguranță; 2 puncte cer decizia Andreei, vezi A și B). **Verificare INCOMPLETĂ (NEVERIFICAT pe restul corpusului)**: nu dau CURAT, vezi «Citit / necitit».

Lot: `.claude/agents/arbitru.md` (nou), `content_agent/CLAUDE.md` (regula BLOCANT rând 72, lista agenților rând 145–146, tabel Loc unic rând 137), `content_agent/context/preferinte.md` (intrarea 2026-11-13, rând 691–692).

## Lista

### A. DE CORECTAT, cere decizia Andreei: arbitrul alege între criterii care vin din reguli diferite
- Citat 1: `CLAUDE.md:3` «Nu alegi singur între două reguli care se contrazic: marchezi „BLOCANT — CONFLICT REGULI…”».
- Citat 2: `arbitru.md:30` «dacă nu există una, alege cea care satisface criteriul cu temei mai tare și scrie ce renunți… (ordinea: sursa/fapte > regulile proiectului > claritatea logică > fluența limbii > preferințe de stil)»; exemplul din `arbitru.md:14`: «fidelitatea cere „de obicei”, logica cere mai puțin „de obicei”».
- Problemă: exemplul de la B e chiar două reguli care se bat (prudența «de obicei» din `REGULI-COMUNE.md:14` și `verificator-fapte.md:44` vs. claritatea logică din `corector-logica.md`). `arbitru.md:20–22` pune «Conflict între două reguli» la ce NU decide, dar `arbitru.md:14` și `:30` îl obligă practic să aleagă între ele. Limita dintre «defect de formulare» și «conflict de reguli» nu e trasată. În plus, ordinea de la `arbitru.md:30` (fapte > reguli > logică > limbă > stil) este o ierarhie nouă, fără sursă la Andreea (citatul ei aprobat spune doar «un agent care decide atunci când pică»), diferită de «Prioritate la conflict» din `CLAUDE.md:57`, care spune explicit că ordinea NU mai rezolvă singură conflictele (12.10).
- Câștigă: `CLAUDE.md:3` și `:57` (și decizia ei din 13.11 pentru ce a aprobat: arbitrul pentru formulări).
- Corectură propusă: în `arbitru.md` §3/§5 adaugă criteriul de trasare: dacă criteriile celor doi verificatori se sprijină pe două REGULI scrise diferite (nu pe două defecte de text), este «BLOCANT — CONFLICT REGULI», rămâne la Andreea; arbitrul alege doar când ambele criterii se pot satisface prin text (sau când un criteriu e doar o preferință). Scoate exemplul de la rândul 14 sau reformulează-l fără conflict de reguli. Ordinea de la rândul 30: fie o aprobă Andreea explicit (cu data) și se notează în `preferinte.md`, fie se restrânge la «sursa/fapte câștigă» (singura parte cu temei în `REGULI-COMUNE.md` §1).
- Fișier: `.claude/agents/arbitru.md` (+ nota în `preferinte.md` după aprobare).

### B. DE CORECTAT: textul vechi rămâne în contradicție cu regula nouă (două versiuni, A13)
Regula nouă, `CLAUDE.md:72`: BLOCANT de formulare merge întâi la arbitru, decizia lui e finală pe punct. Rămân nealterate, cu «i-l arăți Andreei»/«BLOCANT»:
1. `CLAUDE.md:148` «Limita de runde (A10…): … daca pica si a doua oara = **BLOCANT**, i-l arati Andreei si nu mai rulezi» (în ACELAȘI fișier, 76 de rânduri după regula nouă).
2. `GRESELI-CARE-NU-SE-REPETA.md:17` (regula 11) «dacă pică și a doua oară = BLOCANT, o anunți pe Andreea (nu 12 runde)». Regula 9 (rând 15) nu are conflict (nu vorbește de BLOCANT).
3. `corector-logica.md:86` «dacă pică și a doua oară = BLOCANT, i-l arată orchestratorul Andreei» (singura fișă care spune explicit «Andreei» pe calea veche).
4. «A doua picare = BLOCANT», fără trimitere la arbitru: `verificator-fapte.md:93`, `evaluator-romana.md:93`, `auditor-copywriting.md:149`, `agent-carusel.md:106`, `agent-reels.md:90`, `agent-stories.md:93`, `paznic-reguli.md:33`, `verificator.md:41` (+ `orchestrator.md:8` «a doua picare = BLOCANT»).
- Câștigă: `CLAUDE.md:57` (A13: decizia recentă a Andreei se aplică peste textul vechi și «când o aplici, actualizezi și textul vechi») + regula nouă din `CLAUDE.md:72`. `preferinte.md:692` spune «NEATINS: fișele altor agenți… orchestratorul rutează acum la arbitru»: asta contrazice A13 («nu rămân două versiuni»); nu e conflict nerezolvabil (câștigă regula nouă), dar e dublare care poate diverge.
- Corectură propusă: (a) `CLAUDE.md:148` și `GRESELI` 11: «a doua picare = BLOCANT; dacă ține DOAR de formulare, mergi la `arbitru` (o dată pe punct), altfel i-l arăți Andreei»; (b) fișele: o singură propoziție de trimitere («a doua picare = BLOCANT, vezi `CLAUDE.md` „Problema importantă”»), nu copii ale regulii; la `corector-logica.md:86` scoate «Andreei»; (c) `orchestrator.md`: vezi C.
- Fișiere: `CLAUDE.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `orchestrator.md`, cele 9 fișe de mai sus.

### C. DE CORECTAT: orchestratorul nu are pasul în fișa lui
- Citat: `CLAUDE.md:72` «orchestratorul rulează `arbitru`, o singură dată pe punct»; dar `orchestrator.md:8` «a doua picare = BLOCANT», `:12` «marchează `TIP: NECLAR` / `BLOCANT`», `:14` «Tot ce declară un agent ca nerespectat sau necitit ajunge la Andreea în același mesaj». Nicio mențiune «arbitru» în `orchestrator.md` (grep: zero).
- Câștigă: `CLAUDE.md:72`. Corectură: în `orchestrator.md` §«Ce face» punctul nou (declanșatori A/B, ce primește arbitrul, aplicarea de către executant + control Grep, cazurile care rămân la Andreea) și excepție la rândul 14 pentru punctele rezolvate de arbitru. Fișier: `orchestrator.md`.

### D. DE CORECTAT: decizia arbitrului sare peste «reverifică acelasi agent»
- Citat 1: `CLAUDE.md:152` «dupa ce se repara ce a gasit un agent, **acelasi agent re-verifica**; doar daca raspunde APROBAT/CLAR/CORECT trece continutul la urmatorul agent. Nu se sare la pasul urmator cu reparatii neverificate de agentul care le-a cerut.»
- Citat 2: `arbitru.md:33` «orchestratorul îl trimite la executant să-l aplice, apoi face control mecanic cu Grep»; `CLAUDE.md:72` «decizia lui e finală pe acel punct».
- Problemă: verificatorul care a picat nu confirmă textul arbitrului (rămâne reparație neverificată de el). Dacă arbitrul schimbă limba, nu se menționează nici rularea nouă a etapei 1 (test orb) cerută de `orchestrator.md:48` după orice rescriere. Modelul din 27.10 (control Grep pentru sugestiile alese de ea) e o excepție aprobată separat; pentru arbitru nu există text aprobat de Andreea care să o extindă.
- Câștigă: `CLAUDE.md:152` + GRESELI 24 (verdict pozitiv doar pentru ce s-a verificat) până la o decizie expresă a Andreei; arbitrul e «finală» doar în sensul că nu mai ajunge la ea. Corectură: scrie în `CLAUDE.md:72`/`arbitru.md` explicit: «după aplicare, verificatorul care a picat reverifică O DATĂ doar fragmentul (nu e rundă nouă la limita A10); dacă tot pică = BLOCANT către Andreea», SAU cere-i Andreei confirmarea că textul arbitrului se acceptă fără reverificare. Fișiere: `CLAUDE.md`, `arbitru.md`.

### E. DE CORECTAT: fișa arbitrului nu respectă `REGULI-COMUNE.md` §4 / GRESELI 24
- Citat: `REGULI-COMUNE.md:23` «În raport pui o listă „Reguli verificate” cu fiecare regulă relevantă și ✓/✗… Nimic nu se omite»; `arbitru.md:37` (Ce livrezi) enumeră declanșator, criterii, decizie, riscuri, fișiere citite, ce NU a citit, dar NU «Reguli verificate ✓/✗» și nu «NEVERIFICAT» în verdict. Fișa mai omite și «BLOCANT — CONFLICT REGULI» ca format (doar «BLOCANT — rămâne la Andreea», `arbitru.md:26`).
- Câștigă: `REGULI-COMUNE.md` §4 (loc unic). Corectură: adaugă în §6 «lista Reguli verificate (✓/✗)», «ce nu ai putut citi/confirma = NEVERIFICAT în verdict» și formatul «BLOCANT — CONFLICT REGULI: A vs B». Fișier: `arbitru.md`.

### F. DE CORECTAT: dublă scriere a listei «ce rămâne la Andreea»
- Citat: `CLAUDE.md:137` (Loc unic) «regula BLOCANT din `CLAUDE.md` doar trimite acolo»; dar `CLAUDE.md:72` repetă lista («fapt lipsă… experiențe… conflict de reguli, imagini, plan, produs, sunet, fraza de trimitere, publicare, și orice picare…») față de `arbitru.md:20–26` (fapt, experiențe, conflict, imagini/plan/produs/**hook ales de director**/sunet/fraza, publicare/**git**/orice iese din fișier). Listele diferă deja (hook ales de director, git lipsesc în CLAUDE.md; «orice picare rămasă după decizie» e doar în CLAUDE.md și în `arbitru.md:34`).
- Câștigă: locul unic, `arbitru.md`. Corectură: în `CLAUDE.md:72` lasă doar «ce ține DOAR de formulare merge la arbitru; restul rămâne BLOCANT către Andreea, lista: `.claude/agents/arbitru.md` §4». Fișier: `CLAUDE.md`.

### G. DE CORECTAT: «mesajul către Andreea» al arbitrului vs reguli de mesaj scurt
- Citat 1: `arbitru.md:40` «O singură linie: ce s-a blocat, ce a ales arbitrul și că decizia e în fișier» (de pus de orchestrator, la fiecare decizie).
- Citat 2: `orchestrator.md:16` «Mesajul către Andreea: scurt, fără istoricul verdictelor interne»; `orchestrator.md:9` «doar prompturile gata de lipit și ce o ajută să posteze… rapoartele agenților nu se enumeră»; GRESELI 21 «Scurt întâi».
- Problemă: linia despre blocaj și decizia arbitrului este istoric de verdict intern, nu ce are ea de făcut; contrazice scopul (să nu mai fie ea implicată). Câștigă `orchestrator.md:9/16` + GRESELI 21 (nu e BLOCANT: poate fi cerut de ea, dar nu apare în text). Corectură: ori scoți §7 (decizia stă în `_verificari/`), ori îl limitezi la «dacă schimbă sensul sau tonul vizibil», ori ceri acordul Andreei pentru excepție. Fișier: `arbitru.md` §7 (+ nota de excepție în `orchestrator.md` dacă rămâne).

### H. OBSERVAȚII
1. **Raza de acțiune la Studio:** `studio_campanie.md:23` «BLOCANT / conflict de reguli, ca oricând» și `orchestrator.md:36` (dezacordul de parafraze îl decide `creative-director`). Nu se spune dacă la Studio blocajele de formulare merg la arbitru sau la `creative-director`. Propunere: o linie în `studio_campanie.md` (Detalii de execuție). În plus `arbitru.md:22` (pct. 2: «experiențe… nespuse de ea… cer „da” explicit») nu ține cont că la Studio experiențele imaginare sunt aprobate prin decizia finală (`REGULI-COMUNE.md:37`); un blocaj de formulare pe o experiență imaginară ar fi trimis greșit la Andreea. Sursa dublă de adevăr: `REGULI-COMUNE.md` §6.
2. **«Un verificator» în declanșatorul A (`arbitru.md:13`)** include implicit `paznic-reguli`/`auditor-copywriting`, iar `arbitru.md:34` zice că după decizie ei devin BLOCANT către Andreea. Neclar dacă PRIMA lor a doua picare (pe formulare) merge la arbitru; `CLAUDE.md:72` spune «DOAR de formulare». Precizează lista verificatorilor admiși (cei de logică, limbă, fidelitate, fapte-formulare) și că regulile încălcate (GRESELI) rămân la Andreea («regula încălcată care persistă după reparație», `CLAUDE.md:72` – primul enunț rămâne în vigoare).
3. **Tensiune în aceeași frază din `CLAUDE.md:72`:** «BLOCANT = ce echipa NU poate repara singura» vs. noua clauză prin care echipa (arbitrul) repară BLOCANT de formulare. Citibil, dar o mică precizare («BLOCANT de formulare = reparabil de arbitru») scoate ambiguitatea.
4. **Contor de apeluri:** `CLAUDE.md:148` «maximum ~9 apeluri de agent pe postare» nu menționează arbitrul (+1 pe punct). Doar de notat.
5. **Nume fișier:** `arbitru.md:36` `<conținut>.arbitru.md`, un singur fișier per conținut; `orchestrator.md:47` cere un singur raport final per verificator și conținut (suprascriere). Dacă sunt 2 blocaje pe același conținut, al doilea suprascrie primul; precizează «adaugă secțiune» sau `.arbitru-1.md`.
6. **Sursă și statut (fișa auditorului pct. 7):** `preferinte.md:691` are citatul Andreei («Aș vrea un agent care decide atunci când pică, ce faceți» → «da, fă-l diseară»), dată și aprobare: ✓. Nu acoperă însă detaliile adăugate la implementare (ordinea de prioritate de la A, mesajul de la G, regula «nu rulezi a doua oară»).
7. **Arbitrul și lista de citit:** `arbitru.md:7` nu include `verificare.md` și `tone_of_voice.md`, deși judecă «regulile proiectului»; acoperit parțial de «Condiție obligatorie» din `REGULI-COMUNE.md:23`. Doar observație.

## Ce e în regulă (lotul)
- Trimitere «Loc unic» `CLAUDE.md:137` → `.claude/agents/arbitru.md`: fișierul există; frontmatter (name/description/tools) corect.
- `arbitru.md:7` cele două secțiuni din `CLAUDE.md` («Reguli de continut (obligatoriu, pentru toti agentii)», «Echipa ca agenti separati») există cu titlurile exacte; `instagram_brand_strategy_profile.md` și `limba_romana_beauty.md` există.
- `arbitru.md` «Ce NU decizi» (fapt lipsă, experiențe nespuse, conflict de reguli «12.10», imagini, plan, produs, sunet, fraza de trimitere, publicare) corespunde cu `REGULI-COMUNE.md` §1, `CLAUDE.md:3`, `:72` și GRESELI 5/16; singura excepție este Studio (H1).
- «Nu faci git, nu publici, nu pornești alți agenți, comunici prin fișiere»: coerent cu `CLAUDE.md:71`, `:152`, `unelte.md`/orchestrator (Git = orchestrator).
- Antetul `CLAUDE.md:3` nu e încălcat de enunțul din `CLAUDE.md:72` («conflict de reguli» rămâne la Andreea); conflictul apare doar prin `arbitru.md:14/30` (A).
- Lista agenților (`CLAUDE.md:145–146`) include arbitrul, cu data și motivul.

## Citit / necitit
**Citit integral:** `.claude/agents/arbitru.md`; `content_agent/CLAUDE.md`; `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `content_agent/orchestrator.md`; `.claude/agents/auditor-reguli.md` (fișa mea); `content_agent/verificare.md` rândurile 1–40; `context/preferinte.md` rândurile 683–693 (intrarea lotului).
**Citit parțial (doar rândurile cu «BLOCANT / a doua picare», prin Grep, plus context scurt):** `.claude/agents/` agent-carusel, agent-reels, agent-stories, agent-postare, evaluator-romana, corector-logica, verificator-fapte, verificator, paznic-reguli, auditor-copywriting, director-marketing, creative-director, visual-designer, research, verificator-imagini, agent-poza; `prompts/studio_campanie.md` (rând 23), `prompts/director_marketing.md`, `unelte.md` (doar grep).
**NU citit integral (din lista obligatorie a fișei): restul de `verificare.md` (rând 41→), `unelte.md`, `context/instagram_brand_strategy_profile.md`, tot `prompts/`, restul fișelor `.claude/agents/` (în afara rândurilor de mai sus), `context/` (reguli_imagini, identitate_vizuala, tone_of_voice, content_strategy, limba_romana_beauty), restul `preferinte.md`.** Motiv: rulare scoped pe lotul arbitrului; punctele care țin de blocaje/BLOCANT s-au căutat prin Grep. **NEVERIFICAT:** posibile alte mențiuni ale «a doua picare»/«Andreei» în fișiere necitite integral (în special `prompts/*` și cele 5 fișe care nu au rânduri în Grep); verdictul CURAT nu poate fi dat. Citire în plus: nu a fost cazul.

## Reguli verificate (✓/✗)
- ✗ Nu alegi singur între două reguli (`CLAUDE.md:3`) vs `arbitru.md:14/30` (A).
- ✗ Un singur loc / fără două versiuni (A13, `CLAUDE.md:57`): `CLAUDE.md:148`, GRESELI 11, fișe (B).
- ✗ Orchestratorul cunoaște fluxul (C).
- ✗ Reverificare de către agentul care a cerut reparația (`CLAUDE.md:152`) (D).
- ✗ `REGULI-COMUNE.md` §4: «Reguli verificate» în raport (E).
- ✗ Loc unic: lista «ce rămâne la Andreea» duplicată (F).
- ✗ Mesaj scurt către Andreea, fără istoric de verdicte (G).
- ✓ Trimiteri rupte: niciuna în lot (fișierul, secțiunile și titlurile există).
- ✓ Reguli învechite create de lot (Threads/Story/Canva etc.): nu se aplică.
- ✓ Reguli imposibile: arbitrul nu cere nimic ce echipa nu poate face (doar fișiere).
- ✓ Sursă și statut: citat Andreea + dată în `preferinte.md:691` (nuanțe la H6).
- ✓ Nu am modificat nicio regulă și n-am atins `outputs/` în afara `outputs/rapoarte/`; fără git.
- BLOCANT nerezolvabil în siguranță: niciunul. A necesită totuși decizia Andreei înainte de prima rulare a arbitrului pe un caz de tip «de obicei».
