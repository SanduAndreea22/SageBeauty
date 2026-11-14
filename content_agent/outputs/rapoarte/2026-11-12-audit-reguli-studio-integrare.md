# Audit reguli, lot «integrare seria Studio» (12.11.2026), `auditor-reguli`, după aplicare (protocol, pasul 9)

**VERDICT: CONFLICTE (0 BLOCANT real; 4 probleme de aplicat înainte de prima campanie, 6 minore, 4 observații).**
**VERIFICARE INCOMPLETĂ.** Punctele (3) și (4) din cerere (`git diff`) sunt **NEVERIFICATE**: nu am avut unealta de rulat git (doar Read/Write/Glob/Grep). Nu dau CURAT.
Nu am modificat nicio regulă și n-am atins `outputs/` în afara acestui raport.
Raport anterior din aceeași zi: `2026-11-12-audit-reguli-studio.md` (nu a fost suprascris). Fiecare punct din el are statut în secțiunea E.

Notă importantă: în timpul auditului au apărut modificări (decizia Andreei despre marcarea AI, `preferinte.md` rd. 658; `studio_campanie.md` regula 6, `reguli_imagini.md` rd. 55, `visual-designer.md` regula 7, `REGULI-COMUNE.md` §6 rd. 36). Am recitit fișierele după ele; raportul reflectă starea de la sfârșit. Citare: `studio` = `content_agent/prompts/studio_campanie.md`; `RC` = `content_agent/REGULI-COMUNE.md`; `CLAUDE` = `content_agent/CLAUDE.md`.

---

## A. Cele 6 verificări cerute

### (1) Contradicții între RC §6, `studio`, `orchestrator.md` și fișele celor doi agenți
Concordanță bună pe: domeniul (doar TIP: STUDIO), rolurile (creative-director = concept + structură; agent-carusel = doar texte; visual-designer = art direction + prompturi; director = plan), 3–5 slide-uri, panoramă opțională, `verificator-imagini` pe slide + continuitate, fără mențiune AI (după 12.11), `agent-poza` nu se folosește. Contradicții și goluri găsite:

**1.1 Experiențe propuse: `CLAUDE` pct. 7 vs RC §6 / RC §1.**
- `CLAUDE.md` pct. 7: «nicio experiență nespusă de ea (doar propusă și aprobată, ca la regula 1)».
- RC §6 rd. 39: «fără experiențe nespuse de ea» (absolut); RC §1 rd. 7: excepția experiențelor propuse se aplică «la EXPERIENȚĂ, MIXT și postări personale» (Studio nu e inclus); `studio` regula 3: «Părerile ei NU intră … (ca la EDUCAȚIONAL)».
- Câștigă RC (loc unic, `CLAUDE` «Loc unic»: RC câștigă față de copii) + `studio`. Un agent care citește doar pct. 7 ar putea propune o «experiență» a ei la Studio, deși părerile ei sunt excluse.
- Corectură propusă, `CLAUDE.md` pct. 7: șters parantezul «(doar propusă și aprobată, ca la regula 1)» → «nicio experiență sau părere a ei care nu e cerută explicit; fără experiențe propuse». Opțional, RC §6: «fără «eu» (ca la EDUCAȚIONAL, `verificare.md` §0)»: nicăieri nu scrie dacă la Studio se folosește persoana I; `tone_of_voice.md` rd. 9 o permite doar la EXPERIENȚĂ/MIXT, iar `studio` regula 4 cere «prietenă care povestește». Fără o linie, `evaluator-romana`/`paznic-reguli` pot judeca diferit.

**1.2 Regulă nehotărâtă aplicată ca definitivă (wordmark/logo/slogan).**
- `studio` regula 5 are eticheta «[… decizie propusă de orchestrator, de confirmat]», iar RC §6 rd. 39 spune că punctele `[DE DECIS]` «nu se aplică până nu le aprobă».
- Dar `creative-director.md` regula 3 («Fără sloganuri, texte sau wordmark-uri ale brandurilor»), `visual-designer.md` regula 3 («fără sloganuri sau wordmark de brand adăugate») și validarea 6 («fără wordmark/sloganuri») o aplică fără nicio marcă de confirmat. În plus, regula 5 amestecă o parte deja decisă de ea («fără beneficii inventate») cu una nedecisă.
- Corectură propusă: (a) `studio` regula 5: separat ce e decis («fără beneficii inventate», text în română, lizibil) de ce e propus («fără wordmark/logo/slogan»), cu marcă doar pe a doua parte; (b) în fișele celor doi agenți, «(propus, de confirmat; până la «da» nu se tratează ca defect)». Sau, mai simplu, orchestratorul o întreabă pe Andreea acum (e o singură întrebare da/nu, înaintea primei campanii). Nu e BLOCANT: nu se contrazice cu altă regulă, doar statut neclar.

