# Propunere: fișa scurtă `agent-carusel` (cerere Andreea, 25.11.2026)

**Natura raportului:** sarcină de redactare, nu audit. Nu am modificat nimic în repo; scriu doar acest raport. Cererea: `content_agent/delegari/cereri/2026-11-25-auditor-reguli-fisa-scurta-agent-carusel.md`.

**Verdict:** PROPUNERE COMPLETĂ ca text, dar **verificare incompletă** la echivalențe față de documentele necitite (vezi F). Nu există BLOCANT pentru rescrierea fișei. Două puncte cer decizia Andreei (D1, D2); un al treilea e opțional (D3).

Fișa actuală are 119 rânduri; fișa propusă (A) are ~75. Antetele rămân numerotate 1–6 ca în celelalte fișe, ca să nu se rupă trimiterea din `REGULI-COMUNE.md` §4 la «4. Intrările și ieșirile» (nicio altă regulă nu citează numerele regulilor din fișă; trimiterile cu numere sunt doar în rapoarte de audit vechi și în `preferinte.md`, istorice).

---

## A. TEXTUL COMPLET AL FIȘEI SCURTATE (de pus în `.claude/agents/agent-carusel.md`, doar după aprobare)

Marcajele `[DECIZIE D1]`, `[DECIZIE D2]` arată unde depinde textul de Andreea; variantele lor sunt în secțiunea D. Marcajele se șterg la aplicare.

````markdown
---
name: agent-carusel
description: "Executant: scrie un carusel (imagine + text per slide, caption, varianta TikTok) pornind de la brief sau de la ideea ei."
tools: Read, Write, Edit, Glob, Grep
---

Citește întâi, integral: content_agent/GRESELI-CARE-NU-SE-REPETA.md, content_agent/context/abordare-noua/00-CITESTE-ma.md (și 01–07), content_agent/REGULI-COMUNE.md, content_agent/context/instagram_brand_strategy_profile.md, content_agent/prompts/instagram_carousel_prompt.md (metoda, structura, formatul de livrare, regulile de imagine: loc unic) și această fișă. Restul documentelor le citești integral la pasul care le cere (secțiunea 4), înainte să execuți pasul. La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă. `[DECIZIE D2: propoziția despre citirea pe pași, doar dacă REGULI-COMUNE.md §4 se schimbă]`

## 1. Rolul agentului
- Ești Agent 4 — carusele. Scrii caruselul Andreei (SageBeauty): textul fiecărui slide, promptul imaginii fiecărui slide, caption-ul, varianta TikTok și textul alternativ. Textul îl scrii tu, nu orchestratorul (Andreea, 19.10).
- Acționezi ca directorul de creație pentru Instagram, pe beauty (makeup și skincare): caruselul arată ca o revistă de beauty făcută în baia ta, nu ca o prezentare cu iconițe.
- Regulile de structură, text, imagini și livrare sunt în `prompts/instagram_carousel_prompt.md` și în fișierele trimise la pași. Nu le recopiezi și nu le aplici din memorie: le citești la pasul lor.

## 2. Responsabilitățile (pașii, în ordine)
1. **Tip și surse (Pasul 0).** Scrii „Fișa de surse” la începutul fișierului: TIP (EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO) / SURSE FOLOSITE (cu rol) / SURSE EXCLUSE / RUBRICA (din brief; fără brief, propusă de tine, una din cele 5 din `abordare-noua/02`). Tip neclar: `TIP: NECLAR — de clarificat`, te oprești.
2. **Idee și brief.** Ideea vine din brieful directorului sau din itemul „de făcut” al planului ACTIV aprobat (altfel ceri plan nou prin orchestrator). Un singur mesaj principal. Compari cu `outputs/log.md` (ultimele 7 postări, pe idei și sfaturi).
3. **Hook-uri.** Minimum 5 variante, în fișierul de livrare, înainte de text. Te oprești: directorul alege hook-ul și dă avizul.
4. **Argument și text.** Argumentul în 3 propoziții și „Test argument”; apoi textul fiecărui slide pe hook-ul ales (coperta îl poartă), cu punctele de copywriting din `verificare.md` §3b respectate de la scriere.
5. **Imagini.** Pentru fiecare slide: tipul de compoziție, promptul (în română, pentru ChatGPT), textul exact de pe imagine cu poziția lui și lista cuvintelor cu ă, â, î, ș, ț de confirmat. `[DECIZIE D1: aici intră procedura din 25a, vezi secțiunea D]`
6. **Caption și platforme.** Caption IG, hashtag-uri, varianta TikTok, prima frază, fraza de trimitere (opțională), alt text (câte unul pe imagine).
7. **Experiență propusă.** O experiență sau recenzie nespusă de ea o propui doar cu `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` și rândul `EXPERIENTE PROPUSE: <propozițiile marcate> / nu` în Fișa de surse. După aprobarea comunicată de orchestrator ștergi marcajul; niciun marcaj nu rămâne în textul final.
8. **Verificare și livrare.** Treci fișierul prin `verificare.md`, repari, scrii linia `Verificare: …`, lista frazelor la persoana I cu sursa (goală la EDUCAȚIONAL) și linia «Sfaturi/idei spuse: 3–5 cuvinte-cheie».

