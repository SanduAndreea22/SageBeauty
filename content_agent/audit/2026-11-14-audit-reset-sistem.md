# Audit «Editorial System Reset» — 14.11.2026 (versiunea 2: fără `outputs/`)

> Auditor de sistem. NU am modificat, șters sau mutat nimic; singurul fișier scris pentru această sarcină este acesta (și versiunea 1, vezi nota de la final). **Domeniul** (Andreea, 14.11): (1) REGULILE, (2) DATELE DESPRE BRAND și despre ea (brand, public, ton, identitate vizuală, profil strategic, poziționare, rubrici + `knowledge/` de referință: `despre_mine`, `profilul_meu`, `profil_frumusete`, `analiza_ten`, `produse_incercate`, `knowledge/profil/`), (3) CUM LUCRĂM (roluri, agenți, fluxuri, verificări, orchestrare, configurări), (4) CUM CREĂM VIZUALUL. **`outputs/` e în afara auditului**: unde un document de sistem trimite la `outputs/…`, notez doar «trimite la outputs/…» fără să verific și fără să număr ca trimitere ruptă; planurile și ideile din `outputs/` nu intră (rămâne `context/plan_continut.md`). Fără shell: **mărimile în KB nu au putut fi măsurate**.
> Categorii de curățenie (ale ei): **PĂSTRĂM / CORECTĂM / ARHIVĂM / ELIMINĂM**. Arhivare = mutare. Nicio ștergere fără «da» per fișier/pas. Sursa adevărului: `context/abordare-noua/` (00–05) + `context/preferinte.md` rd. 708–779. Unde textul ei nu răspunde: **DECIDE ANDREEA**.

---

## 0. Rezumat (≤15 rânduri)

1. **Verdict: CONFLICTE, cu 7 BLOCANTE strategice.** Sistemul operațional (CLAUDE.md, GRESELI, RC, 13 fișe, prompturi) e pe strategia veche; direcția nouă există doar în `abordare-noua/` și e citită efectiv doar de **director** și de `/CLAUDE.md`. **Niciun executant, verificator, nici `visual-designer` / `creative-director` / `verificator-imagini` nu cunoaște cele 5 rubrici, poziționarea «Beauty fără filtru» sau paleta de testat** (grep pe `.claude/`, `prompts/`, `content_agent/CLAUDE.md`: 0 apariții).
2. **Top 5:** (1) executanții scriu pe regulile vechi, pentru că nu citesc `abordare-noua/`; (2) **nu există o sursă unică pentru «cum arată o postare de-a noastră»**: `brand.md` l.19 («nu un stil fix»), `instagram_photo_prompt.md` l.39 și `agent-poza` reg. 10 («nu ai un șablon fix… variază real») vs 04 l.7 (recognoscibilă înainte de nume) vs Studio (vizual propriu); (3) 6 hotărâri din 14.11 se bat cu reguli în vigoare (Reels 35% / Stories constante / 4 postări / public RO 24–35 / fotografii reale / KPI vizualizări); (4) regula 14.11 «produse reale pe imagini și la educațional» e aplicată în 2 locuri, iar **9 locuri** o contrazic încă (inclusiv `verificator-imagini`); (5) **5 vocabulare** pentru «ce e postarea» (rubrică, format, tip-sursă, tip-obiectiv, pilon) + `CLAUDE.md` numește formatele «tipuri de conținut».
3. **Cifre:** 29 contradicții (22 strategie/proces + 7 vizuale; secț. 2.1, 2.12), 9 dubluri majore (2.5), 0 căi moarte în sistemul activ (trimiterile la `outputs/` neverificate, cf. cerinței), 8 trimiteri/stări învechite (2.6), 13 reguli învechite (2.4), 5 denumiri diferite pentru rubrici (2.3), 5 neconcordanțe în datele despre brand/ea (2.8).
4. **Ce decide Andreea (rezumat; lista la secț. 10):** D1 axele rubrică/format/tip-sursă/pilon · D2 Reels · D3 Stories · D4 TikTok · D5 public · D6 ritm · D7 KPI · D8 poze reale vs AI · D9 Studio vs recognoscibilitate · D10 denumirile din 03 · D11 numele public al brandului · **D22 cine scrie promptul de imagine și care fișier e sursa «cum arată o postare de-a noastră»**.
5. **Recomandare:** nu se construiește nimic nou înainte de pașii P1–P5 (secț. 9): curățenie mecanică + bloc comun strategic.

---

## 1. Inventarul materialelor verificate

**✔ citit integral · ◐ parțial (ce parte) · ✘ necitit (NEVERIFICAT).** «~rd.» = rânduri.

### 1.1 Sursa adevărului (direcția ei)
| Fișier | Citit | ~rd. | Propunere |
|---|---|---|---|
| `context/abordare-noua/00-CITESTE-ma.md` | ✔ | 11 | PĂSTRĂM; CORECTĂM ca punct de intrare (trimite la blocul comun, ordinea de citire a agenților) |
| `…/01-strategie-de-crestere.md` | ✔ | 64 | PĂSTRĂM (textul ei); statutul din l.3 («Neaprobat ca plan») vs 00 l.5 → D12 |
| `…/02-rubrici-editoriale.md` | ✔ | 49 | PĂSTRĂM (verbatim; definițiile NU se ating) |
| `…/03-directie-vizuala-pe-rubrici.md` | ✔ | 19 | PĂSTRĂM; denumiri diferite de 02 → D10 |
| `…/04-identitate-vizuala-recunoastere.md` | ✔ | 7 | PĂSTRĂM |
| `…/05-analiza-de-duminica.md` | ✔ | 11 | PĂSTRĂM |

### 1.2 Sistem (reguli, flux, roluri)
| Fișier | Citit | ~rd. | Propunere |
|---|---|---|---|
| `/CLAUDE.md` | ✔ | 34 | CORECTĂM: rutarea pe cuvânt = format (nu cere rubrica); lipsește Studio; ordinea de citire diferă de `content_agent/CLAUDE.md` |
| `/README.md` | ✔ | 3 | PĂSTRĂM |
| `content_agent/CLAUDE.md` | ✔ (text primit în context; fără nr. de rând → citez după secțiune) | ~170 rd. foarte lungi; «~40 KB» după Andreea | CORECTĂM structural (secț. 8) |
| `content_agent/GRESELI-CARE-NU-SE-REPETA.md` | ✔ | 30 | PĂSTRĂM nucleul; CORECTĂM pct. 11, 12, 22 |
| `content_agent/REGULI-COMUNE.md` | ✔ | 43 | CORECTĂM §2, §3 după deciziile ei; §6 → D9 |
| `content_agent/orchestrator.md` | ✔ | 54 | CORECTĂM: l.35 (Studio «nu pornești până nu aprobă arhitectura»), pas «Rubrică» în rutare |
| `content_agent/unelte.md` | ✔ | 28 | CORECTĂM l.14 (poza reală cu produse nu se postează) vs 01 §7 |
| `content_agent/verificare.md` | ✔ | 227 | CORECTĂM: l.177, l.164, l.159; §3b → în fișa auditorului |
| `content_agent/STARE.md` | ◐ (rd. 1–80 din ~170+) | – | CORECTĂM structura; ARHIVĂM istoricul de la l.19 în jos |
| `context/preferinte.md` | ◐ (rd. 700–779 + grep-uri) | ≥779 | PĂSTRĂM jurnal; arhivare lunară → D13 |