**1.3 Ritm «1/săptămână» în `CLAUDE.md` fără marca «de confirmat».**
- `studio` regula 8 și `director_marketing.md` rd. 77: «propus … de confirmat». `CLAUDE.md` rd. 137 (tabelul «Loc unic»): «1/saptamana in proba», fără marcă.
- Câștigă `studio` (loc unic). Corectură: `CLAUDE.md` rd. 137, «1/saptamana in proba» scos (se repetă o regulă care are loc unic și care nu e încă confirmată).

**1.4 Verificările rulează după prompturi, dar nimeni nu are voie să resincronizeze textul.**
- `studio` fluxul pasul 4 (visual-designer primește textele, deci le pune în prompturi) vine înaintea pasului 5 (evaluator → corector → fapte → paznic → auditor). `orchestrator.md` «Seria Studio»: la fel. Dacă un verificator schimbă o frază, textul din prompturile deja scrise (și de pe imagine) nu mai coincide cu textul final; `visual-designer.md` rd. 25/43 cere text IDENTIC cu cel primit.
- Nici `studio`, nici `orchestrator.md` nu spun cine reface promptul. Bucla de reparație obișnuită (`CLAUDE.md`: executantul repară, verificatorul reverifică) nu acoperă o a treia parte.
- Corectură propusă, `studio` (după pasul 5): «dacă o verificare schimbă un text, orchestratorul îl trimite lui `visual-designer` doar pentru a actualiza textul exact în prompturile afectate; nu se rescrie art direction-ul; reverifică `paznic-reguli` o dată». Alternativă mai curată: verificările de text (evaluator, corector, fapte) rulează pe textele de la agent-carusel ÎNAINTE de visual-designer, iar paznicul + auditorul (ultimul, GRESELI 11/orchestrator 3c) pe pachetul complet.

**1.5 `studio` regula 11/41 și `orchestrator.md`: cererea unei poze către Andreea vs GRESELI 5 și 18 (nerezolvat).**
- `studio` rd. 11 și 41: «se cere poza de la Andreea (orchestratorul o întreabă)»; `orchestrator.md` «Seria Studio»: «o întrebi pe Andreea … și, dacă lipsește poza reală, poza».
- GRESELI 5 (rd. 11): nu-i pui întrebări de fapt (lista de excepții nu are «poză lipsă»); GRESELI 18 (rd. 24): înainte de orice cerere cauți în `log.md`, `outputs/rapoarte/`, capturile salvate. `reguli_imagini.md` rd. 11: «Andreea nu face poze noi».
- Prioritate: decizia ei din 12.11 (`preferinte.md` rd. 646: pozele/capturile paginii «le trimite ea sau le propune echipa și ea confirmă») susține cererea, dar nu e scrisă ca excepție de la GRESELI 5.
- Corectură: `studio` rd. 11/41 și `orchestrator.md`: «după căutarea din GRESELI 18 (`knowledge/poze/`, `log.md`, capturi), o captură a paginii de produs sau o poză deja făcută, nu o fotografie nouă». Excepția la GRESELI 5 o scrie Andreea odată cu această aprobare (nu o fac eu).

**1.6 Circularitate la alegerea produselor: `research` ↔ `creative-director`.**
- `studio` pasul 1: `research` aduce fapte «despre produsele alese». Pasul 2: `creative-director` livrează concepte. Dar fișa lui, rd. 15 (responsabilitatea 2): «Alegi produse reale din `knowledge/` pentru care există poză», iar la «Primești»: «produsele vizate (dacă sunt) și faptele verificate de `research`».
- Dacă nu sunt produse «vizate», `research` a rulat deja pe nimic, iar `creative-director` alege după. Predarea research → creative-director (tabelul din `studio`) presupune că produsele sunt deja alese și nu spune de cine.
- Corectură: `studio`, pasul 0 sau 1: «produsele campaniei sunt numite în itemul din plan/brief al directorului (cum cere `preferinte.md` rd. 646, pct. 4); dacă nu, `creative-director` propune mai întâi o listă scurtă de 3–5 produse din `knowledge/poze/` (fără concepte), apoi `research` verifică, apoi conceptele». Fișa lui `creative-director` rd. 15: «produse numite în item sau alese de el dintr-o listă, înainte de research».

### (2) Predările dintre agenți
Lanț declarat (`studio` «Predări» + `orchestrator.md`): research → creative-director → Andreea → (`ALES: concept N`) → agent-carusel → director (hook + aviz) → citirea orchestratorului → visual-designer → verificări → PENTRU-ANDREEA → Andreea generează → verificator-imagini. Verificat pe pași:

| Predare | Intrare | Ieșire | Verdict |
|---|---|---|---|
| research → CD | fapte + URL/NEVERIFICAT | concepte (≥1 neașteptat) cu structură pe slide-uri | ✗ circularitate de produse, vezi 1.6 |
| CD → Andreea (prin orchestrator) | fișierul de concepte | alegerea, `ALES: concept N` | ✓ (alegerea ideii e întrebare permisă, GRESELI 5) |
| orchestrator → agent-carusel | concept ales + structură + «TIP: STUDIO» + «fără prompturi» (`orchestrator.md`) | texte + caption + TikTok + alt text + 5 hook-uri | ✓ cu observația 2.1 |
| agent-carusel → director | 5 hook-uri | hook ales + aviz | ✓ (fluxul normal al directorului; fișa lui nemodificată) |
| director → orchestrator → VD | texte finale, concept, structură, poza | art direction + prompturi | ✓; ✗ resync, vezi 1.4 |
| VD → orchestrator | fișier art direction | PENTRU-ANDREEA + verificări | ✓ |
| verificări | ca la carusel | verdicte | ✓ (fără ieșire nouă) |
| Andreea → verificator-imagini | imagini + decupaje + poza de referință | per slide + continuitate | ✓ prin RC §6 (fișa lui nemodificată; RC e citit de toți) |

- Nu am găsit alte circularități. Nu am găsit sarcini atribuite unui agent care nu le are în fișă, cu excepția celor din 2.1.
- **Nume de fișiere neasignate** (minor): `studio` rd. 41 pune `outputs/studio/AAAA-LL-ZZ-nume-campanie.md`, `creative-director.md` rd. 34 scrie `…-concepte.md`, `visual-designer.md` rd. 34 scrie `…-nume-art-direction.md`, iar `agent-carusel.md` rd. 96 scrie în `outputs/carusele/`. Nimeni nu e desemnat să scrie `…-nume-campanie.md` (textele?). Verificatorii și paznicul («un singur fișier de conținut actual») nu știu care e fișierul de verificat. Corectură, `studio` rd. 41: «concepte.md (creative-director); nume-campanie.md = textele finale + Fișa de surse (agent-carusel); nume-art-direction.md (visual-designer); PENTRU-ANDREEA.md (orchestratorul)». Rd. 41 deja câștigă față de `agent-carusel.md` rd. 96 (RC §6, «fișierele stau în `outputs/studio/`»).

**2.1 `agent-carusel`: se rezolvă suficient prin RC §6, fără a modifica fișa lui?**
Răspuns: **da, în principiu, cu 3 condiții practice**, nu BLOCANT.
- Baza: RC rd. 3: «la orice diferență câștigă acest fișier» (față de fișe și prompturi); RC §6 rd. 36–37 spune explicit «3–5 slide-uri», «agent-carusel = DOAR textele, fără prompturi de imagine», «fișierele stau în `outputs/studio/`»; RC §6 rd. 36 «nu le tratezi ca defecte la Studio» (lumină naturală, produse reale la orice temă, 3–5 slide-uri). `agent-carusel.md` citește RC integral (rd. 7, 79) și `CLAUDE.md` «Reguli de conținut» (conține pct. 7). Conflictele din fișa lui sunt astfel acoperite: rd. 20/resp. 5 (prompturi per slide), rd. 50/regula 18 (4–8 slide-uri), rd. 56–63 (prompturi 4:5, o singură imagine, lumină naturală), rd. 60/regula 26 (produse reale doar la EXPERIENȚĂ/MIXT), rd. 16/resp. 1 (tip dintre trei), rd. 96 (`outputs/carusele/`), rd. 97 (format livrare cu «imagine» per slide), rd. 110 (validare pe §4 imagini).
- Risc: fișa lui spune în capul ei «La diferență câștigă fișierul-sursă» (rd. 7), iar fișierul-sursă al lui e `instagram_carousel_prompt.md` (4–8 slide-uri, prompturi); iar RC §6 spune «la diferență câștigă `studio`». Ordinea e deci: RC (loc unic) › fișă/prompt; e scrisă în RC rd. 3 și în `CLAUDE.md` «Loc unic», dar un agent poate citi capul fișei lui ca ultimul cuvânt.
- Condiții (făcute prin cererea orchestratorului, fără a atinge fișa): (a) cererea către `agent-carusel` trebuie să spună: «TIP: STUDIO; citește `studio_campanie.md` integral și RC §6; 3–5 slide-uri; DOAR texte; fără prompturi de imagine; scrie în `outputs/studio/<fișier>`; fără persoana I» (`orchestrator.md` «Seria Studio» spune doar «TIP: STUDIO și că nu scrie prompturi»: de completat); (b) `studio_campanie.md` nu e pe lista lui de citit, deci îl citește doar dacă cererea o cere (RC §4: «dacă dai peste o regulă într-un document necitit, o citești» nu se declanșează dacă nu știe că există); (c) la întoarcerea raportului lui, `paznic-reguli` trebuie să nu marcheze ✗ pentru «lipsă prompturi de imagine» (paznicul e el însuși nemodificat; RC §6 se aplică).
- Dacă Andreea vrea siguranță fără cerere detaliată: o singură linie în fișa lui («La TIP: STUDIO vezi RC §6») ar elimina riscul, dar aceasta ar contrazice decizia ei din 12.11 («fișele celorlalți 15 agenți NU se modifică»); de aceea nu o propun.

