# Audit fișier cu fișier, nr. 6: `content_agent/context/reguli_imagini.md` (17.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-17-0900-auditor-reguli-fisier-06-reguli-imagini.md` (cuvintele Andreei: «Vreau sa stergi tot ce tine de vechea abordare», «Eu as scoate tot ce contrazice abordarea noua», «verifice fisierele unul cate unul», «in corelație cu noua abordare», «Reguli imagini l am facut ?», «Da, pornește pe reguli_imagini.md»). Domeniul: doar acest fișier, comparat cu `content_agent/context/abordare-noua/` (00–06, câștigă la conflict), `content_agent/CLAUDE.md`, `REGULI-COMUNE.md`, GRESELI, `unelte.md`, `orchestrator.md` și `verificare.md`. N-am modificat nicio regulă, n-am atins `outputs/`, n-am făcut git. Rapoartele anterioare nu sunt suprascrise.

Numerotare: rândurile sunt cele din `content_agent/context/reguli_imagini.md` (r.1–60), citit integral cu `Read`.

## VERDICT: CONFLICTE (0 BLOCANT) — fără verdictul CURAT; verificare incompletă (secțiunea C)

- **Față de `abordare-noua/` (00–06):** fișierul nu cere nimic din vechea abordare (Threads, Story, piloni, comentariu fixat: 0 apariții; «Canva» apare de 2 ori, ca interdicție în vigoare). Două nepotriviri: antetul spune că fișierul câștigă și față de `preferinte.md`, fără abordarea nouă (pct. 1); promptul standard fixează lumina și culoarea textului și nu pomenește direcția vizuală pe rubrici (pct. 2).
- **Rămășițe ale regulii vechi:** §5b mai poartă titlul, data și «excepțiile» regulii din 13.10 (imagini generice la EDUCAȚIONAL), deși regula e înlocuită (pct. 4).
- **Cele două puncte deschise din cerere:** (a) trimiterea la `.derivat` lipsește, confirmat la r.36 (retuș) și la decupajele din §5; r.37 e altă regulă, iar panorama nu apare deloc în fișier (pct. 6); (b) excepțiile pozelor reale din §1 (r.10–11) spun același lucru ca `unelte.md` r.15 și `verificare.md` r.223, confirmat (pct. 7).
- **BLOCANT:** niciunul. Niciun punct nu e conflict între două reguli la fel de noi ale ei.
- **NEVERIFICAT:** vezi C. Prompturile și fișele agenților sunt văzute doar prin grep (fragmente), `preferinte.md` doar pe intervalele din C, iar prima căutare pe tot repo-ul s-a oprit înainte de capăt.

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. r.3–4 (antetul: «câștigă fișierul ăsta») vs `CLAUDE.md`, «Prioritate la conflict», și `abordare-noua/00` r.5**
- `reguli_imagini.md` r.3–4: «Dacă o regulă din alt fișier (`preferinte.md`, `unelte.md`, `identitate_vizuala.md`, prompturile agenților) o contrazice pe una de aici, **câștigă fișierul ăsta**.»
- `CLAUDE.md` r.56: «ce spune Andreea acum (inclusiv `context/abordare-noua/` și intrările din 14.11 din `context/preferinte.md`, care câștigă peste orice fișier mai vechi) › profilul … › `context/reguli_imagini.md` (la imagini)»; «Decizie recenta a Andreei din `preferinte.md` (A13, 2026-10-13): se aplica PESTE orice text mai vechi». `00-CITESTE-ma.md` r.5: «Unde un fișier vechi spune altceva decât acest folder (… vizual …), câștigă acest folder».
- Rezultat: antetul numește `preferinte.md` printre fișierele care pierd și nu pomenește abordarea nouă. `identitate_vizuala.md` conține acum reguli din 14–15.11 (regulile 7 și 8, paleta flexibilă); cine citește doar antetul le-ar pune sub acest fișier. r.5 trimite corect la `CLAUDE.md`, deci antetul se contrazice parțial singur.
- Câștigă: `CLAUDE.md`, «Prioritate la conflict» (loc unic: «celelalte fisiere doar trimit aici») și `00` r.5.
- Corectură propusă (`reguli_imagini.md` r.3–5, text de aprobat): «> Aici e tot ce contează pentru imaginile generate. La conflict cu alt fișier se aplică ordinea din `CLAUDE.md`, „Prioritate la conflict” (loc unic): `context/abordare-noua/` și deciziile ei mai noi din `preferinte.md` câștigă și față de acest fișier.»

