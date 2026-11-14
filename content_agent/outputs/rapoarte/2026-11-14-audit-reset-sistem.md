# Audit «Editorial System Reset» — 14.11.2026

> Auditor de sistem. NU am modificat, șters sau mutat nimic; singurul fișier scris este acesta. Fără shell: **mărimile în KB nu au putut fi măsurate** (dau «~N rânduri» unde am citit fișierul; «NEVERIFICAT» altfel). Sursa adevărului = `context/abordare-noua/` (00–05) + intrările din 14.11 din `context/preferinte.md` (rândurile 708–779). Unde textul ei nu răspunde: **DECIDE ANDREEA**; nu aleg eu.
> Ordinea cerută de ea: auditezi → propui curățenia → după aprobarea ei se aplică. Categorii de curățenie (ale ei): **PĂSTRĂM / CORECTĂM / ARHIVĂM / ELIMINĂM**. Arhivare = mutare. Nicio ștergere fără «da» per fișier/pas.

---

## 0. Rezumat (≤15 rânduri)

1. **Verdict: CONFLICTE multiple, 6 BLOCANTE strategice.** Sistemul operațional (CLAUDE.md, GRESELI, RC, 13 fișe, prompturi) a rămas pe strategia veche; direcția nouă a ei există doar în `abordare-noua/` și e citită efectiv doar de **director** și de `/CLAUDE.md` (rădăcină). **Niciun executant, verificator sau prompt nu cunoaște cele 5 rubrici, poziționarea «Beauty fără filtru» sau paleta de testat** (grep pe `.claude/`, `prompts/`, `content_agent/CLAUDE.md`: 0 apariții).
2. **Top 5 probleme:** (1) executanții scriu pe regulile vechi (public, piloni, platforme) pentru că nu citesc `abordare-noua/`; (2) 6 hotărâri ale ei din 14.11 se bat cu reguli în vigoare (Reels 35% vs «doar la cererea ei», Stories constante vs «fără Story», 4 postări/săpt vs 7, public RO 24–35 vs «fără limită de țară/vârstă», fotografii reale vs «Andreea nu face poze», KPI vizualizări vs «vizualizările sunt context»); (3) regula «produse reale pe imagini și la educațional» (14.11) e aplicată doar în 2 locuri, iar **8 locuri** o contrazic încă; (4) **5 vocabulare** pentru «ce e postarea» (rubrică, format, tip-sursă, tip-obiectiv, pilon), cu «tipuri de conținut» = formate în `CLAUDE.md`; (5) `content_agent/CLAUDE.md` e cântărit ~40 KB și duplică aceeași regulă în 3–15 locuri.
3. **Cifre:** 22 contradicții (secț. 2.1), 9 dubluri majore (2.5), 0 căi de fișier moarte în sistemul activ (3 în jurnal, intenționat), 9 trimiteri/stări învechite (2.6), 11 reguli învechite (2.4), 5 denumiri diferite pentru rubrici (2.3).
4. **Ce decide Andreea (rezumat; lista completă la secț. 10):** D1 cum se așază axele rubrică / format / tip-sursă / pilon; D2 Reels da/nu; D3 Stories da/nu; D4 TikTok continuă?; D5 public țintă (RO 24–35 sau «fără limită»); D6 ritm 4 vs 7; D7 KPI; D8 poze reale vs AI; D9 Studio vs recognoscibilitate; D10 denumirile 03 vs 02 pentru rubrici; D11 numele public al brandului.
5. **Recomandare:** nu se construiește nimic nou înainte de pașii 1–5 din secț. 9 (curățenie mecanică + bloc comun strategic). Pașii sunt aprobabili separat.

---

## 1. Inventarul materialelor verificate (cu categoria de curățenie propusă)

**Citit integral = ✔; citit parțial = ◐ (ce parte); necitit = ✘ (NEVERIFICAT).** «~rânduri» = numărul de rânduri din citire, nu mărime în KB.

### 1.1 Sursa adevărului (direcția ei)
| Fișier | Citit | ~Rânduri | Propunere |
|---|---|---|---|
| `context/abordare-noua/00-CITESTE-ma.md` | ✔ | 11 | PĂSTRĂM; CORECTĂM doar ca punct de intrare: să trimită la blocul comun (secț. 8) și să spună ordinea de citire a agenților |
| `…/01-strategie-de-crestere.md` | ✔ | 64 | PĂSTRĂM (textul ei); statutul din l.3 («Neaprobat ca plan») se bate cu 00 l.5 → DECIDE ANDREEA (D12) |
| `…/02-rubrici-editoriale.md` | ✔ | 49 | PĂSTRĂM (verbatim; definițiile rubricilor NU se ating) |
| `…/03-directie-vizuala-pe-rubrici.md` | ✔ | 19 | PĂSTRĂM; denumirile din l.6–11 diferă de 02 → D10 |
| `…/04-identitate-vizuala-recunoastere.md` | ✔ | 7 | PĂSTRĂM |
| `…/05-analiza-de-duminica.md` | ✔ | 11 | PĂSTRĂM |

### 1.2 Sistem (reguli, flux, roluri)
| Fișier | Citit | ~Rânduri | Propunere |
|---|---|---|---|
| `/CLAUDE.md` | ✔ | 34 | CORECTĂM: rutare pe cuvânt = format (nu rubrică); lipsește Studio; ordinea «00 → STARE → GRESELI → CLAUDE» se bate cu `content_agent/CLAUDE.md` banner |
| `/README.md` | ✔ | 3 | PĂSTRĂM |
| `content_agent/CLAUDE.md` | ✔ (text primit în context; fără nr. de rând, citez după secțiune) | ~170 rânduri foarte lungi, «~40 KB» după Andreea | CORECTĂM (structural): împărțit, secț. 8 |
| `content_agent/GRESELI-CARE-NU-SE-REPETA.md` | ✔ | 30 | PĂSTRĂM esența; CORECTĂM pct. 11, 12, 22 (flux/întrebare, secț. 2.4) |
| `content_agent/REGULI-COMUNE.md` | ✔ | 43 | CORECTĂM §2 (platforme), §3 (public) după deciziile ei; §6 (Studio) vezi D9 |
| `content_agent/orchestrator.md` | ✔ | 54 | CORECTĂM: l.35 (Studio «nu pornești până nu aprobă arhitectura» – depășit), pas nou «rubrică» în rutare |
| `content_agent/unelte.md` | ✔ | 28 | CORECTĂM l.14 («poza reală cu produse nu se postează») vs 01 §7 |
| `content_agent/verificare.md` | ✔ | 227 | CORECTĂM: l.177 (educațional fără produse), l.164 (frază necompletată), §3b (cele 11 puncte = prompt de agent, mutat în fișa auditorului) |
| `content_agent/STARE.md` | ◐ (rd. 1–80 din ~170+) | – | CORECTĂM structura; ARHIVĂM istoricul de la «## Istoric (neșters)» (l.19) în jos (jurnal, nu stare) |
| `content_agent/context/preferinte.md` | ◐ (rd. 700–779 + 8 grep-uri) | ≥779 | PĂSTRĂM ca jurnal; ARHIVĂM pe luni (propunere, D13) |

### 1.3 Context (brand, public, strategie, vizual)
| Fișier | Citit | ~Rânduri | Propunere |
|---|---|---|---|
| `context/instagram_brand_strategy_profile.md` | ✔ | 69 | CORECTĂM (doar la cererea ei, 00 l.11): §2 public, §3 KPI, §8 Reels/Stories, §1 subiecte |
| `context/brand.md` | ✔ | 82 | CORECTĂM: cifre din 29.09 (l.54, 57), «Repere» (l.74), poziționare |
| `context/audience.md` | ✔ | 36 | CORECTĂM: cifre vechi (l.11–19), public (l.23) |
| `context/content_strategy.md` | ✔ | 182 | CORECTĂM (cel mai afectat: piloni, ritm, Reels, plan implicit); candidat la ÎMBINARE cu 01 în blocul strategic |
| `context/tone_of_voice.md` | ✔ | 100 | CORECTĂM: l.39–41 conțin istoria regulilor șterse (zgomot) |
| `context/identitate_vizuala.md` | ✔ | 75 | CORECTĂM / rescriere **doar la cererea ei** (04 l.3, 03 l.3); l.62 contrazice regula 14.11 |
| `context/reguli_imagini.md` | ✔ | 60 | PĂSTRĂM; CORECTĂM §1 l.11 (conflict cu 01 §7) după D8 |
| `context/plan_continut.md` | ✔ | 201 | CORECTĂM bannerele (l.1, 3, 5, 7 se contrazic); ARHIVĂM secțiunile «PLAN VECHI» (l.91–200) și planul 11–17.11 când ea reia |
| `context/limba_romana_beauty.md`, `haine_folosite.md`, `hashtaguri.md` | ✘ | – | PĂSTRĂM provizoriu — **NEVERIFICAT** |

