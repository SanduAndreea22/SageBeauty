# Audit fișier cu fișier, nr. 12: `content_agent/unelte.md` (15.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-15-2300-auditor-reguli-fisier-12-unelte.md` (cuvintele Andreei: «Vreau sa stergi tot ce tine de vechea abordare», «Eu as scoate tot ce contrazice abordarea noua», «verifice fișierele unul câte unul», «în corelație cu noua abordare», «Pornește pe unelte.md»). Domeniul: doar acest fișier, comparat cu tot `content_agent/context/abordare-noua/` (00–06), care câștigă la conflict, cu `content_agent/CLAUDE.md`, `REGULI-COMUNE.md` și `orchestrator.md` (aplicat azi, fișierul 11). N-am modificat nicio regulă, n-am atins `outputs/`, n-am făcut git. Rapoartele anterioare nu sunt suprascrise.

Numerotare: rândurile sunt cele din `content_agent/unelte.md` (r.1–29), citit integral cu `Read`.

## VERDICT: CONFLICTE (0 BLOCANT) — fără verdictul CURAT; verificare incompletă (secțiunea C)

- **Față de `abordare-noua/` (00–06):** nu există text-contra-text. Fișierul nu cere nimic din vechea abordare (piloni, procente, Story obligatoriu, Threads obligatoriu, comentariu fixat). «Threads» apare o singură dată (r.23), ca adnotare istorică. «Canva» apare de 3 ori (r.11, r.13, r.14), dar ca interdicție în vigoare (`reguli_imagini.md` §6), nu ca unealtă veche.
- **Punctul deschis din raportul 11 (r.11, r.13, fără pointer la sufixul `.derivat`):** confirmat, vezi pct. 1. Se extinde la r.12 (decupaje), care e tot material derivat.
- **BLOCANT:** niciunul. Nicio pereche de reguli ale ei nu se bate cap în cap în acest fișier.
- **NEVERIFICAT:** vezi C. În special cifrele 94%/91% din r.20 (sursa lor, `knowledge/produse_incercate.md` r.402, doar văzută prin grep), `verificare.md`, prompturile și fișele agenților (doar grep-uri țintite).

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. r.11, r.12, r.13 (retuș, decupaje, panoramă) vs `orchestrator.md` r.8 (sufixul `.derivat` și rândul în jurnal)**
- `unelte.md` r.11: «PIL (Python), originalul pastrat langa imaginea retusata, apoi `verificator-imagini` reverifica pe decupaj marit | orchestratorul | `context/reguli_imagini.md` §4; nu e Canva si nu e «editare»». r.12: «Decupaje marite ≥2x … | PIL (Python) | orchestratorul pregateste …». r.13: «PIL (Python), originalul păstrat lângă slide-urile tăiate … | orchestratorul | `prompts/studio_campanie.md`; nu e Canva și nu e colaj».
- `orchestrator.md` r.8 (aplicat 15.11): «Pregătirea mecanică … (decupaje, ecrane, marcaje `[CITAT SITE]`, retușul unei litere pe imagine și tăierea panoramei, cu originalul păstrat …) este permisă: originalul rămâne nemodificat, materialul derivat se salvează separat, lângă original, cu sufixul `.derivat` în nume, iar jurnalul înregistrează perechea original → derivat. Fișierele de flux `ecrane` și `-PENTRU-ANDREEA.md` au numele lor fixe și sunt exceptate de la sufix.»
- Rezultat: niciun rând din `unelte.md` nu pomenește sufixul, jurnalul sau pointerul spre «Limite de rol». Cine citește doar `unelte.md` (de exemplu pe r.13, la panoramă) salvează slide-urile fără sufix și fără rând în jurnal. Nu e contradicție de conținut, e o regulă care lipsește din copia operativă. Excepția `ecrane` / `-PENTRU-ANDREEA.md` nu privește aceste trei rânduri (niciunul nu produce un fișier de flux), deci pointerul nu are nevoie de ea.
- Câștigă: `orchestrator.md` r.8 (loc unic al limitelor de rol, `CLAUDE.md` «Loc unic»). Decizia ei din 15.11 (`preferinte.md` r.988: sufixul rămâne pentru decupaje/retuș/panoramă; ecranele și `-PENTRU-ANDREEA.md` exceptate; «Trimiterile din `unelte.md` și `reguli_imagini.md` … se fac la fișierele 12 și 6»).
- Corectură propusă (`content_agent/unelte.md`, coloana «Note» a r.11, r.12, r.13, la sfârșit): «Denumirea fișierului derivat (sufix `.derivat`) și rândul din jurnal: `orchestrator.md`, „Limite de rol”, pct. 2.» Text de aprobat de ea înainte de aplicare. Pentru `reguli_imagini.md` r.36–37 (fișierul 6 din registru) rămâne aceeași trimitere, la rândul lui.

