# Audit reguli, lot 2 (după aliniere), 15.11.2026

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-15-1220-auditor-reguli-lot-2.md` (cererea Andreei: «Vreau să ștergi tot ce ține de vechea abordare», «totul să se alinieze la noua abordare», «scot tot ce contrazice abordarea nouă»; lotul = 40 de fișiere atinse după raportul `2026-11-14-audit-reguli-lot-aliniere.md`). Nu am modificat nicio regulă. Raportul anterior nu e suprascris. N-am rulat git (fișa îl interzice), deci am citit starea de acum, nu diferența.

## VERDICT: CONFLICTE (0 BLOCANT) — VERIFICARE PARȚIAL INCOMPLETĂ

- **Niciun BLOCANT.** Toate punctele de mai jos au un câștigător clar (decizie datată a Andreei sau locul unic). Cele două întrebări rămase pentru ea (Grupa 4) nu blochează niciun flux.
- **Ce s-a aliniat corect față de raportul anterior:** Stories (contradicția internă), Studio (1–2 pe săptămână, slide-uri fără minim/maxim), rămășițele din `profilul_meu.md`, `audience.md`, `brand.md`, `tone_of_voice.md`, `content_strategy.md`, `unelte.md`, `verificare.md`, `auditor-copywriting.md`, profil §9, antetele din `abordare-noua/` și rapoartele din `director_marketing.md`. Detalii în secțiunea B.
- **Ce nu s-a aliniat încă (răspuns la «De ce nu se face?»):** corecturile aprobate au atins o formulare într-un loc din fiecare fișier, iar aceeași idee scrisă în alt loc din același fișier a rămas (bannere de citire din prompturi, rânduri «Pasul următor», rânduri de final de șablon, câmpuri «Tip»/«Scop», o linie din `identitate_vizuala.md`). Ipoteză, nedemonstrată: corecturile s-au aplicat pe lista aprobată, fără o trecere cu grep pe toate variantele formulării (vezi Grupa 3).
- **NEVERIFICAT:** (a) că textele aplicate sunt identice cu cele aprobate de Andreea în conversație (n-am git și conversația nu e în repo); (b) că `outputs/log.md` are coloana «Rubrica / unghi» (preferinte 15.11, UU) — `outputs/` nu se citește; (c) `STARE.md` (nu e pe lista fișei; doar grep); (d) `context/preferinte.md` r.1–865 (citit doar la nevoie: r.866–907 + grep); (e) dacă lista de 40 de fișiere e completă.

## A. Constatări noi (lot 2)

### Grupa 1 — confirmate direct în sursă

**1. `identitate_vizuala.md` se contrazice singur la «produs fără poză»**
- A: `context/identitate_vizuala.md` r.60: «Daca nu exista poza reala, nu se scrie promptul din memorie: alegi alt produs sau alt unghi, fara sa o intrebi».
- B: același fișier r.68: «daca produsul e in lista ei, dar lipseste poza, se cere poza de la ea o data, scurt, prin orchestrator»; la fel `reguli_imagini.md` r.53, `GRESELI-CARE-NU-SE-REPETA.md` r.11 (regula 5, excepția «poza lipsă a unui produs real din lista ei»), `verificare.md` r.176, `agent-carusel.md` r.60; preferinte 14.11 («aprob KK1–KK4»).
- Câștigă: `reguli_imagini.md` r.53 (sursa unică la imagini) + decizia KK. Corectură propusă, `identitate_vizuala.md` r.60: «… alegi alt produs sau alt unghi (fără să o întrebi) dacă produsul nu e în lista ei; dacă e în lista ei și lipsește poza, se cere poza o dată, prin orchestrator (rd. 68)».
- Rămășiță înrudită: `prompts/instagram_carousel_prompt.md` r.98: «Lipseste produsul potrivit → alegi alt produs sau alt unghi; nu o intrebi.» (nu face distincția din KK; `agent-carusel.md` r.60 o face). Aliniere la `agent-carusel.md` r.60.
- Notă (neconfirmat dacă mai are sens): `reguli_imagini.md` r.53 și `CLAUDE.md` («Loc unic», rândul «Imagini cu produse reale») spun «din planul 16–22.11». Planul e pe pauză din 14.11, iar Andreea a spus «O înlocuiește pe cea veche» (14.11). Propun scoaterea condiției de dată (decide Andreea).

**2. Pauza planului: rămân rânduri care cer «următorul item din plan» sau «plan nou»**
- Regula: `content_agent/CLAUDE.md` r.58: «PAUZA ACTIVA … fara „urmatorul item”»; preferinte 14.11 («Și pune planul pe pauză», T1–T3). Clauza «Cât timp planul e pe pauză» a fost pusă doar în paragraful «Idee de conținut» al prompturilor și fișelor.
- Rămase fără clauză:
  - `prompts/instagram_photo_prompt.md` r.141 și r.143; `instagram_post_prompt.md` r.112 și r.114; `instagram_reels_prompt.md` r.100 și r.102; `instagram_stories_prompt.md` r.115 («un pas concret din plan … (urmatorul item din plan)»); `instagram_carousel_prompt.md` r.164 («iei itemul din planul aprobat sau ceri un plan nou»).
  - `agent-reels.md` r.26 («un pas concret din plan») și r.40 (regula 11: «iei itemul din planul aprobat»; clauza de pauză e doar la r.20).
  - `context/content_strategy.md` r.38–41: la plan epuizat «orchestratorul o întreabă dacă vrea un plan nou», fără condiția pauzei (`CLAUDE.md` r.61: «un plan nou la cererea ei»).
- Câștigă: `CLAUDE.md` r.58 + preferinte 14.11. Corectură: în rândurile de mai sus, «un pas concret din plan / următorul item» devine «un pas concret (nu un item din plan cât timp planul e pe pauză)»; r.164/r.143/r.114/r.102 primesc aceeași clauză ca r.30/r.38/r.43; `content_strategy.md` r.40 se aliniază la `CLAUDE.md` r.61.

**3. `00-CITESTE-ma.md` lipsește din 5 prompturi, din README și din ordinea din `CLAUDE.md` rădăcină**
- `content_agent/CLAUDE.md` r.7 (locul unic): pasul 2 = `00-CITESTE-ma.md`, «orice alt „citește primul” … în ordinea de aici»; `REGULI-COMUNE.md` r.3 și r.24 și cele 14 fișe: la fel (preferinte 15.11, RR1–RR3).
- Divergențe:
  - Bannerul «Ordinea citirii (26.10; locul unic: `CLAUDE.md`, banner …)»: `instagram_photo_prompt.md` r.4, `instagram_post_prompt.md` r.4, `instagram_carousel_prompt.md` r.4, `instagram_reels_prompt.md` r.5, `instagram_stories_prompt.md` r.4. Listează «1) GRESELI 2) REGULI-COMUNE 3) fișa ta 4) profilul 5) limba», fără `00-CITESTE-ma.md`.
  - `prompts/README.md` r.3: «Citește întâi GRESELI, apoi CLAUDE.md», fără `00-CITESTE-ma.md`.
  - `CLAUDE.md` rădăcină («Continuitate între sesiuni», prima bulină): «Înainte de orice: citește `00-CITESTE-ma.md` …, apoi `STARE.md`. Apoi `GRESELI…`», deci alt «prim fișier» decât `GRESELI` r.5 («Citește asta PRIMA») și `content_agent/CLAUDE.md` r.5 și r.7.
  - `content_agent/CLAUDE.md` r.7 spune că orchestratorul citește `orchestrator.md` «imediat după `GRESELI`», adică înaintea pasului 2 (`00-CITESTE-ma.md`); ordinea orchestratorului e ambiguă.
- Câștigă: `content_agent/CLAUDE.md` r.7. Corectură: bannerele din prompturi și README: «GRESELI → `abordare-noua/00-CITESTE-ma.md` → REGULI-COMUNE → fișa ta …» (sau doar trimitere la `CLAUDE.md` r.7, fără listă copiată); `CLAUDE.md` rădăcină: o singură ordine (cere confirmarea Andreei dacă vrea `00-CITESTE-ma.md` înaintea lui `GRESELI`, vezi Grupa 4, pct. 2); `CLAUDE.md` r.7: poziția lui `orchestrator.md` față de pasul 2.

**4. «Tip» vs «scop» — rămășițe după SS1–SS5**
- Regula: preferinte 15.11 («Tip» = tipul de conținut EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO; «creștere/brand» = «scop»); `00-CITESTE-ma.md` r.7 (tipul de conținut e o axă separată).
- Rămase: `prompts/director_marketing.md` r.52 («… și tipul (creștere / brand)»); `director-marketing.md` r.38 (câmpurile obligatorii ale brief-ului: «Obiectiv, Rubrica, Format, **Tip**, Ce produce …», iar șablonul din prompt r.98 și r.105 are «Scop»); `content_strategy.md` r.129 («fiecare item are **un singur tip principal**», cu sensul creștere/brand, și «Un plan nou nu are toate itemii de același tip»).
- Câștigă: preferinte 15.11 (SS). Corectură: «tip» → «scop» în cele trei locuri; în `director-marketing.md` r.38 «Tip» → «Scop», ca să se potrivească cu șablonul (loc unic: `prompts/director_marketing.md`).

**5. `orchestrator.md`: două reguli nealiniate la decizii mai noi**
- (a) r.24 (pct 4, «Singurul care o întreabă pe Andreea. Doar: …») nu conține «poza lipsă a unui produs real din lista ei», dar `GRESELI` r.11 (regula 5, după KK, 14.11) o are. Câștigă `GRESELI` r.11 (mai nouă, regulă a Andreei). Corectură: se adaugă excepția în lista de la r.24, cu trimitere la `reguli_imagini.md`.
- (b) r.20 (pct 3a, 22.10): mesajul către Andreea = «doar prompturile gata de lipit …», dar r.65 (regulă permanentă, 06.11): «Mesajul ei trimite la fișier, nu lipește prompturile în conversație (decât la cerere)». Câștigă r.65 (mai nouă; `CLAUDE.md` r.57, «intrarea cea mai nouă o înlocuiește pe cea veche»). Corectură: r.20 se rescrie: mesajul trimite la fișierul `-PENTRU-ANDREEA.md` și spune ce are de făcut.

**6. `knowledge/profilul_meu.md`: două rămășițe**
- r.14: «Bio: „Machiaj, drumuri și gânduri 💄 Viața mea, fără filtru”» vs `brand.md` r.59–72 (bio nou aprobat 29–30.09; bio-ul vechi e marcat «înlocuită» la r.76) și r.3 din `profilul_meu.md` («dacă ceva diferă, sursa are dreptate»). Câștigă `brand.md`. Corectură: r.14 trimite la `brand.md` («Bio nou»).
- r.64: «Prețurile nu se folosesc în postări» vs `director-marketing.md` r.58 (regula 30: «apar doar dacă le-a dat ea; directorul decide la brief dacă intră în text, nu pe imagine») și preferinte 15.11 (VV3–VV4). Câștigă preferinte 15.11. Corectură: r.64: «Prețurile apar doar dacă le-am dat eu, nu pe imagini».

**7. `plan_continut.md`: bannerul spune «istoric», dar corpul are titluri «Reguli permanente … care se aplică»**
- r.1 (banner): «regulile din el … nu sunt active»; r.9: «Reguli permanente care se aplică (Andreea): personale doar Sa/Du …; maxim o zi liberă …; reels și «dau note» nu se propun; …»; r.94: la fel («Reels și «dau note» nu se propun»).
- Dintre ele, doar «personale doar sâmbăta/duminica» și «niciodată două la rând» mai sunt active (preferinte 15.11, D5, VV1; `content_strategy.md` r.15). Câștigă bannerul r.1 + `CLAUDE.md` r.57. Corectură: bannerul r.1 numește explicit ce rămâne activ (personale Sa/Du, niciodată două la rând) și ce nu (restul din r.9 și r.94), fără ștergerea planurilor (preferinte 14.11 «am șters prea mult»).

**8. Rubrică vs categorie în instrucțiunile pentru `log.md` (PARȚIAL din raportul anterior, pct 11)**
- `orchestrator.md` r.27 cere «Rubrica / unghi» în rândul din log; dar «Dupa livrare» din `instagram_photo_prompt.md` r.138, `instagram_post_prompt.md` r.107, `instagram_reels_prompt.md` r.95, `instagram_carousel_prompt.md` r.156, `agent-reels.md` r.87 spun «categoria din `content_strategy.md`», iar `instagram_stories_prompt.md` r.109 și `agent-stories.md` r.92 «aceeași categorie ca sursa». `content_strategy.md` r.98: rubricile sunt «singura structură»; «Rotatie de teme (categorii)» (r.69 ș.u.) rămâne fără nota «categorie = unghi, nu structură».
- Câștigă: `content_strategy.md` r.98 + `orchestrator.md` r.27. Corectură: în cele 7 locuri «categoria din `content_strategy.md`» → «rubrica (din `abordare-noua/02`) și unghiul»; o frază la r.69 din `content_strategy.md`.

**9. Mici divergențe de copie**
- `prompts/instagram_photo_prompt.md` r.141: «Stories doar daca le cere Andreea» vs `CLAUDE.md` r.19, `agent-poza.md` r.26 și r.85 («Stories doar dacă itemul din plan sau Andreea le cere»). Câștigă `CLAUDE.md` r.19.
- `instagram_brand_strategy_profile.md` r.3: «La conflict … câștigă acest profil» nu menționează că `context/abordare-noua/` câștigă și peste profil (`00-CITESTE-ma.md` r.5; `CLAUDE.md` r.57). Corectură: o clauză în r.3 (cu aprobarea ei).
- `REGULI-COMUNE.md` r.38: dublă virgulă («persoana I), , cu limitele»). Tipografic.
- `agent-reels.md` r.30 și r.35 (regulile 1 și 6) repetă aceeași regulă («Hook-ul oprește scroll-ul în primele 2 secunde»); r.34–35 repetă și durata. Dublură în același fișier; propun un singur loc (regula 1).
- În afara lotului, observație: `context/haine_folosite.md` r.47–48 (rândurile 09.11 și 13.11) stau după secțiunea «Ideea principală», în afara tabelului.

### Grupa 2 — neconfirmate
- Dacă `outputs/log.md` are coloana «Rubrica / unghi» (nu citesc `outputs/`).
- Dacă regula «maxim o zi liberă pe săptămână» (preferinte r.607, 03.11, «regulă permanentă») mai e activă: apare doar în jurnal și în corpul istoric al `plan_continut.md`; `content_strategy.md` r.11 (4 postări pe săptămână, «Andreea spune când vrea o zi fără postare») nu o menționează. Vezi Grupa 4, pct. 1.
- Dacă `STARE.md` conține reguli vechi (necitit; grep: r.15–17 sunt la zi).
- Dacă decizia D4 (preferinte 15.11: «Beauty Stories: aceeași aprobare ca la restul») are nevoie de text într-un fișier de reguli: nu e conflict, `REGULI-COMUNE.md` §1 se aplică pe tip, nu pe rubrică (`00-CITESTE-ma.md` r.7); nu e scrisă explicit nicăieri în afara jurnalului.

### Grupa 3 — ipoteze
- Cauza rămășițelor din pct. 2, 3, 4, 8: corecturile aprobate (MM, RR, SS, UU) au schimbat un loc din fiecare fișier și au lăsat copiile aceleiași formulări din celelalte locuri. Pentru ca «totul să se alinieze» (cererea Andreei), orchestratorul poate cere, la fiecare lot, o trecere cu grep pe formulările înlocuite. Modele pentru acest lot: `urmatorul item`, `plan nou`, `categoria din`, `tipul (creștere`, `Ordinea citirii (26.10`, `Stories doar daca`.
- Fotografia reală din `knowledge/poze/swatch-magazin/` (swatch pe dosul mâinii, confirmat vizual că există; produs și nuanță `[DE CONFIRMAT]`) e descrisă în README și în preferinte 15.11 doar ca referință, nu ca imagine de postat. Probabil asta e intenția; nedemonstrat.

### Grupa 4 — decizii care aparțin Andreei
1. **«Maxim o zi liberă pe săptămână» (03.11) mai e valabilă după «4 postări principale pe săptămână» (14.11)?** Cu 4 postări, 3 zile sunt fără postare.
2. **Ordinea la începutul unei sesiuni:** `GRESELI` primul (cum scrie în `GRESELI` r.5 și `CLAUDE.md` r.5/r.7) sau `00-CITESTE-ma.md` primul (cum scrie `CLAUDE.md` rădăcină)? Nu e urgent: ambele se citesc oricum, dar ordinea trebuie să fie una singură.
3. **Fotografia reală de swatch** (și altele viitoare, fără produs în cadru): rămâne doar referință pentru imagini generate (`unelte.md` r.14, `reguli_imagini.md` §1), sau poate fi și postată (strategia 01 §7 vorbește de «fotografii reale cu produsele, swatch-uri»; `reguli_imagini.md` §1 permite poza reală fără produs)?
4. **Condiția «din planul 16–22.11»** la produsele reale pe imagini EDUCAȚIONAL (pct. 1): se scoate, fiindcă regula e în vigoare acum?

## B. Statut față de raportul anterior (`2026-11-14-audit-reguli-lot-aliniere.md`)

| # | Punct anterior | Statut | Unde |
|---|---|---|---|
| 1 | BLOCANT: poza lipsă a produsului | PARȚIAL (decizia KK aplicată în GRESELI r.11, `verificare.md` r.176, `identitate_vizuala.md` r.68, `agent-carusel.md` r.60; rămân r.60 din `identitate_vizuala.md` și r.98 din prompt) | A.1 |
| 2 | Pauza planului în prompturi/fișe | PARȚIAL (clauza e în «Idee de conținut»; rămân rândurile de final) | A.2 |
| 3 | Stories: «nu marchează itemi» | REZOLVAT (regula ștearsă din `agent-stories.md`; `instagram_stories_prompt.md` r.110: «se marchează „facut” ca orice item») | — |
| 4 | Studio: volum și slide-uri | REZOLVAT (`orchestrator.md` r.47 și r.51, `director_marketing.md` r.84, `creative-director.md` r.17, `REGULI-COMUNE.md` r.38, `studio_campanie.md` r.10/r.19/r.73) | — |
| 5 | Rămășițe vechi (profilul_meu, content_strategy, audience, brand, tone, unelte, verificare, auditor-copywriting, profil §9) | REZOLVAT (verificat fișier cu fișier; apar noi rămășițe la `profilul_meu.md` r.14 și r.64: pct. 6) | A.6 |
| 6 | `00-CITESTE-ma.md` în fișe | PARȚIAL (14/14 fișe și RC rezolvate; rămân prompturile, README, `CLAUDE.md` rădăcină) | A.3 |
| 7 | «Tip» cu trei sensuri; reguli duble în `director-marketing.md` | PARȚIAL (numerotarea 1–30 e corectă; rămân «tip» în trei locuri) | A.4 |
| 8 | Rămășițe în `director_marketing.md` (r.21, r.57) | REZOLVAT (r.21 are numele noi; r.57 spune «La raportul pe O postare») | — |
| 9 | Antete `abordare-noua/` și `00-CITESTE-ma.md` | REZOLVAT (r.11 și r.13 din `00`; r.3 din `03` și `04` la zi) | — |
| 10 | `plan_continut.md`, reguli vechi în corp | PARȚIAL (banner pus; r.9 și r.94 încă «se aplică») | A.7 |
| 11 | Rubrică vs categorie; log fără rubrică | PARȚIAL (`orchestrator.md` r.27 cere rubrica; instrucțiunile din prompturi nu; coloana din log NEVERIFICAT) | A.8 |
| G4/1–7 | Decizii ale Andreei din raportul anterior | REZOLVATE de ea (D2–D5, PP7, «programul e un exemplu»); aplicate în text, cu excepția `profilul_meu.md` r.64 (A.6) | — |
| — | `agent-postare.md` r.54 vs `instagram_post_prompt.md` r.60 | REZOLVAT (acum spun la fel: textul de pe poză îl scrie `agent-postare`, `agent-poza` scrie doar promptul imaginii) | — |
| — | Pct. 1–5 din auditul `dupa-aplicare` (orchestrator r.9, r.12, r.8) | REZOLVAT în `orchestrator.md` (r.9 listează pașii de coordonare; r.12 listează excepțiile; r.8 permite materialul derivat) | — |
| NOU | A.5, A.9, haine_folosite | NOU | A |

## C. Fișiere citite

**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–44; `content_agent/orchestrator.md` r.1–65; `content_agent/verificare.md` r.1–223; `content_agent/unelte.md` r.1–29.
- Toate cele 14 fișe din `.claude/agents/` (inclusiv `auditor-reguli.md` r.1–86).
- Toate cele 8 fișiere din `content_agent/prompts/`: `README.md` r.1–64, `director_marketing.md` r.1–154, `instagram_carousel_prompt.md` r.1–164, `instagram_photo_prompt.md` r.1–143, `instagram_post_prompt.md` r.1–115, `instagram_reels_prompt.md` r.1–102, `instagram_stories_prompt.md` r.1–117, `studio_campanie.md` r.1–94.
- Toate fișierele din `content_agent/context/`, cu excepția `preferinte.md`: `instagram_brand_strategy_profile.md` r.1–69, `audience.md`, `brand.md`, `content_strategy.md` r.1–168, `identitate_vizuala.md` r.1–76, `tone_of_voice.md` r.1–100, `reguli_imagini.md` r.1–61, `limba_romana_beauty.md` r.1–85, `hashtaguri.md`, `haine_folosite.md` r.1–48, `plan_continut.md` r.1–197.
- `content_agent/context/abordare-noua/` (cele 6 fișiere: 00–05).
- `content_agent/knowledge/profilul_meu.md` r.1–113; `knowledge/poze/swatch-magazin/README.md`; imaginea `2026-11-15-swatch-magazin-01.jpg` (deschisă).
- Rapoartele anterioare: `2026-11-14-audit-reguli-lot-aliniere.md` r.1–102 (citit în plus); cererea r.1–55.

**Din text primit în context, nu cu `Read`:** `content_agent/CLAUDE.md` (integral) și `/CLAUDE.md` (rădăcină). Numerele de rând de mai sus pentru ele sunt numărate de mine și pot fi cu 1–2 rânduri diferite.

**Parțial:** `content_agent/context/preferinte.md` r.866–907 (+ grep pe tot fișierul după termeni; rândurile 1–865 necitite); `content_agent/audit/2026-11-14-audit-reguli-dupa-aplicare.md` r.1–40.

**Necitite (motiv):**
- `content_agent/STARE.md`: nu e pe lista fișei; apare doar în rezultate de grep (r.15–17).
- `content_agent/outputs/`: interzis; doar `Glob` pentru existența fișierelor citate (toate cele 22 verificate există: `outputs/planuri/INDEX.md`, `outputs/idei_in_asteptare.md`, `outputs/log.md`, `outputs/rapoarte/…`, `outputs/carusele/…`, `outputs/reels/…`, `delegari/jurnal-delegari.md`, `knowledge/curs/*`, `knowledge/examples/…`, `knowledge/profil_frumusete.md`, `knowledge/poze/andreea-referinta-fata.jpg`). **Disclosure:** un `grep` cu glob recursiv a returnat accidental rânduri din `outputs/planuri/` și `outputs/teste/`; nu le-am folosit și nu am citit acele fișiere.
- `.claude/agents-retrase/` (retrase); `knowledge/` în afară de cele două fișiere de mai sus (nu sunt în lot).

## D. Reguli verificate (✓ / ✗)

- Contradicții în lot: ✗ (A.1, A.2, A.3, A.4, A.5, A.6, A.7)
- Reguli învechite: ✗ (A.6 bio și prețuri; A.7 reguli «permanente» din plan; A.1 «din planul 16–22.11»)
- Ordinea de prioritate indicată pentru fiecare punct: ✓ (câștigător în fiecare; Grupa 4 doar întrebări de confirmare)
- Dubluri care pot diverge: ✗ (A.3 bannere copiate; A.8 «categoria»; A.9 `agent-reels.md`, profil r.3)
- Trimiteri rupte: ✓ (nu am găsit; secțiunile din `verificare.md` și `CLAUDE.md` citate de fișe există; fișierele citate există)
- Reguli imposibile: ✓ (nu am găsit; «poza lipsă se cere de la Andreea» e acum o excepție numită în GRESELI 5)
- Sursă și statut: ✓ pentru deciziile 14–15.11 din preferinte; NEVERIFICAT textul aplicat = textul aprobat (fără git)
- Aceeași sarcină, instrucțiuni diferite: ✗ (A.1, A.2, A.4, A.5)
- Pasul 0 (tip → surse): ✓ (nicio contradicție; STUDIO e în `CLAUDE.md` pct. 7 și RC §6; prompturile enumeră doar EXPERIENȚĂ/EDUCAȚIONAL/MIXT, corect pentru fluxul obișnuit)
- BLOCANT marcat: ✓ (niciun conflict nerezolvabil în siguranță)
- Nu am modificat reguli; nu am atins `outputs/` (doar `Glob`; vezi disclosure): ✓
- Citire integrală: ✗ parțial (`preferinte.md` r.1–865, `STARE.md` necitite; text aplicat vs aprobat și log NEVERIFICAT) → «verificare parțial incompletă», fără verdictul CURAT

## E. Pentru orchestrator
CONFLICTE, 0 BLOCANT, verificare parțial incompletă (git, `preferinte.md` r.1–865, `STARE.md`, coloana din log). 9 puncte noi sau rămase de aplicat prin protocol (text exact de aprobat de Andreea înainte de aplicare), 4 întrebări de confirmare pentru ea (Grupa 4). După aplicare rulez din nou, pe lotul atins.
