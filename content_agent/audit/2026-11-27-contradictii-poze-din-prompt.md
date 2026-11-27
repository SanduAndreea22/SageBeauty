# Audit reguli, 27.11.2026: ce se contrazice cu pozele create din prompt + textele de prioritate de șters

Cerere: `delegari/cereri/2026-11-27-auditor-reguli-contradictii-poze-din-prompt.md` (cu completările 1–3: ce se contrazice se șterge; fără analiza «cine câștigă»; lista textelor de prioritate). Nu am modificat nimic în afara acestui raport; textul de mai jos îl aplică orchestratorul doar după aprobarea ei.

Ce spune ea acum (rămâne): nu trebuie poze făcute de ea; imaginile cu ea ținând produsul real în mână se generează din prompt (poza ei de referință + pozele reale ale produselor); vrea postări «wow». (`context/preferinte.md` rd. 1397–1399; `knowledge/examples/2026-11-27-exemple-poze-create-din-prompt/README.md`.)

## VERDICT: CONFLICTE (A1 sigur; B și D depind de ea; G = lista textelor de prioritate) · VERIFICARE INCOMPLETĂ (nu dau CURAT)

## A. Text de șters / rescris (contrazice direct exemplele ei)

**A1. `prompts/instagram_carousel_prompt.md`, rd. 35.**
- Text vechi (de șters): «- **Mâini în cadru (Andreea, 22.10):** la imaginile cu fața ei nu pui mâini în cadru (AI-ul le deformează); mâinile apar doar când sunt esențiale și atunci cu «cinci degete bine formate pe fiecare mână».»
- Text nou: «- **Mâini în cadru (Andreea, 22.10):** când în imagine apar mâini, promptul cere «cinci degete bine formate pe fiecare mână».»
- Motiv: exemplele ei sunt selfie-uri cu fața și mâna cu produsul în același cadru; interdicția le exclude. Se șterge doar interdicția și condiția «doar când sunt esențiale»; cele cinci degete rămân (fără regulă nouă).
- Nu există în alt fișier de regulă (căutat «mâin» în `prompts/`, `context/`, `abordare-noua/`, `content_agent/*.md`, `.claude/agents/`). `agent-reels.md` rd. 32 și `instagram_reels_prompt.md` rd. 47 («fără mâini sau fețe deformate») sunt cerințe de calitate; nu se ating. Intrarea din 22.10 din `preferinte.md` e jurnal datat; nu se editează.

## B. Grup care depinde de ea: «pozele noi făcute de ea, puse în plan»

Nu spune că trebuie poze de la ea (nu e obligație), deci nu e contradicție directă. Dar «voi mi-ați cerut poze făcute de mine» poate viza mecanismul acesta. Dacă vrea să dispară, se șterg fragmentele (restul propoziției rămâne):

| Fișier:rând | Text de șters |
|---|---|
| `context/reguli_imagini.md`:9 | «Pozele noi făcute de ea (ex. swatch-uri în magazin, 15.11.2026) se pot posta când directorul le pune în plan și ea aprobă explicit; echipa nu i le cere „pentru postare".» |
| `context/reguli_imagini.md`:17 | «(excepție: pozele reale făcute de ea, din §1)» |
| `context/reguli_imagini.md`:40 | «Excepțiile (poză reală fără produs; pozele noi făcute de ea, puse în plan și aprobate): §1.» → nou: «Excepția (poză reală fără produs): §1.» |
| `context/identitate_vizuala.md`:54 | «și pozele noi facute de ea, puse in plan de director si aprobate de ea» |
| `.claude/agents/agent-poza.md`:53 | «și pozele noi făcute de ea (ex. swatch-uri), puse în plan de director și aprobate de ea (`reguli_imagini.md` §1); la acelea nu scrii prompt» → nou: «(loc sau moment, ex. Kong); la aceea nu scrii prompt» |
| `.claude/agents/agent-postare.md`:52 | același fragment ca la `agent-poza.md`:53 |
| `.claude/agents/verificator-imagini.md`:34 | tot punctul 3d («**Poza reală făcută de Andreea** (ex. swatch-uri, în plan și aprobată): …») |
| `prompts/instagram_post_prompt.md`:58 | «, și pozele noi facute de ea (ex. swatch-uri), puse in plan de director si aprobate de ea» |
| `prompts/instagram_photo_prompt.md`:72 | «, si pozele noi facute de ea (ex. swatch-uri), puse in plan de director si aprobate de ea» |
| `verificare.md`:217 | «și pozele noi făcute de ea, aprobate în plan» |
| `GRESELI-CARE-NU-SE-REPETA.md`:11 | «pozele reale pe care le face ea (ex. swatch-uri) intră când directorul le pune în plan și ea aprobă (`reguli_imagini.md` §1)» |
| `REGULI-COMUNE.md`:6 | același fragment ca la GRESELI 11 |

