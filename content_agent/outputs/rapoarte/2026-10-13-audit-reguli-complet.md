# Audit COMPLET al regulilor — 2026-10-13 (cerut de Andreea)

**REZULTAT: CONFLICTE.** Nu am modificat nicio regulă și nu am scris în fișierele de reguli. Corecturile se aplică doar după aprobarea Andreei, cu intrare datată în `preferinte.md` (protocol `CLAUDE.md` r.99-102). Andreea a cerut ca ORICE conflict să-i fie anunțat, deci la fiecare punct din secțiunea A scriu „câștigă X după ordine” doar ca propunere, nu ca rezolvare.

Numerotarea este pe secțiuni (A1, B1, C1…). Citările sunt `fișier:rând`, rândurile fiind cele văzute azi la citire.

---

## 0. Ce am citit (și ce nu)

Citite integral, la capăt, în pagini (Read taie la ~25.000 de tokeni; am paginat):
- `/home/user/SageBeauty/CLAUDE.md` (rădăcină) — nu l-am deschis cu Read, ci l-am avut integral din instrucțiunile proiectului injectate în sesiune (același fișier, 28 de rânduri). Menționez ca limitare.
- `content_agent/CLAUDE.md` (196 r.), `GRESELI-CARE-NU-SE-REPETA.md` (23 r.), `verificare.md` (150 r.), `unelte.md` (25 r.).
- `content_agent/context/`: `preferinte.md` (287 r., în 3 pagini: 1-146, 147-216, 217-288, COMPLET), `reguli_imagini.md`, `instagram_brand_strategy_profile.md`, `limba_romana_beauty.md`, `tone_of_voice.md`, `content_strategy.md` (268 r.), `identitate_vizuala.md`, `brand.md`, `audience.md`, `plan_continut.md` (433 r., în 2 pagini, COMPLET), `haine_folosite.md`.
- `content_agent/prompts/`: `director_marketing.md`, `instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `README.md`.
- `.claude/agents/` (14 fișe): `auditor-reguli`, `paznic-reguli`, `director-marketing`, `agent-carusel`, `agent-postare`, `agent-poza`, `agent-reels`, `agent-stories`, `verificator`, `corector-logica`, `verificator-fapte`, `verificator-imagini`, `evaluator-romana`, `research`.
- Rapoartele de audit de azi (permise de fișa mea): `outputs/rapoarte/2026-10-13-audit-reguli.md` și `…-dupa-aplicare.md`.

Necitite, cu motiv:
- `knowledge/*` (inclusiv `produse_incercate.md`, 396 r.; `curs/notite.md`, 326 r.): nu sunt fișiere de reguli. Pentru secțiunea „Fișiere care încurcă” am folosit doar numărul de rânduri (comandă de numărare) și trimiterile din fișierele de reguli. Ce spun despre conținutul lor este marcat „neverificat”.
- `outputs/*` (cu excepția celor două rapoarte de audit): fișa mea interzice. Mărimile sunt din numărătoarea de rânduri.
- `outputs/log.md`: nu l-am citit (e în `outputs/`); știu de el doar din regulile care îl citează și din bannerul `plan_continut.md:1`.

---

## A. CONFLICTE DE REGULI (se anunță Andreei)

### A1. Ritmul: 7 postări/săptămână vs 4-5 vs 4 (planul însuși)
- `plan_continut.md:14,16`: „ritmul real al contului e 7 postări pe săptămână, nu 4–5” (Andreea, 13.10).
- `plan_continut.md:49`: „Ritm: 4 postări … ales cu intenție” (același fișier, planul 15-21.10).
- `director_marketing.md:74`: „Reguli fixe: ritm 4-5 postari/saptamana”; `content_strategy.md:32`, `:260`; `brand.md:31` („4-5 … tinta”); `plan_continut.md:217`.
- `preferinte.md:237` (07.10): „itemurile … nu se mai tin dupa calendar, ea decide ritmul”.
- Propunere după ordine: Andreea acum (13.10) = 7; dar 13.10 nu e notat în `preferinte.md` ca regulă, iar planul alege 4. Nu e clar dacă 7 e constatare sau dorință.
- Corectură: o frază în `content_strategy.md:32` (loc unic) și trimiteri din `director_marketing.md:74`, `brand.md:31`. Decide Andreea.

### A2. „Sâmbăta liberă” vs sâmbăta postată (BLOCANT deja marcat de director, nerezolvat)
- `preferinte.md:71` (30.09): „doar sâmbăta e liber”; `plan_continut.md:395` repetă.
- `plan_continut.md:22`: „BLOCANT — CONFLICT REGULI: sâmbătă liberă … vs ritm 7/7” și „Sa 17.10 e marcat … LA ALEGEREA EI”.
- Dar `plan_continut.md:46`: „Sa 17.10 … **LIBER** (regula ei, 30.09)” — același fișier spune și „la alegerea ei”, și „liber”.
- Corectură: Andreea decide dacă regula din 30.09 mai e valabilă; apoi `plan_continut.md:22,46` aliniate. Tot ea decide dacă `preferinte.md:71` se marchează ISTORIC.

### A3. „Cel puțin un «Dau note» pe plan” vs cererea Andreei din 13.10
- `director_marketing.md:76`: „cel putin un item «dau note» (aprobat 2026-09-23)”; `content_strategy.md:87-88`: „planul urmator include cel putin un item «dau note»”.
- Andreea 13.10 (în `plan_continut.md:20,61`): „Dau note nu intră”.
- După ordine câștigă Andreea acum, dar regula rămâne vie în două fișiere până o schimbă ea (planul propune singur schimbarea la `plan_continut.md:32`). Decide Andreea: regula se suspendă, se înlocuiește („doar dacă vrei tu”) sau se șterge.

### A4. Întrebarea finală pe copertă/slide 2: director vs GRESELI
- `director_marketing.md:117`: „Intrebarea de final: … la carusel apare si pe coperta/slide 2”.
- `GRESELI:16` (regula 10) + `verificare.md:67`: „Fara … intrebarea pentru comentarii mutata pe coperta”; `instagram_carousel_prompt.md:63` la fel.
- Mai e o nuanță: `preferinte.md:261` spune „pe copertă doar dacă se leagă natural; altfel ultimul slide”, iar `verificare.md:67` e categoric „fără”.
- Câștigă (propunere): GRESELI 10 (11.10, mai nou). Corectură: `director_marketing.md:117` (scos „apare si pe coperta/slide 2”). `verificare.md:67`: aliniat la `preferinte.md:261` sau la GRESELI — decide Andreea care din cele două formulări.

### A5. Număr de slide-uri: 6-10 vs practica 4-5
- `CLAUDE.md:31` și `instagram_carousel_prompt.md:49`: „6-10 slide-uri”.
- Carusele aprobate de Andreea: glow 4 slide-uri, buze 5, relax time 4 (`plan_continut.md:234,411,426,433`); director cere „carusel 5 slide-uri / 5-6” (`plan_continut.md:108`).
- După ordine câștigă `CLAUDE.md` (rang 4) față de plan, dar aprobările Andreei (rang 1) merg pe 4-5. Corectură: „4-10 slide-uri” (sau „6-10, cu excepțiile aprobate”). Decide Andreea.

### A6. Tonuri calde vs „nu mai propune tonuri calde” (29.09)
- `instagram_photo_prompt.md:79-80`: „porneste de la `profil_frumusete.md` (ochi albastri, ochi cazuti, fata rotunda, tonuri calde)”; `knowledge/profil_frumusete.md:23`: „poate porni de la paleta de mai sus — tonuri calde (maro cald, bronz, piersica, nude)”; `verificare.md:94`: „Machiajul porneste de la `knowledge/profil_frumusete.md`”.
- `preferinte.md:68-69` (Andreea 29.09): „Nu se mai propun tonuri calde ca «recomandate ei» în prompturi de machiaj personal” + „se folosesc tonuri neutre-moi, cu accent rece”.
- Regula 29.09 e a ei, dar stă în `preferinte.md` (rang 5), iar prompturile sunt sub `CLAUDE.md`. Ordinea nu o salvează sigur (vezi A13). Corectură propusă: o propoziție în `instagram_photo_prompt.md:79-80` și `verificare.md:94`: „nuanțe neutre-moi, accent rece (Andreea 29.09); Makeup DNA din `profil_frumusete.md` e o estimare AI, nu recomandare”. Decide Andreea.

### A7. Imagini la EDUCAȚIONAL: „fără poza de referință” vs fața ei pe copertă și vs „promptul se scrie din poza încărcată”
- `reguli_imagini.md:44-45` (§5b): „Imaginile sunt generice … fără poza de referință”; `verificator-imagini.md:8` la fel.
- `plan_continut.md:44` (Ma 20.10, EDUCAȚIONAL): „fața ei doar pe copertă și final, ca la primer”. Fața ei cere poza de referință și blocul de fidelitate (`identitate_vizuala.md:71-75`).
- În plus, 8 fișe spun fără excepție: „Imagini: … Promptul se scrie din poza incarcata” (`agent-poza.md:23`, `agent-carusel.md:23`, `agent-postare.md:26`, `agent-reels.md:22`, `agent-stories.md:23`, `verificator.md:23`, `corector-logica.md:65`; `director-marketing.md:24` la fel). La EDUCAȚIONAL nu există poză de produs încărcată.
- Câștigă `reguli_imagini.md` (rang 3 la imagini), dar ea nu spune nimic despre fața ei. Corectură: §5b: „fără poză de referință a PRODUSELOR; fața ei (copertă/final) se face cu poza de referință a feței + blocul de fidelitate”; fișele: „…din poza încărcată (la EXPERIENȚĂ/MIXT)”. Decide Andreea dacă fața apare la EDUCAȚIONAL.

### A8. Idee: „nu alegi liber” vs „alege-o singur” (în același prompt) + „planul aprobat” care nu există
- `instagram_photo_prompt.md:32` / `instagram_post_prompt.md:44` / `instagram_carousel_prompt.md:36` / `instagram_reels_prompt.md:28`: „Daca Andreea nu a dat o idee explicita, nu alegi liber … ia urmatorul item … din planul aprobat”.
- Ultima linie a aceluiași prompt: `instagram_photo_prompt.md:147`, `instagram_post_prompt.md:119`, `instagram_carousel_prompt.md:167`, `instagram_reels_prompt.md:108`: „(daca lipseste, alege-o singur — vezi …)”.
- În realitate nu există plan aprobat: `plan_continut.md:14` e DRAFT neaprobat; planul 07-13.10 e „ÎNCHEIAT” dar titlul secțiunii spune „v2 APROBAT” (`plan_continut.md:87`) și are rânduri „de făcut”.
- `CLAUDE.md:56-58`: „nu continui pe cont propriu”. Câștigă `CLAUDE.md` + `content_strategy.md:67-71`. Corectură: scos „alege-o singur” din ultimele linii (5 prompturi); `plan_continut.md:87` titlu „ÎNCHEIAT” fără „APROBAT”.

### A9. Cine alege hook-ul și cine dă avizul, în fluxul simplu fără director
- `CLAUDE.md:128`, `tone_of_voice.md:77`, formatele de livrare ale prompturilor: „minimum 5 variante, directorul alege”; `director_marketing.md:23`: „Aviz final … dai avizul”; `verificare.md:129`: „La avizul final …”.
- `CLAUDE.md:127`: fluxul simplu e „orchestratorul scrie → citește → evaluator-romana → corector-logica → paznic-reguli → Andreea”, iar `director-marketing` rămâne „pentru plan/brief/rapoarte, cazuri speciale”. În flux nu apare nici hook ales de director, nici aviz.
- De asemenea `preferinte.md:51` mai descrie „director → agent-postare → verificator → corector-logica → aviz”.
- Nimeni nu e responsabil la ora actuală pentru alegerea hook-ului pe un carusel făcut de orchestrator (vezi și G1). Decide Andreea: rulează directorul doar pentru hook, alege orchestratorul, sau se renunță la „5 variante”.

### A10. „Nu porni agenți” vs flux cu 4-5 agenți și vs „Agentul 2 rulează Agentul 1”
- `GRESELI:15` (regula 9) și `CLAUDE.md:127` („Regula: nu porni agenti pentru ce poti face singur”) vs `GRESELI:17` (flux cu `evaluator-romana`, corector, `paznic-reguli` obligatorii) și `verificare.md:133-137` (corector, verificator-imagini ca puncte ✔).
- `instagram_post_prompt.md:63`: „ruleaza si Agentul 1 … pentru aceeasi idee” — un subagent nu poate porni alt agent, iar `CLAUDE.md:131` zice „Agentii nu vorbesc direct intre ei”.
- Probabil intenția e: fluxul fix e permis, „nu porni agenți” se referă la în plus. Nu e scris. Corectură: `GRESELI:15` + `CLAUDE.md:127` — „în afara pașilor fluxului”; `instagram_post_prompt.md:63` — „orchestratorul rulează și Agent 1 / scrii tu promptul după `instagram_photo_prompt.md`”. Decide Andreea.

### A11. „Fără întrebări de fapt” vs locuri unde agentul „o întreabă / o întrebi”
- `GRESELI:11` (regula 5): excepții doar tip neclar, format neclar, alegerea ideii. `GRESELI:21` (regula 15) mai adaugă „sensul unei note imposibil de stabilit”, iar `limba_romana_beauty.md:12` pune `[SENS NECLAR]` → orchestratorul întreabă. Lista de excepții din regula 5 nu e completă.
- `verificator-fapte.md:24`: „lipseste sursa — intreaba-o pe Andreea”.
- `director_marketing.md:3` și `:113`: „Tip neclar → o întrebi înainte de brief” vs `CLAUDE.md:44` (agentul scrie `TIP: NECLAR`, orchestratorul întreabă; agenții comunică doar prin fișiere). `director-marketing.md:21` (fișa): „o intrebi pe Andreea ce vrea sa faca”.
- `director_marketing.md:18`: „intrebi/verifici in preferinte.md … daca postarea a fost promovata” (de fapt de verificat, nu de întrebat).
- `content_strategy.md:58`: „fara idee explicita o intrebi ce vrea” (în blocul PAUZA, vezi B1).
- `instagram_reels_prompt.md:82`: „Intreaba-o daca vrea sa generezi acum in ElevenLabs” (consum de credite; probabil permis, dar adresat agentului, nu orchestratorului).
- Câștigă `GRESELI:11`. Corectură: lista excepțiilor în `GRESELI:11` completată cu „sens imposibil de stabilit (regula 15)”; în rest „orchestratorul întreabă”. Decide Andreea.

### A12. „Citire INTEGRALĂ” vs „(ultimele intrări)” — în 12 fișe, plus imposibil în practică
- Clauza „Citire integrala + dovada (Andreea, 2026-10-11)” spune „citesti INTEGRAL … `content_agent/context/preferinte.md` (ultimele intrari)” în: `director-marketing.md:14`, `agent-carusel.md:14`, `agent-postare.md:14`, `agent-poza.md:14`, `agent-reels.md:14`, `agent-stories.md:14`, `verificator.md:14`, `corector-logica.md:56`, `verificator-fapte.md:26`, `verificator-imagini.md:31`, `research.md:17`, `auditor-reguli.md:31`. „Integral” și „ultimele intrări” nu pot fi adevărate amândouă.
- Imposibil: `preferinte.md` (287 r., ~42.000 tokeni) și `plan_continut.md` (433 r., ~41.000 tokeni) depășesc plafonul de ~25.000 tokeni al unei singure citiri (am citit doar în 3 și 2 pagini). Un agent care face o singură citire primește un fișier trunchiat și nu e avertizat de regulă.
- Excepții netratate: `paznic-reguli.md:14` („doar sectiunile care se aplica”) contrazice clauza „integral”; `evaluator-romana.md` nu are clauza deloc și îi interzice `knowledge/` (test orb), deși clauza „nu omiti nimic” e pusă ca regulă comună.
- Câștigă (propunere): intenția Andreei „integral”. Corectură: scoase cuvintele „(ultimele intrari)” din 12 fișe (sau Andreea decide explicit că „ultimele intrări” e suficient), plus rezolvarea mărimii (vezi secțiunea „Fișiere care încurcă”: split `preferinte.md` / `plan_continut.md`). Pentru paznic și evaluator: clauza specifică lor, scrisă explicit.

### A13. Ordinea de prioritate pune deciziile recente ale Andreei sub texte mai vechi
- `CLAUDE.md:53`: „Andreea acum › profil › reguli_imagini › CLAUDE.md › preferinte.md”. Dar deciziile ei de după data fișierelor stau în `preferinte.md` (rang 5): 07.10 „ea decide ritmul”, 29.09 „fără tonuri calde”, 30.09 „sâmbăta liberă”. Ele pierd în fața unor rânduri din `CLAUDE.md`/prompturi mai vechi (A1, A2, A6).
- Banner `preferinte.md:13` repetă lanțul fără amendamentul 12.10 („orice conflict se anunță”).
- Propunere (decide Andreea): decizia datată a Andreei din `preferinte.md` are rang 1 până e încorporată în fișierul-loc-unic; bannerul `preferinte.md:13` aliniat la `CLAUDE.md:53`.

### A14. „Nu apare «eu»” (EDUCAȚIONAL) vs CTA la persoana I („Scrie-mi”)
- `verificare.md:19`: la EDUCAȚIONAL „Nu apar notele/părerile ei (produse, note, păreri, «eu folosesc…»)”; `CLAUDE.md:46`, `GRESELI:23`.
- Dar CTA aprobate sunt la persoana I: `tone_of_voice.md:84` („spune-mi dacă…”), `preferinte.md:109` (aprobat: „Scrie-mi în comentarii”), `instagram_stories_prompt.md:13` („Scrie-mi…”); iar formula `verificare.md:116` cere „caption … in vocea ei”.
- Nu e scris dacă interdicția privește doar experiențele/părerile (CTA „Scrie-mi” permis) sau orice „eu”. Decide Andreea; propun: „fără «eu» în sensul de experiență/părere; invitația la comentarii ‘scrie-mi / spune-mi’ e permisă”.

### A15. Formulele de hook și Pasul 0 la EDUCAȚIONAL
- `tone_of_voice.md:53,57,61,63,64` (Confesiv, Ce n-aș mai cumpăra, „De la zero”, Contraintuitiv cu `analiza_ten.md`, Specific cu „doar cifre din knowledge/”) cer experiența/notele ei; `CLAUDE.md:46` și `verificare.md:19` le exclud la EDUCAȚIONAL. Nicăieri nu scrie ce tipuri de hook sunt permise la EDUCAȚIONAL. Corectură: coloană „tip permis la EDUCAȚIONAL” în tabelul din `tone_of_voice.md`. Decide Andreea (sau echipa, ca regulă de formă).

---

## B. REGULI ÎNVECHITE SAU ÎNLOCUITE, DAR RĂMASE

- **B1. Pauza calendarului (scoasă 06.10, `CLAUDE.md:55`) încă în 11 locuri**: `director_marketing.md:65` (bloc „PE PAUZA”), `content_strategy.md:58` + încă un rând, `instagram_photo_prompt.md:32,145`, `instagram_post_prompt.md:44,117`, `instagram_carousel_prompt.md:36`, `instagram_reels_prompt.md:28,106`, `instagram_stories_prompt.md:128`. `preferinte.md:219` zice „se aplică doar la o nouă pauză”, dar agentul nu citește asta din prompt. Propun: o singură linie în `CLAUDE.md:55` (există deja) și scoase parantezele din prompturi.
- **B2. „Puteți inventa” ca primă propoziție în ~14 locuri** (`CLAUDE.md:59`, `verificare.md:26`, `tone_of_voice.md:25`, `instagram_carousel_prompt.md:107`, `instagram_post_prompt.md:71`, `instagram_reels_prompt.md:51`, 9 fișe r.20, `GRESELI:12`, `plan_continut.md:218`). Fiecare propoziție începe cu „experientele … se pot inventa, fara marcaj” și abia apoi restrânge. `GRESELI:22` (regula 16) spune că înlocuiește „puteți inventa”. Înlocuire propusă: formularea nouă „dezvolți, nu copiezi” ca primă propoziție, trimitere la `CLAUDE.md:59`.
- **B3. `preferinte.md:36` (23.09) „nu conteaza ca inventezi daca eu aprob … marcate [DE APROBAT]”** nu e marcată [INLOCUITA], deși `preferinte.md:211` și 13.10 o înlocuiesc. Același pentru `preferinte.md:54` („hook ~8-10 cuvinte, slide 2 max ~25-30 cuvinte”, anulat la `:256`) și `preferinte.md:12` (regula 8 din banner: „verifică în … postările publicate (TikTok + IG)” — agentul nu vede postările publicate, vezi F2).
- **B4. Profil: propoziție ruptă** `instagram_brand_strategy_profile.md:53`: „Precizare (Andreea, 06.10): (actualizat Andreea, 13.10) opiniile dezvoltate …” — două paranteze lipite, nu se înțelege ce a precizat ea pe 06.10. Profilul câștigă la conflict, deci textul lui trebuie curat prin protocol.
- **B5. `plan_continut.md:87`** titlu „PLAN 07.10–13.10 — v2 APROBAT” pentru un plan ÎNCHEIAT, cu rânduri `de făcut` (ex. `:107` „Dau note” amânat, `:112` primer — făcut sub alt plan). Prompturile cer „ia următorul item cu status «de făcut» din planul aprobat” — un agent poate lua un item din planul închis sau din tabelul vechi `:232-237` (Mi 30.09, Jo 01.10, Sa 03.10, „de făcut”). Detalii în „Fișiere care încurcă”.
- **B6. `content_strategy.md:3-160`** (≈155 de rânduri de statistici din 22-29.09: „855 urmăritori”, cifre promovate, „TikTok = creștere, IG = vitrină” [RESPINS]). Marcate [PLĂTIT]/[RESPINS], dar citite de director la fiecare plan („Ce a mers deja”, `director_marketing.md:12`).
- **B7. `CLAUDE.md:180-191` „Roadmap real (ce urmează, nu construit încă)”**: 5 din 7 puncte sunt ✅ făcute; titlul și forma sunt învechite.
- **B8. `verificare.md:64`**: „coperta anunta ce urmeaza si cate sunt” — `preferinte.md:265` a scos din prompt „coperta anunță ce urmează”; `GRESELI:16` interzice „Urmează…”. Rămâne ambiguu: „anunță câte” (număr) e ok, „anunță ce urmează” nu. Clarificare.
- **B9. `tone_of_voice.md:52`**: exemplul „Textura asta se intinde ca apa” folosește exact calcul „se întinde” pe care `limba_romana_beauty.md:18` îl cere evitat. Exemplu de schimbat.
- **B10. `instagram_photo_prompt.md:106`** (etalon Andreei): „piele impecabilă”, în timp ce `:92-96` și `preferinte.md:29` interzic „piele impecabilă” fără nuanță de realism. E exemplul dat de ea (nu se atinge), dar lipsește o notă „etalon doar pentru nivelul de detaliu” (există parțial la `:103-104`).
- **B11. Fișele „Platforme (2026-09-27) … fara Story” în 11 fișe și 5 prompturi** — corect, dar duplicat (vezi C).
- **B12. `brand.md:31`** („Ritmul de 4-5 … o tinta, nu o obligatie”) și `plan_continut.md:217` — vezi A1.
- **B13. `plan_continut.md:129-133,182-186`** conțin liste „Ce are nevoie directorul de la Andreea” cu întrebări de fapt („care 4 produse”, „confirmă Hope”) — rămase din planuri închise, dar citite integral.

---

## C. DUBLURI CARE POT DIVERGE (și locul unic propus)

| # | Regula | Unde e scrisă | Loc unic propus |
|---|---|---|---|
| C1 | Inventare / „dezvolți, nu copiezi” | `CLAUDE.md:59`, `GRESELI:12,22`, `verificare.md:26`, `tone_of_voice.md:25`, 4 prompturi, 9 fișe, `limba_romana_beauty.md:32-42` | `CLAUDE.md:59` (deja numit loc unic, `:114`); restul = trimitere. Tabelul `:114` zice încă „experiente/pareri da” |
| C2 | Pasul 0 („Fișa de surse”) | `CLAUDE.md:44`, `GRESELI:23`, `verificare.md:16`, 5 prompturi (banner), 14 fișe, `director_marketing.md:3,113-116` | `CLAUDE.md:44`. Trei denumiri de câmpuri: „SURSE FOLOSITE/EXCLUSE” vs „Surse permise/excluse” (director, plan) |
| C3 | Platforme / fără Story / Threads / comentariu fixat | bloc în 5 prompturi, 11 fișe, `verificare.md:11,119`, `unelte.md:19` | `CLAUDE.md:17` (tabelul „Loc unic” îl numește) |
| C4 | „Citire integrală + dovadă” | 12 fișe (text aproape identic) | un paragraf în `CLAUDE.md` + trimitere în fișe |
| C5 | Lanț de prioritate | `CLAUDE.md:53`, `preferinte.md:13`, 12 fișe | `CLAUDE.md:53` |
| C6 | Imagini: produse reale doar EXPERIENȚĂ/MIXT | `verificare.md:98-99`, `identitate_vizuala.md:57-68`, `instagram_carousel_prompt.md:97`, `instagram_photo_prompt.md:81`, `reguli_imagini.md:44` | `reguli_imagini.md` |
| C7 | Caption (IG/TikTok) | `tone_of_voice.md:33-39` (loc unic), `verificare.md:54,111`, prompturi (format de livrare), `CLAUDE.md:117` | `tone_of_voice.md`. Neconcordanță: TikTok „1-2 propoziții” (loc unic) vs „1-2 propoziții + aceeași întrebare” în carusel (`:133`) și postare (`:92`) |
| C8 | Structura educațională / piloni (Valori, Dovadă, Culise) | `content_strategy.md:169-178,190-250`, `verificare.md:45-52`, `director_marketing.md:96-111` | `content_strategy.md`; `verificare.md` doar bife scurte |
| C9 | Alegerea hook-ului | `tone_of_voice.md:77,82`, `verificare.md:46`, `CLAUDE.md:128`, `preferinte.md:92` | `tone_of_voice.md` |
| C10 | Rutare pe tip de cerere + „pachet” | `/CLAUDE.md` (rădăcină, tabel complet), `content_agent/CLAUDE.md:34-41`, `prompts/README.md:28-35` | `content_agent/CLAUDE.md` (rădăcina își spune „nu se duplică aici”, dar duplică) |

---

## D. TRIMITERI RUPTE SAU FRAGILE

- **D1.** `context/plan_istoric.md` apare în `preferinte.md:222` și `plan_continut.md:34,101` ca „mutare propusă”; fișierul nu există. Nu e referință validă; riscul e ca un agent să-l caute.
- **D2.** `verificare.md:136`: „CLAUDE.md r.127” — trimitere pe număr de rând; azi e corectă, dar se rupe la prima editare a `CLAUDE.md`.
- **D3.** `preferinte.md:114` trimite la `knowledge/curs/hook-lab-20.pdf` — nu am putut verifica (am căutat doar `.md`); neverificat.
- **D4.** `/CLAUDE.md` (rădăcină) și `prompts/README.md:33` nu trimit la `GRESELI-CARE-NU-SE-REPETA.md` (care zice „Citește asta PRIMA”, `GRESELI:5`); intrarea se face doar prin `content_agent/CLAUDE.md:5`. Cine urmează doar protocolul din rădăcină („citeste integral … promptul dedicat”) nu e trimis la GRESELI.
- **D5.** `director_marketing.md:23` citește `.fapte.md`, `.imagini.md`; fișierele existente au și variante `.verificare-r4.md`, `.logica-r4.md`, `.fapte-r4.md`, `.hook-ales.md`, `.paznic.md` — convenție de nume care nu apare în nicio regulă (vezi „Fișiere care încurcă”).
- Verificat și în regulă: `plan_continut.md` → `idei_in_asteptare.md`, `rapoarte/2026-10-06-concluzie-analiza-6-zone.md`, `rapoarte/2026-10-07-masuratori.md`, `carusele/2026-10-13-primer-educational.md`, `carusele/2026-10-11-prea-scump.md` (toate există); trimiterile la secțiuni „Caption IG”, „Prioritate la conflict”, „Selecția informațiilor…”, „Pachete PR”, `reguli_imagini.md` §2B/§5/§5b există.

---

## E. FORMULĂRI INTERNE CONTRADICTORII (în același fișier)

- **E1.** „Citire INTEGRALĂ” vs „(ultimele intrări)” — vezi A12.
- **E2.** „nu alegi liber” vs „alege-o singur” — vezi A8.
- **E3.** `plan_continut.md:22` vs `:46` (sâmbătă „la alegerea ei” vs „LIBER”) — A2. Și `plan_continut.md:1` („Nu se execută nimic până nu se completează log-ul”) vs `:40` („Mi 14.10 … postează miercuri”, primerul).
- **E4.** `plan_continut.md:14` („ritm real 7”) vs `:49` („Ritm: 4 postări”) — A1.
- **E5.** „Nu apare «eu»” (`verificare.md:19`) vs CTA „Scrie-mi” — A14.
- **E6.** `director_marketing.md:76` „cel puțin un «Dau note» pe plan” vs cererea ei din 13.10 — A3; `plan_continut.md:61` spune „nu e BLOCANT”, deși `CLAUDE.md:68` zice că orice conflict real se anunță.
- **E7.** `verificare.md:42` (întrebarea de final și fraza de trimitere doar la postarea cu o poză) vs formatul de livrare `instagram_post_prompt.md:79-86` (întrebare finală mereu în șablon) vs `instagram_carousel_prompt.md:138` (fraza de trimitere doar la caption-urile deja aprobate) vs `verificare.md:117`. Patru formulări, două sensuri.
- **E8.** `verificare.md:8-9,30` („frazele la persoana I cu sursa fiecăreia”) vs „opinii dezvoltate fără marcaj” (`CLAUDE.md:59`): sursa unei opinii dezvoltate = nota ei; la EDUCAȚIONAL nu ar trebui să existe persoana I (A14). `verificare.md:9` admite abaterea, dar numai pentru „am inventat părerea”, formulare învechită.
- **E9.** `GRESELI:12` (regula 6) începe cu „Experiențe și păreri în vocea ei — doar la EXPERIENȚĂ/MIXT (… «puteți inventa»; restrâns 13.10)”, iar `GRESELI:22` (regula 16) spune că regula 16 „înlocuiește” «puteți inventa» — două reguli pentru același lucru în același fișier.
- **E10.** `GRESELI:5` fără „PRIMA” vs fișe: `agent-*.md:13` („Citește PRIMA GRESELI”) și `:16` („Contextul complet e în CLAUDE.md — citește-l primul”); `research.md:15` la fel. Două lucruri „primele”. Prompturile adaugă un al treilea (“Inainte de orice, citeste profilul”, r.7) și un al patrulea („Inainte sa scrii orice, citeste brand.md…”, r.17-26), plus “limba_romana … INAINTE de a scrie” (carusel `:29`). „Profilul de brand” (r.4) nu spune dacă e `brand.md` sau profilul strategic.
- **E11.** `director_marketing.md:21` („Brief scurt … un câmp fără conținut se sare”) vs `:90` („Obligatorii: …11 câmpuri”) vs șablon cu ~25 de câmpuri (`:93-121`).
- **E12.** `verificator.md:10` și `verificator-imagini.md:29` „Ești sever: mai bine o respingere în plus” vs `GRESELI:14` (regula 8) „O singură trecere, nu 12”.
- **E13.** `instagram_stories_prompt.md:3-14` (stories sunt oprite, doar la cerere) vs `CLAUDE.md:32` (Stories în tabelul celor 5 tipuri) vs `instagram_stories_prompt.md:55-56` (agentul oferă sticker „Caseta de întrebări”) — nu e conflict real; menționat ca nuanță.

---

## F. REGULI CARE CER IMPOSIBILUL

- **F1.** Citirea integrală a `preferinte.md` / `plan_continut.md` într-o citire (A12).
- **F2.** „Verifică în `outputs/log.md` și în postările publicate (TikTok + IG)” (`preferinte.md:12`): agenții nu văd postările publicate; singura sursă e `log.md`, iar `plan_continut.md:1` spune că log-ul e incomplet (7 postări din 7 nelogate). Regula de nerepetare (`verificare.md:37`, `CLAUDE.md:63`, `content_strategy.md:264`) se sprijină pe un fișier necompletat.
- **F3.** „Melodie aleasă (titlu + artist reale, nu inventate)” (`verificare.md:112`, toate prompturile): nu are cum fi verificat fără web; `unelte.md:13` zice că doar `research` caută pe web, iar `research.md:31` spune „nu propui idei de conținut”.
- **F4.** `instagram_post_prompt.md:63` — agentul de postare „rulează Agentul 1” (A10).
- **F5.** „Minimum un slide «greșit vs corect» / «înainte și după»” (`verificare.md:71`, `instagram_carousel_prompt.md:56-57`) la carusele de tip listă/recenzie/calendar (Sephora, GoodieBox, „Dau note”, 5 produse). Regula nu are excepție pe tip de carusel.
- **F6.** Fișele spun „promptul se scrie din poza încărcată” (A7) pentru conținut fără poză de referință.
- **F7.** `verificator-imagini` „citești cu Read imaginea și poza reală” (`:17`): posibil, dar la EDUCAȚIONAL e interzisă compararea cu poze reale (`:8`) — rezolvat pe fond, rămâne A7 pentru față.

---

## G. GOLURI (roluri/pași fără regulă sau fără responsabil)

- **G1.** Cine alege hook-ul și cine dă avizul în fluxul simplu (A9).
- **G2.** Cine completează `log.md` cu ce a postat Andreea: `verificare.md:146` zice „când Andreea spune că a postat, Status devine publicat”, dar ea n-a spus pentru 7 postări (plan `:1`). Nici un pas nu cere orchestratorului să o întrebe sau să deducă. Notă: nu e „întrebare de fapt” (GRESELI 5 interzice) — trebuie un mecanism (ex. captura de profil trimisă de ea).
- **G3.** Orchestratorul nu are fișă proprie; regulile lui sunt împrăștiate: `CLAUDE.md:127-131`, `verificare.md:131`, `GRESELI` 4, 11, 12. `paznic-reguli` îi verifică mesajul, dar nu există o listă unică „ce face orchestratorul înainte să-i dea ceva Andreei”.
- **G4.** Cine ține `haine_folosite.md` și `plan_continut.md` la zi după ce Andreea generează imaginile (nu apare în flux; `unelte.md:17` doar „Salvare si istoric — orchestratorul”).
- **G5.** Nicio regulă despre ce se întâmplă cu rapoartele verificatorilor după fiecare rundă (`.review`, `.logica`, `-r4` etc.): ale cui sunt, care e „finalul”, când se arhivează. `paznic-reguli.md:23` cere „nu rămân fișiere vechi/contradictorii; un singur fișier de continut actual”, dar nu spune cine curăță.
- **G6.** Nicio regulă despre care tipuri de hook sunt permise la EDUCAȚIONAL (A15).
- **G7.** Tipul MIXT: `CLAUDE.md:49` zice că brief-ul precizează părțile; nu există cine verifică separarea (fișele verificatorilor nu au rând pentru MIXT; `evaluator-romana` etapa 2 doar „EXPERIENȚĂ/MIXT”, fără regulă pentru partea educațională).
- **G8.** `auditor-reguli`: descrierea spune „la fiecare 2 săptămâni”; `CLAUDE.md` zice doar „după orice schimbare de regulă”. Niciun responsabil/trigger pentru intervalul de 2 săptămâni.
- **G9.** Fișa `research` nu are regulă pentru cererile de la tipul EDUCAȚIONAL: cum cere orchestratorul cercetarea (director scrie „de cercetat”, `director_marketing.md:83`), în ce format se citează [F] (URL) în Fișa de surse a executantului.

---

## H. NUMĂRĂTOARE

| Categorie | Probleme |
|---|---|
| A. Conflicte reale (se anunță Andreei) | 15 |
| B. Învechite / înlocuite rămase | 13 |
| C. Dubluri (loc unic propus) | 10 |
| D. Trimiteri rupte / fragile | 5 (+ trimiterile verificate OK) |
| E. Formulări interne contradictorii | 13 |
| F. Reguli imposibile | 7 |
| G. Goluri | 9 |
| **Total** | **72** (unele apar în două categorii: A12=E1=F1, A8=E2, A1=E4 etc.; fără dubluri ≈ 58 probleme distincte) |

Comparat cu auditul de azi (`2026-10-13-audit-reguli-dupa-aplicare.md`): rămân NEREZOLVATE 2.1 (tip neclar în director/fișe → A11), 2.2/2.3 (parțial rezolvate în planul nou; ramasite doar în secțiunile vechi → B13), 2.4 (`content_strategy.md:175-178` „Analiză … produs testat de ea” — rămâne, nu l-am mai pus în A; propun să rămână în lista aplicării), 2.5 (limite de cuvinte: `photo:16` acum corect; rămân `preferinte.md:54` și plan istoric), 2.6 (dubluri → C1-C3). NOI azi: A1, A2, A3, A5, A6, A7 (față), A9, A10, A12 (imposibil de citit), A13, A14, A15, B4, B5, G1-G9.

---

## I. FIȘIERE CARE ÎNCURCĂ

Mărimi = rânduri (numărătoare). „Tokeni” = estimare de pe Read (plafon 25.000 pe citire). Nu am șters și nu am mutat nimic.

| # | Fișier | Rânduri | Cine îl citește | Riscul concret | Propunere (decide) |
|---|---|---|---|---|---|
| I1 | `context/plan_continut.md` | 433 (~41.000 tok.) | director (tot `context/`, `director_marketing.md:12`), executanții (planul + coloana Brief), orchestratorul, auditor, 12 fișe cu „citire integrală” (prin `CLAUDE.md`) | Un singur Read nu îl ia întreg. ≈335 din 433 de rânduri sunt planuri încheiate sau istorice, cu reguli vechi: `[DE APROBAT]` pe opinii (`:107,109,234`), „comentariu fixat” (`:211,278`), limite de cuvinte (`:210,278`), „sâmbăta liberă” (`:46,395`), întrebări către Andreea (`:129-133,182-186`). Două secțiuni „v2” (`:14` DRAFT, `:87` „APROBAT”) și rânduri „de făcut” în tabele vechi (`:234-237`, `:319-323`, `:329-330`) pot fi luate de un agent drept „următorul item din planul aprobat”. | **Împarți** (propunerea Andreei, secțiunea J). Decide Andreea. |
| I2 | `context/preferinte.md` | 287 (~42.000 tok.) | toți agenții (fișe: „citește integral … ultimele intrări”), prompturile postare/carusel/reels/stories, auditor | Nu se poate citi dintr-o dată; fișele zic și „integral”, și „ultimele intrări” (A12). ≈145 de rânduri sunt din 22-30.09, multe înlocuite (Story, Threads, Canva, comentariu fixat, varianta B cu poze reale, 8-12 hashtag-uri, „nu contează că inventezi”, B3). Marcajul [INLOCUITA] există la 9 intrări, nu la toate (B3). Banner (`:1-15`) cu lanț de prioritate vechi. | **Împarți**: `preferinte.md` (decizii în vigoare, pe teme, cu dată, ≤120 r.) + `preferinte_istoric.md` (jurnalul cronologic, nu e citit de agenți). Decide Andreea (jurnalul de modificări e obligatoriu prin protocol, `CLAUDE.md:102`). Nota A13: deciziile recente ale Andreei nu trebuie să rămână în rang 5. |
| I3 | `context/content_strategy.md` | 268 | director, executanți (post, carusel, reels), auditor | `:3-160` sunt statistici (22-29.09) și concluzii învechite sau corectate ca „plătite”; `:35` regula „1 postare cu O poză”; `:58` pauză; `:256` trimite la „istoricul din plan_continut.md”. | **Împarți**: reguli (ritm, mix, piloni, Pachete PR, nerepetare) ≈110 r. + „Ce a mers deja” mutat în `outputs/rapoarte/` ca raport (director îl are deja acolo). Decide Andreea. |
| I4 | `knowledge/curs/notite.md` | 326 | 5 prompturi („citește și notite.md”), director | Notele au generat deja reguli (tone_of_voice, verificare); sursa a creat reguli care au supărat-o („Urmează…”, `preferinte.md:263`). Citit de agenți ca și cum ar fi regulă. Conținut neverificat de mine. | **Arhivezi** ca referință („nu se citește la fiecare cerere”); prompturile: „citește doar la cerere”. Decide Andreea. |
| I5 | `knowledge/produse_incercate.md` | 396 | agenții la EXPERIENȚĂ/MIXT | Lung; conține `[DE APROBAT]` (4 apariții în grep) și corecturi atribuite („fals”, `preferinte.md:220`). Neverificat pe conținut. | **Păstrezi**, adaugi un index scurt de produse (primele 40 de rânduri) ca agenții să nu mai caute prin tot (`instagram_carousel_prompt.md:32` cere grep după nume). Decide echipa. |
| I6 | `outputs/carusele/` (≈75 de fișiere) | ex. `2026-10-05-calendar-sephora.review.md` 360 r., `2026-10-01-glow.review.md` 287 r., `…glow.logica.md` 246 r. | director (aviz: „citești rapoartele verificatorilor”, `:23`), paznic (verifică „fișiere vechi”), orchestrator | Până la 7 rapoarte pe același conținut (`2026-10-07-dau-note…`: `.verificare`, `.verificare-r4`, `.logica`, `.logica-r4`, `.fapte`, `.fapte-r4` + textul); nume diferite pentru același rol (`.review` / `.verificare`); niciun rând care spune care rundă e cea finală (G5). Contrazice `paznic-reguli.md:23`. | **Arhivezi** conținutul publicat/încheiat (22.09-05.10) în `outputs/arhiva/`; regulă nouă: un singur raport per verificator per conținut (suprascris sau `-final`). Decide Andreea; mută orchestratorul. |
| I7 | `outputs/briefuri/` (18 fișiere) | 21-328 r. | executanții („citește-l primul” — doar brief-ul itemului) | Versiuni multiple ale aceluiași brief: `2026-10-09-propunere-trusa…`, `…structura-trusa-esentiala-draft`, `…varianta-revizuita`, `…structura-finala-v3`; `2026-09-25-item-4` + `-comparatie`; `2026-10-03-relax-time` + `-fir-texte`. Conțin `[DE APROBAT]` și reguli vechi. | **Arhivezi** versiunile înlocuite, păstrezi `…v3` și cele active. |
| I8 | `outputs/rapoarte/` (≈60 de fișiere + imagini) | 11-210 r. | director („rapoartele anterioare”, `director_marketing.md:11-14`), auditor | Rapoarte cu cifre promovate sau recomandări respinse (ex. „IG = vitrină”, `2026-09-29-instagram-30zile.md`); cinci audituri de reguli (06.10 ×3, 13.10 ×3) cu aceleași puncte la stadii diferite. Directorul poate cita un raport vechi ca [F]. | **Arhivezi** rapoartele de dinainte de 01.10 și auditurile încheiate; păstrezi un `INDEX.md` cu „ultimul raport valabil per temă”. |
| I9 | `outputs/log.md` | 32 | toate regulile de nerepetare | Incomplet (plan `:1`): 7 postări nelogate. Singura sursă pentru „nu repeta hook/haina/ideea”. | **Completezi** (orchestratorul, după ce Andreea trimite captura). Nu se împarte. |
| I10 | `outputs/idei_in_asteptare.md` | 41 | CLAUDE.md:196 | Nu e duplicat, dar „Idei” din `plan_continut.md:334-365` spune același lucru în alt loc. | **Păstrezi** ca loc unic de idei (J.3). |
| I11 | `prompts/README.md` | 65 | oricine deschide `prompts/` | Rutarea e și în `/CLAUDE.md` și `content_agent/CLAUDE.md:34-41` (C10). Spune „Claude te intreaba doar daca tipul…”, corect acum. | **Păstrezi**, scurtezi; trimitere la `CLAUDE.md` pentru rutare. |
| I12 | Boilerplate din 11-12 fișe de agenți (`.claude/agents/*.md`, ~12 rânduri comune) | 24-65 fiecare | fiecare agent | Același text copiat de 11 ori; variantele deja diverg (paznic, evaluator, research, auditor, imagini) — A12, A8. | **Împarți**: „Reguli comune agenți” într-un loc (`CLAUDE.md`) + 3 rânduri în fiecare fișă. Decide Andreea. |
| I13 | `knowledge/curs/` rest (`hook-lab-20-formule.md` 47 r., `tema-laborator-hookuri.md` 64 r., `prompturi_ziua2.md` 26 r., `ziua-2-psihologia-continutului-anunt.md` 9 r., `prompt_hookuri.md` 44 r.) | | citate doar din `tone_of_voice.md`/`preferinte.md`/director (brief), nu din prompturile executanților | Aproape orfane: nimic nu le citește obligatoriu; dar conțin formule care cer experiență inventată (`preferinte.md:78`). Neverificat pe conținut. | **Păstrezi** (referință) cu bannerul „nu se citește la fiecare cerere”; sau arhivezi. |
| I14 | `outputs/carusele/2026-10-01-glow-slide2-prompt-A.txt` (singurul `.txt`) | ? | nimeni | Fișier rătăcit, format diferit. | **Arhivezi**. |
| I15 | `context/haine_folosite.md` | 32 | agent-poza, verificare | Nu e ordonat cronologic (13.10 după 07.10, 08.10); rânduri „draft, așteaptă verificare” pentru postări deja publicate (01.10, 03.10). Risc mic. | **Păstrezi**, ordonezi și închizi statusurile. |

---

## J. PROPUNERE: UN FIȘIER PE PLAN

Propunerea Andreei: câte un fișier pentru fiecare plan/săptămână (ex. `context/planuri/2026-10-07_10-13.md`), iar `plan_continut.md` rămâne doar planul ACTIV + trimitere la arhivă.

**Verdict: bună, de recomandat, cu 4 ajustări (J.4).** Rezolvă direct I1 (433 → ≈90 de rânduri), pct. 3 din revizia (N) (`plan_continut.md:34,101`, fără răspuns din 06.10) și o parte din A12.

### J.1 Toate locurile care trimit la plan / „Istoric” / nerepetare / „următorul item” și ce se rupe

| Loc | Ce spune | Ce se rupe dacă `plan_continut.md` ține doar planul activ |
|---|---|---|
| `CLAUDE.md:57` | „iei urmatorul item «de facut» din `context/plan_continut.md`” | Nimic, dacă planul activ rămâne în acest fișier. Se rupe dacă fișierul devine doar index. |
| `CLAUDE.md:80` | harta ACTION: `context/plan_continut.md` | Doar descrierea; adaugi `planuri/`. |
| `CLAUDE.md:145` | arborele: „planul de postari curent (draft/aprobat + itemi de facut/facut)” | Corect; arborele nu are `planuri/`. |
| `CLAUDE.md:187` | roadmap „vezi `context/plan_continut.md`” | Nimic. |
| `content_strategy.md:55,62,65,74,152` | citește/scrie planul, marchează „facut” | Nimic, cu aceeași condiție. `:152` („Idee … în `plan_continut.md`, neaprobată”) trimite la un loc care se golește. |
| `content_strategy.md:256` | „Verifica `outputs/log.md` si istoricul din `plan_continut.md`” (nerepetare) | **Se rupe**: istoricul pleacă în `planuri/`. Trebuie rescris. |
| `content_strategy.md:228,233,262-264` | „regula de nerepetare” → `verificare.md`, `log.md` | Nimic (se bazează pe `log.md`). |
| `director_marketing.md:12` | „citește … plan_continut” | Citește mai puțin, util. |
| `director_marketing.md:78` | „planul vechi trece la «Istoric»” | **Se rupe**: devine „se mută în `planuri/`”. |
| `director_marketing.md:124-125` | calea briefului în coloana „Brief” din `plan_continut.md` | Nimic dacă briefurile sunt ale planului activ; pentru planurile arhivate calea rămâne în fișierul lor. |
| `instagram_photo_prompt.md:32-37,142`, `instagram_post_prompt.md:44-50,110`, `instagram_carousel_prompt.md:36-42,156`, `instagram_reels_prompt.md:28-34,101` | „urmatorul item cu status «de facut» din … `plan_continut.md` (planul aprobat)”; „marcheaza itemul «facut» acolo”; coloana „Brief” | Nimic dacă „planul aprobat” = cel din `plan_continut.md`. Atenție: și azi planul din fișier e DRAFT, deci „planul aprobat” lipsește (A8). |
| `instagram_stories_prompt.md:123` | „Stories nu marchează itemi din `plan_continut.md`” | Nimic. |
| `verificare.md:142-143` | „Ideea vine din `context/plan_continut.md` …; item marcat «facut» în plan” | Nimic, aceeași condiție. |
| `haine_folosite.md:31` | „verifici în `log.md` și în `plan_continut.md` că ideea nu revine” | **Se rupe parțial**: istoricul nu mai e acolo. |
| `preferinte.md:51-55,209,218-225` | intrări istorice care citează `plan_continut.md` | Jurnal; nu se rescrie. `:222` menționează `plan_istoric.md` — va fi înlocuit de `planuri/`. |
| Fișele din `.claude/agents/`, `GRESELI`, `unelte.md`, `/CLAUDE.md`, `prompts/README.md` | — | Nu trimit direct la `plan_continut.md` (am căutat). Nu se rupe nimic. |
| În interiorul `plan_continut.md` | auto-trimiteri „Istoric” (`:18,198,200,367,369`), titluri „v2” | Dispar odată cu mutarea. |

### J.2 Regula de nerepetare: o acoperă `log.md`?

- Regula principală e deja pe `log.md`: `CLAUDE.md:63` („verifica `outputs/log.md`”), `verificare.md:35,37`, `content_strategy.md:264`, prompturile (“Verifica `log.md` …”). Doar `content_strategy.md:256` (plan nou) și `haine_folosite.md:31` adaugă istoricul planului.
- `log.md` NU acoperă azi regula: e incomplet (plan `:1`), are doar 32 de rânduri și nu conține ideile planificate dar nepostate sau respinse (ex. blush cu produsele ei, „Dau note”, listele din „Scos din plan”, `plan_continut.md:60-69`).
- Recomandare: nerepetarea = `log.md` (postate/draft) + `idei_in_asteptare.md` (amânate/respinse). Planurile arhivate = consultare doar când cauți un unghi respins; nu sunt citite la fiecare cerere. Condiție: întâi `log.md` completat (I9).

### J.3 „Idei” și „Făcut/publicat”

- „Idei” (`plan_continut.md:334-365`, „Aprobate de Andreea 2026-09-27 (raman disponibile)”, „Propuse de director (neaprobate)”, serii 5a-5e `:315-323`, „Scos din plan” `:60-69`): azi în două locuri (plan și `outputs/idei_in_asteptare.md`, 41 r.). Recomandare: loc unic `idei_in_asteptare.md`, cu statut pe fiecare idee (aprobată de ea cu dată / propusă de director / respinsă). Atenție: „Aprobate 2026-09-27” sunt deciziile ei; se mută integral, nu se pierd.
- „Făcut/publicat” (`plan_continut.md:299-306`, acoperă doar 27-29.09): dublează `log.md`. Recomandare: statusul „făcut” rămâne în tabelul planului activ (pe săptămână); „publicat” doar în `log.md` (Status: publicat). Tabelul separat dispare; rândurile vechi merg în fișierele lor de săptămână.
- „Reguli noi per item NEPOSTAT” (`:276-297`, abrevieri T/IG/P/F/1F/PR): reguli copiate per item, învechite în parte (comentariul fixat, `[DE APROBAT]`). Nu mai trebuie păstrate ca regulă; merg în arhiva săptămânii 30.09-04.10, marcate ISTORIC.

### J.4 Structură recomandată

- Un fișier pe plan; planurile de azi sunt pe o săptămână (preferința 27.09: „planul se face pe o singură săptămână”, `preferinte.md:48`), deci practic unul pe săptămână. Nume: `AAAA-LL-ZZ_LL-ZZ.md` (început_sfârșit, sortează cronologic): ex. `2026-10-15_10-21.md`.
- Locul: Andreea a spus `context/planuri/`. Alternativă de decis: `outputs/planuri/`, pentru că `auditor-reguli` și directorul citesc „tot `context/`”, iar `outputs/` e exclus din audit și nu se citește automat. Dacă rămâne `context/planuri/`, `auditor-reguli.md:12` și `director_marketing.md:11` trebuie să excludă explicit `planuri/`.
- Ce intră în fiecare fișier: antet (interval, status DRAFT / APROBAT / ÎNCHEIAT, cine a aprobat și data), „Pornit din”, tabelul zilelor (cu TIP + surse), ce s-a întâmplat efectiv (trimitere la rândurile din `log.md`), deciziile Andreei din acea săptămână (cu dată), măsurările la 48h, briefurile folosite. NU intră reguli noi (acelea merg prin protocol în `preferinte.md`).
- `plan_continut.md` (planul ACTIV): ≤ ~120 de rânduri: antet cu STATUS (DRAFT/APROBAT), tabelul curent, „Ce are nevoie directorul de la Andreea”, trimitere „Arhivă: `context/planuri/`”, „Idei: `outputs/idei_in_asteptare.md`”, „Nerepetare: `outputs/log.md`”.
- La închiderea unui plan: se MUTĂ (nu se copiază) în `planuri/`, statusul devine ÎNCHEIAT (cu banner “nu e sursă de idei”), și noul plan ia locul în `plan_continut.md`. Dacă nu e un plan APROBAT, agenții nu iau „următorul item”.

Avantaje: citire într-o singură citire; un plan închis nu mai poate fi luat greșit ca „planul aprobat”; reguli vechi din planuri nu mai ajung în contextul agenților; istoricul rămâne verificabil în git și în fișiere separate; clarifică A8.

Riscuri: (1) migrarea manuală a 433 de rânduri în 6-7 fișiere poate pierde decizii ale Andreei (trebuie verificat rând cu rând); (2) două copii ale aceluiași plan dacă se copiază în loc să se mute; (3) `planuri/` în `context/` mărește ce citește auditorul/directorul; (4) „următorul item” fără plan aprobat rămâne nerezolvat (A8) — fișierul nou nu rezolvă asta; (5) `log.md` incomplet face nerepetarea slabă oricum; (6) referințele din `preferinte.md` (jurnal) către `plan_continut.md` rămân istorice, nu se editează.

### J.5 Lista exactă de modificări (de aprobat de Andreea; nu s-a aplicat nimic)

Procedură: protocol `CLAUDE.md:99-102` (auditor pe modificarea propusă → aprobare → aplicare → auditor după aplicare → intrare datată în `preferinte.md`).

1. Se creează `context/planuri/` (sau `outputs/planuri/`, la alegerea ei).
2. `plan_continut.md` se împarte:
   - rămâne: `:1-83` (planul 15-21.10, după ce A1/A2 sunt decise) fără secțiunile „Revizia (N)” închise;
   - `:87-137` → `planuri/2026-10-07_10-13.md` (ÎNCHEIAT; titlul fără „APROBAT”);
   - `:141-196` (draft v1 înlocuit) → anexă în același fișier sau `planuri/2026-10-07_10-13-v1.md`;
   - `:198-297` + `:395-432` (plan 30.09-04.10, decizii, reguli per item) → `planuri/2026-09-30_10-04.md` (marcat ISTORIC);
   - `:299-306`, `:371-383` (plan 28.09-04.10 original și „Facut/publicat”) → `planuri/2026-09-28_10-04.md`;
   - `:385-393` (plan 22.09) → `planuri/2026-09-22.md`;
   - `:315-365` (serii 5a-5e, „Idei”, „Aprobate 27.09”, „Propuse de director”) → `outputs/idei_in_asteptare.md`, păstrând datele și statutul.
3. `CLAUDE.md`: r.57 („planul ACTIV din `plan_continut.md`, status APROBAT”), r.80 și r.187 (adaugă `planuri/`), r.145 (arbore: `planuri/`), paragraf nou în „Protocolul” sau „Loc unic” (închiderea planului: se mută, statusul ÎNCHEIAT), rând în tabelul „Loc unic”: „Plan activ / arhivă / idei / nerepetare”.
4. `content_strategy.md`: r.58 (scos blocul PAUZA), r.152 (trimitere la `idei_in_asteptare.md`), r.256 (nerepetare: `log.md` + `idei_in_asteptare.md`; arhiva doar când cauți un unghi respins).
5. `director_marketing.md`: r.12 (citește planul ACTIV, nu arhiva), r.78 („planul vechi se mută în `planuri/`”), r.125 (calea briefului), r.65 (bloc PAUZA scos).
6. Prompturi (photo r.32-37, post r.44-50, carousel r.36-42, reels r.28-34): „planul aprobat” → „planul ACTIV cu status APROBAT din `plan_continut.md`; dacă e DRAFT sau nu există, nu iei nimic din el”; scos „alege-o singur” din ultima linie (A8); scoase parantezele „PE PAUZA”.
7. `verificare.md:142-143`: aliniat la „plan activ”. `haine_folosite.md:31`: scos „și în `plan_continut.md`”; adaugă `idei_in_asteptare.md`.
8. `auditor-reguli.md:12` și `director_marketing.md:11`: `planuri/` exclus din „tot `context/`” (dacă rămâne sub `context/`).
9. `outputs/log.md`: completat cu cele 7 postări (cu captura/lista de la Andreea) înainte de mutare, ca nerepetarea să funcționeze.
10. `preferinte.md`: o intrare datată (decizia Andreei + data). Intrarea `:222` („mutare istoric … în `plan_istoric.md`”) se marchează înlocuită de `planuri/`.
11. După aplicare: `auditor-reguli` pentru `…-audit-reguli-dupa-aplicare.md`.

Conflict cu regulile existente: nu am găsit unul. Propunerea coincide cu pct. 3 din revizia (N) (`plan_continut.md:34,101`), neaplicat din 06.10. Singurele dependențe: A8 (plan aprobat inexistent), A2 (sâmbăta), A1 (ritm) trebuie decise înainte de a muta planul activ.

---

## K. Ordinea de prioritate: ce câștigă, pe conflict (propunere, nu rezolvare)

| Conflict | Propunere după ordine | De ce nu se rezolvă singur |
|---|---|---|
| A1 ritm | Andreea 13.10 (7) | Planul alege 4; nu e notat în `preferinte.md` |
| A2 sâmbătă | Andreea 30.09 vs 13.10 | Două decizii ale ei, contrare |
| A3 „Dau note” | Andreea 13.10 | Regula veche aprobată de ea (23.09) |
| A4 întrebare pe copertă | GRESELI 10 | `preferinte.md:261` o nuanțează |
| A5 slide-uri | `CLAUDE.md` vs aprobările ei | Două surse ale ei |
| A6 tonuri calde | `preferinte.md` 29.09 (Andreea) | Rang 5 sub prompturi |
| A7 față la EDUCAȚIONAL | `reguli_imagini.md` | Tace despre față |
| A8 idee | `CLAUDE.md:56-58` | Prompturile se contrazic |
| A9-A10 flux | `CLAUDE.md:127` | Nu spune ce face cu hook/aviz/agenți |
| A11 întrebări | `GRESELI:11` | Excepțiile nu sunt toate scrise |
| A12 citire | intenția „integral” | Imposibil tehnic fără split |
| A14 „eu” | — | Neclar ce interzice |

## L. Reguli verificate (✓/✗)

- ✓ GRESELI 1-4, 7-8, 10, 12-14, 16 (fără conflict nou; 10 are nuanța A4/B8)
- ✗ GRESELI 5 (fără întrebări de fapt): A11
- ✗ GRESELI 6 (inventare restrânsă): B2, E9
- ✗ GRESELI 9 („nu porni agenți”): A10
- ✗ GRESELI 11 (flux): A9, G1
- ✗ GRESELI 15 (sens ambiguu): A11
- ✗ GRESELI 17 (Pasul 0): A11, A15; ✓ conținut identic în 5 prompturi, 14 fișe, `verificare.md` §0
- ✗ „Citire integrală + dovadă” (11.10): A12, E1, F1
- ✗ Prioritate la conflict (`CLAUDE.md:53`): A13
- ✓ Imagini: `reguli_imagini.md` ca loc unic — dar A7
- ✓ Platforme (TikTok + IG feed): consecvent; duplicat (C3)
- ✓ Comentariu fixat scos: consecvent în fișierele active; rămâne în planul istoric (marcat)
- ✓ Fără limită de cuvinte pe slide: consecvent în fișiere active; rămâne în `preferinte.md:54` (B3) și în istoricul din plan
- ✓ Fără prețuri pe imagini (GRESELI 7): fără conflict
- Nu se aplică: verificarea conținutului din `outputs/` (interzis de fișa mea)