### 1.4 Prompturi
| Fișier | Citit | Propunere |
|---|---|---|
| `prompts/director_marketing.md` | ✔ (158) | CORECTĂM: șablon brief fără câmp «Rubrică»; l.87 «dau note doar la cerere» |
| `prompts/instagram_carousel_prompt.md` | ✔ (168) | CORECTĂM l.66 («întrebarea nu se reia»), l.99 (educațional fără produse) |
| `prompts/instagram_post_prompt.md` | ◐ (rd. 1–40) | CORECTĂM la fel; restul **NEVERIFICAT** |
| `prompts/README.md` | ✔ (68) | CORECTĂM: ordinea de citire fără `abordare-noua` |
| `prompts/studio_campanie.md` | ◐ (rd. 1–24 + grep) | CORECTĂM «max 1/săpt» (l.73) vs 14.11 «1–2»; D9 |
| `prompts/instagram_photo_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md` | ✘ (doar grep) | **NEVERIFICAT** |

### 1.5 Agenți (`.claude/agents/`, 13) și retrași (5)
| Fișă | Citit | Propunere |
|---|---|---|
| `director-marketing` | ✔ (106) | CORECTĂM (singura care citește `abordare-noua/`, l.63; restul regulilor vechi) |
| `auditor-reguli` | ✔ (84) | CORECTĂM regula 6 («profilul câștigă») vs 00 l.5 |
| `agent-carusel` ✔ (116), `agent-postare` ✔ (103), `agent-poza` ✔ (102), `agent-stories` ✔ (103), `agent-reels` ✔ (101) | ✔ | CORECTĂM (bloc comun; educațional fără produse; fără rubrică) |
| `auditor-copywriting` | ◐ (rd. 1–70) | CORECTĂM (l.30 «nu se reia»; l.47 regulă fără proveniență → D14) |
| `verificator-fapte` | ◐ (rd. 1–40) | CORECTĂM minor |
| `verificator-imagini`, `arbitru`, `research`, `creative-director`, `visual-designer` | ✘ (doar frontmatter prin grep) | **NEVERIFICAT** pe conținut |
| `.claude/agents-retrase/` (5: corector-logica, evaluator-romana, editor, verificator, paznic-reguli) | ✘ (doar frontmatter) | ARHIVĂM = deja arhivate ✓; PĂSTRĂM acolo |

### 1.6 Configurări
`.claude/` conține DOAR `agents/` și `agents-retrase/` (Glob). **Nu există** `settings*.json`, hooks, commands, skills, `.gitignore`, `.github`, scripturi în rădăcină (Glob `.*`, `*`). Deci nu există permisiuni/hook-uri de verificat. Singurele «configurări» = frontmatter-ul agenților (secț. 2.9).

### 1.7 Knowledge (verificat doar existența și trimiterile)
`knowledge/*.md`, `examples/*.md`, `profil/README.md`, `curs/*` — ✘ necitite pe conținut. PĂSTRĂM provizoriu. Două fișiere din `examples/` încalcă regula ei din 14.11 («ce spun eu nu merge la exemple»): vezi 2.6 (E1, E2) → ARHIVĂM/mutare, DECIDE.

---

## 2. Problemele

### 2.1 Contradicții (A vs B → varianta în vigoare)
Regula de câștig: 00 l.5 = «Andreea acum (abordare-noua + preferinte 14.11) › restul»; între două lucruri spuse tot azi câștigă cel mai nou (timestamp-urile nu există în fișiere; ordinea în jurnal = ordinea intrărilor).

