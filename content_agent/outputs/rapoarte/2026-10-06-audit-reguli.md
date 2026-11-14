# Audit reguli — 2026-10-06 (dupa schimbarile din jurnalul `preferinte.md` r.190-191)

**VERDICT: CONFLICTE** (31 de puncte). **BLOCANT: niciunul** (toate se pot rezolva dupa ordinea de prioritate; 4 puncte au nevoie totusi de o decizie scurta a Andreei inainte sa fie aplicate, marcate **[DECIZIE ANDREEA]**). Nu am modificat nicio regula.

Ordinea de prioritate folosita: ce spune Andreea acum › `reguli_imagini.md` (la imagini) › `CLAUDE.md` (profilul castiga fata de `brand/audience/content_strategy/identitate_vizuala/tone_of_voice/prompts`, `CLAUDE.md` r.40) › `preferinte.md` (intrarea cea mai noua). Citari: `fisier:rand`. `CLAUDE.md` = `content_agent/CLAUDE.md`; radacina = `/CLAUDE.md`.

## Ce am citit si ce NU
**Citit integral:** `/CLAUDE.md`; `content_agent/CLAUDE.md`, `verificare.md`, `unelte.md`; tot `context/` (brand, audience, tone_of_voice, content_strategy, identitate_vizuala, reguli_imagini, preferinte [192 r.], plan_continut [303 r.], haine_folosite, instagram_brand_strategy_profile); tot `prompts/` (README + 6 prompturi); toate cele 12 fise din `.claude/agents/` (inclusiv `research.md`, `auditor-reguli.md`).
**NU citit / NU verificat:**
- `outputs/` (conform fisei): nu pot confirma ca exista caile citate in reguli (`outputs/log.md`, `outputs/rapoarte/2026-10-06-conturi-referinta-ipoteze.md`, `2026-10-06-concluzie-analiza-6-zone.md`, `outputs/idei_in_asteptare.md`, modelele din `reguli_imagini.md` r.16). Trimiterile rupte spre `outputs/` = **nevalidate**.
- `knowledge/*.md` (am verificat doar ca fisierele citate exista, prin listare; nu le-am citit continutul), `knowledge/curs/*`, pozele. Nu am verificat sursele faptelor din `knowledge/`.
- Nu am vazut istoricul git; am comparat jurnalul (`preferinte.md` r.190-191) cu textul actual: cele 5 modificari + fluxul exista in fisiere (CLAUDE.md r.40, 63-64, 86, 91-100; director r.57, 74; auditor r.19-22; research.md), dar **fara citat Andreea per modificare** (vezi pct. 28).
- Punctul 8 din fisa (modificare propusa inainte de aplicare): **nu am primit nicio modificare propusa**; nimic de comparat.
Concluzie: audit **partial** — complet pe regulile/promptele/fisele, nevalidat pe `outputs/` si `knowledge/`.

---
## A. Prioritate si profil

**1. Profilul nu are loc in ordinea de prioritate, iar ordinea e copiata in 12 locuri fara el.** `CLAUDE.md:40` ("profilul castiga" la conflict cu brand/audience/…/prompts) vs `CLAUDE.md:42` (lista de prioritate fara profil) vs `reguli_imagini.md:5-6`, `preferinte.md:13`, cele 9 fise de executie/verificare (`Prioritate la conflict`, r.15-17), `research.md` (nu o are). Nici `verificare.md`, `unelte.md` nu sunt in lista celor peste care profilul castiga. Nici prompturile nu cer citirea profilului (post r.17-22, carusel r.11-16, poza r.20-22, reels r.8-12, stories r.17-21), desi `CLAUDE.md:40` zice "toti agentii il citesc".
- Castiga: `CLAUDE.md` (r.40) peste fisele copiate.
- Corectura: o singura linie canonica in `CLAUDE.md:42`: *Andreea acum › profil (nisa/public/obiectiv/ton/ce nu vrea) › `reguli_imagini.md` (imagini) › `CLAUDE.md` › `verificare.md`/`unelte.md` › `preferinte.md`*; fisele si `reguli_imagini.md`/`preferinte.md` trimit la ea in loc s-o copieze; fisele adauga "citeste `instagram_brand_strategy_profile.md`".

