# Audit reguli, 02.12.2026: «planul doar până duminică» (versiunea 3: D3 + postările personale, varianta B)

Cereri (nemodificate): `content_agent/delegari/cereri/2026-12-02-auditor-reguli-plan-pana-duminica.md` («de acum in colo planul sa fie facut doar pana duminica»), `…-d3.md` («D3: doar de analiza»; planul curent: «Il lasam asa pe asta») și `…-personale-fara-analiza.md` («astea personale nu prea au de ce sa fie analizate»; actualizare: «B»).
Domeniu: §1–§6 = perioada planului; **§7 = postările personale (secțiune separată)**. Nu am modificat nicio regulă și nu am atins `outputs/`; scriu doar acest raport.

## Schimbări față de versiunea anterioară
1. Adăugat §7: postările personale nu intră deloc în statistici (varianta B), cu textul exact propus, contradicții și cele două puncte nedecise [de confirmat].
2. §1–§6 (D3, planul curent exceptat, D1 și D4 [de confirmat], fără D5) neschimbate, în afară de evidența fișierelor (§6) și de lista de reguli (§5), completate.

## VERDICT: CONFLICTE (în domeniul cererilor); fără BLOCANT. Verificare INCOMPLETĂ în afara domeniului: NEVERIFICAT (lista din §6). Nu dau CURAT.

## 1. Textul exact propus, pe locuri (perioada planului)

Fraza de bază (S), identică peste tot unde apare: **«Planul se face doar până duminică; duminica e doar zi de analiză, fără postare (Andreea, 02.12.2026: «de acum in colo planul sa fie facut doar pana duminica»; «D3: doar de analiza»). Duminica e ultima zi a planului [de confirmat: D1]; nicio zi din plan nu cade după duminică.»**
Loc unic: `content_agent/CLAUDE.md`, «Calendar/plan». Celelalte trimit acolo (`prompts/director_marketing.md` rd. 71 spune deja «regula e in CLAUDE.md»).

