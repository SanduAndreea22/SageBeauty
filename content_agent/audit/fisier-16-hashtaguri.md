# Audit fișierul 16: `content_agent/context/hashtaguri.md` (17.11.2026)

Cererea: `content_agent/delegari/cereri/2026-11-17-1530-auditor-reguli-fisier-16-hashtaguri.md` (nemodificată). Domeniu: doar `context/hashtaguri.md` (18 rânduri), în corelație cu `abordare-noua/` (câștigă), `tone_of_voice.md`, `CLAUDE.md`, `REGULI-COMUNE.md`, GRESELI, `verificare.md`, `studio_campanie.md`.

## Verdict

**CONFLICTE minore, fără BLOCANT.** Nu există nicio contradicție între `hashtaguri.md` și o decizie a Andreei. Sunt 5 puncte de curățenie (dubluri, formulare, o secțiune fără conținut, o lipsă față de Studio) și 2 decizii care îi aparțin ei.
**Acoperire: NEVERIFICAT parțial.** N-am citit integral toate fișierele din lista obligatorie (vezi evidența). Pentru fișierul cerut am verificat prin Grep toate locurile unde apare «hashtag»/«hashtaguri.md» în afara `outputs/`, `audit/`, `delegari/`. Nu dau verdictul final CURAT.

## Constatări

### A. Confirmate direct în sursă

**1. Cifra «max 5» copiată din locul unic (dublă care poate diverge).**
- `hashtaguri.md:3`: «max 5 pe postare (loc unic: `context/tone_of_voice.md`)».
- Locul unic: `tone_of_voice.md:14`: «Maximum 5 hashtag-uri pe postare… Se aleg liber, cu condiția să aibă legătură cu contul (Andreea, 15.11.2026)…»; `CLAUDE.md:107` (tabel loc unic).
- Aceeași cifră mai e copiată în `CLAUDE.md:173` («max 5; regula: tone_of_voice.md»).
- Precedent: 22.10 (`preferinte.md:865`) cifrele de caption/hashtag/emoji au fost scoase din `verificare.md`, `agent-carusel.md`, `agent-poza.md` tocmai ca să rămână un singur loc.
- Câștigă: `tone_of_voice.md:14`. Cifra nu e greșită acum, doar poate diverge.
- Corectură propusă (`hashtaguri.md:3`): fără cifră, doar trimitere: «Număr și regula de alegere: `context/tone_of_voice.md`.» Același lucru la `CLAUDE.md:173`: «hashtag-uri (regula: tone_of_voice.md)». Decizia de a scoate cifra: a Andreei (punctul 6).

**2. Formularea sugerează alegerea unui set, nu alegerea liberă.**
- `hashtaguri.md:3`: «Echipa alege setul care se potrivește postării, nu le pune pe toate.»
- `tone_of_voice.md:14`: «Se aleg liber… seturile din `context/hashtaguri.md` sunt puncte de pornire, nu obligație.» (Andreea, 15.11 și 17.11; `preferinte.md:1012`).
- Nu e contradicție (primul rând spune și «alegeri de pornire»), dar «alege setul» poate fi citit ca singura cale. Fișele nu o prezintă ca obligatorie: `agent-postare.md:46`, `instagram_post_prompt.md:58`, `instagram_carousel_prompt.md:130,135`, `instagram_reels_prompt.md:76`, `agent-reels.md:37`, `studio_campanie.md:38` spun «libere, cu legătură cu contul». Câștigă: `tone_of_voice.md:14`.
- Corectură propusă (`hashtaguri.md:3`): «Exemple date de ea (14.10.2026), puncte de pornire, nu obligație. Echipa poate porni de la un set sau alege liber (regula: `context/tone_of_voice.md`).»