**2. Nisa: "skincare in frunte" vs "makeup pe primul loc".** `brand.md:7` ("skincare si makeup… accent pe skincare, dar cu makeup in mix"), `audience.md:23` (ordinea skincare-makeup) vs profil r.6 ("Makeup pe primul loc, skincare pe locul doi"; skincare "tema secundara"). Plus `content_strategy.md:254` ("Prefera implicit categoriile *(liber)*" = sfat/mit/intrebare, educational din cunostinte generale) vs profil r.8-10 (review-uri, makeup nou, comparatii, calendare/box-uri — categorii "au nevoie de fapte").
- Castiga: profilul. Corectura: `brand.md:7`, `audience.md:23`, `content_strategy.md:254` (si r.44 "accent pe carusele educationale si poze wow", care nu e in lista de tipuri din profil r.43-48).

**3. Scopul contului: "pachete PR = SCOPUL" vs "etapa de crestere, nu presupune colaborari/PR".** `brand.md:11` si `:13`, `content_strategy.md:190` ("fiecare postare trebuie sa o apropie de pachete PR"), `:226` ("Vanzarea = primirea de pachete PR"), `director_marketing.md:49` (raportul inchide cu "cat de aproape suntem de media kit"), `:52`, `:92` (camp "Pentru PR" in sablon) vs profil r.19-21 ("in timp"… colaborari; "Nu presupune ca am deja colaborari sau PR"; obiectiv 3 luni = comunitate/engagement real, >=100 persoane unice; "Fara tinta numerica pentru … PR"). Argument suplimentar: `preferinte.md:122` (30.09) il numea "obiectiv pe termen lung"; a devenit "scop" abia la 02.10 (`brand.md:11`), iar profilul 06.10 il readuce la termen lung.
- Castiga: profilul (06.10, mai nou, aprobat "Aprob tot"). Nu intra in conflict: bio "PR: DM" (`brand.md:65`), `verificare.md:41,45` (PR doar daca declarat).
- Corectura: `brand.md:11,13`, `content_strategy.md:190,226`, `director_marketing.md:49,52,92` → PR = obiectiv pe termen lung, nu scop principal; obiectivul curent = comunitate + engagement real; campul "Pentru PR" devine optional. In `director_marketing.md` Sarcina 1 se adauga indicatorul din profil r.21 (persoane unice care interactioneaza, cumulat 3 luni) — acum lipseste. **[DECIZIE ANDREEA]**: confirma o intrebare ("PR ramane tinta pe termen lung, nu motivul fiecarei postari?") deoarece `brand.md:11` cita explicit cuvintele ei din 02.10.

**4. Piloni (Educatie/Culise/Dovada/Valori) vs profil.** `director_marketing.md:74` spune ca profilul contine "piloni" — **profilul nu are piloni** (trimitere inexacta). Pilonii sunt camp obligatoriu in brief (`director:85`), baza auditului (`director:53`, `plan_continut.md:23` "Educatia nu a mai aparut din 25.09"), regula de plan (`content_strategy.md:187`). Profilul defineste subiecte/tipuri (r.5-10, 43-48), nu piloni. Nu e contradictie directa, dar pilonii pot impinge spre educational si peste profil.
- Castiga: profilul la subiect/prioritate; pilonii raman ca axa de *functie* (ce face postarea), nu de *subiect*.
- Corectura: `director:74` (scoate "piloni" din parantez); o linie in `content_strategy.md:187`: "Pilonii nu inlocuiesc subiectele din profil sec.1/8; un gol de pilon nu justifica o postare educationala daca nu serveste makeup/review". **[DECIZIE ANDREEA]**: mai vrea Educatia ca prioritate cand skincare e secundar?

**5. Reels/Stories: "tot pachetul" ruleaza toate, vs "reels doar la cerere, Stories nu fac parte principala".** `CLAUDE.md:33-35` ("vreau tot pachetul… ruleaza-le pe toate cele cerute… poza → postare → reel/carusel → stories"), `/CLAUDE.md:20-21`, `prompts/README.md:33-35` vs profil r.49 si `content_strategy.md:46` ("pachet complet fara reel explicit → nu adauga automat un reel"), `CLAUDE.md:13` (fara Story). Nu se spune ce inseamna "tot pachetul".
- Castiga: profilul + decizia 27.09 (`CLAUDE.md:13`).
- Corectura: `CLAUDE.md:33-35`, `/CLAUDE.md:20-21`, `README.md:33-35`: "pachet" = poza + postare/carusel; reel/stories doar daca sunt numite explicit.