### 1.3 Brand, public, strategie, vizual (context)
| Fișier | Citit | ~rd. | Propunere |
|---|---|---|---|
| `context/instagram_brand_strategy_profile.md` | ✔ | 69 | CORECTĂM (la cererea ei): §1 subiecte, §2 public, §3 KPI, §8 Reels/Stories/tipuri |
| `context/brand.md` | ✔ | 82 | CORECTĂM: l.19 (stil «nu fix»), l.54–74 (cifre/bio/Repere) |
| `context/audience.md` | ✔ | 36 | CORECTĂM: cifre (l.11–19), public (l.23) |
| `context/content_strategy.md` | ✔ | 182 | CORECTĂM (piloni l.104, ritm l.11, Reels l.7, plan implicit l.37–48); candidat ÎMBINARE cu 01 în blocul strategic |
| `context/tone_of_voice.md` | ✔ | 100 | CORECTĂM: l.39–41 (istoric al regulilor șterse) |
| `context/identitate_vizuala.md` | ✔ | 75 | CORECTĂM / rescriere **doar la cererea ei** (03 l.3, 04 l.3); l.62 contrazice regula 14.11 |
| `context/reguli_imagini.md` | ✔ | 60 | PĂSTRĂM; CORECTĂM §1 l.11 după D8 |
| `context/plan_continut.md` | ✔ | 201 | CORECTĂM bannerele (l.1, 3, 5, 7); ARHIVĂM «PLAN VECHI» (l.91–200) când ea reia |
| `context/limba_romana_beauty.md`, `haine_folosite.md`, `hashtaguri.md` | ✘ | – | PĂSTRĂM provizoriu — **NEVERIFICAT** |

### 1.4 Date despre ea (`knowledge/`, referință)
| Fișier | Citit | Propunere |
|---|---|---|
| `knowledge/profilul_meu.md` | ◐ (rd. 1–60) | CORECTĂM: bio TikTok vechi (l.14), mențiuni de conturi; rezumat → se aliniază la README profil (secț. 2.8) |
| `knowledge/profil_frumusete.md` | ◐ (rd. 1–32, aproape integral) | PĂSTRĂM (date AI marcate ca estimare); delimitare tonuri machiaj vs paletă vizuală (K3) |
| `knowledge/despre_mine.md` | ◐ (rd. 1–50) | PĂSTRĂM; K4 |
| `knowledge/analiza_ten.md` | ◐ (rd. 1–25) | PĂSTRĂM (date măsurate, aprobate de ea) |
| `knowledge/produse_incercate.md` | ◐ (rd. 1–30) | PĂSTRĂM ca date; l.3 «întreabă înainte să scrie» vs GRESELI 5 → CORECTĂM |
| `knowledge/profil/README.md` | ✔ | PĂSTRĂM (captură de date 12.11); K1, K2 |
| `knowledge/` restul (poze, curs, collab, `examples/`) | ✘ | în afara domeniului (poze/curs) sau NEVERIFICAT |

### 1.5 Prompturi
| Fișier | Citit | Propunere |
|---|---|---|
| `prompts/director_marketing.md` | ✔ (158) | CORECTĂM: șablon brief fără «Rubrică»; l.87 «dau note» |
| `prompts/instagram_carousel_prompt.md` | ✔ (168) | CORECTĂM l.66, l.99 |
| `prompts/instagram_photo_prompt.md` | ◐ (rd. 1–60) | CORECTĂM l.39–52 (variație obligatorie) după D22/D9 |
| `prompts/instagram_post_prompt.md` | ◐ (rd. 1–40) | CORECTĂM la fel; restul NEVERIFICAT |
| `prompts/README.md` | ✔ (68) | CORECTĂM: ordinea de citire fără `abordare-noua` |
| `prompts/studio_campanie.md` | ◐ (rd. 1–24 + grep) | CORECTĂM l.73 «max 1/săpt» vs 14.11 «1–2»; D9 |
| `prompts/instagram_reels_prompt.md`, `instagram_stories_prompt.md` | ✘ | **NEVERIFICAT** |

### 1.6 Agenți (`.claude/agents/`, 13) și retrași (5)
| Fișă | Citit | Propunere |
|---|---|---|
| `director-marketing` ✔ (106), `auditor-reguli` ✔ (84), `agent-carusel` ✔ (116), `agent-postare` ✔ (103), `agent-poza` ✔ (102), `agent-stories` ✔ (103), `agent-reels` ✔ (101), `visual-designer` ✔ (45), `creative-director` ✔ (44) | ✔ | CORECTĂM (bloc comun, secț. 7) |
| `verificator-imagini` | ◐ (rd. 1–60) | CORECTĂM: reg. 1 (PASUL 0 vechi) |
| `auditor-copywriting` ◐ (rd. 1–70), `verificator-fapte` ◐ (rd. 1–40) | ◐ | CORECTĂM minor |
| `arbitru`, `research` | ✘ (doar frontmatter) | **NEVERIFICAT** |
| `.claude/agents-retrase/` (5 fișe) | ✘ (doar frontmatter) | ARHIVĂM = deja arhivate; PĂSTRĂM acolo |

### 1.7 Configurări
`.claude/` conține DOAR `agents/` și `agents-retrase/` (Glob). **Nu există** `settings*.json`, hooks, commands, skills, `.gitignore`, `.github`, scripturi în rădăcină.

---

## 2. Problemele

### 2.1 Contradicții (A vs B → varianta în vigoare)
Regula: 00 l.5 «Andreea acum (abordare-noua + preferinte 14.11) › restul»; între două lucruri spuse tot azi câștigă cel mai nou (fără timestamp-uri; ordinea în jurnal).