### (3) Fluxul obișnuit rămas neschimbat — `git diff`
**NEVERIFICAT.** Nu am unealta git în acest mediu; nu pot citi obiectele git (pack comprimat; repo shallow, `.git/shallow`). Ce am putut face în loc:
- Grep după «Studio/STUDIO» în fișierele existente (în afara celor 3 noi). Toate aparițiile sunt adăugiri legate de Studio, nu rescrieri: `CLAUDE.md` rd. 26, 38, 53 (pct. 7), 137, 144, 192, 201; `REGULI-COMUNE.md` §6; `orchestrator.md` rd. 33–38; `unelte.md` rd. 13; `prompts/director_marketing.md` rd. 77; `prompts/README.md` rd. 39; `verificare.md` rd. 15; `context/instagram_brand_strategy_profile.md` rd. 44, 59; `context/identitate_vizuala.md` rd. 27; `context/reguli_imagini.md` rd. 52, 55.
- Ce nu pot confirma prin Grep: lipsa ștergerilor sau rescrierilor în jurul acestor adăugiri (de ex. dacă la `identitate_vizuala.md` rd. 27 s-a șters ceva din pct. 5; textul actual pare întreg). Singurul loc suspect la citire: `reguli_imagini.md` rd. 52 (§5b «La EDUCAȚIONAL»): excepția Studio e inserată între excepția «X vs Y» și «Imaginile cu produse/obiecte sunt generice» și «cu excepția de mai jos («X vs Y»)» arată spre un text aflat deasupra, nu dedesubt. Posibil rămășiță de editare (sau vechi); de verificat în diff.
- Comenzi pentru orchestrator (nu le-am rulat): `git diff <commit «Salvat brief Beauty Creative Studio (12.11)»> HEAD --stat -- . ':!content_agent/prompts/studio_campanie.md' ':!.claude/agents/creative-director.md' ':!.claude/agents/visual-designer.md'`, apoi `git diff … | grep '^-[^-]'` (orice linie cu `-` în fișierele de reguli = ștergere de verificat, în afara liniilor înlocuite pentru decizia AI din 12.11).

### (4) Fișele celorlalți 15 agenți din `.claude/agents/` nemodificate
**NEVERIFICAT prin git** (aceeași limitare). Dovadă indirectă, nu probă: Grep «Studio» în `.claude/agents/` (în afara celor două fișe noi) = 0 rezultate; același Grep în `prompts/instagram_*.md` = 0. Dacă fișele n-au fost atinse, e consistent cu decizia (`preferinte.md` rd. 656, pct. 5); dacă au fost atinse fără mențiune Studio, Grep nu le prinde. Comanda: `git diff <commit> HEAD --stat -- .claude/agents/` (trebuie să listeze doar `creative-director.md` și `visual-designer.md`).
- Observație care arată cât de mult se sprijină totul pe RC §6: 6 fișe cer încă «EXPERIENȚĂ / EDUCAȚIONAL / MIXT» la Pasul 0 (`agent-stories.md` rd. 18, `agent-poza.md` rd. 16, `agent-carusel.md` rd. 16, `agent-reels.md` rd. 19, `director-marketing.md` rd. 29, `agent-postare.md` rd. 16) și `verificare.md` §0 rd. 19 («Tipul e corect (EXPERIENȚĂ / EDUCAȚIONAL / MIXT)»). La Studio acoperit prin `CLAUDE.md` pct. 7 + RC §6; nu e conflict de scris, e un pointer lipsă acceptat prin decizie.