| # | Fișier:rând | Text vechi (citat) | Text nou propus |
|---|---|---|---|
| T1 | `content_agent/CLAUDE.md`:58 | «Fiecare plan are fisierul lui: `outputs/planuri/AAAA-LL-ZZ_LL-ZZ-plan.md` (perioada planului).» | După «(perioada planului)» adaugă: **«Planul se face doar până duminică; duminica e doar zi de analiză, fără postare (Andreea, 02.12.2026: «de acum in colo planul sa fie facut doar pana duminica»; «D3: doar de analiza»). Duminica e ultima zi a planului, a doua dată din nume [de confirmat: D1]; nicio zi din plan nu cade după duminică.»** (restul rândului neschimbat) |
| T1b | `CLAUDE.md`, tabelul «Loc unic pentru reguli repetate» (după rd. 126) | (rând inexistent) | «Perioada planului și duminica (doar zi de analiză) \| `CLAUDE.md`, «Calendar/plan»; celelalte fișiere doar trimit aici» |
| T2 | `.claude/agents/director-marketing.md`:48 (regula 19) și :72 | rd. 48: «`outputs/planuri/AAAA-LL-ZZ_LL-ZZ-plan.md`, cu statusul CIORNĂ…»; rd. 72: «(ciornă; același fișier până la încheiere)» | rd. 48, după numele fișierului: «(perioada: doar până duminică, duminica doar zi de analiză, `CLAUDE.md`, «Calendar/plan»)»; rd. 72, după «(ciornă; același fișier până la încheiere)»: «; perioada: `CLAUDE.md`, «Calendar/plan»» |
| T2b | `director-marketing.md`:53 (regula 24) | «(cele fără beauty doar sâmbăta sau duminica; niciodată două la rând)» | «(cele fără beauty doar sâmbăta; niciodată două la rând)» (duminica nu mai e zi de postare, D3) |
| T3 | `prompts/director_marketing.md`:83 (Sarcina 2, pct 5) | «(perioada planului).» | «(perioada planului: doar până duminică, duminica doar zi de analiză, `CLAUDE.md`, «Calendar/plan»).» |
| T3b | `prompts/director_marketing.md`:80 (pct 3, «Reguli fixe») | «Reguli fixe: ritm: vezi `context/content_strategy.md` («Ritm»: 4 postari principale/saptamana, tinta, nu obligatie);» | «Reguli fixe: perioada planului: doar până duminică, duminica doar zi de analiză, fără postare (`CLAUDE.md`, «Calendar/plan»); ritm: vezi… (restul neschimbat); la un plan mai scurt de o săptămână, ținta de 4 rămâne țintă, nu obligație, proporțională cu zilele de postare rămase [de confirmat: D4];» |
| T4 | `context/content_strategy.md`:27 | «Fiecare plan are fisierul lui in `outputs/planuri/` (…)» | după «`outputs/planuri/`»: «(perioada: doar până duminică, duminica doar zi de analiză, `CLAUDE.md`, «Calendar/plan»)» |
| T4b | `content_strategy.md`:42 | «("fa-mi un plan de postari", "plan pe luna asta")» | «("fa-mi un plan de postari", "plan pentru saptamana asta")»; o cerere mai lungă decât până duminică i se spune (CLAUDE.md: cererea care încalcă o regulă) |
| T4c | `content_strategy.md`:124 (pct 5) | «Un plan tipic acopera aproximativ o saptamana-doua din ritmul stabilit (vezi «Ritm») — …» | «Planul acopera doar pana duminica (`CLAUDE.md`, «Calendar/plan»), din ritmul stabilit (vezi «Ritm») — nu genera zeci de itemi deodata, ca sa ramana usor de revizuit si aprobat.» |
| T4d | `content_strategy.md`:11 («Ritm») | «4 postari principale pe saptamana, tinta, nu obligatie» | după «tinta, nu obligatie»: «; la un plan mai scurt de o săptămână rămâne țintă, nu obligație, proporțională cu zilele de postare rămase [de confirmat: D4]» |
| T4e | `content_strategy.md`:15 | «postarile personale fara beauty (drumuri, ganduri) se pun doar sambata sau duminica (Andreea, 03.11 si 15.11.2026)» | «… se pun doar sâmbăta (Andreea, 03.11 și 15.11.2026; duminica doar zi de analiză, 02.12.2026)» |
| T5 | `abordare-noua/05-analiza-de-duminica.md` | «În fiecare duminică facem o analiză» | **Nu se modifică** (verbatim). D3 îl confirmă: duminica = analiză. |
| T6 | `orchestrator.md`:32 (pct 6) | «la închiderea unui plan îl mută în `outputs/planuri/` și adaugă rând în `INDEX.md`…» | **Corectură de contradicție:** «la închiderea unui plan îl marchează făcut sau amânat în același fișier (`outputs/planuri/`) și în `INDEX.md`…» (`CLAUDE.md`:58 «fara copiere sau mutare») |
| T7 | `outputs/planuri/INDEX.md`:3 | «(perioada planului)» … «acum: pe pauză (14.11.2026)» | «(perioada planului: `CLAUDE.md`, «Calendar/plan»)» și «acum: vezi `context/plan_continut.md`» (învechit, §2 pct. 5). Rândul 7 (2–8.12) rămâne neschimbat (exceptat). |
| T8 | «șablonul de plan» | Nu există fișier-șablon de plan; `sablon-PENTRU-ANDREEA.md` e pentru livrări de conținut. Formatul planului: `prompts/director_marketing.md`, Sarcina 2 (rd. 73–84) | Nu propun fișier nou; T3/T3b acoperă formatul. |

Notă de aplicare (decizia ei, nu text de regulă): planul 2–8.12 rămâne cum e aprobat, cu Du 6, Lu 7, Ma 8 («Il lasam asa pe asta»). Se notează în `preferinte.md` de orchestrator. Regula se aplică de la planul următor. Fișierul `2026-12-02_12-08-plan.md` nu se redenumește.