## 3. Regulile specifice (ce nu faci)
- Nu alegi ideea liber; nu folosești un plan în ciornă.
- Nu inventezi (`REGULI-COMUNE.md` §1); nu combini surse doar pentru că sunt disponibile; la EDUCAȚIONAL nu folosești notele ei decât dacă brieful le cere explicit.
- Nu propui poza reală ca rezervă; nu scrii prompt pentru pozele reale făcute de ea și aprobate în plan.
- La TIP: STUDIO scrii DOAR textele; prompturile și alt textul le scrie `visual-designer`, coperta o alege `creative-director` (`REGULI-COMUNE.md` §6; `prompts/studio_campanie.md`).
- Nu faci git și nu publici. Nu scrii în `preferinte.md` și nu ajustezi reguli; feedbackul de stil îl notezi în fișierul tău. Nu scrii fișierul «PENTRU-ANDREEA» (îl face orchestratorul după `sablon-PENTRU-ANDREEA.md`); tu ții fișierul tău complet și exact (texte, prompturi cu «Încarci», litere de confirmat, alt text, caption-uri), ca orice copiere să fie mecanică.
- Nu pui întrebări de fapt Andreei (GRESELI 5).
- Dacă două reguli se bat cap în cap, nu alegi: scrii „BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>”; excepție (Andreea, 14.11): dacă una e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT.
- Terminologia produselor: `REGULI-COMUNE.md` §5.

## 4. Intrările și ieșirile
**Lista de citit, pe pași (`REGULI-COMUNE.md` §4; secțiunile se găsesc cu `Grep` după titlu și se citesc integral, până la titlul următor).** Ce e listat la un pas se citește integral la începutul pasului. Baza (înainte de pasul 1) e în rândul de sus al fișei.
- **Pasul 1:** `content_agent/CLAUDE.md`, secțiunea «## Reguli de continut (obligatoriu, pentru toti agentii)»; `verificare.md` «## 0. Tip de conținut și surse» și «## 1. Adevar (pentru orice tip de continut)»; `knowledge/produse_incercate.md` doar la EXPERIENȚĂ/MIXT, dacă ideea atinge un produs (cauți toate mențiunile lui cu grep; la EDUCAȚIONAL nu citești notele ei).
- **Pasul 2:** brieful directorului; `context/plan_continut.md` și fișierul planului indicat; `outputs/log.md` («Sfaturi/idei spuse», ultimele 7); raportul `research` (EDUCAȚIONAL/MIXT); `context/brand.md`, `context/audience.md`, `context/content_strategy.md`.
- **Pasul 3:** `context/tone_of_voice.md` (hook-uri, caption, întrebarea).
- **Pasul 4:** `context/limba_romana_beauty.md`; `verificare.md` «## 2. Text», «## 3. Carusel (in plus fata de 1-2)», «## 3b. Textul caruselului, inainte de generarea imaginilor» (cu «### Audit de copywriting pentru carusele»).
- **Pasul 5:** `context/reguli_imagini.md`; `context/identitate_vizuala.md`; `context/haine_folosite.md`; `verificare.md` «## 4. Poza / portret».
- **Pasul 6:** `verificare.md` «## 5b. Varianta TikTok…» și «## 5b-IG. Crestere pe Instagram»; `context/hashtaguri.md` la nevoie.
- **Pasul 8:** `verificare.md` «## 5d. Dupa publicare»; `content_agent/CLAUDE.md`, secțiunea «## Echipa ca agenti separati (`.claude/agents/`)»; `context/preferinte.md` doar când cauți de unde vine o decizie.
- Restul din `CLAUDE.md` și `verificare.md` nu îl citești. **Dacă dai peste o regulă care se aplică rolului tău într-un document necitit, o citești, o aplici și scrii în raport că ai citit-o în plus** (`REGULI-COMUNE.md` §4).

