# Verificarea finală, partea 2 din 3: contradicții între fișierele aliniate (19.11.2026)

Cererea: `delegari/cereri/2026-11-19-0700-auditor-reguli-verificare-finala-2-contradictii-intre-fisiere.md` (citită integral, executată doar partea 2). Nu am modificat nicio regulă, nu am atins `outputs/`, `knowledge/curs/`, `.claude/agents-retrase/`, rândurile istorice din `preferinte.md`. Partea 1 nu e reluată.

**Verdict: CONFLICTE, minore (9 puncte). Niciun BLOCANT.** În toate cazurile câștigă o decizie 14.11+ sau un loc unic; corecturile sunt de text. Două puncte au și o parte care ține de Andreea (7 și 5b).

Referința de câștig: `abordare-noua/00–06` + intrările din `preferinte.md` 14.11–19.11 (citite de la rd. 700 la capăt, rd. 1199).

## Contradicțiile (pe teme)

### Tema 2 — Reels
**1. Fața ei „mereu” în reel, dar regula nouă spune „doar când scena o cere”.**
- A: `verificare.md:178`: «promptul pentru colaj și promptul video pe scene, cu produsul real ca referință și fața ei de referință»; `context/brand.md:13`: «Reels-urile sunt generate cu AI din colajul de storyboard, cu produsul real și fața ei ca referință».
- B: `prompts/instagram_reels_prompt.md:39`: «poza ei de fata ca referinte» doar «cand scena o cere»; `:47`: «Fata (cand apare in reel)»; `:60`: «daca reelul are fata ta»; `agent-reels.md:31`: «un reel poate fi doar despre produs»; `:95`: «fața ei doar dacă apare».
- Câștigă: decizia 14.11 «unele postări pot fi exclusiv despre produs» (`abordare-noua/04`, rd. 11–13; `preferinte.md` rd. 804) + 18.11, comparația 27 (rd. 1131–1132: «fața ei apare doar când scena o cere»).
- Text propus: `verificare.md:178`: «...cu produsul real ca referință și, când scena o cere, fața ei de referință; un reel poate fi doar despre produs; fără text, logo sau filigran în plus.» `brand.md:13`: «...cu produsul real și, când scena o cere, fața ei ca referință; nu filmează nimic (Andreea, 14.11).»

**2. Platforme: «doar TikTok și feed-ul de Instagram» vs Reels.**
- A: `knowledge/profilul_meu.md:92`: «Platforme: doar TikTok și feed-ul de Instagram».
- B: același fișier, `:99` («Reels: se propun în plan»); `REGULI-COMUNE.md:18` (loc unic): «TikTok + Instagram (feed și Reels)»; `unelte.md:21–22`; `preferinte.md` rd. 888 (15.11: Reels se postează și pe TikTok).
- Câștigă: `REGULI-COMUNE.md` §2 + deciziile 14.11 (Reels în plan) și 15.11.
- Text propus: `profilul_meu.md:92`: «**Platforme:** TikTok și Instagram (feed și Reels). Fără Threads; Stories doar ca format propus în plan (14.11.2026).»

### Tema 3 și 6 — Studio și pauza planului
**3. Studio „când e în plan” vs „doar la cererea ei cât planul e pe pauză”.**
- A: `orchestrator.md:47`: «Un item Studio se pornește când e în planul aprobat de Andreea»; `:52`: «`director-marketing` decide ziua din plan și măsoară proba».
- B: `prompts/studio_campanie.md:23` și `:73`: «Cât planul e pe pauză (Andreea, 14.11), Studio pornește doar la cererea ei explicită; `director-marketing` nu propune slot și nu măsoară ritmul»; `creative-director.md:27`; `director-marketing.md:21, 30`.
- Câștigă: decizia 14.11 «Și pune planul pe pauză» (`preferinte.md` rd. 744–745; `CLAUDE.md`, «Calendar/plan») + locul unic `studio_campanie.md`.
- Text propus: `orchestrator.md:47`, după prima propoziție: «Cât planul e pe pauză (Andreea, 14.11), Studio pornește doar la cererea ei explicită.» `:52`: «...decide ziua din plan și măsoară proba, când planul e reluat; cât e pe pauză nu propune slot (`studio_campanie.md`).»

