# Audit FINAL (a treia trecere) al regulilor — 2026-10-13 (`auditor-reguli`, protocol pasul 9)

**REZULTAT: CONFLICTE** (mai puține și mai mici decât la trecerea 2: 8 conflicte reale acolo → 6 reale acum, din care 3 NOI create chiar de modificările de azi, plus rămășițe minore). N1–N8 sunt aplicate; N1, N2, N4, N7, N8 sunt rezolvate curat. N3 și N6 au creat conflicte noi (C1, C3). Nu am modificat nicio regulă. Citări = `fișier:rând` pe starea de acum. Nu cer oprirea niciunui flux; „câștigă X” = doar propunere după `CLAUDE.md:55`, decide Andreea.

---

## 0. Ce am citit (și ce nu)

**Citite integral, la capăt** (fișierele lungi în bucăți cu offset/limit; fără sărituri):
- `/home/user/SageBeauty/CLAUDE.md` (rădăcină, 27 r.)
- `content_agent/CLAUDE.md` (201 r.), `GRESELI-CARE-NU-SE-REPETA.md` (23 r.), `verificare.md` (151 r.), `unelte.md` (25 r.), `orchestrator.md` (30 r.)
- `content_agent/context/` (11 din 11): `preferinte.md` (339 r., COMPLET, în 3 bucăți: 1-120, 121-240, 241-339, inclusiv intrările datate 13.10 de la r.273 la r.339), `instagram_brand_strategy_profile.md` (63 r.), `content_strategy.md` (180 r.), `tone_of_voice.md` (90 r.), `reguli_imagini.md` (53 r.), `identitate_vizuala.md` (75 r.), `brand.md` (82 r.), `audience.md` (36 r.), `limba_romana_beauty.md` (65 r.), `plan_continut.md` (87 r.), `haine_folosite.md` (32 r.)
- `content_agent/prompts/` (7 din 7): `README.md`, `director_marketing.md`, `instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`
- `.claude/agents/` (14 din 14): `auditor-reguli`, `director-marketing`, `paznic-reguli`, `evaluator-romana`, `corector-logica`, `verificator-fapte`, `verificator`, `verificator-imagini`, `research`, `agent-poza`, `agent-postare`, `agent-carusel`, `agent-reels`, `agent-stories`
- `content_agent/outputs/planuri/INDEX.md`, `content_agent/outputs/idei_in_asteptare.md` (111 r.), `content_agent/outputs/retro/2026-10-13.md`
- Raportul anterior `content_agent/outputs/rapoarte/2026-10-13-audit-reguli-final2.md` (248 r., integral)

**Necitite, cu motiv:**
- `knowledge/*`: nu sunt fișiere de reguli. Singura atingere: un grep pe `knowledge/profil_frumusete.md` (A6) care a arătat r.23: paleta „caldă” din Makeup DNA marcată „doar estimare AI, NU se folosește” → modificarea A6 e prezentă, dar **n-am citit fișierul integral** (verificare parțială, doar pe acest punct). Doar existența pentru `produse_incercate.md`, `curs/hook-lab-20.pdf` (glob).
- `outputs/*` (carusele, postări, briefuri, `log.md`, rapoarte vechi, arhivele din `outputs/planuri/*.md`): fișa mea interzice. Am verificat doar existența (glob) a: cele 4 arhive de plan + INDEX, `log.md`, `retro/2026-10-13.md`. **`log.md` nu l-am citit** → nu pot spune dacă e completat cu cele 7 postări din 28.09–04.10 (G2 din raportul anterior).
- Rapoartele de audit anterioare din aceeași zi (`audit-reguli.md`, `audit-reguli-complet.md`, `audit-reguli-dupa-aplicare.md`): doar glob; am citit doar `final2` (cerut).
- Nu declar „verificare completă” pe: `profil_frumusete.md` (parțial), `log.md` (nevăzut). Pe toate fișierele de reguli: citire integrală.

---

## 1. CONFLICTE DE REGULI (se anunță Andreei)