**2. r.23 (nota despre platforme) vs `REGULI-COMUNE.md` §2 (loc unic) și r.19**
- `unelte.md` r.23: «Din 2026-09-27 Andreea publica pe TikTok + Instagram feed — fara Threads (randurile despre el au fost scoase); Stories doar in plan sau la cererea ei (14.11.2026).» r.19: «Publicare Instagram (feed) | aplicatia Instagram | Andreea | manual; max 5 hashtag-uri».
- `REGULI-COMUNE.md` r.18 (§2, loc unic): «TikTok + Instagram (feed și Reels). Fără Threads. Stories doar ca format propus de director în plan sau la cererea ei (Andreea, 14.11.2026).» `CLAUDE.md` r.3 și «Loc unic»: platformele au loc unic în RC §2; «Rândul dublu „Platforme” șters din tabelul „Loc unic”» (`preferinte.md` r.954–955, Andreea 15.11, AJ1–AJ2). `preferinte.md` r.889: «Reels se postează și pe TikTok (`unelte.md`)».
- Rezultat: (a) r.23 e o copie a locului unic și a rămas în urmă («Instagram feed» față de «feed și Reels»; r.19 la fel, deși r.17–18 și r.20 descriu Reels); (b) parantezele «(randurile despre el au fost scoase)» sunt adnotare istorică, aceeași categorie pe care ea a aprobat-o spre ștergere la fișierele 1, 3 și 11 (`preferinte.md` r.975–988, D1 «Da le ștergi»).
- Câștigă: `REGULI-COMUNE.md` §2 (loc unic). Ștergerea adnotării: decizia ei (Grupa 4).
- Corectură propusă (`unelte.md`): r.19 coloana «Unealta» «aplicatia Instagram (feed și Reels)»; r.23 înlocuit cu: «> Platforme și Stories: `REGULI-COMUNE.md`, secțiunea 2 (loc unic).» Notă pentru alt fișier: `.claude/agents/director-marketing.md` r.49 spune tot «Instagram feed» (se tratează la fișa lui din registru).