Jurnalul (`preferinte.md` rd. 801–802, 879–925) rămâne neatins.

## C. Ce NU contrazice exemplele ei (nu se șterge nimic)
- `reguli_imagini.md`:8, :10, :57; `identitate_vizuala.md`:35, 74; `abordare-noua/04`: permit exact ce arată exemplele.
- «Personaje AI repetitive» (`abordare-noua/08`:159) și «același chip feminin generat AI» (`01` §4, §7) nu contrazic «trăsăturile fidele» (`04`); `08` e salvat fără implementare (`preferinte.md` rd. 1394).
- `reguli_imagini.md`:55 și `GRESELI` 5 (poza lipsă a unui PRODUS): poze ale produselor, folosite ca referință; exemplele ei le folosesc.
- «Poza reală ca rezervă» (`reguli_imagini.md`:40, `CLAUDE.md`:57): neschimbat.
- «Sesiune foto», «poze în folosință»: nu apar în nicio regulă, fișă sau prompt; doar în propunerile din 26.11 (`outputs/planuri/`, necitite) și în `audit/2026-11-26-implementare-propuneri-postari-wow.md`, B5.c («O sesiune foto cu produsele ei … poate fi item de plan; o aprobă ea»). Raportul rămâne neaplicat (`preferinte.md` rd. 1395); fraza din B5.c nu se aplică.

## D. Întrebări pentru ea (nu șterg singur)
1. **Produsul «element central»** (`abordare-noua/07` rd. 22, regula 2; copii: `instagram_carousel_prompt.md`:32, `agent-carusel.md`:19): în selfie-urile ei produsul e în mână, în cadru, iar fața e la fel de vizibilă. Nu pot stabili din text dacă selfie-ul respectă «produsul e elementul central». Trimitere: raportul 26.11, C1. Dacă ea spune că nu, textul de șters e «Fotografia produsului trebuie să fie elementul central.» (`07`) și «produsul e elementul central;» (cele două copii).
2. Grupul B: vrea să dispară și excepția «pozele făcute de ea»?
3. **Selfie generat într-o recenzie** (EXPERIENȚĂ): `reguli_imagini.md`:10, `instagram_carousel_prompt.md`:16, `agent-poza.md`:46 spun «stil/ilustrație, nu dovadă»; `01` §7: «AI … nu înlocuiește experiența autentică». Exemplele nu le contrazic; dacă vrea altceva, spune ea.

## G. Toate textele care spun cine are prioritate sau «câștigă» (Completare 3)

Fără reguli noi. Cele repetate identic sunt grupate; fiecare fișier:rând e listat. «Șterge» = fragmentul dispare, restul propoziției/punctului rămâne. Căutat: «câștig», «prioritate», «nu bate», «se aplică peste», «mai presus», «ordinea/lanțul de prioritate», «ordinea la conflict» în `CLAUDE.md` (rădăcină), `content_agent/*.md`, `prompts/`, `context/`, `context/abordare-noua/`, `.claude/agents/`.

