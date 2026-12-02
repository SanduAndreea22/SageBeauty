# Audit reguli, 02.12.2026: «planul doar până duminică» (versiunea 2, cu D3)

Cereri (nemodificate): `content_agent/delegari/cereri/2026-12-02-auditor-reguli-plan-pana-duminica.md` («de acum in colo planul sa fie facut doar pana duminica») și `…-d3.md` («D3: doar de analiza»; planul curent: «Il lasam asa pe asta»).
Domeniu: textul exact propus pentru locurile unde se definește perioada planului, contradicții, itemuri care nu încap. Nu am modificat nicio regulă și nu am atins `outputs/`; scriu doar acest raport.

## Schimbări față de versiunea anterioară
1. D3 aplicat: duminica = doar zi de analiză, fără postare. Fraza de bază S și T1 spun asta.
2. Planul 2–8.12 rămâne exceptat (cuvintele ei). BLOCANT-ul din versiunea 1 (planul 01.12 vs regula 02.12) e **ÎNCHIS**: a decis ea. D2 dispare. Excepția se notează în `preferinte.md` (de orchestrator), nu în textul regulii.
3. D1 și D4 sunt marcate «[de confirmat]» în textele propuse.
4. D5 (O1 și O2) scos.
5. Contradicții noi din D3 (pct. 6 din §2): «personale fără beauty sâmbăta sau duminica» (`content_strategy.md`:15, `director-marketing.md`:53) cer corectură.

## VERDICT: CONFLICTE (în domeniul cererii); fără BLOCANT. Verificare INCOMPLETĂ în afara domeniului: NEVERIFICAT (lista din §6). Nu dau CURAT.

## 1. Textul exact propus, pe locuri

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

## 2. Contradicții, învechite, dubluri (confirmate direct în sursă)
1. **Planul 2–8.12 vs regula nouă: REZOLVAT de ea** («Il lasam asa pe asta», cererea D3). Lu 7 și Ma 8 rămân (plan rd. 26–27). Nimic de mutat; nicio redenumire.
2. **«Plan tipic o săptămână-două» și «plan pe luna asta»** (`content_strategy.md`:124, :42) contrazic «doar până duminică». Corectură: T4b, T4c.
3. **Perioada definită în mai multe locuri** (CLAUDE.md:58; director-marketing.md:48, :72; director_marketing.md:83; content_strategy.md:27; INDEX.md:3). Loc unic CLAUDE.md; celelalte trimit (T1–T7).
4. **Închiderea planului:** `orchestrator.md`:32 «îl mută» vs `CLAUDE.md`:58 «fara copiere sau mutare». Corectură: T6.
5. **Învechit:** `INDEX.md`:3 «acum: pe pauză (14.11.2026)» vs `context/plan_continut.md`:3 (plan activ 2–8.12) și `abordare-noua/00-CITESTE-ma.md`:14. Corectură: T7.
6. **Duminica ca zi de postare (nou, din D3).** «doar de analiza» contrazice: `content_strategy.md`:15 și `director-marketing.md`:53 («doar sâmbăta sau duminica»); `prompts/director_marketing.md`: nimic de schimbat. Corectură: T2b, T4e. Sursa veche: Andreea, 03.11 și 15.11 (`preferinte.md` rd. 604, 902–906); D3 e mai nouă, deci fișierul vechi se actualizează, nu e BLOCANT. Fără contradicție: planul 2–8.12 are Du 6 postare, dar e exceptat.
7. **Ferestre Mi–Ma în practică** (`INDEX.md` rd. 7, 12, 13: 4–10.11, 11–17.11, 2–8.12). Cu T1 planurile care încep la mijlocul săptămânii sunt mai scurte (ex. început Mi → până Du, cu duminica doar analiză). Ținta de 4 postări: T3b/T4d [de confirmat: D4].
8. **Fără contradicție (verificat):** `director_marketing.md` rd. 62–68 (raport săptămânal), rd. 82 («planul saptamanii»), `studio_campanie.md` rd. 72, `orchestrator.md` rd. 29, 56, 61, `CLAUDE.md` rd. 22–23, `unelte.md` rd. 20, `verificare.md` rd. 209, `01-strategie-de-crestere.md` rd. 50–52 (exemplu, nu regulă: `preferinte.md` rd. 899).