### C1. NOU (efect al N6) — „Analiză” = MIXT vs „Analiză” ca formă a materialului EDUCAȚIONAL
- `content_strategy.md:89`: „Analiză (de ce un exemplu a mers — produs/look testat de ea, cu sursă; forma e MIXT …; N6, 2026-10-13)”.
- `director_marketing.md:109` (șablonul de brief): „Forma (la continut educational): [Demonstratie / Analiza / Raspuns]”.
- `plan_continut.md:44` (Ma 20.10, blush): TIP „EDUCAȚIONAL (pur …) excluse: toate notele/părerile/produsele ei”, dar „Forma: Demonstrație/Analiză”.
- Efect: forma „Analiză” nu poate fi și MIXT, și educațională pură; planul draft o cere într-un item pur educațional.
- **Câștigă (propunere):** N6 (cel mai nou, 13.10) pentru definiția „Analiză”. **Corectură:** `director_marketing.md:109` și `plan_continut.md:44` → „Demonstrație / Răspuns” la EDUCAȚIONAL pur; „Analiză” doar la MIXT (cu «Experiența ei în conținut: DA»).

### C2. NOU (efect al N7) — profilul: experiența ei intră „doar dacă le cere ea”; restul regulilor: „sau dacă brief-ul/cerința o include”
- `instagram_brand_strategy_profile.md:49` (adăugat N7): educațional „fără notele și părerile ei personale decât dacă le cere ea”.
- `CLAUDE.md:48-49`: „…doar dacă ea o cere explicit sau dacă cerința/brief-ul o include clar”; `director_marketing.md:115`: „DA, ceruta explicit/cerinta o include”; `content_strategy.md:89` (MIXT prin brief).
- Efect: un brief scris de director poate include experiența ei fără cererea ei directă — permis de `CLAUDE.md`, interzis de profil. **Profilul câștigă** (`CLAUDE.md:53`).
- **Corectură (cu aprobarea ei):** `instagram_brand_strategy_profile.md:49` → „decât dacă le cere ea sau brief-ul aprobat de ea le include” (sau invers: se strânge `CLAUDE.md:49` și `director_marketing.md:115` la „cere ea”).

### C3. NOU/REMANENT (N3) — al doilea aviz al directorului nu există în fluxul din locul unic
- `director_marketing.md:23` (2) și `director-marketing.md:9`: „aviz final, DUPĂ `paznic-reguli`: citești rapoartele verificatorilor (… `.imagini.md`)”; `director_marketing.md:129` („La avizul final”).
- Fluxul din locul unic: `CLAUDE.md:136` (scriere → director: hook + aviz → citire → evaluator → corector → paznic → Andreea generează → `verificator-imagini`), `GRESELI:17` (regula 11), `orchestrator.md:7,21` („directorul alege hook-ul și dă avizul de hook/idee”) — **niciunul nu are un pas „director, aviz final după paznic”**; iar `.imagini.md` nici nu poate exista la acel moment (imaginile se generează după paznic).
- În plus, un apel extra de agent pe postare vs ținta „~7 apeluri” (`CLAUDE.md:136`): director×2 + evaluator + corector + paznic + `verificator-imagini` + `research` (EDUCAȚIONAL) = deja 7, fără `verificator-fapte` (vezi C5).
- **Câștigă:** locul unic (`CLAUDE.md:136`, `GRESELI:17`). **Corectură:** fie se adaugă „aviz final director” în `CLAUDE.md:136`/`GRESELI:17`/`orchestrator.md` (decide Andreea dacă îl vrea și cum se leagă de `.imagini.md`), fie se scoate din `director_marketing.md:23` (2) și `director-marketing.md:9`.