**6. Referințe la „coloana Brief”/tabelul din `plan_continut.md`, care nu mai există (nu e condiționat de „plan activ”).**
- A: `prompts/director_marketing.md:132–133`: «...adaugi calea in coloana "Brief" a itemului din `plan_continut.md`»; `instagram_photo_prompt.md:33–34`, `instagram_post_prompt.md:46–48`, `instagram_carousel_prompt.md:41–43`, `instagram_reels_prompt.md:33–34`: «daca itemul din `plan_continut.md` are un brief (coloana "Brief"...)»; `context/content_strategy.md:26–28`: «`plan_continut.md` tine planul curent (... un tabel de itemi...)».
- B: `context/plan_continut.md:1–3` (doar bannerul de pauză, fără tabel); `agent-*.md` și `director-marketing.md:84`: «doar dacă există plan activ»; `preferinte.md` rd. 1035 (17.11).
- Câștigă: decizia 14.11 (pauza) + 17.11 (`plan_continut.md` = ghid de pauză).
- Text propus: în `director_marketing.md:133`: «...și, dacă există plan activ, adaugi calea în coloana „Brief” a itemului din plan.»; în cele patru prompturi: «daca exista plan activ si itemul are un brief (...)». **Recomandare: nu se rescrie acum, ci odată cu aplicarea deciziei din 18.11 (fiecare plan = fișier propriu; `preferinte.md` rd. 1194), care atinge oricum aceleași locuri.**

### Tema 4 — Dovada pe tipuri
**4. «Dovada de încredere» fără clauza EDUCAȚIONAL.**
- A: `verificare.md:48`: «dacă brief-ul are câmpul „Dovada de încredere”: există cel puțin o dovadă reală (testat pe pielea ei, cumpărat de ea sau PR declarat...)».
- B: `prompts/director_marketing.md:111`: «doar EXPERIENTA/MIXT; la EDUCATIONAL: «niciuna» sau fapt cu sursa de la `research`»; `director-marketing.md:107`; `instagram_post_prompt.md:13`; `instagram_photo_prompt.md:16`; `agent-postare.md:44`; `content_strategy.md:114`; chiar `verificare.md:52` (Dovada: la EDUCAȚIONAL «doar din fapte publice cu sursă de la `research`»).
- Câștigă: decizia 15.11 «Dovada pe tipuri, varianta B» (`preferinte.md` rd. 993–994; `REGULI-COMUNE.md:11`, loc unic).
- Text propus: `verificare.md:48`, la sfârșit: «La EDUCAȚIONAL câmpul e „niciuna” sau un fapt cu sursă de la `research`, nu notele ei.»

**5. `profilul_meu.md`: «Ce merge cel mai bine» (cifră plătită, concluzii din septembrie).**
- A: `knowledge/profilul_meu.md:100–102`: «„Dau note”: 9,3% like-uri» și «conținutul cu produsele și cifrele mele reale bate sfaturile generale».
- B: `context/content_strategy.md:57`: «„Dau note BelleBox” (9,3% like) ... NU se folosesc ca dovadă» (plătit ≠ organic); `director-marketing.md:32` (regula 3); `abordare-noua/01-strategie-de-crestere.md:30–32` (cele mai bune rezultate de acum: comparația YSL 571, fotografia personală 524 etc.; subiectele educative se potrivesc poziționării); `content_strategy.md:54` («Problema reală bate lista de produse»).
- Câștigă: `content_strategy.md:57` / `director-marketing.md:32` (corectura plătit ≠ organic) pentru 9,3%; pentru restul, analiza din `abordare-noua/01` §4. `profilul_meu.md:3–4` spune singur: «dacă ceva diferă, sursa are dreptate».
- Text propus: 5a (clar): se șterge «„Dau note”: 9,3% like-uri». 5b (**decizia Andreei**): bulinele rămase se înlocuiesc cu «Ce merge, în datele din 14.11: `abordare-noua/01-strategie-de-crestere.md`, §4» sau rămâne «conținutul cu produsele și cifrele mele reale bate sfaturile generale» doar ca opinie veche din septembrie, cu data.