### (5) Cele 3 puncte `[DE DECIS]`
- **Linia de marcare AI vs limita de propoziții: REZOLVAT de Andreea după trimiterea cererii** (`preferinte.md` rd. 658): fără mențiune AI în caption/texte, doar eticheta nativă a platformei; `studio` regula 6, RC §6 rd. 36, `visual-designer.md` regula 7 și `reguli_imagini.md` rd. 55 sunt aliniate; `tone_of_voice.md` rămâne neschimbat, deci nu mai e conflict cu 1 frază/1–2 propoziții. Nu mai e `[DE DECIS]`, nici aplicat greșit. ✓ Reziduu: textul «imagini AI marcate» rămâne în `studio` regula 9, profil rd. 44, `CLAUDE.md` rd. 137 («marcare AI»); un agent poate înțelege «marcate în conținut». Propun «etichetate prin funcția nativă a platformei» (3 locuri). NEVERIFICAT: că eticheta nativă există pe ambele platforme (`preferinte.md` rd. 658 spune același lucru).
- **Fără wordmark/logo/slogan: marcat în `studio` (regula 5) ca neaprobat, dar APLICAT în fișele CD/VD fără marcă** → ✗, vezi 1.2.
- **Ritm 1/săptămână: marcat neaprobat în `studio` regula 8 și în `director_marketing.md` rd. 77 ✓; neaprobat dar scris definitiv în `CLAUDE.md` rd. 137** → ✗ minor, vezi 1.3.
- `studio` rd. 35 (pasul 0) leagă Studio de limita 1–2 experimente («probă = intră în limita de 1–2 experimente»). Nu e marcat `[DE DECIS]`; dacă a fost în cele 6 categorii aprobate nu pot confirma (raportul de integrare din conversație nu mi-a fost dat): NEVERIFICAT statutul.

### (6) Panorama aprobată vs «4:5 / o singură imagine / fără colaj / fără Canva»
**Rezolvat pentru TIP: STUDIO; nu mai e conflict real.** Motive:
- Decizia e a Andreei (`preferinte.md` rd. 656, pct. 3), deci are prioritate maximă în lanț. Scrisă în `studio` («Panorama»), RC §6 rd. 36 («panoramă împărțită în slide-uri … fluxul obișnuit rămâne 4:5»), `unelte.md` rd. 13 (PIL taie, orchestratorul; «nu e Canva și nu e colaj»).
- Compatibilitate de fond: 12:5 împărțit în 3 = 4:5 exact (2,4 / 3 = 0,8); slide-urile postate sunt 4:5; imaginea generată e O SINGURĂ imagine (un prompt = o cerere = o imagine, `unelte.md` rd. 9); Canva nu e folosit (`reguli_imagini.md` §6 rd. 55); tăierea cu PIL nu e «editare» (`unelte.md` rd. 11 și 13).
- Texte rămase literal în conflict, fără excepție Studio (acoperite prin RC §6 «nu le tratezi ca defecte»): `verificare.md` rd. 79–80 («Fiecare prompt de imagine: o singura imagine, nu colaj, 4:5»; promptul panoramei e 12:5 cu 3 panouri) și rd. 167 («4:5 pentru feed»), `agent-carusel.md` rd. 58 (nu se aplică, el nu scrie prompturi), `reguli_imagini.md` §2B («un slide = o conversație nouă = o imagine»; panorama = 3 slide-uri dintr-o imagine) și §4 («nu se editează»; acoperit de `unelte.md` rd. 13). `reguli_imagini.md` nu are nicio mențiune despre panoramă, deși pe imagini câștigă față de `CLAUDE.md`; `visual-designer.md` îl citește integral.
- Risc de fond, nu de reguli: ChatGPT poate genera «3 casete» (colaj real) în loc de o singură imagine continuă; `unelte.md` rd. 9 spune că «mai multe deodată dau colaj». Nu e regulă contradictorie; de urmărit la prima panoramă (verificatorul de imagini verifică continuitatea).
- Propunere minimă (după aprobare, 1 linie în fiecare): `reguli_imagini.md` §5b/6 «(Studio: panoramă 12:5 tăiată în 3 × 4:5, `studio`; nu e colaj)»; `verificare.md` rd. 79–80 și 167 «(Studio: panoramă, RC §6)». Nu e necesară pentru a evita BLOCANT.

---

## B. Probleme noi sau rămase, numerotate (pentru aplicat)