| Nr | A (direcția ei) | B (sistem vechi) | În vigoare |
|---|---|---|---|
| C1 Public | 01 l.25: «**femei 24–35 ani, din România**» | `REGULI-COMUNE.md` §3 l.20: «FĂRĂ limită de țară și de vârstă»; profil §2 l.15; `audience.md` l.23; `content_strategy.md` l.66; `director-marketing.md` l.32 | 01 (mai nou, 14.11 vs 22.10). RC §3 + profil + audience devin învechite. **DECIDE ANDREEA D5** (22.10 nu a fost anulată explicit) |
| C2 Piloni vs rubrici | 01 l.35–39: 5 piloni cu procente (Review-uri 30%, Educație 25%, Comparații 20%, Personalitate 15%, Skincare 10%); 02: 5 rubrici | `content_strategy.md` l.104: «Educație → Culise → Dovadă → Valori»; `director_marketing.md` l.109 «Pilon: [Educatie / Culise-conexiune / Dovada / Valori]»; `verificare.md` §2; `plan_continut.md` coloana «Pilon» | Trei seturi de «5/4 lucruri» fără hartă între ele. **DECIDE ANDREEA D1** (relația 01-piloni ↔ 02-rubrici ↔ piloni vechi; nu o potrivesc eu) |
| C3 Reels | 01 l.42: «**35% Reels**»; l.51 «Joi: Reel» | `content_strategy.md` l.7: «decizia ei, nu se readuce în discuție… strict opțiunea ei»; profil §8 l.56 «Reels: doar dacă cere ea»; `director-marketing.md` reg. 17; `agent-reels.md` l.14 | **DECIDE ANDREEA D2.** (STARE l.15 o notează deja.) Notă: a postat un «Reel de probă» 29.10 (STARE l.32) |
| C4 Stories | 01 l.17 (818 vizualizări din Stories), l.51 «Marți: Story… Sâmbătă: Story», l.52 «Stories constant», l.56 | `REGULI-COMUNE.md` §2 l.17 «Fără Story Instagram»; `CLAUDE.md` «Platforme»; profil §8 «Stories: nu fac parte principală»; `brand.md` l.74; `agent-stories.md` reg. 1, 16 | 01 în vigoare conform 00 l.5, dar inversează o decizie de platformă. **DECIDE ANDREEA D3** (impact: RC §2, CLAUDE, unelte, 2 fișe, 1 prompt) |
| C5 Platforme | 01 = doar Instagram (titlu «Strategie de creștere Instagram»; TikTok 0 apariții) | RC §2, CLAUDE.md, toate prompturile: «TikTok + Instagram feed»; livrare TikTok obligatorie în fiecare fișă | **DECIDE ANDREEA D4** (TikTok continuă în paralel?) |
| C6 Ritm | 01 l.52: «**4 postări principale/săpt**» + zile fixe l.51; l.64 «nu considera că mai multe postări = mai multă creștere» | `content_strategy.md` l.11 «7 postări/săpt» (loc unic); `director-marketing.md` reg. 16 | 01 (mai nou). **DECIDE ANDREEA D6** pentru confirmare (planul e pe pauză) |
| C7 KPI | 01 l.55, l.59: prioritate «vizualizări de la non-urmăritori»; țintă 4.000–6.000 vizualizări/30 zile | profil §3 l.22: indicatori principali = urmăritori relevanți, salvări…; «vizualizări și retenție = context»; `director_marketing.md` l.49 «Succesul = încrederea, nu vanitatea» | **DECIDE ANDREEA D7** (ambele pot coexista; nu aleg) |
| C8 Imagini reale | 01 l.48: «fotografii reale cu produsele, swatch-uri, texturi, aplicarea, ambalaj, rezultate reale» | `reguli_imagini.md` l.11 «Andreea nu face poze noi»; `unelte.md` l.14 «poza reală cu produse nu se postează (2026-10-04)»; `identitate_vizuala.md` l.51–54 «Toate imaginile = prompturi ChatGPT»; reg. «poza reală nu se propune ca rezervă» | 01 (mai nou). Dar echipa NU poate face fotografii (regulă imposibilă pentru agenți) → **DECIDE ANDREEA D8** (cine face pozele reale; cum intră în flux) |
| C9 Chip AI | 01 l.47: «nu mai folosim aproape exclusiv același chip feminin generat AI» | profil §7 l.46 «Imaginile AI cu fața ei rămân în strategie»; `agent-poza.md` reg. 19; `identitate_vizuala.md` reg. 7 | Parțial compatibile («aproape exclusiv»); pentru frecvență → D8 |
| C10 «Dau note» | 01 l.35 («Am dat 2/10 acestui iluminator»); 02 l.19 «Nota mea după testare» | `plan_continut.md` l.13 «reels și «dau note» nu se propun»; `director_marketing.md` l.86–87; `director-marketing.md` reg. 17; `idei_in_asteptare.md` l.14 | 01/02 în vigoare. CORECTĂM regula veche (corecție de formulare, nu de sens) |
| C11 Brand negativ | 01 l.35 «Produse scumpe care m-au dezamăgit», «Ce produse nu aș mai cumpăra»; 02 «fără obligația de a lăuda» | `verificare.md` l.56 «Valori: poziție, nu atac (fără atac la mărci)»; `tone_of_voice.md` l.98 | Posibil compatibile (opinie personală), dar limita nu e scrisă. **DECIDE ANDREEA D15** (ce e «atac» când review-ul e negativ) |
| C12 Paleta | 03 l.13–18: antracit, ivory, gri rece, roz pudrat, teracotă; «nu toate roz» | `identitate_vizuala.md` l.44–48: nude/roz pudrat/piersică, text alb cald sau maro-roșcat, accent terracotta; `reguli_imagini.md` l.22 (șablon cu «maro-roșcat închis» scris în prompt) | 03 e «de testat» (nu modifică `identitate_vizuala` până spune ea) → coexistă; **DECIDE ANDREEA D16** când se aplică |
| C13 Stil vizual pe rubrici | 03: Beauty Stories = fotografie cinematică; Verdict = fundal curat; Face-Off = contrast; Club = text puțin | `identitate_vizuala.md` reg. 5 «lumină naturală, nu de reclamă»; reg. 3 «compoziție diferită pe fiecare slide» | 04 l.7 cere recognoscibilitate → «compoziție diferită» (reg. 3) poate contrazice. **DECIDE ANDREEA D16** |
| C14 Studio vs recognoscibilitate | 04 l.7: «să nu transformăm fiecare postare într-un design diferit» | `studio_campanie.md` l.10 «excepție aprobată… vizual propriu»; profil §7 l.44; `identitate_vizuala.md` l.27; estetică «Pink Luxury» | **DECIDE ANDREEA D9** (STARE l.15 o notează) |
| C15 Frecvență Studio | `preferinte.md` l.709: «limita Studio **1–2**/săpt (de scris în `studio_campanie.md` și `CLAUDE.md`)» | `studio_campanie.md` l.73; `CLAUDE.md` tabel Loc unic (rândul Studio); `orchestrator.md` l.40: «max 1» | `preferinte` (mai nou) → regula nu a fost scrisă. Planul 16–22.11 e însă pe pauză → **DECIDE ANDREEA D17** |
| C16 Pauză | `preferinte.md` l.744 «planul pe PAUZĂ»; `plan_continut.md` l.1, l.3 | `CLAUDE.md` «Calendar/plan: pauza SCOASĂ (06.10)»; `director_marketing.md` l.77; `content_strategy.md` l.37–48 («iei următorul item») fără mențiunea pauzei; `plan_continut.md` l.5 «PLAN ACTIV din Lu 16.11» și l.7 «PLAN ACTIV Mi 11–Ma 17» | Pauză în vigoare (pe 14.11, după aprobarea planului 16–22). CORECTĂM bannerele; STARE l.9–10 încă planifică Mi 18.11 → D17 |
| C17 Ordinea de prioritate | 00 l.5: abordare-noua › «profilul strategic și celelalte»; fără confirmare per diferență | `CLAUDE.md` «Prioritate la conflict»: Andreea › **profil** › reguli_imagini › CLAUDE › preferinte; «orice conflict real se anunță, nu se alege pe tăcute»; `auditor-reguli.md` reg. 6; fiecare fișă: «la diferență câștigă fișierul-sursă» | 00 (mai nou). Fișele rămân cu lanțul vechi → CORECTĂM într-un singur loc (bloc comun) |
| C18 Ordinea de citire | `/CLAUDE.md` l.8: 00 → STARE → … | `content_agent/CLAUDE.md` banner: GRESELI → RC → fișa; GRESELI l.5 «citește asta PRIMA»; `STARE.md` l.1: «după 00 și GRESELI»; 13 fișe: «citește întâi GRESELI, RC, fișa» | Subagenții nu citesc `/CLAUDE.md` → 00 nu ajunge la ei. Problema nr. 1 (secț. 3) |
| C19 Tip vs rubrică | 00 l.7: rubricile NU sunt tipuri de conținut; educaționalul poate intra în orice rubrică (02 l.49) | `CLAUDE.md` (Pasul 0): TIPUL decide sursele; EDUCAȚIONAL = fără notele ei (pct. 2); Honest Verdict/Diaries/Stories cer experiență | Așezarea axelor = **DECIDE ANDREEA D1** (nu decid eu) |
| C20 X vs Y | 02 l.23–29 Face-Off «invităm oamenii să aleagă»; 01 l.37 Comparații | `CLAUDE.md` pct. 6: «X vs Y» = EDUCAȚIONAL, fără părerile ei; `tone_of_voice.md` l.53 | Neclar dacă un Face-Off are părerea ei → D1 |
| C21 Comentarii | 01 l.56 «comentarii autentice pe conturi relevante», «Story-uri interactive»; 02 «The Beauty Club» (participare) | `preferinte.md` l.711 (14.11): «Hai să las-o asta cu comentarii. Nu am timp» | Ordinea în jurnal: 01 salvat înaintea (l.708–711 vs strategia ei mai devreme) → **DECIDE ANDREEA D18** (timestamp lipsă) |
| C22 Întrebarea | `preferinte.md` l.735 (regula «o singură întrebare, fără reluare» ȘTEARSĂ) | `instagram_carousel_prompt.md` l.66 «intrebarea nu se reia pe alt slide (o singura data, la locul din brief)»; `auditor-copywriting.md` pct. 5(d) «…și că nu se reia»; `STARE.md` / `preferinte.md` notează deja că fișierele istorice pot avea vechea formulare | Ștearsă → CORECTĂM 2 locuri active (Pasul 5) |

### 2.2 Rubrici confundate cu formate (regula ei: rubrica = CE, formatul = CUM; idee → rubrică → format)
| Loc exact | Confuzia | Corectură propusă (formulare; fără a atinge definițiile rubricilor) |
|---|---|---|
| `content_agent/CLAUDE.md` «Ce faci»: «Cinci tipuri de continut, fiecare cu propriul agent» + tabelul (poză/postare/reel/carusel/stories) | formatele sunt numite «tipuri de conținut» | «Cinci **formate**»; adăugat deasupra: «întâi rubrica (02), apoi formatul» |
| `/CLAUDE.md` l.28–29 (rutare pe cuvânt) | ruteză pe format; corect, dar nu cere rubrica | păstrăm rutarea pe format; adăugăm «rubrica: din brief, nu din cuvântul cererii» |
| `context/instagram_brand_strategy_profile.md` §8 «Tipuri de conținut» | listă mixtă: formate (carusele, poze), rubrici (comparații, review-uri, personale), tip-sursă (educațional), subiecte (calendare/box-uri) | la rescrierea profilului (cererea ei): trei liste separate |
| `prompts/director_marketing.md` l.106–109 șablon brief | `BRIEF #N — [tip] — [idee]` unde «tip» = format; câmpuri «Pilon», «Tip: creștere/brand», `TIP DE CONȚINUT` | câmpuri distincte: **Rubrică** (din 02) · **Format** · Tip-sursă (EXP/EDU/MIXT) · (Pilon/obiectiv după D1) |
| `context/plan_continut.md` tabele (coloane «Tip», «Pilon / funcție») | niciun câmp «Rubrică» | adăugat la reluarea planului |
| `outputs/log.md` (rând: «tip: carusel, categoria din content_strategy») — citat din fișe (`agent-carusel.md` l.100, `agent-reels.md` l.87) | «tip» = format, «categorie» = a 6-a axă (Sfat practic / Mit / Review…, `content_strategy.md` l.80–102) | rânduri cu coloanele Rubrică · Format · Tip-sursă (log necitit; **NEVERIFICAT** structura reală) |
| `prompts/studio_campanie.md` l.10: «Tip NOU de conținut: STUDIO» | un al patrulea tip-sursă (EXP/EDU/MIXT/STUDIO) care e de fapt o serie | D1/D9 |
| 01 §6 «Strategia de format» (textul ei) | amestecă format cu tip («fotografii personale și postări de tip review») | NU se atinge (textul ei); se notează în blocul comun |