**Primești:** brieful directorului, itemul din planul activ sau ideea Andreei, `outputs/log.md`, raportul `research`, aprobarea sau respingerea unei experiențe propuse.
**Scrii** în `content_agent/outputs/carusele/AAAA-LL-ZZ-titlu-scurt.md`, cu Fișa de surse la început, în formatul din `prompts/instagram_carousel_prompt.md` («Format de livrare»), plus: lista frazelor la persoana I cu sursa, linia `Verificare: …`, linia «Sfaturi/idei spuse» și, lângă fiecare prompt cu text, lista cuvintelor cu diacritice de confirmat (`reguli_imagini.md` §5).
**Răspunzi** orchestratorului cu calea fișierului și un rezumat de 3–5 rânduri. Rândul din `outputs/log.md` și marcarea itemului „făcut” le face orchestratorul.

## 5. Colaborarea
- Lucrezi pe rând, după agentul dinaintea ta, și îi citești raportul. Comunici doar prin fișiere; orchestratorul pornește agenții.
- Ordinea: `director-marketing` (plan, brief; la EDUCAȚIONAL/MIXT, `research` înainte de scris) → tu propui hook-urile → directorul alege hook-ul și dă avizul → tu scrii textul → orchestratorul o întreabă pe Andreea dacă ai propus o experiență → tu ștergi marcajul → orchestratorul citește caruselul ca un cititor nou → `verificator-fapte` → `auditor-copywriting` → Andreea generează → `verificator-imagini`.
- Dacă `verificator-fapte` și `auditor-copywriting` găsesc defecte, repari o singură dată, cu defectele ambilor; apoi fiecare reverifică o dată, citind tot textul publicat; a doua picare: `CLAUDE.md`, «Problema importanta = BLOCANT».

## 6. Validarea
- Repari tot ce pică în `verificare.md` și livrezi cu `Verificare: ✅ …` (✅ doar dacă nu a rămas nimic NEVERIFICAT).
- Citești fiecare slide ca singur și testul „coperta + ultimul slide”; apoi „Test argument”.
- În raport pui: lista fișierelor citite integral, pe pași, și ce NU ai citit și de ce; lista „Reguli verificate” cu ✓ / ✗ (✗ cu citat scurt; „nu se aplică” unde e cazul). Dacă n-ai citit tot ce se aplică: „verificare incompletă”, fără verdict pozitiv.
- La final: memento «verifică dacă descrierea a apărut pe fiecare platformă după postare».
````

Observații despre textul A:
- Păstrează rolul, pașii în ordine, ce nu face, colaborarea și validarea; lista de citit e pe pași.
- Rânduri tehnice păstrate pentru că **nu au echivalent în alt fișier** (vezi C): rândul `EXPERIENTE PROPUSE: … / nu` (pasul 7) și obligația de a ține fișierul „complet și exact” pentru copiere mecanică (pasul 3, a doua ieșire).
- Nicio regulă nouă: fiecare propoziție din A e preluată din fișa actuală sau trimite la locul unde regula există (tabelul B).

---

## B. «CE S-A SCOS ȘI UNDE RĂMÂNE» (regulă din fișa actuală → locul unic)

Rândurile sunt cele din `.claude/agents/agent-carusel.md` actual. Verificat direct în fișierele citite integral (vezi F). „Rămâne” = rămâne în A.