**3. r.20: cifre de performanță într-un fișier de unelte (94%, 91%), cu concluzie trasă dintr-o postare plătită**
- `unelte.md` r.20: «Pe TikTok ajunge la public nou: primul carusel 94% non-urmaritori, 91% femei [PLATIT: postare promovata; cifra organica de verificat]».
- Fișierul de unelte descrie «cu ce se execută fiecare pas și cine îl face» (r.3–4); o cifră de audiență nu e unealtă. Aceeași cifră, cu aceeași etichetă, e în `prompts/director_marketing.md` r.81 («primul carusel nou = 94% public nou pe TikTok [plătit: …]»); `knowledge/produse_incercate.md` r.402 conține «94%» (rând lung, necitit integral). Raportul din 14.11 a semnalat deja problema (`audit/2026-11-14-audit-reguli.md` r.187: «`unelte.md:19` conține cifre de performanță (94%, 91%) într-un fișier de unelte») și nu s-a tratat.
- `preferinte.md` r.168 (2.10, Andreea): cifrele postărilor promovate «NU se mai folosesc ca dovadă»; `REGULI-COMUNE.md` r.21 (§3): «Cifrele măsurate din statistici rămân doar ca date, nu ca țintă.» În `unelte.md` cifra e etichetată [PLATIT], dar propoziția din fața ei («ajunge la public nou») e prezentată ca fapt, cu cifra plătită drept dovadă. Cifre organice TikTok din `STARE.md` (de exemplu r.152: «99% non-urmăritori, 93% femei»; r.172: «97% non-urmăritori, 85% femei») arată că ideea se susține organic, deci propoziția nu are nevoie de cifra plătită.
- Câștigă: `preferinte.md` r.168 și `REGULI-COMUNE.md` §3. Ștergerea conținutului: decizia ei.
- Corectură propusă (`unelte.md` r.20, coloana «Note»): se șterge de la «Pe TikTok ajunge la public nou: …» până la capăt; rămâne «aceleasi imagini ca pe Instagram; agentul livreaza "Varianta TikTok" (titlu, caption scurt, 3-5 hashtag-uri, melodie propusă (titlu + artist, [DE APROBAT]))». Cifra rămâne în `director_marketing.md` / `produse_incercate.md` (fișierele lor din registru).

**4. r.9: «redă bine textul cu diacritice» vs GRESELI 23–24, `reguli_imagini.md` §3 și §5**
- `unelte.md` r.9: «**un prompt = o cerere = o imagine** — mai multe deodata dau colaj; redă bine textul cu diacritice».
- `GRESELI-CARE-NU-SE-REPETA.md` r.29–30 (reg. 23–24): se verifică mărit fiecare ă/â/î/ș/ț, «Caz: „după” a ieșit „dupâ”»; `reguli_imagini.md` r.30: «Scrisul mic … ChatGPT nu îl poate reproduce exact, de nicio dată»; `preferinte.md` r.538: sedilele rămase pe slide 2, 4, 5 la «Paleta de farduri». Aceeași afirmație optimistă e și în `prompts/instagram_carousel_prompt.md` r.96 («ChatGPT l-a redat corect, cu diacritice, la caruselul din 2026-09-23»).
- Rezultat: nota de la r.9 poate fi citită ca «nu mai e nevoie de verificare mărită» sau «diacriticele nu greșesc»; sursele ei arată contrariul. Nu e conflict text-contra-text (r.9 nu cere să se sară verificarea), ci o afirmație învechită care contrazice cazurile din GRESELI.
- Câștigă: GRESELI 23–24 și `reguli_imagini.md` §3, §5.
- Corectură propusă (`unelte.md` r.9, coloana «Note»): «… dau colaj; poate greși diacriticele și scrisul mic, de aceea se verifică mărit (`context/reguli_imagini.md` §5)». Aceeași corectură la `instagram_carousel_prompt.md` r.96 (fișierul lui din registru).

**5. r.14 vs r.15: regula pozei reale stă pe rândul «Text pe imagine», lângă metoda în care «imaginea postată e cea generată»**
- `unelte.md` r.14: «Text pe imagine | ChatGPT (textul in prompt) | Andreea | **fara Canva** (…); poza reala cu produse se poate posta doar daca directorul o pune in plan si ea aproba (15.11.2026; `reguli_imagini.md` §1)». r.15: «Imagini cu produsele ei reale … | ChatGPT, cu poza ei reala incarcata ca REFERINTA; imaginea postata e cea generata».
- `reguli_imagini.md` r.10–11 (§1): două cazuri distincte: poză reală fără produs (loc/moment, ex. Kong; poze cu fața ei când le dă ea) și poze noi făcute de ea (swatch-uri, 15.11) «se pot posta când directorul le pune în plan și ea aprobă explicit»; `preferinte.md` r.949 (aplicat și în `unelte.md`, AH).
- Rezultat: conținutul r.14 e corect față de §1, dar stă pe rândul greșit; r.15 («imaginea postată e cea generată») rămâne regula generală și nu spune că există această excepție, iar r.14 nu spune ce înseamnă «poza reala cu produse» (foto nouă făcută de ea). Cine caută «poza reală» în tabel poate citi r.15 ca interdicție totală. Nu e conflict (excepția e scrisă, cu sursă), e plasare ambiguă.
- Câștigă: `reguli_imagini.md` §1 (loc unic al imaginilor).
- Corectură propusă (`unelte.md`): din r.14 se scoate propoziția despre poza reală; la sfârșitul r.15, coloana «Note», se adaugă: «Excepție: pozele reale făcute de ea (ex. swatch-uri) se postează doar dacă directorul le pune în plan și ea aprobă (`reguli_imagini.md` §1).»