### C4. REMANENT — „doar alegerea ideii, tip, format, sens” vs confirmarea pentru ElevenLabs
- `orchestrator.md:9`: întreabă „Doar: alegerea ideii, tip neclar, format neclar, sens imposibil de stabilit”; `GRESELI:11` (excepții enumerate la fel).
- vs `orchestrator.md:25`, `instagram_reels_prompt.md:82` și `unelte.md:14`: orchestratorul o întreabă înainte de generare (acord pentru credite).
- Nu e o întrebare de fapt, dar lista de excepții din GRESELI 5 și din `orchestrator.md:9` e „închisă” („Doar”). **Câștigă:** pe fond `orchestrator.md:25` (cerere de acord, nu de fapt), dar lista e formal contrazisă. **Corectură:** adăugată „acord pentru generare în ElevenLabs” la excepții în `GRESELI:11` și `orchestrator.md:9` (cu aprobarea ei).

### C5. NOU — când rulează `verificator-fapte` / `research` în fluxul simplu
- `orchestrator.md:22`: la EDUCAȚIONAL/MIXT rulează `research`; „`verificator-fapte` rulează doar la MIXT, **la fapte din `research`** sau la cererea ei”.
- vs `CLAUDE.md:136`: `verificator-fapte` „rămâne pentru … cazuri speciale sau când cere Andreea”; `verificare.md:137` („la cazuri speciale / dacă a rulat”).
- „La fapte din `research`” include orice EDUCAȚIONAL (toate faptele lui vin din `research`) → `verificator-fapte` ar rula la orice educațional, lucru pe care `CLAUDE.md:136` nu-l spune. **Câștigă:** `CLAUDE.md:136` (locul unic). **Corectură:** `orchestrator.md:22` → „doar la MIXT sau la cererea ei”.

### C6. REMANENT (A11) — cine o întreabă pe Andreea „care idee?”
- „Directorul o întreabă”: `content_strategy.md:19-20` („directorul vine cu 2-3 idei și o întreabă ce vrea”), `brand.md:27`, `agent-postare.md:23`, `director_marketing.md:87` („o întreabă DOAR «care idee?»”), `director_marketing.md:18` („intrebi/verifici”), `instagram_stories_prompt.md:41` („intreab-o pentru ce vrea Stories”).
- „Doar orchestratorul întreabă”: `GRESELI:11`, `orchestrator.md:9`, `director_marketing.md:3`, `director-marketing.md:22`, `content_strategy.md:46`.
- **Câștigă:** `GRESELI:11` + `orchestrator.md:9`. **Corectură:** în cele 6 locuri „directorul … o întreabă” → „directorul propune 2-3 idei; orchestratorul o întreabă «care idee?»”.

---

## 2. Verificarea N1–N8 (text final citit, nu doar existența)