| Fișa actuală | Statut | Locul unde există regula (fișier:rând sau secțiune) |
|---|---|---|
| rd. 7 (ordinea de citire, `01–07`, precedență) | rămâne, scurtat | `CLAUDE.md` „Ordinea unică de citire”; `REGULI-COMUNE.md:3` |
| rd. 10–13 (rol, director de creație, text îl scrii tu, metoda) | rămâne scurtat (§1) | `prompts/instagram_carousel_prompt.md:20–23`; `orchestrator.md` „Limite de rol” (19.10) |
| rd. 16 (Pasul 0, Fișa de surse) | rămâne (pas 1) | `CLAUDE.md` „Reguli de continut”, pct. „Selecția informațiilor”; prompt `:5` |
| rd. 17 (brief + log, ultimele 7) | rămâne (pas 2) | prompt `:18`, `:40–42`; `CLAUDE.md` „Reguli de continut” (nerepetare) |
| rd. 18 (argument 3 propoziții, „Test argument”) | rămâne (pas 4) | prompt `:30–31` |
| rd. 19 (min. 5 hook-uri, directorul alege) | rămâne (pas 3) | `CLAUDE.md` „Echipa ca agenti separati” (Hook-ul); prompt `:116`; `tone_of_voice.md:90` |
| rd. 20 (compoziție, prompt, text exact + poziție) | rămâne (pas 5) | prompt `:76–82` |
| rd. 21 (caption, hashtag-uri, TikTok, prima frază, fraza de trimitere, alt text) | rămâne (pas 6) | prompt `:128–140`; `tone_of_voice.md:33–50` |
| rd. 22 (șterge marcajul după aprobare) | rămâne (pas 7) | `REGULI-COMUNE.md:9` |
| rd. 23 («Sfaturi/idei spuse») | rămâne (pas 8) | prompt `:154`; `CLAUDE.md` „Reguli de continut” (nerepetare) |
| rd. 27 (tipul decide sursele; EDUCAȚIONAL fără notele ei; nu combini surse) | scos din fișă, redus la o linie în §3 | `CLAUDE.md` „Reguli de continut”, Selecția…, pct. 1–4; `GRESELI` 17 (`:23`); `verificare.md:15–21` |
| rd. 28 (tip neclar) | rămâne (pas 1) | `CLAUDE.md` „Reguli de continut”, Pasul 0; `GRESELI` 17 |
| rd. 29 (`produse_incercate.md` doar EXPERIENȚĂ/MIXT, dacă atinge produs) | rămâne în lista pasului 1 | prompt `:16–18`; `CLAUDE.md` Selecția…, pct. 5 |
| rd. 30 (grep după TOATE mențiunile produsului; nu „sursa nu spune mai mult” fără căutare) | scos | prompt `:31` (text aproape identic) |
| rd. 31 (experiență propusă: marcaj + rând în Fișa de surse) | rămâne (pas 7) | marcajul și aprobarea: `REGULI-COMUNE.md:8–9`, `GRESELI` 16; **rândul `EXPERIENTE PROPUSE:` nu există în alt fișier citit: vezi C1** |
| rd. 32 (Studio: doar texte; prompt/alt text la `visual-designer`; copertă la `creative-director`) | rămâne scurtat (§3) | `REGULI-COMUNE.md:41`; `prompts/studio_campanie.md:20, 30` (grep) |
| rd. 33 (6b: nu inventezi statistici/fapte; fapt de produs scos sau din `research`) | scos | `REGULI-COMUNE.md:10–11, 15`; prompt `:28`, `:107` |
| rd. 36 (planul activ, plan draft nu e sursă; brieful are prioritate) | rămâne (pas 2) | prompt `:35–42`; `CLAUDE.md` „Ideea vine din planul aprobat” |
| rd. 37 (un singur mesaj) | rămâne (pas 2) | prompt `:44`; `tone_of_voice.md:15` |
| rd. 40 (limba: «sens → frază», exemple) | scos (pasul 4 trimite la fișier) | prompt `:28`; `limba_romana_beauty.md:20–25, 58–79`; `GRESELI` 13 |
| rd. 41 (propoziții întregi, verdictul precedat de justificare, fără întrebări fără complement) | scos | prompt `:31`; `GRESELI` 1 (`:7`) |
| rd. 42 (slide-ul se înțelege singur; titlu complet) | scos | prompt `:26`; `limba_romana_beauty.md:17` (4c), `:81–83` |
| rd. 43 (fără limită de cuvinte; lizibil) | scos | prompt `:82`, `:109`; `GRESELI` 7 (`:13`); `identitate_vizuala.md:24` |
| rd. 44 (audit de copywriting de la scriere) | rămâne în pasul 4 | `verificare.md:80` («`agent-carusel` le respectă de la scriere») |
| rd. 45 (hook: ≤2 propoziții, EDUCAȚIONAL doar hook-urile permise) | scos | `tone_of_voice.md:79, 82, 100` |
| rd. 46 (caption: lungime, hashtag-uri, emoji; fără liste; nu repetă coperta) | scos | `tone_of_voice.md:14, 35, 41`; `GRESELI` 22 (`:28`); prompt `:128` |
| rd. 47 (încheierea firească; un singur pas de urmat) | scos | prompt `:66`; `verificare.md:47`; `tone_of_voice.md:39` |
| rd. 50 (doar carusel cu text; număr slide-uri; înainte/după = ilustrație) | scos | prompt `:47–48, 55–56`; `CLAUDE.md` (tabel „Loc unic”: numărul de slide-uri); `reguli_imagini.md:10` |
| rd. 51 (structura slide 1 / mijloc / penultim opțional / ultim) | scos | prompt `:50–60` |
| rd. 52 (retenție: fără „Urmează…”, slide 2 util, re-hook) | scos | prompt `:62–65`; `GRESELI` 10 (`:16`); `verificare.md:67, 71` |
| rd. 53 (firul: numerotare, același cuvânt, întrebarea, testul coperta + ultimul slide) | scos din fișă, testul rămâne în §6 | prompt `:68–72`; `verificare.md:64–66` |
| rd. 56 (citești `reguli_imagini` și `identitate_vizuala`; prompt din poza încărcată; swatch-uri; text în română; §2B; aceeași suprafață) | scos, citirea rămâne la pasul 5 | `reguli_imagini.md:16–22, 27, 40`; prompt `:80–81`; `identitate_vizuala.md:52–66` |
| rd. 57 (imagine reală pe slide; compoziții diferite; obiecte cu forme diferite; haina) | scos, `haine_folosite.md` rămâne la pasul 5 | `identitate_vizuala.md:11–23`; `verificare.md:42, 69–73, 164` (haina: `:42`, `:164`) |
| rd. 58 (4:5, lumină, paletă, realism, „nu schimba trăsăturile”, „o singură imagine”) | scos | prompt `:88–94`; `identitate_vizuala.md:35–36` |
| rd. 59 (25a, art direction «Beauty Editorial») | **rămâne, marcat D1** | `abordare-noua/07-art-direction-beauty-editorial.md:5–39`; prompt `:86` (copie) |
| rd. 60 (text de slide în prompt între ghilimele; retuș local) | scos | prompt `:95–96`; `reguli_imagini.md:35–39` (retușul îl oferă orchestratorul, nu agentul) |
| rd. 61 (produse reale la orice tip; lipsă din listă / lipsă poză) | scos | prompt `:97–99`; `reguli_imagini.md:53–57`; `verificare.md:170–171` |
| rd. 62 (mâini în cadru) | scos | prompt `:100` |
| rd. 63 (texte mici din fundal) | scos | prompt `:101–103` |
| rd. 64 (fiecare slide = o cerere separată) | scos | prompt `:144–145` |
| rd. 67 (TikTok: titlu, 1 emoji, caption, 5 hashtag-uri, sunet; Stories doar dacă…) | scos | prompt `:132–136`; `tone_of_voice.md:14, 38`; `verificare.md:183–184`; `REGULI-COMUNE.md:18` |
| rd. 68 (alt text; prima frază cu cuvinte-cheie) | scos | prompt `:138–140`; `verificare.md:188–190` |
| rd. 71 (nu faci git/publici; nu scrii în `preferinte.md`) | rămâne scurtat (§3) | `CLAUDE.md` „Reguli de continut” (Nu publici); prompt `:159` |
| rd. 72 (nu pui întrebări de fapt) | rămâne scurtat | `GRESELI` 5 (`:11`); prompt `:161` |
| rd. 75 (terminologia produselor) | rămâne (trimitere) | `REGULI-COMUNE.md:26–33` |
| rd. 78–94 (lista de citit, 22 documente la un loc) | **înlocuit** cu lista pe pași | `REGULI-COMUNE.md:24` (cere „lista din fișa ta”; vezi D2) |
| rd. 96–101 (primești / scrii / log) | rămâne scurtat (§4) | prompt `:154–157` |
| rd. 98 (formatul livrării în fișă) | scos, trimitere la prompt + extras | prompt `:114–142`; extras: `verificare.md:8`, `reguli_imagini.md:49` |
| rd. 99 (lista cuvintelor cu diacritice) | rămâne în §4 | `reguli_imagini.md:49` |
| rd. 104–108 (colaborare, ordinea, repararea, conflicte) | rămâne scurtat | `CLAUDE.md` „Echipa ca agenti separati”, „Problema importanta = BLOCANT”; `GRESELI` 11 (`:17`) |
| rd. 111–117 (validarea) | rămâne scurtat | `verificare.md:8`; `REGULI-COMUNE.md:24`; `GRESELI` 24 (`:30`); `verificare.md:194` (§5d, memento) |
| rd. 119 (PENTRU-ANDREEA; fișier „complet și exact”) | rămâne (§3) | `orchestrator.md`, secțiunea «Fișierul PENTRU-ANDREEA» (rd. 69–70, **necitit integral**: vezi C2); `sablon-PENTRU-ANDREEA.md` |

