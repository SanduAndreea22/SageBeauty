# Audit fișier cu fișier, nr. 2: `content_agent/REGULI-COMUNE.md` (15.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-15-1945-auditor-reguli-fisier-02-reguli-comune.md` (cuvintele Andreei, inclusiv «Aleg A» și «verifice fișierele unul câte unul»). Adăugirea tehnică a orchestratorului (separată de cerere): se verifică doar acest fișier, comparat cu tot folderul `content_agent/context/abordare-noua/` (00–06), care câștigă la conflict, și cu locurile unice. N-am modificat nicio regulă, n-am atins `outputs/`, n-am rulat git. Raportul fișierului 1 nu e suprascris.

Numerotare: rândurile sunt cele din `REGULI-COMUNE.md` (r.1–44). Secțiunile: §1 r.5–15, §2 r.17–18, §3 r.20–21, §4 r.23–24, §5 r.26–33, §6 r.35–44.

## VERDICT: CONFLICTE (1 BLOCANT) — fără verdictul CURAT

- **BLOCANT — CONFLICT REGULI: `REGULI-COMUNE.md` r.38 («vizual de campanie sau neașteptat (nu se cere „lumină naturală / nu ca reclamă")», excepție Studio) vs `abordare-noua/04-identitate-vizuala-recunoastere.md` r.7–8 («Vreau ca cineva să recunoască o postare de-a noastră înainte să citească numele contului»)** — pct. 3 de mai jos. Afectează doar partea vizuală a fluxului Studio. Conflictul e înregistrat din 14.11 (`preferinte.md` r.760: «decide ea») și nu a fost rezolvat.
- Față de `abordare-noua/` (00–06): grep pe `Threads|Canva|ElevenLabs|comentariu fixat|Glow Diary|piloni|pilon|80/20` în fișier a dat un singur rezultat: «Threads» r.18, în forma «Fără Threads» (corect, nu e cerere veche). Fișierul nu cere nimic din vechea abordare (piloni, procente, Story obligatoriu, Reels rare). Nepotrivirile găsite sunt rămășițe de formulare (pct. 1, 2, 5, 6, 7) și două decizii deschise (pct. 3, 4).
- **NEVERIFICAT:** vezi secțiunea C (fișiere din lista obligatorie a fișei mele necitite acum) și Grupa 2.

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. §1, r.6: «Andreea doar aprobă ideile și generează pozele» — formulare depășită**
- RC r.6, ultima propoziție: «Andreea doar aprobă ideile și generează pozele.»
- `abordare-noua/01-strategie-de-crestere.md` r.48: «Introducem: fotografii reale cu produsele, swatch-uri, texturi, aplicarea produselor, fotografii personale ...»; `context/reguli_imagini.md` r.11: pozele noi făcute de ea (ex. swatch-uri, 15.11.2026) se pot posta când directorul le pune în plan și ea aprobă; `GRESELI-CARE-NU-SE-REPETA.md` r.11 (aplicat 15.11, AQ5): «Ea aprobă ideile și generează imaginile; pozele reale pe care le face ea (ex. swatch-uri) intră când directorul le pune în plan și ea aprobă (`reguli_imagini.md` §1).»
- Câștigă: `abordare-noua/01` r.48 + `reguli_imagini.md` r.11 (Andreea acum; `preferinte.md` r.949) și GRESELI r.11 (varianta aplicată). `preferinte.md` r.976 spune explicit că această copie «se tratează la fișierul ei din registru».
- Corectură propusă, în `REGULI-COMUNE.md` r.6: «Andreea doar aprobă ideile și generează pozele.» → «Andreea aprobă ideile și generează imaginile; pozele reale pe care le face ea (ex. swatch-uri) intră când directorul le pune în plan și ea aprobă (`reguli_imagini.md` §1).»
- Aceeași formulare veche, în afara fișierului (de tratat la fișierele lor din registru, nu aici): `prompts/instagram_carousel_prompt.md` r.162 («ea doar aprobă ideile si genereaza pozele»).

**2. §6, r.38 și r.43: «produse reale pe imagini ... la orice temă» prezentat ca excepție DOAR Studio; regula veche «produse reale doar la EXPERIENȚĂ/MIXT» tratată ca încă în vigoare**
- RC r.38: «**Excepții valabile doar la TIP: STUDIO** (nu le aplici la alte tipuri și nu le tratezi ca defecte la Studio): ... produse reale pe imagini, cu poza ei ca referință, la orice temă; ...»
- RC r.43 (lista «Fals-defecte la Studio»): «... regula „produse reale doar la EXPERIENȚĂ/MIXT" ...»
- `context/reguli_imagini.md` r.52 (§5b): «REGULĂ NOUĂ (Andreea, 12.11, confirmată 14.11: „O înlocuiește pe cea veche"): la EDUCAȚIONAL imaginile pot și trebuie să arate produse REALE (metoda §2B: poza ei reală ca referință), nu obiecte generice ... *(Regula veche, 13.10: imagini generice la educațional; înlocuită.)*» `content_agent/CLAUDE.md`, tabela «Loc unic», rândul «Imagini cu produse reale»: «Andreea 12.11/14.11: și la EDUCATIONAL». `preferinte.md` r.832: regula veche ștearsă din 10 fișiere.
- Deci «produse reale pe imagini» nu mai e excepție doar Studio, iar regula «doar la EXPERIENȚĂ/MIXT» nu mai există ca regulă generală; nu mai poate fi «fals-defect» al unei reguli inexistente.
- Câștigă: `context/reguli_imagini.md` §5b (locul unic, `CLAUDE.md` «Loc unic»).
- Corectură propusă, în `REGULI-COMUNE.md`: r.38, din lista excepțiilor «doar Studio» se scoate fragmentul «produse reale pe imagini, cu poza ei ca referință, la orice temă;» și se înlocuiește cu «(produsele reale pe imagini: `reguli_imagini.md` §5b, ca la EDUCAȚIONAL);» în afara parantezei de excepții; r.43, se scoate din listă fragmentul «regula „produse reale doar la EXPERIENȚĂ/MIXT",».

**3. BLOCANT — §6, r.38: «vizual de campanie sau neașteptat» vs recognoscibilitatea din abordarea nouă**
- RC r.38: «**Excepții valabile doar la TIP: STUDIO** ...: vizual de campanie sau neașteptat (nu se cere „lumină naturală / nu ca reclamă"); ... »
- `abordare-noua/04-identitate-vizuala-recunoastere.md` r.7–8: «Aici aș avea grijă să nu transformăm fiecare postare într-un design diferit. Vreau ca cineva să recunoască o postare de-a noastră înainte să citească numele contului.» Aplicat în `context/identitate_vizuala.md` pct. 8 (r.36): «Recunoașterea vine din ce rămâne constant ... Compoziția variază; nu transformăm fiecare postare într-un design diferit.» Pct. 8 nu are excepție pentru Studio (în `identitate_vizuala.md` Studio apare doar la pct. 5, r.27, care privește lumina naturală).
- `prompts/studio_campanie.md` r.10: excepție aprobată de la «să nu arate ca reclamă» «DOAR pentru vizualul seriei»; r.11 și `preferinte.md` r.652: «concepte complet neașteptate, nu doar estetica brandurilor premium». `preferinte.md` r.760 (14.11): «Tensiune de rezolvat la calendar (nu acum): excepția „Studio" din profil §7 (12.11: vizual de campanie propriu) vs recognoscibilitatea unui singur stil; decide ea.» Nu am găsit în `preferinte.md` (r.945–977, citite) o decizie ulterioară.
- Ordinea de prioritate (`CLAUDE.md`, «Prioritate la conflict») ar da câștig lui `abordare-noua/04` (14.11 mai nou decât 12.11), dar Andreea a rezervat decizia ei. Nu aleg eu. **BLOCANT — CONFLICT REGULI: `REGULI-COMUNE.md` r.38 (Studio: vizual de campanie/neașteptat, fără recunoaștere obligatorie) vs `identitate_vizuala.md` pct. 8 + `abordare-noua/04` (recunoaștere constantă pe toate postările).** Orchestratorul oprește doar partea vizuală a fluxului Studio la următoarea campanie și îi arată conflictul.
- Corectură propusă (două variante, alege Andreea; aplicare doar după aprobare):
  - **Varianta 1 (Studio exceptat de la pct. 8):** `identitate_vizuala.md` pct. 8, la final: «Excepție: seria „Studio" (vizual de campanie, `prompts/studio_campanie.md`).»; RC r.38 rămâne.
  - **Varianta 2 (Studio păstrează constantele):** RC r.38, «vizual de campanie sau neașteptat (nu se cere „lumină naturală / nu ca reclamă")» → «vizual de campanie sau neașteptat în compoziție și atmosferă (nu se cere „lumină naturală / nu ca reclamă"), dar cu elementele constante din `identitate_vizuala.md` pct. 8 (trăsăturile ei, titluri ușor de citit, coerența paletei)»; același text în `studio_campanie.md` r.10 și `creative-director.md`/`visual-designer.md` (la fișierele lor).

**4. §1, r.11: «Dovada ține de EDUCAȚIONAL» vs sursele regulii Dovadă din `content_strategy.md`**
- RC r.11: «**EDUCAȚIONAL și regula Dovadă:** ... Dovada ține de EDUCAȚIONAL, deci excepția nu se aplică acolo.»
- `context/content_strategy.md` r.144: sursele Dovadei sunt «propriul rezultat (cifrele din `analiza_ten.md`, cât a ținut un produs ...)», «procesul repetat», «povestea proprie ca dovadă»; r.103: «Review-uri cu context (regula Dovadă)»; r.98: regulile Dovadă/Valori/Culise «se aplică oricărei rubrici». r.145 repetă aceeași propoziție: «Dovada ține de EDUCAȚIONAL: excepția experiențelor propuse nu se aplică».
- Cele două texte sunt identice între ele, deci nu diverg; dar sunt interne contradictorii: Dovada folosește rezultatele ei (EXPERIENȚĂ) și se aplică la review-uri (rubrica 02 The Honest Verdict, EXPERIENȚĂ), iar RC o etichetează «EDUCAȚIONAL». Cititorul poate deduce fie că la un review cu Dovadă experiența propusă nu e permisă deloc (restrâns față de §1 r.8, «EXPERIENȚĂ, MIXT și postări personale»), fie că eticheta e o greșeală. Intenția nu e confirmată.
- Câștigă: nu pot decide din surse (`preferinte.md` r.495, intrare înlocuită 22.10, spune «nu pilonul Dovadă»; nu am găsit decizie mai nouă în porțiunile citite). Decizie a Andreei (Grupa 4, pct. 2).
- Corectură propusă (text exact, după aprobare), RC r.11 și `content_strategy.md` r.145 identic: «Dovada (rezultat, înainte/după, perioadă) nu se inventează și nu poate fi acoperită de o experiență propusă: doar ce a spus ea sau fapte cu sursă de la `research`.» (în loc de «Dovada ține de EDUCAȚIONAL, deci excepția nu se aplică acolo» / «Dovada ține de EDUCAȚIONAL: excepția experiențelor propuse nu se aplică»).

**5. Titlurile din `CLAUDE.md` citate cu diacritice; în `CLAUDE.md` sunt fără diacritice**
- RC r.12: «`CLAUDE.md` („Echipa ca agenți separați")»; RC r.27: «`CLAUDE.md`, „Reguli de conținut", pct. 2 și 6». În `content_agent/CLAUDE.md`: «## Echipa ca agenti separati (`.claude/agents/`)» și «## Reguli de continut (obligatoriu, pentru toti agentii)». `REGULI-COMUNE.md` r.24 cere să găsești secțiunile după titlu, cu `Grep`; grep-ul cu diacritici nu le găsește.
- Același punct ca pct. 9 din `fisier-01-GRESELI-CARE-NU-SE-REPETA.md` (aplicat 15.11: «titlurile citate din `CLAUDE.md` fără diacritice»).
- Câștigă: titlul real din `CLAUDE.md`.
- Corectură propusă, RC r.12: «`CLAUDE.md` („Echipa ca agenți separați")» → «`CLAUDE.md` („Echipa ca agenti separati")»; RC r.27: «„Reguli de conținut"» → «„Reguli de continut"». (Alternativ, decide ea dacă titlurile din `CLAUDE.md` se scriu cu diacritice; decizia se ia la fișierul 3 din registru.)

**6. §3, r.20: adnotare despre regula veche în titlul secțiunii**
- RC r.20: «## 3. Public (Andreea, 14.11.2026; înlocuiește „fără limită de țară și de vârstă" din 22.10)». `preferinte.md` r.826 (14.11): «texte vechi care contrazic abordarea nouă se șterg sau se înlocuiesc, nu se explică». Pentru GRESELI, ea a aprobat ștergerea adnotărilor istorice («D1. Da le ștergi», `preferinte.md` r.975).
- Nu e contradicție de conținut (textul de public e corect: femei 24–35 ani, România, `01` r.25 ✓). Aceeași adnotare apare în `instagram_brand_strategy_profile.md` r.15 și `audience.md` r.23 (fișierele lor din registru).
- Câștigă: `preferinte.md` r.826. Decizia ștergerii o ia ea (Grupa 4, pct. 1).
- Corectură propusă, RC r.20: «## 3. Public (Andreea, 14.11.2026; înlocuiește „fără limită de țară și de vârstă" din 22.10)» → «## 3. Public (Andreea, 14.11.2026)».

**7. §2, r.18: «TikTok + Instagram feed» nu numește Reels, care sunt format activ**
- RC r.18: «TikTok + Instagram feed. Fără Threads. Stories doar ca format propus de director în plan sau la cererea ei (Andreea, 14.11.2026).»
- `abordare-noua/01` r.42: mix de format cu «35% Reels»; `preferinte.md` r.797 (14.11): «Reels și Stories se propun în plan ca format; fără „Reels rare"»; r.889: «Reels se postează și pe TikTok»; `CLAUDE.md` tabela de formate: agentul de reels e activ.
- Nu e conflict (Reels apar în feed/profilul Instagram), dar locul unic al platformelor tace despre ele, iar ambele ancore de la Stories (r.849 din `preferinte.md`) sunt aliniate cu textul. Partea cu Stories e ✓ aliniată: `preferinte.md` r.849 («Stories doar în plan») și r.901 (programul din `01` §8 e doar exemplu).
- Câștigă: `abordare-noua/01` r.42 + `preferinte.md` r.797.
- Corectură propusă (clarificare, opțională), RC r.18: «TikTok + Instagram feed.» → «TikTok + Instagram (feed și Reels).»

### Rânduri comparate fără nepotrivire (verificate)
- §1 r.6, r.10 (limitele dezvoltării) vs GRESELI r.22 (regula 16, aplicată): cele trei limite și lista «NICIODATĂ» coincid; «păreri sau cuvinte INVENTATE puse în gura altor persoane» (RC r.10) = «păreri sau cuvinte inventate ale altora» (GRESELI) ✓.
- §1 r.8, r.12 («EXPERIENȚĂ, MIXT și postări personale») vs GRESELI r.12 (regula 6, aplicată: «și postări personale (Studio: `REGULI-COMUNE.md` §6)») ✓.
- §1 vs `abordare-noua/01` r.10 («opinii sincere, teste, comparații și recomandări bazate pe experiență») și r.64 («nu inventa date»): aliniate pentru EXPERIENȚĂ/MIXT/EDUCAȚIONAL (Studio: pct. 9, Grupa 3).
- §3 r.21 vs `01` r.25 (public prioritar, strategia atrage treptat publicul potrivit) ✓; trimiterea «rd. 25» corectă ✓.
- §4 (citire + dovadă) vs `CLAUDE.md` r.5 (ordinea unică de citire) și `CLAUDE.md` «Loc unic» (rândul «Citire integrala + dovada»): aliniate; «orchestratorul și `auditor-reguli` citesc `CLAUDE.md` integral» = `CLAUDE.md` r.5 ✓.
- §4: «regula 17» = GRESELI regula 17 (tipul de conținut decide sursele) ✓; «GRESELI 24» (r.15) = «ce nu poți verifica, declari NEVERIFICAT» ✓.
- §5 (terminologia) vs `CLAUDE.md` «Loc unic» (rândul «Terminologia produselor») ✓; trimiterea «pct. 2 și 6» există în `CLAUDE.md` («Selecția informațiilor»).
- §6 r.40 «`director-marketing` = ziua din plan și măsurarea probei» vs planul pe PAUZĂ (`CLAUDE.md` «Calendar/plan»; `preferinte.md` r.745): fără conflict, pentru că Studio 1 e cerut explicit de ea (r.745) și `preferinte.md` r.837 spune că un item Studio propus și aprobat în plan e aprobat; ziua din plan se aplică după ce reia planul.
- §6 r.37 «Intermediar nu o întrebi nimic» vs GRESELI r.11 (regula 5, excepția Studio) ✓.
- §6 r.38 «numărul de slide-uri după idee, fără minim/maxim» vs `studio_campanie.md` r.10, `CLAUDE.md` rândul «Numărul de slide-uri» (14.11) ✓. `abordare-noua/06` r.8 spune «3–5 slide-uri» (brief din 12.11); decizia din 14.11 (`preferinte.md` r.877) e mai nouă și câștigă; nu e conflict.
- §6 r.43 trimiterile la `verificare.md`: «§2 „hook = situație reală"» (r.43 ✓), «„Ce produce din brief"» (r.47 ✓), «§6 „ideea vine din plan_continut.md"» (r.215 ✓), «slide 2 = răspuns util» (r.72 ✓): există. Rămâne pct. 2 pentru regula «produse reale».
- §6 vs `identitate_vizuala.md` pct. 5 (r.27): «(Excepție 12.11: seria „Studio" ...)» ✓ aliniat pentru lumină/aspect de reclamă.
- Trimiterile externe la secțiunile RC: grep pe `REGULI-COMUNE.md ... secțiunea N|§N` în afara `outputs/`, `audit/`, `preferinte.md`: toate trimiterile folosesc §1, §2, §3, §4, §5, §6 (deci există); verificat doar existența secțiunii, nu și potrivirea conținutului în fiecare loc.

### Grupa 2 — neconfirmate
- Dacă toate trimiterile din fișele agenților la «`REGULI-COMUNE.md` §N» descriu corect conținutul secțiunii (am verificat doar că secțiunea există; fișele sunt fișiere separate în registru).
- Dacă fișele/prompturile mai conțin alte copii ale regulilor din RC (§5 terminologia, §6 Studio) care diverg: `preferinte.md` r.859 spune că terminologia a fost înlocuită cu trimitere în 5 fișe; n-am verificat în fișe.
- Dacă `.claude/agents/creative-director.md` și `visual-designer.md` repetă excepția «vizual de campanie» (pct. 3): n-am citit fișele.
- Dacă Studio are rubrică: `prompts/studio_campanie.md` nu conține cuvântul «rubric» (grep, 0 rezultate), iar `CLAUDE.md` cere RUBRICA în Fișa de surse (Pasul 0); RC §6 nu spune dacă Studio are rubrică. Ce se întâmplă în practică nu am verificat (nu citesc `outputs/`).

### Grupa 3 — ipoteze
- **Experiențele imaginare în persoana I la Studio (RC r.38, r.42) și poziționarea «Beauty fără filtru ... opinii sincere» (`01` r.8–10):** posibilă tensiune de principiu între o poveste imaginată în vocea ei și un cont construit pe experiență reală. Nu e text-contra-text: `01` nu interzice povești imaginare, iar decizia ei din 12.11 («Asta e oficial») e explicită și nu am găsit-o retrasă. O notez ca întrebare de strategie, nu ca BLOCANT.
- Pct. 1, 2 și 5 vin probabil din aceeași cauză ca în rapoartele anterioare: decizia a fost aplicată în fișierele numite în cerere, nu în toate locurile cu aceeași idee (`preferinte.md` r.976 o spune explicit pentru pct. 1).
- Regula 5 din RC §4 («Nu citești pe sărite») e scrisă pentru toți agenții; fișa mea cere citirea integrală și a unor fișiere pe care această cerere nu mă pune să le verific (vezi C). Ipoteza mea: cererea pe un singur fișier restrânge intenționat domeniul.

### Grupa 4 — decizii care aparțin Andreei
1. Pct. 6: ștergerea adnotării «înlocuiește „fără limită ..."» din titlul §3 (aceeași decizie ca D1 la GRESELI; se aplică și în `audience.md`, profil).
2. Pct. 4: ce înseamnă regula Dovadă pentru review-uri (EXPERIENȚĂ) și dacă se lărgește excepția experiențelor propuse; textul propus e doar o clarificare, nu o decizie de principiu luată de mine.
3. **Pct. 3 (BLOCANT):** Studio exceptat de la recognoscibilitate (Varianta 1) sau Studio păstrează constantele (Varianta 2).
4. Dacă Studio are rubrică (Grupa 2): propunere de text, la aprobare: la RC §6 se adaugă «RUBRICA în Fișa de surse la TIP: STUDIO: propusă de `creative-director` din cele 5 rubrici (`abordare-noua/02`)» sau «Studio nu are rubrică»; nu aleg eu.
5. Textele exacte de la pct. 1, 2, 5, 6, 7 cer aprobarea ei înainte de aplicare (protocolul, pașii 2–4).
6. Grupa 3, prima ipoteză (povești imaginare vs «sincer»): dacă vrea să mențină regula Studio așa cum e.

## B. Ordinea de prioritate pe punct (`CLAUDE.md`, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `abordare-noua/01` r.48 + `reguli_imagini.md` r.11 + GRESELI r.11 | Andreea acum; loc unic |
| 2 | `reguli_imagini.md` §5b | loc unic (`CLAUDE.md` «Loc unic»); Andreea 12.11/14.11 |
| 3 | `abordare-noua/04` (mai nou) ar câștiga, dar Andreea a rezervat decizia | BLOCANT, nu aleg singur |
| 4 | nedeterminat din surse | decizia ei |
| 5 | titlul real din `CLAUDE.md` | sursa titlului |
| 6 | `preferinte.md` r.826 | Andreea 14.11 |
| 7 | `abordare-noua/01` r.42 + `preferinte.md` r.797 | Andreea acum |

## C. Fișiere citite
**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/REGULI-COMUNE.md` r.1–44; `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30 (versiunea aplicată 15.11).
- `content_agent/context/abordare-noua/` 00 (r.1–13), 01 (r.1–64), 02 (r.1–49), 03 (r.1–19), 04 (r.1–13), 05 (r.1–11), 06 (r.1–18).
- `content_agent/audit/fisier-01-GRESELI-CARE-NU-SE-REPETA.md` r.1–153; `content_agent/audit/00-registru-fisier-cu-fisier.md` r.1–56; cererea de azi r.1–26.
- `content_agent/CLAUDE.md`: textul integral l-am primit în context (nu cu `Read`); titlurile și trimiterile citate le-am confirmat din acel text.
- Fișa mea (`auditor-reguli`): primită integral în mesajul de pornire (nu cu `Read`).

**Parțial (intervale exacte):**
- `content_agent/context/content_strategy.md` r.96–151 (`Read`).
- `content_agent/context/reguli_imagini.md` r.8–15 și r.48–60 (`Read`).
- `content_agent/context/preferinte.md` r.945–977 (`Read`); plus grep-uri pe «Stories», «Studio», «REGULI-COMUNE» (rezultatele văzute: intrări până la r.976; liniile lungi omise de grep nu le-am citit; r.1–944 necitite, cu excepția liniilor numite în raport: r.745, 760, 775, 797, 826, 832, 837, 849, 859, 877, 889, 901 văzute prin grep/preview). Fișier «la nevoie».
- `content_agent/prompts/studio_campanie.md` r.1–30 (`Read`); grep pe «rubric» (0 rezultate).
- `content_agent/context/identitate_vizuala.md`: doar grep pe «Studio» și «recunoa» (r.27, r.36, r.43, r.76 văzute).
- `content_agent/verificare.md`: doar grep pe titluri (`^##`) și pe «Ce produce», «slide 2», «hook ... situație», «Studio» (r.14, 43, 47, 72, 215).
- `content_agent/prompts/instagram_carousel_prompt.md`, `director_marketing.md`: doar grep («doar aprobă ideile», «Dovad»).
- `.claude/agents/*` și restul fișierelor: doar grep pe trimiterile «REGULI-COMUNE» (secțiunile citate).

**Necitite (motiv):** `content_agent/orchestrator.md`, `unelte.md`, `context/instagram_brand_strategy_profile.md`, `context/tone_of_voice.md`, `context/limba_romana_beauty.md`, `context/identitate_vizuala.md` (în afară de grep), `verificare.md` (în afară de grep), tot `prompts/` (în afară de `studio_campanie.md` r.1–30), tot `.claude/agents/` și `.claude/agents-retrase/`: cererea e pe un singur fișier (REGULI-COMUNE), comparat cu `abordare-noua/` și cu locurile unice atinse de conținutul lui; copiile regulilor din ele sunt domeniul fișierelor următoare din registru. `outputs/`: neatins (interzis). `knowledge/`: nu se aplică la acest fișier. Din lista obligatorie a fișei mele n-am citit tot, deci **verificare incompletă**: nu dau verdictul CURAT; declar completă doar comparația `REGULI-COMUNE.md` cu `abordare-noua/` (00–06), cu GRESELI și cu locurile unice citite (părțile numite mai sus).

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ (pct. 3 BLOCANT: r.38 vs `abordare-noua/04`; pct. 2: r.38/r.43 vs `reguli_imagini.md` r.52; pct. 4: r.11 internă)
- Reguli învechite: ✗ (pct. 1 «doar aprobă ideile și generează pozele»; pct. 2 «produse reale doar la EXPERIENȚĂ/MIXT»; pct. 6 adnotare «înlocuiește ...»)
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ (pct. 1: aceeași formulare în RC r.6 și `instagram_carousel_prompt.md` r.162; pct. 4: «Dovada ține de EDUCAȚIONAL» în RC r.11 și `content_strategy.md` r.145)
- Trimiteri rupte: ✓ pentru fișierele și secțiunile citate (`studio_campanie.md`, `limba_romana_beauty.md` există per `CLAUDE.md` structură/`preferinte.md`, `01` r.25 ✓, `verificare.md` §2 și §6 ✓); ✗ trimiteri imprecise: pct. 5 (diacritice în titlurile din `CLAUDE.md`, r.12 și r.27); NEVERIFICAT: potrivirea conținutului în trimiterile din fișe la «RC §N»
- Reguli imposibile: ✓ (nicio regulă din RC nu cere ceva ce echipa nu poate face; §1 r.15 cere «nu marchează NEVERIFICAT» pentru fapte generale, posibil)
- Sursă și statut: ✓ regulile au sursă și dată (Andreea + dată, în text); ✗ pct. 4 (intenția Dovadă nu e confirmată în surse)
- Aceeași sarcină, instrucțiuni diferite: ✗ (pct. 2: ce excepții sunt doar Studio, RC vs `reguli_imagini.md`)
- Pasul 0 (tip → surse): ✓ RC nu conține regulile Pasului 0 (sunt în `CLAUDE.md`); RC §6 (STUDIO) și §1 nu se bat cu ele; ✗ de lămurit: rubrica la TIP: STUDIO (Grupa 2)
- Aliniere la `abordare-noua/` (00–06): ✓ nicio cerință a vechii abordări; ✗ doar pct. 3 (BLOCANT), pct. 1 și pct. 7 (formulări)
- BLOCANT marcat: ✓ (pct. 3 marcat; celelalte au câștigător clar sau sunt decizii ale ei)
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓

## E. Pentru orchestrator
CONFLICTE, 1 BLOCANT (pct. 3, Studio: vizual de campanie vs recognoscibilitate; afectează doar partea vizuală a fluxului Studio). Verificare completă doar pentru comparația fișierului cu `abordare-noua/` și cu locurile unice citite; NEVERIFICAT: fișierele din lista obligatorie necitite acum (secțiunea C), potrivirea conținutului în trimiterile din fișe.

- Texte exacte de aprobat de Andreea înainte de aplicare: pct. 1, 2, 5, 6, 7; decizii ale ei: pct. 3 (Varianta 1 sau 2), pct. 4, Grupa 4 pct. 4 și 6.
- Recomandare de proces: după aplicare, grep pe formulările vechi în tot repo-ul («doar aprobă ideile și generează pozele», «produse reale doar la EXPERIENȚĂ/MIXT», «Dovada ține de EDUCAȚIONAL», «înlocuiește „fără limită de țară»») înainte de «aplicat»; apoi rulez din nou pe lotul atins.