| Nr | A (direcția ei) | B (sistem vechi) | În vigoare |
|---|---|---|---|
| C1 Public | 01 l.25: «**femei 24–35 ani, din România**» | RC §3 l.20 «FĂRĂ limită de țară și de vârstă»; profil §2 l.15; `audience.md` l.23; `content_strategy.md` l.66; `director-marketing.md` reg. 4 | 01 (14.11 > 22.10); **DECIDE ANDREEA D5** (22.10 nu a fost anulată explicit) |
| C2 Piloni vs rubrici | 01 l.35–39: 5 piloni cu % ; 02: 5 rubrici | `content_strategy.md` l.104 «Educație → Culise → Dovadă → Valori»; `director_marketing.md` șablon «Pilon: [Educatie / Culise-conexiune / Dovada / Valori]»; `verificare.md` §2 | trei seturi fără hartă → **DECIDE D1** |
| C3 Reels | 01 l.42 «**35% Reels**», l.51 «Joi: Reel» | `content_strategy.md` l.7 «decizia ei… nu se readuce»; profil §8 «doar dacă cere ea»; `agent-reels.md` rol; `director-marketing.md` reg. 17 | **DECIDE D2** (STARE l.15 o notează) |
| C4 Stories | 01 l.17 (818 vizualizări Stories), l.51–52 «Stories constant», l.56 | RC §2 «Fără Story Instagram»; `CLAUDE.md` «Platforme»; profil §8 «nu fac parte principală»; `brand.md` l.74; `agent-stories.md` reg. 1, 16 | 01 conform 00 l.5; inversează o decizie de platformă → **DECIDE D3** |
| C5 Platforme | 01 = doar Instagram (TikTok 0 apariții) | RC §2, CLAUDE.md, toate prompturile: «TikTok + Instagram»; livrare TikTok în fiecare fișă. Datele din `knowledge/profil/README.md` l.14 arată TikTok 10,1K vizualizări/28 zile (față de IG 4,1K, 01 l.14) | **DECIDE D4** |
| C6 Ritm | 01 l.52 «**4 postări/săpt**»; l.64 «mai multe postări ≠ mai multă creștere» | `content_strategy.md` l.11 «7/săpt»; `director-marketing.md` reg. 16 | 01 → **DECIDE D6** (inclusiv ora 14–16 din `plan_continut.md` l.13, nepomenită în 01–05) |
| C7 KPI | 01 l.55, l.59: prioritate vizualizări de la non-urmăritori; țintă 4.000–6.000 vizualizări/30 zile | profil §3 l.22: «vizualizări și retenție = context»; `director_marketing.md` 3b «succesul = încrederea, nu vanitatea»; țintă ≥100 persoane/3 luni | **DECIDE D7** |
| C8 Fotografii reale | 01 l.48 «fotografii reale cu produsele, swatch-uri, texturi, aplicarea…» | `reguli_imagini.md` l.11 «Andreea nu face poze noi»; `unelte.md` l.14; `identitate_vizuala.md` l.51–54 «Toate imaginile = prompturi ChatGPT»; «poza reală nu se propune ca rezervă» | 01; dar echipa nu poate face fotografii (regulă imposibilă pentru agenți) → **DECIDE D8** |
| C9 Chip AI | 01 l.47 «nu mai folosim aproape exclusiv același chip generat AI» | profil §7 l.46 «imaginile AI cu fața ei rămân în strategie»; `agent-poza` reg. 19; `identitate_vizuala` reg. 7 | parțial compatibile → D8 |
| C10 «Dau note» | 01 l.35 «Am dat 2/10 acestui iluminator»; 02 l.19 «Nota mea după testare» | `plan_continut.md` l.13 «reels și «dau note» nu se propun»; `director_marketing.md` l.86–87; `director-marketing.md` reg. 17 | 01/02; CORECTĂM regula veche |
| C11 Review negativ | 01 l.35 «Produse scumpe care m-au dezamăgit», «Ce produse nu aș mai cumpăra» | `verificare.md` l.56 și `tone_of_voice.md` l.98 «poziție, nu atac (fără atac la mărci)» | posibil compatibile; limita nu e scrisă → **D15** |
| C12 Paleta | 03 l.13–18: antracit, ivory, gri rece, roz pudrat, teracotă; «nu toate roz» | `identitate_vizuala.md` l.44–48 (nude/roz pudrat/piersică, text alb cald sau maro-roșcat, accent terracotta); `reguli_imagini.md` l.22 (șablon cu «maro-roșcat închis»); `agent-poza` reg. 20 «paleta de bază crem/neutru» | 03 «de testat» → coexistă; **D16** |
| C13 Studio vs recognoscibilitate | 04 l.7 | `studio_campanie.md` l.10 (vizual propriu); profil §7 l.44; `identitate_vizuala.md` l.27; «Pink Luxury» | **D9** |
| C14 Frecvență Studio | `preferinte.md` l.709 «1–2/săpt (de scris în `studio_campanie.md` și `CLAUDE.md`)» | `studio_campanie.md` l.73, tabelul Loc unic din CLAUDE.md, `orchestrator.md` l.40 «max 1» | `preferinte` (mai nou), nescris; planul e pe pauză → **D17** |
| C15 Pauză | `preferinte.md` l.744; `plan_continut.md` l.1, 3 | `CLAUDE.md` «Calendar/plan: pauza SCOASĂ»; `director_marketing.md` l.77; `content_strategy.md` l.37–48; `plan_continut.md` l.5 «PLAN ACTIV din Lu 16.11», l.7 «PLAN ACTIV Mi 11–Ma 17» | pauză; STARE l.9 încă planifică Mi 18.11 → **D17** |
| C16 Prioritate la conflict | 00 l.5: abordare-noua › «profilul strategic și celelalte»; fără confirmare per diferență | `CLAUDE.md` «Prioritate la conflict»: Andreea › **profil** › …; «orice conflict real se anunță, nu se alege pe tăcute»; `auditor-reguli` reg. 6; fiecare fișă | 00 (mai nou); lanțul vechi rămâne în fișe → un singur loc (bloc comun) |
| C17 Ordinea de citire | `/CLAUDE.md` l.8: 00 → STARE → … | `content_agent/CLAUDE.md` banner; GRESELI l.5; `STARE.md` l.1; 13 fișe «citește întâi GRESELI, RC, fișa» | subagenții nu citesc `/CLAUDE.md` → 00 nu ajunge la ei (problema nr. 1) |
| C18 Tip vs rubrică | 00 l.7 rubricile NU sunt tipuri; educațional în orice rubrică (02 l.49) | `CLAUDE.md` Pasul 0: TIPUL decide sursele; EDUCAȚIONAL fără notele ei | **D1** |
| C19 X vs Y | 02 Face-Off «invităm oamenii să aleagă»; 01 Comparații | `CLAUDE.md` pct. 6 «X vs Y» = EDUCAȚIONAL fără părerile ei | **D1** |
| C20 Comentarii | 01 l.56 «comentarii autentice pe conturi relevante», «Story-uri interactive»; 02 The Beauty Club | `preferinte.md` l.711 «Hai să las-o asta cu comentarii. Nu am timp» | **D18** (timestamp lipsă) |
| C21 Întrebarea | `preferinte.md` l.735: regula «o singură întrebare, fără reluare» ȘTEARSĂ | `instagram_carousel_prompt.md` l.66 «intrebarea nu se reia»; `auditor-copywriting.md` pct. 5(d) «și că nu se reia» | șters → CORECTĂM 2 locuri |
| C22 Postări personale non-beauty | `brand.md` l.23 + `profilul_meu.md` l.15 «Beauty + drumuri + gânduri» (cont personal, călătorii) | 01 §1 «publicație de beauty»; 02 Diaries = momente personale beauty; niciun loc pentru non-beauty | **D21** |

### 2.2 Rubrici confundate cu formate (rubrica = CE; formatul = CUM; întâi rubrica, apoi formatul)
| Loc exact | Confuzia | Corectură propusă (formulare; definițiile rubricilor NU se ating) |
|---|---|---|
| `content_agent/CLAUDE.md` «Ce faci»: «Cinci tipuri de continut, fiecare cu propriul agent» + tabel | formatele numite «tipuri de conținut» | «Cinci **formate**»; deasupra: «întâi rubrica (02), apoi formatul» |
| `/CLAUDE.md` l.28–29 (rutare pe cuvânt) | rutează pe format (corect), dar nu cere rubrica | rutare pe format; «rubrica din brief» |
| profil §8 «Tipuri de conținut» | listă mixtă: formate, rubrici, tip-sursă, subiecte | trei liste separate la rescriere |
| `director_marketing.md` șablon brief (`BRIEF #[N] — [tip] — [idee]`, «Pilon», «Tip: creștere/brand», `TIP DE CONȚINUT`) | «tip» = format; nu are «Rubrică» | câmpuri: **Rubrică** · **Format** · Tip-sursă (+ Pilon/obiectiv după D1) |
| `plan_continut.md` coloane «Tip», «Pilon / funcție» | nicio coloană «Rubrică» | la reluarea planului |
| fișele `agent-carusel` (l.100) și `agent-reels` (l.87): «tip: carusel/reel, categoria din content_strategy» pentru rândul din `log` (trimite la outputs/log.md) | «tip» = format; «categorie» = a 6-a axă | coloane Rubrică · Format · Tip-sursă |
| `studio_campanie.md` l.10 «Tip NOU de conținut: STUDIO» | al patrulea tip-sursă care e de fapt o serie | D1/D9 |
| 01 §6 (textul ei) | amestecă format cu tip | NU se atinge; notat în blocul comun |

**Axe în sistem:** (a) rubrică · (b) format · (c) tip-sursă EXPERIENȚĂ/EDUCAȚIONAL/MIXT/STUDIO · (d) tip-obiectiv creștere/brand · (e) pilon (vechi + 5 din 01) · (f) categorie (`content_strategy.md` l.75–102). **Așezarea lor = DECIDE D1.**