| # | Subiect | Stare | Dovadă (text final) | Efecte secundare |
|---|---|---|---|---|
| N1 | lumina nu mai e obligatoriu caldă | **REZOLVAT** | `reguli_imagini.md:22` „cu lumină naturală de fereastră (temperatura luminii după idee, nu obligatoriu caldă; N1, 13.10)”; `instagram_carousel_prompt.md:87` „lumina naturala (temperatura dupa idee)”; `instagram_stories_prompt.md:69-70` „lumina naturala (temperatura dupa idee)”; `identitate_vizuala.md:27,44`; `instagram_photo_prompt.md:72,88,117` (doar exemple) | rest minor: `instagram_carousel_prompt.md:59` „ex: blat cu produsele, lumina calda” (exemplu, dar scris în prompt ca instrucțiune; propun „lumina naturala”). Notă: `instagram_photo_prompt.md:88` „paleta de baza crem/neutru” vs `identitate_vizuala.md:44` „nude, roz pudrat, piersica” = două descrieri ale aceleiași direcții (ambele „direcție”, profil §7), fără conflict real. Textul „alb cald/crem” (`identitate_vizuala.md:46`) e culoare de text, nu lumină. |
| N2 | caption carusel = o frază care poate fi întrebarea | **REZOLVAT** | `tone_of_voice.md:35,39` (loc unic) „fraza din caption poate fi chiar intrebarea finala … in caption doar daca fraza unica e chiar intrebarea (niciodata pe coperta/slide 2)”; `instagram_carousel_prompt.md:127`; `instagram_post_prompt.md:61`; `director_marketing.md:117`; `verificare.md:43,55,68` coerente | nicio contradicție rămasă. Mică ambiguitate veche: `verificare.md:43` „Întrebarea de final … rămân doar la postarea cu o poză / caption lung” poate fi citită ca „caruselul n-are întrebare finală” (are, pe ultimul slide, `tone_of_voice.md:39`); sugestie de claritate, nu conflict |
| N3 | director cu două avize | **PARȚIAL** | aplicat în `director_marketing.md:23` și `director-marketing.md:9` | creează **C3** (al doilea aviz lipsește din flux) |
| N4 | „pot fi inventate” scos | **REZOLVAT** | `verificator-fapte.md:19` și `paznic-reguli.md:24` acum „dezvoltă din notele ei, GRESELI 16, N4”; grep pe tot setul activ: nicio ocurență de „pot fi inventate” | rest de formulare: `verificare.md:31` „experientele/parerile inventate nu contrazic `knowledge/`” (sens „dezvoltate”, dar cuvântul „inventate” rămâne; propun „dezvoltate”) |
| N5 | personală: una–două/săpt., flux simplu | **REZOLVAT** | `brand.md:26-27` (flux simplu, trimitere la «Ritm»); `content_strategy.md:16`; `director_marketing.md:88` | rest: `content_strategy.md:22` „ramane la doua/saptamana” presupune baza două (r.16 spune una–două); C6 |
| N6 | „Analiză” = MIXT | **REZOLVAT ca text**, dar creează **C1** | `content_strategy.md:89` | vezi C1 |
| N7 | educaționalul în profil §8 | **REZOLVAT** (profil `:49`, sursă Andreea 13.10 + «prin protocol») | rând clar, cu sursă și dată | creează **C2** (formulare mai îngustă decât restul) |
| N8 | „recentă” definită | **REZOLVAT în mare** | `CLAUDE.md:55`: „orice intrare datată din `preferinte.md` mai noua decat textul pe care il contrazice; NU bate profilul … si nu bate o decizie si mai noua”; `preferinte.md:13` (banner) aliniat | ambiguitate rămasă (mică): lanțul nu spune dacă o decizie recentă din `preferinte.md` bate și `reguli_imagini.md` / fișierele din `context/` mai vechi (A13 vorbește de „acest fisier, prompturi, fise”). În practică 13.10 a modificat direct `reguli_imagini.md`, deci nu a apărut conflict. |

## 3. Parțialele din raportul anterior