### G1. Propoziția «La diferență câștigă fișierul-sursă …» (rd. 7 din fișele din `.claude/agents/`)
Șterge propoziția: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă.» (la `research.md`, `verificator-fapte.md`, `verificator-imagini.md`: «…deciziilor ei din 14.11+ din `preferinte.md`, care câștigă.»; la `director-marketing.md`: capătul «…`preferinte.md`, care câștigă.»).
Fișiere, rd. 7: `agent-carusel`, `agent-postare`, `agent-poza`, `agent-reels`, `agent-stories`, `arbitru`, `auditor-copywriting`, `auditor-reguli`, `creative-director`, `director-marketing`, `research`, `verificator-fapte`, `verificator-imagini`, `visual-designer`.
Rămâne incomplet: fișele nu mai spun ce faci când fișa și fișierul-sursă diferă (rămâne doar semnalarea către orchestrator, G2).

### G2. Excepția BLOCANT «… câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi …»
Text vechi (forma din `agent-poza.md`:94, `agent-postare.md`:95, `research.md`:52, `visual-designer.md`:41, `agent-reels.md`:46, `director-marketing.md`:57, `agent-stories.md`:51, `agent-carusel.md`:31, `verificator-fapte.md`:96, `verificator-imagini.md`:35, `creative-director.md`:39 și :28, `auditor-copywriting.md`:54 și :177 — la ultimele trei am văzut doar fragmentul «câștigă ea, fără BLOCANT»): «Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea.»
Text nou: «Dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, fișierul vechi se actualizează; nu e BLOCANT. BLOCANT doar între reguli la fel de noi sau neacoperite de ea.»
Variante: `agent-carusel.md`:31 (fără «din 14.11+ … la fel de noi»: «dacă una e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT.» → «… fișierul vechi se actualizează; nu e BLOCANT.»). `verificator-fapte.md`:104 e tratat la G3. Aceeași clauză «câștigă ea» în `auditor-reguli.md`:41 (G4). Textul nou reia formularea existentă «fișierul vechi se actualizează» (`GRESELI` 3, `CLAUDE.md`:56).

### G3. Trimiteri la lanțul de prioritate (fișe)
- `agent-reels.md`:46: șterge «Lanțul de prioritate este în `CLAUDE.md` („Prioritate la conflict”).»
- `director-marketing.md`:57: șterge «Lanțul de prioritate este în `CLAUDE.md`.»
- `research.md`:53: șterge tot punctul «18. Ordinea de prioritate: `CLAUDE.md` („Prioritate la conflict”).»
- `verificator-fapte.md`:104: șterge tot punctul «6. Prioritate la conflict: lanțul din `content_agent/CLAUDE.md` doar propune rezolvarea; conflictele reale între reguli la fel de noi sau neacoperite de ea se anunță Andreei; dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea.» (rămâne incomplet: punctul spunea și «conflictele reale … se anunță Andreei»; această idee e deja în rd. 96 al aceluiași fișier).
- `verificator-imagini.md`:35: șterge «**Prioritate la conflict (2026-10-06):** vezi `content_agent/CLAUDE.md`, «Prioritate la conflict». » și înlocuiește excepția cu textul de la G2; «Conflict nerezolvabil: … BLOCANT …» rămâne.
- Rămâne incomplet la ștergerea punctelor: renumerotarea punctelor următoare (nu scriu text nou).

