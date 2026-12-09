# Audit fișier cu fișier, nr. 1: `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (15.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-15-1900-auditor-reguli-fisier-01-greseli.md` (cuvintele Andreei, inclusiv «Aleg A» și «verifice fișierele unul câte unul»). Adăugirea tehnică a orchestratorului (separată de cerere): fiecare rând din fișier se compară cu tot folderul `content_agent/context/abordare-noua/` (00–06), care câștigă la conflict. Domeniul: doar acest fișier (24 de reguli, r.1–30), comparat cu locurile unice și cu `abordare-noua/`. N-am modificat nicio regulă, n-am atins `outputs/` (doar `Glob` pentru existență), n-am rulat git. Rapoartele anterioare nu sunt suprascrise.

Numerotare: regula N din fișier este la rândul N+6 (regula 1 = r.7 ... regula 24 = r.30).

## VERDICT: CONFLICTE (0 BLOCANT) — fără verdictul CURAT

- **Niciun BLOCANT.** Fiecare punct are un câștigător clar (decizie datată a Andreei sau loc unic).
- **Față de `abordare-noua/` (00–06):** niciun rând din fișier nu cere ceva din abordarea veche (grep pe: Canva, Threads, pilon, Story/Stories, avatar, ElevenLabs, comentariu, 80/20, «7 pe săptămână», voiceover, Glow Diary, Investigation, Honest Reviews = 0 rezultate). Nepotrivirile găsite sunt rămășițe de formulare (pct. 1, 2, 3, 5), nu cerințe ale vechii abordări.
- **NEVERIFICAT:** (a) dacă trimiterile la «GRESELI N» din celelalte fișiere indică regula corectă: grep-ul pe tot repo-ul a dat 100+ rezultate, am văzut doar începutul listei (STARE.md, orchestrator.md, preferinte.md până la r.847) și nu le-am verificat pe toate; (b) fișiere citate de fișier dar necitite integral de mine în această rulare (secțiunea C); (c) că textul aplicat în fișier e identic cu cel aprobat în conversație (fără git, fără conversație).

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. Regula 17 (r.23): Fișa de surse are 3 câmpuri și 2 tipuri; locul unic are 4 câmpuri și 4 tipuri**
- GRESELI r.23: «Pasul 0: scrii „Fișa de surse” (tip / surse folosite și rolul lor / surse excluse). Recenzie = ... Educațional = ...». Nu apar RUBRICA, MIXT, STUDIO.
- `content_agent/CLAUDE.md`, «Selecția informațiilor» (Pasul 0): «`TIP: …` / `SURSE FOLOSITE (și rolul fiecăreia): …` / `SURSE EXCLUSE: …` / `RUBRICA: …`»; tipurile 1–7 includ MIXT (pct. 5) și STUDIO (pct. 7). Rubrica fără brief: `preferinte.md` r.949 (15.11). `abordare-noua/00-CITESTE-ma.md` r.7: tipul (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și formatul sunt axe separate.
- Câștigă: `content_agent/CLAUDE.md` (locul unic, rândul «Pasul 0 / Fisa de surse» din tabela «Loc unic»). Același tip de rămășiță ca pct. 3 din `2026-11-15-audit-reguli-complet-2.md`.
- Corectură propusă (text exact), în `GRESELI-CARE-NU-SE-REPETA.md` r.23: «Pasul 0: scrii „Fișa de surse” (tip / surse folosite și rolul lor / surse excluse).» → «Pasul 0: scrii „Fișa de surse” (câmpurile exacte: `CLAUDE.md`, „Selecția informațiilor după tipul de conținut”).» Restul regulii rămâne.

**2. Regula 16 (r.22): «păreri ale altora» fără «inventate»**
- GRESELI r.22: «NICIODATĂ inventate, nici cu aprobare: prețuri, produse, ce conține produsul, cifre, afirmații medicale, păreri ale altora».
- `REGULI-COMUNE.md` r.10: «păreri sau cuvinte INVENTATE puse în gura altor persoane»; permise: rezultatul real al altcuiva dintr-un mesaj real, citatul real găsit de `research`, cu URL. `CLAUDE.md` («Dezvoltare, nu inventie»): «pareri inventate ale altora».
- Citit literal, GRESELI interzice și citatul real cu URL, pe care locul unic îl permite.
- Câștigă: `REGULI-COMUNE.md` §1 (loc unic pentru limite, `CLAUDE.md` tabela «Loc unic»).
- Corectură propusă, GRESELI r.22: «păreri ale altora» → «păreri sau cuvinte inventate ale altora».

**3. Regulile 6 și 16 (r.12, r.22) nu pomenesc postările personale și Studio, care apar în locul unic**
- GRESELI r.12: «Experiențe și păreri în vocea ei — doar la EXPERIENȚĂ/MIXT»; r.22 (limita 2): «nu adaugi experiențe ... pe care nu le-a exprimat».
- `REGULI-COMUNE.md` r.8: excepția «se aplică la EXPERIENȚĂ, MIXT și postări personale»; `REGULI-COMUNE.md` §6 (r.38) și `CLAUDE.md` pct. 7: la TIP: STUDIO experiențele imaginare, inclusiv în persoana I, sunt permise (Andreea, 12.11: «Asta e oficial»). Regula 5 (r.11) și regula 11 (r.17) din GRESELI pomenesc deja excepția Studio; regulile 6 și 16 nu.
- Câștigă: `REGULI-COMUNE.md` §1 și §6 (loc unic, decizia ei 12.11). Nu e BLOCANT: Andreea a decis Studio; lipsește doar trimiterea.
- Corectură propusă: GRESELI r.12, după «doar la EXPERIENȚĂ/MIXT»: adaugă «și postări personale (Studio: `REGULI-COMUNE.md` §6)».

**4. Regula 22 (r.28) nu are excepția caruselului de recenzie din locul unic**
- GRESELI r.28: «Caption-ul și descrierea nu repetă textul de pe imagini ... Nici textul copertei, nici rezumatul slide-urilor», cu locul unic `tone_of_voice.md` («Caption IG — regula unică»).
- `context/tone_of_voice.md` r.40: «Excepția caruselului de recenzie de produs (caption de 2 propoziții, a doua spune ce primește ...) RĂMÂNE, exceptată de la regula de mai jos (Andreea, 16.10: „conflict 2 da”)».
- Câștigă: `tone_of_voice.md` r.35, r.40–41 (locul unic).
- Corectură propusă, GRESELI r.28, la sfârșit, înainte de «Locul unic»: adaugă «Excepție: caruselul de recenzie de produs (`tone_of_voice.md`, r.40).»

**5. Regula 5 (r.11): «Ea doar aprobă ideile și generează pozele» vs abordarea nouă și pozele reale făcute de ea**
- GRESELI r.11: «Ea doar aprobă ideile și generează pozele.»
- `abordare-noua/01-strategie-de-crestere.md` r.48: «Introducem: fotografii reale cu produsele, swatch-uri, texturi, aplicarea produselor, fotografii personale ...»; `context/reguli_imagini.md` r.11: pozele noi făcute de ea (swatch-uri, 15.11) se pot posta când directorul le pune în plan și ea aprobă; `preferinte.md` r.949 (AH), r.879 (primul swatch făcut de ea).
- Câștigă: `abordare-noua/01` r.48 și `reguli_imagini.md` r.11 (decizia ei, 15.11). Fraza «doar» devine inexactă. Rămâne valabilă ideea regulii (nu-i pui întrebări de fapt).
- Corectură propusă, GRESELI r.11: «Ea doar aprobă ideile și generează pozele.» → «Ea aprobă ideile și generează imaginile; pozele reale pe care le face ea (ex. swatch-uri) intră când directorul le pune în plan și ea aprobă (`reguli_imagini.md` §1).»

**6. Regula 12 (r.18): «orice» și «Nu trimiți nimic cu ✗ nerezolvat» vs rapoartele integrale și BLOCANT**
- GRESELI r.18: «Inainte sa-i dai Andreei orice, rulezi `auditor-copywriting` ... Nu trimiți nimic cu ✗ nerezolvat.»
- `orchestrator.md` r.11 (Limite de rol, pct. 5): rapoartele cerute explicit de ea (audituri, analize) «îi sunt prezentate integral, exact cum le-a livrat agentul»; `CLAUDE.md` («Problema importantă = BLOCANT»): la a doua picare, BLOCANT se arată Andreei (deci ajunge la ea ceva cu ✗). `auditor-copywriting` verifică texte de publicat (`orchestrator.md` r.21, 3c), nu rapoarte, planuri sau răspunsuri.
- Citit literal, regula cere auditul de copywriting și pe acest raport, ceea ce e imposibil de făcut cu sens.
- Câștigă: `orchestrator.md` («Limite de rol» pct. 5, 3c) și `CLAUDE.md` (BLOCANT).
- Corectură propusă, GRESELI r.18: «Inainte sa-i dai Andreei orice, rulezi» → «Inainte sa-i dai Andreei orice conținut de publicat, rulezi»; «Nu trimiți nimic cu ✗ nerezolvat.» → «Nu trimiți conținut cu ✗ nerezolvat (în afară de BLOCANT, care i se arată ca BLOCANT).»

**7. Regula 15 (r.21) vs regula 5 (r.11): lista întrebărilor permise**
- GRESELI r.21: «Nu ceri clarificări Andreei decât dacă sensul unei note e imposibil de stabilit.» r.11 enumeră și alte întrebări permise (plan, experiență propusă, tip neclar, format neclar, poza lipsă, delegare neclară).
- Două reguli din același fișier cu liste diferite de excepții. Regula 5 e lista completă; regula 15 e despre sensul notelor.
- Câștigă: regula 5 (r.11), pentru că enumeră toate excepțiile.
- Corectură propusă, GRESELI r.21: «Nu ceri clarificări Andreei decât dacă sensul unei note e imposibil de stabilit.» → «Nu ceri clarificări de sens Andreei decât dacă sensul unei note e imposibil de stabilit (celelalte întrebări permise: regula 5).»

**8. Adnotări despre reguli vechi și agenți retrași (Andreea, 14.11: «nu se explică»)**
- `preferinte.md` r.826: «texte vechi care contrazic abordarea nouă se șterg sau se înlocuiesc, nu se explică».
- GRESELI: r.12 «înlocuiește „puteți inventa” din 11.10»; r.17 «a absorbit `paznic-reguli` și `editor`, retrași»; r.18 «înlocuiește `paznic-reguli`, retras 13.11»; r.20 «(13.11 ...; înainte: `editor`)»; r.22 «Înlocuiește „puteți inventa” (11.10) în partea de observații/motive»; r.29 și r.30 «Caz: ...» (incidente ca exemplu).
- Nu contrazic abordarea nouă; sunt istoric în fișier activ, iar numele `paznic-reguli` și `editor` apar ca agenți (sunt retrași în `.claude/agents-retrase/`, `CLAUDE.md` «Echipa ca agenți separați»).
- Câștigă: `preferinte.md` r.826. Decizia ștergerii rămâne a ei (Grupa 4, pct. 1; același punct ca pct. 9 din `2026-11-15-audit-reguli-complet-2.md`, încă neaprobat).
- Corectură propusă (text exact, după aprobare): se șterg, în GRESELI, propozițiile: r.12 «(Andreea, 12–13.10; înlocuiește „puteți inventa” din 11.10)» → «(Andreea, 12–13.10)»; r.18 «, înlocuiește `paznic-reguli`, retras 13.11»; r.20 «; înainte: `editor`»; r.22 «Înlocuiește „puteți inventa” (11.10) în partea de observații/motive.»; r.17 din «a absorbit» până la «retrași»; liniile «Caz: ...» (r.29, r.30) rămân sau se șterg, la alegerea ei.

**9. Titlurile secțiunilor citate diferă ca diacritice față de titlurile din `content_agent/CLAUDE.md`**
- GRESELI r.17: «`CLAUDE.md`, „Echipa ca agenți separați”» și «„Problema importantă = BLOCANT”». În `CLAUDE.md` titlurile sunt scrise fără diacritice: «## Echipa ca agenti separati (`.claude/agents/`)» (r.139) și «Problema importanta = BLOCANT». `REGULI-COMUNE.md` §4 cere să găsești secțiunile după titlu cu `Grep`; un grep cu diacritice nu le găsește.
- Nu e contradicție de conținut. Câștigă: titlul real din `CLAUDE.md`.
- Corectură propusă, GRESELI r.17 (și r.23 unde se citează titluri): citarea titlurilor exact ca în `CLAUDE.md` («Echipa ca agenti separati», «Problema importanta = BLOCANT»). Alternativ, decide ea dacă se scriu cu diacritice în `CLAUDE.md` (fișierul 3 din registru).

**10. Regula 8 (r.14) vs regula 11 (r.17): «o singură trecere» față de «o trecere + O reverificare»**
- GRESELI r.14: «O singură trecere, nu 12. ... același agent re-verifică după reparații.» r.17: «Limită: o trecere + O reverificare pe agent».
- Nu e conflict real (r.14 nu zice că nu există reverificare), dar «o singură trecere» se poate citi ca interdicție. Câștigă: regula 11 (r.17) și `CLAUDE.md` (limita de runde).
- Corectură propusă, GRESELI r.14: «O singură trecere, nu 12.» → «O singură trecere pe agent, plus reverificarea după reparații (regula 11), nu 12.»

**11. Bannerul r.3 e dublat în `content_agent/CLAUDE.md` r.3**
- GRESELI r.3 și `CLAUDE.md` r.3: același text «REGULILE TREBUIE RESPECTATE TOATE. DACĂ SE BAT CAP ÎN CAP, SE ANUNȚĂ PE ANDREEA ...» (identic acum). Două exemplare pot diverge.
- Nu e defect acum. Propunere: păstrat în ambele (GRESELI e citit primul de toți agenții, `CLAUDE.md` doar de unii), cu GRESELI ca loc unic; `CLAUDE.md` r.3 devine trimitere. Decide ea (Grupa 4, pct. 2). Nu o public ca modificare recomandată.

### Rânduri comparate cu `abordare-noua/` fără nepotrivire (verificate)
- Regula 7 (r.13) «Fără limită de cuvinte pe slide» vs `03` r.12 «The Beauty Club: text puțin»: fără conflict; `preferinte.md` r.822–823 (Andreea, 14.11: «Nimic de schimbat în reguli ... „text puțin” e direcție de rubrică, transmisă prin brief»).
- Regula 7 «Fără prețuri pe imagini» vs `preferinte.md` r.907 (prețurile doar dacă le dă ea, nu pe imagine) ✓. Trimiterea «`identitate_vizuala.md` pct. 4» există (r.24) ✓.
- Regula 10 (r.16) «Fără „Urmează…”» vs `01` r.43 («CTA natural», concluzie): fără conflict (CTA ≠ anunț scris pe imagine).
- Regulile 2, 3, 4, 6, 16 (voce, dezvoltare) vs `01` r.8–10 («Beauty fără filtru», opinii sincere) și r.64 («nu inventa date»): aliniate; `02` «The Honest Verdict ... fără obligația de a lăuda» e compatibilă cu limita 3 («nu transformi o observație subiectivă în afirmație obiectivă»).
- Regula 17 (r.23) «Educațional = notele ei NU intră» vs `02` r.48–49 (educaționalul în orice rubrică) și `00` r.7: aliniată (în afară de pct. 1).
- Regula 22 (r.28) «Titlul TikTok»: TikTok rămâne platformă (`preferinte.md` r.852) ✓.
- Rubricile, publicul 24–35, ritmul, programul: GRESELI nu le conține (corect, sunt la locul lor).

### Grupa 2 — neconfirmate
- Dacă toate cele peste 100 de trimiteri «GRESELI N» din alte fișiere indică numărul corect (am văzut doar o parte a listei).
- Dacă regulile 18–21 (r.24–27) au fost vreodată contrazise în fișele agenților (nu am citit fișele în această rulare).
- Dacă fraza din r.16 «Doar săgeata „→” sau nimic» e aplicată în `instagram_carousel_prompt.md` (fișier necitit acum).

### Grupa 3 — ipoteze
- Regulile 9, 11, 12, 18–21 (r.15, 17, 18, 24–27) sunt scrise cu «tu» = orchestratorul, dar fișierul îl citesc toți agenții; un agent poate lua «rulezi `auditor-copywriting`» ca instrucțiune pentru el. Ipoteză, nu am dovadă că s-a întâmplat. Propunere de lămurit prin protocol: eticheta «(orchestrator)» la începutul acestor reguli.
- Pct. 1, 2, 3 vin probabil din aceeași cauză ca în rapoartele anterioare: decizia a fost aplicată în fișierele numite în punct, nu în toate locurile cu aceeași idee.

### Grupa 4 — decizii care aparțin Andreei
1. Ștergerea adnotărilor istorice din GRESELI (pct. 8), în acord cu `preferinte.md` r.826; include dacă rămân sau nu liniile «Caz: ...» (r.29, r.30).
2. Dacă bannerul r.3 rămâne în ambele fișiere sau doar în GRESELI (pct. 11).
3. Pct. 9: titlurile din `CLAUDE.md` rămân fără diacritice sau se scriu cu diacritice (decizia se ia la fișierul 3 din registru).
4. Textele exacte de la pct. 1–7 și 10 cer aprobarea ei înainte de aplicare (protocolul, pașii 2–4).

## B. Ordinea de prioritate pe punct (CLAUDE.md, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `content_agent/CLAUDE.md` Pasul 0 | loc unic; `preferinte.md` r.949 |
| 2 | `REGULI-COMUNE.md` §1 | loc unic |
| 3 | `REGULI-COMUNE.md` §1 și §6 | loc unic; decizia 12.11 |
| 4 | `tone_of_voice.md` r.40 | loc unic |
| 5 | `abordare-noua/01` r.48 + `reguli_imagini.md` r.11 | Andreea acum |
| 6 | `orchestrator.md` pct. 5, 3c + `CLAUDE.md` BLOCANT | locuri unice |
| 7 | regula 5 din GRESELI | lista completă a excepțiilor |
| 8 | `preferinte.md` r.826 | Andreea 14.11 |
| 9 | titlul real din `CLAUDE.md` | sursa titlului |
| 10 | regula 11 + `CLAUDE.md` | limita de runde |

## C. Fișiere citite
**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–44.
- `content_agent/context/abordare-noua/` 01 (r.1–64), 02 (r.1–49), 03 (r.1–19), 04 (r.1–13), 05 (r.1–11), 06 (r.1–18).
- `content_agent/orchestrator.md` r.1–65; `content_agent/context/reguli_imagini.md` r.1–60; `content_agent/context/tone_of_voice.md` r.1–100; `content_agent/context/identitate_vizuala.md` r.1–76.
- `content_agent/audit/00-registru-fisier-cu-fisier.md` r.1–56; `content_agent/audit/2026-11-15-audit-reguli-complet-2.md` r.1–216; cererea de azi r.1–21.

**Parțial:**
- `content_agent/context/preferinte.md`: r.740–973 cu `Read`; plus un grep pe tot repo-ul pentru trimiterile «GRESELI N» (rezultatul văzut doar în preview, până la r.847 din preferinte). Necitit: r.1–739 (fișier «la nevoie»).
- `content_agent/CLAUDE.md`: textul integral l-am primit în context (nu cu `Read`); numerele de rând (r.139 și 3 rânduri-lungi) le-am luat cu `Grep`; titlurile citate le-am confirmat cu `Grep`.
- `content_agent/context/limba_romana_beauty.md`: doar `Grep` pe titlul «Verificarea ca editor nativ» (r.8) ✓.
- `content_agent/audit/2026-11-15-audit-reguli-complet.md`: doar `Grep` pe «GRESELI».

**Necitite (motiv):** `/CLAUDE.md` (rădăcină; primit în context, nu citit cu `Read`), `content_agent/verificare.md`, `unelte.md`, `context/instagram_brand_strategy_profile.md`, `context/content_strategy.md`, `context/limba_romana_beauty.md` (în afară de titlu), tot `prompts/` și `.claude/agents/` (în afară de `Glob` pentru `arbitru.md`): cererea este pe un singur fișier (GRESELI) și pe comparația cu `abordare-noua/`; copiile regulilor din ele sunt domeniul fișierelor următoare din registru. `outputs/` (interzis; `Glob` pentru `outputs/rapoarte/` și `outputs/arhiva/rapoarte/` citate în regula 18: există ✓). Din lista obligatorie a fișei mele n-am citit tot, deci nu declar verificarea completă pe tot proiectul; declar-o completă doar pentru comparația fișierului cu `abordare-noua/` și cu locurile unice citite mai sus.

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ (pct. 2: r.22 vs `REGULI-COMUNE.md` r.10; pct. 4: r.28 vs `tone_of_voice.md` r.40; pct. 5: r.11 vs `abordare-noua/01` r.48; pct. 6: r.18 vs `orchestrator.md` r.11)
- Reguli învechite: ✗ (pct. 5 «doar aprobă ... generează pozele»; pct. 8 adnotările și agenții retrași)
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ (pct. 1 Fișa de surse; pct. 11 bannerul; pct. 3 și 2 limitele dezvoltării)
- Trimiteri rupte: ✓ pentru fișierele și secțiunile citate de GRESELI (`limba_romana_beauty.md` «Verificarea ca editor nativ» r.8; `reguli_imagini.md` §5; `identitate_vizuala.md` pct. 4; `orchestrator.md` «Limite de rol» pct. 3; `.claude/agents/arbitru.md`; `outputs/rapoarte/`, `outputs/arhiva/rapoarte/`; `tone_of_voice.md` «Caption IG — regula unică»); ✗ trimiteri imprecise: pct. 9 (diacritice în titluri); NEVERIFICAT: trimiterile «GRESELI N» din alte fișiere
- Reguli imposibile: ✗ (pct. 6: «orice» include rapoarte care se prezintă integral)
- Sursă și statut: ✓ regulile au sursă și dată; ✗ pct. 5 (formulare depășită de decizia 15.11)
- Aceeași sarcină, instrucțiuni diferite: ✗ (pct. 1 conținutul Fișei de surse; pct. 7 lista întrebărilor)
- Pasul 0 (tip → surse): ✗ pct. 1 (regula 17 nu conține RUBRICA, MIXT, STUDIO); regulile Pasului 0 din `CLAUDE.md` nu se bat între ele
- Aliniere la `abordare-noua/` (00–06): ✓ nicio cerință a vechii abordării; ✗ doar pct. 5 și pct. 1 (rămășițe de formulare)
- BLOCANT marcat: ✓ (niciun conflict nerezolvabil în siguranță)
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓

## E. Pentru orchestrator
CONFLICTE, 0 BLOCANT. Verificare completă doar pentru comparația fișierului cu `abordare-noua/` și cu locurile unice citite; NEVERIFICAT: trimiterile «GRESELI N» din celelalte fișiere, fișierele din lista obligatorie necitite acum (secțiunea C).

- Texte exacte de aprobat de Andreea înainte de aplicare: pct. 1, 2, 3, 4, 5, 6, 7, 8, 10 (pct. 9 și 11 sunt decizii ale ei, Grupa 4).
- Recomandare de proces: după aplicare, grep pe formulările vechi în tot repo-ul («doar aprobă ideile și generează pozele», «tip / surse folosite și rolul lor / surse excluse», «păreri ale altora») înainte de «aplicat»; apoi rulez din nou pe lotul atins.