**6. r.21: lista evidenței incompletă față de `orchestrator.md`, plus adnotare istorică**
- `unelte.md` r.21: «`outputs/`, `outputs/log.md`, git (push pe `main`); **repo-ul (link dat de Andreea, 2026-10-07): https://github.com/SanduAndreea22/SageBeauty** (GitHub a mutat repo-ul de la „SageBeauty-”) | orchestratorul».
- `orchestrator.md` r.12 (pct. 6, excepții a): «fișierele de evidență: `outputs/log.md`, `STARE.md`, `context/preferinte.md`, `context/haine_folosite.md`, jurnalul delegărilor și statusul itemilor din tabelul de execuție din `context/plan_continut.md`»; r.13 (pct. 7) jurnalul delegărilor; `/CLAUDE.md` rădăcină: `STARE.md` actualizat la fiecare bloc, urcat pe `main`.
- Rezultat: două liste ale aceleiași evidențe care pot diverge; cea din `unelte.md` nu are `STARE.md`, `preferinte.md`, `haine_folosite.md`, jurnalul. Linkul e corect (`preferinte.md` r.240: «fara cratima finala»); parantezele «(GitHub a mutat …)» sunt adnotare istorică.
- Câștigă: `orchestrator.md` r.12 (loc unic).
- Corectură propusă (`unelte.md` r.21): «`outputs/`, git (push pe `main`); fișierele de evidență: `orchestrator.md`, „Limite de rol”, pct. 6 (a); repo-ul (link dat de Andreea, 2026-10-07): https://github.com/SanduAndreea22/SageBeauty». Ștergerea parantezei istorice: decizia ei (Grupa 4).

**7. r.19–20: numărul de hashtag-uri copiat în loc de trimitere**
- `unelte.md` r.19: «max 5 hashtag-uri»; r.20: «3-5 hashtag-uri». `CLAUDE.md` «Loc unic»: hashtag-uri max 5 → `context/tone_of_voice.md`; acolo (r.14): «Maximum 5 hashtag-uri pe postare»; «3-5» e scris în prompturi (`instagram_carousel_prompt.md` r.12, `instagram_post_prompt.md` r.17, `director_marketing.md` r.6, `agent-carusel.md` r.66, `director-marketing.md` r.49), nu în locul unic. `preferinte.md` r.943 (15.11, pct. 7): «orice hashtag, dar să aibă legătură cu contul» (nu schimbă numărul).
- Rezultat: nu e contradicție azi (3–5 intră în «max 5»), dar sunt două cifre copiate într-un fișier care nu e locul lor; dacă ea schimbă limita, `unelte.md` rămâne în urmă.
- Câștigă: `tone_of_voice.md` r.14 (loc unic).
- Corectură propusă (`unelte.md` r.19 și r.20): «hashtag-uri: `context/tone_of_voice.md`» în loc de «max 5 hashtag-uri» / «3-5 hashtag-uri».

**8. r.27: «il compara cu poza reala» fără actor clar**
- `unelte.md` r.27: «Nu genereaza imagini singur si nu vede rezultatul pana nu i-l trimite Andreea; cand i-l trimite, il compara cu poza reala inainte sa spuna „bun” (`context/reguli_imagini.md` §5).»
- `reguli_imagini.md` r.40–42 (§5) și `orchestrator.md` r.41: comparația o face `verificator-imagini`; orchestratorul pregătește decupajele și nu confirmă în locul lui (GRESELI 9, reg. 9). «Agentul» din r.27 poate fi citit ca orchestratorul.
- Câștigă: `reguli_imagini.md` §5.
- Corectură propusă (`unelte.md` r.27): «… cand i-l trimite, `verificator-imagini` il compara cu poza reala inainte sa se spuna „bun” (`context/reguli_imagini.md` §5).» Importanță mică.