**Axe găsite în sistem (5+1):** (a) rubrică (02) · (b) format (carusel/poză/reel/stories) · (c) tip-sursă EXPERIENȚĂ/EDUCAȚIONAL/MIXT/STUDIO (`CLAUDE.md` Pasul 0) · (d) tip-obiectiv creștere/brand (`director_marketing.md` l.108; `content_strategy.md` l.143) · (e) pilon Educație/Culise/Dovadă/Valori (`content_strategy.md` l.104) + pilonii 01 · (f) categorie (rotația de teme, `content_strategy.md` l.75). **Cum se așază (c), (d), (e), (f) lângă (a) și (b) = DECIDE ANDREEA D1.**

### 2.3 Denumiri diferite pentru același concept (rubrici) → toate «DECIDE ANDREEA D10»
| Concept (02, verbatim) | Variantă în 03 (verbatim) | Alte surse |
|---|---|---|
| 01 Beauty Stories | «Beauty Stories» | – |
| 02 The Honest Verdict | «**Honest Reviews**» (03 l.7) | 01: «Review-uri sincere» (pilon); STARE: «Honest Verdict» |
| 03 Beauty Face-Off | «**Comparisons**» (03 l.9) | 01: «Comparații și teste» |
| 04 Beauty Diaries | *(fără stil descris în 03)* | `preferinte.md` l.748: rubrică fără stil |
| 05 The Beauty Club | «**Community**» (03 l.11) | 01: «comunitate»; `preferinte.md` l.756 «Comparisons / Community» |
Plus: rubricile din 02 au prefixe numerice «01.–05.» vs «01.–05. piloni» din 01 (numere identice, lucruri diferite). Nu redenumesc nimic.

### 2.4 Reguli învechite sau anulate care mai apar ca valabile
| Nr | Regula | Loc exact | De ce e învechită |
|---|---|---|---|
| S1 | «la EDUCAȚIONAL imaginile arată obiecte generice, fără marcă» | `identitate_vizuala.md` l.62; `verificare.md` l.177; `agent-carusel.md` reg. 26; `agent-postare.md` reg. 20; `agent-poza.md` reg. 23; `agent-stories.md` reg. 21; `agent-reels.md` reg. 16; `instagram_carousel_prompt.md` l.99 | Înlocuită de ea 14.11 («O înlocuiește pe cea veche», `preferinte.md` l.726); scrisă doar în `reguli_imagini.md` §5b și tabelul Loc unic. **8 locuri active contrazic** |
| S2 | «Pauza SCOASĂ» | `CLAUDE.md` «Calendar/plan»; `director_marketing.md` l.77 | Planul e pe pauză din 14.11 |
| S3 | «întrebarea nu se reia» | `instagram_carousel_prompt.md` l.66; `auditor-copywriting.md` pct. 5(d) | Șters 14.11 (l.735) |
| S4 | «Fără Story Instagram» | RC §2; CLAUDE.md; `brand.md` l.74 («Repere… ea nu postează Story»); `unelte.md` | 01 + date reale (818 vizualizări Stories) — D3 |
| S5 | «Pilonii vechi = axa de funcție, Educația prioritate» | `content_strategy.md` l.103–104 | 5 piloni noi / rubrici — D1 |
| S6 | «7 postări/săpt» | `content_strategy.md` l.11 | 01 l.52 — D6 |
| S7 | «Sâmbătă… personale doar Sa/Du; ora 14–16» | `plan_continut.md` l.13; `content_strategy.md` l.16 | Din planul pe pauză; 01 are alt ritm. NEVERIFICAT dacă 14–16 mai e valabil (nu apare în 01–05) → D6 |
| S8 | «Dacă planul nu e pe pauză, iei următorul item» | `content_strategy.md` l.37–48 | Fără mențiunea pauzei; agenții care citesc doar acest fișier ignoră pauza |
| S9 | «Nu pornești nicio campanie Studio până nu aprobă arhitectura (după validarea cu auditor-reguli)» | `orchestrator.md` l.35; `studio_campanie.md` l.73 | Studio 1 rulează deja (`outputs/studio/`, rapoarte `audit-reguli-studio*`) |
| S10 | Regulă fără proveniență (se declară singură) | `auditor-copywriting.md` pct. 20 și 11 | «Se păstrează provizoriu» — neconfirmată de Andreea → D14 |
| S11 | «păstrând stilul Glow Diary» | `verificare.md` l.159 | «Glow Diary» = site-ul ei; fostă rubrică ștearsă; ținta ei nu e definită |
| S12 | Cifre/statut «contul s-a mutat recent pe nișa beauty» | `audience.md` l.5–9; `content_strategy.md` l.5 | Snapshot din septembrie |
| S13 | Frază necompletată a ei | `verificare.md` l.164 («Regula de bază: …» necompletată) | Regulă cu text lipsă → D14 |

### 2.5 Dubluri și «loc unic» încălcat (propunere: un singur loc)
| Nr | Regula | Unde apare (număr de locuri) | Loc unic propus |
|---|---|---|---|
| D-1 | Pasul 0 / Fișa de surse | `CLAUDE.md` pct. 1–7; GRESELI 17; `verificare.md` §0; banner în 4 prompturi (carusel, postare, director, …); 5 fișe de executant; 2 fișe de verificatori — **≥12** | `REGULI-PROCES` (secț. 8), restul trimit cu o linie |
| D-2 | Dezvoltare / ce nu se inventează / experiență propusă | RC §1 (declarat «loc unic»); `CLAUDE.md`; GRESELI 6, 16; `verificare.md` l.16, l.32; `tone_of_voice.md` l.25; profil §9; `content_strategy.md` (5 rânduri); `brand.md` (2); 6 fișe — **≥15** | RC §1 (rămâne); celelalte → o linie |
| D-3 | Blocul «PLATFORME — TikTok + Instagram» | RC §2; `CLAUDE.md`; `verificare.md` l.11; `unelte.md`; `director_marketing.md` l.5–9; carusel l.11–15; postare l.17–21; fișe | RC §2 (după D3/D4) |
| D-4 | Paragraful «Terminologia (Andreea, 25.10)» | RC §5 + copiat identic în `agent-carusel/postare/poza/stories/reels` (5 copii) | RC §5; fișele: o linie |
| D-5 | Fluxul simplu (executant → director → … → auditor) | `CLAUDE.md` «Echipa ca agenți separați» (≈1 paragraf de ~600 cuvinte), GRESELI 11–12, `orchestrator.md` 2, 3, 3c, 3d, «Fluxul simplu», 5 fișe §5 — **≥9** | `orchestrator.md` (flux), `CLAUDE.md` doar trimite |
| D-6 | Limita de runde / BLOCANT / arbitru | `CLAUDE.md` (2 locuri), GRESELI 11, `orchestrator.md` 3d, `arbitru.md` | `arbitru.md` + o definiție BLOCANT |
| D-7 | Regula «produse reale la educațional» | 10 locuri (S1) | `reguli_imagini.md` §5b |
| D-8 | Caption/întrebare/hashtag/emoji | `tone_of_voice.md` (loc unic) + `verificare.md` l.48, 60, 73; GRESELI 22; 4 fișe | `tone_of_voice.md` |
| D-9 | Ordinea de citire | `/CLAUDE.md`, `content_agent/CLAUDE.md` banner, `prompts/README.md` l.3, `STARE.md`, 6 prompturi, 13 fișe | blocul comun (secț. 8) |