**6. Indicatori: retentia/crestere vs profil.** `verificare.md:62-64`, `instagram_carousel_prompt.md:52-58` trateaza retentia (slide-uri vazute) ca tinta de design; profil r.22-23: vizualizari si retentie = context, nu obiectiv. `brand.md:12` ("Obiectiv de lucru: crestere (mai multi urmaritori)") vs profil r.21-22 (urmaritori *relevanti*, fara tinta numerica pentru urmaritori).
- Castiga: profilul. Corectura: `brand.md:12`; in `verificare.md:62` si prompt carusel o fraza "retentia = context, nu obiectiv".

**7. Paleta "obligatorie" vs "directii, nu paleta obligatorie".** `identitate_vizuala.md:37-47` ("pastrate la fel pe toate slide-urile") vs profil r.39 ("Directii (nu paleta obligatorie)"); `brand.md:19` spune deja "flexibila". In plus `identitate_vizuala.md:8` pastreaza marcajul "[DE AJUSTAT de Andreea]" (statut neclar de la 23.09).
- Castiga: profilul. Corectura: `identitate_vizuala.md:37-47` (paleta = directie; coerenta pe un carusel ramane, `reguli_imagini.md` §2C) si scoate/rezolva `[DE AJUSTAT]` (r.8).

**8. Cifre/concluzii corectate ca "platite" inca folosite necorectate.** (corectura 02.10: `preferinte.md:166`)
- `content_strategy.md:81-86` ("Dau note BelleBox" 907 viz. "candidat puternic"), `:148-149` ("~51% din like-uri vin dintr-o singura postare", "4 din 5 cautari bellebox"), `plan_continut.md:99`, `:198`, `preferinte.md:44` ("4-11 ori"). Corectura de la `content_strategy.md:98` acopera doar tabelul de dupa r.100.
- `content_strategy.md:141-142` ("TikTok = crestere, Instagram = vitrina"; "recomandarea asteapta aprobarea") — respinsa de Andreea 29.09 (`preferinte.md:58`), iar trimiterea la IG a fost aprobata 01.10 (`preferinte.md:161`).
- Castiga: `preferinte.md:166` si `:58` (mai noi). Corectura: nota "PLATIT/RESPINS" la fiecare din randurile de mai sus, in `content_strategy.md` si `plan_continut.md` (sectiunea Istoric).

## B. Experiente personale (CLAUDE.md vs profil sec.9 vs verificare.md)

**9. Substanta e aliniata; raman 3 neclaritati.** Aliniate: `CLAUDE.md:48-55`, profil r.52-53, `verificare.md:17-26`, `tone_of_voice.md:25`, `agent-postare.md:16` (propuneri `[DE APROBAT]` permise daca ea aproba; fapte despre produse/piele/cifre niciodata).
- (i) **Granita "experienta" vs "fapt despre piele/produs"**: "mi-a uscat tenul o luna" e experienta aprobabila sau fapt despre piele (interzis)? Nicio regula nu o spune. Corectura: o definitie in `CLAUDE.md:48-55` (experienta/parere/preferinta ei = propunere `[DE APROBAT]`; caracteristici verificabile ale produsului, ingrediente, cifre, rezultate masurate = niciodata inventate, nici cu aprobare); celelalte fisiere trimit la ea.
- (ii) **Doua marcaje pentru acelasi caz**: `verificare.md:19` ("Unde lipseste parerea ei → `[PAREREA MEA]`, nu o fraza completata"), `content_strategy.md:238`, `tone_of_voice.md:25` (intreaba sau `[PAREREA MEA]`) vs `verificare.md:26` si profil r.53 (fraza propusa de agent ramane, marcata `[DE APROBAT]`). Castiga profilul/CLAUDE.md: `[PAREREA MEA]` cand agentul nu are nicio propunere; `[DE APROBAT]` cand propune. Corectura: `verificare.md:19`.
- (iii) **Citatul "nu conteaza ca inventezi daca eu aprob"** apare ad litteram in 4 locuri (`CLAUDE.md:49`, `verificare.md:26`, `preferinte.md:36`, `tone_of_voice.md:25`) si poate fi citit ca licenta larga; profilul (r.53) il limiteaza. Corectura: in cele 3 locuri secundare doar trimitere la `CLAUDE.md:48-55`.
- Plus: `verificare.md:41,49` cer "dovada reala cu sursa"/"toate reale" — o formulare aprobata de ea devine sursa doar daca aprobarea e notata (Andreea + data) in `preferinte.md`; nu e scris asa. Corectura: o fraza in `verificare.md:17`.