### Rânduri comparate fără nepotrivire (verificate ✓)
- r.8 și r.16 («executantii nu cauta pe web»): ✓ `.claude/agents/agent-*.md` au `tools: Read, Write, Edit, Glob, Grep`; `research.md` are WebSearch, WebFetch.
- r.9 («un prompt = o cerere = o imagine»): ✓ `studio_campanie.md` r.79 și `visual-designer.md` r.27 (panorama = o singură imagine lată).
- r.10 (prompt complet din nou, fără editare prin ChatGPT) ✓ `reguli_imagini.md` r.33–35; excepția retușului local trimite corect la §4 și la rândul următor ✓; r.11 «Andreea, 22.10» ✓ `preferinte.md` r.506; retușul oferit primul (18.10) e în `reguli_imagini.md` r.36 și `agent-carusel.md` r.59, nu e nevoie de el în `unelte.md`.
- r.11 «`verificator-imagini` reverifică pe decupaj marit» ✓ `verificator-imagini.md` r.89 («RETUȘ POSIBIL … apoi te rulează din nou»), r.56 (nu retușează).
- r.12 ✓ GRESELI 23; r.13 ✓ `studio_campanie.md` r.79 și `orchestrator.md` r.52.
- r.15 (`/lifestyleshot`, metoda §2B, «agentul livreaza mereu prompt complet 2026-09-24») ✓ `reguli_imagini.md` r.18–24 și r.59–60; `preferinte.md` r.40.
- r.17–18 (colaj ChatGPT, video Gemini/CapCut) ✓ `instagram_reels_prompt.md` r.24, r.40, r.62, r.86; `agent-reels.md` r.12, r.36, r.86; `prompts/README.md` r.56; r.20 TikTok photo mode și video pentru Reels ✓ `preferinte.md` r.889.
- r.20 «melodie propusă [DE APROBAT]» ✓ `instagram_carousel_prompt.md` r.12, r.136.
- r.21 «push pe `main`» ✓ `orchestrator.md` r.29; linkul ✓ `preferinte.md` r.240.
- r.27–29 («Ce NU poate face agentul»): ✓ cu `CLAUDE.md` «Roadmap real» (generare imagini manuală, publicare manuală) și cu GRESELI 5, `reguli_imagini.md` r.8–9; nicio regulă imposibilă.
- Alinierea la `abordare-noua/`: `00` ✓ (nu se aplică la `unelte.md`); `01` §6 (Reels, produsul/textura/aplicarea) și §7 (AI instrument de design, fotografii reale) — `unelte.md` doar spune cine ce execută, nu ce arată reel-ul ✓; `02`–`06`: nu se aplică (rubrici, direcție vizuală, recognoscibilitate, analiza de duminică, brief Studio nu sunt unelte); statistici doar ca screenshot-uri (r.29) ✓ cu `05` (cifrele vin din capturile ei).
- Grep pe `Threads|Canva|Story|comentariu fix|piloni|Glow` în `unelte.md`: Threads r.23 (pct. 2), Canva r.11, r.13, r.14 (interdicție în vigoare, ✓), Story/Stories r.23 (✓ cu RC §2), restul 0.