**2. r.22 (promptul standard §2B) vs `abordare-noua/03` și paleta flexibilă din `identitate_vizuala.md`**
- r.22: «… așază produsele pe [SUPRAFAȚA FIXĂ A SETULUI], cu lumină naturală de fereastră (temperatura luminii după idee, nu obligatoriu caldă; N1, 13.10). Adaugă în treimea de sus, în engleză/română, "[titlu]" și dedesubt "[rând mic]", maro-roșcat închis, fără alt text.»
- `abordare-noua/03` r.5–19: «Beauty Stories. Fotografie cinematică, atmosferă, storytelling. The Honest Verdict. Fundal curat, produs clar, verdict vizibil. Beauty Face-Off. Două produse, contrast, comparație. … Paleta pe care aș testa-o: Negru antracit … Ivory … Gri rece … Roz pudrat … Teracotă … nu toate postările trebuie să fie roz.» `identitate_vizuala.md` r.45, r.47: tonul după idee, text «alb cald/crem sau maro-roscat inchis, in functie de ce contrasteaza».
- Rezultat: (a) promptul fixează «lumină naturală de fereastră» și culoarea «maro-roșcat închis» pentru orice slide cu produse; o postare Beauty Stories («fotografie cinematică») sau una pe antracit (unde maro-roșcat închis nu se citește) nu se poate scrie după el fără să-l încalce; (b) fișierul, «sursa unică» pentru imagini, nu trimite nicăieri la direcția vizuală pe rubrici (grep pe «rubric», «abordare-noua», «antracit», «ivory», «cinematic» = 0); (c) adnotarea «(temperatura luminii după idee, nu obligatoriu caldă; N1, 13.10)» stă înăuntrul blocului de copiat în ChatGPT.
- Câștigă: `abordare-noua/03` (`00` r.5: «vizual»; fără întrebare). Nu e BLOCANT. Forma exactă e decizia ei (Grupa 4, pct. 1), fiindcă «ce e implicit pe fiecare rubrică» ține de `identitate_vizuala.md` (fișierul 7, neauditat încă) și paleta e «de testat».
- Corectură propusă (r.22, text de aprobat): «cu lumină naturală de fereastră (temperatura luminii după idee, nu obligatoriu caldă; N1, 13.10)» → «cu [lumina și atmosfera, după idee și rubrică; implicit lumină naturală de fereastră]»; «maro-roșcat închis» → «[culoarea textului, după contrast și paletă]». Sub bloc, un rând nou: «Lumina, atmosfera și culoarea textului se aleg după direcția vizuală a rubricii (`context/abordare-noua/03-directie-vizuala-pe-rubrici.md`) și după paleta din `identitate_vizuala.md`.»

**3. r.12 (scene cu texturi, swatch-uri, aplicare; 14.11) vs §2 (r.15–26): metoda lipsește, iar trimiterea «(§5b)» duce la secțiunea EDUCAȚIONAL**
- r.12: «echipa scrie prompturi și pentru texturi, detalii de ambalaj, swatch-uri și scene în care Andreea își aplică un produs (ex. un blush), din poza reală a produsului și, când apare, poza ei de față ca referință (§5b).»
- §2 are doar A («Coperta / portret cu fața ei») și B («Păstrează EXACT cele N produse … Schimbă DOAR fundalul»). §5b se numește «La EDUCAȚIONAL», iar fraza despre fața ei e ultima din r.52. `preferinte.md` r.961 (15.11): trimiterea din 6 locuri «arată direct la `identitate_vizuala.md` (blocul de fidelitate), nu la `reguli_imagini.md` §5b»; r.12 a rămas pe §5b.
- Rezultat: o scenă de aplicare (fața ei + produsul real) nu e nici A (nu are produs), nici B («schimbă DOAR fundalul»); executantul nu are pași scriși pentru ea. Trimiterea la §5b spune unui cititor că regula ține de EDUCAȚIONAL, deși r.12 e pentru orice tip.
- Câștigă: r.12 (Andreea 14.11, `preferinte.md` r.801–802: «aprob I1»).
- Corectură propusă (text de aprobat): r.12, «(§5b)» → «(§2A; blocul de fidelitate din `identitate_vizuala.md`)». În §2, după B, un rând nou: «**B2. Texturi, swatch-uri, detalii de ambalaj și scene de aplicare (§1)** — tot conversație nouă, cu poza reală a produsului încărcată ca referință și, când apare fața ei, poza ei de referință + blocul de fidelitate; produsul rămâne exact cel din poză.»

**4. §5b (r.50–52): titlul, data și «excepțiile» sunt ale regulii vechi, înlocuite**
- r.50: «## 5b. La EDUCAȚIONAL (Andreea, 13.10)». r.51: «**Excepție (Andreea, 14.10 …):** la o postare educativă «X vs Y» … produsele pot apărea pe imagini». r.52: «**(Exceptie 12.11: seria «Studio» = produse REALE …)** **REGULĂ NOUĂ (Andreea, 12.11, confirmată 14.11: «O înlocuiește pe cea veche»; se aplică de acum; itemii deja aprobați cu obiecte generice, Vi 13 și Lu 16, rămân cum sunt): la EDUCAȚIONAL imaginile pot și trebuie să arate produse REALE … *(Regula veche, 13.10: imagini generice la educațional; înlocuită.)* … (A7, 2026-10-13)».
- `CLAUDE.md`, «Loc unic»: «Imagini cu produse reale (Andreea 12.11/14.11: si la EDUCATIONAL …) | `context/reguli_imagini.md` (§5b)». `verificare.md` r.176: «Se aplica la orice tip, inclusiv EDUCATIONAL». `preferinte.md` r.832 (14.11): «Regula veche … ștearsă din 10 fișiere».
- Rezultat: regula în vigoare e una singură (produse reale la orice tip), dar locul ei unic o prezintă ca excepție la o regulă ștearsă: titlul poartă data regulii vechi (13.10), «X vs Y» și Studio sunt numite «excepții» deși nu mai sunt excepții de la nimic, regula veche e pomenită explicit, iar «Vi 13 și Lu 16» sunt itemi cu date trecute (13.11, 16.11). Exact «informații inutile» din cererea ei.
- Câștigă: regula din 12.11/14.11 (`preferinte.md` r.727, r.832). Ștergerea textului = decizia ei (Grupa 4, pct. 2).
- Corectură propusă (§5b întreg, text de aprobat; numărul «5b» rămâne, fiindcă `CLAUDE.md` r.117, r.122 și `REGULI-COMUNE.md` r.38 trimit la el):
  «## 5b. Produse reale pe imagini, la orice tip (Andreea, 12.11 și 14.11.2026)
  - Imaginile arată produsele ei REALE (metoda §2B: poza ei reală ca referință), nu obiecte generice, inclusiv la EDUCAȚIONAL. La EDUCAȚIONAL părerile ei personale despre produse nu intră în text (`CLAUDE.md`, „Selecția informațiilor”, punctul 2; comparația «X vs Y»: punctul 6, loc unic).
  - Produs din lista ei, dar fără poză: se cere poza de la ea o dată, scurt, prin orchestrator, sau itemul se mută. Produs care nu e în lista ei: alt produs sau alt unghi, fără întrebare (Andreea, 14.11.2026).
  - Seria «Studio»: `prompts/studio_campanie.md` (loc unic; acolo nu se cere poza, se alege alt produs).
  - Fața ei poate apărea sau nu: decide echipa după idee; când apare, poza ei de referință și blocul de fidelitate din `identitate_vizuala.md`.»