### 2.3 Denumiri diferite pentru același concept → DECIDE D10
| 02 (verbatim) | 03 (verbatim) | Alte |
|---|---|---|
| 02 The Honest Verdict | «**Honest Reviews**» (l.7) | 01: «Review-uri sincere» |
| 03 Beauty Face-Off | «**Comparisons**» (l.9) | 01: «Comparații și teste» |
| 05 The Beauty Club | «**Community**» (l.11) | 01: «comunitate» |
| 04 Beauty Diaries | *(fără stil în 03)* | – |
| 01 Beauty Stories | «Beauty Stories» | – |
Numerotarea «01–05» există și la rubrici (02) și la piloni (01), cu sensuri diferite. Nu redenumesc nimic.

### 2.4 Reguli învechite sau anulate care mai apar ca valabile
| Nr | Regula | Loc | De ce |
|---|---|---|---|
| S1 | «la EDUCAȚIONAL imaginile sunt generice, fără marcă» | `identitate_vizuala.md` l.62; `verificare.md` l.177; `agent-carusel` reg. 26; `agent-postare` reg. 20; `agent-poza` reg. 23; `agent-stories` reg. 21; `agent-reels` reg. 16; `instagram_carousel_prompt.md` l.99; **`verificator-imagini.md` reg. 1 (PASUL 0: «imaginile sunt generice, fără marcă… nu compari cu poze reale»)** | înlocuită 14.11 (`preferinte.md` l.726); scrisă doar în `reguli_imagini.md` §5b → **9 locuri** contrazic |
| S2 | «Pauza SCOASĂ» | `CLAUDE.md`; `director_marketing.md` l.77 | planul e pe pauză |
| S3 | «întrebarea nu se reia» | `instagram_carousel_prompt.md` l.66; `auditor-copywriting.md` 5(d) | șters 14.11 |
| S4 | «Fără Story» | RC §2; CLAUDE.md; `brand.md` l.74 | 01 (D3) |
| S5 | piloni vechi ca axă de funcție | `content_strategy.md` l.103–104 | D1 |
| S6 | «7 postări/săpt» | `content_strategy.md` l.11 | D6 |
| S7 | ora 14–16, personale doar Sa/Du | `plan_continut.md` l.13; `content_strategy.md` l.16 | din planul pe pauză |
| S8 | «iei următorul item din plan» fără mențiunea pauzei | `content_strategy.md` l.37–48 | agenții care citesc doar acest fișier ignoră pauza |
| S9 | Studio «nu pornești până nu aprobă arhitectura» | `orchestrator.md` l.35; `studio_campanie.md` l.73 | trimite la outputs/studio/ (Studio 1 apare în STARE l.9 ca în lucru) |
| S10 | regulă «fără proveniență confirmată» | `auditor-copywriting.md` pct. 11, 20 | D14 |
| S11 | «păstrând stilul Glow Diary» | `verificare.md` l.159 | țintă nedefinită |
| S12 | «contul s-a mutat recent pe nișa beauty» | `audience.md` l.5; `content_strategy.md` l.5 | snapshot septembrie |
| S13 | frază necompletată | `verificare.md` l.164 | text lipsă (D14) |

### 2.5 Dubluri și «loc unic» încălcat
| Nr | Regula | Locuri | Loc unic propus |
|---|---|---|---|
| D-1 | Pasul 0 / Fișa de surse | `CLAUDE.md` pct. 1–7; GRESELI 17; `verificare.md` §0; 4 prompturi; 5 fișe executant; 2 fișe verificator — ≥12 | REGULI-PROCES |
| D-2 | Dezvoltare / ce nu se inventează / experiență propusă | RC §1 (declarat loc unic); `CLAUDE.md`; GRESELI 6, 16; `verificare.md` l.16, 32; `tone_of_voice.md` l.25; profil §9; `content_strategy.md` ×5; `brand.md` ×2; 6 fișe — ≥15 | RC §1 |
| D-3 | Blocul «PLATFORME» | RC §2; `CLAUDE.md`; `verificare.md` l.11; `unelte.md`; 3+ prompturi; fișe | RC §2 |
| D-4 | «Terminologia (Andreea, 25.10)» | RC §5 + 5 copii identice în fișe | RC §5 |
| D-5 | Fluxul simplu | `CLAUDE.md` (paragraf ~600 cuvinte), GRESELI 11–12, `orchestrator.md` 2/3c/3d, 5 fișe §5 — ≥9 | `orchestrator.md` |
| D-6 | Limita de runde / BLOCANT / arbitru | `CLAUDE.md` ×2, GRESELI 11, `orchestrator.md` 3d, `arbitru.md` | `arbitru.md` + definiția BLOCANT |
| D-7 | Produse reale la educațional | 10 locuri | `reguli_imagini.md` §5b |
| D-8 | Caption/întrebare/hashtag/emoji | `tone_of_voice.md` + `verificare.md` ×3, GRESELI 22, 4 fișe | `tone_of_voice.md` |
| D-9 | Ordinea de citire | `/CLAUDE.md`, `content_agent/CLAUDE.md`, `prompts/README.md`, 6 prompturi, 13 fișe | bloc comun |