### G4. `auditor-reguli.md` (fișa mea)
- rd. 22 (pct. 3): șterge tot punctul «3. **Ordinea de prioritate:** pentru fiecare conflict, ce regulă ar câștiga după ordinea din `CLAUDE.md` („Prioritate la conflict”: Andreea acum, … intrarea cea mai nouă o înlocuiește pe cea veche).»
- rd. 39 (pct. 5): șterge «La orice diferență între o copie și locul unic, câștigă locul unic (`CLAUDE.md`, „Loc unic pentru reguli repetate”), **cu excepția … atunci câștigă ele, iar locul unic se actualizează** (`CLAUDE.md`, „Prioritate la conflict”). La „regula care câștigă” pui pe primul loc `abordare-noua/` … locul unic apare doar ca loc unde e scrisă regula.» Rămâne: «Tu semnalezi diferența; corectura se face prin protocol.»
- rd. 40 (pct. 6): șterge tot punctul («`context/abordare-noua/` … câștigă la conflict (`CLAUDE.md`, „Prioritate la conflict”).»).
- rd. 41 (pct. 7): ca la G2 (cu «o raportezi cu fișierul vechi de actualizat» păstrat).
- rd. 42 (pct. 8): «după ordinea de prioritate și excepția din 14.11» → șterge; rămâne «Un conflict care nu se poate rezolva în siguranță îl marchezi **BLOCANT**.»
- rd. 44 (pct. 10): «regula care câștigă,» → șterge. rd. 60 (livrabil): «regula care câștigă,» → șterge. rd. 83: «regula care câștigă și corectura propusă» → «și corectura propusă».
- Rămâne incomplet: rd. 22/40 dispar, deci fișa nu mai spune cum compari o schimbare propusă cu regulile existente (pct. 8, «Modificare propusă») după vreo ordine; rămâne «conflict / fără conflict» (rd. din secțiunea 5, pct. 7).

### G5. `arbitru.md` și criteriul «sursa și faptele câștigă»
Formularea «sursa și faptele câștigă» e criteriul arbitrului pentru formulare, nu o regulă între fișiere. Reformulare fără «câștigă»: «sursa și faptele câștigă» → «sursa și faptele decid»; «Sursa câștigă: păstrezi «de obicei» …» → «Sursa decide: păstrezi «de obicei» …».
Fișier:rând: `arbitru.md`:3 (în `description`, ««sursa si faptele castiga»» → «… decid»), :10, :20 (ambele), :31; `content_agent/CLAUDE.md`:70 și :141; `orchestrator.md`:27.
Parantezele «(în afara excepției din 14.11: abordarea nouă câștigă)»: șterge-le la `arbitru.md`:3, :10, :31 (:21 conține «câștigă ea, fără BLOCANT» → G2).
Notă: `arbitru.md`:3, :20, :21, :31 le-am văzut doar ca fragmente (Grep), nu integral.