## 2. Contradicții, învechite, dubluri (perioada planului; confirmate direct în sursă)
1. **Planul 2–8.12 vs regula nouă: REZOLVAT de ea** («Il lasam asa pe asta»). Lu 7 și Ma 8 rămân (plan rd. 26–27). Nicio redenumire.
2. **«Plan tipic o săptămână-două» și «plan pe luna asta»** (`content_strategy.md`:124, :42) contrazic «doar până duminică». Corectură: T4b, T4c.
3. **Perioada definită în mai multe locuri** (CLAUDE.md:58; director-marketing.md:48, :72; director_marketing.md:83; content_strategy.md:27; INDEX.md:3). Loc unic CLAUDE.md; celelalte trimit (T1–T7).
4. **Închiderea planului:** `orchestrator.md`:32 «îl mută» vs `CLAUDE.md`:58 «fara copiere sau mutare». Corectură: T6.
5. **Învechit:** `INDEX.md`:3 «acum: pe pauză (14.11.2026)» vs `context/plan_continut.md`:3 (plan activ 2–8.12) și `abordare-noua/00-CITESTE-ma.md`:14. Corectură: T7.
6. **Duminica ca zi de postare (din D3).** «doar de analiza» contrazice `content_strategy.md`:15 și `director-marketing.md`:53 («doar sâmbăta sau duminica»). Corectură: T2b, T4e. Sursa veche: Andreea, 03.11 și 15.11 (`preferinte.md` rd. 604, 902–906); D3 e mai nouă, deci fișierul vechi se actualizează, nu e BLOCANT. Planul 2–8.12 are Du 6 postare, dar e exceptat.
7. **Ferestre Mi–Ma în practică** (`INDEX.md` rd. 7, 12, 13). Cu T1 planurile care încep la mijlocul săptămânii sunt mai scurte. Ținta de 4 postări: T3b/T4d [de confirmat: D4].
8. **Fără contradicție (verificat):** `director_marketing.md` rd. 62–68, rd. 82, `studio_campanie.md` rd. 72, `orchestrator.md` rd. 29, 56, 61, `CLAUDE.md` rd. 22–23, `unelte.md` rd. 20, `verificare.md` rd. 209, `01-strategie-de-crestere.md` rd. 50–52 (exemplu, nu regulă: `preferinte.md` rd. 899).

## 3. Itemuri care nu încap / planuri care încep la mijlocul săptămânii
- Planul curent 2–8.12: exceptat; niciun item de mutat.
- Planurile următoare: ultima zi de postare e sâmbăta (duminica doar analiză). Nu există în cuvintele ei o regulă despre ziua de start sau numărul minim de zile; nu propun una.
- Citirile (24h/48h) pot cădea duminica sau după; nu sunt itemi de plan.

## 4. Neconfirmate / ipoteze / decizii ale Andreei (perioada planului)
Decizii ale ei, încă neconfirmate (în texte marcate «[de confirmat]»):
- **D1:** duminica e inclusă în perioada planului, ca zi de analiză (ultima zi din nume). Dacă nu, planul se termină sâmbătă și T1, T2, T3, T4 se schimbă în consecință.
- **D4:** ținta de 4 postări rămâne «țintă, nu obligație», proporțională cu zilele de postare rămase (T3b, T4d).
Neconfirmate direct: N1 `agent-*.md` și prompturile `instagram_*_prompt.md` citite doar prin grep; N2 `outputs/log.md`, `idei_in_asteptare.md` (necitite); N3 `beauty-editorial-strategy-v2.0.md` rd. 222, 286 («2 săptămâni»), ciornă neaprobată, nu e în vigoare.
Ipoteze: H1 «planul următor se hotărăște duminică» (`preferinte.md` rd. 1427) rămâne compatibil cu T1; H2 `01-strategie-de-crestere.md` rd. 3, 11 («calendar 30 de zile») = brieful ei verbatim, «Neaprobat ca plan», nu se editează.