### 2.6 Trimiteri rupte și stări învechite
* Căi din `outputs/…` citate de documentele de sistem: **«trimite la outputs/…»**, neverificate și nenumărate (cerința ei). Căile din afara `outputs/` verificate prin Glob: toate există (`knowledge/poze/profil-tiktok-2026-09-29.jpg`, `knowledge/poze/personal/chatgpt-cum-ma-vezi-12-intrebari.png`, `knowledge/poze/statistici/*`, `knowledge/examples/…` citat de `studio_campanie.md` l.3 și `visual-designer`). **0 căi moarte în sistemul activ** (în afara `outputs/`).
* În jurnal (`preferinte.md` l.730) trimiteri la fișiere șterse 14.11 (istoric; intenționat).
* **T1** `CLAUDE.md` «Structura proiectului» nu conține `context/abordare-noua/`, `STARE.md`, `knowledge/profil/`, `.claude/agents-retrase/`. **T2** `CLAUDE.md` descrie `outputs/…` (dosare) fără a mai fi o hartă a sistemului activ (nu verific conținutul). **T3** `director_marketing.md` l.59 / `director-marketing.md` reg. 8 cer «perioada de referință» dintr-un raport din 06.10 (trimite la outputs/rapoarte/…); 01 §2–3 + `knowledge/profil/README.md` sunt acum punctul de plecare. **T4** `orchestrator.md` «Ședința scrisă (retro)» — proces cerut; nu verific dacă se aplică (outputs). **T5** fișele citesc «secțiunile din CLAUDE.md» după titluri exacte (ex. «## Reguli de continut (obligatoriu, pentru toti agentii)») → orice restructurare a `CLAUDE.md` le rupe pe toate 13. **T6** `studio_campanie.md` l.3 depinde de un fișier din `knowledge/examples/` (dacă se mută, se rupe). **T7** `prompts/README.md` nu menționează Studio sau `abordare-noua/`. **T8** `unelte.md` l.17 trimite la unelte MCP care nu apar în frontmatter (corect: le folosește orchestratorul).

### 2.7 Roluri suprapuse și responsabilități neclare
1. **Cine atribuie rubrica unei idei?** Nicio fișă/prompt nu spune (director? brief? orchestrator?).
2. **Citire «cu ochi proaspăt» ×3:** orchestrator (`CLAUDE.md`), `auditor-copywriting` Partea A, `verificator-fapte` (coerență).
3. **`auditor-copywriting` Partea B vs `auditor-reguli`** (pct. 13/15 «fișiere vechi sau contradictorii» e sarcina celui de-al doilea).
4. **Cine scrie promptul de imagine:** `agent-poza` (poză singură), `agent-postare` reg. 19 (promptul postării, deși există `agent-poza`), `agent-carusel` (carusel; fișa îl numește «director de creație… text și vizual»), `visual-designer` (Studio; «singurul care scrie prompturile de imagine la Studio», l.11) → **patru scriitori de prompturi, trei seturi de reguli** (`instagram_photo_prompt.md`, `instagram_carousel_prompt.md` «Reguli pentru prompturile de imagine», `studio_campanie.md`) + `reguli_imagini.md` §2B. → **D22**.
5. **`director-marketing` vs `creative-director`:** alegerea hook-ului (flux normal) vs a copertei (Studio); ambii «aleg idei» (delimitat doar în `studio_campanie.md`).
6. **Analiza de duminică:** proprietar = directorul (`director_marketing.md` l.65–66), dar fișa lui (reg. 1–9) și `orchestrator.md` nu o menționează; cine cere capturile e scris doar în prompt.
7. **Educaționalul «în orice rubrică»:** fără proprietar.

### 2.8 Date despre brand/despre ea: valabilitate (nu le rescriu)
| Nr | Dată | Locuri | Constatare |
|---|---|---|---|
| K1 | Bio Instagram | `brand.md` l.64–67 «Fără colaborări plătite… 📩 PR: DM»; `knowledge/profil/README.md` l.10 (captură 12.11, mai nouă): «Fără sponsorizări, doar păreri reale / 👇 Notele complete pe Glow Diary» (fără linia PR); bio TikTok: `profilul_meu.md` l.14 «Machiaj, drumuri și gânduri…», `brand.md` l.72–73, README l.21 «Machiaj testat pe bune, fără sponsorizări» | 3 versiuni de bio TikTok, 2 de bio IG → **D19** (care e actuală; `brand.md` pare depășit) |
| K2 | Cifre | `brand.md` l.54 (850, 19 postări, 29.09); `audience.md` l.11 (850, 84,7%); README (842, 46 postări, 12.11); 01 (840, 48, 83,8%); TikTok 914 (`brand.md`) vs 922 (README) | toate datate; tabel unic cu dată + sursă (01 §2–3 = ultimul) |
| K3 | Tonuri | `profil_frumusete.md` l.23 + `profilul_meu.md` l.36: ea preferă nuanțe RECI (Vară Soft), «paleta caldă din Makeup DNA nu se folosește»; profil §7 «warm nude, peach, terracotta»; `identitate_vizuala.md` «accent terracotta»; 03 «teracotă» | tonuri de MACHIAJ (pe fața ei) vs paletă VIZUALĂ (postare) nu sunt delimitate nicăieri → **D16** |
| K4 | Cont personal | `profilul_meu.md` l.15, `despre_mine.md`: «Beauty + drumuri + gânduri» | vezi C22 / D21 |
| K5 | `produse_incercate.md` l.3 «dacă lipsește ceva, întreabă înainte să scrie» | vs GRESELI 5 (fără întrebări de fapt) | stale → CORECTĂM |
Notă: 01 tratează doar Instagram; datele ei din `knowledge/profil/README.md` arată TikTok cu mai multă acoperire (922 urmăritori, 10,1K vizualizări/28 zile) → relevant pentru D4.

### 2.9 Configurări
* Nu există `settings*.json`, hooks, commands, skills. Interdicțiile («auditorul nu modifică», «nu atingi outputs/») sunt doar text.
* `tools:` — `auditor-reguli`, `auditor-copywriting`, `verificator-*`, `arbitru`: `Read, Write, Glob, Grep` (Write pe orice cale). `director-marketing` și executanții: + `Edit`. Doar `research`: `WebSearch, WebFetch`.
* `description:` foarte lungi la `auditor-copywriting`, `arbitru` (rutare automată); `auditor-reguli` nu menționează `abordare-noua/`.

### 2.10 Încadrare propusă (doar din `context/plan_continut.md`; NU se mută nimic; DECIDE D1 la reluarea planului)
| Item (plan_continut) | Încadrare propusă | Observație |
|---|---|---|
| Lu 09 Blush guide (l.165) | 03 Beauty Face-Off | exemplul ei «Cream vs Powder»; EDUCAȚIONAL |
| Lu 16 Fond vs BB/CC (l.47) | 03 Beauty Face-Off | EDUCAȚIONAL |
| Ma 17 «Merită banii sau doar ambalajul?» (l.48) | 02 The Honest Verdict | «Merită sau nu prețul?» |
| Ma 10 «Rutina pe zone: ochi»; Vi 13 «Rutina de dimineață»; Du 15 haul (l.34, 44–46) | 04 Beauty Diaries | |
| Sa 14 «Am întrebat ChatGPT cum mă vede» (l.45) | 04 Diaries sau 05 Club | ambiguu |
| Mi 04/Jo 05 postarea-întrebare skincare (l.141) | 05 The Beauty Club | |
| Jo 12 setting vs fixing (l.43) | 03 Face-Off? | neclar (cuvinte, nu produse) |
| Studio 1 (STARE l.9) | 01 Beauty Stories | |
| Subiecte din profil §1: «calendare și box-uri» | fără rubrică; 01 l.64 «nu transforma pagina într-un catalog» | **D20** |
Briefurile și `idei_in_asteptare.md` (outputs): neauditate, cf. cerinței.

### 2.11 Greoi pentru agenți
* `content_agent/CLAUDE.md` ~40 KB (după ea; ~170 rânduri, multe >1.500 caractere) amestecă rutare, Pasul 0, prioritate, protocol, tabel Loc unic (28 rânduri), flux, ACTION, structura proiectului. Îl citesc integral doar orchestratorul și `auditor-reguli`.
* Un executant citește înainte să scrie ≈1.100+ rânduri (GRESELI 30 + RC 43 + fișă ~100 + 2 secțiuni CLAUDE + profil 69 + prompt ~160 + tone 100 + reguli_imagini 60 + identitate 75 + content_strategy 182 + brand 82 + audience 36 + 9 secțiuni din verificare ~150 + log), **fără nicio linie din `abordare-noua/`**.
* Comprimabil fără pierdere: «Terminologia» ×5, «PLATFORME» ×6, banner «Ordinea citirii» ×4, istoricul regulilor șterse (`tone_of_voice.md` l.39–41), cele 11 puncte din `verificare.md` §3b (→ fișa auditorului).

### 2.12 Cum creăm vizualul (audit explicit)
Fișiere: `reguli_imagini.md`, `identitate_vizuala.md`, `abordare-noua/03` și `04`, `prompts/instagram_photo_prompt.md`, `instagram_carousel_prompt.md`, `studio_campanie.md`, fișele `agent-poza`, `agent-carusel`, `agent-postare`, `visual-designer`, `creative-director`, `verificator-imagini`, `brand.md` l.19.

| Nr | Constatare | Locuri (A vs B) | În vigoare / DECIDE |
|---|---|---|---|
| V1 | **Nu există sursă unică pentru «cum arată o postare de-a noastră».** Patru filozofii: *variază* (photo prompt l.39–52 «nu ai un șablon fix», `agent-poza` reg. 10–11, `identitate_vizuala` reg. 3 «compoziție diferită pe fiecare slide»), *flexibil* (`brand.md` l.19 «nu un stil fix… paleta flexibilă»), *recognoscibil* (04 l.7), *campanie propriu* (Studio) | `identitate_vizuala.md` e numit sursa regulilor vizuale, dar conține «directie, nu paleta obligatorie» (l.39); `reguli_imagini.md` e sursa unică doar pentru METODĂ (nu pentru look) | 04 câștigă conform 00 l.5; **BLOCANT D9/D22** — fișierul-sursă al «looks» trebuie desemnat |
| V2 | Educațional + produse reale | S1: 9 locuri (inclusiv `verificator-imagini` reg. 1) | `reguli_imagini.md` §5b (14.11) |
| V3 | Cine scrie promptul de imagine | patru scriitori (secț. 2.7 pct. 4) | **D22** |
| V4 | Paletă | `identitate_vizuala` (nude/roz/piersică + terracotta) vs `agent-poza` reg. 20 (crem/neutru) vs 03 (antracit/ivory/gri rece/roz pudrat/teracotă) vs `reguli_imagini` l.22 (text maro-roșcat) vs K3 (tonuri reci ale ei pentru machiaj) | 03 de testat; **D16** |
| V5 | Compoziție diferită vs recognoscibilitate | `identitate_vizuala` reg. 3; `agent-carusel` reg. 23; `verificare.md` §3 «compoziții diferite» vs 04 | **D16** |
| V6 | «Fundal curat, verdict vizibil» (03, Honest Reviews) și «text puțin» (Community) vs regula de bază `identitate_vizuala.md` l.12–13 («fără slide-uri cu doar iconițe și text pe fundal simplu») și GRESELI 7 / `identitate_vizuala` reg. 4 («fără limită de cuvinte»; text = țintă de o treime, nu limită) | contradicție de stil | **D16** |
| V7 | «Fotografie cinematică» (03, Beauty Stories) vs `identitate_vizuala` reg. 5 «lumină naturală, nu aspect de reclamă»; Studio: «Pink Luxury», «Cinematic Product Photography» (brief, citat în `studio_campanie`) | | **D9** |
| V8 | Chip AI vs fotografii reale (C8, C9); metoda poza-reală-ca-referință (`reguli_imagini` §2B: «Păstrează EXACT… Schimbă DOAR fundalul») nu acoperă swatch-uri/aplicare (01 §7) | `reguli_imagini` §1; `unelte.md` l.14–15 | **D8** |
| V9 | Mâini: `agent-carusel` reg. 27 «fără mâini în cadru» (față) vs 01 «aplicarea produselor», «swatch-uri» | compatibile doar fără față | notat la D8 |
| V10 | Text pe imagini, ș/ț, verificare mărită: GRESELI 23, `reguli_imagini` §5, `verificator-imagini` reg. 8, `visual-designer` checklist, `agent-carusel` | consistente (loc unic `reguli_imagini` §5) | ✓ |
| V11 | Excepția Studio: fără mențiuni AI, poza ei ca referință (`reguli_imagini` §6, `studio_campanie`, `visual-designer` reg. 7) | consistente între ele | ✓; conflictul rămâne C13/D9 |
| V12 | `visual-designer` reg. 6: «nu repeți estetica, paleta sau compoziția postării Studio anterioare» | opus lui 04 (în cadrul seriei Studio) | D9 |
| V13 | `verificator-imagini`: nu verifică recognoscibilitatea/paleta/stilul rubricii; reg. 1 PASUL 0 vechi; reg. 12 «produsele din imagini sunt produsele ei reale» (la EDUCAȚIONAL reg. 1 spune opusul, în același fișier) | contradicție internă | CORECTĂM |
| V14 | Etalon de portret: `identitate_vizuala` l.31 și `agent-poza` reg. 16 trimit la `knowledge/examples/good_posts.md` | NEVERIFICAT (examples în afara domeniului) | – |

**Sursa unică propusă pentru «cum arată o postare de-a noastră»:** nu desemnez eu. Variante pentru ea: (1) `identitate_vizuala.md` rescris pe 03/04 (recognoscibilitate + paleta ei + direcția pe rubrici) cu `reguli_imagini.md` doar pentru metodă; (2) un fișier nou `context/abordare-noua/…` cu principiul 04 + paleta 03. Vezi D22.

---

## 3. Contradicții dintre agenți (și dintre agenți și direcția nouă)
1. Doar `director-marketing` citește `abordare-noua/`; ceilalți 12 lucrează pe public «fără limită», piloni vechi, TikTok+IG, Reels rare, fără Story, 7 postări/săpt.
2. Director ↔ `agent-stories` (reg. 1–3, 16 vs 01 Stories constante); Director ↔ `agent-reels` (35% vs «rare, nu se readuce»).
3. `auditor-reguli` reg. 6 («profilul câștigă», BLOCANT) vs 00 l.5.
4. `auditor-copywriting` Partea B pe GRESELI/RC vechi → va marca ✗ ce urmează direcția nouă.
5. Executanți + `verificator-imagini` (produse reale doar EXPERIENȚĂ/MIXT) vs `reguli_imagini` §5b.
6. `agent-poza`/photo prompt («variază real») + `visual-designer` reg. 6 («nu repeți estetica») vs 04 (recognoscibilitate).
7. Patru scriitori de prompturi de imagine (secț. 2.7 pct. 4).
8. `arbitru`, `research`: **NEVERIFICAT**.

---

## 4. De PĂSTRAT
`abordare-noua/00–05` (verbatim); nucleul GRESELI 1–10, 13–21, 23–24; RC §1, §4, §5; `reguli_imagini.md` §2B–§5b (metoda, verificarea mărită, regula 14.11); locul întrebării din `tone_of_voice.md`; `verificare.md` §0, §1, §5b–§6 (cu ajustările 2.4); fluxul scurt executant → director → `verificator-fapte` → `auditor-copywriting` → Andreea → `verificator-imagini`; `arbitru`; structura 1–6 a fișelor; datele măsurate din `analiza_ten.md`, `profil_frumusete.md` (marcate ca estimare), `knowledge/profil/README.md`.

## 5. De CORECTAT
1. S1: o singură regulă în `reguli_imagini.md` §5b, trimitere în 9 locuri. 2. Bannerele `plan_continut.md`. 3. `CLAUDE.md` «Calendar/plan» + «Structura». 4. «Cinci tipuri» → «formate»; câmp Rubrică. 5. Regula întrebării (2 locuri) + curățarea `tone_of_voice.md` l.39–41. 6. «Dau note» (3 locuri). 7. `unelte.md` l.14; `reguli_imagini.md` l.11; `identitate_vizuala.md` l.51–54 (după D8). 8. `content_strategy.md` (piloni, ritm, Reels, plan implicit). 9. Profil §1, 2, 3, 8. 10. `brand.md`/`audience.md`: cifre/bio (K1, K2), l.19 (V1). 11. `verificare.md` l.159, 164, §3b. 12. `orchestrator.md` l.35 + pas «Rubrică». 13. `STARE.md` titlu dublu. 14. `auditor-reguli` reg. 6. 15. `produse_incercate.md` l.3 (K5). 16. `verificator-imagini` reg. 1. 17. `profilul_meu.md` l.14 (bio).

## 6. De ARHIVĂM (mutare, cu aprobare per fișier)
| Ce | Unde | Motiv |
|---|---|---|
| `STARE.md` de la l.19 («Istoric») în jos | folder de arhivă propus (D13) | jurnal, nu stare |
| `plan_continut.md` secțiunile «PLAN ACTIV Mi 11–Ma 17» și «PLAN VECHI» (l.7–200) | când ea reia planul | planul e pe pauză |
| `context/preferinte.md` | arhive lunare; ultimele 30 de zile rămân | ≥779 rânduri (D13) |
| `.claude/agents-retrase/` | deja arhivate | ✓ |

## 6b. De ELIMINĂM (text duplicat/contradictoriu; nu fișiere; după aprobare)
Copiile D-1…D-9; cele 5 copii «Terminologia»; istoricul regulilor șterse din text activ (`tone_of_voice.md` l.39–41, GRESELI 22); reguli fără proveniență (S10, S13) **după D14**. **Niciun fișier propus pentru ELIMINARE.**

---

## 7. Modificări propuse pe agent

**Bloc comun (sursă unică, ≤40 rânduri): `context/STRATEGIE-COMUNA.md`**, la care trimit toate cele 13 fișe cu o linie. Conținut (doar din ce a spus ea; restul «DECIDE»): (1) poziționare «Beauty fără filtru. Testez machiaje și skincare și spun sincer ce merită» (01 §1); (2) public (după D5); (3) cele 5 rubrici: trimitere verbatim la 02, fără parafrază; (4) «rubrica = CE, formatul = CUM; întâi rubrica, apoi formatul; un carusel nu e rubrică; educaționalul poate intra în orice rubrică»; (5) identitate: recognoscibilitate (04), paleta de testat și direcția pe rubrici (03), **fișierul-sursă al «cum arată o postare de-a noastră»** (D22); (6) analiza de duminică (05); (7) platforme/ritm (după D3, D4, D6); (8) ordinea la conflict (00 l.5); (9) ordinea de citire.

**Tabel:** ✓ = fișa conține · ✗ = absent (grep/citire) · N = NEVERIFICAT

| Agent | Poziționare | 5 rubrici | Rubrici ≠ formate | Identitate recognoscibilă / paletă / direcție pe rubrici | Copywriting | Responsabilități | Dublează | Modificări propuse |
|---|---|---|---|---|---|---|---|---|
| director-marketing | ✗ | parțial: citește folderul (l.63); șablonul nu are «Rubrică» | ✗ | ✗ | ✓ | ✓ | cu `creative-director` («aleg idei») | câmpuri Rubrică/Format/Tip-sursă; analiza de duminică în responsabilități; reg. 17; bloc comun |
| agent-postare | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | scrie promptul de poză (reg. 19) = zona `agent-poza` | rubrica din brief; S1; D22 |
| agent-carusel | ✗ | ✗ | ✗ | ✗ (reg. 23 «compoziții diferite») | ✓ | ✓ | «director de creație… text și vizual» = zona `visual-designer` | idem; l.100 coloane |
| agent-poza | ✗ | ✗ | ✗ | ✗ (reg. 10–11 «variază real»; reg. 20 «crem/neutru») | ✓ | ✓ | cu postare | idem; reg. 10–11, 20 după D9/D16 |
| agent-reels | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | – | D2 |
| agent-stories | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | – | D3 (reg. 1–3, 16) |
| visual-designer | ✗ | ✗ | ✗ | ✗ (reg. 6 «nu repeți estetica»; fără recognoscibilitate) | ✓ (text exact) | ✓ (Studio) | cu `agent-carusel`/`agent-poza` la prompturi | D9, D22 |
| creative-director | ✗ | ✗ | ✗ («Tip NOU: STUDIO») | ✗ | ✓ | ✓ | cu director la «idei» | D1, D9 |
| verificator-imagini | ✗ | ✗ | ✗ | ✗ (nu verifică recognoscibilitate/paletă) | – | ✓ | – | reg. 1 PASUL 0 vechi; reg. 12 vs reg. 1 |
| auditor-copywriting | ✗ | ✗ | ✗ | N | ✓ | ✓ | parțial cu `verificator-fapte`, `auditor-reguli` | pct. 5(d); pct. 11/20 (D14) |
| verificator-fapte | ✗ | ✗ | ✗ | N | N | ✓ | parțial | bloc comun |
| auditor-reguli | ✗ | ✗ | ✗ | N | N | ✓ | – | reg. 6; lista de citit + `abordare-noua/` |
| arbitru, research | N | N | N | N | N | N | N | **NEVERIFICAT** (doar frontmatter) |
Verificare prin grep pe toate fișele: `abordare-noua` → doar `director-marketing.md`; numele rubricilor → 0 în `.claude/`; «antracit/ivory/gri rece/teracot» → 0 în `.claude/` și `prompts/`; «fără filtru» → doar `brand.md` și `preferinte.md` (în afara folderului ei).

---

## 8. Structura țintă (propunere)
1. **`/CLAUDE.md`** (≤40 rd.): ce e repo-ul, rutarea pe FORMAT, «rubrica din brief», ordinea de citire unică.
2. **Strategie + identitate editorială (UN loc):** `context/abordare-noua/` (01–05 verbatim) + `context/STRATEGIE-COMUNA.md`; `identitate_vizuala.md` rescris la cererea ei (și desemnat sursa «cum arată o postare de-a noastră», D22); `brand.md`, `audience.md`, `content_strategy.md`, profilul — părțile de strategie absorbite în 01/bloc comun (ÎMBINARE) sau marcate «istoric».
3. **Reguli de proces (UN loc):** `content_agent/REGULI-PROCES.md` = ce rămâne din `CLAUDE.md` + GRESELI + RC, fiecare regulă o dată; `orchestrator.md` = flux; `verificare.md` = checklist; `unelte.md`.
4. **Fișe agenți** ≤40–50 rd.: rol, intrări, ieșiri, o linie către blocul comun și REGULI-PROCES.
5. **Prompturi** = metodă pe FORMAT; **context/** = tone, limba, reguli_imagini (metodă), hashtaguri, haine; **knowledge/** = date despre ea; **outputs/** = în afara sistemului.
6. **Un jurnal:** `preferinte.md` (+ `STARE.md` scurt).
7. **Ordinea de citire:** (1) `STRATEGIE-COMUNA.md` → (2) `REGULI-PROCES.md` (GRESELI) → (3) fișa → (4) prompt de format → (5) context specific rolului.
8. **Unde intră:** *rubricile* — câmp în brief și în rutare + bloc comun (trimitere verbatim la 02); *recognoscibilitatea vizuală* — în fișierul-sursă al looks-ului + test al `verificator-imagini` (D16/D22); *analiza de duminică* — secțiune în `director_marketing.md` (există) + rând în `orchestrator.md`; *educaționalul în orice rubrică* — «Tip-sursă» rămâne câmp separat în brief (D1).

---

## 9. Plan de aplicare (pași separați, aprobabili; ordinea riscului)
| Pas | Ce | Fișiere atinse | Risc |
|---|---|---|---|
| P1 | Curățenie care nu schimbă sensul: banner unic de pauză; `CLAUDE.md` «Calendar/plan» și «Structura» (T1); curăță `tone_of_voice.md` l.39–41; marchează `verificare.md` l.164 «necompletată»; titlu dublu STARE | `plan_continut.md`, `content_agent/CLAUDE.md`, `tone_of_voice.md`, `verificare.md`, `STARE.md` | mic |
| P2 | Arhivări (per fișier, după «da»): STARE istoric; planurile vechi din `plan_continut.md` | `STARE.md`, `plan_continut.md` | mic |
| P3 | Regula 14.11 uniformă (S1): o regulă în `reguli_imagini.md` §5b, trimitere în 9 locuri | `identitate_vizuala.md`, `verificare.md`, 5 fișe, `verificator-imagini.md`, `instagram_carousel_prompt.md` | mic (decizia e a ei) |
| P4 | Regula întrebării (S3) + «dau note» (C10) + K5 aliniate | `instagram_carousel_prompt.md`, `auditor-copywriting.md`, `director_marketing.md`, `director-marketing.md`, `plan_continut.md`, `produse_incercate.md` | mic |
| P5 | `STRATEGIE-COMUNA.md` + o linie în 13 fișe + `prompts/README.md` + ordinea de citire din `/CLAUDE.md`, `CLAUDE.md`, GRESELI | fișier nou + 13 fișe + 4 bannere | mediu |
| P6 | Rubrica ca axă (șablon brief, rutare, plan) — **după D1** | `director_marketing.md`, `director-marketing.md`, `CLAUDE.md`, `/CLAUDE.md`, `plan_continut.md`, `orchestrator.md` | mediu |
| P7 | Hotărârile strategice **după D2–D8, D11, D19**: public, platforme, ritm, KPI, imagini, bio/cifre | profil, RC §2–3, `content_strategy.md`, `brand.md`, `audience.md`, `profilul_meu.md`, `unelte.md`, `reguli_imagini.md`, fișele afectate | mare |
| P8 | Cum creăm vizualul — **la cererea ei, după D9/D16/D22**: sursa unică a looks-ului, paleta, compoziția, cine scrie prompturile | `identitate_vizuala.md`, `reguli_imagini.md`, `brand.md` l.19, `instagram_photo_prompt.md`, `studio_campanie.md`, `agent-poza`, `agent-carusel`, `agent-postare`, `visual-designer`, `creative-director`, `verificator-imagini` | mare |
| P9 | Restructurare `CLAUDE.md` → `REGULI-PROCES.md` (T5) | `CLAUDE.md`, GRESELI, RC, toate fișele | mare |
| P10 | Rulare `auditor-reguli` pe lot după fiecare grup aprobat | raport nou | – |

---

## 10. Acțiuni care cer aprobarea ei
**Decizii:** D1 așezarea axelor (rubrică / format / tip-sursă / tip-obiectiv / pilon / categorie) și unde intră Studio · D2 Reels · D3 Stories · D4 TikTok · D5 public (RO 24–35 vs «fără limită») · D6 ritm 4 vs 7 și ora 14–16 · D7 KPI · D8 fotografii reale: cine le face, cum intră în flux · D9 Studio vs recognoscibilitate · D10 denumirile din 03 față de 02 · D11 numele public al brandului (SageBeauty / «Beauty fără filtru» / @andreea.sandu22) · D12 statutul lui 01 · D13 arhivarea `preferinte.md` / `STARE.md` · D14 reguli fără proveniență (`auditor-copywriting` pct. 11/20; `verificare.md` l.164) · D15 «poziție, nu atac» la review negativ · D16 paleta de testat, compoziția diferită vs recognoscibilitate, text puțin vs «fără limită», delimitarea tonuri de machiaj vs paletă · D17 planul 16–22.11, Studio 1 vs 1–2/săpt, Studio Mi 18.11 · D18 comentarii/comunitate · D19 bio și cifre actuale (K1, K2) · D20 calendare/box-uri în vreo rubrică · D21 postările personale non-beauty (drumuri, gânduri) · **D22 cine scrie promptul de imagine și care fișier e sursa «cum arată o postare de-a noastră»**.
**Pași de aprobat separat:** P1…P10 (arhivările din P2: câte un «da» per fișier).

---

## 11. Verificare de consistență (toți agenții, aceeași structură editorială și definiții?)
| Element | Rezultat |
|---|---|
| 5 rubrici (nume exacte din 02) în fișele agenților | ✗ |
| Rubrică ≠ format în rutare/brief | ✗ |
| Poziționare «Beauty fără filtru» | ✗ |
| Public țintă identic | ✗ (RC §3 ↔ 01) |
| Piloni/rubrici identici | ✗ |
| Platforme/Reels/Stories identice cu 01 | ✗ |
| Identitate vizuală recognoscibilă / paletă de testat | ✗ |
| Cine scrie promptul de imagine: o singură definiție | ✗ (patru scriitori) |
| Regula educațional + produse reale | ✗ (9 locuri) |
| Regula întrebării | ✗ (2 locuri) |
| Pasul 0 / Fișa de surse | ✓ |
| Reguli de copywriting | ✓ |
| Flux de verificări (2 verificări) | ✓ |
| Text pe imagini, ș/ț, verificare mărită | ✓ |
| Date despre brand/ea (bio, cifre) consistente între fișiere | ✗ (K1, K2) |

---

## 12. Citit / necitit (REGULI-COMUNE §4)
**Citit integral:** `abordare-noua/00–05`; `/CLAUDE.md`; `README.md`; `content_agent/CLAUDE.md` (text din context); GRESELI; RC; `orchestrator.md`; `unelte.md`; `verificare.md`; profil; `brand.md`; `audience.md`; `content_strategy.md`; `tone_of_voice.md`; `identitate_vizuala.md`; `reguli_imagini.md`; `plan_continut.md`; `prompts/director_marketing.md`; `prompts/README.md`; `prompts/instagram_carousel_prompt.md`; fișele `director-marketing`, `auditor-reguli`, `agent-carusel`, `agent-postare`, `agent-poza`, `agent-stories`, `agent-reels`, `visual-designer`, `creative-director`; `knowledge/profil/README.md`.
**Parțial:** `STARE.md` rd. 1–80; `preferinte.md` rd. 700–779 + grep-uri; `auditor-copywriting` rd. 1–70; `verificator-fapte` rd. 1–40; `verificator-imagini` rd. 1–60; `instagram_photo_prompt.md` rd. 1–60; `instagram_post_prompt.md` rd. 1–40; `studio_campanie.md` rd. 1–24 + grep; `profilul_meu.md` rd. 1–60; `profil_frumusete.md` rd. 1–32; `despre_mine.md` rd. 1–50; `analiza_ten.md` rd. 1–25; `produse_incercate.md` rd. 1–30.
**NEVERIFICAT (necitit):** `arbitru`, `research` (conținut); 5 fișe retrase; `instagram_reels_prompt.md`, `instagram_stories_prompt.md`; `limba_romana_beauty.md`, `haine_folosite.md`, `hashtaguri.md`; `preferinte.md` rd. 1–699; `STARE.md` rd. 80+; restul din `produse_incercate.md`, `profilul_meu.md`, `despre_mine.md`; `knowledge/examples/`, poze, curs (în afara domeniului); mărimile în KB. **Verificare incompletă → nu dau «CURAT»; verdictul CONFLICTE e valid.**
**Disclozură `outputs/`:** înainte de corectarea Andreei am rulat Glob/Grep pe NUME de fișiere din `outputs/` și am deschis `outputs/idei_in_asteptare.md` (rd. 1–60) și 3 fișiere din `knowledge/examples/`; nimic din ele nu mai apare în acest raport. Nu am deschis alte fișiere din `outputs/`.

## 13. Reguli verificate (✓/✗)
| Regulă | Rezultat |
|---|---|
| Nu am modificat/șters/mutat nimic (în afara rapoartelor de audit) | ✓ |
| `outputs/` în afara raportului (cerința ei 14.11) | ✓ în versiunea 2 (vezi disclozura de la secț. 12) |
| Nu am redenumit rubricile și nu le-am modificat definițiile | ✓ |
| Nu am ales între reguli care se contrazic (DECIDE ANDREEA) | ✓ |
| Nu am decis așezarea axei «tip-sursă» lângă rubrici/formate | ✓ (D1) |
| Fiecare conflict: citat A/B, loc, regula care câștigă, corectura | ✓ (locul exact unde fișierul are numerotare; `content_agent/CLAUDE.md` după secțiune) |
| Conflicte nerezolvabile marcate BLOCANT | ✓ — **BLOCANT — CONFLICT REGULI:** C2/C18 (rubrici/piloni/tip-sursă), C3 (Reels), C4 (Stories), C1 (public), C13/V1 (Studio vs recognoscibilitate vs «nu un stil fix»), C7 (KPI), V3 (cine scrie promptul de imagine) |
| NEVERIFICAT în verdict | ✓ |
| Verificare completă declarată | ✗ — declarată incompletă |
| Cele 4 categorii folosite (PĂSTRĂM/CORECTĂM/ARHIVĂM/ELIMINĂM) | ✓ |
| Nicio ștergere propusă fără aprobare per fișier | ✓ |
| RC §1 (dezvoltarea observațiilor) | nu se aplică |
| Pași aprobabili separat, în ordinea riscului | ✓ |

---
*Nota versiunii 1:* a fost scrisă greșit în `content_agent/outputs/rapoarte/2026-11-14-audit-reset-sistem.md` (conținea constatări despre `outputs/`). Nu o pot șterge (fără unealtă de ștergere); calea veche e dată orchestratorului ca s-o șteargă cu acordul ei.