### Tema 9 — Roluri, cine citește ce
**7. Auditorul de copywriting și arbitrul: «01–06» în antet, dar nu în listă; selectiv în locul unic.**
- A: `.claude/agents/auditor-copywriting.md:7`: «`00-CITESTE-ma.md` (și 01–06 înainte de orice conținut sau plan)» și `arbitru.md:7`: «(și `01`–`06` înainte de orice conținut sau plan)».
- B: listele lor de citit nu conțin niciun fișier din `01`–`06` (`auditor-copywriting.md:181–193`; `arbitru.md:7`, restul propoziției); `REGULI-COMUNE.md:24`: «verificatorii, `research` și `visual-designer` citesc selectiv `01`–`06`, după lista din fișa ta» (aplicat 19.11, `preferinte.md` rd. 1198; ceilalți verificatori au listă selectivă: `verificator-fapte.md:71`, `verificator-imagini.md:65`).
- Câștigă: `REGULI-COMUNE.md` §4 (loc unic, aprobat 19.11); fișele care nu sunt numite acolo rămân neclare.
- Text propus (**Andreea confirmă dacă auditorul și arbitrul sunt „verificatori” la această regulă**): `auditor-copywriting.md:7` și `arbitru.md:7`: «`00-CITESTE-ma.md` (restul din `01`–`06` doar dacă textul verificat le atinge)»; iar în `REGULI-COMUNE.md:24` se adaugă «`auditor-copywriting`, `arbitru`» la lista verificatorilor.

### Altele
**8. `instagram_photo_prompt.md:87`: stiluri „autentic/editorial/lifestyle” rămase după ce stilul se alege după rubrică.**
- A: `prompts/instagram_photo_prompt.md:87`: «Realismul asta se aplică indiferent de stilul ales (autentic/editorial/lifestyle)»; `:26`: «stilul vizual potrivit fiecărui tip de postare».
- B: același fișier, `:60`: «Stilul și lumina se aleg după rubrica itemului (`abordare-noua/03`) și după brief»; `preferinte.md` rd. 1126 (18.11, comparația 25: «scoase „autentic / editorial / lifestyle” ca reguli de alegere»).
- Câștigă: `abordare-noua/03` + 18.11.
- Text propus: `:87`: «...indiferent de stilul ales (după rubrică și brief)»; `:26`: «...fiecărei rubrici».

**9. (Artefact, nu contradicție) `knowledge/profilul_meu.md:97–98`: fragment dublat și la persoana a treia.** Rd. 98: «reale. Trăsăturile ei rămân fidele și constante; restul poate varia (14.11.2026).» repetă sfârșitul rd. 97 («Trăsăturile mele rămân fidele...»). Text propus: se șterge rd. 98.

## Confirmări pe teme (consecvent, fără enumerare)
1. **Ordinea la conflict și excepția 14.11:** consecvent în `CLAUDE.md` («Prioritate la conflict»), `GRESELI` r.3, `REGULI-COMUNE.md` r.3, `arbitru.md` (rd. 3, 21, 31), `auditor-copywriting.md` (rd. 54, 177), `auditor-reguli.md` (rd. 22, 39–41), fișele executanților, `creative-director.md`/`visual-designer.md`, profilul (r.3). Fără contradicții. (Orchestratorul, rd. 23, nu repetă excepția, dar pct. 5, rd. 27, o spune; fără conflict.)
2. **Reels (în afară de 1–2):** fără vorbit/voce (18.11), colaj 5×3 + video ~10 s, VARIANTA TIKTOK, hashtag-uri max 5, AUDIO: consecvent în prompt, `agent-reels`, `unelte`, `tone_of_voice`, `verificator-imagini`, `CLAUDE.md`. Nicio urmă de avatar/ElevenLabs în regulile active.
3. **Studio (în afară de 3):** rubrica propusă de `creative-director`, fața ei (trăsături fidele; regula 8 exceptată), registrul de haine exceptat, panorama «3 slide-uri», etichete native AI, povești imaginare (D4): consecvent.
4. **Surse pe tip (în afară de 4–5):** consecvent în `CLAUDE.md` pct. 1–6, `REGULI-COMUNE.md` §1, `verificator-fapte`, `research`, `analiza_ten.md`, executanți.
5. **Poze reale/produse reale/poza lipsă:** consecvent (`reguli_imagini.md` §1/§5b, `identitate_vizuala.md`, `GRESELI` 5, `unelte.md`, `verificator-imagini`, executanți, prompturi).
6. **Plan (în afară de 3, 6):** planul făcut de Andreea și verificat de director, Stories doar în plan/la cererea ei: consecvent.
7. **Încheiere/întrebare/hook/hashtag-uri/caption:** consecvent (hook 1–2 propoziții, întrebare ușor de răspuns, max 5 hashtag-uri, 2–3 emoji; lungimea caption-ului doar în `tone_of_voice.md`).
8. **Rubrici/tip/format:** axe separate, rubrica în Fișa de surse și în log, «Beauty Stories» ≠ Stories: consecvent. Numele vechi de rubrici nu mai apar în regulile active.
9. **Roluri (în afară de 7):** orchestratorul nu scrie texte; limita de runde/BLOCANT/`arbitru`: consecvent între `CLAUDE.md`, `GRESELI` 8/11, `orchestrator.md`, `arbitru.md`, `auditor-copywriting.md`, `verificator-fapte.md`.