### Grupa 2 — neconfirmate
- Cifrele 94% / 91% din r.20: prima, prin `produse_incercate.md` r.402 (rând lung, doar «94%» văzut prin grep); a doua, nicio apariție găsită în `produse_incercate.md`, `preferinte.md`, `log.md`, `STARE.md`. Nu pot confirma că cifra e înregistrată undeva ca măsurătoare cu sursă. Este un motiv în plus pentru pct. 3.
- Dacă `verificare.md` mai conține instrucțiuni de unelte divergente față de `unelte.md` (de exemplu ce face orchestratorul cu PIL): grep pe `Canva|PIL|Gemini|CapCut|WebSearch|Threads` în `verificare.md` a întors doar r.174, r.177–178; fișierul nu e citit integral.
- Dacă `.claude/agents/creative-director.md`, `visual-designer.md` și `agent-stories.md` spun același lucru despre unelte ca `unelte.md` (grep doar pe cuvinte-cheie; fișele necitite integral).
- Dacă în `preferinte.md` r.1–939 există reguli despre unelte (în afara celor găsite prin grep) care nu sunt reflectate în `unelte.md`.

### Grupa 3 — ipoteze
- Reels «generate cu AI din colajul de storyboard» (r.17–18) față de `abordare-noua/01` r.44 («Reels: … produsul, textura, aplicarea sau rezultatul, nu imagini decorative») și r.48 («AI rămâne instrument de design»): posibilă tensiune de principiu, nu text-contra-text (`unelte.md` descrie cine face ce, nu ce arată reel-ul). Aceeași ipoteză ca la rapoartele 3 și 11; de clarificat la `instagram_reels_prompt.md`, nu aici. `01` poartă statutul «neaprobat ca plan», dar `00` r.11 îl face direcție în vigoare pentru piloni/procente.
- `unelte.md` nu are un rând pentru scenele cu texturi, swatch-uri și aplicare (14.11, `reguli_imagini.md` r.12): probabil nu e nevoie, fiindcă r.15 (poza ei reală ca referință) acoperă metoda; ipoteză, nu lipsă confirmată.
- Fișierul pare întreținut prin adăugări succesive (22.10, 12.11, 15.11), de aceea punctele 2, 3, 6 vin mai degrabă din acumulare decât din contradicții unice.

### Grupa 4 — decizii care aparțin Andreei
1. **Pct. 3:** ștergerea propoziției cu cifrele 94%/91% din `unelte.md` r.20 (cifra rămâne doar în `director_marketing.md` / `produse_incercate.md`), sau păstrarea ei.
2. **Pct. 2 și 6:** ștergerea adnotărilor istorice din `unelte.md` (r.23: «randurile despre el au fost scoase»; r.21: «GitHub a mutat repo-ul de la „SageBeauty-”»), în linia deciziei D1 din 15.11 la fișierele 1, 3 și 11.
3. **Pct. 5:** locul regulii pozei reale (r.14 sau r.15).
4. **Textele exacte de aprobat înainte de aplicare (protocol, pașii 2–4):** pct. 1, 2, 4, 5, 6, 7, 8 (și 3 după decizia ei). Nicio decizie de fond nu blochează: toate sunt aliniere la locurile unice sau ștergeri.
5. **Recomandare de proces** (ca la fișierele 3, 4 și 11): după aplicare, grep pe tot repo-ul (în afara `outputs/`) pe formulările vechi înainte de «aplicat»: «Instagram feed», «redă bine textul cu diacritice», «94% non-urmaritori», «randurile despre el au fost scoase»; apoi rulez pe lotul atins.

## B. Ordinea de prioritate pe punct (`CLAUDE.md`, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `orchestrator.md` r.8 (loc unic) | Andreea 15.11 (`preferinte.md` r.988); `CLAUDE.md` «Loc unic» |
| 2 | `REGULI-COMUNE.md` r.18 (§2) | loc unic; Andreea 15.11 (AJ1–AJ2) și 14.11 (Stories) |
| 3 | `preferinte.md` r.168; `REGULI-COMUNE.md` r.21 (§3) | Andreea 02.10 și 14.11; ștergerea = decizia ei |
| 4 | GRESELI 23–24; `reguli_imagini.md` §3, §5 | Andreea 16.10 |
| 5 | `reguli_imagini.md` §1 | loc unic al imaginilor; Andreea 15.11 |
| 6 | `orchestrator.md` r.12 | loc unic |
| 7 | `tone_of_voice.md` r.14 | loc unic (`CLAUDE.md` «Loc unic») |
| 8 | `reguli_imagini.md` §5; `orchestrator.md` r.41 | Andreea 20.10 |