**3. Seturile 1, 2 și 4 sunt de recenzie / «merită banii», iar fișierul nu spune nimic despre Studio.**
- `hashtaguri.md:5-6` (set 1, «pentru carusele despre produse pe care le-a testat»), `:8-9` (set 2, «recenzii de creme, SPF…», include #SkincareReviews), `:14-15` (set 4, «merită banii?», «l-aș recumpăra?»: #WorthTheHype etc.).
- `studio_campanie.md:20` și `:38`: «fără hashtag de recenzie sau „merită banii” (nu e recenzia ei)»; `preferinte.md:1012` (17.11): «interdicția hashtag-ului de recenzie la Studio rămâne».
- Pentru că fișierul spune «puncte de pornire» fără excepție, un agent Studio care pornește de aici ar putea lua un set de recenzie. Fișele care citesc fișierul (`agent-postare.md:81`, `agent-carusel.md:92`) nu mai repetă interdicția în dreptul lui; `agent-carusel` la Studio e acoperit de `studio_campanie.md`.
- Câștigă: `studio_campanie.md:20,38` (TIP: STUDIO). Corectură propusă (`hashtaguri.md`, sub rândul 3): «La seria Studio nu se folosesc seturile 1, 2 și 4 (hashtag de recenzie / „merită banii”): `prompts/studio_campanie.md`.» Textul exact îl aprobă Andreea.

**4. Secțiune fără conținut propriu (r.17-18).**
- `hashtaguri.md:17-18`: titlu «Exemplu de început de descriere dat de Andreea (14.10)», dar corpul spune doar «Exemplul și regula… `tone_of_voice.md`, „Caption IG”». Exemplul real e în `tone_of_voice.md:35` («Merita Supergoop!…») și în `preferinte.md:395`. Nu e despre hashtag-uri și nu conține exemplul pe care îl anunță titlul.
- Corectură propusă: ștergerea secțiunii r.17-18 (nimic nu se pierde, exemplul și regula sunt în locul unic). Trimiterea inversă există deja: `tone_of_voice.md:35` («Seturile de hashtag-uri: `context/hashtaguri.md`»).

**5. Trimiteri și fișe: fără rupturi.**
- Trimiterile din fișier (`context/tone_of_voice.md`, «Caption IG») există.
- Fișierul e citat în `CLAUDE.md:173`, `tone_of_voice.md:14,35`, `agent-postare.md:81`, `agent-carusel.md:92`, `preferinte.md:395`. Nicio fișă nu cere «doar din seturile existente» sau «conform `context/hashtaguri.md`» (Grep pe «hashtaguri.md» și «seturi de hashtag»: 0 astfel de formulări în prompturi sau fișe).
- Cifre «3–5»: 0 apariții în fișierele cu hashtag-uri din afara jurnalului (corectat 17.11, `preferinte.md:1018`). Singura apariție de interval e `instagram_photo_prompt.md:127` («Poate include 2-3 hashtag-uri (niciodată peste 5…)»): nu contrazice «max 5», dar e a doua cifră în afara locului unic; în afara fișierului auditat, o semnalez pentru auditul prompturilor.

### B. Neconfirmate
- Dacă `agent-postare.md:81` / `agent-carusel.md:92` (liste de citit cu `hashtaguri.md`) mai au nevoie de el după punctele 1-4: nu pot spune fără să citesc integral fișele (nu le-am citit integral).
- Dacă `profilul strategic`, `01`, `03`–`05` din `abordare-noua/` conțin ceva despre hashtag-uri: Grep n-a găsit niciun «hashtag» în ele, dar nu le-am citit integral.

### C. Ipoteze
- Un set întreg folosit la două recenzii consecutive ar fi «același cluster» (`instagram_post_prompt.md:58`, `agent-postare.md:46`: «nu reciclezi același cluster de la o postare la alta; verifici `log.md`»). Seturile 1 și 2 au și un hashtag comun (#SkincareReviews), iar 1 și 4 au aceeași destinație (recenzii). Nu e încălcare de regulă; poate duce la repetiție în practică. Nu o tratez ca defect.
- Hashtag-urile din seturi respectă regula de alegere («legătură cu contul»: toate sunt beauty/skincare/makeup/recenzii). Judecata e a mea, regula e largă; nu o declar «confirmată» fără ea.

### D. Decizii care îi aparțin Andreei
- **6.** Scoatem cifra «max 5» din `hashtaguri.md:3` și `CLAUDE.md:173` (punctul 1)? Recomandare: da, ca la 22.10.
- **7.** Seturile vin din 14.10, înainte de rubrici (14.11). Nu există set pentru 01 Beauty Stories, 04 Beauty Diaries, 05 The Beauty Club; 02 The Honest Verdict ≈ seturile 1 și 4, 03 Beauty Face-Off ≈ setul 4. Le lăsăm ca «puncte de pornire» (nu contrazic nimic) sau cerem seturi pe rubrici? Recomandare: le lăsăm, e opțional.

## Priorități la conflict (ordinea din `CLAUDE.md`)
Nicio abatere de la `abordare-noua/` (nu spune nimic despre hashtag-uri). Pe hashtag-uri câștigă deciziile ei din 15.11 și 17.11 (`preferinte.md:943,1012`), scrise în `tone_of_voice.md:14`; `hashtaguri.md` e doar sursă de exemple.

## Corecturi propuse (de aprobat de Andreea, pe text exact)
| Nr. | Fișier:rând | Schimbare |
|---|---|---|
| 1 | `hashtaguri.md:3` | scoate «max 5 pe postare»; trimitere la `tone_of_voice.md` pentru număr și regulă (dependent de decizia 6) |
| 2 | `hashtaguri.md:3` | «puncte de pornire, nu obligație; poate porni de la un set sau alege liber» |
| 3 | `hashtaguri.md` (sub r.3) | linie: la Studio nu se folosesc seturile 1, 2 și 4 |
| 4 | `hashtaguri.md:17-18` | șterge secțiunea |
| 5 | `CLAUDE.md:173` | scoate «max 5» (dependent de decizia 6) |

## Evidența citirii
**Integral:** cererea (rd. 1-50); `GRESELI-CARE-NU-SE-REPETA.md`; `context/abordare-noua/00-CITESTE-ma.md`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md`; `context/hashtaguri.md`; `context/tone_of_voice.md`; `context/abordare-noua/02-rubrici-editoriale.md`.
**Parțial:** `context/preferinte.md` rd. 394-395 și 1008-1023, plus Grep «hashtag» pe tot fișierul; `prompts/instagram_post_prompt.md` rd. 54-61; `prompts/instagram_photo_prompt.md` rd. 122-129. Grep «hashtag» (cu context de ~220 caractere) pe `prompts/*`, `.claude/agents/*`, `orchestrator.md`, `verificare.md`, `unelte.md`, `STARE.md`, `plan_continut.md`, `abordare-noua/*`, `knowledge/produse_incercate.md`: citit doar rândurile găsite.
**Necitite (motiv: domeniul cererii e un singur fișier; nu s-a cerut audit complet):** `orchestrator.md`, `verificare.md`, `unelte.md` (integral); `context/instagram_brand_strategy_profile.md`; `prompts/` (restul, integral); `.claude/agents/` (integral); `context/` (brand, audience, content_strategy, limba_romana_beauty, reguli_imagini, identitate_vizuala, haine_folosite, plan_continut); `abordare-noua/01, 03, 04, 05, 06`; `prompts/studio_campanie.md` (doar rd. 20, 38, 43, 46 prin Grep). Pentru acestea: **NEVERIFICAT** în afara rândurilor cu «hashtag».

## Reguli verificate
- ✓ Fără contradicție cu «maximum 5, alese liber, cu legătură cu contul, peste tot» (`tone_of_voice.md:14`): fișierul nu cere mai mult sau altceva.
- ✗ Cifră copiată din locul unic (`hashtaguri.md:3`, `CLAUDE.md:173`): dublă (punctul 1).
- ✗ «Puncte de pornire, nu obligație»: formulare ambiguă (punctul 2).
- ✗ Studio: lipsește excepția pentru seturile de recenzie (punctul 3).
- ✗ Secțiune cu titlu fără conținut (punctul 4).
- ✓ Trimiteri nerupte; ✓ nicio fișă nu cere «doar din seturi».
- ✓ Fără cifre «3–5» în fișier.
- ✓ Fără Threads/Story/Canva/comentariu fixat în fișier.
- ✓ Nu conține experiențe sau fapte de produs inventate (nu se aplică Dezvoltarea observațiilor, RC §1).
- ✓ Sursă și dată: «date de ea (14.10.2026)», confirmat în `preferinte.md:395`.
- Pasul 0 (tip → surse): nu se aplică acestui fișier.
- BLOCANT: niciunul. N-am modificat nicio regulă și n-am atins `outputs/`; scris doar în `content_agent/audit/`.