## 5. Reguli verificate
- Nu modific reguli; raportez ✓ · Nu verific conținut din `outputs/` (am citit doar `outputs/planuri/`, cerute de domeniu) ✓ · Scriu doar în `content_agent/audit/` ✓ · Domeniul din cereri, fără extindere; fără D5 ✓ · Nu aleg între reguli contradictorii ✓ · D1, D4 și punctele nedecise de la §7 marcate [de confirmat] ✓ · Citate + fișier:rând + corectură + fișier pentru fiecare problemă ✓ · Loc unic respectat (T1b, P1b) ✓ · Fără git/publicare ✓ · Dezvoltarea observațiilor, Pasul 0: nu se aplică ✓ · Protocolul de gestionare a regulilor: sunt la pasul 1; pașii 2–6 nu sunt ai mei ✓ · Verificare incompletă declarată, fără CURAT ✓

## 6. Evidența fișierelor
**Citite integral:** fișa `auditor-reguli.md`; cele 3 cereri; `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00`, `01`, `05`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md` (textul din contextul sesiunii, plus rd. 56–61 în fișier); `orchestrator.md`; `verificare.md`; `unelte.md`; `director-marketing.md`; `prompts/director_marketing.md`; `studio_campanie.md`; `content_strategy.md`; `plan_continut.md`; `outputs/planuri/2026-12-02_12-08-plan.md`; `outputs/planuri/INDEX.md`; `sablon-PENTRU-ANDREEA.md`.
**Parțial:** `preferinte.md` rd. 1370–1519 + rânduri din grep; `outputs/planuri/2026-11-23_11-29-plan.md` rd. 1–30; `STARE.md` rd. 1–30; `director_marketing.md` rd. 53, `orchestrator.md` rd. 32, 70 și `content_strategy.md` rd. 15–20 (recitite punctual pentru §7); grep pe «48h/24h/citiri/captur/personal» în `director-marketing.md`, `director_marketing.md`, `content_strategy.md`, `orchestrator.md`, planul 2–8.12 și `CLAUDE.md`; grep pe «săptămân», «duminic», «plan activ», «outputs/planuri», «plan_continut» în fișierele de reguli.
**Necitite (NEVERIFICAT):** profilul strategic (doar grep «plan»; **nu știu dacă conține reguli despre analiza fiecărei postări, deci §7 e NEVERIFICAT pe profil**), `abordare-noua/02, 03, 04, 06, 07, 08`, restul `context/`, `prompts/README.md` și prompturile `instagram_*` (doar grep), restul fișelor din `.claude/agents/` și `.claude/skills/` (doar grep; `verificator-imagini`/skill-uri pot cere citiri, necitite), `outputs/log.md`, `idei_in_asteptare.md`. Motiv: cererile sunt restrânse la perioada planului și la analiza postărilor personale; nu declar auditul complet.

---

## 7. Postările personale: nu intră deloc în statistici (varianta B)

Cuvintele ei: «astea personale nu prea au de ce sa fie analizate»; întrebarea orchestratorului (A: doar fără analiză, B: și fără să conteze în statistici); răspuns: «da e ok asa» (citit A), apoi «B» (actualizare). **Varianta B = formularea orchestratorului, alesă de ea prin «B»:** fără capturi, fără citiri 24h/48h, fără raport pe ele, nu intră în comparațiile directorului, nici ca reper de rubrici. Postările personale rămân în plan și în jurnal.
«Postare personală» = cum e definită în `content_strategy.md`:15 și `director-marketing.md`:22, :24 (rubrica 04 Beauty Diaries, momente personale). Nu toate postările 04 sunt personale (ex. «Rutina» 14.11, `plan` rd. 13): limita dintre personală și 04 nepersonală nu e scrisă; nu o decid [de confirmat, observația mea, nu a ei].

### Puncte nedecise de ea (nu le decid)
- **[de confirmat] (1)** personalele se mai numără la ritmul de postare (4/săptămână)? (`content_strategy.md`:11; plan §1).
- **[de confirmat] (2)** rămân în `outputs/log.md` pentru nerepetarea ideilor (implicit: rămân, regula de nerepetare nu e despre statistici). Textele de mai jos nu schimbă nimic la nerepetare (`CLAUDE.md` «Nu repeta unghiul…», `director-marketing.md` regula 14, `verificare.md` rd. 42).

### Fraza de bază (P), loc unic
**«Postările personale nu intră deloc în statistici: fără capturi, fără citiri 24h/48h, fără raport pe ele; nu intră în comparațiile directorului și nu sunt reper de rubrici (Andreea, 02.12.2026: «astea personale nu prea au de ce sa fie analizate»; «B»). Rămân în plan și în `outputs/log.md`.»**
Loc unic propus: `context/content_strategy.md`, «Ritm si mix de continut», punctul «Postari personale» (rd. 15–20; acolo e regula personalelor). Celelalte fișiere trimit acolo.

| # | Fișier:rând | Text vechi (citat) | Text nou propus |
|---|---|---|---|
| P1 | `content_strategy.md`:19–20 | «Punct de control: se compara postarea personala cu cele beauty la aceeasi varsta (~48h); daca merge bine, directorul poate pune mai multe (frecventa nu e fixa, 14.11.2026).» | **Înlocuit cu P:** «Postările personale nu intră deloc în statistici: fără capturi, fără citiri 24h/48h, fără raport pe ele; nu intră în comparațiile directorului și nu sunt reper de rubrici (Andreea, 02.12.2026: «astea personale nu prea au de ce sa fie analizate»; «B»). Rămân în plan și în `outputs/log.md`. Frecvența nu e fixă, o decide directorul (14.11.2026).» (Fraza veche contrazice B direct; «daca merge bine» presupune comparația.) |
| P1b | `CLAUDE.md`, tabelul «Loc unic» (după rd. 126) | (rând inexistent) | «Postările personale: fără statistici, citiri, raport, comparații \| `context/content_strategy.md`, «Ritm si mix de continut», «Postari personale»; celelalte fișiere doar trimit aici» |
| P2 | `content_strategy.md`:55 («Ce a mers deja») | «**Rezultatele se judeca la ~48h**, nu la cateva ore.» | «**Rezultatele se judeca la ~48h**, nu la cateva ore (nu la postarile personale: `Postari personale`, rd. 15–20).» |
| P3 | `.claude/agents/director-marketing.md`:34 (regula 5) | «Rezultatele se judecă la 48 de ore, nu la ore; verdict doar din cifrele din capturi, nimic estimat. …» | după «nu la ore»: «(nu la postările personale, `content_strategy.md`, «Postari personale»)» |
| P3b | `director-marketing.md`:25 (§2, pct 7) | «La raport: legi fiecare postare de rândul ei din log; pentru postarea cea mai bună și cea mai slabă notezi pe scurt de ce…» | «La raport: legi fiecare postare de rândul ei din log, fără cele personale; …» |
| P3c | `director-marketing.md`:37 (regula 8) | «Compari cu perioada de referință (…), cu postările anterioare și între Instagram și TikTok.» | «… cu postările anterioare (fără cele personale) și între Instagram și TikTok.» |
| P3d | `director-marketing.md`:55 (regula 26) | «Raportul săptămânal conține «Analiza de duminică»: cele 5 întrebări din `context/abordare-noua/05-analiza-de-duminica.md`;…» | după «cele 5 întrebări din `…05…`»: «(fără postările personale, `content_strategy.md`, «Postari personale»)» |
| P3e | `director-marketing.md`:22 (regula 22, postarea personală) și :53 (regula 24) | «Postare personală: vii cu 2–3 idei…»; «Postările personale… intră în plan ocazional, în rubrica Beauty Diaries, fără procent fix…» | **Fără modificare** (planificarea rămâne; nu e statistică). La rd. 53 se adaugă doar trimiterea: «; nu intră în statistici, `content_strategy.md`, «Postari personale»» |
| P4 | `prompts/director_marketing.md`:14 («Reguli ferme») | «**Rezultate la 48h**, nu la ore; verdict doar din cifrele din capturi, nimic estimat.» | «… nimic estimat; nu la postările personale (`content_strategy.md`, «Postari personale»).» |
| P4b | `prompts/director_marketing.md`:38–39 (Sarcina 1, pct 2–3) | pct 2: «Legi fiecare postare de randul ei din `outputs/log.md`…»; pct 3: «Compari: cu postarile anterioare si intre Instagram si TikTok.» | pct 2: «…fiecare postare, fără cele personale, …»; pct 3: «Compari: cu postarile anterioare (fără cele personale) și între Instagram și TikTok.» |
| P4c | `prompts/director_marketing.md`:49 («Auditul pe rubrici») | «ultimele ~20 de postări din `log.md`, fiecare cu rubrica ei … → golurile intră în planul nou. Fără cifre inventate: se numără din log.» | «ultimele ~20 de postări din `log.md` (fără cele personale, care nu sunt reper de rubrici), fiecare cu rubrica ei … → golurile intră în planul nou.» Contradicție directă cu B: personalele (rubrica 04) altfel s-ar număra la rubrici. |
| P4d | `prompts/director_marketing.md`:60 (Analiza de duminică, șablon săptămânal) și :63 («B. Instagram: top 3 postări») | «în fiecare duminică, raportul săptămânal răspunde explicit la 5 întrebări: (1) care postare a atras cele mai multe femei; …» | după lista celor 5 întrebări: «Postările personale nu intră în aceste întrebări (`content_strategy.md`, «Postari personale»).» Rd. 63 «top 3 postări» și rd. 62 «câte materiale au fost publicate»: «fără cele personale (numărul lor, dacă e cazul, doar ca «publicat» fără cifre)» [de confirmat: (1) în privința numărului, dacă personalele se mai numără]. |
| P5 | `abordare-noua/05-analiza-de-duminica.md` | «Care postare a atras cele mai multe femei? … Ce postare a adus vizite pe profil?» | **Nu se modifică** (verbatim). **Fără conflict de text:** întrebările spun «postare» fără excepție, iar excluderea se scrie în fișierele directorului (P3d, P4d), nu în `05`. |
| P6 | `orchestrator.md`:32 (pct 6, evidența) | «„publicat” când spune ea că a postat și statisticile din capturi (cifre reale).» | «„publicat” când spune ea că a postat și statisticile din capturi (cifre reale), cu excepția postărilor personale (doar „publicat”, fără statistici; `content_strategy.md`, «Postari personale»).» |
| P6b | `orchestrator.md`:70 («Fișierul PENTRU-ANDREEA») și `sablon-PENTRU-ANDREEA.md`:13 | `orchestrator.md`: «secțiunea «Ce ai de făcut» o completezi tu după șablon (ordinea, ora din plan, citirile, sunetul propus de director)»; șablon rd. 13: «Citiri: 24h {{zi}}, 48h {{zi}}, TikTok și Instagram separat.» | orchestrator: «(ordinea, ora din plan, citirile (nu la postările personale), sunetul…)»; șablon rd. 13: după «separat.» adaugă «(se scoate la postarea personală)» (șablonul spune deja la rd. 5 că se scot secțiunile care nu se aplică). |
| P7 | `CLAUDE.md` | grep «48 de ore/citiri/statistici»: nicio regulă despre citiri pe postare; rd. 22–23 (director: «statistici (inclusiv analiza de duminică)») | **Nu se modifică** în afara P1b. Fără conflict. |
| P8 | `unelte.md`:20 | «Analiza de duminică… capturile de statistici trimise de Andreea» | **Nu se modifică.** Fără conflict (nu cere capturi pe fiecare postare). |

### Planul curent 2–8.12 (Du 6 Moș Nicolae, personală)
Planul a rămas exceptat de la regula «doar până duminică» («Il lasam asa pe asta»); B e altă decizie și nu are o excepție dată. Confirmat în sursă:
- `plan` rd. 47: «**Citiri:** 24h Lu 7, 48h Ma 8.» → cu B: șters.
- `plan` rd. 45 («De ce»): «[F] Luxury Life (personală, 21.11): la ~6 zile 221 viz., 4 aprecieri, **2 comentarii** … Indicator: **comentarii** (prioritatea 5).» → justificarea folosește statisticile unei personale și un indicator; cu B se rescrie «De ce» fără cifre de personală [H sau «test»]. Cifrele din log rămân istoric.
- `plan` rd. 13: mixul rubricilor din «ultimele 7 publicate» numără 04 (Luxury Life, Rutina) ca reper de rubrici → cu B, personalele nu se mai numără.
- `plan` §5, rd. 72 («Itemii acestui plan | … | salvări, distribuiri, … comentarii») și rd. 73 (analiza de duminică): Du 6 nu intră.
- Modificările planului le face `director-marketing` (planul e scris de el; `orchestrator.md` rd. 8, 12), cu aprobarea ei.
**[de confirmat]** (observația mea, nu decizie a ei): B se aplică și lui Du 6, sau planul curent rămâne cum e și pentru B, cum a spus pentru perioadă. Nu decid.

### Contradicții și consecințe (confirmate direct în sursă)
1. `content_strategy.md`:19–20 «se compara postarea personala cu cele beauty… (~48h)» contrazice B (P1). Fișier vechi, decizie mai nouă a ei: se actualizează; nu e BLOCANT.
2. `prompts/director_marketing.md`:49 («Auditul pe rubrici») numără toate postările din log, inclusiv personalele: contrazice «nici ca reper de rubrici» (P4c).
3. Plan 2–8.12, rd. 45–47, 13, §5: vezi mai sus.
4. Fără contradicție: `05` (verbatim, P5), `CLAUDE.md` (P7), `unelte.md` (P8), `director-marketing.md` rd. 22 și 24 (planificarea personalelor rămâne; P3e).
5. Nerepetarea ideilor și «Sfaturi/idei spuse» din log (`CLAUDE.md` «Nu repeta unghiul…», `orchestrator.md`:32, `director-marketing.md` regula 14): rămân în vigoare, în afara efectului lui B (punctul 2 [de confirmat]). `orchestrator.md`:32 spune «„draft” … și „publicat”»: rândul din log al unei personale rămâne.

### Ipoteze / neconfirmate (§7)
- N4: profilul strategic și fișele `agent-postare.md`, `agent-poza.md`, `verificator-imagini.md`, `research.md`, precum și skill-urile, citite doar prin grep pe alte cuvinte; **NEVERIFICAT** dacă cer citiri/capturi pe postări personale (grep pe «48h/24h/citiri/captur» s-a făcut doar în fișierele din domeniu).
- H3: «reper de rubrici» (formularea orchestratorului) = ce face «Auditul pe rubrici» și «mixul rubricilor din ultimele 7» din plan; nu există alt loc scris care folosește personalele ca reper (N4).
- H4: B lasă personalele în `outputs/log.md` doar ca evidență (cum spune cererea: «rămân în plan și în jurnal»); punctul 2 [de confirmat] decide folosirea la nerepetare.

### Reguli verificate (§7)
Nu extind peste cuvintele ei (A/B și două puncte nedecise marcate [de confirmat]) ✓ · `05` verbatim nemodificat ✓ · text vechi, text nou, fișier:rând, contradicții ✓ · Loc unic (P1, P1b) ✓ · Nu decid (1), (2) și planul curent ✓ · Fără modificări în afara raportului ✓ · Verificare incompletă (N4): fără CURAT ✓