### G6. `content_agent/CLAUDE.md`
- rd. 7: «(13 rânduri: direcția în vigoare, câștigă la conflict; citit de toți agenții;» → «(13 rânduri: direcția în vigoare; citit de toți agenții;».
- rd. 54: șterge «La conflict cu `brand.md`, `audience.md`, `content_strategy.md`, `identitate_vizuala.md`, `tone_of_voice.md` sau sabloanele din `prompts/`, profilul castiga, cu exceptia `abordare-noua/` si a deciziilor ei din 14.11 incoace (vezi „Prioritate la conflict”).`
- rd. 56: șterge tot punctul «- **Prioritate la conflict.** 1) Ce spune Andreea acum: … 4) Acest fișier. O intrare datată … nu bate profilul și nu bate o intrare și mai nouă; când o aplici, actualizezi și textul vechi.» Rămân (existente, fără «câștigă»): «`context/abordare-noua/` și intrările din 14.11 încoace din `context/preferinte.md`: fișierul vechi se actualizează pe loc.» și «Un conflict real între două reguli la fel de noi sau neacoperite de ea se anunță Andreei; nu se alege pe tăcute.» Text nou: «- **Conflict între reguli.** Fișierul vechi care contrazice `context/abordare-noua/` sau o intrare din 14.11 încoace din `context/preferinte.md` se actualizează pe loc. Un conflict real între două reguli la fel de noi sau neacoperite de ea se anunță Andreei; nu se alege pe tăcute.»
- rd. 70: șterge «; ordinea de prioritate doar propune rezolvarea (exceptia din „Prioritate la conflict”)»; «sursa și faptele câștigă» → G5.
- rd. 103: șterge «**La orice diferență între o copie și locul unic, câștigă locul unic, cu excepția cazului în care `context/abordare-noua/` sau o decizie a Andreei din 14.11 încoace din `context/preferinte.md` spune altceva: atunci câștigă ele, iar locul unic se actualizează**;» rămâne «`auditor-reguli` semnalează diferența, iar corectura se face prin protocol.»
- rd. 112: șterge rândul «| Ordinea de prioritate la conflict | `CLAUDE.md` („Prioritate la conflict”); celelalte fisiere doar trimit aici |».
- rd. 115: șterge «(la diferenta castiga `REGULI-COMUNE.md`)».
- rd. 133: «; `auditor-copywriting.md` e copie, la diferență câștigă `verificare.md`» → «; `auditor-copywriting.md` e copie».
- rd. 135: șterge tot rândul «`context/abordare-noua/` și deciziile ei din 14.11 încoace din `preferinte.md` câștigă și față de locul unic (vezi „Prioritate la conflict”).»
- rd. 161: «(câștigă la conflict)» → șterge.
- Rămâne incomplet: secțiunea «Loc unic pentru reguli repetate» nu mai spune ce faci la diferență copie/loc unic (rămâne semnalarea + protocol).

### G7. `CLAUDE.md` (rădăcină), rd. 8
Șterge «; câștigă la conflict cu fișierele mai vechi» (din paranteza «direcția în vigoare, Andreea 14.11: «Tot ce am spus intră de ce vreau de acum încolo»; câștigă la conflict cu fișierele mai vechi»). Rd. 8 conține și trimiterea la ordinea de citire (rămâne).

### G8. Fișierele ei de bază
- `GRESELI-CARE-NU-SE-REPETA.md`:3: «dacă o regulă din oricare fișier spune altceva decât `context/abordare-noua/` sau decât o decizie a ei din 14.11 încoace din `context/preferinte.md`, câștigă abordarea nouă, fără anunț; fișierul vechi se actualizează.» → «… `context/preferinte.md`, fișierul vechi se actualizează, fără anunț.»
- `REGULI-COMUNE.md`:3: șterge «; la orice diferență câștigă acest fișier (iar `context/abordare-noua/` și deciziile ei din 14.11 încoace din `context/preferinte.md` câștigă față de el, vezi `CLAUDE.md`, „Prioritate la conflict")». Rămâne: «**Loc unic** pentru ce se repetă în toate fișele și prompturile. Fișele trimit aici cu o linie. Ordinea de citire: …»
- `REGULI-COMUNE.md`:36: șterge «; la diferență, pentru TIP: STUDIO câștigă acel fișier».

### G9. Context și prompturi
- `context/reguli_imagini.md`:3: șterge «La conflict cu alt fișier se aplică ordinea din `CLAUDE.md`, „Prioritate la conflict” (loc unic): `context/abordare-noua/` și deciziile ei mai noi din `preferinte.md` câștigă și față de acest fișier.»
- `context/instagram_brand_strategy_profile.md`:3: șterge «La conflict cu `brand.md`, `audience.md`, `content_strategy.md`, `identitate_vizuala.md`, `tone_of_voice.md` sau șabloanele din `prompts/`, câștigă acest profil; excepție: `context/abordare-noua/` și deciziile ei din 14.11 încoace din `context/preferinte.md` câștigă și peste profil (`CLAUDE.md`, „Prioritate la conflict”).» (rămâne «SURSĂ DE REFERINȚĂ pentru toți agenții (aprobat de Andreea, 06.10.2026).»)
- `context/abordare-noua/00-CITESTE-ma.md`:5: «**Ordinea la conflict (decis de ea):** 1) ce spune Andreea acum (…) › 2) profilul strategic și celelalte fișiere mai vechi. Unde un fișier vechi spune altceva decât acest folder (…), câștigă acest folder; fișierul vechi se actualizează … Între două lucruri spuse de ea tot azi, câștigă cel mai nou.» → «Unde un fișier vechi spune altceva decât acest folder (public, piloni, rubrici, Reels, Stories, vizual, ritm), fișierul vechi se actualizează când o cere ea, fără să-i mai cerem confirmare pentru fiecare diferență.» (șterge «**Ordinea la conflict (decis de ea):** 1) … › 2) …», «câștigă acest folder;» și ultima propoziție).
- `context/abordare-noua/07-art-direction-beauty-editorial.md`:3: «(aceeași prioritate ca `01`–`06`: câștigă la conflict cu fișierele mai vechi; vezi `00-CITESTE-ma.md`)» → șterge parantezele (rândul e nota echipei; textul ei de la rd. 5 încolo nu se atinge).
- `context/preferinte.md`:13: șterge tot punctul «9. **PRIORITATE LA CONFLICT (actualizat 2026-10-06, vezi `CLAUDE.md`):** … N8, 13.10)». Celelalte apariții din `preferinte.md` (rd. 156, 212, 214, 219, 270, 323, 341, 437, 726, 772, 825–826, 957–967, 1012, 1042, 1050–1066, 1165) sunt intrări datate de jurnal: nu se editează.
- `content_agent/STARE.md`:95: șterge «**Când exemplul ei și interpretarea mea se bat, câștigă exemplul ei.**»
- `content_agent/orchestrator.md`:31: fragmentele «„Prioritate la conflict” se aplică: un fișier vechi vs abordarea nouă (…)» și «câștigă abordarea nouă.» (rând văzut doar ca fragment): șterge fraza care conține «câștigă abordarea nouă»; :38: șterge «(cu excepția din `CLAUDE.md`, „Prioritate la conflict”)»; :27: G5.
- `prompts/instagram_photo_prompt.md`:7, `instagram_post_prompt.md`:7, `instagram_stories_prompt.md`:7, `instagram_reels_prompt.md`:8: șterge «; ordinea la conflict: `CLAUDE.md`, „Prioritate la conflict”».

### G10. «Prioritate» în alt sens (nu sunt reguli de conflict; ea decide dacă rămân)
Dacă le vrea scoase, reformulare fără «prioritate/mai presus»:
- «Brieful … are prioritate / au prioritate față de alegerile tale»: `agent-postare.md`:38 («9. Brieful directorului are prioritate (obiectiv, mesaj, hook, fapte).» → «… se respectă (…)»); `agent-poza.md`:29 (idem); `agent-reels.md`:83 («au prioritate față de alegerile tale» → șterge); `instagram_carousel_prompt.md`:6, `instagram_photo_prompt.md`:35, `instagram_post_prompt.md`:47, `instagram_reels_prompt.md`:35 (șterge «au prioritate față de alegerile tale»; «îl citești primul / respectă-l» rămâne complet).
- «Regula „nimic inventat” ramane mai presus de orice formula» (`instagram_photo_prompt.md`:9, `instagram_post_prompt.md`:9, `instagram_reels_prompt.md`:13, `instagram_stories_prompt.md`:15) → «Regula „nimic inventat” se aplică oricărei formule.»
- «poza reală a produsului (are prioritate la aspectul produsului)» (`agent-reels.md`:31), «poza produsului e referință cu prioritate» (`agent-reels.md`:95), «Prioritate: aspectul produsului din poza reala de referinta» (`instagram_reels_prompt.md`:47): se șterge «(are prioritate la aspectul produsului)», «cu prioritate», «Prioritate:» (rămâne «aspectul produsului din poza reală de referință»).
- «logica are prioritate» (`GRESELI`:13, pct. 7): «(logica are prioritate; o treime din imagine = țintă, nu limită …)» → «(logica contează mai mult decât numărul de cuvinte; …)» — atenție: același rând e în discuție la raportul 26.11, C2; îl las la decizia ei.
- «experiențele reale să aibă prioritate» (`08`:218; `beauty-editorial-strategy-v2.0.md`:43): textul ei verbatim, respectiv ciorna neaplicată; nu se ating.

## E. Evidența citirii

**Integral:** cererea (cu completările 1–3, citite până la 2; vezi nota); `GRESELI-CARE-NU-SE-REPETA.md`; `CLAUDE.md` (content_agent); `REGULI-COMUNE.md`; `abordare-noua/00, 01, 03, 04, 07`; `audit/2026-11-26-implementare-propuneri-postari-wow.md`; `context/reguli_imagini.md`; `context/identitate_vizuala.md`; `context/instagram_brand_strategy_profile.md`; `prompts/instagram_carousel_prompt.md`; `prompts/instagram_photo_prompt.md`; `agent-poza.md`, `agent-carusel.md`, `agent-postare.md`, `verificator-imagini.md`; README-ul exemplelor.

**Parțial:** `preferinte.md` rd. 187–194, 1380–1400 + Grep (rândurile lungi omise nelecturate); `abordare-noua/08` rd. 136–177 + Grep; `instagram_post_prompt.md` rd. 50–94; `orchestrator.md` rd. 50–57 + Grep; Grep-only: `abordare-noua/02, 06`, `tone_of_voice.md`, `content_strategy.md`, `verificare.md`, `unelte.md`, `director_marketing.md`, `visual-designer.md`, `agent-stories.md`, `agent-reels.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `studio_campanie.md`, `STARE.md`, `arbitru.md`, `auditor-copywriting.md`, `auditor-reguli.md`, `creative-director.md`, `research.md`, `verificator-fapte.md`, `director-marketing.md`.

**Necitite:** `abordare-noua/05`; `limba_romana_beauty.md`, `brand.md`, `audience.md`; `outputs/` (inclusiv planurile 26.11); `knowledge/` în afară de README; imaginile exemplelor (nu le-am deschis; m-am bazat pe README); completarea 3 din fișierul cererii (m-am bazat pe mesajul orchestratorului: «Completare 27.11 (3)»; nu am recitit fișierul după completarea 2).

**Consecință (NEVERIFICAT):** textele de la G (doar fragmente prin Grep) la `arbitru.md`:3, :20, :21, :31, `auditor-copywriting.md`:54, :177, `creative-director.md`:28, `orchestrator.md`:31 trebuie confirmate pe rândul întreg înainte de aplicare; la celelalte rânduri textul exact e cel citat. Fișierele fără «câștig/prioritate» în Grep nu au fost citite integral, deci dacă mai conțin texte despre contradicția cu exemplele ei rămâne NEVERIFICAT. Verificare incompletă; fără verdict CURAT.

**Grupe:** *confirmate direct în sursă:* A1, tabelul B, C, G (cu excepția fragmentelor de mai sus). *Neconfirmate:* ce cereri «poze făcute de mine» vizează (D2); dacă selfie-urile respectă «produsul central» (D1). *Ipoteze:* B vizează mecanismul «poze făcute de ea în plan». *Decizii ale ei:* D1–D3, G10.

## F. Reguli verificate
- ✓ Nu am modificat nicio regulă; am scris doar în `content_agent/audit/`.
- ✓ Nu am atins `outputs/`.
- ✓ Fără analiza «cine câștigă» în analiza contradicțiilor (A–D); secțiunea G listează doar textele care o conțin, pentru ștergere.
- ✓ Fără reguli noi: textele noi reiau formulări existente (marcat unde e cazul).
- ✓ Instrucțiunile rămase incomplete după ștergere sunt semnalate (G1, G3, G4, G6), fără text nou.
- ✓ Text exact (fișier, rând, vechi, nou) la A1, B, G.
- ✗ Verificare completă: nu (secțiunea E).