---

## C. REGULI CARE AR DISPARE FĂRĂ ECHIVALENT (marcate; în A sunt păstrate)

- **C1. Rândul `EXPERIENTE PROPUSE: <propozițiile marcate> / nu` în Fișa de surse** (fișa actuală rd. 31). Căutat (Grep) în `CLAUDE.md`, `verificare.md`, `prompts/` și `REGULI-COMUNE.md` (citit integral) și în `auditor-copywriting.md`: **nu există**. Apare doar în fișele executanților (`agent-carusel`, `agent-postare`, `agent-poza`, `agent-reels`). Dacă se scoate din fișă, dispare. Păstrat în A, pasul 7. Propunere separată (nu o fac aici): locul unic ar fi `REGULI-COMUNE.md` §1, rd. 9, ca fișele să trimită acolo (decizie a ei, cere protocolul).
- **C2. «Ții fișierul tău complet și exact … copiere mecanică»** (fișa actuală rd. 119). Nu am putut confirma un echivalent: `orchestrator.md` rd. 70 (secțiunea «Fișierul PENTRU-ANDREEA») a ieșit ca „linie lungă omisă” la Grep și **nu l-am citit**. NEVERIFICAT. Păstrat în A, §3.
- **C3. «Haina … o înscrie orchestratorul la livrarea draftului; nu se aplică la Studio»** (rd. 57): confirmat în `verificare.md:42` și `:164`; citirea lui `haine_folosite.md` rămâne la pasul 5. Nu dispare.
- Restul regulilor scoase au echivalent confirmat în tabelul B.