1. **(1.1)** `CLAUDE.md` pct. 7: «(doar propusă și aprobată, ca la regula 1)» contrazice RC §6 rd. 39 și RC §1. Câștigă RC. Șterge parantezul; adaugă (RC §6) «fără «eu»/persoana I».
2. **(1.6)** Circularitate research ↔ creative-director la alegerea produselor. Corectură în `studio` pasul 0/1 și `creative-director.md` resp. 2.
3. **(1.4)** Resincronizarea textului după verificări, între pasul 4 și pasul 5, nedefinită. Corectură în `studio` pasul 5.
4. **(N3) Listele de citit ale celor doi agenți nu conțin `prompts/studio_campanie.md`**, deși RC §6 îl numește sursă de adevăr și fișele spun «La diferență câștigă fișierul-sursă»: `creative-director.md` rd. 32 și `visual-designer.md` rd. 32 («Citești:»); nici `CLAUDE.md` «Reguli de conținut»/«Echipa ca agenți separați» nu apare (RC §4: «documentele … din lista din fișa ta»; lipsesc deci pct. 7 și Fișa de surse la `creative-director`). Corectură: adaugă în ambele fișe «`content_agent/prompts/studio_campanie.md` (integral)», iar în `creative-director.md` și `CLAUDE.md`, secțiunea «Reguli de continut» (pct. 7). Nu e BLOCANT: fișele sunt noi, deci pot fi modificate.
5. **(1.2)** Wordmark/logo/slogan aplicat definitiv în fișele CD/VD, nehotărât în `studio` (regula 5). Marcare sau întrebare către Andreea.
6. **(1.5)** Cererea unei poze către Andreea vs GRESELI 5 și 18; corectură în `studio` rd. 11/41 + `orchestrator.md` «Seria Studio».
7. **(1.3)** `CLAUDE.md` rd. 137: scoate «1/saptamana in proba» (duplicat nehotărât).
8. **(N5)** Nume de fișiere neasignate: `-nume-campanie.md` (cine?), trei Fișe de surse pe trei fișiere. Corectură în `studio` rd. 41.
9. **(A1c, nerezolvat)** `studio` rd. 10/13 cer denumirea exactă, dar nu spun dacă numele produsului apare în caption; `preferinte.md` rd. 646 (12.11): «numele produselor doar pe ambalaj, nu în textul postării» pentru planul următor. Decide Andreea; până atunci agent-carusel poate scrie, `paznic-reguli`/`verificator-fapte` pot judeca diferit.
10. **(A12, nerezolvat)** Controlul de calitate `studio` rd. 44: «Imaginea AI nu e prezentată ca reproducere oficială sau fidelă a ambalajului?», în timp ce regula 2 cere formă/etichetă neschimbate; formularea pare inversată față de brief (`knowledge/examples/2026-11-12-brief-beauty-creative-studio.md`; nu l-am recitit acum: NEVERIFICAT, bazat pe raportul anterior). Propunere: «ambalajul e reprodus fidel față de poza de referință (nume mari exacte; scrisul mic listat separat, `reguli_imagini.md` §3) și nu e prezentat ca fotografie oficială a brandului?».

**Minore / de știut (fără acțiune imediată):**
- M1. `studio` rd. 7 citează `reguli_imagini.md` ca loc al regulii «să nu arate ca reclamă», dar acolo cuvântul «reclamă» nu apare. Scoate-l din listă sau pune trimiterea reală (la `reguli_imagini.md` rd. 52, excepția Studio există).
- M2. `identitate_vizuala.md` pct. 5: ambiguu dacă excepția Studio acoperă și «Fără produse plutind în aer» (estetici tip Cinematic Product Photography). O frază în RC §6 ar lămuri.
- M3. `orchestrator.md` rd. 50 («Fără note meta») vs `studio` rd. 41 («singura notă permisă acolo: reminder-ul»): `studio` câștigă la Studio (RC §6), dar `orchestrator.md` nu spune nimic. Observație.
- M4. Limita «~9 apeluri de agent pe postare» (`CLAUDE.md`, «Echipa ca agenți separați») e depășită structural la Studio (research, CD, agent-carusel, director, VD, evaluator ×2 etape, corector, fapte, paznic, auditor, verificator-imagini ≈ 12–13). Nu e conflict de text; propun «Studio: limita nu se aplică pașilor 1–4, care nu sunt verificări».
- M5. `creative-director.md` și `visual-designer.md` nu spun «Nu faci git. Nu publici.» (fișele altora o repetă). Ambele au doar Read/Write/Edit/Glob/Grep (fără Bash), deci practic imposibil; observație.
- M6. Profilul §8 (tipuri de conținut) nu listează Studio (are excepția doar în §7/§9; `CLAUDE.md` pct. 7 îl definește). Prin protocol, cu «da» de la ea.

**Observații.**
- O1. Rutarea pe «seria Studio»/«campanie creativă»/«concept creativ» (nu «TikTok Studio») e în `CLAUDE.md` rd. 38, `orchestrator.md` rd. 34 și `prompts/README.md` rd. 39: ✓ coerente. Rămâne neprecizat ce se întâmplă la «carusel campanie Dior»: cererea numește explicit «carusel» și «campanie»; regula obișnuită («ambiguă → întreabă») o acoperă.
- O2. §6 rd. 36 spune «produse reale pe imagini … la orice temă», iar `preferinte.md` rd. 646 (12.11) schimbă regula produselor reale pentru TOATE tipurile, «de la planul următor». Aplicarea la regulile obișnuite e încă în așteptare (protocolul + aprobare); nu e conflict cu Studio, dar rămâne o dublă cale pentru produse reale (Studio acum, restul de la plan nou).
- O3. Mici nepotriviri de ton nu sunt în sarcina mea.
- O4. Faptul că pozele produselor pentru Studio există efectiv în `knowledge/poze/`: nu am verificat.