## C. Sectiunile noi din CLAUDE.md vs fise si verificare.md

**10. Meta-regula veche vs Protocol.** `preferinte.md:83` (30.09: "Ce îmi cere/corectează ea ca regulă durabilă îl notez SINGUR… fără să mai întreb") vs `CLAUDE.md:91-93` ("nu adaugi automat o regula noua… fara aprobarea ei") si `:98` pasul 7 ("Astepti aprobarea Andreei").
- Castiga: `CLAUDE.md` (06.10 + e peste `preferinte.md`). Corectura: marcheaza `preferinte.md:83` ca "INLOCUITA 06.10 de Protocol" (conform Protocolului, doar cu aprobarea ei; decizii noi aici nu se pot lua fara ea → **[DECIZIE ANDREEA]** pentru a confirma inlocuirea).

**11. "Agentul opreste etapa" vs agentii nu pot opri nimic.** `CLAUDE.md:64` ("un agent… raporteaza si opreste etapa afectata") vs `auditor-reguli.md:22` ("tu nu opresti nimic singur"), fisele cu "CONFLICT REGULI" (r.16-17: pun o linie, orchestratorul corecteaza), regula comuna "comunici doar prin fisiere". Trei vocabulare (problema importanta / BLOCANT / CONFLICT REGULI), niciunul definit; `verificare.md` nu are pas de oprire; "RESPINS/GRESIT/DE REFACUT/NECLAR" nu sunt mapate la "problema importanta".
- Castiga: `CLAUDE.md:64` ca intentie; mecanismul real = agentul raporteaza, orchestratorul opreste.
- Corectura: in `CLAUDE.md:64` — "agentul marcheaza BLOCANT/CONFLICT REGULI in fisier; orchestratorul opreste etapa si ii arata Andreei"; o lista scurta (regula incalcata, fapt gresit, conflict de reguli, imagine care nu corespunde = oprire; erori mici de forma = repara si continua); aceeasi sintagma in fise; o linie in `verificare.md` §6.

**12. Momentul si pasii auditului vs Protocol.** `CLAUDE.md:98` pasii 3-8 (cauta contradictii → prezinta → asteapta aprobare → aplica) vs `auditor-reguli.md:20` (verifica o modificare *inainte* de aplicare), `:24` ("le corecteaza orchestratorul si noteaza in preferinte.md", fara pasul de aprobare) vs `CLAUDE.md:115` ("ruleaza dupa orice schimbare de regula") si `preferinte.md:190` ("auditul nu a rulat dupa aceste schimbari" — aceasta schimbare incalcase deci ordinea dorita). Protocolul nu numeste auditorul.
- Castiga: `CLAUDE.md`. Corectura: Protocol pasul 3/6 = "ruleaza `auditor-reguli` pe modificarea propusa", pasul 9 = "ruleaza-l din nou dupa aplicare"; `auditor-reguli.md:24` = "orchestratorul corecteaza DOAR dupa aprobarea Andreei".

**13. "Nu publici" vs git/push.** `CLAUDE.md:63` ("nimic nu se publica fara aprobarea explicita"), `unelte.md:23` vs `unelte.md:16` ("git (push pe `main`) | agentul") si fisele ("Nu faci git — asta face orchestratorul"), `CLAUDE.md:112` (orchestratorul face git inainte sa-i arate Andreei). Neclar ce inseamna "publica" (cont social vs repo) si cine face git.
- Corectura: `CLAUDE.md:63` — "publica = Instagram/TikTok; commit/push in repo privat nu e publicare"; `unelte.md:16` — "orchestratorul" in loc de "agentul". Nu e conflict de substanta (`preferinte.md:61` sustine "aprobare explicita").

**14. Metoda "fiecare greseala devine regula" vs Feedback.** `verificare.md:4-6` ("Fiecare regula de aici vine dintr-o greseala reala… ca sa n-o mai prinda a doua oara"), `:27-28`, `:129-131` vs `CLAUDE.md:84,91-93` (corectia nu devine automat punct nou). Castiga `CLAUDE.md`. Corectura: reformuleaza antetul `verificare.md:4-6` ("regulile de aici sunt aprobate; nu se adauga puncte noi fara protocol").