### 2.6 Trimiteri rupte și fișiere în loc greșit (verificate prin Glob/Grep, nu din memorie)
* **Căi de fișier în sistemul activ: 0 rupte** din ~25 verificate (rapoartele citate din `content_strategy.md`, `audience.md`, `director*.md`, `studio_campanie.md`, prompturi; `knowledge/poze/...` citate din `brand.md`, `plan_continut.md`; `outputs/planuri/INDEX.md`, `outputs/arhiva/*`).
* Rupte în **jurnal** (intenționat; ele au fost șterse 14.11): `preferinte.md` l.730 → `…-cinci-rubrici-recognoscibile.md`, `outputs/rapoarte/2026-11-14-strategie-crestere-instagram.md`, `outputs/planuri/2026-11-16_12-15-ciorna-calendar-30-zile.md`. Rămân (istoric).
* Trimiteri de tip secțiune/stare învechite: **T1** `CLAUDE.md` «Structura proiectului» nu conține `context/abordare-noua/`, `STARE.md`, `knowledge/profil/`, `knowledge/poze/statistici/`, `.claude/agents-retrase/`; **T2** `CLAUDE.md` descrie `outputs/rapoarte/` ca «rapoartele directorului» (conține >70 fișiere: research, audit-reguli, planuri); **T3** `director_marketing.md` l.59 / `director-marketing.md` l.36 cer «perioada de referință» dintr-un raport din 06.10 (acum există Insights 15.10–13.11); **T4** `orchestrator.md` «Ședința scrisă (retro)» cere retro după fiecare plan; `outputs/retro/` are 1 fișier (13.10); directorul «citește ultimul retro» (`director-marketing.md` reg. 6) → proces mort? D13; **T5** `studio_campanie.md` l.3 citează `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md` — dacă fișierul e mutat (E1) trimiterea se rupe; **T6** `content_strategy.md` l.170 citește `outputs/idei_in_asteptare.md` + `planuri/INDEX.md` ✓ există; **T7** `CLAUDE.md` Loc unic: «`prompts/README.md` doar trimit aici» ✓ dar README nu spune nimic de Studio/abordare; **T8** fișele citesc «secțiunile din CLAUDE.md» după titluri exacte (ex. «## Reguli de continut (obligatoriu, pentru toti agentii)») — orice restructurare a CLAUDE.md le rupe toate (13) → de modificat la pas unic; **T9** `auditor-reguli.md` reg. 2 «nu citești outputs/» vs sarcina de azi (nu e contradicție, e extindere de sarcină).
* **Fișiere în loc greșit (regula ei 14.11, `/CLAUDE.md` l.10):** **E1** `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md` (brieful ei = decizie/strategie); **E2** `knowledge/examples/2026-11-14-hook-uri-primele-2-secunde.md` (text trimis de ea 14.11, «sursă neprecizată», marcat «idee [H]»). → mutare / ARHIVĂM, DECIDE ANDREEA D19 (E1 e citat ca sursă de `studio_campanie.md`).

### 2.7 Roluri suprapuse și responsabilități neclare
1. **Cine atribuie rubrica unei idei?** Niciun document nu spune (director? brief? orchestrator?). Rubrica nu e câmp nicăieri în afară de `abordare-noua/`.
2. **Citire «cu ochi proaspăt» ×3:** orchestratorul (`CLAUDE.md` «Citirea orchestratorului»), `auditor-copywriting` Partea A, `verificator-fapte` (coerență) — suprapuse parțial; documentat că auditorul și verificatorul-fapte au «h)» comună.
3. **`auditor-copywriting` Partea B vs `auditor-reguli`:** primul verifică regulile pe CONȚINUT, al doilea regulile pe REGULI; dar pct. 13/15 din Partea B («fișiere vechi sau contradictorii») e sarcina auditorului de reguli.
4. **`agent-postare` scrie promptul de poză** (`agent-postare.md` reg. 19) deși există `agent-poza`; pentru poza singură cu text, `agent-poza` primește textul. Dublare parțială a promptului `instagram_photo_prompt.md`.
5. **`director-marketing` vs `creative-director`:** primul alege hook-ul (flux normal), al doilea coperta (Studio); ambii «aleg idei». Delimitarea e scrisă doar în `studio_campanie.md` «Atribuții».
6. **Analiza de duminică:** rolul e al directorului (`director_marketing.md` l.66), dar «cine face cererea de capturi, cine compară cu prima săptămână» e scris doar acolo; nu apare în `orchestrator.md`, nici în fișa directorului (reg. 1–9 nu o menționează) → **neclar** (doar nota din prompt).
7. **Educaționalul «în orice rubrică»:** nu are proprietar (director? executant?). Nimeni nu e responsabil să verifice «rubrica + tip + format» sunt coerente.

### 2.8 Informații greșite sau depășite factual
| Loc | Ce spune | Realitate (sursa lor) |
|---|---|---|
| `audience.md` l.11–19; `content_strategy.md` l.5, 66; `brand.md` l.54 | 850 urmăritori, 84,7% bărbați, 73,5% 25–34, 19 postări (29.09) | 01 l.13, 21–23 (Insights 15.10–13.11): 840, 48 postări, 83,8% bărbați, 75,1% 25–34, România 67,6%, India 13,9% |
| `brand.md` l.57 | TikTok 914 urmăritori (29.09) | NEVERIFICAT azi |
| `CLAUDE.md` intro; `brand.md` l.3 | «contul… **SageBeauty**» | handle `@andreea.sandu22`, nume afișat «Andreea \| beauty fără filtru» (`brand.md` l.52); 01 titlu «@andreea.sandu22 («Beauty fără filtru»)» → numele public al brandului = **DECIDE ANDREEA D11** |
| RC §2 / `CLAUDE.md` | «Fără Story» | 01 l.17: 818 vizualizări din Stories în 30 zile; `idei_in_asteptare.md` l.25: Story făcut de ea (01.10) → regula nu descrie practica |
| `content_strategy.md` l.7 | Reels = decizia ei, nu se readuce | 01 l.17 (246 vizualizări Reels) + STARE l.56 (Reel de probă postat 29.10) |
| `unelte.md` l.19 | «91% femei» pe TikTok [PLĂTIT] | etichetat corect; nu e eroare, dar e cifră plătită într-un fișier de unelte |
| `director_marketing.md` l.19 | «publicul se setează… fără limită de țară/vârstă» | C1 |

### 2.9 Configurări (`.claude/*`, frontmatter)
* **Nu există** `settings*.json`, hooks, commands, skills (Glob). Concluzie: nicio permisiune/regulă mecanică; tot ce «interzice» (ex. «auditorul nu modifică», «nu atingi outputs/») e doar text.
* Frontmatter `tools:` — `auditor-reguli` și `auditor-copywriting`, `verificator-*`, `arbitru`: `Read, Write, Glob, Grep` (fără Edit, dar cu **Write** pe orice cale: interdicția «nu modifici regulile» nu e aplicată tehnic). `director-marketing` și executanții au `Edit`. Doar `research` are `WebSearch, WebFetch`.
* `unelte.md` l.17 menționează `mcp__claude-in-chrome__*` pentru ElevenLabs (orchestrator) — nu apare în frontmatter-ul vreunui agent; coerent (orchestratorul).
* Descrierile (`description:`): 3 sunt foarte lungi (`auditor-copywriting`, `arbitru`, `editor` retras) — folosite de rutare automată; `auditor-reguli` (promite «citește toate fișierele de reguli») nu menționează `abordare-noua/`.
* `agents-retrase/` nu e încărcat de Claude Code (director neîncărcat) → corect arhivat.

### 2.10 Încadrare propusă a ideilor existente în rubrici (NU se mută nimic; DECIDE ANDREEA la reluarea planului — D1)
Doar din titlurile citite în `plan_continut.md`, `idei_in_asteptare.md`, `preferinte.md`; briefurile nu au fost citite → **NEVERIFICAT** pe conținut.
| Item (sursă) | Încadrare propusă | Observație |
|---|---|---|
| Lu 09 Blush guide cremă/lichid/pudră (plan_continut l.165) | 03 Beauty Face-Off | exemplul ei «Cream vs Powder»; EDUCAȚIONAL |
| Lu 16 Fond vs BB/CC (l.47) | 03 Beauty Face-Off | EDUCAȚIONAL |
| Dewy/satinat/mat, Pudră liberă/compactă, Bronzer vs contur, Estée vs MAC (STARE, plan) | 03 Beauty Face-Off | |
| Ma 17 «Merită banii sau doar ambalajul?» Kylie (l.48) | 02 The Honest Verdict | «Merită sau nu prețul?» (02 l.17) |
| Banana «De ce 9,5 și nu 10» (STARE l.34) | 02 The Honest Verdict | «Nota mea după testare» |
| Ma 10 «Rutina pe zone: ochi»; Vi 13 «Rutina de dimineață»; Haul BF (l.34, 44–46) | 04 Beauty Diaries | |
| Sa 14 «Am întrebat ChatGPT cum mă vede» (l.45) | 04 Beauty Diaries sau 05 Beauty Club (întrebarea e miezul) | ambiguu |
| Mi 04/Jo 05 postarea-întrebare skincare (l.141) | 05 The Beauty Club | «Ce produs ai recumpăra…» |
| Studio 1 «Singura culoare caldă» Dr. PAWPAW (STARE l.9) | 01 Beauty Stories | «produsele devin parte dintr-un moment» |
| «Beauty Experience-ul meu: 20 de minute» (idei l.39) | 01 Beauty Stories / 04 Diaries | |
| «Body oil sau body lotion?» (idei l.25) | 05 The Beauty Club | |
| Calendare GoodieBox/Sephora «ce e înăuntru», «Trusa» (idei, plan) | **fără rubrică clară**; 01 l.64 «nu transforma pagina într-un catalog» | D20 |
| Jo 19 sprâncene; Jo 12 setting vs fixing | NEVERIFICAT (brief necitit) | |
Observație: subiectele din profil §1 («calendare și box-uri») nu au loc în nicio rubrică 02 și nici în pilonii 01.