---

## C. Fișiere citite integral
`GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md` (citit de două ori, a doua după modificarea de la mijlocul rulării); `CLAUDE.md` (integral, primit în context); `prompts/studio_campanie.md` (de două ori); `.claude/agents/creative-director.md`; `.claude/agents/visual-designer.md`; `.claude/agents/agent-carusel.md`; `.claude/agents/verificator-imagini.md`; `orchestrator.md`; `unelte.md`; `verificare.md`; `context/reguli_imagini.md`; `context/identitate_vizuala.md`; `prompts/README.md`; raportul anterior `outputs/rapoarte/2026-11-12-audit-reguli-studio.md`; `context/preferinte.md` rd. 640–659.
Citite parțial: `prompts/director_marketing.md` (rd. 60–89); `/home/user/SageBeauty/CLAUDE.md` (primit în context).
Doar Grep (nu citite): `context/tone_of_voice.md` (rd. 9, 33–49, 79–100), `context/instagram_brand_strategy_profile.md` (doar rd. 44, 46, 59–60), restul `.claude/agents/` (Grep după «Studio» și după tip), `prompts/instagram_*.md` (Grep «Studio»).

## D. Ce NU am citit și de ce (de aceea: VERIFICARE INCOMPLETĂ)
- **Git:** nu am avut unealta (doar Read/Write/Glob/Grep); `git diff` între commit-ul «Salvat brief …» și HEAD și pe `.claude/agents/`: **NEVERIFICAT** (punctele (3) și (4)).
- Fișele celorlalți agenți din `.claude/agents/`, în afara celor patru citite: `director-marketing`, `agent-postare`, `agent-poza`, `agent-stories`, `agent-reels`, `verificator`, `corector-logica`, `verificator-fapte`, `evaluator-romana`, `auditor-copywriting`, `paznic-reguli`, `research`, `auditor-reguli` (doar Grep). Contradicții între RC §6 și ele pot exista și nu sunt raportate.
- `prompts/`: `instagram_carousel_prompt.md`, `instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`; `director_marketing.md` în afara rd. 60–89.
- `context/`: profilul strategic integral, `tone_of_voice.md` integral, `limba_romana_beauty.md`, `content_strategy.md`, `brand.md`, `audience.md`, `plan_continut.md`, `preferinte.md` în afara rd. 640–659.
- `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md` și exemplul panoramic Dior (punctul A12 se sprijină pe raportul anterior).
- Existența etichetei AI native în Instagram/TikTok și a pozelor produselor în `knowledge/poze/`.