**15. Lista agentilor din CLAUDE.md e incompleta si are o parantez gresita.** `CLAUDE.md:104-106` omite `research` (exista `.claude/agents/research.md`); parantezul "(din 2026-09-26, la cererea Andreei: logica si claritatea textelor)" apare dupa `auditor-reguli` dar descrie `corector-logica`; `:115` "Agentii noi (2026-10-04)" fara `research`. `:106` "Fiecare fisa trimite la fisierul lui din `prompts/` (sursa unica)" e fals pentru `verificator*`, `corector-logica`, `auditor-reguli`, `research` (isi au regulile in fisa). Arborele de la `:119-161` omite `instagram_brand_strategy_profile.md`, `haine_folosite.md`, `knowledge/curs/`, `.claude/agents/`.
- Corectura: `CLAUDE.md:104-115, 119-161`.

## D. Agentul nou `research`

**16. Nu are loc in flux/rutare si "la cererea directorului" e imposibil.** `research.md:7` ("la cererea orchestratorului sau a directorului") — directorul are doar Read/Write/Edit/Glob/Grep (`director-marketing.md:4`), iar agentii "nu vorbesc direct intre ei" (`CLAUDE.md:116`). `research` lipseste din rutare/flux (`CLAUDE.md:30-37, 108-114`) si din `unelte.md` (niciun rand pentru WebSearch/WebFetch).
- Si: `preferinte.md:46` (27.09: agentul cauta singur pe web) vs uneltele executantilor (`agent-*.md` r.4: fara WebSearch/WebFetch) — regula imposibila pentru ei; doar `research` are web.
- Corectura: `research.md:7` ("la cererea orchestratorului; directorul cere prin brief/fisier, orchestratorul ruleaza"); `CLAUDE.md` flux + `unelte.md` (rand "Cautare web | research | rezultat in `outputs/rapoarte/`"); `preferinte.md:46` + prompturile: "faptele publice le aduce `research`".

**17. Etichete si sursa acceptata.** `research.md:19` `[F]` = fapt cu URL, `[O]`, `[H]`, `[LIPSA]` vs `director_marketing.md:57` `[F]` = fapt din captura, `[H]`, `[R]`, `[LIPSA]` — aceeasi eticheta, sens diferit; `[O]` si `[R]` apar doar intr-una. In plus `director:128`, `verificator-fapte.md:12-14`, `verificare.md:17-20` accepta ca sursa doar `knowledge/` / spus de Andreea; un fapt din raportul `research` (cu URL) nu e recunoscut ca sursa, desi `CLAUDE.md:54` si `verificator-fapte.md:16` accepta "cunostinte general acceptate sau cu sursa".
- Corectura: o singura legenda de etichete (`CLAUDE.md` sau `director_marketing.md`) preluata de `research.md`; regula: "[F] cu URL din `research` = sursa valida pentru fapte generale despre produse/ingrediente; niciodata pentru experienta/parere/rezultat al Andreei" in `verificator-fapte.md`, `verificare.md` §1, `director:128`.

**18. Fisa `research` incompleta fata de restul.** Are doar 3 reguli comune (`research.md:9-12`): lipsesc "nu publici", prioritatea la conflict/`CONFLICT REGULI`, data/sursa/aprobarea Andreei pentru rol (vezi pct. 28). Aliniat cu profilul: publicul (r.15), "fara date private" (= `unelte.md:24`), "nu propune idei/hook-uri". Corectura: `research.md`.

**19. Profil sec.9 "postari facute doar pentru algoritm" nu are verificare.** Profil r.55 vs `verificare.md` (are before/after, reclama, inventat; nu are "doar pentru algoritm") si `director_marketing.md` checklist r.121-131. Cu `research` pe "tendinte" riscul creste. Corectura: un punct in `verificare.md` §2 si in checklistul directorului: "postarea are un motiv pentru public/obiectiv din profil, nu doar urmareste o tendinta".

## E. Contradictii/dubluri in prompturi si fise (aceeasi sarcina, instructiuni diferite)