**5. r.52 («se cere de la Andreea sau itemul se mută») vs copiile care citează acest fișier ca loc unic**
- r.52: «Fără produs real disponibil (poza lipsește): se cere de la Andreea sau itemul se mută.»
- `preferinte.md` r.871 (14.11, «aprob KK1–KK4»): «Produs din lista ei, dar fără poză: se cere poza de la ea o dată, scurt, prin orchestrator, sau itemul se mută (`reguli_imagini.md`, loc unic). Produs care nu e în lista ei: alt produs sau alt unghi, fără întrebare. Studio neschimbat». Copii cu textul complet, toate cu trimitere aici: GRESELI 5 («se cere o dată, scurt, prin orchestrator, sau itemul se mută»), `verificare.md` r.176, `identitate_vizuala.md` r.60 și r.68, `instagram_carousel_prompt.md` r.98, `agent-carusel.md` r.60. `studio_campanie.md` r.41: «nu se cere poza la Andreea; se alege alt produs».
- Rezultat: locul unic spune mai puțin decât copiile lui: lipsesc «o dată, scurt, prin orchestrator», cazul «nu e în lista ei» și excepția Studio; regula stă sub «La EDUCAȚIONAL», deși se aplică la orice tip. La o divergență viitoare, «câștigă locul unic» ar șterge tocmai partea aprobată de ea.
- Câștigă: `preferinte.md` r.871 (decizia ei, care numește acest fișier loc unic).
- Corectură: al doilea punct din textul propus la pct. 4.
- Notă pentru fișierul 10 (aplicat): `verificare.md` r.176 («se cere poza de la Andreea») și r.177–178 («nicio cerere ca Andreea sa fotografieze ceva») stau unul lângă altul; r.178 nu spune că poza de referință lipsă e exceptată. Câștigă decizia din 14.11; corectură propusă la r.178: «(în afara pozei de referință lipsă, punctul de mai sus)».

**6. Punct deschis: trimiterea la sufixul `.derivat` și la jurnal — r.36 (retuș) și §5 (decupaje); panorama nu apare în fișier**
- r.36: «litera o corectează orchestratorul cu PIL, originalul rămâne salvat, apoi `verificator-imagini` verifică mărit». r.42: «Orchestratorul pregătește decupajele mărite». r.48: «Orchestratorul face decupajele și le dă lui `verificator-imagini` ca imagini separate.»
- `orchestrator.md` r.8: «materialul derivat se salvează separat, lângă original, cu sufixul `.derivat` în nume, iar jurnalul înregistrează perechea original → derivat. Fișierele de flux `ecrane` și `-PENTRU-ANDREEA.md` … sunt exceptate». `unelte.md` r.11–13 au deja trimiterea. `preferinte.md` r.988: «Trimiterile din `unelte.md` și `reguli_imagini.md` la regula `.derivat` se fac la fișierele 12 și 6.»
- Rezultat: confirmat, trimiterea lipsește. Două precizări față de cerere: r.37 e altă regulă («Nu se propune niciodată poza reală ca rezervă»), nu material derivat; cuvântul «panoramă» nu apare în `reguli_imagini.md` (grep = 0), deci aici nu e nimic de completat pentru panoramă (ea e în `studio_campanie.md` r.79 și `unelte.md` r.13, cu trimiterea pusă). Decupajele din §5 sunt tot material derivat și nu au trimiterea.
- Câștigă: `orchestrator.md` r.8 (loc unic al limitelor de rol; decizia ei din 15.11).
- Corectură propusă (text de aprobat): la sfârșitul r.36: «Fișierul retușat e material derivat: denumirea (sufix `.derivat`) și rândul din jurnal: `orchestrator.md`, „Limite de rol”, pct. 2.» La sfârșitul r.48: «Decupajele sunt material derivat: `orchestrator.md`, „Limite de rol”, pct. 2.»

