# Audit FINAL al regulilor, după aplicarea de azi — 2026-10-13 (`auditor-reguli`, protocol pasul 9)

**REZULTAT: CONFLICTE.** Aplicarea de azi (A1–A15, E7–E12, F2–F4, B1–B10, C1/C2/C7, planuri pe fișiere, fișa orchestratorului, MIXT) a rezolvat corect cele mai multe puncte din raportul `2026-10-13-audit-reguli-complet.md`. Rămân însă **8 conflicte reale** (dintre care 3 NOI, create chiar de modificările de azi), plus rămășițe, dubluri care diverg și trimiteri fragile. Nu am modificat nicio regulă. Citările sunt `fișier:rând` pe starea de acum.

Nu cer oprirea niciunui flux (nu am găsit conflict fără rezolvare sigură după ordinea de prioritate), dar Andreea a cerut ca ORICE conflict real să-i fie anunțat, deci toate cele de la secțiunea 1 se anunță. Unde scriu „câștigă X” e doar propunere după ordinea din `CLAUDE.md:55`.

---

## 0. Ce am citit (și ce nu)

**Citite integral, la capăt** (fișierele lungi în bucăți cu offset/limit):
- `/home/user/SageBeauty/CLAUDE.md` (rădăcină, 25 r., deschis cu Read)
- `content_agent/CLAUDE.md` (202 r.), `GRESELI-CARE-NU-SE-REPETA.md` (23 r.), `verificare.md` (151 r.), `unelte.md` (25 r.), `orchestrator.md` (18 r.)
- `content_agent/context/` (11 din 11): `preferinte.md` (338 r., COMPLET, în 4 bucăți: 1-146, 147-246, 247-338), `instagram_brand_strategy_profile.md`, `content_strategy.md` (181 r.), `tone_of_voice.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `brand.md`, `audience.md`, `limba_romana_beauty.md`, `plan_continut.md` (87 r.), `haine_folosite.md`
- `content_agent/prompts/` (7 din 7): `README.md`, `director_marketing.md`, `instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`
- `.claude/agents/` (14 din 14): `auditor-reguli`, `director-marketing`, `paznic-reguli`, `evaluator-romana`, `agent-poza`, `agent-postare`, `agent-carusel`, `agent-reels`, `agent-stories`, `verificator`, `verificator-fapte`, `verificator-imagini`, `corector-logica`, `research`
- `content_agent/outputs/planuri/INDEX.md`, `content_agent/outputs/idei_in_asteptare.md`
- Raportul meu anterior `outputs/rapoarte/2026-10-13-audit-reguli-complet.md` (360 r., integral)

**Necitite, cu motiv (deci verificarea e completă pe fișierele de reguli, dar nu și pe aceste surse):**
- `knowledge/*` (inclusiv `profil_frumusete.md`, modificat azi la A6; `produse_incercate.md`; `curs/*`): nu sunt fișiere de reguli. Modificarea din `profil_frumusete.md` (A6, `preferinte.md:309`) rămâne **neverificată de mine**; verificat doar că fișierul există.
- `outputs/*` (carusele, postări, briefuri, log, rapoarte vechi): fișa mea interzice. Excepții folosite: rapoartele de audit; existența unor fișiere (glob) și titlurile din `outputs/planuri/` (un grep pe antete, ca să verific că planul arhivat nu mai are „APROBAT” în titlu). `outputs/log.md` nu l-am citit: nu știu dacă a fost completat cu cele 7 postări (G2 depinde de el). Un grep general a afișat incidental rânduri din `outputs/carusele/*`; nu le-am folosit.
- Fișierele din `outputs/planuri/` (cele 4 arhive): nu le-am citit; verificat doar INDEX + titlul celui de-al doilea plan.

---

## 1. CONFLICTE DE REGULI (se anunță Andreei)

### N1. NOU/REMANENT — Lumina „caldă” rămâne obligatorie în 3 locuri, după decizia ei că nu mai e obligatorie (A6)
- Decizia ei (13.10): `preferinte.md:311` + `identitate_vizuala.md:27`: „temperatura luminii (caldă, neutră sau rece) se alege după idee, nu e obligatorie”; `instagram_photo_prompt.md:88` la fel.
- Rămase cu lumină caldă fixă: `reguli_imagini.md:22` (promptul standard §2B: „…pe [SUPRAFAȚA FIXĂ A SETULUI], cu lumină caldă de fereastră”); `instagram_carousel_prompt.md:87` („Repeta în fiecare prompt elementele fixe: … lumina naturala calda, tonul paletei”); `instagram_stories_prompt.md:69-70` („lumina naturala calda”); `identitate_vizuala.md:44` („Ton general al imaginii: cald”, în secțiunea Paletă, marcată „direcție”).
- Notă: intrarea din jurnal `preferinte.md:311` spune „grep nu a găsit [culori calde] în `reguli_imagini.md`” — a găsit greșit: textul are „lumină caldă” (cu diacritice).
- **Câștigă:** Andreea acum (13.10) peste `reguli_imagini.md` și prompturi (vezi și `CLAUDE.md:55`, A13). `reguli_imagini.md:22` e promptul efectiv lipit în ChatGPT, deci este cel mai important.
- **Corectură propusă:** `reguli_imagini.md:22` „cu lumină naturală de fereastră” (temperatura după idee); `instagram_carousel_prompt.md:87` „lumină naturală (temperatura după idee)”; `instagram_stories_prompt.md:69-70` la fel; `identitate_vizuala.md:44` „ton general: după idee; direcție caldă (profil §7), nu obligatorie”.

### N2. NOU — Întrebarea finală la carusel: „și în caption” vs „caption = o singură frază, întrebarea e deja pe imagini”
- „Și în caption”: `tone_of_voice.md:39` (E7, loc unic): „carusel — intrebarea finala pe ULTIMUL slide si in caption”; `director_marketing.md:117` („apare doar pe ultimul slide si in caption”); `preferinte.md:307` (A4) la fel.
- „Nu e în caption”: `tone_of_voice.md:35` (același fișier, secțiunea de dinainte): „o singura fraza (hook-ul si intrebarea sunt deja pe imagini)”; `instagram_carousel_prompt.md:127` („O SINGURA FRAZA … hook si intrebare sunt deja in postare”); `verificare.md:43` și `instagram_post_prompt.md:61` („la caption de o frază nu sunt obligatorii” / „intrebarea e pe imagini”).
- Cele două sensuri stau în același „loc unic”. Nu se poate respecta ambele dacă „o singură frază” e altceva decât întrebarea.
- **Câștigă (propunere):** decizia ei din 13.10 (E7/A4: întrebarea e și în caption) ca idee; dar caption-ul „o singură frază” (01.10) trebuie să rămână. Soluția firească: „caption-ul de o frază POATE fi chiar întrebarea finală”. Decide Andreea.
- **Corectură:** `tone_of_voice.md:35` (o propoziție: „fraza poate fi întrebarea finală”), `instagram_carousel_prompt.md:127`, `verificare.md:43`.

### N3. NOU (efect al A9/A10) — Directorul „alege hook-ul și dă avizul” ÎNAINTEA verificatorilor, dar fișa lui definește avizul DUPĂ rapoartele verificatorilor
- Flux: `CLAUDE.md:136` și `GRESELI:17` (regula 11): orchestratorul scrie → **director: hook + aviz** → citire → evaluator → corector → paznic.
- Director: `director_marketing.md:23`: „Aviz final: citesti rapoartele verificatorilor (`.review.md`, `.logica.md`, `.fapte.md`, `.imagini.md`) si dai avizul doar daca niciunul nu are o problema deschisa”; `director_marketing.md:129-130` (verificarea la avizul final).
- În plus: nici `prompts/director_marketing.md` și nici `.claude/agents/director-marketing.md` nu au un pas „alege hook-ul dintre cele 5 variante” (există doar „Tip de hook recomandat” în brief, r.112). Sarcina din fluxul simplu nu are instrucțiuni executabile.
- **Câștigă (propunere):** `CLAUDE.md:136` (Andreea 13.10, A9). Dar atunci avizul de la acel pas nu poate depinde de rapoarte care nu există încă. Posibil: „aviz de hook + idee” (înainte) și „aviz final” (după paznic). Decide Andreea ce înseamnă avizul în flux.
- **Corectură:** `director_marketing.md` (o sarcină nouă scurtă: „Alegerea hook-ului în fluxul simplu” + ce înseamnă avizul în acel moment), `director-marketing.md`.

### N4. REMANENT — „experiențele/părerile pot fi inventate” încă scris în 2 fișe
- `verificator-fapte.md:19`: „la EXPERIENTA/MIXT experientele/parerile pot fi inventate (Andreea, 11.10…)”; `paznic-reguli.md:24`: „la EXPERIENTA/MIXT experientele/parerile pot fi inventate”.
- Contra: `CLAUDE.md:61` („o experienta noua pe care nu a spus-o nu intra NICIODATA, nici marcata”), `GRESELI:12,22` (regula 6 și 16), `profil:53`.
- Efect real: verificatorul de fapte și paznicul ar trece o experiență nouă neexprimată de ea. `preferinte.md:277` și `:333` spun că „puteți inventa” a fost înlocuit „peste tot”; nu e adevărat pentru aceste două rânduri.
- **Câștigă:** `CLAUDE.md:61`/GRESELI 16 (Andreea 12-13.10). **Corectură:** înlocuit în ambele cu „experiențele/părerile sunt dezvoltate din notele ei (GRESELI 16); o experiență nouă neexprimată = ✗”.

### N5. REMANENT — Postarea personală: două fluxuri și două frecvențe
- Flux: `brand.md:26-27` și `content_strategy.md:17-20` (director → agent-postare → verificator → corector-logica → aviz; „directorul vine cu 2-3 idei și o întreabă ce vrea”); `director_marketing.md:85-88` („abia apoi brief → agent-postare → fluxul complet”) vs fluxul simplu `CLAUDE.md:136` (orchestratorul scrie; evaluator + corector + paznic; fără `verificator`).
- Frecvență: `brand.md:26` „(1 pe saptamana, vezi `content_strategy.md`)” vs `content_strategy.md:16` „una-două” (A1) vs `content_strategy.md:22` „daca merge bine, se poate creste la 2/saptamana” (presupune că baza e 1).
- **Câștigă:** `content_strategy.md:16` (loc unic, Andreea 13.10) pentru frecvență; pentru flux, `CLAUDE.md:136` (cel mai nou) dar nu e scris că privește și postările personale. **Corectură:** `brand.md:26-27` (frecvență → trimitere la «Ritm»; flux → trimitere la `CLAUDE.md`), `content_strategy.md:22` (scos „se poate crește la 2/săptămână” sau reformulat „peste două”), `director_marketing.md:88` („fluxul complet” → „fluxul din `CLAUDE.md`”).

### N6. REMANENT — „Analiză” (pilonul Educație) folosește „produs/look testat de ea” vs EDUCAȚIONAL fără notele ei
- `content_strategy.md:87-90`: „Analiză (de ce un exemplu a mers — produs/look testat de ea, cu sursă)”.
- `CLAUDE.md:48-49`, `GRESELI:23`, `verificare.md:19`: EDUCAȚIONAL nu preia notele/părerile ei decât dacă brief-ul le cere explicit.
- Se poate rezolva prin câmpul „Experiența ei în conținut: DA” din brief (`director_marketing.md:115`), dar `content_strategy.md` nu spune asta. (Era punctul 2.4 din auditul anterior, rămas nerezolvat.)
- **Corectură:** `content_strategy.md:88-90`: „Analiză = MIXT (brief cu «Experiența ei în conținut: DA»), nu EDUCAȚIONAL pur”.

### N7. NOU (statut, profilul câștigă) — Tipul EDUCAȚIONAL fără experiența ei nu e un tip din profil
- Profilul (rang 2, aprobat 06.10): `instagram_brand_strategy_profile.md:16` („recomandări bazate pe experiența mea reală cu produsele … conținut … personal, nu reclamă”), `:42-48` (tipurile de conținut: carusele, poze, review-uri/note, comparații, calendare/box-uri, postări personale; „educațional” nu apare), `:57` („să pară personal, sincer și natural”).
- Pasul 0 (`CLAUDE.md:46-52`, Andreea 13.10): conținut educațional pur, fără notele/părerile ei, cu imagini generice, fără produsele ei (`plan_continut.md:44`: blush și primer).
- Nu e contradicție dură (13.10 e a ei și e mai nouă; `preferinte.md:192` din 06.10 spune „Educația rămâne prioritate”), dar profilul **câștigă** la conflict (`CLAUDE.md:53`) și nu are tipul. Statutul e neclar.
- **Corectură (prin protocol, cu aprobarea ei):** o linie în profil §8 „materiale educaționale (fără notele ei, pe cercetare), alternate cu conținut personal” — sau Andreea confirmă că profilul nu trebuie schimbat.

### N8. REMANENT/AMBIGUU — A13: ce înseamnă „decizie recentă” din `preferinte.md`
- `CLAUDE.md:55`: lanțul „Andreea acum › profil › reguli_imagini › CLAUDE.md › preferinte.md (cea mai nouă)” + „Decizia recentă din `preferinte.md` (A13) se aplică PESTE orice text mai vechi din acest fișier, din prompturi sau din fișe”.
- Nu scrie: (a) cât de „recentă”; (b) dacă bate și profilul și `reguli_imagini.md` (A6/A7 au schimbat `reguli_imagini.md`, deci în practică da); (c) o intrare veche din `preferinte.md` (ex. 29.09) rămâne sub `CLAUDE.md`. `preferinte.md:13` (banner) repetă lanțul vechi fără A13.
- **Corectură propusă:** „o intrare datată din `preferinte.md` câștigă peste orice text (inclusiv profil și `reguli_imagini.md`) mai VECHI decât ea; peste un text mai nou pierde” — `CLAUDE.md:55` și bannerul `preferinte.md:13` doar trimitere.

---

## 2. Stare pe raportul anterior (REZOLVAT / PARȚIAL / NEREZOLVAT)

| # | Subiect | Stare | Detaliu |
|---|---|---|---|
| A1 | ritm 7/săpt | **REZOLVAT** | loc unic `content_strategy.md:11`; `director_marketing.md:74`, `brand.md:31`, `content_strategy.md:134,172` trimit acolo. Rămășiță în draftul de plan: `plan_continut.md:42` „mix ~80/20: 1 personală din 4–5” (vezi 3.1) |
| A2 | sâmbăta | **PARȚIAL** | regula în `content_strategy.md:11` ✓; rămas `plan_continut.md:46` „Sa 17.10 … LIBER (regula ei, 30.09)” și `:20` „de lămurit, vezi BLOCANT mai jos” |
| A3 | „dau note” | **REZOLVAT** | `director_marketing.md:76`; `content_strategy.md` curățat. Rămășiță: `plan_continut.md:32,62` (propune ca „revizie” ceva deja aplicat) |
| A4 | întrebare pe copertă | **PARȚIAL** | `director_marketing.md:117` ✓, `verificare.md:68` ✓; **dar apare N2** (în caption sau nu) |
| A5 | 4–8 slide-uri | **REZOLVAT** | `CLAUDE.md:33`, `instagram_carousel_prompt.md:49,56-58`, `verificare.md:72` aliniate |
| A6 | tonuri calde / lumină | **PARȚIAL** | tonurile de machiaj ✓ (`instagram_photo_prompt.md:80`); lumina: vezi **N1** (4 locuri). `profil_frumusete.md` neverificat |
| A7 | față la EDUCAȚIONAL | **REZOLVAT** | `reguli_imagini.md:44-45`, 8 fișe (r. „Imagini”), `verificator-imagini.md:8` |
| A8 | „alege-o singur” | **REZOLVAT** | scos din cele 4 prompturi; stories nu are clauza |
| A9 | hook + aviz în flux | **PARȚIAL** | atribuit directorului în `CLAUDE.md:136`/GRESELI 11; fișa directorului nu e aliniată: **N3** |
| A10 | „nu porni agenți” vs flux | **REZOLVAT** | `GRESELI:15,17`, `CLAUDE.md:136`, `instagram_post_prompt.md:63`. Notă mică: `paznic-reguli.md:10` „Rulezi o singură dată” vs „reverifică O DATĂ” (3.4) |
| A11 | întrebări către Andreea | **PARȚIAL** | `GRESELI:11`, `verificator-fapte.md:24`, `director_marketing.md:3,87,113`, `director-marketing.md:21` ✓. Rămas: `director_marketing.md:18` „intrebi/verifici”, `content_strategy.md:44-48` „intreab-o … daca zice da”, `instagram_reels_prompt.md:82` „Intreaba-o” (ElevenLabs; cerere de acord, nu de fapt, dar nu e în lista excepțiilor din `orchestrator.md:9`) |
| A12 | citire integrală | **PARȚIAL** | „(ultimele intrari)” scos din toate cele 14; `plan_continut.md` 433→87 r. ✓. Rămâne: `paznic-reguli.md:14` „doar sectiunile care se aplica” vs `:17` „pana la capat”; `preferinte.md` tot 338 r. (~49.000 tokeni = minimum 2 citiri); textul „identic” din tabelul `CLAUDE.md:121` nu e identic (vezi 4) |
| A13 | decizii recente peste texte vechi | **PARȚIAL** | aplicat în `CLAUDE.md:55`, dar ambiguu: **N8** |
| A14 | „fără eu” la educațional | **REZOLVAT** | `verificare.md:19` |
| A15 | hook la educațional | **REZOLVAT** | `tone_of_voice.md:69`. Notă: exemplele din tabel pentru tipurile permise folosesc experiența ei („Toată lumea spune…: Eu o pun doar pe frunte”, r.60; „Înainte să faci… (cu experiența ei)”, r.59); exemplele nu sunt reguli, dar pot induce în eroare la EDUCAȚIONAL |
| B1 | pauza calendarului | **PARȚIAL** | scoasă din prompturi și `content_strategy.md` ✓; rămas `director_marketing.md:65` (bloc „Calendar/plan PE PAUZA”, la prezent) și bannerul `plan_continut.md:3`. `CLAUDE.md:57` conține varianta corectă, condiționată |
| B2 | „puteți inventa” | **PARȚIAL** | peste tot înlocuit, cu excepția `verificator-fapte.md:19` și `paznic-reguli.md:24` (**N4**) |
| B3 | intrări vechi nemarcate | **REZOLVAT** | `preferinte.md:36,54` marcate |
| B4 | profil r.53 | **REZOLVAT** | text curat |
| B5 | titlul „v2 APROBAT” | **REZOLVAT** | planul închis e arhivat; titlul arhivei „ARHIVĂ … ÎNCHEIAT 13.10” |
| B6 | statistici în `content_strategy.md` | **REZOLVAT** | rezumat + fișier de arhivă (există) |
| B7 | roadmap | **REZOLVAT** | `CLAUDE.md:191-196` |
| B8 | „coperta anunță ce urmează” | **REZOLVAT** | `verificare.md:65` |
| B9 | exemplu „se întinde” | **REZOLVAT** | `tone_of_voice.md:53` |
| B10 | „piele impecabilă” | **REZOLVAT** | nota de la `instagram_photo_prompt.md:103-104` |
| B11–B13 | dubluri platforme / ritm / liste vechi | **REZOLVAT** | B13 s-a dus cu planurile vechi în arhivă |
| C1 | inventare / dezvoltare | **PARȚIAL** | tabelul `CLAUDE.md:116` ✓; copiile identice în ~16 locuri; 2 diverg (N4) |
| C2 | „SURSE FOLOSITE/EXCLUSE” | **REZOLVAT** | `director_marketing.md:114`, `plan_continut.md`, `CLAUDE.md:46`, `verificare.md:16` |
| C3, C5, C6, C8, C9 | platforme, lanț, imagini, piloni, hook | **REZOLVAT (acceptate)** | au rând în tabelul „Loc unic” |
| C4 | „citire integrală” | **PARȚIAL** | tabelul spune că locul unic e `CLAUDE.md` („Echipa ca agenți separați”), dar acolo e doar o frază (`CLAUDE.md:140`), nu clauza; textul din fișe e cel real și diferă între fișe (vezi 4) |
| C7 | caption TikTok | **REZOLVAT** | `tone_of_voice.md:38` ✓; carusel r.133, postare r.92, `verificare.md:112` aliniate |
| C10 | rutare | **PARȚIAL** | tabelul spune că `/CLAUDE.md` și `prompts/README.md` „doar trimit”, dar ambele conțin încă regula completă (`/CLAUDE.md:19-22`, `README.md:33-35`); acum sunt identice, deci nu divergă |
| D1 | `plan_istoric.md` | **PARȚIAL** | fișierul nu există, planurile sunt în `outputs/planuri/`; rămâne propunerea moartă în `plan_continut.md:34` și `preferinte.md:222` (intrare fără marcaj „înlocuită”; înlocuirea e în `:327`) |
| D2 | trimitere pe număr de rând | **REZOLVAT** la `verificare.md:136`, dar apare una nouă: vezi 5.1 |
| D3 | `hook-lab-20.pdf` | **REZOLVAT** | există |
| D4 | `/CLAUDE.md` și README fără GRESELI | **NEREZOLVAT** | nici `/CLAUDE.md`, nici `prompts/README.md` nu trimit la `GRESELI-CARE-NU-SE-REPETA.md` |
| D5 | convenții de nume pentru rapoarte | **NEREZOLVAT** | vezi 6.G5 |
| E1–E3, E5, E6, E8, E9, E11, E12 | formulări interne | **REZOLVAT**, cu excepțiile: E3 (`plan_continut.md:1` vs `:40`; `:22` vs `:46`), E6 (`plan_continut.md:62` „nu e BLOCANT” despre A3, acum aplicată) |
| E4 | ritm 7 vs 4 în plan | **REZOLVAT** | planul alege 4 „cu intenție”; ritmul e țintă, nu obligație |
| E7 | întrebare finală + fraza de trimitere | **PARȚIAL** | fraza opțională aliniată peste tot; întrebarea: **N2** |
| E10 | ordinea de citire | **PARȚIAL** | `CLAUDE.md:7` are ordinea unică; antetul „Ordinea citirii” din cele 5 prompturi (r.4) sare peste `CLAUDE.md` și zice „profilul de brand” (ambiguu: `brand.md` sau profilul strategic?) și pune `limba_romana_beauty.md` pe locul 3, înaintea `CLAUDE.md` |
| F1 | citire imposibilă | **PARȚIAL** | `plan_continut.md` rezolvat; `preferinte.md` (338 r.) cere citire în bucăți (fișele permit) |
| F2–F7 | reguli imposibile | **REZOLVAT** | F2 (`preferinte.md:12`: log + idei), F3, F4, F5, F6, F7 |
| G1 | cine alege hook/aviz | **PARȚIAL** | N3 |
| G2, G4 | cine ține log/haine/plan | **REZOLVAT pe regulă** | `orchestrator.md:11`; dacă `log.md` e completat cu cele 7 postări: **neverificat** (am interdicție pe `outputs/`; `plan_continut.md:1` încă spune „DRAFT DE REFĂCUT”) |
| G3 | fișa orchestratorului | **REZOLVAT** | `orchestrator.md` (cu goluri mici, vezi 6.G10) |
| G5 | rapoarte ale verificatorilor | **NEREZOLVAT** | vezi 6.G5 |
| G6 | hook la educațional | **REZOLVAT** | A15 |
| G7 | MIXT | **REZOLVAT** | `verificare.md:21`, `verificator-fapte.md:24`, `corector-logica.md:55`, `paznic-reguli.md:16`; mică lipsă: `evaluator-romana.md:22` nu spune ce face la partea educațională a unui MIXT |
| G8 | auditor „la 2 săptămâni” | **NEREZOLVAT** | `auditor-reguli.md:3` descrie intervalul; nicio regulă nu-l declanșează |
| G9 | `research` pentru EDUCAȚIONAL | **PARȚIAL** | `research.md:8` (sursă [F] cu URL), `director_marketing.md:83`; `orchestrator.md` nu are pasul „rulează research” (6.G10) |
| I1 | `plan_continut.md` 433 r. | **REZOLVAT** | 87 r. |
| I2 | `preferinte.md` | **NEREZOLVAT** | a crescut la 338 r.; toți agenții trebuie să-l citească integral (A12) |
| I3 | `content_strategy.md` | **REZOLVAT** | 181 r. |
| I4 | `knowledge/curs/notite.md` | **NEREZOLVAT** | prompturile (r.9 în poză, postare, carusel) încă zic „citește și `notite.md`” |
| I10 | `idei_in_asteptare.md` loc unic | **REZOLVAT**, dar fișierul conține reguli învechite (3.2) |
| I12 | boilerplate fișe | **NEREZOLVAT** | aceeași clauză copiată în 14 fișe, cu variante (4) |
| I15 | `haine_folosite.md` | **NEREZOLVAT (minor)** | rândurile 08.10, 07.10, 13.10 nu sunt în ordine; `:18,20` „draft, așteaptă verificare” la postări publicate |
| I5–I9, I11, I13, I14 | fișiere din `knowledge/` și `outputs/` | **NEVERIFICAT** | n-am voie / n-am citit |

---

## 3. Reguli învechite sau contradictorii rămase în fișiere active

### 3.1 `context/plan_continut.md` (draft 15–21.10) — rămășițe, toate în același fișier
- `:1` bannerul „DRAFT DE REFĂCUT … Nu se execută nimic” vs `:14` titlul „DRAFT v2 … refăcut după corectura Andreei” și `:40` „Mi 14.10 … postează miercuri”. Două stări contradictorii ale aceluiași plan.
- `:3` bannerul „PAUZA SCOASA … v2 APROBAT 06.10” se referă la planul arhivat, nu la cel de acum.
- `:18` „Istoricul rămâne mai jos, neșters” — fals, a fost mutat în `outputs/planuri/` (și bannerul final de la `:87` spune același lucru corect).
- `:20` „Regula «sâmbăta liberă» … e de lămurit, vezi BLOCANT mai jos” și `:46` „Sa 17.10 … LIBER (regula ei, 30.09)” vs `:22` „REZOLVAT 13.10 — A2” (și `content_strategy.md:11`). Câștigă A2.
- `:30-34` „Revizia (N) — 3 ajustări PROPUSE”: #1 („dau note”) e aplicată (A3), #3 (mutare în `plan_istoric.md`) e făcută altfel (`outputs/planuri/`). `:32,62` „nu e BLOCANT” despre o regulă deja înlocuită.
- `:42` „mix ~80/20 (29.09): 1 personală din 4–5” vs `content_strategy.md:16` „una–două”. `:49` ritm „4 postări” e alegere de plan (permisă ca țintă, nu obligație), dar spune „[F] ritm real 7” la `:16`.
- Efect: draftul e cititor de director/auditor, nu sursă de idei (e draft), deci risc mic; dar e prima pagină citită de agenți.

### 3.2 `outputs/idei_in_asteptare.md` — citit pentru nerepetare (`preferinte.md:12`, `content_strategy.md:168`)
- `:1,3` antet „vacanță de la 01.10 … echipa nu mai produce conținut nou din proprie inițiativă”; `preferinte.md:148` îl marchează `INCHIS`.
- `:28` „scopul contului rămâne PR (vezi `brand.md`)” — înlocuit 06.10 (`brand.md:11`: obiectiv pe termen lung).
- `:31,33,35` „părerea ei = `[DE APROBAT]`” — regulă scoasă 13.10 (BLOCANT 1); `:33` „itemul deja în planul aprobat «Cum îți alegi blush-ul» (Vi 09.10, Apricot Sorbet vs Hope)” vs `plan_continut.md:18,62` (respins 13.10). Caveat-ul de la `:47` acoperă doar secțiunea de jos.
- `:6` „Relax time 03.10 (în citire finală)”; `:9` „poze «după 1h / 6h» doar dacă le face ea real” vs `reguli_imagini.md:11` („Andreea nu face poze noi”).

### 3.3 Alte rămășițe
- `director_marketing.md:65` — vezi B1.
- `director_marketing.md:63` („In log treci postarea ca publicat”) vs `orchestrator.md:11` (orchestratorul ține log-ul). Același pas, doi responsabili. La fel `director_marketing.md:78` („planul vechi se MUTĂ în `outputs/planuri/`”) vs `orchestrator.md:11` („la închiderea unui plan îl mută … și adaugă rând în INDEX”).
- `instagram_carousel_prompt.md:65` „până acum era doar test la #9/#7” — învechit.
- `unelte.md:16` „melodie aleasă (titlu + artist reale, [DE APROBAT])” vs F3 în restul fișierelor: „propusă, marcată [DE APROBAT], existența o verifică Andreea”.
- `.claude/agents/agent-postare.md:10` „care include și Agentul 1 pentru poză” — F4 a schimbat: agentul de postare scrie el promptul după `instagram_photo_prompt.md`, nu „include”/rulează Agent 1.
- `content_agent/CLAUDE.md:136`, textul „nu se rula in 12 trecere” (propoziție ruptă, probabil „nu se rulează 12 trecerii”; sensul e în GRESELI 8).
- `identitate_vizuala.md:44` paleta „cald” vs `instagram_photo_prompt.md:88` „paleta de bază crem/neutru a contului” — două descrieri diferite ale aceleiași palete (ambele „direcție”, profil §7).
- `brand.md:42` („nu ai … prețuri în conținut”) vs `content_strategy.md:127` („prețul se spune doar dacă îl dă ea”) vs GRESELI 7 („fără prețuri pe imagini”): trei formulări de forță diferită.

### 3.4 Mici contradicții între fișe
- `paznic-reguli.md:10` „Rulezi o singură dată” vs `CLAUDE.md:136`/GRESELI 17 (o trecere + O reverificare pe agent).
- `corector-logica.md:45-48` folosește două vocabulare de verdict în aceeași fișă: „GATA DE GENERAT / DE REPARAT” și „CLAR / NECLAR”.
- `evaluator-romana.md:13-15` (nu citește CLAUDE.md/verificare.md/knowledge) vs `CLAUDE.md:140` („Fiecare citește integral CLAUDE.md, verificare.md și fișa lui”). Excepția e justificată (test orb) dar scrisă doar în fișa lui. Și etapa 2 (cu note) face din „o singură trecere” (`CLAUDE.md:136`) două etape.
- `verificator-fapte.md:14` („`preferinte.md` doar la EXPERIENȚĂ/MIXT”) vs `:26` (clauza comună: `preferinte.md` TOT).
- `instagram_carousel_prompt.md:58-61` (rezumat „cu îndemn discret la salvare” pe penultimul slide + întrebare pe ultimul) vs `verificare.md:43` („salvează + urmărește + intră pe link în aceeași postare = pică”) și `director_marketing.md:102` („O singură acțiune principală”). Veche; nu am raportat-o înainte.
- `director_marketing.md:21` „(cu excepția celor 11 obligatorii)” vs șablonul `:113-115` care marchează încă un câmp „(obligatoriu)” (TIP DE CONTINUT) → 12–13, nu 11.

---

## 4. Dubluri care pot diverge (și locul unic)
- **„Citire integrală + dovadă”:** `CLAUDE.md:121` zice „textul e identic în cele 14 fișe”. Nu e: fișele `auditor-reguli`, `verificator-fapte`, `verificator-imagini`, `research` au varianta „cu ✓/✗ pentru fiecare regulă relevantă (dacă nu se aplică: «nu se aplică»)”, iar `director-marketing`, cele 5 `agent-*`, `verificator`, `corector-logica` au varianta „cu citat scurt pentru ✗ … nu citești pe sărite”; `evaluator-romana` și `paznic-reguli` au variante proprii. Propunere: textul complet o singură dată în `CLAUDE.md` (acum acolo e doar `:140`), iar fișele 2 rânduri + trimitere.
- **Rutare + „pachet”:** `/CLAUDE.md:19-22`, `prompts/README.md:33-35`, `content_agent/CLAUDE.md:38-43` — identice acum; tabelul „Loc unic” (`CLAUDE.md:125`) zice că primele două „doar trimit”. Fie se scurtează, fie se schimbă rândul din tabel.
- **Lanț de prioritate:** `CLAUDE.md:55` (loc unic), `preferinte.md:13` (banner, fără A13), 12 fișe (trimitere). Doar bannerul diverge.
- **Dezvoltare, nu inventie:** paragraful lung bold e repetat identic în ~16 locuri; locul unic e `CLAUDE.md:61`. Singurele divergente: N4.
- **Frecvența postărilor personale:** `brand.md:26`, `content_strategy.md:16,22`, `plan_continut.md:42` (N5).

## 5. Trimiteri rupte / fragile
1. **NOU:** `director_marketing.md:117` trimite la „`verificare.md` r.67” pentru regula „întrebarea nu e pe copertă”; regula e acum la `verificare.md:68` (Retenție), iar r.67 e continuarea punctului „Firul”. Trimitere pe număr de rând, deja greșită. Înlocuiți cu „`verificare.md` §3, Retenție”.
2. `instagram_carousel_prompt.md:32`: „blocul 380-385” din `knowledge/produse_incercate.md` — număr de rând într-un fișier care se schimbă.
3. `plan_continut.md:34` și `preferinte.md:222`: `context/plan_istoric.md` (nu există; înlocuit de `outputs/planuri/`).
4. `preferinte.md` (jurnal) conține trimiteri la numere de rând din `CLAUDE.md` (ex. `:303` „r.31”, `:325` „r.55”, `:321` „r.53”) care nu mai corespund (CLAUDE are acum 202 r.). Sunt intrări istorice; nu se rescriu, dar nu mai pot fi urmărite.
5. `/CLAUDE.md` și `prompts/README.md` nu trimit la `GRESELI-CARE-NU-SE-REPETA.md` (D4, NEREZOLVAT).
6. `CLAUDE.md:198-201` listează `limba_romana_beauty.md` și GRESELI, dar arborele de la `:144-189` (`context/`) nu include `limba_romana_beauty.md`. Mic.
- Verificat OK: `outputs/planuri/` (INDEX + 4 fișiere), `outputs/idei_in_asteptare.md`, `knowledge/produse_incercate.md`, `knowledge/profil_frumusete.md`, `outputs/log.md`, rapoartele citate din `content_strategy.md` și `plan_continut.md`, `knowledge/curs/hook-lab-20.pdf`, `outputs/carusele/2026-10-13-primer-educational.md`, `outputs/briefuri/2026-10-02-obiectie-prea-scump.md` — toate există. Secțiunile citate („Caption IG”, „Prioritate la conflict”, „Selecția informațiilor…”, „Echipa ca agenți separați”, „Pachete PR”) există.

## 6. Goluri rămase
- **G1.** Alegerea hook-ului în fluxul simplu nu are instrucțiune în fișa directorului (N3).
- **G2.** Cine rulează `research` și `verificator-fapte` în fluxul simplu la EDUCAȚIONAL/MIXT: `CLAUDE.md:136` le trece la „cazuri speciale”, `verificare.md:21` face din `verificator-fapte` responsabilul MIXT, iar `orchestrator.md` nu are pasul. Ținta „~7 apeluri/postare” nu mai încape cu acești pași.
- **G3.** Cine parcurge `verificare.md` punct cu punct în fluxul simplu: `verificator` nu rulează, executantul se verifică singur, iar `paznic-reguli.md:14` citește „doar secțiunile care se aplică”. Verificarea de format/fond are un responsabil neclar.
- **G4.** „Plan nou” când nu există plan aprobat: `instagram_*_prompt.md` („ii propui un plan nou”), `content_strategy.md:44-48` („intreab-o daca vrea … daca zice da, genereaza un draft”), `preferinte.md:297` („se cere un plan nou de la director”), `GRESELI:11` (doar orchestratorul întreabă). Patru formulări, fără un pas clar (N5-lite).
- **G5.** Rapoartele verificatorilor: convenție de nume nedocumentată (`.review`, `.logica`, `.fapte`, `.imagini`, `.paznic`, `.aviz`, `.hook-ales` apar în fișiere; `evaluator-romana.md` nu dă niciun nume; `director_marketing.md:23` nu include nici `.paznic.md`, nici raportul evaluatorului în lista de citit la aviz); nicio regulă despre rundele vechi.
- **G6.** `auditor-reguli`: „la fiecare 2 săptămâni” (`auditor-reguli.md:3`) fără declanșator.
- **G7.** Modificările de azi nu au rulat prin protocolul pasului 3/9 (`CLAUDE.md:104`): toate intrările `preferinte.md:289-337` spun „Verificat cu grep, fără `auditor-reguli`”. Acest raport e verificarea de la pasul 9, făcută global, nu per modificare.
- **G8.** Statut neclar al unor aplicări: `preferinte.md:299` (A12: „textul concret al clauzei l-am formulat eu, e de aprobat/ajustat de Andreea”) — nu apare nicio aprobare a textului; `preferinte.md:331` (F2–F4 aplicate pe „xa”, „citit ca «da»”) — consimțământ interpretat. Cer confirmarea ei explicită pentru aceste două (sursă și statut, punctul 7 din fișa mea).
- **G9.** `orchestrator.md`: lipsesc pașii „rulează `verificator-imagini` după ce generează Andreea” (`CLAUDE.md:139`), „rulează `research`” și „`auditor-reguli` pe modificare” (apare doar în „Ce nu face”). Confirmarea pentru ElevenLabs (`instagram_reels_prompt.md:82`, `unelte.md:14`) nu e în lista de întrebări permise (`orchestrator.md:9`).
- **G10.** Cine alege între „orchestratorul scrie textul” (fluxul simplu) și `agent-carusel`/`agent-postare`: `CLAUDE.md:136` spune că fluxul simplu e implicit, dar fișele executanților și prompturile presupun că ei scriu textul. Neclar când rulează executanții.

## 7. Fișiere care încurcă (acum)
1. `context/preferinte.md` — 338 r., ~49.000 tokeni; toți agenții îl citesc integral (A12) = minimum 2–3 citiri pe apel, de ~7–10 ori pe postare. Conține jurnal vechi (22–30.09, multe înlocuite) și banner cu lanț de prioritate vechi. Propunere nemodificată: separat „în vigoare” / „jurnal”.
2. `content_agent/CLAUDE.md` — 202 r., câteva rânduri-paragraf foarte dense (`:61`, `:70`, `:136`); `:136` conține o propoziție ruptă și patru reguli diferite într-un singur rând.
3. `outputs/idei_in_asteptare.md` — „loc unic de idei”, dar cu antet vechi și reguli scoase (3.2).
4. `context/plan_continut.md` — acum scurt, dar cu bannere contradictorii (3.1).
5. Clauza comună din 14 fișe (4).
6. `outputs/rapoarte/` — 5+ rapoarte de audit în aceeași zi (director_marketing.md:11-14 îl trimite să citească „rapoartele anterioare”).

---

## 8. Reguli verificate (✓/✗)
- ✓ GRESELI 1-4, 7-8, 10, 13-15 (fără conflict nou)
- ✓ GRESELI 5 (întrebări): excepțiile complete; ✗ în trei locuri minore (A11, G4)
- ✓ GRESELI 6, 16 (dezvoltare): ✗ în `verificator-fapte.md:19`, `paznic-reguli.md:24` (N4)
- ✓ GRESELI 9, 11, 12 (flux, limită de runde): ✗ aviz director (N3)
- ✓ GRESELI 17 / Pasul 0: aplicat consecvent în 5 prompturi, 14 fișe, `verificare.md` §0; ✗ N6 (`content_strategy.md:88-90`), N7 (profil)
- ✓ „Ritm” loc unic; ✓ „Sâmbăta”; ✓ „dau note”; ✓ 4–8 slide-uri
- ✗ Lumina caldă obligatorie (N1)
- ✗ Întrebarea finală la carusel (N2)
- ✓ Imagini la EDUCAȚIONAL (A7)
- ✓ Comentariu fixat, Story, Threads, Canva, poza reală ca rezervă: scoase peste tot în fișierele active (rămân doar în jurnalul `preferinte.md`, marcate)
- ✓ Fără limită de cuvinte pe slide: fișiere active curate (rămâne în `preferinte.md` istoric, marcat)
- ✗ Prioritate la conflict: A13 ambiguu (N8)
- ✗ Protocol pasul 3/9 per modificare (G7)
- ✓ Profilul strategic: nu e contrazis dur, dar statut neclar (N7)
- Nu se aplică: verificarea conținutului din `outputs/` (interzis de fișa mea)
- **Verificare incompletă pe:** `knowledge/profil_frumusete.md` (A6), `outputs/log.md` (G2), rapoarte/briefuri/carusele din `outputs/`. Restul fișierelor de reguli: citite integral.

## 9. Numărătoare
| Categorie | Probleme |
|---|---|
| Conflicte reale (secțiunea 1) | 8 (3 NOI create azi: N1 rămas după A6, N2, N3; 5 rămase/ambigue: N4–N8) |
| Reguli învechite / contradictorii în fișiere active | ~20 (3.1–3.4) |
| Dubluri care diverg | 5 (secțiunea 4) |
| Trimiteri rupte/fragile | 6 (secțiunea 5) |
| Goluri | 10 (secțiunea 6) |
| Fișiere care încurcă | 6 (secțiunea 7) |
| Din raportul anterior: REZOLVAT / PARȚIAL / NEREZOLVAT | ~45 / ~16 / ~9 (tabelul secțiunii 2) |