**20. Caption IG — 6 locuri, divergente.**
- `instagram_post_prompt.md:7-9` ("Limita de 3-5 propozitii ramane") vs `:50` ("O SINGURA FRAZA din 2026-10-01") — in acelasi fisier.
- `:55,75-77,88-90` cer "intrebare la final" + "fraza de trimitere (la final)", fara exceptie, vs `verificare.md:52` (hook si intrebare pe imagini), `:102` si `instagram_carousel_prompt.md:137` (trimiterea nu mai e obligatorie).
- `verificare.md:52` ("postarile noi" = o fraza) vs `preferinte.md:153`, `content_strategy.md:35` (postarea cu O poza = 2-4 propozitii; exceptie) — `verificare.md` o va respinge; `instagram_photo_prompt.md:122` (2-3 propozitii); `instagram_reels_prompt.md:64` (3-5 propozitii).
- Castiga: `preferinte.md:152-153` (cea mai noua; Andreea 01.10).
- Corectura: o singura sectiune "Caption IG" in `tone_of_voice.md` (carusel/postare noua = 1 fraza; postare cu o poza = 2-4 propozitii; reel = la cerere, decis la cerere); `verificare.md:52`, post prompt (r.7-9, 50, 55, 75-90), photo/reels prompt trimit la ea.

**21. Hook: cine il alege si unde apare procesul.** `CLAUDE.md:113` + `preferinte.md:92` (executantul propune min. 5, directorul alege) vs `tone_of_voice.md:69` ("Scrie minimum 5 variante si alege cea mai clara") vs `:73` ("directorul o alege"). Formatele de livrare (`instagram_carousel_prompt.md:116`, `instagram_post_prompt.md:73`) nu cer cele 5 variante. Castiga `CLAUDE.md:113`. Corectura: `tone_of_voice.md:69` ("propune min. 5; alege directorul"), + camp "Variante hook (min. 5)" in formatele de livrare.

**22. Brief: campuri obligatorii.** `director_marketing.md:19` (un camp fara continut se sare, nu se scrie "niciuna"), `:85` (obligatorii: fara "Dovada de incredere"/"Indoiala"/"Functia de incredere") vs `:101` ("scrii 'niciuna'"), `:127` (checklist: brief-ul "are Dovada de incredere si Indoiala") si `verificare.md:41-42` ("brief 'niciuna' → neaplicabil", cere dovada). Castiga `:19` (2026-10-04, cea mai noua). Corectura: `:127` si `verificare.md:41-42` → "camp absent = neaplicabil".

**23. Haine: doua standarde in acelasi `verificare.md`.** `verificare.md:35` (registrul `haine_folosite.md`: nu repeta articol si culoare) vs `:77-78` si `instagram_photo_prompt.md:44-46` ("difera de ultimele 2-3 poze din log"). Castiga `:35` (Andreea 30.09, mai noua). Corectura: `:77-78` si prompt poza → trimitere la registru.

**24. Imagini — mici neconcordante in interiorul domeniului `reguli_imagini.md` (castiga).**
- `instagram_carousel_prompt.md:76-79` (prompt la nivel de detaliu ca `instagram_photo_prompt.md`, repeta elementele fixe) si `identitate_vizuala.md:57-58` vs `reguli_imagini.md:21-22,46` (§2B prompt scurt; §6 fara prompturi lungi). Corectura: in prompt carusel "la slide-uri cu produse: metoda `reguli_imagini.md` §2B (prompt scurt)".
- `reguli_imagini.md:21-22` ("Pastreaza EXACT… Schimba DOAR fundalul") vs `:33` ("Nu se editeaza imaginea") si `preferinte.md:11` ("fara prompturi de editare sau «pastreaza imaginea»"). Probabil intentia = "editare" inseamna continuarea in aceeasi conversatie; §2B e conversatie noua cu referinta. Corectura: o fraza de clarificare in `reguli_imagini.md` §4.
- §7 `/lifestyleshot` (fara prompt scris) vs `unelte.md:12` ("agentul livreaza mereu prompt complet") si `preferinte.md:11`. Corectura: `unelte.md:12` — "exceptie: /lifestyleshot, la alegerea Andreei".
- `content_strategy.md:35` ("o singura imagine (fotografie reala sau AI de atmosfera)") vs `brand.md:29` (pozele reale personale = referinta pentru ChatGPT), `reguli_imagini.md:11-12, 36`, `preferinte.md:186` (04.10), profil r.40. Regula 04.10 vorbeste de slide-uri cu produse; pentru postarile personale cu poze reale (ex. Kong, aprobat 30.09, `preferinte.md:110-111`) regula e tacuta/contradictorie. Nu blocheaza acum (planul e pe pauza), dar va bloca prima postare personala. **[DECIZIE ANDREEA]**: poza reala neprodus (loc/moment) se poate posta ca atare sau trece tot prin generare?