### 2.11 Greoi pentru agenți (dimensiune)
* `content_agent/CLAUDE.md` (~40 KB după ea; ~170 rânduri, multe >1.500 caractere): amestecă (1) rutare, (2) Pasul 0, (3) prioritate la conflict, (4) protocolul regulilor, (5) tabel «Loc unic» de 28 de rânduri, (6) flux, (7) ACTION, (8) structura proiectului. Singurii care îl citesc integral: orchestratorul și `auditor-reguli`.
* Un executant citește, înainte să scrie: GRESELI (30) + RC (43) + fișa (~100) + 2 secțiuni CLAUDE (~60 de rânduri lungi) + profil (69) + prompt (~160) + tone (100) + limba (✘) + reguli_imagini (60) + identitate (75) + content_strategy (182) + brand (82) + audience (36) + 9 secțiuni din verificare (~150) + log → **≈1.100+ rânduri, fără nicio linie din `abordare-noua/`**.
* `plan_continut.md` (201 rd.) conține 2 planuri + 3 bannere; `STARE.md` (~170+), `preferinte.md` (≥779).
* Ce se poate comprima fără pierdere: blocul «Terminologia» ×5, «PLATFORME» ×6, banner «Ordinea citirii» ×4, tabelul Loc unic (devine consecință a structurii țintă), istoricul regulilor șterse din `tone_of_voice.md` l.39–41 și GRESELI 22, cele 11 puncte din `verificare.md` §3b (mutate în fișa auditorului).

---

## 3. Contradicții dintre agenți (și între agenți și direcția nouă)
1. **Doar `director-marketing` citește `abordare-noua/`**; cei 12 ceilalți lucrează pe: public «fără limită» (RC §3), piloni vechi, platforme TikTok+IG, «Reels doar la cerere», «fără Story», 7 postări/săpt. Efect: director (rubrici v2) → executant (piloni vechi) → auditor (verifică pe GRESELI/RC vechi).
2. **Director vs `agent-stories`:** 01 cere Story-uri constante, standalone (poll, personal); `agent-stories.md` reg. 1–3 interzice orice temă care nu e un conținut existent; reg. 16 «Stories nu sunt parte principală».
3. **Director vs `agent-reels`:** 01 = 35% Reels; `agent-reels.md` l.14 «rare… nu se readuce în discuție», reg. 12 «nu presupune că fiecare item din plan e reel».
4. **`auditor-reguli` vs 00 l.5:** reg. 6 «profilul câștigă» + «BLOCANT dacă se bat»; 00 spune că abordare-noua câștigă fără confirmare. Auditorul ar marca BLOCANT ceva ce ea a rezolvat.
5. **`auditor-copywriting` (Partea B, GRESELI ✓/✗)** va marca ✗ orice text cu rubrici/produse reale la educațional / format nou, conform regulilor vechi (S1).
6. **Executanți (reg. «produse reale doar la EXPERIENȚĂ/MIXT»)** vs `reguli_imagini.md` §5b (educațional cu produse reale): 5 fișe + `identitate_vizuala` + `verificare` pe poziția veche.
7. **`creative-director`/`visual-designer` (Studio: vizual propriu) vs 04** — D9.
8. **`verificator-imagini`** (doar frontmatter citit) — **NEVERIFICAT**.
9. **`research`** — **NEVERIFICAT**; `visual-designer`, `arbitru`, `creative-director` — **NEVERIFICAT** pe conținut.

---

## 4. De PĂSTRAT (corect și valabil)
* `abordare-noua/00–05` (textul ei verbatim, inclusiv definițiile rubricilor).
* Nucleul GRESELI 1–10, 13–21, 23–24 (logică, prietenă, limbă, NEVERIFICAT, cauți înainte să ceri).
* RC §1 (ce nu se inventează), §4 (citire+dovadă), §5 (terminologia).
* `reguli_imagini.md` §2B–§5b (metoda ChatGPT, verificare mărită, regula 14.11).
* `tone_of_voice.md` (hook-uri; vocea; locul întrebării — regula nouă).
* `verificare.md` §0, §1, §5b–§6 (conținut, cu ajustările din 2.4).
* Fluxul scurt: executant → director (hook) → `verificator-fapte` → `auditor-copywriting` → Andreea → `verificator-imagini`; `arbitru`.
* Fișele de rol (structura 1–6 identică în toate); `agents-retrase/` ca arhivă.
* `outputs/` (livrabile) neatinse; `planuri/INDEX.md`, `arhiva/INDEX.md`.

## 5. De CORECTAT (util, dar formulat/aplicat greșit)
1. Cele 8 locuri S1 (produse reale la educațional) → una singură (`reguli_imagini.md` §5b), rest = trimitere.
2. `plan_continut.md` bannere (l.1, 3, 5, 7): un singur banner de pauză; planul 16–22.11 și 11–17.11 marcate «istoric, pe pauză».
3. `CLAUDE.md` «Calendar/plan: pauza SCOASĂ» → «plan pe PAUZĂ (14.11)».
4. «Cinci tipuri de conținut» → «Cinci formate»; adăugat «rubrică» în rutare și în șablonul brief (secț. 2.2).
5. Regula întrebării: `instagram_carousel_prompt.md` l.66, `auditor-copywriting.md` pct. 5(d); curățare `tone_of_voice.md` l.39–41 (păstrăm doar regula curentă).
6. «Dau note»: `director_marketing.md` l.87, `director-marketing.md` reg. 17, `plan_continut.md` l.13 → aliniate la 01/02.
7. `unelte.md` l.14; `reguli_imagini.md` l.11; `identitate_vizuala.md` l.51–54 — după D8.
8. `content_strategy.md`: piloni (l.104), ritm (l.11), Reels (l.7), plan implicit (l.37–48) — după D1/D2/D6; încorporat în blocul strategic.
9. `profil` §1, §2, §3, §8 — după D5/D7/D2/D3 (la cererea ei).
10. `brand.md`/`audience.md`: cifre în tabel cu dată + trimitere la 01 §2–3 (nu se rescriu cifrele fără captură; sursa e Insights 14.11).
11. `verificare.md` l.164 (frază necompletată), l.159 («stilul Glow Diary»), §3b → fișa auditorului.
12. `orchestrator.md` l.35; pas «Rubrica» în rutare.
13. `STARE.md`: titlu dublu («citește-mă primul» ×2), blocul de sus rămâne; istoricul → arhivă.
14. `auditor-reguli.md` reg. 6 → să trimită la ordinea din 00 l.5.

## 6. De ARHIVĂM (mutare, cu aprobare per fișier; nu ștergere)
| Ce | Unde | Motiv |
|---|---|---|
| `STARE.md` de la l.19 («Istoric») în jos | `outputs/arhiva/` (ex. `STARE-istoric-2026-10.md`) | jurnal, nu stare (~150 rânduri) |
| `plan_continut.md` secțiunile «PLAN ACTIV Mi 11–Ma 17» și «PLAN VECHI Mi 04–Ma 10» (l.7–200) | `outputs/planuri/` (există deja ciornele; INDEX) | planul e pe pauză; fișierul activ ar fi gol până la reluare |
| `outputs/rapoarte/*audit-reguli*` și `*audit-lot*`, `*audit-complet*`, `*corecturi*` (~20 fișiere, 06.10–13.11) | `outputs/arhiva/rapoarte/` | istoric de audit; **NU le-am citit** — doar numele |
| `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md`, `…2026-11-14-hook-uri-primele-2-secunde.md` | după D19 (alt folder sau arhivă) | E1, E2 |
| `context/preferinte.md` | arhive lunare, păstrând ultimele 30 de zile | jurnal ≥779 rânduri (D13) |
| `outputs/idei_in_asteptare.md` — secțiunile din 30.09–13.10 | nu mut; **NEVERIFICAT** (citit doar rd. 1–60) | |