Niciun punct nu e conflict între două reguli la fel de noi ale ei; de aceea niciun BLOCANT.

## C. Fișiere citite

**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/unelte.md` r.1–29; cererea de azi r.1–31; `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–45; `content_agent/orchestrator.md` r.1–65 (forma aplicată azi).
- `content_agent/context/abordare-noua/` 01 (r.1–64), 02 (r.1–49), 03 (r.1–19), 04 (r.1–13), 05 (r.1–11), 06 (r.1–18).
- `content_agent/context/reguli_imagini.md` r.1–60; `content_agent/prompts/studio_campanie.md` r.1–94; `content_agent/context/instagram_brand_strategy_profile.md` r.1–69.
- `content_agent/delegari/jurnal-delegari.md` r.1–40; `content_agent/audit/fisier-11-orchestrator.md` r.1–148.
- `content_agent/CLAUDE.md` r.1–220: primit integral în mesajul de pornire al orchestratorului (nu cu `Read` în această rulare). `/CLAUDE.md` rădăcină și fișa mea: primite integral în mesajul de pornire.

**Parțial (intervale exacte):**
- `content_agent/context/preferinte.md`: r.44–46, r.166–169, r.498–507, r.884–891, r.940–988 (`Read`); în rest grep-uri pe «retuș», «plătit/promovat», «94 %», «unelte» (rezultate pe rândurile 40, 49, 190, 198, 201, 208, 240, 343, 367, 459–460, 506, 538, 850, 889, 949). R.1–43, 47–165, 170–497, 508–883, 892–939 necitite («la nevoie»).
- `content_agent/context/tone_of_voice.md` r.10–44 (`Read`); grep pe «hashtag» și «TikTok».
- Grep (doar liniile potrivite): `.claude/agents/*.md` (câmpurile `tools`, cuvintele Canva/Threads/PIL/Gemini/CapCut; `verificator-imagini.md` r.20, 38, 56, 66, 76, 88–89, 97), `content_agent/prompts/*.md` (3-5, melodie, Gemini/CapCut), `content_agent/verificare.md` (Canva/PIL/ChatGPT/Gemini/CapCut/Threads/WebSearch: r.174, 177–178), `content_agent/STARE.md` (r.14–16, 41, 63–65, 91–172 prin «non-urmăritori»), `content_agent/knowledge/produse_incercate.md` (doar «94%» pe r.402), rapoartele `audit/` (cuvântul «unelte»), `Glob` pe `abordare-noua/`.