**25. Intrari vechi din `preferinte.md` nemarcate ca inlocuite (agentii citesc fisierul).** `:40` (share Story obligatoriu), `:42` (Varianta Threads), `:45`, `:47` ("comentariu fixat" in livrare), `:60` ("randul in comentariul fixat"), `:62` ("prompt de editare pentru text"), `:94` si `:99` (varianta B poze reale), `:44` ("4-11 ori"). Regula "intrarea mai noua o inlocuieste" le rezolva, dar nu e marcat nicaieri la fata locului (doar `:169-170,183` au note). Corectura: eticheta "[INLOCUITA <data>]" la fiecare, sau o sectiune "Stare curenta" in capul fisierului.

**26. Referinte rupte / invechite in prompturi.**
- `instagram_stories_prompt.md:83` "Ritmul din `content_strategy.md` e 3-4 Stories pe saptamana" — nu mai exista (`content_strategy.md:32` = 4-5 postari, fara Story).
- "Pasul urmator" cu Stories: `instagram_photo_prompt.md:138-140`, `instagram_reels_prompt.md:99-101`, `instagram_stories_prompt.md:121-123` (Story oprit, `CLAUDE.md:13`).
- "urmatorul item din plan": `instagram_post_prompt.md:109-111`, `instagram_carousel_prompt.md:164-166`, `CLAUDE.md:44-47`, `verificare.md:127` vs `plan_continut.md:1` (planul/calendarul pe pauza, Andreea 06.10, nu se creeaza brief-uri/texte/prompturi) — pauza nu apare in `CLAUDE.md`, nici in jurnalul `preferinte.md:190-191`.
- `agent-reels.md:7` ("Nu generezi in ElevenLabs — doar scriptul") vs aceeasi fisa ("urmeaza exact `instagram_reels_prompt.md`", care are sectiunea de generare r.70-86), `CLAUDE.md:26,171`, `unelte.md:13`. Fisa executantului nu are Chrome; generarea o face orchestratorul. Corectura: `agent-reels.md:7` — "scriptul il scrie agentul; generarea prin Chrome o face orchestratorul, cu acordul Andreei".
- Corectura generala: scoate Story din "Pasul urmator"; mentioneaza pauza in `CLAUDE.md:44-47`.

**27. Dubluri care pot diverge — un singur loc propus.**
| Regula | Unde e acum | Loc unic propus |
|---|---|---|
| Prioritate la conflict | `CLAUDE.md:42`, `reguli_imagini.md:5-6`, `preferinte.md:13`, 9 fise | `CLAUDE.md` (fisele doar trimit) |
| Platforme (TikTok+IG, fara Threads/Story/comentariu fixat) | `CLAUDE.md:13`, `verificare.md:11`, `unelte.md:18`, 5 prompturi, director, 9 fise | `CLAUDE.md:13` |
| Caption IG | 6 locuri (pct. 20) | `tone_of_voice.md` |
| Hashtag max 5 / emoji 2-3 | `tone_of_voice.md:13-14`, `verificare.md:53`, 5 prompturi, `preferinte.md:35` | `tone_of_voice.md` |
| Nimic inventat / `[DE APROBAT]` | `CLAUDE.md:48-55`, `verificare.md:17-26`, `tone_of_voice.md:25`, 5 prompturi, fise | `CLAUDE.md` (sau profil sec.9) |
| Cine compara imaginile | `reguli_imagini.md` §5 (orchestratorul), `verificator-imagini.md`, `CLAUDE.md:115` | `reguli_imagini.md` §5 ("orchestratorul ruleaza `verificator-imagini`") |

## F. Sursa si statut (punct 7)