| Subiect | Stare | Detaliu |
|---|---|---|
| A2 plan (sâmbăta) | **PARȚIAL** | rezolvat: `plan_continut.md:22` (REZOLVAT A2), `:46` „Sa 17.10 … zi obișnuită”. Rămas: `plan_continut.md:20` „Regula «sâmbăta liberă» (30.09) e de lămurit, vezi BLOCANT mai jos” (în aceeași pagină cu `:22`). |
| A11 întrebări | **PARȚIAL** | rezolvat: `content_strategy.md:46`, `instagram_reels_prompt.md:82` (acum „orchestratorul o întreabă”). Rămas: C6 (6 locuri) + C4. |
| A12 paznic | **REZOLVAT** | `paznic-reguli.md:14` („INTEGRAL … punct cu punct aplici doar secțiunile care se aplică”) + `:17` (citire integrală, „verificare incompletă”): nu se mai contrazic. |
| B1 pauza calendarului | **PARȚIAL** | rezolvat: `director_marketing.md:65` (blocul PE PAUZĂ înlocuit cu trimitere la `CLAUDE.md`). Rămas: `plan_continut.md:3` bannerul „PAUZA SCOASA … v2 APROBAT 06.10” (se referă la planul arhivat, dar e în capul planului activ; „v2” desemnează acum două planuri diferite). |
| D1 `plan_istoric.md` | **REZOLVAT** | nicio trimitere activă (`plan_continut.md:34` zice „APLICAT 13.10”); rămâne doar `preferinte.md:222` (intrare istorică, nemarcată „înlocuită”). |
| E10 ordinea de citire | **REZOLVAT** | `CLAUDE.md:7` + antetul „Ordinea citirii” din toate cele 5 prompturi (r.4: GRESELI → CLAUDE.md → profil → limba_romana) + `README.md:3`, `/CLAUDE.md:8`; `director_marketing.md:11`, `research.md:15` aliniate. |
| C4 „citire integrală” | **PARȚIAL (acceptat)** | `CLAUDE.md:121` recunoaște „aceeași clauză în cele 14 fișe, cu variante minore (la diferență câștigă acest fișier)”. Dar locul unic (`CLAUDE.md:140`) conține doar o propoziție, nu detaliile din fișe (preferinte TOT, lista, „verificare incompletă”): „câștigă locul unic” nu are ce să câștige. Variante reale rămase: `verificator-fapte.md:14` (preferinte doar la EXP/MIXT) vs `:26` (preferinte TOT). |
| Responsabil log/plan | **PARȚIAL** | rezolvat: `orchestrator.md:11`, `director_marketing.md:63,78` (orchestratorul trece „publicat”, mută planul). Rămas: cele 5 prompturi („Dupa livrare: … adauga un rand in `outputs/log.md` (Status: draft) … marcheaza itemul «facut»”) și `verificare.md:144` pun scrierea rândului „draft” pe executant, iar în fluxul simplu textul îl scrie orchestratorul (`CLAUDE.md:136`). Cine adaugă rândul „draft” nu e spus clar; `orchestrator.md:11` acoperă doar „publicat”. |
| `idei_in_asteptare.md` | **PARȚIAL** | antetul r.3 pune corect marcajele `[DE APROBAT]` și „scop = PR” drept învechite; r.5 marcat „(istoric)”. Rămas, nemarcat de antet: r.10 „Relax time … (în citire finală)”; r.13 „poze după 1h/6h doar dacă le face ea real” vs `reguli_imagini.md:11` (Andreea nu face poze noi); r.37 „itemul deja în planul aprobat «Cum îți alegi blush-ul» (Vi 09.10 …)” (respins 13.10, `plan_continut.md:18,62`). |
| D4 `/CLAUDE.md` și README | **REZOLVAT** | `/CLAUDE.md:8` și `prompts/README.md:3` trimit la GRESELI + `CLAUDE.md`. Notă: ambele conțin încă regula de rutare completă, deși `CLAUDE.md:125` le numește „doar trimit” (identice, nu divergă). |
| D5 / G5 numele rapoartelor | **NEREZOLVAT** | nicio convenție scrisă (`.review`, `.logica`, `.fapte`, `.imagini`, `.paznic`, `.aviz`, `.hook-ales`); `evaluator-romana.md` nu dă nume; `director_marketing.md:23` enumeră doar 4 din ele |
| Goluri G1, G2, G3, G6/G8, G9 | **REZOLVATE** (cu C3, C4, C5) | `orchestrator.md:20-26` (fluxul simplu: cine ce face; auditor la 2 săptămâni, `auditor-reguli.md:3` aliniat) |
| G7 protocol per modificare | **NEREZOLVAT** | `preferinte.md:339` „NEFĂCUT: auditor-reguli pe fiecare modificare în parte” + `retro/2026-10-13.md:7,11` („de decis”) vs `CLAUDE.md:104` (pașii 3 și 9). Așteaptă decizia ei (vezi C7 mai jos). |
| G10 cine scrie textul | **NEREZOLVAT** | `CLAUDE.md:136`/`orchestrator.md:7` (orchestratorul scrie) vs fișele `agent-*` și cele 5 prompturi („Esti Agent N … scrie …”, formate de livrare cu «VARIANTE HOOK», «Dupa livrare»). Nu e scris când rulează executanții (doar „cazuri speciale”). |

---

## 4. Alte conflicte/rămășițe (mai mici)

### C7. Protocolul de modificare nu s-a rulat per modificare
- `CLAUDE.md:104` (pașii 3 și 9: `auditor-reguli` pe fiecare modificare, înainte și după) vs `preferinte.md:289-339` („Verificat cu grep, fără `auditor-reguli`”; r.339 „NEFĂCUT … doar auditul final pe lot”) și `retro/2026-10-13.md:11` („propun auditor la final de lot”). **Câștigă:** `CLAUDE.md:104` (regulă aprobată 06.10). Decide Andreea dacă „pe lot, cu lista fișierelor atinse” devine regulă; până atunci, încălcare repetată.