**Necitite (motiv):** `content_agent/verificare.md` (doar grep), `context/identitate_vizuala.md`, `context/content_strategy.md`, `context/limba_romana_beauty.md`, `prompts/README.md`, `prompts/director_marketing.md` și cele 5 prompturi `instagram_*` (doar grep), tot `.claude/agents/` (14 fișe; doar grep, în afară de `tools:`/descrieri), `.claude/agents-retrase/`, `STARE.md` (doar grep), `knowledge/` (nu se aplică; doar un grep pe «94%»), `outputs/` (interzis fișei: conținut făcut), rapoartele `audit/fisier-01/02/03/04` (doar grep «unelte»). Motiv: cererea e pe un singur fișier (`unelte.md`), comparat cu `abordare-noua/` și cu locurile unice atinse de conținutul lui; copiile din fișierele necitite aparțin fișierelor următoare din registru. Lista obligatorie din fișa mea (tot `prompts/`, tot `.claude/agents/`, `verificare.md`, tot `context/` fără `preferinte.md`) nu e citită integral, deci **verificare incompletă**: nu dau CURAT. Declar completă doar comparația `unelte.md` cu `abordare-noua/` (00–06), GRESELI, REGULI-COMUNE, `orchestrator.md`, `reguli_imagini.md`, `studio_campanie.md`, profilul și `jurnal-delegari.md`.

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✓ nicio pereche de reguli ale ei care se bat cap în cap în `unelte.md`; ✗ pct. 4 (r.9 «redă bine textul cu diacritice» vs GRESELI 23–24, `reguli_imagini.md` §3) este o afirmație învechită, nu un conflict între reguli
- Reguli învechite: ✗ (pct. 2: r.23 «Instagram feed» + adnotare «randurile despre el au fost scoase»; pct. 4; pct. 6: «GitHub a mutat …»; pct. 3: concluzie din cifră plătită)
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ (pct. 1: sufixul/jurnalul lipsește din copia operativă; pct. 2: platforme; pct. 6: lista evidenței; pct. 7: hashtag-uri)
- Trimiteri rupte/imprecise: ✓ pentru ce am verificat (`reguli_imagini.md` §1, §4, §5, `prompts/studio_campanie.md`, `prompts/instagram_reels_prompt.md` există și spun ce citează `unelte.md`; linkul repo ✓ `preferinte.md` r.240); ✗ pct. 5 (plasarea r.14); NEVERIFICAT: conținutul exact al `knowledge/produse_incercate.md` r.402 și al `verificare.md` în afara grep-urilor
- Reguli imposibile: ✓ nicio regulă nu cere ceva ce echipa nu poate face (r.27–29 declară limitele; executanții nu au unelte web)
- Sursă și statut: ✓ regulile din `unelte.md` au Andreea + dată sau trimitere la locul unic (r.9–15, r.23); ✗ r.20 cifrele 94%/91% fără sursă clară în repo (Grupa 2)
- Aceeași sarcină, instrucțiuni diferite: ✓ pentru retuș, decupaje, panoramă, generare, cercetare, publicare (`unelte.md` coincide cu `reguli_imagini.md`, `orchestrator.md`, `studio_campanie.md`, `agent-reels.md`); ✗ doar pct. 2 (platformele: «feed» vs «feed și Reels»)
- Pasul 0 (tip → surse): nu se aplică (`unelte.md` nu conține reguli de tip de conținut sau surse)
- Aliniere la `abordare-noua/` (00–06): ✓ nicio cerință a vechii abordări; `00`–`06` comparate (Grupa 1, ✓ și Grupa 3)
- Reguli noi/schimbate cu sursă și statut: ✓ r.11 (Andreea 22.10, `preferinte.md` r.506), r.13 (12.11, `studio_campanie.md`), r.14 (15.11, `preferinte.md` r.949), r.23 (14.11); NEVERIFICAT pentru r.1–43, 47–165 etc. din `preferinte.md`
- BLOCANT marcat: ✓ niciun conflict nerezolvabil în siguranță
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓

## E. Pentru orchestrator
CONFLICTE, **0 BLOCANT**. 8 puncte (toate aliniere la locurile unice sau ștergeri de text învechit). Verificare completă doar pentru comparația `unelte.md` cu `abordare-noua/` (00–06), GRESELI, REGULI-COMUNE, `orchestrator.md`, `reguli_imagini.md`, `studio_campanie.md`, profilul și `jurnal-delegari.md`; NEVERIFICAT: fișierele din C necitite și `preferinte.md` în afara intervalelor.

- Punctul deschis din raportul 11 (r.11 și r.13): confirmat și extins la r.12 (pct. 1); textul de trimitere e propus.
- Decizii ale ei: pct. 3 (cifrele din r.20), pct. 2 și 6 (adnotările istorice), pct. 5 (plasarea pozei reale). Texte exacte de aprobat înainte de aplicare: pct. 1, 2, 4, 5, 6, 7, 8.
- Observație pentru fișierele următoare din registru: aceeași cifră 94% în `prompts/director_marketing.md` r.81; «Instagram feed» în `.claude/agents/director-marketing.md` r.49; «ChatGPT l-a redat corect, cu diacritice» în `instagram_carousel_prompt.md` r.96; trimiterea la `.derivat` în `reguli_imagini.md` r.36–37 (fișierul 6).