## 6b. De ELIMINĂM (reguli duplicate/contradictorii/inutile; text, nu fișiere; după aprobare)
* Copiile D-1…D-9 (secț. 2.5), păstrând locul unic.
* Cele 5 copii ale paragrafului «Terminologia».
* Istoricul regulilor șterse din text activ (`tone_of_voice.md` l.39–41, GRESELI 22 «înlocuiește…»).
* Reguli fără proveniență confirmată (S10, S13) — **DECIDE ANDREEA D14** înainte de eliminare.
* **Niciun fișier propus pentru ELIMINARE.**

---

## 7. Modificări propuse pe agent
**Bloc comun (sursă unică, ≤40 rânduri), propus ca fișier nou `context/STRATEGIE-COMUNA.md`** — la care trimit toate cele 13 fișe cu o linie. Conținut (doar din ce a spus ea; ce nu a spus = «DECIDE»): (1) poziționare «Beauty fără filtru. Testez machiaje și skincare și spun sincer ce merită» (01 §1); (2) public (după D5); (3) cele 5 rubrici — trimitere verbatim la `02-rubrici-editoriale.md`, fără parafrază; (4) «rubrica = CE, formatul = CUM; întâi rubrica, apoi formatul; un carusel nu e rubrică; educaționalul poate intra în orice rubrică»; (5) identitate: recognoscibilitate (04), paleta de testat (03), direcția pe rubrici (03); (6) analiza de duminică (05); (7) platforme/ritm (după D3, D4, D6); (8) ordinea la conflict (00 l.5); (9) ordinea de citire.

### Tabel pe agent (✓ = fișa conține; ✗ = grep pe fișier: 0 apariții; N = NEVERIFICAT, fișier neciti integral)
| Agent | Poziționare «fără filtru» | Cele 5 rubrici | Rubrici ≠ formate | Identitate recognoscibilă / paletă / direcție pe rubrici | Reguli copywriting | Își cunoaște responsabilitățile | Dublează alt agent | Modificări propuse |
|---|---|---|---|---|---|---|---|---|
| director-marketing | ✗ (0) | ✓ parțial: citește folderul (l.63), dar șablonul de brief nu are «Rubrică» | ✗ (brief: «Pilon/Tip») | ✗ (citește `identitate_vizuala` veche + folderul) | ✓ | ✓ (rapoarte/plan/brief) | ✗ cu `creative-director` la «aleg idei» (Studio) | câmp «Rubrică/Format/Tip-sursă» în șablon; analiza de duminică în responsabilități (reg. nouă); reg. 17 «dau note»; bloc comun |
| agent-postare | ✗ | ✗ | ✗ (format «postare» = Agent 2) | ✗ (`identitate_vizuala` veche) | ✓ | ✓ | ✓ parțial: scrie promptul de poză (reg. 19) = zonă `agent-poza` | rubrica din brief; S1; bloc comun |
| agent-carusel | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ | idem; l.100 «tip: carusel, categoria» → coloane noi |
| agent-poza | ✗ | ✗ | ✗ | ✗ (paleta crem/neutru, reg. 20, vs 03) | ✓ | ✓ | ✓ parțial cu postare | idem; reg. 20 «paleta de bază crem/neutru» → după D16 |
| agent-reels | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ | D2 (35% vs «rare»); bloc comun |
| agent-stories | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ | D3: reg. 1–3, 16 vs 01 |
| auditor-copywriting | ✗ | ✗ | ✗ | N | ✓ | ✓ | ✓ parțial cu `verificator-fapte` (coerența, h) și cu `auditor-reguli` (fișiere vechi) | pct. 5(d) «nu se reia»; pct. 20/11 (proveniență, D14); verificare «rubrica e în brief» |
| verificator-fapte | ✗ | ✗ | ✗ | N | N | ✓ (rd. 1–40) | ✓ parțial | bloc comun (1 linie) |
| auditor-reguli | ✗ | ✗ | ✗ | N | N | ✓ | ✗ | reg. 6 «profilul câștigă» → 00 l.5; listă de citit + `abordare-noua/` |
| verificator-imagini | N | N | N | N | N | N | N | **NEVERIFICAT** (frontmatter) |
| arbitru | N | N | N | N | N | N | N | **NEVERIFICAT** |
| research | N | N | N | N | N | N | N | **NEVERIFICAT** |
| creative-director | N | N | N | N | N | N | N | **NEVERIFICAT** (D9) |
| visual-designer | N | N | N | N | N | N | N | **NEVERIFICAT** (D9, D16) |
Verificare minimă prin grep pe toate cele 13: `abordare-noua` → doar `director-marketing.md`; «Beauty Stories / Honest Verdict / Face-Off / Beauty Diaries / Beauty Club» → 0 în `.claude/`; «antracit / ivory / gri rece / teracot» → 0 în `.claude/` și `prompts/`.

---