## E. Statutul punctelor din raportul anterior (`2026-11-12-audit-reguli-studio.md`)
| Punct | Statut | Nota |
|---|---|---|
| Pct. 1 BLOCANT (linia AI vs propoziții) | **REZOLVAT** | decizia Andreei `preferinte.md` rd. 658; reziduu de formulare «marcate» (secțiunea A(5)) |
| Pct. 2 BLOCANT (panoramă) | **REZOLVAT** (pentru TIP: STUDIO) | decizia ei rd. 656 + `unelte.md` rd. 13 + `studio` «Panorama»; copii vechi acoperite prin RC §6 (A(6)) |
| Pct. 3 (mențiune AI vs 30.09) | **REZOLVAT** | noua decizie (fără mențiune AI) e în acord cu «fără ilustrație AI» (`verificare.md` rd. 57, `content_strategy.md` rd. 162, `preferinte.md` rd. 139) |
| Pct. 4 (tip STUDIO în Pasul 0) | **REZOLVAT** (cu reziduuri) | `CLAUDE.md` pct. 7 + RC §6; rămân: `verificare.md` §0 rd. 19 și 6 fișe cu lista de trei tipuri (acoperit prin RC §6, decizie 12.11), «fără eu» nescris, contradicție pct. 1.1 nouă |
| Pct. 5 (3–5 vs 4–8 slide-uri) | **PARȚIAL** | RC §6 rd. 36 și `studio` pasul 3; `CLAUDE.md` rd. 33 (tabel) și `agent-carusel.md` regula 18 neschimbate, acoperite prin RC rd. 3 |
| Pct. 6 (doi executanți pe prompturi; ordine circulară pe text; loc de fișier) | **PARȚIAL** | doi executanți: REZOLVAT (roluri împărțite, fișe aliniate). Ordine text → prompturi: REZOLVAT. Rămân: resincronizare (B2), nume fișiere (B7), circularitate de produse (B1) |
| Pct. 7 (fișele noi vs ordinea unică) | **PARȚIAL** | formatul standard, profilul, secțiunile 4 și 6 există acum; lipsește `studio_campanie.md` și secțiunile `CLAUDE.md` din liste (B3) |
| Pct. 8 («produse reale» vs «ale Andreei») | **REZOLVAT** | `creative-director.md` rd. 26 («de preferință ale Andreei; alt produs … doar dacă poate da poza»), `studio` regula 2 |
| Pct. 9 (sursă și statut) | **PARȚIAL** | `studio` marchează [de confirmat] la reguli 5 și 8; nu și la formula AI (acum decisă); aplicat definitiv în CD/VD și `CLAUDE.md` rd. 137 (B4, B6) |
| Pct. 10 (dubluri) | **PARȚIAL** | `CLAUDE.md` tabel și profil trimit la `studio`; dublura «1/saptamana» rămâne (B6) |
| Pct. 11 (ritm/experiment) | **REZOLVAT** | `studio` pasul 0 + `director_marketing.md` rd. 77; statutul aprobării NEVERIFICAT |
| Pct. 12 (formulare inversată în controlul de calitate) | **NEREZOLVAT** | `studio` rd. 44 (B9) |
| Pct. 13 (reminder în PENTRU-ANDREEA vs «fără note meta») | **PARȚIAL** | `studio` o declară excepție explicită; `orchestrator.md` rd. 50 neschimbat (M3) |
| Pct. 14 (părerile ei / sursele pagini oficiale) | **REZOLVAT** | `CLAUDE.md` pct. 7 |
| A(1a) trimitere inexactă la `reguli_imagini.md`; produse plutind | **NEREZOLVAT** | M1, M2 |
| A(1b) copii fără excepția Studio (`CLAUDE.md` tabel, `identitate_vizuala.md` rd. 62, `verificare.md` rd. 176, `agent-carusel.md` rd. 60, `verificator-imagini.md` rd. 29) | **PARȚIAL** | neschimbate în text, acoperite prin RC §6 (decizia de a nu modifica fișele); `reguli_imagini.md` rd. 52 are excepția, dar paragraful se citește încă încâlcit |
| A(1c) numele produselor în caption | **NEREZOLVAT** | B8 |
| A(1d) poza lipsă → «se cere poza» | **PARȚIAL** | `studio` marchează excepția de la `identitate_vizuala.md`/`verificare.md`; GRESELI 5/18 neactualizate (B5) |
| A(3) rutare «studio», lista agenților, arbore, README | **REZOLVAT** | `CLAUDE.md` rd. 38, 144, 192, 201; `prompts/README.md` rd. 39 |
| A(3) limita ~9 apeluri | **NEREZOLVAT** | M4 |
| O1–O4 | O2 REZOLVAT (arbore: `outputs/studio/`), O3 NEREZOLVAT (M6), O1/O4 fără acțiune |

## F. Reguli verificate
- ✓ Studio nu schimbă fluxul obișnuit: RC §6 rd. 35 («nimic din această secțiune nu se aplică» la celelalte tipuri); `orchestrator.md` rd. 34. Verificare în git: NEVERIFICAT.
- ✗ RC §6 / `studio` / `orchestrator.md` / fișe fără contradicții: pct. 1.1, 1.2, 1.3 (+ 1.4, 1.5, 1.6 goluri).
- ✗ Predări cu intrări și ieșiri clare, fără circularități: 1.6 (produse), 1.4 (text).
- ✓ Sarcini atribuite doar agenților care le au în fișă: da, cu rezerva 2.1 (agent-carusel acoperit prin RC §6).
- ✓ `agent-carusel` cu RC §6, fără a modifica fișa: suficient cu cererea detaliată a orchestratorului (2.1).
- NEVERIFICAT: `git diff` fluxul obișnuit; `git diff` pe `.claude/agents/`.
- ✓ Marcarea AI: aliniată după 12.11; ✗ cele 2 puncte nehotărâte rămase: wordmark (aplicat), ritm (duplicat în `CLAUDE.md`).
- ✓ Panoramă: rezolvată prin decizia ei + RC §6 + `unelte.md`; ✗ copii neactualizate, acoperite de RC §6 (propunere minimă).
- ✓ Prioritate la conflict aplicată (Andreea › profil › `reguli_imagini.md` › CLAUDE › preferinte).
- ✓ Trimiteri rupte: `studio` către brief, exemplu, `2026-11-12-retentie-si-follow.md`: nu am reverificat existența în acest lot (nu se aplică la acest lot; confirmate în raportul anterior).
- ✓ Fără Threads/Story/Canva/comentariu fixat în fișierele noi.
- ✓ Nu am modificat nicio regulă; n-am atins `outputs/` în afara `outputs/rapoarte/`. Nu am făcut git și n-am publicat.
- Nu se aplică: «Dezvoltarea observațiilor» (RC §1, regula 9 din fișa mea).
