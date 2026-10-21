# Audit reguli pe LOT — 2026-10-21 (auditor-reguli)

**Verdict: CONFLICTE** (2 BLOCANTE, restul de aliniat). Nu am modificat nicio regula.

Lotul: (A) excepția nouă 21.10 (experiență/recenzie PROPUSĂ, `[DE APROBAT]`), (B) nerepetarea ideilor 20.10, (C) retușul primul 18.10, (D) punctul 4b limba_romana_beauty 17.10, (E) textele de pe imagini le scrie executantul 19.10, (F) decizia 20.10 „orchestratorul nu face ce fac agenții”.

## 0. Fișiere citite

**Integral (până la capăt):** `GRESELI-CARE-NU-SE-REPETA.md`; `content_agent/CLAUDE.md`; `verificare.md`; `context/preferinte.md` (488 rânduri, în 4 bucăți); `orchestrator.md`; `unelte.md`; `context/` : `tone_of_voice.md`, `limba_romana_beauty.md`, `instagram_brand_strategy_profile.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `content_strategy.md`, `brand.md`, `audience.md`, `plan_continut.md`, `hashtaguri.md`, `haine_folosite.md`; `prompts/`: carousel, post, photo, reels, stories, director_marketing, README; `.claude/agents/` toate 14: agent-carusel, agent-postare, agent-poza, agent-reels, agent-stories, director-marketing, verificator, verificator-fapte, verificator-imagini, corector-logica, evaluator-romana, paznic-reguli, research, auditor-reguli; `README.md`. `/CLAUDE.md` din rădăcină: citit doar din contextul sesiunii (nu ca fișier separat).
**Parțial (grep + secvențe țintite):** `knowledge/produse_incercate.md`, `profilul_meu.md`, `despre_mine.md`, `curs/*`, `examples/bad_posts.md` (doar ca să prind „nu inventa / [DE APROBAT]”); `outputs/log.md` (doar antetul, ca să văd formatul).
**Necitit:** `outputs/*` (regula auditorului: nu verific conținut; nu am verificat dacă postările deja scrise respectă regulile de aici); restul `knowledge/` (poze, analiza_ten, profil_frumusete, notițe curs) — nu sunt fișiere de reguli.
=> Pentru fișierele de reguli verificarea e completă; pentru `knowledge/` e **incompletă** (declarat).

---

## A. Excepția 21.10 — experiență/recenzie propusă, `[DE APROBAT]`, intră doar după aprobarea ei explicită, postare cu postare

Sursă și statut: ✓ Andreea 21.10 («da vreau așa»), notat în `preferinte.md:486-487`, aplicat în `CLAUDE.md:62` și `GRESELI:22`. Protocolul (pasul 3/9: audit pe lot) se face acum.

### A1. **BLOCANT — CONFLICT REGULI: profil §9 vs excepția 21.10**
- Profil, `instagram_brand_strategy_profile.md:60`: „experiențele noi pe care nu le-a spus nu intră niciodată, nici marcate”.
- `CLAUDE.md:62` + `GRESELI:22`: o experiență nespusă de ea poate fi propusă, marcată, și intră după aprobare.
- Cine câștigă: „Andreea acum” > profil (`CLAUDE.md:56`) -> excepția. DAR aceeași linie spune că o decizie din `preferinte.md` „NU bate profilul” (N8), iar cele 5 prompturi (`instagram_carousel_prompt.md:7`, `instagram_post_prompt.md:7`, `instagram_photo_prompt.md:7`, `instagram_reels_prompt.md:7`, `instagram_stories_prompt.md:7`) spun „la conflict câștigă profilul”. Agenții vor respinge propunerile. Ordinea nu rezolvă singură în siguranță.
- Notă: citatul „doar exemple reale, verificabile” din `preferinte.md:487` nu apare textual în profil (am căutat); conflictul real e propoziția din §9.
- Corectură: Andreea aprobă o aliniere scurtă a §9 (prin protocol), în `instagram_brand_strategy_profile.md:60`. Până atunci: fluxul cu propuneri `[DE APROBAT]` stă oprit.

### A2. CLAUDE.md se contrazice singur
- `CLAUDE.md:62`: excepția la început, apoi în același paragraf „o experienta noua pe care nu a spus-o nu intra NICIODATA, nici marcata” (fără „până la aprobare”).
- `CLAUDE.md:72` (definiția BLOCANT): „experientele noi neexprimate nu intra deloc, nici marcate”.
- Câștigă: excepția (mai nouă, Andreea). Corectură: rescris r.62 (ultima parte) și r.72 cu „fără aprobarea ei explicită”.

### A3. Locuri care încă spun „nu inventezi experiențe / fără marcaj / fără să o întrebi” fără excepție (de aliniat)
Rămân valabile pentru fapte/cifre/prețuri/medical; doar partea „experiență neexprimată” cere trimitere la excepție. Câștigă locul unic (`CLAUDE.md:112`), deci copiile sunt formal depășite, dar agenții citesc fișa lor.
- `CLAUDE.md`: r.47 (EXPERIENȚĂ „fără … experiențe neexprimate”), r.118 (tabelul „Loc unic”).
- `GRESELI`: r.12 (regula 6, „fără marcaj”).
- `verificare.md`: r.9, r.18, r.27 („fara marcaj [DE APROBAT] si fara sa fie intrebata”), r.51 (Valori: „fără experiențe noi neexprimate”), r.40-42 (hook cu „experiență/date inventate … fără fapt real”).
- `tone_of_voice.md`: r.25; hook-uri cu „doar … pe care le-a făcut ea / produse folosite de ea”: r.60, 62-64, 84.
- `limba_romana_beauty.md`: r.46 (limita 2), r.49.
- `brand.md`: r.29 (postări personale).
- `content_strategy.md`: r.12-14, 92 („agentul sare peste această categorie… nu inventeze o experiență”), 95, 153, 171.
- Prompturi: `instagram_post_prompt.md` r.48, 68-69, 71; `instagram_carousel_prompt.md` r.9, 107; `instagram_reels_prompt.md` r.12, 51; `instagram_photo_prompt.md` r.9; `instagram_stories_prompt.md` r.15 („nimic inventat rămâne mai presus de orice formulă”); `director_marketing.md` r.138.
- Fișe `.claude/agents/`: clauza „Dezvoltarea observatiilor” identică în agent-carusel:20, agent-postare:20 (+:22 personale), agent-poza:20, agent-reels:20, agent-stories:20, verificator:20, corector-logica:63, director-marketing:22; plus verificator-fapte:19, paznic-reguli:24, **evaluator-romana:23** (etapa 2, limita 2 „EXPERIENȚĂ ADĂUGATĂ” ar marca drept defect o propunere aprobată, fiindcă nu există notă).
- `orchestrator.md:18`; `knowledge/examples/bad_posts.md:19-22` (exemplul „experiență inventată” rămâne bun, dar ar trebui precizat „nemarcată/neaprobată”); `knowledge/profilul_meu.md:104` („tot ce nu vine de la mine e [DE APROBAT], și eu decid” — de fapt consonant cu excepția).
- Recomandare: un singur rând de trimitere („Excepție 21.10: vezi `CLAUDE.md`, «Dezvoltare, nu inventie»”) în `verificare.md` §0/§1, în clauza celor 8+3 fișe și în prompturi; nu repeta textul.

### A4. Goluri de proces create de excepție
1. **Cine o întreabă / când:** `GRESELI:11` (regula 5) și `orchestrator.md:9` au o listă închisă de întrebări permise („Niciodată întrebări de fapt”): aprobarea unei experiențe propuse nu e pe listă. Adăugat ca excepție (doar orchestratorul).
2. **Locul în flux:** nu scrie nicăieri că aprobarea vine ÎNAINTE de evaluator/corector/paznic și înainte ca ea să genereze imaginile (textul e pe imagini). Dacă vine după, se reia fluxul și se depășește limita A10 (`CLAUDE.md:141`).
3. **Unde se notează aprobarea:** `preferinte.md:215` spune că aprobarea „se notează în preferinte.md cu dată (verificare.md §1)”, dar `verificare.md` §1 nu mai conține asta (trimitere ruptă). Recomand: intrare datată în `preferinte.md` per postare + „SURSE FOLOSITE: experiență propusă, aprobată de Andreea, <data>” în Fișa de surse (`CLAUDE.md:46`).
4. **Verificatorii o vor da ca defect:** verificator-fapte (r.14, 19) caută sursa în `knowledge/`/`preferinte.md`; paznic-reguli r.24; evaluator etapa 2; `CLAUDE.md:72` („fapt lipsă fără sursă = BLOCANT”). Fără o regulă „aprobată = sursă valabilă pentru acea postare”, apare BLOCANT fals.
5. **Marcajul `[DE APROBAT]` e deja folosit cu alt înțeles:** melodia TikTok (`verificare.md:113`, cele 5 prompturi), formulări delegate (`preferinte.md:248`), note neconfirmate în `knowledge/` (`produse_incercate.md:211`, `profilul_meu.md:5,104,107`, `despre_mine.md` ~10 locuri), idei/plan (`plan_continut.md:9`). Un verificator care caută „niciun [DE APROBAT] rămas în text” va lovi melodia. Recomand marcaj distinct, ex. `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]`.
6. **Format de livrare:** `verificare.md:8` cere „lista frazelor la persoana I cu sursa” — nu are un tip de sursă pentru o experiență propusă.

### A5. Neclarități de domeniu — decide Andreea (nu le aleg eu)
- „Recenzie” vs regula Dovadă 30.09, confirmată de ea de două ori (`verificare.md:52`, `content_strategy.md:161`, `preferinte.md:141-142`: fără recenzii/testimoniale/rezultate inventate). Excepția trebuie limitată explicit la textul în vocea ei (propria experiență/recenzie), nu la testimoniale ale altora sau înainte/după.
- Excepția vs pilonul Dovadă / câmpul „Dovada de încredere” / „Încredere” (`verificare.md:44, 52`; `director_marketing.md:103`): „toate reale, din notele ei”. O experiență propusă și aprobată nu poate fi „dovadă”. Recomand: exclusă din Dovadă.
- „Aprobat” = „adevărat despre mine” sau „permis chiar dacă n-am trăit”? Se bate cu `brand.md:9-10` („Părerile sunt 100% ale mele”), `tone_of_voice.md:9-10` („experiență reală”), `knowledge/produse_incercate.md:178-180` („ce NU ai încercat”). Doar ea poate lămuri.
- O recenzie are verdict/notă: nota e cifră (rămâne neinventată). Fraza „fapte de produs, cifre, prețuri neinventate” trebuie citită ca: propunerea e calitativă, la persoana I, fără fapte de produs/note/prețuri/medical.
- Se aplică la EDUCAȚIONAL? (`CLAUDE.md:49`: experiența ei intră doar dacă o cere). La postările personale (`brand.md:29`: „nu inventează călătorii, momente”)? Termenul „experiență” = utilizare de produs sau și viață personală?

### A6. Dublură cu risc de divergență
Excepția e scrisă în `CLAUDE.md:62` (completă) și `GRESELI:22` (prescurtat: lipsește „nici cu aprobare” la fapte și „fără aprobare nu intră nici marcată”). `GRESELI:12` numește regula 16 „loc unic pentru limite”, `CLAUDE.md:62` „LOC UNIC pentru inventare”, tabelul `CLAUDE.md:118` îl împarte. Recomand: textul complet doar în `CLAUDE.md:62`; GRESELI 16 = trimitere.

---

## B. Regula nerepetării ideilor (`CLAUDE.md:68`, 20.10) — sursă ✓ (`preferinte.md:477-478`)

- **B1. Ferestre diferite.** `CLAUDE.md:68` („postare recentă”, fără fereastră, fără „unghi nou”) vs `CLAUDE.md:66` („categoria/unghiul folosit recent”), `content_strategy.md:176` („ultimele 2-3”), `instagram_carousel_prompt.md:21-22` și `instagram_post_prompt.md:26-27` („ultimele 2-3”), `verificare.md:38` („recentă”), `haine_folosite.md:38` („2 postări la rând și nu se reia fără unghi nou”), `content_strategy.md:121, 139-145` (reluarea materialului cu alt unghi). Câștigă `CLAUDE.md:68` (Andreea 20.10). Corectură: definește „recent” (ex. ultimele N postări / 14 zile) și dacă „unghi nou” permite reluarea; aliniază cele 4 fișiere.
- **B2. Parțial imposibil.** Regula cere comparația pe IDEI și SFATURI cu `outputs/log.md`, dar log-ul are doar coloana „Idee centrală” (`log.md:5`; prompturile: „ideea centrală + tipul de hook”), iar agenții nu văd postările (`preferinte.md:12`). Sfaturile din slide-uri („lasă produsele să se absoarbă”) nu sunt în log. Corectură: coloană „Sfaturi/idei în slide-uri” completată de orchestrator, sau permisiunea de a citi fișierele din `outputs/<tip>/`.
- **B3. Nimeni nu o verifică.** Nu apare în `GRESELI` (paznicul verifică GRESELI), nu în `director_marketing.md` (reguli ferme r.16-23, checklist r.129-140), nu în cele 5 prompturi, nu în tabelul „Loc unic”; `verificare.md:38` verifică doar „ideea principală … log”. Corectură: un punct în `verificare.md` §2 r.38 și în checklistul directorului.
- **B4. Risc de aplicare (neverificat, nu citesc `outputs/`).** Exemplul din regulă („ordinea straturilor”) coincide cu itemul Mi 21 „Ordinea produselor contează?” (`plan_continut.md:36, 60`, care își notează singur riscul față de Ma 20 slide 4). De decis de director/Andreea dacă Mi 21 a fost deja scris cu unghi diferit.

## C. Retușul se oferă primul (`reguli_imagini.md:36`, 18.10)

- **C1. Contradicție în aceeași secțiune §4.** `reguli_imagini.md:33` „Nu se editează imaginea” (+ `preferinte.md:11`, regula 7: „fără prompturi de corectură/editare”; `unelte.md:10`: doar „prompt COMPLET din nou”; `reguli_imagini.md:54`: „Canva nicăieri”) vs `:36` „litera se corectează direct în imagine”. Câștigă `:36` (Andreea 18.10, mai nouă, `reguli_imagini` ≥ CLAUDE.md), dar rămân goluri: nu se spune cine/cu ce retușează (echipa nu poate edita imagini, `unelte.md:23`); `unelte.md` nu are rând pentru retuș; „fără Canva” (29.09) trebuie confirmat că nu se aplică. Corectură: o propoziție în §4 („nu se editează = prin prompt de corectură; retușul manual de către Andreea e altceva”) + rând în `unelte.md`.
- **C2. Verdicte.** `verificator-imagini.md:25-27` cunoaște doar BUN / DE REFACUT / NEVERIFICAT; „text de slide greșit” = DE REFACUT, fără „RETUȘ POSIBIL”. `CLAUDE.md`, `GRESELI` 23 și `orchestrator.md` nu pomenesc retușul. Corectură: verdict/rând pentru greșeala de o literă.
- **C3. Sursă neclară.** `preferinte.md:460`: „La 4 da” trimite la o propunere numerotată nesalvată în repo; nu pot verifica ce a aprobat exact (statut: aprobat, conținut neverificabil).

## D. Punctul 4b (`limba_romana_beauty.md:14`, 17.10) — sursă ✓ (`preferinte.md:456`)

- **D1. Regulă imposibilă/circulară.** „Exemplu real de folosire în română” — `evaluator-romana.md` are tool-uri Read, Write, Glob, Grep (fără web) și lucrează „orb” (fără note/knowledge); exemplul poate veni doar din memoria modelului, adică din același punct orb care a ratat „l-am băgat în rutină”. `research` (cu WebSearch) nu e în flux. Corectură: exemplul trebuie să aibă sursă citabilă (de la `research`) sau implicit DUBIOASĂ.
- **D2. Verdict nedefinit.** `evaluator-romana.md:27` are „FLUENT / DE REPARAT”, descrierea (`:3`) folosește NATURALĂ/DUBIOASĂ/NENATURALĂ; 4b adaugă DUBIOASĂ ca rezultat, fără corespondență în verdict. Aliniază.
- **D3. Cuvântul ei bate regula.** `preferinte.md:484` („se blenduiește” rămâne, „excepție de la evaluator”) nu e în `limba_romana_beauty.md` (r.38-39 „Cuvinte ale Andreei”), nici în `evaluator-romana.md`, nici în `orchestrator.md:8` („o expresie păstrată ca «colocvială» fără exemplu real = trimite înapoi”). Fără propoziția „alegerea explicită a ei prevalează”, orchestratorul poate trimite iar înapoi un cuvânt aprobat de ea.
- **D4.** „Trimite înapoi” (`orchestrator.md:8`) trebuie să fie reverificarea unică din `CLAUDE.md:141` (A10), nu o rundă în plus.
- Notă: r.13 (4, „dacă e firească nu schimbi”) vs r.14 (4b): tensiune rezolvată prin exemplu, acceptabil dacă D1 e reparat.

## E. Textele de pe imagini le scrie executantul (19.10) — sursă ✓ (`preferinte.md:466`)

- **E1. Rămășiță.** `GRESELI:17` (regula 11): „scrii tu (min. 5 hook-uri) … citești tu … verifici imaginile” — scris din perspectiva orchestratorului (A9, 13.10). Contrazice `CLAUDE.md:141`, `orchestrator.md:7,21,33`. Câștigă 19.10 / `CLAUDE.md`. Corectură: `GRESELI:17` -> „executantul scrie… orchestratorul rulează verificator-imagini”.
- **E2. BLOCANT — CONFLICT REGULI (postări personale).** `brand.md:26`, `content_strategy.md:18`, `agent-postare.md:21` (K4, 13.10): „orchestratorul le scrie” vs 19.10 (nu scrie textele) și 20.10 (nu face ce fac agenții). `preferinte.md:466` a lăsat explicit „de clarificat”. Ambele sunt ale Andreei; 20.10 e mai nouă și mai largă, dar ea n-a spus că anulează K4. Afectează Du 25 (`plan_continut.md:91`). Decide Andreea: personalele le scrie `agent-postare` (propun) sau rămâne K4?
- **E3.** `orchestrator.md:23`: „orchestratorul îl parcurge punct cu punct [verificare.md]” = munca verificatorului; `verificare.md` §6:132 (citirea ca om nou, regula ei 30.09) e altceva. Precizează „citește critic, nu bifează verificare.md”.

## F. Decizia 20.10 — orchestratorul nu face ce fac agenții — sursă ✓ (`preferinte.md:475`), „de aplicat” încă deschis

- **F1. Neaplicată.** `orchestrator.md:16-18` („Ce nu face”) și `CLAUDE.md:144` nu o conțin; `preferinte.md:475` o numește „de aplicat/clarificat”.
- **F2. Contradicții cu textul vechi.** `GRESELI:15` (regula 9) și `CLAUDE.md:141`: „nu porni agenți pentru ce poți face singur” vs 20.10. Câștigă 20.10. Corectură: „…dar nu preiei rolul unui agent (scrierea textelor, verificarea imaginilor, verificarea faptelor)”.
- **F3. `reguli_imagini.md` §5 (r.41-45) e scris la persoana I a orchestratorului:** „Pun fiecare imagine lângă poza reală și compar produs cu produs” + „cheie dublă: orchestratorul confirmă independent”. Contrazice `CLAUDE.md:120, 144`, `verificator-imagini.md` și 20.10. Pentru imagini câștigă `reguli_imagini.md` ca ierarhie, dar 20.10 (Andreea acum) e peste. Corectură: orchestratorul face decupajele și rulează agentul; „cheia dublă” să fie definită ca verificare a agentului, nu a orchestratorului (sau să rămână explicit ca a doua cheie cerută de ea).
- **F4.** Oprirea verificării agentului din 20.10 («nu mai rula, e degeaba acum») e excepție de o zi, nu regulă; nu trebuie citită ca anulare a `orchestrator.md:24`.

---

## G. Alte constatări (în afara lotului, scurt)
- `plan_continut.md:1-7`: două antete contradictorii („APROBAT” și „DRAFT, neaprobat”), iar `:117` conține un BLOCANT rămas deschis („Urmărește-mă pentru partea 2” vs `tone_of_voice.md:39` / `verificare.md:43`).
- `knowledge/produse_incercate.md:176` „intreab-o daca e nevoie” și `outputs/log.md:3` „intreab-o” (status) contrazic GRESELI 5 și 20; `knowledge/profilul_meu.md:95-97` păstrează „80/20, 1 personală pe săptămână” (înlocuit 13.10).
- Cele 4 reguli din promptul „verificator” (21.10) NU sunt aprobate (`preferinte.md:487`); partea „afirmații medicale” e deja în `CLAUDE.md:62` și profil §9:63, restul nu apare în fișiere (nu am verificat exhaustiv).

## H. Ordinea de aplicare recomandată
1. Andreea decide: E2 (personale) și A1 (aliniere profil §9) + răspunsurile din A5. 2. Orchestratorul aplică A2, A3 (trimiteri), A4, E1, F1-F3, C1-C2, D1-D3, B1-B3. 3. Notă în `preferinte.md`. 4. Reaudit pe lot (`AAAA-LL-ZZ-audit-reguli-dupa-aplicare.md`).

## I. Reguli verificate
- Contradicții ✓ (A1, A2, B1, C1, D2, E1, E2, F2, F3) · Reguli învechite ✓ (E1, A3, G) · Ordinea de prioritate ✓ (menționată la fiecare) · Dubluri ✓ (A6) · Trimiteri rupte ✓ (A4.3: `preferinte.md:215` -> `verificare.md` §1) · Reguli imposibile ✓ (B2, C1, D1) · Sursă/statut ✓ (toate cele 6 schimbări au sursă+dată; C3 conținut neclar) · Modificare propusă: nu se aplică · Aceeași sarcină, instrucțiuni diferite ✓ (F3, E3, E2) · Conflict important ✓ (A1, E2 = BLOCANT).
- Verificare completă pentru fișierele de reguli; **incompletă** pentru `knowledge/` și `outputs/` (necitite, vezi §0).