**28. Reguli noi/schimbate fara sursa clara sau cu statut neclar.**
- `preferinte.md:190`: "cu acordul Andreei in conversatie" pentru 5 modificari, fara citat/data per modificare. Fara atribuire Andreea: `director_marketing.md:57` (praguri "cel putin 3 postari", "perioada de referinta"), `:74` ("maximum 1-2 experimente per plan"), `auditor-reguli.md:19-22` (pct. 7-10), `research.md` (rol nou, nicio data/aprobare scrisa). Pragurile numerice (3 postari, 1-2 experimente) nu apar ca spuse de Andreea.
- `director_marketing.md:57` citeaza `outputs/rapoarte/2026-10-06-concluzie-analiza-6-zone.md` ca baza de comparatie; nu apare in jurnal si nu l-am putut verifica (`outputs/`).
- Teste ramase fara verdict: "coperta cu fata ei / slide 2 max 25-30 cuvinte" (`preferinte.md:54`, `plan_continut.md:79`) — "daca merge devine regula"; testul n-a rulat (#7, #9 amanate), dar `verificare.md:105` ("coperta cu fata ei are prioritate pe IG") l-a tratat ca regula.
- Pauza calendarului (`plan_continut.md:1`, citat Andreea 06.10) lipseste din jurnal.
- Corectura: o intrare in `preferinte.md` (data, citat) per modificare/pauza; marcheaza pragurile ca "[propunere orchestrator, neconfirmata]" pana aproba; inchide statutul testului.

**29. Profilul — statut intern.** `instagram_brand_strategy_profile.md:3` ("castiga acest profil" si, in aceeasi propozitie, "Nu inlocuieste `brand.md`/`audience.md` pana atunci" — "pana atunci" nu are referent); sectiunea 3 are titlul "(în lucru)" desi tot fisierul e "APROBAT"; sec.10 listeaza ce ramane neclar (corect). Corectura: sterge fragmentul "pana atunci" (sau spune pana cand); scoate "(în lucru)" daca sec.3 e aprobata. Nu am dedus nimic din asta in plus.

## G. Verificari fara probleme (pentru completitudine)
**30.** Platforme (fara Threads/Story/comentariu fixat) respectate consecvent in `CLAUDE.md`, `verificare.md` (§5c scos), `unelte.md`, prompturi, fise; Canva — doar mentiuni "fara Canva" (OK). "Poza reala ca rezerva": niciun rest activ in `unelte.md`, `verificare.md:87,135`, `identitate_vizuala.md`, prompt carusel; doar `preferinte.md:94,99,169` (istoric, vezi 25). Reels doar la cerere: consecvent in `director_marketing.md:72,126`, `agent-reels.md:3`, `content_strategy.md:46`. Corectia imaginii = prompt complet din nou: consecvent (`unelte.md:10`, `reguli_imagini.md:33`, prompt carusel `:93-94`). Emoji 2-3 si 5 hashtag-uri: consecvente cu profil r.35.

**31. Trimiteri rupte confirmate:** doar pct. 4 (profil "piloni") si pct. 26 (Stories 3-4/saptamana). Fisierele `knowledge/*.md`, `knowledge/curs/{notite,prompt_hookuri,hook-lab-20-formule}.md`, `prompts/README.md`, `context/*` citate in reguli exista. Cele din `outputs/` — nevalidate (vezi sus).

---
## Prioritati pentru orchestrator (ordinea de aplicare recomandata, dupa aprobarea Andreei conform Protocolului)
1. Pct. 20 + 21 + 22 (afecteaza direct postare/carusel de acum): caption, hook, campuri brief.
2. Pct. 1 + 5 + 11 + 12 (ordinea de prioritate, "pachet", oprire, momentul auditului).
3. Pct. 2-4, 6-8 (aliniere la profil; atentie la **[DECIZIE ANDREEA]** la 3, 4).
4. Pct. 9, 10, 14, 15, 16-19, 26, 28-29, apoi dublurile din pct. 27.

**Decizii de cerut Andreei (4):** (3) PR = obiectiv pe termen lung, nu scopul fiecarei postari? (4) Educatia ramane prioritate cand makeup e pe primul loc? (10) Inlocuim meta-regula din 30.09 cu Protocolul? (24) Poza reala fara produs (loc/moment) se poate posta ca atare?

**Nota de limitare (obligatorie):** audit partial; `outputs/` si continutul `knowledge/` nu au fost citite. Dupa corecturi, orchestratorul poate rula auditorul din nou (CLAUDE.md:115) si poate inchide linia "NEVERIFICAT" din `preferinte.md:190` doar cu aceasta limitare mentionata.