### C8. `plan_continut.md` — contradicții în același fișier (draftul 15–21.10)
- `:1` „DRAFT … log-ul completat”; `:3` banner „PAUZA SCOASA … v2 APROBAT 06.10”; `:20` „de lămurit, vezi BLOCANT mai jos” vs `:22` „REZOLVAT 13.10 — A2”.
- `:42` „mix ~80/20 (29.09): 1 personală din 4–5” vs `content_strategy.md:16` „una–două”. `:49` ritmul de 4 postări e alegere de plan (permisă, țintă nu obligație), fără conflict.
- `:30-34` „Revizia (N) — ISTORIC … APLICATE” e corect marcată acum.
- **Câștigă:** `content_strategy.md` (loc unic ritm) și A2. **Corectură:** `plan_continut.md:3,20,42`.

### C9. `agent-postare.md:10` vs F4
- `agent-postare.md:10`: „promptul … `instagram_post_prompt.md` (care include și Agentul 1 pentru poză)” vs `instagram_post_prompt.md:63` (F4: „scrii TU promptul … nu pornești alt agent”). **Câștigă:** `instagram_post_prompt.md:63` (F4, 13.10). **Corectură:** `agent-postare.md:10` → „…după regulile din `instagram_photo_prompt.md`”.

### C10. `paznic-reguli.md:10` „rulezi o singură dată” vs A10
- `paznic-reguli.md:10` vs `CLAUDE.md:136`/`GRESELI:17` („o trecere + O reverificare pe agent”). **Câștigă:** `CLAUDE.md:136`. **Corectură:** `paznic-reguli.md:10` → „o trecere; reverifici o dată după reparații”.

### C11. Îndemn la salvare vs „o singură acțiune”
- `instagram_carousel_prompt.md:58-61` (penultimul slide „cu îndemn discret la salvare” + întrebare pe ultimul) vs `verificare.md:43` („salvează + urmărește + intră pe link în aceeași postare = pică”) și `director_marketing.md:102` („O singură acțiune principală”). Veche, încă prezentă. **Câștigă:** `verificare.md:43` + brief. **Corectură:** `instagram_carousel_prompt.md:59` → „fără cerere de salvare dacă rolul postării e altul”.

### C12. `orchestrator.md:29` — directorul „citește ultimul fișier din `outputs/retro/`” fără suport în fișa lui
- `director_marketing.md:11-14` și `director-marketing.md` (lista de citire) nu conțin `outputs/retro/`; `CLAUDE.md:179-188` (arborele) nu listează nici `retro/`, nici `limba_romana_beauty.md` în `context/` (apare doar la r.199-201). **Corectură:** o linie în `director_marketing.md:11-14` și în arborele din `CLAUDE.md`.

### C13. Banner `preferinte.md:3-11` (29.09) nemarcat ca limitat de reguli mai noi
- `preferinte.md:10` (reg. 6: „Când nu e clar ce vrea: o singură întrebare scurtă, apoi execută”) vs `GRESELI:5` (11.10: întrebările doar orchestratorul, doar excepțiile). Intrările `preferinte.md:48,50,51-52,66,71` (ritm 4-5, 80/20 din 4-5, „directorul … o întreabă”, sâmbăta liberă) și `:265` („puteți inventa”) nu au marcaj inline de „înlocuită” (spre deosebire de r.36,54); înlocuirea e în intrările de la r.289-293, 339. Efect: un agent care citește tot fișierul vede reguli vechi fără semn. **Corectură:** marcaje inline `[ÎNLOCUITĂ 13.10 …]` (ca la r.36).

