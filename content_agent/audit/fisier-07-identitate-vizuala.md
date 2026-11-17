# Audit fișier cu fișier, nr. 7: `content_agent/context/identitate_vizuala.md` (17.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-17-1100-auditor-reguli-fisier-07-identitate-vizuala.md` (cuvintele Andreei: «Vreau sa stergi tot ce tine de vechea abordare», «Eu as scoate tot ce contrazice abordarea noua», «verifice fisierele unul cate unul», «in corelație cu noua abordare», «Da, pornește pe identitate_vizuala»). Domeniul: doar acest fișier, comparat cu `content_agent/context/abordare-noua/` (câștigă la conflict), `CLAUDE.md`, `REGULI-COMUNE.md`, GRESELI și `reguli_imagini.md` (aplicat, fișierul 6). N-am modificat nicio regulă, n-am atins `outputs/`, n-am făcut git. Rapoartele anterioare nu sunt suprascrise.

Numerotare: rândurile sunt cele din `content_agent/context/identitate_vizuala.md` (r.1–76), citit integral cu `Read`.

## VERDICT: CONFLICTE (0 BLOCANT). Verificare incompletă (secțiunea C); NU dau CURAT.

- **Față de `abordare-noua/` (00–04, 06):** fișierul nu cere nimic din vechea abordare (Threads, Story, Canva, piloni, comentariu fixat, «ilustrație AI» = 0 apariții în fișier, verificat cu grep). Regulile 7 și 8 și paleta flexibilă (14–15.11) sunt în acord cu `04`, `03` și `preferinte.md` r.804, r.816–820. Excepția Studio de la regula 8 are sursă: `preferinte.md` r.979 (D1, 15.11).
- **Nepotriviri confirmate:** (1) «Andreea nu face poze… fără excepție» față de pozele noi făcute de ea (`reguli_imagini.md` §1); (2) «statut: direcție» față de «obligatorii»; (3) paleta: titlul «ce leagă postările în feed» față de regula 8, iar accentul terracotta față de `03`; (4) dubluri (poza lipsă ×2 în același fișier, față de locul unic).
- **Puncte deschise din cerere:** r.54 → pct. 1; r.60 și r.68 → pct. 5; regula 8 și paleta flexibilă → ✓ (pct. 3 și rândurile fără nepotrivire); blocul de fidelitate → trimiteri ✓, o ipoteză în Grupa 3; adnotarea «înlocuiește» → pct. 4.
- **BLOCANT:** niciunul. Nicio pereche de reguli la fel de noi ale ei care să se bată; unde textul vechi pierde, câștigă un text mai nou al ei, cu sursă.
- **NEVERIFICAT:** vezi C (prompturile și fișele agenților doar prin grep; `preferinte.md` doar pe intervalele din C).

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. r.52–56 și r.59 («Andreea nu face poze… fără excepție la slide-urile cu produse»; «REFERINȚĂ (nu se postează)») vs `reguli_imagini.md` §1 r.9 (pozele noi făcute de ea)**
- `identitate_vizuala.md` r.54–55: «> **Andreea nu face poze. Fiecare imagine se livreaza ca prompt complet pentru ChatGPT, gata de copy-paste — fara exceptie la slide-urile cu produse** (exceptie 2026-10-06: poza reala fara produs, loc/moment, se poate posta ca atare — `reguli_imagini.md` §1).» r.59: «poza ei reala incarcata ca REFERINTA (nu se posteaza)».
- `reguli_imagini.md` r.9: «Pozele noi făcute de ea (ex. swatch-uri în magazin, 15.11.2026) se pot posta când directorul le pune în plan și ea aprobă explicit; echipa nu i le cere „pentru postare".» Sursa: `preferinte.md` r.949 (15.11, «aprob AH1–AH11»). `unelte.md` r.15, `verificare.md` r.223 și GRESELI 5 au deja excepția.
- Rezultat: fișierul spune două lucruri false azi: că ea nu face poze («`preferinte.md` r.802, 14.11: „Andreea nu face poze noi"» a fost înlocuit de r.949, 15.11) și că nu există excepție la slide-urile cu produse (swatch-urile sunt poze cu produse). Excepția de la r.55 numește doar poza «fără produs». Rândul din 14.11 (r.802) și cel din 15.11 (r.949) sunt ambele ale ei; câștigă cel mai nou (`00` r.5: «Între două lucruri spuse de ea tot azi, câștigă cel mai nou»; de la 14.11 la 15.11 principiul e același: mai nou bate mai vechi).
- Câștigă: `reguli_imagini.md` §1 r.9 (`preferinte.md` r.949, 15.11), peste r.54–55 (24.09, 06.10) și r.59.
- Corectură propusă (text de aprobat, `identitate_vizuala.md` r.54–56): «> **Fiecare imagine se livrează ca prompt complet pentru ChatGPT, gata de copy-paste** (decizia Andreei, 2026-09-24: „vreau prompturi pentru ChatGPT pentru poze"). Excepții: poza reală fără produs (loc, moment) și pozele noi făcute de ea, puse în plan de director și aprobate de ea (`reguli_imagini.md` §1).» r.59: «(nu se postează, în afara excepției din `reguli_imagini.md` §1)».
- Aceeași formulare («Andreea nu face poze» / «mereu prompt… fără excepție») apare și în: `prompts/instagram_photo_prompt.md` r.77, `prompts/instagram_carousel_prompt.md` r.82, `.claude/agents/agent-poza.md` r.53, `.claude/agents/agent-postare.md` r.52 (văzute doar ca fragmente de grep; excepția pozelor noi lipsește în fragmente). Se tratează la fișierele lor din registru. `preferinte.md` r.1021 trece r.54 explicit ca rămas la acest fișier.

**2. r.7–8 («statut: direcție») vs r.15, r.24 și prompturile («obligatorii»)**
- r.7–8: «Agentul respecta ce e scris aici (statut: directie, vezi nota de la Paleta).» r.15: «## Reguli vizuale (obligatorii)». `prompts/instagram_carousel_prompt.md` r.24: «regulile de acolo sunt obligatorii»; `instagram_post_prompt.md` r.27: «regulile vizuale din `context/identitate_vizuala.md` sunt obligatorii» (fragmente de grep).
- Rezultat: cine citește doar antetul poate înțelege că tot fișierul e «direcție». Nota de la Paleta (r.40) spune clar că «direcție» privește paleta, dar antetul trimite la ea fără să spună asta.
- Câștigă: r.15 și prompturile (regulile 1–8 obligatorii; doar paleta e direcție: r.40, `preferinte.md` r.816–817).
- Corectură propusă (text de aprobat, r.7–8): «Agentul respectă ce e scris aici (regulile 1–8 sunt obligatorii; paleta e direcție, vezi nota de la Paletă).»

**3. r.38, r.42–43 și r.49 (paleta) vs regula 8 (r.36) și `abordare-noua/03`**
- r.38: «## Paletă — ce leagă postările în feed». r.42–43: «tonul general al imaginilor si culoarea textului suprapus, pastrate la fel pe toate slide-urile ca postarea sa se recunoasca in feed». r.49: «**Accent:** terracotta cald — pentru cifre, sublinieri, eticheta „gresit"/„corect", sageti fine».
- r.36 (regula 8, `preferinte.md` r.820): recunoașterea vine din «trăsăturile ei, estetica premium curată, titluri ușor de citit și coerența paletei **pe o postare**». r.40 și r.45: paleta e direcție, aleasă după idee, «nu toate postările roz». `03` r.18: «Teracotă: accent pentru produse și storytelling»; r.19: «un accent de culoare într-o imagine monocromă».
- Rezultat: (a) titlul și r.42–43 spun că paleta leagă postările între ele în feed; regula 8 și r.45 (ton după idee) spun că ea ține o postare coerentă, nu tot feedul; (b) r.49 limitează terracotta la elemente de text, în timp ce `03` o dă ca accent de culoare al produselor și poveștii din imagine. Nu e contradicție între reguli la fel de noi (r.45 are deja trimiterea la `03`), doar formulări rămase din 23.09.
- Câștigă: regula 8 (Andreea 14.11, `preferinte.md` r.820) și `03` (`00` r.5).
- Corectură propusă (text de aprobat): r.38 → «## Paletă — ce ține o postare coerentă»; r.42–43: «ca postarea să se recunoască» (fără «în feed»); r.49: «**Accent:** terracotta cald — pentru cifre, sublinieri, eticheta „greșit"/„corect", săgeți fine, sau ca accent de culoare pe produs într-o imagine monocromă (`abordare-noua/03`)». Forma exactă a accentului rămâne decizia ei (Grupa 4, pct. 2).

**4. Adnotări istorice și «înlocuiește» rămase (categoria D1, aprobată la fișierele 1, 3, 5, 6, 10, 11, 12)**
- r.5: «Inlocuieste stilul vechi de carusel (iconite line-art pe fundal plat), pe care Andreea l-a gasit „nu asa wow"»; r.56: «Inlocuieste decizia din 2026-09-23 („mix", cu `[POZA MEA]`) — `[POZA MEA]` nu se mai foloseste.» r.27 și r.45: «(N1, 2026-10-13)»; r.27: «**(Exceptie 12.11: seria „Studio" …)**» (aceasta e o excepție în vigoare, rămâne); r.62: «ChatGPT a inventat codul „120C" pe sticla Rare Beauty la postarea #3 (2026-09-24).»; r.24: formularea «(Andreea, 22.10: tinta, nu limita; …)» rămâne ca regulă, dar poartă istoricul în paranteză.
- Rezultat: nu contrazic nicio regulă; confirmat că adnotarea «înlocuiește» a rămas în două locuri (r.5, r.56). `[POZA MEA]` nu se mai folosește nicăieri în afara acestui rând și a `verificare.md` r.177. Precedent: `preferinte.md` r.975 (fișierul 1), r.1018 (fișierul 5): adnotările șterse, regulile păstrate cu data deciziei ei. Ștergerea = decizia ei (Grupa 4, pct. 1).
- Corectură propusă (după decizie; text de aprobat): r.5–8 → «Reguli vizuale pentru **tot** conținutul de feed (carusele, postări cu poză), din brief-ul de director de creație dat de Andreea pe 2026-09-23. Agentul respectă ce e scris aici (regulile 1–8 sunt obligatorii; paleta e direcție, vezi nota de la Paletă).»; r.56 ștearsă; r.27 și r.45 fără «(N1, 2026-10-13)»; r.62: «Ceri explicit: „pe ambalaje nu apare niciun alt cod, număr sau text în afara celor scrise aici"» fără paranteza cu incidentul (propoziția despre «120C» e deja acoperită de `reguli_imagini.md` §2B r.22).

**5. r.58–62 și r.63–69: aceeași regulă a pozei lipsă scrisă de două ori în fișier și copiată din `reguli_imagini.md` §5b (loc unic)**
- r.60: «Daca nu exista poza reala, nu se scrie promptul din memorie: alegi alt produs sau alt unghi, fara sa o intrebi, daca produsul nu e in lista ei; daca e in lista ei si lipseste poza, se cere poza o data, prin orchestrator (`reguli_imagini.md`: promptul se scrie din poza incarcata)». r.67–68: «Daca ideea cere un produs pe care nu il are in lista … alegi alt produs din lista ei sau alt unghi, **fara sa o intrebi** … daca produsul e in lista ei, dar lipseste poza, se cere poza de la ea o data, scurt, prin orchestrator (`reguli_imagini.md`)».
- `reguli_imagini.md` r.55 (§5b, loc unic): «Produs din lista ei, dar fără poză: se cere poza de la ea o dată, scurt, prin orchestrator, sau itemul se mută. Produs care nu e în lista ei: alt produs sau alt unghi, fără întrebare (Andreea, 14.11.2026).» + r.56: Studio, «se alege alt produs». Sursa: `preferinte.md` r.871 (14.11), r.916 (15.11: textul din `identitate_vizuala.md` r.60 și r.68 e aplicat cu aprobarea ei).
- Rezultat: cele trei texte spun același lucru în esență (✓), dar r.60 și r.68 omit «sau itemul se mută» și excepția Studio; la o divergență viitoare, «câștigă locul unic» le-ar contrazice. Textele din fișier au fost aprobate de ea (r.916), deci nu sunt o greșeală; sunt o dublă scriere. Loc propus: `reguli_imagini.md` §5b (CLAUDE.md, «Loc unic», rândul «Imagini cu produse reale»).
- Câștigă: `reguli_imagini.md` §5b (loc unic; `preferinte.md` r.871).
- Corectură propusă (după decizia ei, Grupa 4, pct. 3): r.60 → «Dacă nu există poza reală, promptul nu se scrie din memorie (poza lipsă: `reguli_imagini.md` §5b).»; r.67–68 → «Dacă ideea cere un produs care nu e în lista ei sau al cărui poză lipsește: `reguli_imagini.md` §5b.» Textul rămâne într-un singur loc.

**6. Trimiterile din și către `identitate_vizuala.md`**
- Din fișier, verificate ✓: r.3 și r.55 `reguli_imagini.md` (§1 ✓, §2B ✓ existent în fișier); r.34 `prompts/instagram_photo_prompt.md` (realismul: r.89–91 «textura reala a pielii (pori…)… airbrushed» ✓); r.30 `knowledge/examples/good_posts.md` (există, 3 apariții «no-makeup» ✓); r.40 profil secț. 7 ✓ (profil r.43–46); r.45 `abordare-noua/03` ✓; r.37 `prompts/studio_campanie.md` ✓ (există); r.60 și r.68 `reguli_imagini.md` ✓; r.64 `knowledge/produse_incercate.md` ✓.
- Către fișier, verificate ✓ pe fragmente de grep: GRESELI 7 «`identitate_vizuala.md` pct. 4» ✓ (regula 4); `reguli_imagini.md` r.14, r.16, r.23 (blocul de fidelitate ✓ r.72–76; paleta ✓); `brand.md` r.15 (regula 8, paleta flexibilă ✓); `agent-poza.md`, `agent-postare.md`, `agent-stories.md`, `agent-carusel.md`, `agent-reels.md`, `instagram_reels_prompt.md` r.47 (blocul ✓); prompturile de carusel r.83 («Toate imaginile = prompturi pentru ChatGPT» ✓ titlul există), r.89 (paleta ✓); `instagram_photo_prompt.md` r.83–84.
- ✗ `.claude/agents/agent-poza.md` r.54: «blocul de fidelitate (`identitate_vizuala.md`, A7)». «A7» e eticheta unei decizii din 13.10 (`preferinte.md` r.315), nu o secțiune a acestui fișier. Trimitere imprecisă, în afara acestui fișier; corectură propusă la fișierul lui: «(`identitate_vizuala.md`, „Bloc obligatoriu de fidelitate a fetelor")».
- Titlul «Bloc obligatoriu de fidelitate a fetelor» e cel citat de `reguli_imagini.md` r.12, r.16 și de cele 6 locuri din `preferinte.md` r.961 ✓.

### Rânduri comparate fără nepotrivire (verificate ✓)
- r.12–13 (regula de bază: fiecare imagine are un element vizual real) ✓ `03` (Beauty Stories, Honest Verdict, Face-Off: produs, piele, comparație). Pentru Beauty Club, vezi Grupa 3.
- r.17–23 (regulile 1–3: aproape, arăți, compoziție diferită) ✓ `01` r.48 («texturi, aplicarea produselor, detalii de ambalaj»), `03` r.9–10; ✓ `reguli_imagini.md` §2C (aceeași suprafață pe set, nu aceeași compoziție).
- r.24–26 (regula 4: o treime = țintă, nu limită) ✓ GRESELI 7, `reguli_imagini.md` r.22 (`treimea de sus`), `preferinte.md` r.504 (22.10: «o treime = țintă, nu limită»), `preferinte.md` r.822–823 (14.11: «text puțin» = direcție de rubrică prin brief; «fără limită de cuvinte pe slide» rămâne).
- r.27–32 (regula 5: lumină naturală, aspect de viață reală) ✓ `preferinte.md` r.822–823 (Andreea 14.11: «„Lumină naturală, nu de reclamă" rămâne»; «cinematic» (Beauty Stories) e direcție de rubrică, transmisă prin brief), profil §7 r.44. Excepția portretelor «wow» ✓ (fișierul `good_posts.md` există). Excepția Studio ✓ profil §7, `studio_campanie.md`.
- r.33–34 (regula 6: realism) ✓ `instagram_photo_prompt.md` r.89–91.
- r.35 (regula 7, trăsăturile fidele) ✓ `04` r.12–13 (verbatim), `CLAUDE.md` r.64, profil §7 r.46, `preferinte.md` r.804. Același sens în patru locuri; fără divergență (copiile sunt aprobate, `preferinte.md` r.805). Dublare cunoscută, importanță mică; locul verbatim e `04`.
- r.36 (regula 8): ✓ `04` r.7 («Vreau ca cineva să recunoască o postare de-a noastră înainte să citească numele contului» e citatul), lista de constante ✓ `preferinte.md` r.820 («A» la O1), listă care coincide cu `01` r.48 («paleta feminină și elegantă, estetica premium, designul curat, titlurile ușor de citit, coerența»). **Excepția Studio** ✓ `preferinte.md` r.979 (Andreea 15.11, D1: «Studio exceptat de la regula 8»), care a rezolvat tensiunea notată la `preferinte.md` r.760. `REGULI-COMUNE.md` §6 și `studio_campanie.md`: Studio are vizual de campanie ✓. Fără conflict.
- r.40–50 (paleta ca direcție) ✓ `preferinte.md` r.816–817; r.45 enumeră antracit, ivory, gri rece (din `03`, «de testat»), roz pudrat, nude, piersică ✓; terracotta rămâne la r.49. Paleta flexibilă ✓ cu `00` r.13 și profil §7 r.45.
- r.58, r.64–66 (produse reale la orice tip, inclusiv EDUCAȚIONAL) ✓ `reguli_imagini.md` §5b, `CLAUDE.md` «Loc unic», `REGULI-COMUNE.md` r.38/r.44, `preferinte.md` r.832 (14.11).
- r.70 («Exceptie: continutul deja publicat ramane cum e») ✓ fără conflict.
- r.72–76 (blocul de fidelitate): ✓ trimiterile din `reguli_imagini.md` r.12, r.16, r.57 și din agenți; blocul e «textul Andreei, 2026-09-29» și rămâne în vigoare (`preferinte.md` r.961); «adaptat la numărul de poze» ✓ (vezi Grupa 3 pentru adaptare la o singură femeie).
- Pasul 0 (tip → surse): fișierul nu conține reguli de tip; ce spune despre EDUCAȚIONAL (r.63, produse reale la orice tip) coincide cu `CLAUDE.md` pct. 2, 6 ✓. Rubrici: fișierul nu folosește nume de rubrici și nu le tratează drept tip/format ✓ (grep «rubric» = 0; trimiterea la `03` e în r.45).
- Reguli imposibile: ✓ niciuna (Andreea generează imaginile; echipa scrie promptul; r.58 «Andreea încarcă poza» e un pas al ei).
- `abordare-noua/05` (analiza de duminică): nu se aplică. `06` (brief Studio) r.15–17 descrie o stare veche a acestui fișier (r.17: «produse reale doar la EXPERIENȚĂ/MIXT»), semnalat deja la raportul 6.

### Grupa 2 — neconfirmate
- Dacă etichetele «N1, 2026-10-13» (r.27, r.45) și «A5, A7» au sursă datată în `preferinte.md`: grep-ul pe «N1» a arătat doar «N1–N3» din 14.11 (r.816); rândurile 341, 353, 397 sunt «Omitted long matching line» și nu le-am citit. Textul regulii (temperatura luminii după idee) e însă confirmat prin `preferinte.md` r.817 și r.823.
- Sursa datată în `preferinte.md` pentru deciziile din 23.09 (r.5–8), 24.09 (r.52–56), 25.09 (r.63): văzute prin grep (r.33, r.40, r.46); nu am citit intrările în context.
- Dacă prompturile (`instagram_photo/carousel/post/reels/stories_prompt.md`) și agenții repetă lumina, paleta sau poziția textului altfel decât acest fișier (doar fragmente de grep).
- Conținutul lui `knowledge/examples/good_posts.md` (etalonul r.30): necitit, am confirmat doar existența și cele 3 apariții «no-makeup».
- `abordare-noua/06` r.17 și `plan_continut.md` r.19, `director-marketing.md` r.58: stări vechi semnalate la raportul 6, neverificate de mine aici.

### Grupa 3 — ipoteze
- **Regula 2 («Arăți, nu doar spui… fond de ten crăpat/cu pete pe zona T vs fond care arată proaspăt») față de limita Dovadă.** `reguli_imagini.md` r.10 spune că imaginile generate «nu se prezintă drept rezultat real măsurat sau înainte/după»; `verificare.md` r.56: nu se prezintă imagini false drept dovadă; profil §9: «before/after senzaționalist» nu. Exemplul din regula 2 e o ilustrare «greșit vs corect» (A5, 13.10: «doar unde se potrivește ideii»), deci probabil nu e înainte/după. Dar niciun rând din acest fișier nu spune că acele imagini sunt stil/demonstrație, nu dovadă. Risc de lectură greșită, nu contradicție confirmată. Decizie: Grupa 4, pct. 4.
- **Blocul de fidelitate (r.72–76) față de regula 7 și de «machiajul, expresiile pot varia» (14.11).** Blocul cere «nu modifica… ochii, sprâncenele, nasul, buzele» și e scris pentru două femei («femeia din stânga… poza 2»); are doar mențiunea «adaptat la numărul de poze». Probabil nu se bat (blocul privește trăsăturile, regula 7 spune că trăsăturile rămân), dar un executant ar putea citi «nu schimba buzele/ochii» ca interzicând machiajul sau expresia, și fiecare adaptează blocul la o singură femeie altfel. Nu e conflict între reguli; decizia ei (Grupa 4, pct. 5) dacă vrea o variantă gata adaptată.
- **Regula de bază (r.12–13: fără imagini doar cu text pe fundal simplu) și The Beauty Club (`03` r.11–12: «Întrebări mari, text puțin, alegeri clare»).** Andreea a decis la 14.11 (`preferinte.md` r.822–823) că «text puțin» e o direcție de rubrică, transmisă prin brief, iar regulile rămân. `03` nu spune că Beauty Club ar fi pe fundal simplu. Probabil nu e conflict; dacă o postare Beauty Club ar ieși ca text pe fundal gol, regula de bază ar cere un element vizual real. Nu o decid eu.
- **Regula 8 («trăsăturile ei» ca element de recunoaștere) față de «unele postări exclusiv despre produs» (`04` r.13).** Regula 7 spune «când apare»; regula 8 listează trăsăturile ca constantă. La postările fără ea, recunoașterea rămâne pe celelalte trei elemente. Probabil nu se bat; nu e nevoie de text.
- **Titlurile din regula 8 («titluri ușor de citit»)** față de regula 4 (text pe o treime): fără legătură directă.

### Grupa 4 — decizii care aparțin Andreei
1. **Adnotările istorice și «înlocuiește» (pct. 4):** le șterge (r.5, r.56, «N1, 2026-10-13», incidentul «120C»)? Precedent: la fișierele 1, 5, 6 a spus da.
2. **Paleta (pct. 3):** aprobă titlul «ce ține o postare coerentă», scoaterea «în feed» și completarea accentului terracotta cu «sau ca accent de culoare pe produs într-o imagine monocromă» (`abordare-noua/03`)? Sau terracotta rămâne doar accent de text, iar `03` rămâne doar în `03`?
3. **Poza lipsă (pct. 5):** vrea să rămână o singură scriere (în `reguli_imagini.md` §5b), cu r.60 și r.68 reduse la trimitere? Textele actuale le-a aprobat ea (15.11), deci doar ea poate cere ștergerea.
4. **Regula 2 și Dovada (Grupa 3):** vrea o propoziție care spune că imaginile «problemă vs soluție» sunt ilustrații de stil, nu dovadă sau rezultat real?
5. **Blocul de fidelitate (Grupa 3):** vrea o variantă gata adaptată pentru o singură femeie (ea) și o precizare că machiajul și expresia pot varia?
6. **Texte exacte de aprobat înainte de aplicare:** pct. 1, 2 (din Grupa 1) și 3 (după decizia 2); pct. 4 (după decizia 1); pct. 5 (după decizia 3). Pct. 6 (A7) la fișierul `agent-poza.md`.

## B. Ordinea de prioritate pe punct (`CLAUDE.md`, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `reguli_imagini.md` §1 r.9 | Andreea 15.11 (`preferinte.md` r.949), mai nou decât r.54–55 (24.09, 06.10) și r.802 (14.11) |
| 2 | r.15 și prompturile («obligatorii») | regulile 1–8 aprobate; doar paleta e direcție (`preferinte.md` r.816–817) |
| 3 | regula 8 și `abordare-noua/03` | Andreea 14.11 (`preferinte.md` r.817, r.820); `00` r.5 |
| 4 | — (adnotări) | precedent `preferinte.md` r.975, r.1018; ștergerea = decizia ei |
| 5 | `reguli_imagini.md` §5b | loc unic; `preferinte.md` r.871 |
| 6 | fișierul agentului (trimitere) | citează o etichetă, nu o secțiune |

## C. Fișiere citite

**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/context/identitate_vizuala.md` r.1–76; cererea r.1–44; `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–45; `content_agent/CLAUDE.md` r.1–213; `content_agent/context/reguli_imagini.md` r.1–65 (forma de după aplicarea din 17.11); `content_agent/context/abordare-noua/` `01` (r.1–64), `02` (r.1–49), `03` (r.1–19), `04` (r.1–13), `06` (r.1–18); `content_agent/context/instagram_brand_strategy_profile.md` r.1–69; `content_agent/unelte.md` r.1–29; `content_agent/orchestrator.md` r.1–65; `content_agent/verificare.md` r.1–223; `content_agent/audit/fisier-06-reguli-imagini.md` r.1–198.
- Fișa mea: primită integral în mesajul de pornire; `/CLAUDE.md` din rădăcină: primit integral în mesajul de pornire.

**Parțial (intervale exacte):**
- `content_agent/context/preferinte.md`: r.750–839 și r.900–1024 (`Read`); în rest, doar fragmente întoarse de grep («identitate_vizuala», «Andreea nu face poze», «A7», «treime», «N1»; rândurile 33–34, 40, 46, 190, 277–281, 315–317, 333, 504, 805–832, 871, 916, 961). Restul necitit («la nevoie»).
- Grep, fragmente în jurul potrivirii, în `content_agent/prompts/` (`instagram_photo_prompt.md` r.77–91, `instagram_carousel_prompt.md` r.17–89, `instagram_post_prompt.md` r.27, r.59, `instagram_stories_prompt.md` r.21–65, `instagram_reels_prompt.md` r.47, `studio_campanie.md` r.10, `director_marketing.md` r.10), `.claude/agents/` (`agent-poza`, `agent-postare`, `agent-stories`, `agent-carusel`, `agent-reels`, `visual-designer` r.28, `creative-director` r.31, `director-marketing` r.71, `auditor-reguli` r.54: fragmente) și `content_agent/context/` (`brand.md` r.15, `plan_continut.md` r.192, `abordare-noua/06` r.15–17). Prima căutare pe tot repo-ul («identitate_vizuala») s-a oprit înainte de capăt; rezultate incomplete.
- `knowledge/examples/good_posts.md`: doar numărul de apariții «no-makeup» (3).
- `Glob`: `abordare-noua/`, `audit/`, `knowledge/examples/` (doar existența).

**Necitite (motiv):** `abordare-noua/05-analiza-de-duminica.md` (nu se aplică: nu privește vizualul); `tone_of_voice.md` (în forma de după 17.11), `content_strategy.md`, `limba_romana_beauty.md`, `brand.md`, `audience.md`, `hashtaguri.md`, `haine_folosite.md`, `plan_continut.md` (doar grep); `prompts/studio_campanie.md` (doar fragment r.10), celelalte prompturi din `prompts/` și toate fișele din `.claude/agents/` (doar grep, inclusiv `auditor-reguli.md`: fișa mea am primit-o în mesaj, fișierul nu l-am redeschis); `STARE.md`, `knowledge/` (în afara a două căi), `delegari/jurnal-delegari.md`, `audit/00-registru-fisier-cu-fisier.md` și celelalte rapoarte din `audit/` (în afara raportului 6), `outputs/` (interzis fișei: conținut făcut). Motiv: cererea e pe un singur fișier, comparat cu referințele numite în ea. Lista obligatorie din fișa mea nu e citită integral, deci **verificare incompletă**; nu dau CURAT. Declar completă doar comparația `identitate_vizuala.md` cu `abordare-noua/` (00–04, 06), GRESELI, REGULI-COMUNE, `CLAUDE.md`, profilul, `reguli_imagini.md`, `unelte.md`, `orchestrator.md` și `verificare.md`. **NEVERIFICAT:** potrivirea cu prompturile și fișele agenților dincolo de fragmentele din grep; sursele datate din `preferinte.md` pentru deciziile din 23–25.09 și 13.10 (Grupa 2); conținutul lui `good_posts.md`.

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ pct. 1 («Andreea nu face poze… fără excepție» vs `reguli_imagini.md` §1 r.9); ✗ pct. 2 («statut: direcție» vs «obligatorii»); ✗ pct. 3 (paleta «ce leagă postările în feed» vs regula 8, accent terracotta vs `03`); ✓ nicio pereche de reguli la fel de noi ale ei care se bat
- Reguli învechite: ✗ pct. 4 (adnotările «Inlocuieste…» r.5 și r.56, «N1, 2026-10-13», incidentul «120C»; confirmat «înlocuiește» rămas); ✓ Threads, Story, Canva, piloni, comentariu fixat, «ilustrație AI» = 0 apariții în fișier; ✓ «produse generice la EDUCAȚIONAL» = 0 (aliniat 14.11)
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ pct. 5 (poza lipsă ×2 în fișier și față de §5b); ✓ regula 7 coincide cu `04`, `CLAUDE.md` r.64, profil §7 (importanță mică)
- Trimiteri rupte/imprecise: ✗ `agent-poza.md` r.54 «A7» (pct. 6); ✓ restul (pct. 6); trimiterile «blocul de fidelitate» din `reguli_imagini.md` r.12, r.16 ✓
- Reguli imposibile: ✓ niciuna
- Sursă și statut: ✓ regulile 7, 8, paleta, excepția Studio au Andreea + dată + intrare în `preferinte.md` (r.804, r.816–820, r.979); NEVERIFICAT datele din Grupa 2
- Modificare propusă înainte de aplicare: nu se aplică (nu am primit una)
- Aceeași sarcină, instrucțiuni diferite: ✗ pct. 5 (poza lipsă, trei scrieri); ✓ retuș, decupaje, verificare (nu sunt în acest fișier)
- Conflict important marcat BLOCANT: ✓ niciun conflict nerezolvabil în siguranță; 0 BLOCANT
- Pasul 0 (tip → surse): ✓ fișierul nu conține reguli de tip și nu se bate cu `CLAUDE.md` pct. 2, 6, 7
- Aliniere la `abordare-noua/` (00–04, 06): ✓ regulile 7, 8, paleta flexibilă, excepția Studio; ✗ pct. 3 (formulări vechi de paletă)
- Puncte deschise din cerere: ✓ tratate (r.54 → pct. 1; r.60 și r.68 → pct. 5; regula 8/Studio ✓; blocul de fidelitate ✓ trimiteri, ipoteză în Grupa 3; adnotarea «înlocuiește» → pct. 4)
- Evidența fișierelor și cele patru grupe: ✓ (C; Grupele 1–4)
- Fiecare constatare are citatele, fișier:rând, regula care câștigă și corectura: ✓
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓
- «Dezvoltarea observațiilor» (`REGULI-COMUNE.md` §1): nu se aplică fișei mele

## E. Pentru orchestrator
CONFLICTE, **0 BLOCANT**. 6 puncte: o afirmație învechită față de o decizie mai nouă a ei (pct. 1: «Andreea nu face poze… fără excepție»), un antet ambiguu (pct. 2), formulări de paletă rămase din 23.09 (pct. 3), adnotări istorice (pct. 4), poza lipsă scrisă de trei ori (pct. 5), o trimitere imprecisă în afara fișierului (pct. 6). Verificare incompletă: completă doar pentru comparația cu fișierele numite la secțiunea C; NEVERIFICAT restul.

- Decizii ale ei: Grupa 4, pct. 1–5. Texte exacte de aprobat: pct. 1, 2 (și 3 după decizie), 4, 5 după decizii.
- Găsite în trecere, în afara fișierului 7 (de confirmat la auditul fișierelor lor; doar fragmente de grep): formularea «Andreea nu face poze» / «mereu prompt… fără excepție» și în `instagram_photo_prompt.md` r.77, `instagram_carousel_prompt.md` r.82, `agent-poza.md` r.53, `agent-postare.md` r.52 (pct. 1); `agent-poza.md` r.54 «A7» (pct. 6).
- După aplicare, grep pe tot repo-ul (în afara `outputs/`) pe: «Andreea nu face poze», «fara exceptie la slide-urile cu produse», «Inlocuieste», «N1, 2026-10-13», «120C», «statut: directie»; apoi rulez pe lotul atins.