## 3. Itemuri care nu încap / planuri care încep la mijlocul săptămânii
- Planul curent 2–8.12: exceptat; niciun item de mutat.
- Planurile următoare: ultima zi de postare e sâmbăta (duminica doar analiză). Nu există în cuvintele ei o regulă despre ziua de start sau numărul minim de zile; nu propun una.
- Citirile (24h/48h) pot cădea duminica sau după; nu sunt itemi de plan.

## 4. Neconfirmate / ipoteze / decizii ale Andreei
Decizii ale ei, încă neconfirmate (în texte marcate «[de confirmat]»):
- **D1:** duminica e inclusă în perioada planului, ca zi de analiză (ultima zi din nume). Dacă nu, planul se termină sâmbătă și textele T1, T2, T3, T4 se schimbă în consecință.
- **D4:** ținta de 4 postări rămâne «țintă, nu obligație», proporțională cu zilele de postare rămase (T3b, T4d).
Neconfirmate direct: N1 `agent-*.md` și prompturile `instagram_*_prompt.md` citite doar prin grep (n-am găsit alt text despre perioada planului); N2 `outputs/log.md`, `idei_in_asteptare.md` (necitite); N3 `beauty-editorial-strategy-v2.0.md` rd. 222, 286 («2 săptămâni»), ciornă neaprobată («Lasam cum e», `preferinte.md` rd. 1392–1394), nu e în vigoare.
Ipoteze: H1 «planul următor se hotărăște duminică» (`preferinte.md` rd. 1427) rămâne compatibil cu T1 (duminica = analiză + decizia planului următor); H2 `01-strategie-de-crestere.md` rd. 3, 11 («calendar 30 de zile») = brieful ei verbatim, «Neaprobat ca plan», nu se editează.

## 5. Reguli verificate
- Nu modific reguli; raportez ✓ · Nu verific conținut din `outputs/` (am citit doar `outputs/planuri/`, cerute de domeniu) ✓ · Scriu doar în `content_agent/audit/` ✓ · Domeniul din cerere, fără extindere; fără D5 ✓ · Nu aleg între reguli contradictorii; conflictul planului curent e rezolvat de ea ✓ · D1, D4 marcate [de confirmat] ✓ · Citate + fișier:rând + corectură + fișier pentru fiecare problemă ✓ · Loc unic respectat (T1b) ✓ · Fără git/publicare ✓ · Dezvoltarea observațiilor, Pasul 0: nu se aplică ✓ · Protocolul de gestionare a regulilor: sunt la pasul 1; pașii 2–6 nu sunt ai mei ✓ · Verificare incompletă declarată, fără CURAT ✓

## 6. Evidența fișierelor
**Citite integral:** fișa `auditor-reguli.md`; cererile (ambele); `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00`, `01`, `05`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md` (textul din contextul sesiunii, plus rd. 56–61 în fișier); `orchestrator.md`; `verificare.md`; `unelte.md`; `director-marketing.md`; `prompts/director_marketing.md`; `studio_campanie.md`; `content_strategy.md`; `plan_continut.md`; `outputs/planuri/2026-12-02_12-08-plan.md`; `outputs/planuri/INDEX.md`; `sablon-PENTRU-ANDREEA.md`.
**Parțial:** `preferinte.md` rd. 1370–1519 + rânduri din grep; `outputs/planuri/2026-11-23_11-29-plan.md` rd. 1–30; `STARE.md` rd. 1–30; grep pe «săptămân», «duminic», «plan activ», «outputs/planuri», «plan_continut» în fișierele de reguli.
**Necitite (NEVERIFICAT):** profilul strategic (doar grep), `abordare-noua/02, 03, 04, 06, 07, 08`, restul `context/`, `prompts/README.md` și prompturile `instagram_*` (doar grep), restul fișelor din `.claude/agents/` și `.claude/skills/` (doar grep), `outputs/log.md`, `idei_in_asteptare.md`. Motiv: cererea e restrânsă la perioada planului; nu declar auditul complet.