### C14. Lanț/prioritate — mici
- `unelte.md:16` „melodie aleasă (titlu + artist reale, [DE APROBAT])” vs prompturile „melodie propusă `[DE APROBAT]`, existența o verifică Andreea” (F3). Aliniere de formulare.
- `director_marketing.md:21` „cele 11 obligatorii” vs șablonul `:113` unde TIP DE CONTINUT e și el „(obligatoriu)” (12); lista de la `:90` nu include TIP/SURSE deși Pasul 0 (`:3`) îl cere în fiecare brief.
- `corector-logica.md:45-48` două vocabulare de verdict (CLAR/NECLAR și GATA DE GENERAT/DE REPARAT); `verificare.md:79` vs `:134`.
- `tone_of_voice.md:59-60`: rândurile „Înainte să faci X” și „Toată lumea spune X” sunt permise la EDUCAȚIONAL (r.69), dar exemplele folosesc experiența ei („cu experiența ei”, „Eu o pun doar pe frunte”).
- `evaluator-romana.md:22`: etapa 2 la MIXT nu spune ce face la partea educațională.

## 5. Dubluri care pot diverge
- Rutare + „pachet”: `/CLAUDE.md:21-24`, `prompts/README.md:33-37`, `content_agent/CLAUDE.md:38-43` — identice acum; `CLAUDE.md:125` le numește „doar trimit”. Propunere: fie se scurtează, fie se corectează rândul din tabel.
- „Citire integrală + dovadă”: 14 fișe cu 3 variante (cu ✓/✗ explicit; cu „citat pentru ✗”; proprii la `evaluator-romana` și `paznic-reguli`); locul unic nu conține textul. Propunere: textul complet o dată în `CLAUDE.md` („Echipa ca agenți separați”), fișele 2 rânduri + trimitere.
- „Dezvoltare, nu invenție”: același paragraf bold în ~16 locuri (fișe, prompturi, `verificare.md:27`, `tone_of_voice.md:25`); acum identice, fără divergență (N4 curățat); riscul rămâne la următoarea modificare.
- Frecvența personalelor: `brand.md:26`, `content_strategy.md:16,22`, `plan_continut.md:42` (C8, N5).

## 6. Trimiteri rupte / fragile
1. Trimiteri la numere de rând: `instagram_carousel_prompt.md:32` „blocul 380-385” din `knowledge/produse_incercate.md` (fragil). `preferinte.md` (jurnal): `:303` „r.31”, `:307` „r.67”, `:321`/`:325` r.53/r.55 din `CLAUDE.md` — intrări istorice, nu se mai pot urmări.
2. `director_marketing.md:117` trimite acum la „`verificare.md` „Retentie”” (nume de secțiune) ✓ — corectat față de „r.67”.
3. `plan_istoric.md`: doar în `preferinte.md:222` (istoric) — OK.
4. `CLAUDE.md:136`: propoziție ruptă „nu se rula in 12 trecere” (sensul e în GRESELI 8); `CLAUDE.md:150-160` arborele `context/` nu listează `limba_romana_beauty.md`, iar `outputs/` nu listează `retro/` și `idei_in_asteptare.md`.
5. `instagram_carousel_prompt.md:65` „până acum era doar test la #9/#7” — învechit (regula e generală de la 30.09).
6. Verificat OK (există): `outputs/planuri/` (INDEX + 4 arhive), `outputs/retro/2026-10-13.md`, `outputs/idei_in_asteptare.md`, `outputs/log.md`, `knowledge/produse_incercate.md`, `knowledge/profil_frumusete.md`, `knowledge/curs/hook-lab-20.pdf`, `knowledge/curs/notite.md`; secțiunile citate („Prioritate la conflict”, „Selecția informațiilor…”, „Echipa ca agenți separați”, „Caption IG”) există.

## 7. Reguli învechite rămase (fișiere active)
- `idei_in_asteptare.md:10,13,37` (vezi tabelul 3). `plan_continut.md:3,20,42`.
- `instagram_stories_prompt.md:41` (întrebare directă). `director_marketing.md:18` („intrebi/verifici”).
- Comentariu fixat / Story / Threads / Canva / poză reală ca rezervă / „puteți inventa” / „pot fi inventate”: scoase din toate fișierele active (rămân doar în jurnalul `preferinte.md`, majoritatea marcate).