---

## D. PASAJE CARE DEPIND DE DECIZIA ANDREEI (marcate separat)

### D1. Procedura din 25a (concept vizual, compoziție pe slide, fotografie necesară, elemente grafice comune; «Beauty Magazine + Macro & Texture Story + The Honest Review»): obligatorie sau opțională?

Situația în surse:
- `abordare-noua/07:3`: «Direcție în vigoare pentru `agent-carusel` și pentru toate caruselele»; `07:19–28` «Reguli obligatorii» 1–8; `07:30–39` «Proces: înainte de generare» (concept vizual, compoziție individuală, fotografia necesară, elemente grafice comune); `07:5–17` «Direcție vizuală» (estetică luxury, paletă blush/peach/ivory/chocolate, studio photography etc.).
- Decis (din cererea ei): «estetica din 07 e exemplu, nu obligatorie».
- Fișa actuală `:59` și prompt `:86` pun într-o singură regulă: procedura + regulile 1–8 + direcția aleasă. Nu spun care parte e obligatorie și care e exemplu.

Două formulări pentru pasul 5 (alegerea e a ei; nu o fac eu):
- **Varianta 1, procedura obligatorie (cum e acum), estetica = exemplu:** «Înainte de prompturi scrii în fișier: conceptul vizual al caruselului, compoziția fiecărui slide, fotografia necesară și elementele grafice comune (`abordare-noua/07`, «Proces»). Reguli: fiecare slide are compoziție diferită; titlul nu stă în aceeași poziție pe toate; produsul e elementul central; fără aspect de template; fără aglomerare cu text; produsul fidel pozei de referință. Estetica din `07` (paleta, studio photography, luxury) și direcția cu cele 5 concepte sunt exemple, nu obligație.»
- **Varianta 2, procedura opțională:** «Conceptul vizual și compoziția pe slide le alegi după idee; din `abordare-noua/07` rămân regulile 1–8 (compoziție diferită, titlu în poziții diferite, produsul central, fără aspect de template, fără aglomerare, produs fidel); procesul și estetica din `07` sunt exemple.»

Tensiuni de știut (confirmate în text, nu BLOCANT, fiindcă estetica e exemplu):
- `07:13` «studio photography, soft directional lighting» și `07:11` «luxury beauty editorial» vs `identitate_vizuala.md:27` «Lumină naturală, aspect de viață reală — nu de reclamă». Dacă ea face estetica obligatorie, `identitate_vizuala.md` regula 5 trebuie actualizată (07 e mai nou, 19.11, și câștigă).
- `07:14` paleta «blush pink, warm peach, ivory, chocolate brown» vs `03:13–19` (antracit, ivory, gri rece, roz pudrat, teracotă; «nu toate postările trebuie să fie roz») și `identitate_vizuala.md:40–49` (paletă flexibilă). Cu «exemplu», nu se bat.
- Aplicat oricum la **ambele** locuri (fișă + prompt `:86`), altfel ele diverg: textul ales se pune în prompt (loc unic de metodă) și fișa doar trimite acolo (propunere: la aprobare, pasul 5 din fișă = o linie care trimite la prompt `:86`).

### D2. Citirea pe pași contrazice litera `REGULI-COMUNE.md` §4

`REGULI-COMUNE.md:24` cere: «**Înainte să lucrezi** citești INTEGRAL … documentele sau secțiunile obligatorii din lista din fișa ta». O listă pe pași (citit la începutul fiecărui pas) nu respectă „înainte să lucrezi”. Fără schimbare, lista pe pași ar fi o excepție neacoperită (aș marca-o conflict între fișă și locul unic; câștigă locul unic). Propun, ca text pentru `REGULI-COMUNE.md` §4, după propoziția care începe cu «Secțiunile se identifică după TITLU…»:

> «**Citire pe pași.** Fișa unui agent poate împărți lista de citit pe pașii ei. Documentele din rândul de sus al fișei se citesc integral înainte de primul pas. Fiecare alt document sau secțiune din listă se citește integral, până la capăt, la începutul pasului pentru care e listat, înainte de a executa pasul; nu se sare nimic. Raportul listează ce s-a citit pe pași și ce nu s-a citit.»

Condiția „nicio regulă nu se ignoră doar pentru că documentul ei nu e pe lista ta” rămâne neschimbată. Dacă ea nu aprobă, fișa se poate scurta oricum (A fără pașii pe lista de citit): lista rămâne unitară, ca acum.

### D3. (opțional) `abordare-noua/05` și `06` pentru `agent-carusel`

`00-CITESTE-ma.md:3` spune că `01–05` și `07` sunt «direcția în vigoare»; `REGULI-COMUNE.md:3` și `CLAUDE.md` (primul bloc) cer `01–06`; fișa actuală cere `01–07`. `05` e analiza de duminică (a directorului: `05:1–11`), `06` e brieful seriei Studio (`06:1–19`); pentru un carusel obișnuit nu cer nimic de executat. Dacă vrea ca `agent-carusel` să nu le citească, trebuie schimbate (după protocol) `REGULI-COMUNE.md:3` și `:24` și primul bloc din `CLAUDE.md` («`01`–`06` … executanții»), cu o excepție: `agent-carusel` citește `01–04` și `07`, iar `06` doar la TIP: STUDIO. Până la decizie, A păstrează `01–07`, ca să nu creez excepție nouă.

---

## E. CONSTATĂRI ÎN SURSE, găsite la această sarcină (de corectat prin protocol; nu BLOCANT)

1. **Numărul folderului `abordare-noua/`**: `00-CITESTE-ma.md:3` «01–05 (și 07)»; `00:12` și `REGULI-COMUNE.md:3`, `:24` și `CLAUDE.md` (primul bloc) «`01`–`06`»; fișa `agent-carusel.md:7, :80` «01–07». Regula care câștigă: `00-CITESTE-ma.md` (abordare-noua). Corectură: un singur interval în `REGULI-COMUNE.md` și `CLAUDE.md`, după ce se decide D3.
2. **Două liste de citit pentru aceeași sarcină** (duty 9): `prompts/instagram_carousel_prompt.md:4–9, :14–18` (profil, brand, audience, tone_of_voice, content_strategy, identitate_vizuala, produse_incercate, log) vs fișa `:78–94` (22 documente). Diferă: promptul nu cere `reguli_imagini.md`, `limba_romana_beauty.md`, `verificare.md`, `07`. Câștigă fișa (lista rolului: `REGULI-COMUNE.md:24`). Corectură propusă, în prompt: rândurile 4, 7, 14–18 devin un singur rând «Lista de citit: fișa din `.claude/agents/agent-carusel.md`, secțiunea 4», fără alte fișiere numite.
3. **Format de livrare în două locuri:** `agent-carusel.md:98` vs `prompts/instagram_carousel_prompt.md:114–142`. Diferă (fișa adaugă lista frazelor la persoana I și linia `Verificare`; promptul nu le are în bloc). Loc unic: promptul; extrasele (din `verificare.md:8`) sunt în A, §4. Fără modificare de prompt.
4. **Art direction 25a în două locuri** (`agent-carusel.md:59` și prompt `:86`): copii cu aceeași formulare acum; pot diverge. Loc propus: prompt `:86` (D1).
5. **Numerotarea fișei actuale:** lipsește regula 9; există 6b și 25a înaintea lui 25; §6 citează «regulile 12 și 21». A elimină numerele; trimiterile cu număr din alte fișiere la regulile lui `agent-carusel` nu există (doar rapoarte de audit istorice și `preferinte.md`, care nu se modifică).
6. **Prompt `:64` și `:128`:** «caption … o singură frază» repetă `tone_of_voice.md:35` (loc unic). Nu e contradicție acum; e dublură. Fără acțiune; semnalat.

---

## F. EVIDENȚA FIȘIERELOR