## 8. Structura țintă (propunere; aprobare per pas)
1. **`/CLAUDE.md`** (≤40 rânduri): ce e repo-ul, rutarea pe FORMAT, «rubrica din brief», ordinea de citire unică.
2. **Strategie + identitate editorială (UN loc):** `context/abordare-noua/` (01–05, verbatim ale ei) + `context/STRATEGIE-COMUNA.md` (≤40 rd., blocul comun) ; `context/identitate_vizuala.md` rescris doar la cererea ei; `context/instagram_brand_strategy_profile.md`, `brand.md`, `audience.md`, `content_strategy.md` — părțile de strategie se absorb în 01/blocul comun (ÎMBINARE) sau se marchează «istoric».
3. **Reguli de proces (UN loc):** `content_agent/REGULI-PROCES.md` = ce rămâne din `CLAUDE.md` (Pasul 0, prioritate, BLOCANT, protocol) + GRESELI + RC, fiecare regulă o dată; `orchestrator.md` = flux; `verificare.md` = checklist; `unelte.md`.
4. **Fișe agenți** (≤40–50 rd. fiecare): rol, intrări, ieșiri, 1 linie către blocul comun și REGULI-PROCES.
5. **Prompturi** = metodă pe FORMAT; **context/** = tone, limba, reguli_imagini, hashtaguri, haine; **knowledge/** = fapte; **outputs/** = livrabile.
6. **Un singur jurnal:** `preferinte.md` (+ `STARE.md` scurt: ce e deschis acum).
7. **Ordinea de citire a agenților:** (1) `STRATEGIE-COMUNA.md` → (2) `REGULI-PROCES.md` (GRESELI) → (3) fișa → (4) prompt de format → (5) context specific rolului.
8. **Unde intră:** *rubricile* — câmp în brief și în rutare, în blocul comun (trimitere verbatim la 02); *recognoscibilitatea vizuală* — în `identitate_vizuala.md` (la cererea ei) și ca test al `verificator-imagini` (D16); *analiza de duminică* — secțiune în `director_marketing.md` (există, l.65–66) + rând în `orchestrator.md` (cine cere capturile); *educaționalul în orice rubrică* — câmpul «Tip-sursă» din brief rămâne separat (D1).

---

## 9. Plan de aplicare (pași separați, aprobabili; ordinea riscului)
| Pas | Ce | Fișiere atinse | Risc |
|---|---|---|---|
| P1 | Curățenie care nu schimbă sensul: banner unic de pauză în `plan_continut`; `CLAUDE.md` «Calendar/plan» și «Structura proiectului» (T1, T2); elimină istoric din `tone_of_voice.md` l.39–41; completează `verificare.md` l.164 cu «NEVERIFICAT» marcat sau o marchează «necompletată»; titlu dublu STARE | `plan_continut.md`, `content_agent/CLAUDE.md`, `tone_of_voice.md`, `verificare.md`, `STARE.md` | mic |
| P2 | Arhivări (per fișier, după «da»): STARE istoric; planuri vechi din plan_continut; rapoartele de audit vechi; E1, E2 | `STARE.md`, `plan_continut.md`, `outputs/rapoarte/*`, `knowledge/examples/*` | mic–mediu (T5) |
| P3 | Regula 14.11 aplicată uniform (S1): o regulă în `reguli_imagini.md` §5b, trimitere în 8 locuri | `identitate_vizuala.md`, `verificare.md`, 5 fișe, `instagram_carousel_prompt.md` | mic (decizia e a ei) |
| P4 | Regula întrebării (S3) + «dau note» (C10) aliniate | `instagram_carousel_prompt.md`, `auditor-copywriting.md`, `director_marketing.md`, `director-marketing.md`, `plan_continut.md` | mic |
| P5 | Creare `STRATEGIE-COMUNA.md` (bloc comun) + 1 linie în 13 fișe + `prompts/README.md` + ordinea de citire din `/CLAUDE.md`, `CLAUDE.md`, GRESELI banner | fișier nou + 13 fișe + 4 bannere | mediu |
| P6 | Rubrica ca axă: șablon brief (Rubrică · Format · Tip-sursă), rutare, log, plan — **după D1** | `director_marketing.md`, `director-marketing.md`, `CLAUDE.md`, `/CLAUDE.md`, `plan_continut.md`, `orchestrator.md` | mediu |
| P7 | Hotărârile strategice **după deciziile D2–D8, D11**: public, platforme, ritm, KPI, imagini | `profil`, RC §2–3, `content_strategy.md`, `brand.md`, `audience.md`, `unelte.md`, `reguli_imagini.md`, fișele afectate | mare |
| P8 | Identitate vizuală (recognoscibilitate, paletă, direcția pe rubrici) — **la cererea ei, după D9/D16** | `identitate_vizuala.md`, `reguli_imagini.md`, `studio_campanie.md`, `creative-director`, `visual-designer` | mare |
| P9 | Restructurare `CLAUDE.md` → `REGULI-PROCES.md` (T8: 13 fișe citesc secțiuni după titlu) | `CLAUDE.md`, GRESELI, RC, toate fișele | mare |
| P10 | Rulare `auditor-reguli` pe lot (după fiecare grup de pași aprobați) | raport nou | – |

---

## 10. Acțiuni care cer aprobarea ei
**Decizii (D):** D1 cum se așază axele (rubrică / format / tip-sursă / tip-obiectiv / pilon / categorie) și unde intră Studio · D2 Reels · D3 Stories · D4 TikTok · D5 public (RO 24–35 vs «fără limită») · D6 ritm 4 vs 7 și ora 14–16 · D7 KPI (vizualizări non-urmăritori vs salvări/urmăritori/≥100 persoane) · D8 poze reale: cine le face, cum intră · D9 Studio vs recognoscibilitate vizuală · D10 denumirile din 03 (Honest Reviews / Comparisons / Community) față de 02 · D11 numele public al brandului (SageBeauty / «Beauty fără filtru» / @andreea.sandu22) · D12 statutul lui 01 («neaprobat ca plan» vs «în vigoare») · D13 arhivarea `preferinte.md`, soarta `outputs/retro/` · D14 reguli fără proveniență (`auditor-copywriting` pct. 11/20, `verificare.md` l.164) · D15 limita «poziție, nu atac» la review negativ · D16 aplicarea paletei de testat și a «compoziție diferită pe slide» față de recognoscibilitate · D17 planul 16–22.11 și Studio Mi 18.11 (pauză vs planificat; limita Studio 1 vs 1–2) · D18 comentarii/comunitate (01 vs 14.11) · D19 E1, E2 · D20 calendare/box-uri/trusă: în ce rubrică (sau în niciuna).
**Pași de aprobat separat:** P1…P10, fiecare per fișier (arhivările P2: câte un «da» pe fișier).

---

## 11. Verificare de consistență — toți agenții folosesc aceeași structură editorială și aceleași definiții?
| Element | Rezultat |
|---|---|
| 5 rubrici (nume exacte din 02) în fișele agenților | ✗ (0 în `.claude/`; singura trimitere = director, folder) |
| Rubrică ≠ format în rutare/brief | ✗ |
| Poziționare «Beauty fără filtru» | ✗ (apare doar în `brand.md`, `preferinte.md`, 01) |
| Public țintă identic | ✗ (RC §3 ↔ 01) |
| Piloni/rubrici identici | ✗ |
| Platforme/Reels/Stories identice cu 01 | ✗ |
| Identitate vizuală recognoscibilă/paletă de testat | ✗ (0 în agenți/prompturi) |
| Regula educațional+produse reale identică | ✗ (8 locuri) |
| Regula întrebării identică | ✗ (2 locuri) |
| Pasul 0 / Fișa de surse identică | ✓ (aceeași formulare în fișe) |
| Reguli de copywriting identice | ✓ (trimit la `tone_of_voice` / `verificare`) |
| Flux de verificări (2 verificări) identic | ✓ |
| Rubrici notate în `log.md`, `plan_continut.md` | ✗ |

---

## 12. Citit / necitit (REGULI-COMUNE §4) și «verificare incompletă»
**Citit integral:** `abordare-noua/00–05`; `/CLAUDE.md`; `README.md`; `content_agent/CLAUDE.md` (text primit în context, citit integral; fără numere de rând); GRESELI; RC; `orchestrator.md`; `unelte.md`; `verificare.md`; `STARE.md` rd. 1–80; `preferinte.md` rd. 700–779; profil; `brand.md`; `audience.md`; `content_strategy.md`; `tone_of_voice.md`; `identitate_vizuala.md`; `reguli_imagini.md`; `plan_continut.md`; `prompts/director_marketing.md`; `prompts/README.md`; `prompts/instagram_carousel_prompt.md`; fișele `director-marketing`, `auditor-reguli`, `agent-carusel`, `agent-postare`, `agent-poza`, `agent-stories`, `agent-reels`.
**Citit parțial:** `auditor-copywriting` (rd. 1–70); `verificator-fapte` (rd. 1–40); `instagram_post_prompt.md` (rd. 1–40); `studio_campanie.md` (rd. 1–24 + grep); `idei_in_asteptare.md` (rd. 1–60); cele 2 fișiere din `knowledge/examples/` (primele rânduri); STARE rd. 1–80.
**NEVERIFICAT (necitit):** `verificator-imagini`, `arbitru`, `research`, `creative-director`, `visual-designer` (conținut); cele 5 fișe retrase (doar frontmatter); `instagram_photo_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`; `limba_romana_beauty.md`, `haine_folosite.md`, `hashtaguri.md`; `knowledge/*.md`, `knowledge/profil/README.md`, `examples/*README*`, `good_posts.md`, `bad_posts.md`, `curs/*`; `preferinte.md` rd. 1–699; `STARE.md` rd. 80+; `outputs/log.md`; briefurile/planurile din `outputs/` (doar nume prin Glob — respectând regula «nu citești outputs/ ca sistem»); mărimile în KB (fără shell). **Verificare incompletă** → nu dau verdict «CURAT»; verdictul CONFLICTE e valid, lista de probleme poate fi mai lungă.
**Limită:** fișierele necitite pot conține încă reguli vechi (rubrici, public, imagini); grep-urile din 2.4/2.5/7 acoperă tot `.claude/`, `prompts/`, `content_agent/*.md`, `context/*.md`, dar nu `knowledge/`.

## 13. Reguli verificate (✓/✗)
| Regulă | Rezultat |
|---|---|
| Nu am modificat/șters/mutat nimic (în afara acestui raport) | ✓ |
| Nu am citit/verificat conținut din `outputs/` (doar nume prin Glob/Grep) | ✓ |
| Nu am redenumit rubricile și nu le-am modificat definițiile | ✓ |
| Nu am ales între reguli care se contrazic (toate marcate DECIDE ANDREEA) | ✓ |
| Nu am decis cum se așază axa «tip-sursă» lângă rubrici/formate | ✓ (D1) |
| Fiecare conflict: citat A/B, loc, regula care câștigă, corectura | ✓ (secț. 2.1; locul exact acolo unde fișierul are numărotare de rând; pentru `content_agent/CLAUDE.md` după secțiune — fără numere de rând) |
| Conflicte nerezolvabile marcate BLOCANT | ✓ — **BLOCANT — CONFLICT REGULI:** C2/C19 (rubrici vs piloni vs tip-sursă), C3 (Reels), C4 (Stories), C1 (public), C14 (Studio vs recognoscibilitate), C7 (KPI) |
| «NEVERIFICAT» în verdict, nu doar la limite | ✓ |
| Verificarea completă declarată? | ✗ — declarat **incompletă** (secț. 12) |
| Am folosit exact cele 4 categorii (PĂSTRĂM/CORECTĂM/ARHIVĂM/ELIMINĂM) | ✓ |
| Nicio ștergere propusă fără aprobare per fișier | ✓ |
| Regula «Dezvoltarea observațiilor» (RC §1) nu se aplică fișei mele | nu se aplică |
| Pași aprobabili separat, în ordinea riscului | ✓ (secț. 9) |