## 8. Fișiere care încurcă
1. `context/preferinte.md` — 339 r. (~50.000 tokeni), citit integral de 7–10 ori pe postare (A12); jurnal vechi + banner. Propunere nemodificată: separat „în vigoare” / „jurnal”.
2. `content_agent/CLAUDE.md` — rândurile `:61`, `:70`, `:136` dense; `:136` conține o propoziție ruptă și patru reguli într-un rând.
3. `outputs/idei_in_asteptare.md` — „loc unic de idei” cu antet corectat, dar cu rânduri vechi (7).
4. `context/plan_continut.md` — scurt, dar cu bannere contradictorii (C8).
5. Clauza comună din 14 fișe (secțiunea 5).
6. `outputs/rapoarte/` — 6+ rapoarte de audit în aceeași zi (`director_marketing.md:11-14` îl trimite la „rapoartele anterioare”).

## 9. Reguli verificate (✓/✗)
- ✓ GRESELI 1-4, 7-8, 10, 13-15: fără conflict nou
- ✗ GRESELI 5 (întrebări): C4 (ElevenLabs), C6 (director „o întreabă”)
- ✓ GRESELI 6 și 16 (dezvoltare): N4 rezolvat; rest de formulare `verificare.md:31`
- ✗ GRESELI 9, 11, 12 (flux, limită de runde): C3 (aviz final), C5, C10, țintă ~7 apeluri
- ✗ GRESELI 17 / Pasul 0: C1 (Analiză), C2 (profil „le cere ea”)
- ✓ Ritm loc unic, ✓ sâmbăta (cu rest în `plan_continut.md:20`), ✓ „dau note”, ✓ 4–8 slide-uri
- ✓ Lumina nu mai e obligatoriu caldă (N1), cu un exemplu rămas (`instagram_carousel_prompt.md:59`)
- ✓ Caption carusel / întrebare finală (N2)
- ✓ Imagini la EDUCAȚIONAL (A7): `reguli_imagini.md:44-45`, 8 fișe, `verificator-imagini.md:8`
- ✓ Comentariu fixat, Story, Threads, Canva, poza reală ca rezervă: scoase din fișierele active
- ✓ Fără limită de cuvinte pe slide: fișiere active curate
- ✓ Ordinea unică de citire (E10); ✓ D4; ✓ A12 (paznic)
- ✓ Prioritate la conflict (N8) în mare; ✗ ambiguitate minoră față de `reguli_imagini.md`/`context/`
- ✗ Protocol pasul 3/9 per modificare (C7)
- ✓ Profilul strategic: N7 adăugat cu sursă; ✗ C2
- Nu se aplică: verificarea conținutului din `outputs/` (interzis de fișa mea)
- **Verificare incompletă pe:** `knowledge/profil_frumusete.md` (doar grep), `outputs/log.md` (nevăzut), rapoarte/briefuri/carusele din `outputs/`, `knowledge/*` (nu sunt reguli). Toate fișierele de reguli: citite integral.

## 10. Numărătoare
| Categorie | Probleme |
|---|---|
| Conflicte reale (secțiunea 1: C1–C6) | 6 (3 NOI create azi: C1, C2, C5; 3 rămase/redefinite: C3, C4, C6) |
| Alte conflicte/rămășițe (C7–C14) | 8 |
| N1–N8 | 5 rezolvate curat (N1, N2, N4, N7, N8), 1 rezolvat cu efect nou (N6→C1), 1 cu efect nou (N7→C2), 1 parțial (N3→C3), N5 rezolvat cu rest minor |
| Parțiale din raportul anterior | 7 rezolvate (A12 paznic, D1, E10, D4, G1/G2/G3/G6/G9), 6 parțiale (A2, A11, B1, C4, log/plan, idei), 5 nerezolvate (D5/G5, G7, G10, I4, I2) |
| Trimiteri rupte/fragile | 5 (secțiunea 6) |
| Fișiere care încurcă | 6 (secțiunea 8) |