## Decizii care îi aparțin Andreei
- Punctul 7: auditorul și arbitrul citesc `01`–`06` integral, selectiv sau deloc.
- Punctul 5b: ce rămâne la «Ce merge cel mai bine» în `profilul_meu.md`.
- Punctul 6: se corectează acum sau odată cu aplicarea deciziei din 18.11 (recomandat: odată).

## Evidența citirii
**Integral:** `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00–06`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md` și `/CLAUDE.md` (primite în context, fără numere de rând; citările lor sunt pe titluri); `orchestrator.md`; `verificare.md`; `unelte.md`; `context/`: `instagram_brand_strategy_profile`, `tone_of_voice`, `identitate_vizuala`, `reguli_imagini`, `content_strategy`, `limba_romana_beauty`, `hashtaguri`, `brand`, `audience`, `plan_continut`, `haine_folosite`; `prompts/`: `instagram_reels_prompt`, `instagram_photo_prompt`, `instagram_post_prompt`, `instagram_carousel_prompt`, `instagram_stories_prompt`, `studio_campanie`, `director_marketing`, `README`; cele 14 fișe din `.claude/agents/` (`agent-postare` și `agent-poza` în două bucăți, 1–70 și 70–sfârșit); `knowledge/profilul_meu`, `despre_mine`, `profil_frumusete`, `analiza_ten`.
**Parțial:** `context/preferinte.md` rd. 700–1199 (sfârșit; reperul 14.11–19.11); `STARE.md` rd. 1–138 din 197 (partea activă; rd. 139–197 = istoric 08.11 și mai vechi, nu conține reguli).
**Necitite, cu motiv:** `preferinte.md` rd. 1–699 (mai vechi de 14.11, în afara referinței; cerut doar la nevoie); `outputs/`, `knowledge/curs/`, `.claude/agents-retrase/`, rapoartele din `audit/` (excluse de cerere).
**Căutări Grep suplimentare (fără lectură integrală a rezultatelor):** hashtag-uri/emoji, «într-un cuvânt», «culise», numele vechi de rubrici, «Andreea nu face poze», avatar/voce.

## Limite / NEVERIFICAT
- NEVERIFICAT: dacă `outputs/log.md` are coloana «Rubrica / unghi» (fișier din `outputs/`, exclus din cerere).
- NEVERIFICAT: `STARE.md` rd. 139–197.
- «Culise» apare încă în `CLAUDE.md` («Reguli de conținut», pct. 1, exemple de EXPERIENȚĂ: «rutină, culise, postare personală»), deși regulile «Culise» au fost șterse la 17.11. Nu e contradicție (numește un fel de conținut, nu o regulă); nu l-am inclus la contradicții. Notat aici pentru decizie, dacă vrea cuvântul scos.

## Reguli verificate
Tema 1 ✓ · Tema 2 ✗ (1, 2) · Tema 3 ✗ (3) · Tema 4 ✗ (4, 5) · Tema 5 ✓ · Tema 6 ✗ (3, 6) · Tema 7 ✓ (cu 8 la teme conexe) · Tema 8 ✓ · Tema 9 ✗ (7). Fiecare punct are cele două citate, fișier:rând, regula care câștigă și textul propus (cu excepția citărilor din `CLAUDE.md`, pe titluri). Nicio regulă modificată; nimic atins în afara acestui raport.