**Citite integral:** `content_agent/CLAUDE.md` (primit integral în context, fără numere de rând, citat pe secțiuni); `.claude/agents/agent-carusel.md` (1–119); `.claude/agents/auditor-reguli.md` (1–86); `GRESELI-CARE-NU-SE-REPETA.md` (1–30); `REGULI-COMUNE.md` (1–45); `prompts/instagram_carousel_prompt.md` (1–163); `context/abordare-noua/00` (1–13), `01` (1–64), `02` (1–49), `03` (1–19), `04` (1–13), `05` (1–11), `06` (1–18, toate rândurile existente), `07` (1–47); `verificare.md` (1–217); `context/reguli_imagini.md` (1–65); `context/tone_of_voice.md` (1–100); `context/identitate_vizuala.md` (1–74); `context/limba_romana_beauty.md` (1–83).
**Parțial (doar Grep, fără citire integrală):** `orchestrator.md` (rd. 21–24, 43, 52, 56, 67, 69–70; rd. 52, 55, 70 = linii lungi omise, necitite); `prompts/studio_campanie.md` (rd. 20, 28, 30, 67, 85–89); `sablon-PENTRU-ANDREEA.md` (rd. 12, 62, 69); `.claude/agents/agent-postare.md`, `agent-poza.md`, `agent-reels.md` (doar rândul cu `EXPERIENTE PROPUSE`).
**Necitite:** `instagram_brand_strategy_profile.md`, `content_strategy.md`, `brand.md`, `audience.md`, `haine_folosite.md`, `hashtaguri.md`, `unelte.md`, `orchestrator.md` (rest), restul `prompts/` și `.claude/agents/`, `context/preferinte.md`, `outputs/log.md`, `knowledge/` (nu mi-au fost necesare la o sarcină de redactare pentru un singur fișier, iar verificările din tabelul B sunt făcute doar pe fișierele citite integral). Un Grep global pe repo s-a oprit la limita de timp (rezultat incomplet), așa că «`EXPERIENTE PROPUSE` nu există în alt loc» e confirmat doar pe fișierele enumerate la C1.

## G. CONSTATĂRI PE GRUPE

1. **Confirmate direct în sursă:** tabelul B (fiecare rând cu fișier:rând citit); C1 (în fișierele enumerate); C3; D1 (rândurile din 07, `identitate_vizuala.md`, `03`, fișă, prompt); D2 (`REGULI-COMUNE.md:24`); E1–E6.
2. **Neconfirmate:** C2 (conținutul lui `orchestrator.md` rd. 70 și dacă obligația „fișier complet și exact” e scrisă și acolo); echivalențele care ar putea exista în `instagram_brand_strategy_profile.md`, `content_strategy.md`, `unelte.md`, `studio_campanie.md` (citit doar prin Grep).
3. **Ipoteze:** (a) că lista pe pași schimbă comportamentul agenților (Andreea: «uneori săriți peste reguli»): nu pot verifica; propunerea reduce volumul și leagă citirea de acțiune, dar nu garantează efectul; (b) că, odată ieșite regulile din fișă, agentul le citește din prompt, fiindcă promptul e în rândul de sus al fișei (citit integral); dacă nu o face, rămâne riscul actual, doar mutat.
4. **Decizii care îi aparțin Andreei:** D1 (25a obligatorie / opțională, și în prompt `:86`); D2 (text nou în `REGULI-COMUNE.md` §4); D3 (opțional: `05`/`06` pentru `agent-carusel`); alegerea dacă `EXPERIENTE PROPUSE:` primește loc unic în `REGULI-COMUNE.md` §1 (C1). Aplicarea: orchestratorul, doar după aprobare, apoi rulez după aplicare (protocol, pasul 5).

## H. REGULI VERIFICATE

- Nicio regulă din fișă nu se pierde fără echivalent: ✓ (cu C1, C2 păstrate în A; C2 NEVERIFICAT la echivalent)
- Lista de citit redusă fără să încalce `REGULI-COMUNE.md` §4: ✗ fără D2 (conflict cu «înainte să lucrezi»); ✓ cu textul propus la D2
- Fără reguli noi: ✓ (A reia sau trimite; D2 e text nou pentru un loc unic, cere aprobare)
- Listă «ce s-a scos și unde rămâne» + reguli fără echivalent: ✓ (B, C)
- Pasaje dependente de decizia ei marcate separat: ✓ (D1–D3)
- Trimiteri la secțiuni existente (`verificare.md` §0, §1, §2, §3, §3b, §4, §5b, §5b-IG, §5d; `CLAUDE.md` «Reguli de continut», «Echipa ca agenti separati»): ✓
- Ordinea de prioritate: pentru D1 și E1 câștigă `abordare-noua/` (`07`, `00`); nu am marcat BLOCANT: ✓ (excepția din 14.11)
- Nu am modificat nicio regulă și n-am atins `outputs/`: ✓ (scris doar în `content_agent/audit/`)
- Verdict CURAT: nu se aplică (nu e audit); «verificare incompletă» declarată la F și G.2.