**7. Punct deschis: excepțiile pozelor reale, §1 (r.10–11), față de `unelte.md` r.15 și `verificare.md` — spun același lucru; în interiorul fișierului, r.18–19 și r.37 nu trimit la ele**
- r.10: «o poză reală fără produs (un loc, un moment, ex. Kong) se poate posta ca atare … Poze reale cu fața ei: **nu sunt interzise și nu sunt obligatorii**». r.11: «Pozele noi făcute de ea (ex. swatch-uri în magazin, 15.11.2026) se pot posta când directorul le pune în plan și ea aprobă explicit; echipa nu i le cere „pentru postare".»
- `unelte.md` r.15: «Excepție: pozele reale făcute de ea (ex. swatch-uri) se postează doar dacă directorul le pune în plan și ea aprobă (`reguli_imagini.md` §1).» `verificare.md` r.223: «excepții: poza reală fără produs și pozele noi făcute de ea, aprobate în plan: `reguli_imagini.md` §1». La fel GRESELI 5 și `REGULI-COMUNE.md` r.6. Sursa: `preferinte.md` r.949 (15.11), r.925.
- Rezultat: **confirmat, același conținut** (✓). Diferențe mici, fără efect: `unelte.md` nu repetă «explicit» și «echipa nu i le cere»; `verificare.md` r.177 numește doar excepția «fără produs», deși regula de acolo («fiecare imagine cu produse e un prompt complet») e atinsă tocmai de excepția swatch-urilor.
- În `reguli_imagini.md` însă: r.18–19 («Imaginea **postată este cea generată**, nu poza reală») și r.37 («**Nu se propune niciodată poza reală ca rezervă / „plan B"** … Doar dacă cere ea.») nu trimit la §1; r.10 spune «regula de mai jos privește slide-urile cu produse», iar «mai jos» a devenit neclar după ce r.11 și r.12 au fost adăugate între ele. r.37 («doar dacă cere ea») și r.11 («directorul le pune în plan și ea aprobă») sunt ambele ale ei (04.10 și 15.11); r.37 privește doar «rezerva», deci nu se bat, dar citite separat par opuse.
- Câștigă: §1 r.11 (15.11, mai nou). Corectură propusă (text de aprobat): r.10, «regula de mai jos» → «regula din §2B»; r.37, la sfârșit: «Excepțiile (poză reală fără produs; pozele noi făcute de ea, puse în plan și aprobate): §1.» Pentru `verificare.md` r.177 (fișierul 10): «(excepții: `reguli_imagini.md` §1)».

**8. r.55: trimitere imprecisă, «`prompts/studio_campanie.md`, regula 6»**
- r.55: «(Notă 12.11: nici la seria «Studio» nu se scrie mențiune AI în conținut; marcarea se face doar prin funcțiile native ale platformei; `prompts/studio_campanie.md`, regula 6.)»
- `studio_campanie.md` r.43, «Limite», pct. 3: «**Fără mențiuni AI** în caption, texte pe imagini sau hashtag-uri … EXCLUSIV prin funcțiile native ale platformei». Punctul 6 din «Limite» (r.46) e «Vocea e a Andreei»; punctul 6 din «Reguli de autenticitate» (r.61) e despre descrierile din magazine. `preferinte.md` r.658 arată că pe 12.11 regula era a 6-a; fișierul a fost rescris de atunci.
- Câștigă: `studio_campanie.md` (loc unic Studio). Corectură propusă (r.55): «`prompts/studio_campanie.md`, „Limite”, pct. 3».

**9. Adnotări istorice și de proveniență (aceeași categorie ca D1, aprobată la fișierele 1, 3, 5, 10, 11, 12)**
- r.1: «(curățat 2026-10-04, la cererea Andreei)». r.22: «N1, 13.10» (în blocul de prompt, pct. 2c). r.33: trei straturi într-un rând («regula Andreei 2026-09-29: prompturile de corectură/editare nu merg; 21.10: «nu se editează» = …; … după regula din 18.10 de mai jos … Clarificare 2026-10-06: …»). r.36: «ca la blush slide 7». r.37: «(Andreea a refuzat explicit, de 3 ori, 2026-10-04)». r.40: «**Actualizat 21.10 (Andreea, 20.10: orchestratorul nu face ce fac agenții)**». r.52: «REGULĂ NOUĂ», «Regula veche, 13.10 … înlocuită», «A7, 2026-10-13» (pct. 4).
- Rezultat: nu contrazic nicio regulă; îngreunează citirea (la r.33 regula în vigoare se află abia la sfârșit). Precedent: `preferinte.md` r.1018 (17.11, fișierul 5: adnotările șterse, «regulile în vigoare au rămas cu data deciziei ei»). Ștergerea = decizia ei (Grupa 4, pct. 2).
- Corectură propusă (după decizie; text de aprobat): r.1 → «# Reguli pentru imagini — SURSA UNICĂ»; r.33 → «- **Imaginea nu se „editează" prin ChatGPT** (Andreea, 2026-09-29): nu continui aceeași conversație cu un prompt de corectură. Se trimite **promptul COMPLET din nou**, într-o conversație nouă (§2B), plus linia „pe [produs] trebuie să scrie exact [text din poză]". Retușul local de o literă sau un diacritic (mai jos) e permis și nu e «editare» sau Canva.»; r.36 fără «ca la blush slide 7»; r.37 → «(Andreea, 2026-10-04)»; r.40 → «> Verificarea o face `verificator-imagini`; orchestratorul pregătește decupajele mărite, citește critic raportul și nu declară «bun» singur (Andreea, 20.10).»

**10. §5: aceeași regulă scrisă de mai multe ori în același fișier**
- «Orchestratorul pregătește decupajele mărite [și citește critic raportul]» apare la r.40, r.42 și r.48. Verificarea mărită a diacriticelor apare la r.46 («scrie pentru fiecare cuvânt litera pe care O VEDE … «NEVERIFICAT»») și la r.48 («Pentru fiecare cuvânt cu ă, â, î, ș sau ț se confirmă litera … «NEVERIFICAT», nu «BUN»»), iar r.48 e aproape cuvânt cu cuvânt GRESELI 23.
- Rezultat: toate coincid azi (✓ cu GRESELI 23–24, `verificator-imagini.md` r.38, `unelte.md` r.12); riscul e doar divergența la o editare viitoare. `CLAUDE.md`, «Loc unic»: §5 e locul unic pentru imagini, GRESELI 23 e rezumatul lui.
- Câștigă: §5 (loc unic). Corectură propusă (importanță mică): din r.42 se scoate a doua propoziție («Orchestratorul pregătește decupajele mărite și citește critic raportul.»), care e deja la r.40.

**11. Trimiterile din și către `reguli_imagini.md`**
- Din fișier, verificate ✓: r.5 `CLAUDE.md` «Prioritate la conflict»; r.10 profil §7 (r.46 din profil); r.12 regula Dovadă din `content_strategy.md` (r.143–149); r.16 blocul de fidelitate din `identitate_vizuala.md` (r.72–76); r.16 fișierul-model `outputs/carusele/2026-10-05-calendar-sephora-prompturi-coperta.md` există (`Glob`; conținut necitit, e în `outputs/`); r.11 `knowledge/poze/swatch-magazin/` există; r.46 GRESELI 24 și §4; r.48 GRESELI 23; r.51 `CLAUDE.md`, «Selecția informațiilor», pct. 6; r.52 `studio_campanie.md`, `CLAUDE.md` pct. 2; r.60 §5.
- ✗ r.55 «regula 6» (pct. 8); ✗ r.12 «(§5b)» (pct. 3).
- Către fișier, verificate ✓ pe fragmentele din grep: §1 (`unelte.md` r.15, `verificare.md` r.177 și r.223, GRESELI 5, RC r.6, `brand.md` r.24, `identitate_vizuala.md` r.55, `instagram_photo_prompt.md` r.77, `instagram_post_prompt.md` r.59, `agent-poza.md` r.53); §2B (`CLAUDE.md` pct. 6, `unelte.md` r.15, `identitate_vizuala.md` r.60, prompturile de carusel și poză, `agent-carusel.md` r.56, `agent-poza.md` r.54); §2C (`identitate_vizuala.md` r.40); §3 (`verificator-imagini.md` r.39); §4 (`unelte.md` r.10–11, `orchestrator.md` r.8, `instagram_carousel_prompt.md` r.96, `agent-carusel.md` r.59, `verificator-imagini.md` r.47); §5 (`unelte.md` r.9, r.12, r.27, GRESELI 23, `CLAUDE.md` «Loc unic» și r.145, `instagram_reels_prompt.md` r.86, `agent-reels.md` r.87, `agent-carusel.md` r.98); §5b (`CLAUDE.md` r.117 și r.122, RC r.38); §7 (`unelte.md` r.15). Nicio trimitere ruptă către fișier.

### Rânduri comparate fără nepotrivire (verificate ✓)
- r.8–9 (echipa scrie, ea generează; echipa nu vede imaginea netrimisă) ✓ GRESELI 5, `unelte.md` r.9 și r.27, `CLAUDE.md` «Roadmap real». Nicio regulă imposibilă.
- r.12 (scene generate din pozele reale; nu sunt dovadă) ✓ `preferinte.md` r.801–802 (14.11, «aprob I1»: «Fotografiile reale din strategia 14.11 se acoperă cu imagini generate din pozele reale de referință»), `content_strategy.md` r.149, `verificare.md` r.56. Față de `abordare-noua/01` r.48 («Introducem: fotografii reale cu produsele, swatch-uri, texturi, aplicarea produselor … AI rămâne instrument de design»): decizia «I1» e din aceeași zi, mai târzie, deci câștigă (`00` r.5: «Între două lucruri spuse de ea tot azi, câștigă cel mai nou»). Fără conflict.
- r.15–16 (§2A, fața ei: conversație nouă, poza de referință, blocul de fidelitate) ✓ `abordare-noua/04` r.12–13 («Trăsăturile mele rămân fidele și constante»), `identitate_vizuala.md` regula 7, `CLAUDE.md` r.64.
- r.18–24 (§2B: poza reală ca referință, un slide = o conversație = o imagine, promptul din poza încărcată) ✓ `unelte.md` r.9 și r.15, `abordare-noua/06` r.10, `verificare.md` r.173 și r.222.
- r.26 (§2C: aceeași suprafață pe tot caruselul) ✓ `identitate_vizuala.md` r.40, `verificator-imagini.md` r.40, `abordare-noua/04` r.6–7; nu se bate cu «compoziție diferită pe fiecare slide» (suprafață, nu compoziție). La Studio: excepția e în `studio_campanie.md`.
- r.29–30 (§3) ✓ `verificator-imagini.md` r.39, r.46, r.48.
- r.33–36 (§4) ✓ `unelte.md` r.10–11, `verificator-imagini.md` r.47 și r.89; r.35 ✓ `CLAUDE.md` «Problema importanta = BLOCANT» («imagine care nu corespunde dupa a doua generare»). Datele diferite pentru retuș (aici 18.10; `unelte.md` r.11: 22.10) sunt două decizii distincte: `preferinte.md` r.459–460 (retușul oferit primul) și r.506 (orchestratorul, cu PIL). Fără conflict.
- r.39–48 (§5) ✓ `verificator-imagini.md` r.17–24, r.38, r.90; `orchestrator.md` r.41; `verificare.md` r.211 și r.223; GRESELI 23–24.
- r.51 («X vs Y») ✓ `CLAUDE.md` pct. 6 (loc unic; aici doar trimitere).
- r.55–57 (§6) ✓ `unelte.md` r.14 (fără Canva), `content_strategy.md` r.149 și `verificare.md` r.56 (fără «ilustrație AI»), `agent-poza.md` r.55 (fără variante).
- r.59–60 (§7, `/lifestyleshot`) ✓ `unelte.md` r.15, `preferinte.md` r.172.
- Pasul 0 (tip → surse): regulile din fișier care țin de tip (r.51–52) nu se bat cu `CLAUDE.md` pct. 2, 6, 7 și nici între ele; ✗ doar forma (pct. 4).
- Rubrici: fișierul nu folosește alte nume de rubrici și nu tratează rubrica drept tip sau format ✓; lipsa trimiterii la `03` e pct. 2.
- `abordare-noua/05` (analiza de duminică): nu se aplică. `06` (brief Studio): ✓ cu §2B; rândul 17 din `06` descrie o stare veche a acestui fișier (vezi E).

### Grupa 2 — neconfirmate
- Dacă prompturile (`instagram_photo/carousel/post/reels/stories_prompt.md`) și fișele executanților repetă lumina, culoarea textului sau poziția textului altfel decât §2B (văzute doar fragmente din grep).
- Dacă itemii «Vi 13 și Lu 16» (r.52) au fost postați; n-am citit `outputs/log.md` și `plan_continut.md`. Contează doar pentru a ști dacă propoziția mai are vreun rost.
- Dacă `visual-designer` scrie prompturile Studio după §2B («prompt scurt», «Schimbă DOAR fundalul») sau liber; fișa lui (r.33) citește `reguli_imagini.md` doar pentru «metoda cu poza reală ca referință; verificarea imaginilor». `REGULI-COMUNE.md` r.38 spune «`reguli_imagini.md` §5b, ca la EDUCAȚIONAL», iar §5b trimite la §2B. Vezi Grupa 3.
- Sursa în `preferinte.md` pentru: 29.09 și 06.10 (r.33), 16.10 «aprob tot» (r.46; văzut prin grep la r.433), 22.10 «a doua cheie» (r.46), 02.10 `/lifestyleshot` (văzut prin grep la r.172). Confirmate cu `Read`: 12.11 (r.646, r.658), 14.11 (r.801–802, r.871), 15.11 (r.916, r.925).
- Conținutul fișierului-model de la r.16 (dacă mai respectă regulile de azi): necitit, e în `outputs/`.

### Grupa 3 — ipoteze
- **Studio și §2B.** §6 r.56 interzice «prompturi lungi … când ea folosește metoda B», iar brieful Studio (`abordare-noua/06` r.10) cere «prompturi imagine: detaliate». Probabil nu se bat: Studio are vizual de campanie și `visual-designer` nu «schimbă doar fundalul». Dar niciun text nu spune că §2B (prompt scurt) nu se aplică la Studio; RC r.38 poate fi citit invers.
- **Titlul §2A, «Coperta / portret cu fața ei»,** poate fi citit ca «coperta are fața ei». `abordare-noua/01` r.48 («nu mai folosim aproape exclusiv același chip feminin generat AI») și `04` r.13 («unele postări pot fi exclusiv despre produs») spun că nu e obligatoriu. Textul regulii nu o cere; e doar titlul.
- **«Variante și teste multiple» (r.57)** față de «Paleta pe care aș testa-o» (`03` r.13) și «experimente» (`01` r.62): r.57 e despre mai multe variante ale aceleiași imagini, nu despre testarea paletei de la o postare la alta; cuvântul «teste» poate fi totuși citit greșit.
- **«Nuanța din swatch se verifică față de produsul real» (r.12):** se poate face doar dacă poza reală arată culoarea produsului (nu doar ambalajul închis). `preferinte.md` r.913: poza `swatch-magazin-01` are nuanțe amestecate și nu poate servi ca swatch al unei singure nuanțe. Posibilă regulă greu de aplicat, nu imposibilă.
- **Fața ei la verificare.** §5 nu are niciun pas pentru fața ei, deși `04` face din trăsăturile fidele un principiu; pasul există doar în `verificator-imagini.md` r.41 («spui doar ce vezi comparabil … decide Andreea»). Nu e contradicție.
- **«Pozele noi făcute de ea» (r.11)** și «pozele ei reale de produse din `knowledge/poze/` servesc ca referință» (aceeași r.11): și pozele noi se salvează în `knowledge/poze/` (swatch-ul, «noile iubiri» din 15.11), deci aceeași poză poate fi citită în ambele feluri. Probabil intenția e: orice poză e referință; postată doar dacă directorul o pune în plan și ea aprobă.
- **«în engleză/română» (r.22):** pare un loc de ales limba, rămas de la calendarul în engleză; nu am găsit o regulă generală a limbii textului de pe imagini în fișierele citite (la Studio: română, `studio_campanie.md` r.46).

### Grupa 4 — decizii care aparțin Andreei
1. **Promptul standard și rubricile (pct. 2):** aprobă locurile de completat pentru lumină și culoarea textului și rândul de trimitere la `abordare-noua/03`? Sau vrea ca direcția vizuală pe rubrici să stea doar în `identitate_vizuala.md` (fișierul 7), iar aici să rămână doar trimiterea?
2. **Ștergerea rămășițelor regulii vechi și a adnotărilor (pct. 4 și 9):** inclusiv propoziția despre «Vi 13 și Lu 16».
3. **Scenele de aplicare, swatch și textură (pct. 3):** aprobă rândul «B2» ca metodă scrisă?
4. **Textele exacte de aprobat înainte de aplicare:** pct. 1, 3, 5 (prin textul de la pct. 4), 6, 7, 8, 10 (și 2, 4, 9 după decizie).
5. **Studio și metoda §2B (Grupa 3):** dacă vrea o propoziție care spune că promptul scurt din §2B nu se aplică la Studio. Nu propun text până nu spune ea (nu e contradicție confirmată).

## B. Ordinea de prioritate pe punct (`CLAUDE.md`, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `CLAUDE.md` «Prioritate la conflict»; `00` r.5 | loc unic; Andreea 14.11 |
| 2 | `abordare-noua/03` | `00` r.5 («vizual»); forma = decizia ei |
| 3 | r.12 | Andreea 14.11 (`preferinte.md` r.801–802) |
| 4 | regula din 12.11/14.11 | `preferinte.md` r.727, r.832; ștergerea = decizia ei |
| 5 | `preferinte.md` r.871 | Andreea 14.11; numește acest fișier loc unic |
| 6 | `orchestrator.md` r.8 | loc unic; Andreea 15.11 (`preferinte.md` r.988) |
| 7 | §1 r.11 | Andreea 15.11 (`preferinte.md` r.949), mai nouă decât r.37 (04.10) |
| 8 | `studio_campanie.md` «Limite», pct. 3 | loc unic Studio |
| 9 | precedent `preferinte.md` r.1018 | ștergerea = decizia ei |
| 10 | §5 | loc unic (`CLAUDE.md`) |
| 11 | — | fără conflict în afara pct. 3 și 8 |

## C. Fișiere citite

**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/context/reguli_imagini.md` r.1–60; cererea r.1–41; `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/REGULI-COMUNE.md` r.1–45; `content_agent/CLAUDE.md` r.1–213; `content_agent/unelte.md` r.1–29; `content_agent/orchestrator.md` r.1–65; `content_agent/verificare.md` r.1–223.
- `content_agent/context/abordare-noua/` 00 (r.1–13), 01 (r.1–64), 02 (r.1–49), 03 (r.1–19), 04 (r.1–13), 05 (r.1–11), 06 (r.1–18).
- `content_agent/context/identitate_vizuala.md` r.1–76; `content_agent/context/instagram_brand_strategy_profile.md` r.1–69; `content_agent/context/content_strategy.md` r.1–168; `content_agent/prompts/studio_campanie.md` r.1–94; `.claude/agents/verificator-imagini.md` r.1–99; `.claude/agents/visual-designer.md` r.1–45.
- `content_agent/audit/00-registru-fisier-cu-fisier.md` r.1–56; `content_agent/audit/00-cererea-andreei-full-project-audit.md` r.1–140; `content_agent/audit/fisier-05-tone-of-voice.md` r.1–161; `fisier-10-verificare.md` r.1–165; `fisier-11-orchestrator.md` r.1–148; `fisier-12-unelte.md` r.1–154.
- Fișa mea și `/CLAUDE.md` din rădăcină: primite integral în mesajul de pornire.

**Parțial (intervale exacte):**
- `content_agent/context/preferinte.md` (1018 rânduri): r.640–699, r.798–805, r.868–873, r.914–925, r.992–1018 (`Read`). În rest, doar fragmente întoarse de grep pe «swatch», «reguli_imagini», «lifestyleshot», «retuș», «generic», «.derivat», «poză reală / poze reale», «§5b» (rândurile 11, 13, 33, 46, 64, 66, 96, 101, 112, 171–172, 185, 187–190, 194, 208, 210, 230, 277, 313, 315, 341, 355, 387, 391, 427, 433, 435, 437, 459–460, 493, 498, 506, 516, 526, 528, 532, 538, 584, 613, 623, 633, 727, 832, 879–880, 910, 913, 949, 961, 969–970, 979, 988, 991). Restul necitit («la nevoie»).
- Grep, doar fragmente de câte ~300 de caractere în jurul potrivirii: «reguli_imagini» în `content_agent/prompts/*.md` (studio r.10; reels r.86; photo r.77–79; README r.64; director r.20, r.133; post r.59; carousel r.82, r.96–98), în `.claude/agents/*.md` (agent-postare r.52–53, r.73; visual-designer r.28, r.33; director-marketing r.40, r.58, r.70; agent-poza r.10, r.53–55, r.71; agent-stories r.48, r.65; agent-carusel r.56, r.59–60, r.85, r.98; agent-reels r.43, r.61, r.87) și în `content_agent/context/*.md` fără `preferinte.md` (`06` r.17; `plan_continut.md` r.19, r.192; `brand.md` r.24). Al doilea grep («lumină naturală», «maro-roșcat», «treimea de sus», «fișa veche», «rămășițe rezolvate»), limitat la primele 40 de rezultate. Al treilea grep («§5b»), limitat la primele 30.
- `Glob`: `abordare-noua/`, `audit/`, `outputs/carusele/2026-10-05-calendar-sephora*` (doar existența), `knowledge/poze/swatch-magazin/` (doar existența).

**Limitare declarată:** prima căutare pe tot repo-ul pentru «reguli_imagini» s-a oprit înainte de capăt (limită de timp); am refăcut-o pe `prompts/`, `.claude/agents/` și `context/`. Nu am o căutare completă în `STARE.md`, `knowledge/`, `delegari/` și rapoartele vechi din `audit/`.

**Necitite (motiv):** cele 7 prompturi din `prompts/` în afară de `studio_campanie.md`, cele 12 fișe din `.claude/agents/` în afară de `verificator-imagini.md` și `visual-designer.md` (toate doar grep), `context/limba_romana_beauty.md`, `tone_of_voice.md` (în forma de după 17.11), `brand.md`, `audience.md`, `hashtaguri.md`, `haine_folosite.md`, `plan_continut.md` (doar grep), `STARE.md`, `knowledge/` (doar existența a două căi), `delegari/jurnal-delegari.md`, `.claude/agents-retrase/`, celelalte rapoarte din `audit/`, `outputs/` (interzis fișei: conținut făcut). Motiv: cererea e pe un singur fișier, comparat cu referințele numite în ea. Lista obligatorie din fișa mea nu e citită integral, deci **verificare incompletă**: nu dau CURAT. Declar completă doar comparația `reguli_imagini.md` cu `abordare-noua/` (00–06), GRESELI, REGULI-COMUNE, `CLAUDE.md`, `unelte.md`, `orchestrator.md`, `verificare.md`, `identitate_vizuala.md`, profilul, `content_strategy.md`, `studio_campanie.md`, `verificator-imagini.md` și `visual-designer.md`. **NEVERIFICAT:** potrivirea cu prompturile și cu celelalte fișe dincolo de fragmentele din grep și cu `preferinte.md` în afara intervalelor.

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ (pct. 1: antetul vs ordinea de prioritate; pct. 2: promptul standard vs `abordare-noua/03`); ✓ nicio pereche de reguli la fel de noi ale ei care se bat
- Reguli învechite: ✗ (pct. 4: §5b cu titlul, data și «excepțiile» regulii din 13.10, «Vi 13 și Lu 16»; pct. 9: adnotări); ✓ Threads, Story, piloni, comentariu fixat = 0; Canva și «poza reală ca rezervă» apar doar ca interdicții în vigoare
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ (pct. 5: locul unic spune mai puțin decât copiile; pct. 10: §5 repetă aceeași regulă; pct. 1: ordinea de prioritate copiată)
- Trimiteri rupte/imprecise: ✗ r.55 «regula 6» (pct. 8), r.12 «(§5b)» (pct. 3), r.10 «regula de mai jos» (pct. 7); ✓ restul (pct. 11); NEVERIFICAT conținutul fișierului-model de la r.16
- Reguli imposibile: ✓ niciuna (r.8–9 declară că echipa nu generează și nu vede imaginea netrimisă); ipoteză la r.12, verificarea nuanței de swatch (Grupa 3)
- Sursă și statut: ✓ regulile au Andreea + dată; confirmate în `preferinte.md` cele din 12.11, 14.11, 15.11; NEVERIFICAT datele din Grupa 2
- Modificare propusă înainte de aplicare: nu se aplică (nu am primit una)
- Aceeași sarcină, instrucțiuni diferite: ✗ pct. 5 (poza lipsă: «se cere» aici vs «o dată, scurt, prin orchestrator» + «alt produs» în copii); ✗ pct. 3 (scenele de aplicare, fără metodă); ✓ retuș, decupaje, verificare, `/lifestyleshot` (coincid cu `unelte.md`, `orchestrator.md`, `verificator-imagini.md`)
- Conflict important marcat BLOCANT: ✓ niciun conflict nerezolvabil în siguranță; 0 BLOCANT
- Pasul 0 (tip → surse): ✓ r.51–52 nu se bat între ele și nici cu `CLAUDE.md` pct. 2, 6, 7
- Aliniere la `abordare-noua/` (00–06): ✓ nimic din vechea abordare; ✗ pct. 1 și 2
- Puncte deschise din cerere: ✓ tratate (pct. 6: `.derivat` confirmat lipsă; pct. 7: excepțiile pozelor reale spun același lucru)
- Evidența fișierelor și cele patru grupe: ✓ (C; Grupele 1–4)
- Fiecare constatare are citatele, fișier:rând, regula care câștigă și corectura: ✓
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓
- «Dezvoltarea observațiilor» (`REGULI-COMUNE.md` §1): nu se aplică fișei mele

## E. Pentru orchestrator
CONFLICTE, **0 BLOCANT**. 11 puncte: două nepotriviri cu abordarea nouă (pct. 1, 2), o regulă fără metodă scrisă (pct. 3), rămășițe ale regulii vechi și adnotări (pct. 4, 9), locul unic mai sărac decât copiile (pct. 5), trimiteri de completat sau corectat (pct. 6, 7, 8), o repetare internă (pct. 10). Verificare incompletă: completă doar pentru comparația cu fișierele numite la sfârșitul secțiunii C; NEVERIFICAT restul.

- Puncte deschise din rapoartele 11 și 12: `.derivat` confirmat lipsă la r.36 și la decupajele din §5; r.37 nu e material derivat, iar panorama nu apare în acest fișier. Excepțiile pozelor reale (§1) coincid cu `unelte.md` r.15 și `verificare.md` r.223.
- Decizii ale ei: Grupa 4, pct. 1–3 și 5. Texte exacte de aprobat: pct. 1, 3, 4 (cuprinde 5), 6, 7, 8, 9, 10; pct. 2 după decizia ei.
- Găsite în trecere, în afara fișierului 6 (pentru fișierele lor din registru; văzute doar ca fragmente de grep, deci de confirmat la auditul lor):
  - `.claude/agents/auditor-copywriting.md` r.72: «hashtag-uri IG (max 5) și TikTok (3–5)», deși pe 17.11 ea a decis «doar maximum 5» (`preferinte.md` r.1018; fișa nu e în lista celor aliniate).
  - `.claude/agents/verificator-imagini.md` r.68, `verificator-fapte.md` r.78, `auditor-copywriting.md` r.189: citează titlul «## Rapoarte de verificare și executanți (rămășițe rezolvate 2026-10-13)»; în `orchestrator.md` r.58 titlul e acum «## Rapoarte de verificare și executanți». Agenții caută secțiunea după titlu.
  - `.claude/agents/director-marketing.md` r.58: «`reguli_imagini.md` (fișa veche)».
  - `content_agent/context/plan_continut.md` r.19: «⚠ CONFLICT REGULI de anunțat … la EDUCAȚIONAL imaginile sunt generice» (regulă înlocuită).
  - `content_agent/context/abordare-noua/06-brief-seria-studio.md` r.17: «imagini cu produse reale doar la EXPERIENȚĂ/MIXT» (stare veche a acestui fișier).
  - `content_agent/verificare.md` r.177–178 (fișierul 10, aplicat): vezi pct. 5 și 7.
  - `content_agent/context/identitate_vizuala.md` r.54 («Andreea nu face poze») față de §1 r.11 (pozele noi făcute de ea): de văzut la fișierul 7.
- După aplicare, grep pe tot repo-ul (în afara `outputs/`) pe: «câștigă fișierul ăsta», «La EDUCAȚIONAL (Andreea, 13.10)», «Regula veche, 13.10», «Vi 13 și Lu 16», «regula 6», «maro-roșcat închis», «N1, 13.10», «blush slide 7»; apoi rulez pe lotul atins.
