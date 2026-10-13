# Audit reguli — 2026-10-13 (dupa introducerea: Pasul 0 tip->surse, „puteti inventa” restrans la EXPERIENTA/MIXT, produse reale doar EXPERIENTA/MIXT, fara intrebari de fapt)

**REZULTAT: CONFLICTE** — 2 BLOCANT, restul rezolvabile dupa ordinea de prioritate (castigatorul e indicat). Nu am modificat nicio regula. Nu am citit si nu am verificat `outputs/` (in afara de existenta fisierelor citate). Corecturile se aplica doar dupa aprobarea Andreei, cu intrare datata in `preferinte.md`.

Citit integral (inclusiv randurile lungi): `/CLAUDE.md`, `content_agent/CLAUDE.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `verificare.md`, `unelte.md`, `context/*.md` (preferinte pana la r.282), `prompts/*.md` (6), `.claude/agents/*.md` (14). Nu am citit `knowledge/*.md` (nu sunt reguli).

Ordinea de prioritate folosita (CLAUDE.md:53): Andreea acum > profil > `reguli_imagini.md` (la imagini) > `CLAUDE.md` > `preferinte.md` (cea mai noua intrare).

---

## A. BLOCANT

### 1. BLOCANT — CONFLICT REGULI: „experientele/parerile se pot inventa, fara marcaj” vs „nu adaugi experiente neexprimate” / „[DE APROBAT]” / „doar reale, cu sursa”
Sunt trei familii de text care nu pot fi toate adevarate:

**Familia 1 — „puteti inventa”, fara marcaj, fara intrebari** (11.10):
- `CLAUDE.md:59`, `CLAUDE.md:114` (tabel loc unic: „experiente/pareri da”), `GRESELI:12`, `verificare.md:26`, `tone_of_voice.md:25`, `instagram_carousel_prompt.md:105`, `instagram_post_prompt.md:46` („completezi tu experientele/parerile”), `:65-69`, `instagram_reels_prompt.md:49`, `agent-postare.md:21-22` („experientele si gandurile in tonul ei le poti scrie tu”), plus 9 fise de agenti (r.20).

**Familia 2 — restrictia 12.10 / 13.10** (nu adaugi experiente, motive, preferinte neexprimate):
- `GRESELI:22` (regula 16, „Înlocuiește «puteți inventa» (11.10) în partea de observații/motive”), `limba_romana_beauty.md:37`, `CLAUDE.md:45` („fără concluzii sau experiențe inventate”), `verificare.md:18` („fără concluzii sau experiențe inventate”).
- Aceeasi propozitie de fiecare data contine si familia 1 si familia 2 (clauza lipita „doar în limitele regulii «dezvolți, nu copiezi»”). Rezultat: „experientele se pot inventa” + „nu adaugi experiente neexprimate” in aceleasi randuri (ex. `CLAUDE.md:59`, `verificare.md:26`).

**Familia 3 — „marcat [DE APROBAT]”, „reale, cu sursa”, „nimic inventat”** (inca in vigoare in text):
- `instagram_brand_strategy_profile.md:53` („agentul poate propune formulări/experiențe noi, marcate `[DE APROBAT]`; dacă ea le aprobă, pot intra”) — **profilul castiga la conflict** (`CLAUDE.md:51`, `:53`).
- `CLAUDE.md:68` („o experienta/parere a ei primeste `[DE APROBAT]`, nu BLOCANT”), `director_marketing.md:137-138` („fără sursă sunt marcate `[DE APROBAT]`”), `verificator.md:10` („lista frazelor la persoana I cu sursa sau [DE APROBAT]”) vs `verificator.md:20` („fara marcaj”), `brand.md:29` („Agentul nu inventeaza calatorii, momente sau ganduri; ce propune el e marcat `[DE APROBAT]`”), `verificare.md:50` („opinia e a ei, cu sursă, altfel `[PAREREA MEA]`”), `verificare.md:51-52` (Dovada/Culise: „toate reale, cu sursă”), `content_strategy.md:34`, `:180-183`, `:241` („nu se inventează”, „agentul sare peste”, „nu se completează”), `plan_continut.md:42`, `:143` (aceeasi pagina mai spune si „fără marcaj `[DE APROBAT]`”).
- Contradictii in acelasi fisier: `CLAUDE.md:45` vs `:59`; `verificare.md:18` vs `:26`; `instagram_post_prompt.md:45-46` („completezi tu”) vs `content_strategy.md:180-182` („sare peste… nu o foloseste ca sa nu inventeze”); `agent-postare.md:21` („ce a simtit/gandit vin doar de la Andreea”) vs `:22` („gandurile… le poti scrie tu”).

**Care castiga dupa ordine:** Andreea acum (12.10/13.10, regula 16 = varianta restransa) si profilul indica acelasi lucru pe fond (nu se adauga experiente neexprimate). Dar profilul impune **marcaj + aprobare**, iar 11.10 spune **fara marcaj**; `CLAUDE.md:53` spune ca ordinea nu mai rezolva singura conflictele reale. De aceea il marchez BLOCANT: Andreea trebuie sa confirme o singura propozitie.

**Intrebare pentru Andreea (un singur raspuns):** „Pot formula o opinie dezvoltata din nota ta fara marcaj (ok), dar o experienta noua pe care nu ai spus-o (ex. «il recumpar pentru ca…») nu intra niciodata, nici marcata?” Daca DA → se aplica corectura de mai jos.

**Corectura propusa (dupa raspuns):** un singur text canonic in `CLAUDE.md:59` (loc unic): „La EXPERIENTA/MIXT dezvolti observatiile ei in vorbirea ei, fara marcaj si fara intrebari, in limitele regulii 16 (nu schimbi sensul; nu adaugi experiente/motive/preferinte neexprimate; nu faci subiectivul obiectiv). Faptele despre produse, cifrele, preturile si rezultatele masurate nu se inventeaza la NICIUN tip.” In restul fisierelor (GRESELI:12 ramane; verificare:26, tone_of_voice:25, 3 prompturi, 9 fise) se inlocuieste textul cu o trimitere la `CLAUDE.md:59`. Se scot/aliniaza: profil:53 (prin protocol, e profil), `CLAUDE.md:45` (ok dupa reformulare), `CLAUDE.md:68`, `director_marketing.md:137-138`, `verificator.md:10`, `brand.md:29`, `verificare.md:50-52`, `content_strategy.md:34,180-183,241`, `instagram_post_prompt.md:45-46,65-67`, `agent-postare.md:21-22`, `plan_continut.md:42,143`.

### 2. BLOCANT — CONFLICT REGULI: postarea personala cere fapte pe care nu le poti inventa, nici cere
- Tipul „postare personală” e EXPERIENTA (`CLAUDE.md:45`). Faptele vin „doar de la ea” (`brand.md:28-29`, `content_strategy.md:34-41`, `agent-postare.md:21`); regula 16(2) interzice experiente neexprimate (`GRESELI:22`); `GRESELI:11` (regula 5): „Nu-i pui Andreei întrebări de fapt”, exceptie doar „tip neclar”.
- In acelasi timp: `director_marketing.md:85-88` („o intreaba ce vrea sa faca si ce material are (loc, moment, gand, poze reale)”) si `preferinte.md:52` (Andreea, 29.09: „ma intreaba ce sa fac si decidem impreuna”). Intrebarea „ce material ai” e intrebare de fapt.
- **Castiga:** Andreea 11.10/13.10 (regula 5 e mai noua decat 29.09; 29.09 ramane valabila doar pentru „alegerea ideii”). Dar practic o postare personala nu are de unde sa-si ia faptele → fluxul de postare personala este oprit pana decide Andreea cum se da materialul.
- **Corectura propusa (dupa aprobare):** `director_marketing.md:85-88`: directorul propune 2-3 idei **numai din `knowledge/despre_mine.md` + `knowledge/poze/personal/`**; intreaba doar „care idee?”; daca ideea aleasa nu are material in knowledge, se propune alta idee, nu se cere material. In `GRESELI:11` se scrie exceptia: „alegerea ideii (nu fapte)” si „tip neclar”.

---

## B. CONFLICTE cu castigator clar (de corectat dupa aprobare)

### 3. Mecanismul de conflict se contrazice insusi
- `CLAUDE.md:53`: „ordinea de mai jos NU mai rezolva singura conflictele — orice conflict real… se anunta Andreei, nu se alege pe tacute”.
- `CLAUDE.md:68`: „conflict de reguli: aplici mai intai ordinea de prioritate, BLOCANT doar daca nu il rezolva”.
- `auditor-reguli.md:17,25` si fisele agentilor (r.22) merg pe a doua varianta in parte („nu alegi pe ghicite” = prima).
- **Castiga:** `CLAUDE.md:53` (12.10, mesajul Andreei „se bat cap in cap, se anunta pe Andreea”). **Corectura:** `CLAUDE.md:68` — scos „aplici mai intai ordinea de prioritate, BLOCANT doar daca nu il rezolva”; ordinea ramane doar ca recomandare in raport („castiga X”), anuntul catre Andreea e obligatoriu. Aliniat si `auditor-reguli.md:17,25`.

### 4. `GRESELI:23` (regula 17) se aplica „DOAR la EXPERIENȚĂ/MIXT… La EDUCAȚIONAL nu se aplică”
- Regula 17 e Pasul 0 (tip → surse). Ultima propozitie lipita din regula 6/16 face ca Pasul 0 sa nu se aplice tocmai la EDUCATIONAL, unde are cel mai mare rost.
- **Castiga:** intentia din `CLAUDE.md:44-49` (Pasul 0 se aplica la toate tipurile). **Corectura:** sterge ultima propozitie din `GRESELI:23`.
- Aceeasi clauza lipita („Se aplică DOAR la EXPERIENȚĂ/MIXT… La EDUCAȚIONAL nu se aplică”) apare dupa „Nu se inventeaza fapte despre produse, cifre, preturi” in `CLAUDE.md:59`, `verificare.md:26`, `tone_of_voice.md:25`, `instagram_carousel_prompt.md:105`, `instagram_post_prompt.md:69`, `instagram_reels_prompt.md:49` si in 8 fise (`agent-carusel`, `agent-poza`, `agent-postare`, `agent-reels`, `agent-stories`, `director-marketing`, `verificator`, `corector-logica`, r.20/62). Citita literal: la EDUCATIONAL interdictia „nu inventezi fapte despre produse/cifre” nu se aplica. **Corectura:** clauza se refera doar la *permisiunea* de a dezvolta experiente/pareri; interdictia faptelor inventate se aplica la TOATE tipurile (vezi textul canonic de la pct. 1).

### 5. „Pasul urmator: intrebarea pentru un fapt” vs „fara intrebari de fapt”
- `instagram_post_prompt.md:114-115`, `instagram_photo_prompt.md:142-143`, `instagram_reels_prompt.md:103-104`, `instagram_stories_prompt.md:125-126`: „incheie cu o singura propunere… de exemplu… **intrebarea pentru un fapt care ar face continutul mai bun**”.
- vs `GRESELI:11`, `instagram_carousel_prompt.md:163` („Nu pui intrebari de fapt Andreei”), `preferinte.md:251`.
- **Castiga:** `GRESELI:11` (13.10). **Corectura:** in cele 4 prompturi: „de exemplu varianta TikTok / urmatorul pas de generare”, fara „intrebarea pentru un fapt”.

### 6. `prompts/README.md:43-44` invechit
- „Daca nu dai destule detalii pentru un continut credibil (mai ales pentru postare/reel, unde nu se inventeaza experiente), Claude te intreaba inainte sa scrie.” — contrazice `GRESELI:11` si „puteti inventa”/regula 16.
- **Castiga:** `GRESELI:11`. **Corectura:** inlocuit cu „Daca tipul continutului (experienta/educational/mixt) nu se poate stabili din cerere, Claude te intreaba o data, scurt; altfel nu iti pune intrebari de fapt.”

### 7. Alte locuri care inca pun intrebari de fapt / lista de exceptii incompleta
- `GRESELI:11` spune ca **singura** exceptie e tipul neclar; dar raman intrebari de rutare: `CLAUDE.md:40-41` („intreab-o ce vrea”), `/CLAUDE.md` („intreaba inainte sa scrii”), `instagram_stories_prompt.md:39-40` („intreab-o pentru ce vrea Stories”). Sunt intrebari de format, nu de fapt (si `preferinte.md:266` le mentine explicit).
- `plan_continut.md:32-37` (coloana „Ce trebuie de la Andreea”: „Confirmă că încă pune primerul MUP pe toată fața”, „Care 4 produse”, „notele sunt încă ale ei?”) si `:52-57` („Ce are nevoie directorul de la Andreea”) sunt intrebari de fapt.
- **Castiga:** `GRESELI:11`. **Corectura:** (a) `GRESELI:11` — exceptii enumerate: tip neclar + format al cererii neclar (rutare) + alegerea ideii; (b) planul: coloana „Ce trebuie de la Andreea” = doar „aprobare idee” si „poze de generat”; faptele lipsa → alt unghi/produs (cum spune deja `verificare.md:99`, `identitate_vizuala.md:66-67`).

### 8. Forma „Analiză/Demonstrație cu produse ale ei” la Educatie vs Pasul 0
- `content_strategy.md:175-178`: forma educationala „Analiză (de ce un exemplu a mers — produs/look testat de ea, cu sursă)” si „Demonstrație”; `plan_continut.md:34` (09.10 „Educație… Analiză + Demonstrație cu 2 exemple reale ale ei… părerea ei despre Hope”) — pilonul se numeste „Educatie”, dar foloseste notele ei.
- vs `CLAUDE.md:46-47`, `verificare.md:19`: la EDUCATIONAL notele/parerile ei NU intra decat daca brief-ul le cere.
- `plan_continut.md:32-36` nu are „TIP”; doar `:37` (12.10) a primit „TIP: EDUCAȚIONAL”. `director_marketing.md:113-115` il cere obligatoriu in brief.
- **Castiga:** `CLAUDE.md:44-49` (13.10). **Corectura:** `content_strategy.md:175-178`: „Analiză = MIXT (brief-ul spune ce parte e experienta ei)”; pilonul „Educatie” nu implica automat tipul EDUCATIONAL; `plan_continut.md:32-37`: adaugat TIP pe fiecare item (07.10 EXPERIENTA; 08.10 EXPERIENTA; 09.10 MIXT; 11.10 EXPERIENTA; 12.10 EDUCATIONAL).

### 9. Educational: „[F] research obligatoriu” vs „cunostinte generale acceptate” vs „nu porni agenti”
- `instagram_carousel_prompt.md:30`: la EDUCATIONAL „motivul = dovada din raportul research”; `:104`: „doar cunostinte general acceptate”.
- `CLAUDE.md:46` si `verificare.md:19`: „cunostinte generale acceptate SAU fapte cu sursa din research”.
- `CLAUDE.md:127`: `research` ramane „pentru cazuri speciale”; `GRESELI:15` (r.9): nu porni agenti pentru ce poti face singur; `unelte.md:13`: executantii nu cauta pe web.
- **Castiga:** `CLAUDE.md:46` (nu obliga research). **Corectura:** `instagram_carousel_prompt.md:30` — „EDUCATIONAL: dovada = cunostinta general acceptata sau [F] din research, daca exista raport”.

### 10. Bloc „IG crestere” cere „faptele ei” si „produsele ei” la orice tip
- `instagram_carousel_prompt.md:135` („doar din faptele ei: ex. «ten gras», numele produselor/brandurilor reale”), `instagram_post_prompt.md:94`.
- vs `verificare.md:116` (conditionat: „la EXPERIENTA/MIXT si produsele ei”) si `CLAUDE.md:46`.
- **Castiga:** `CLAUDE.md:46` / `verificare.md:116`. **Corectura:** in cele 2 prompturi: „la EDUCATIONAL cuvinte-cheie din tema (ex. «primer», «ten mixt») — nu din notele ei”.

### 11. „Tip neclar = ceri clarificare” — agentii nu pot cere (comunica doar prin fisiere)
- `CLAUDE.md:44`, `GRESELI:23`, 5 prompturi (r.3), 13 fise (r.8), `director_marketing.md:3,113`.
- vs `CLAUDE.md:131`/fise: „Agentii nu vorbesc direct… comunica prin fisiere”, `GRESELI:11` (singura intrebare o pune orchestratorul).
- **Corectura:** „Tip neclar → scrii in Fisa «TIP: NECLAR — de clarificat»; orchestratorul o intreaba pe Andreea o data, scurt, si opreste doar acel continut” (acelasi mecanism ca BLOCANT).

### 12. `evaluator-romana`: test orb vs Pasul 0
- `evaluator-romana.md:8` („verifici «Fisa de surse» si ca sursele corespund tipului”) vs `:13` („nu citesti notele sursa sau `knowledge/`”); etapa 2 (`:20`) primeste notele de la orchestrator.
- **Castiga:** testul orb (`:13`, `GRESELI:20`) in etapa 1; Pasul 0 doar in etapa 2. **Corectura:** `evaluator-romana.md:8` — „Pasul 0 se verifica doar in etapa 2, dupa testul orb”.

### 13. `verificator-imagini` nu poate da „BUN” la imaginile EDUCATIONAL
- `verificator-imagini.md:18` („Daca vreuna lipseste… NU dai verdict «BUN»”; comparatie produs cu produs cu poza reala), `reguli_imagini.md:42` si `verificare.md:137,150`.
- La EDUCATIONAL imaginile sunt generice, fara marca si fara poza de referinta (`verificare.md:99`, `identitate_vizuala.md:62`, `instagram_carousel_prompt.md:95`) → regula imposibila.
- **Corectura:** `verificator-imagini.md` + `reguli_imagini.md` §5: la EDUCATIONAL se verifica textul litera cu litera, fundalul, lipsa oricarei marci/cod lizibil inventat si coerenta setului; nu se compara cu poze reale.

### 14. Pasul 0 pus la agenti care nu produc/verifica continut
- `research.md:8`, `auditor-reguli.md:8`, `verificator-imagini.md:8`, `paznic-reguli.md:8`: „verifici Fisa de surse”. `research` aduce surse, nu verifica Fisa; `auditor-reguli` verifica reguli (nu continut: `auditor-reguli.md:12`).
- **Corectura:** `research.md:8` → „raportul tau este sursa [F] pentru EDUCATIONAL; nu amesteci note ale ei”; `auditor-reguli.md:8` → „verifici ca regulile Pasului 0 nu se bat intre ele”.

### 15. Imagini: exceptia EDUCATIONAL nu e in sursa unica
- `reguli_imagini.md` (r.5: castiga la imagini) nu mentioneaza tipul; exceptia „produse reale doar EXPERIENTA/MIXT” e scrisa doar in `verificare.md:98-99`, `identitate_vizuala.md:62`, `instagram_carousel_prompt.md:95` (insertie care rupe fraza: „…fara brand **Doar la tipul… ** (Andreea, 2026-09-25)”). Alte prompturi (`instagram_photo_prompt.md:79`) o au conditionat, `instagram_post_prompt.md:61` nu.
- `identitate_vizuala.md:59` („Daca nu exista poza reala… se cere poza”) vs `reguli_imagini.md:11` („Andreea nu face poze noi… pozele ei reale exista deja”) si `GRESELI:11`.
- **Castiga:** `reguli_imagini.md` la imagini. **Corectura:** o linie noua in `reguli_imagini.md` §1/§6 („La EDUCATIONAL: imagini generice, fara marca, fara referinta; produsele ei reale doar la EXPERIENTA/MIXT”) si rand in tabelul „Loc unic” (`CLAUDE.md:110-117`); celelalte trimit acolo; `identitate_vizuala.md:59` → „lipseste poza → alt produs/alt unghi”, nu „se cere poza”.

### 16. Stories: doua standarde si un standard oprit
- `instagram_stories_prompt.md:75-78` („Standard = doar share-ul postarii in Story… setul complet doar la cerere”) vs `:73-74` („Story oprit din 2026-09-27”), vs `CLAUDE.md:32`/`verificare.md:107` (2-3 frame-uri) si `preferinte.md:45` (standardul 26.09 marcat INLOCUIT).
- **Castiga:** `CLAUDE.md:17,32` + profil:49. **Corectura:** `instagram_stories_prompt.md:73-78` — scos „Standard = share”; „daca Andreea cere explicit Stories → set de 2-3 frame-uri”.

### 17. Descrierea fluxului difera in 4 locuri (aceeasi sarcina, pasi diferiti)
- `GRESELI:17` (r.11): scrii → citesti → un corector → Andreea genereaza → verifici imaginile (lipsesc `evaluator-romana` si `paznic-reguli`, deci r.11 vs r.12 si r.14 din acelasi fisier).
- `CLAUDE.md:127`: include evaluator-romana, corector, paznic; `verificator`, `verificator-fapte`, `director` = cazuri speciale.
- `verificare.md:133-140`: `corector-logica` CLAR, **`verificator-fapte` CORECT** (r.136) si **„verificatorul independent ruleaza inainte ca Andreea sa vada”** (r.139) ca puncte obligatorii.
- Executantii (`agent-carusel`…) scriu textul in prompturi/fise, dar `CLAUDE.md:127` spune „orchestratorul scrie textul”.
- **Castiga:** `CLAUDE.md:127` (11.10-12.10, cel mai nou si cel mai complet). **Corectura:** `GRESELI:17` trimite la `CLAUDE.md:127`; `verificare.md:136,139` → „daca a rulat” / „la cazuri speciale” (nu obligatoriu in fluxul simplu).

### 18. `CLAUDE.md:5` invechit
- „9 reguli scurte ale Andreei” vs `GRESELI` are 17 reguli. **Corectura:** „17 reguli (se completeaza)” sau fara numar.

### 19. Ramasite de limita de cuvinte
- `tone_of_voice.md:87` („Maxim ~8–10 cuvinte rămâne țintă”), `plan_continut.md:135,203,207` (reguli per item: „slide 2 max. ~25-30 cuvinte”, „hook ~8-10 cuvinte”) vs `GRESELI:13` (regula 7), `verificare.md:86`, `preferinte.md:256` (limita anulata).
- **Castiga:** `GRESELI:13`. **Corectura:** `tone_of_voice.md:87` — „pentru hook-ul de pe coperta: o propozitie scurta; fara numar fix”; `plan_continut.md:135` marcat [ISTORIC: limita anulata 11.10].

### 20. Numaratori invechite
- `corector-logica.md:34` si `verificare.md:78` spun „6 criterii”; sunt enumerate 10, respectiv 7. **Corectura:** „criteriile de mai jos”.

### 21. Structura din `CLAUDE.md` nu include fisiere active
- Arborele `CLAUDE.md:133-178` si harta `:78` nu mentioneaza `context/limba_romana_beauty.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `outputs/idei_in_asteptare.md`. Trimiteri ok (toate fisierele citate exista; `context/plan_istoric.md` apare doar ca propunere in `plan_continut.md:26`, nu ca referinta).
- **Corectura:** adaugate cele 3 randuri in arbore.

### 22. Referinte la `limba_romana_beauty.md` / `GRESELI` doar in unele locuri
- `GRESELI:19` cere citirea `limba_romana_beauty.md` pentru orice text; doar `instagram_carousel_prompt.md:27` o are; promptul de postare, poza, reels si stories nu. Niciun prompt nu mentioneaza `GRESELI` (e citit doar prin `CLAUDE.md:5` si fise). `GRESELI:5` („PRIMA, înainte de orice alt fișier”) vs prompturi r.5 („Inainte de orice, citeste profilul”) — ordine neclara.
- **Corectura:** o linie comuna in cele 5 prompturi: „1) `GRESELI…` 2) profilul 3) `limba_romana_beauty.md`”.

### 23. Mici contradictii/neconcordante
- `auditor-reguli.md:29` „Nu atingi `outputs/`” vs `:12,:29` (scrie raportul in `outputs/rapoarte/`) → „in afara de `outputs/rapoarte/`”.
- `instagram_post_prompt.md:77-84` (format de livrare: „Intrebare finala” mereu) vs `:59` si `tone_of_voice.md:33-37` (intrebarea doar la postarea cu o poza / caption lung).
- Caption TikTok: `tone_of_voice.md:38` („1-2 propozitii”) vs `instagram_carousel_prompt.md:10,131` si `instagram_post_prompt.md:16,90` („1-2 propozitii + intrebarea”). Loc unic = `tone_of_voice.md`.
- `verificare.md:8` / `CLAUDE.md:92` („sursa obligatorie pentru frazele la persoana I”) vs experientele dezvoltate fara sursa: acoperit de `verificare.md:8-9` (lista cu abatere declarata) — de clarificat la pct. 1.

---

## C. Dubluri care pot diverge (propunere de loc unic)
| Regula | Cate locuri | Loc unic propus |
|---|---|---|
| Clauza „Se aplică DOAR la EXPERIENȚĂ/MIXT… La EDUCAȚIONAL nu se aplică” + „puteti inventa” | ~22 (GRESELI 6+17, CLAUDE:59, verificare:26, tone_of_voice:25, 3 prompturi, 9 fise) | `CLAUDE.md:59`; restul = trimitere (tabelul `CLAUDE.md:114` o numeste deja loc unic, dar nu e respectat) |
| Pasul 0 „Fisa de surse” (3 formulari: `CLAUDE.md:44`, `verificare.md:16`, `director_marketing.md:113-115` cu alte denumiri „Surse permise/excluse”) | 5 prompturi + 14 fise + CLAUDE + verificare + GRESELI + director | `CLAUDE.md:44`; adaugat rand in tabelul „Loc unic”; un singur nume de campuri |
| Lista de platforme (TikTok+IG; fara Threads/Story) | bloc repetat in 5 prompturi + fise | `CLAUDE.md:17` (ca in tabel) |
| Produse reale doar EXPERIENTA/MIXT | verificare:99, identitate_vizuala:62, carousel:95, photo:79 | `reguli_imagini.md` |
| Hook-ul: „min. 5 variante, directorul alege” | tone_of_voice:77, CLAUDE:128, 2 prompturi | `tone_of_voice.md` |

## D. Invechit (verificat — OK sau marcat)
- Threads / Story / Canva / comentariu fixat / poza reala ca rezerva: toate marcate ISTORIC/INLOCUIT in `preferinte.md`, `unelte.md`, `verificare.md:122`; **ramas viu doar** `instagram_stories_prompt.md:75-78` (pct. 16) si `plan_continut.md:136,203` (marcat [ISTORIC], ok).
- Cifre „platite” (9,3% / „4-11x” / 907): marcate in `content_strategy.md:85,100,113,150`, `plan_continut.md:32,155,159,161,254`, `preferinte.md:44`. OK. (`content_strategy.md:106,112` raman in tabel cu nota de corectura imediat dupa — acceptabil.)
- Pauza calendarului: scoasa 06.10; fisele prompturilor pastreaza „daca planul e PE PAUZA” conditionat — acceptabil, dar `plan_continut.md:1` banner ok.

## E. Sursa si statut (pct. 7)
- Regulile din 13.10 (Pasul 0, produse reale doar EXPERIENTA/MIXT, curatenia) au sursa Andreea + data in `preferinte.md:273-281` ✓.
- Atentie: `preferinte.md:61` spune ca un „da” la o intrebare dubla nu e aprobare; `preferinte.md:275` noteaza „Da” la „produse reale doar EXPERIENTA/MIXT” — nu se vede daca intrebarea a fost simpla. Recomand ca orchestratorul sa confirme o data impreuna cu pct. 1.
- Clauza lipita „doar în limitele regulii «dezvolți, nu copiezi»” (13.10) apare in `preferinte.md:275` doar ca „«Puteți inventa» rămâne restrâns la EXPERIENȚĂ/MIXT”; textul exact lipit la 22 de locuri nu are o intrare proprie in jurnal → de notat la aplicarea pct. 1 si 4.

---

## Reguli verificate
- ✓ GRESELI 1-4, 7-10 (fara conflict nou; 7 vs `tone_of_voice.md:87` → pct. 19)
- ✗ GRESELI 5 (fara intrebari de fapt) — conflict cu pct. 2, 5, 6, 7
- ✗ GRESELI 6 (inventare restransa) — pct. 1, 4
- ✗ GRESELI 11 (flux) — pct. 17
- ✓ GRESELI 12 (paznic), 13-16 — fara conflict nou, cu observatia de la pct. 1
- ✗ GRESELI 17 (Pasul 0) — pct. 4, 11, 14
- ✓ Pasul 0 prezent in: CLAUDE.md, verificare §0, 5 prompturi, director, 14 fise (continut identic; vezi dubluri)
- ✗ „puteti inventa” restrans la EXPERIENTA/MIXT — clauza ambigua (pct. 4) si contradictii (pct. 1)
- ✓ produse reale doar EXPERIENTA/MIXT — consistent in verificare, identitate_vizuala, carousel, photo; lipsa in `reguli_imagini.md` (pct. 15)
- ✗ fara intrebari de fapt — vezi pct. 2, 5, 6, 7
- ✓ Prioritate: CLAUDE.md:53 vs :68 semnalat (pct. 3)
- nu se aplica: verificarea continutului din `outputs/` (interzisa de fisa mea)
