# Audit fișier cu fișier, nr. 13: `content_agent/context/instagram_brand_strategy_profile.md` (17.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-17-2000-auditor-reguli-fisier-13-profil-strategic.md` (cuvintele Andreei: «Vreau sa stergi tot ce tine de vechea abordare», «Eu as scoate tot ce contrazice abordarea noua», «verifice fisierele unul cate unul», «in corelație cu noua abordare», «Da, pornește profilul»). Domeniul: doar profilul strategic (69 de rânduri), comparat cu `context/abordare-noua/` (00–06, câștigă la conflict), `CLAUDE.md`, `REGULI-COMUNE.md`, GRESELI, `brand.md`, `audience.md`, `content_strategy.md`, `tone_of_voice.md`, `identitate_vizuala.md`, `reguli_imagini.md`. N-am modificat nicio regulă, n-am atins `outputs/` (doar `Glob` pe un fișier citat de profil), n-am făcut git. Rapoartele anterioare nu sunt suprascrise.

Numerotare: rândurile sunt cele din profil (r.1–69), citit integral cu `Read`.

## VERDICT: CONFLICTE (0 BLOCANT). Verificare incompletă (secțiunea C); NU dau CURAT.

- **Față de `abordare-noua/` (00–06):** profilul nu mai conține pilonii, procentele, «Glow Diary», Threads, Canva, comentariul fixat, poza reală ca rezervă sau «ilustrație AI» (grep pe fișier: 0 apariții pentru `%`, `pilon`, `Glow`, `Threads`, `Canva`, `rezerv`, `ilustra`, `filtru`). Publicul (r.15), indicatorii (r.22), Reels/Stories în plan (r.56), trăsăturile ei (r.46) sunt aliniate cu `01` r.25, r.55, cu `04` r.13 și cu `preferinte.md` r.796–798. Rămân: o contradicție internă pe țintele de urmăritori, un strat de adnotări «înlocuiește», o secțiune finală care nu mai are ce să conțină, paleta și lumina din §7 nealiniate la `03`, o copie lungă a regulii «ce se inventează» și formularea statutului (profil r.3) mai îngustă decât regula din `CLAUDE.md` r.56.
- **Puncte deschise din cerere:** adnotarea r.15 → pct. 1 (confirmat); r.22–23 indicatori → pct. 3–4; secțiunea 8 → pct. 8; secțiunea 7 → pct. 6–7; secțiunea 9 → pct. 9; secțiunea 10 → pct. 5; «profilul 2026-10-06 are prioritate» (scos din `content_strategy.md` pe 17.11) → pct. 10; piloni, procente, «Glow Diary» → 0 apariții.
- **BLOCANT:** niciunul. Nicio pereche de reguli la fel de noi ale ei care să se bată; unde profilul (06.10–13.10) se bate cu `abordare-noua/` (14.11), câștigă `abordare-noua/` fără întrebare (`CLAUDE.md` r.56).
- **NEVERIFICAT:** vezi C (prompturile, fișele din `.claude/agents/`, `orchestrator.md`, `verificare.md`, `unelte.md` doar prin grep sau necitite; `preferinte.md` doar pe intervalele din C).

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. r.15: adnotarea «înlocuiește …» din publicul principal (punct deschis din auditul 4, rapoartele 14 și 15)**
- Profil r.15: «**Public principal:** femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente (Andreea, 14.11.2026; înlocuiește «fără limită de țară sau de vârstă» din 22.10). Cifrele măsurate din statistici rămân doar ca date, nu ca țintă.»
- `REGULI-COMUNE.md` r.21 (loc unic): «Public prioritar: femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente (`context/abordare-noua/01-strategie-de-crestere.md`, rd. 25). … Cifrele măsurate din statistici rămân doar ca date, nu ca țintă.» `01` r.25 identic. `preferinte.md` r.1000 (16.11): la `audience.md` adnotarea «inainte: fara limita de tara si de varsta» a fost ștearsă cu aprobarea ei; același rând listează «adnotarea «înlocuiește …» din profil r.15 (fișierul 13)» ca rămasă de tratat. `preferinte.md` r.826 (cum o citează raportul 15): textele vechi care contrazic abordarea nouă se șterg, nu se explică.
- Rezultat: conținutul e corect (nu e conflict de regulă), dar un grep pe «fără limită de țară» mai găsește rândul (`grep` pe fișierele active: profil r.15 și, în afara registrului, `knowledge/curs/prompt_hookuri.md` r.28, material de curs).
- Câștigă: `REGULI-COMUNE.md` §3 (loc unic) și `preferinte.md` r.1000 (precedent).
- Corectură propusă (text de aprobat, `instagram_brand_strategy_profile.md` r.15): «- **Public principal:** femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente (Andreea, 14.11.2026; loc unic: `content_agent/REGULI-COMUNE.md`, secțiunea 3). Cifrele măsurate din statistici rămân doar ca date, nu ca țintă.»

**2. r.21 și r.67 vs r.23: contradicție în același fișier pe țintele de urmăritori**
- Profil r.21: «… Fără țintă numerică pentru urmăritori sau PR.» Profil r.67: «Nicio țintă pentru urmăritori sau PR.» Profil r.23: «Ținte de testare pe 30 de zile (strategia 14.11, §10; nu rezultate garantate): 4.000–6.000 vizualizări, pondere mai mare a non-urmăritorilor, **număr net pozitiv de urmăritori noi**.»
- `01` r.59 (14.11, textul ei): «4.000–6.000 vizualizări în 30 de zile; pondere mai mare a non-urmăritorilor; număr net pozitiv de urmăritori noi; mai multe salvări, distribuiri, comentarii; minimum 3 formate care performează constant.» Profil r.22 (indicator 4): «vizitatori profil → urmăritori».
- Rezultat: «nicio țintă pentru urmăritori» (06.10) și «număr net pozitiv de urmăritori noi» (14.11) se citesc ca opuse de un executant sau de director. Nu sunt la fel de vechi: a doua e din 14.11. Ținta de 3 luni (≥100 persoane unice care interacționează, r.21) rămâne alt orizont și altă măsură; nu se bate cu ținta de 30 de zile.
- Câștigă: `01` r.59 (14.11) pentru ținta de 30 de zile; r.21 rămâne valabil pentru orizontul de 3 luni (fără țintă numerică pe urmăritori).
- Corectură propusă (text de aprobat, profil r.21, ultima propoziție): «Pe 3 luni, fără țintă numerică pentru urmăritori sau PR; pe 30 de zile, ținta de testare pentru urmăritori e un număr net pozitiv de urmăritori noi (rândul de mai jos).» (Rândul 67 dispare cu secțiunea 10, pct. 5.)

**3. r.22: adnotarea «înlocuiește lista din 06.10»; lista în sine e aliniată**
- Profil r.22: «**Indicatori principali, în ordinea priorității (Andreea, 14.11.2026; înlocuiește lista din 06.10):** (1) vizualizări de la non-urmăritori; (2) femei interesate de beauty din România; (3) distribuiri și salvări; (4) vizitatori profil → urmăritori; (5) comunitate care participă la discuții (`01`, §9).»
- `01` r.55: aceleași cinci priorități, aceeași ordine. `preferinte.md` r.798 (14.11): «Prioritățile (Andreea): (1) … (5) … Aplicat în profil §3, `prompts/director_marketing.md`, `director-marketing.md`.» `prompts/director_marketing.md` r.47 și `.claude/agents/director-marketing.md` r.38: aceeași listă ✓.
- Rezultat: lista e corectă; doar «înlocuiește lista din 06.10» e adnotare de istoric (aceeași natură ca la pct. 1).
- Câștigă: `01` r.55; precedent `preferinte.md` r.1000.
- Corectură propusă (text de aprobat, r.22): «- **Indicatori principali, în ordinea priorității (Andreea, 14.11.2026):** (1) … (5) … (`context/abordare-noua/01-strategie-de-crestere.md`, §9).» (restul rândului neschimbat).

**4. r.23: «Indicatori de context» fără sursă; diferă de director**
- Profil r.23: «**Indicatori de context (nu obiectiv principal):** vizualizările totale și retenția.»
- `prompts/director_marketing.md` r.47: «Vizualizarile totale si like-urile sunt context, nu concluzie.» `01` r.55 (textul ei): doar cele 5 priorități; nu pomenește «indicatori de context». `preferinte.md`: grep pe «Indicatori de context», «vizualizările totale», «like-urile sunt context», «retenția» → 0 intrări (nu am găsit nicio decizie datată a ei pentru această formulare).
- Rezultat: două fișiere care îi dau directorului indicatorii de context diferit (retenția în profil, like-urile în prompt), fără sursă în `preferinte.md` pentru niciuna. Profil r.21 (06.10) cere «engagement real, în special like-uri și comentarii», deci like-urile ca «context» (prompt) și «obiectiv» (06.10) au fost deja în tensiune.
- Câștigă: neclar. Nicio sursă a ei nu hotărăște; ordinea din `CLAUDE.md` pune profilul înaintea prompturilor, dar profilul nu are sursă la acest rând. Nu e conflict între reguli la fel de noi ale ei (formulări ale echipei), deci nu marchez BLOCANT; cere o decizie (Grupa 4, pct. 1).
- Corectură propusă: după decizie, aceeași formulare în profil r.23 și `prompts/director_marketing.md` r.47.

**5. §10 «Neclar / de completat» (r.66–69): nu mai conține nimic neclar, repetă §3, §4, §5**
- Profil r.67: «Țintă 3 luni: ≥100 persoane … interpretare „unice, cumulat în 3 luni” confirmată de ea. Nicio țintă pentru urmăritori sau PR.» (= r.21); r.68: «Exemple de postări … la 14.10 a trimis 3 postări salvate (vezi §4). Motivele ei nu sunt spuse; nu se presupun.» (= r.26–32); r.69: «Conturi de referință: aprobate; profilurile verificate de Andreea (06.10); cifrele din rezumate rămân neverificate.» (= r.35–36).
- Profil r.3: «Ce nu a spus rămâne `[DE CONFIRMAT]`.» În tot fișierul nu mai există un `[DE CONFIRMAT]` (grep: 0 în afara r.3). Titlul secțiunii («Neclar / de completat») contrazice conținutul: toate cele trei puncte sunt lămurite și deja scrise mai sus. Două dintre ele (r.67, r.68) sunt dublu risc de divergență (țintele sunt scrise în r.21 și r.67; r.67 e și cel cu «nicio țintă pentru urmăritori», pct. 2).
- Câștigă: r.21, r.26–32, r.35–36 (locul unic al fiecărei informații în fișier).
- Corectură propusă (text de aprobat): se șterge secțiunea «10. Neclar / de completat» (r.66–69). Informația care rămâne utilă («motivele ei nu sunt spuse; nu se presupun») e deja la r.28 («Din capturi, doar ce se vede (fără motivele ei, pe care nu le-a spus)») și r.32 («Observat (nu motivul ei)»).

**6. r.43–45: lumina și paleta din profil nu includ paleta de testat din `03`**
- Profil r.44: «„naturală, curată, luminoasă, premium, dar să nu arate ca reclamă.”»; r.45: «Direcții (nu paletă obligatorie): „warm nude, powder pink, peach și terracotta”.»
- `03` r.7–19 (14.11): Beauty Stories = «Fotografie cinematică, atmosferă, storytelling»; paleta de testat: «Negru antracit, Ivory, Gri rece, Roz pudrat, Teracotă»; «nu toate postările trebuie să fie roz». `identitate_vizuala.md` r.45 (aplicat 17.11): «nude, roz pudrat, piersica sau, dupa idee, antracit, ivory, gri rece …; lumina se alege dupa idee (nu obligatoriu aurie/calda)»; r.40: «Directie, nu paleta obligatorie (profilul, 2026-10-06, secț. 7)». `00` r.13: «Aplicate cu aprobarea ei (14–15.11): profilul strategic, `identitate_vizuala.md` (paleta rămâne flexibilă) …»
- Rezultat: `identitate_vizuala.md` trimite la profil r.45 ca sursă a direcției, dar profilul n-a primit nuanțele din 14.11 (antracit, ivory, gri rece). «Luminoasă» (06.10) se citește greu alături de «negru antracit» și «fotografie cinematică» (14.11). Nu e interzicere; e fișierul-sursă rămas pe jumătate din urmă, iar un executant care citește doar profilul vede o paletă mai îngustă decât cea din `identitate_vizuala.md`.
- Câștigă: `03` (14.11) peste profil r.44–45 (`00` r.5); `identitate_vizuala.md` r.45 deja aliniat.
- Corectură propusă (text de aprobat, profil r.44–45): r.44 → «„naturală, curată, premium, dar să nu arate ca reclamă”; luminoasă la majoritatea rubricilor, cu direcția vizuală pe rubrică din `context/abordare-noua/03-directie-vizuala-pe-rubrici.md` (Andreea, 14.11.2026).» (se păstrează în rest excepția Studio.) r.45 → «Direcții (nu paletă obligatorie): „warm nude, powder pink, peach și terracotta” (06.10) și, după rubrică, negru antracit, ivory, gri rece (paleta de testat, Andreea 14.11.2026, `abordare-noua/03`; flexibilă, vezi `identitate_vizuala.md`).»

**7. r.46: trăsăturile ei scrise în trei locuri; prima propoziție mai veche decât `01` §7**
- Profil r.46: «**Imaginile AI cu fața ei rămân în strategie**; nu face tranziția completă la fotografii reale cu ea. … **Precizare (Andreea, 14.11.2026): trăsăturile ei rămân fidele și constante; compozițiile, unghiurile, machiajul, expresiile și scenele pot varia, iar unele postări pot fi exclusiv despre produs.**»
- `04` r.13 (textul ei, 14.11): același lucru; `identitate_vizuala.md` r.35 (regula 7): același lucru cu citatul; `CLAUDE.md` (secțiunea «Reguli de conținut», rândul «Trasaturile ei din poza de referinta raman fidele si constante»): aceeași regulă. `01` r.48 (14.11): «nu mai folosim aproape exclusiv același chip feminin generat AI. Introducem: fotografii reale cu produsele, swatch-uri, … fotografii personale».
- Rezultat: 1) aceeași precizare în 4 fișiere (profil, `identitate_vizuala.md`, `CLAUDE.md`, `04` ca sursă) = risc de divergență; locul unic nu e hotărât (`CLAUDE.md` tabelul «Loc unic» nu are rând pentru ea). 2) «Imaginile AI cu fața ei rămân în strategie; nu face tranziția completă» (06.10) nu contrazice `01` §7 («nu mai folosim aproape exclusiv»), dar un cititor îl poate citi ca «AI cu fața ei = regula»; `01` §7 și precizarea din 14.11 spun contrariul ca înclinare. Nu e conflict, e nuanță.
- Câștigă: `04` r.13 / `01` §7 (14.11) peste prima propoziție; între cele patru copii nu e diferență de sens.
- Corectură propusă (opțională, text de aprobat, profil r.46, începutul): «**Imaginile AI cu fața ei rămân în strategie ca instrument, nu ca regulă (Andreea, 14.11.2026, `abordare-noua/01` §7: nu mai folosim aproape exclusiv același chip);** nu face tranziția completă la fotografii reale cu ea.» Pentru dubluri: loc unic `identitate_vizuala.md` regula 7, iar profilul păstrează o trimitere scurtă (decizia ei, Grupa 4, pct. 3).

**8. §8 (r.48–56): amestecă formate, materiale și un tip; rubricile lipsesc din profil**
- Profil r.48 titlu «Formate și materiale de conținut»; r.49–55: «carusele foto …; poze individuale …; review-uri și note de produse; comparații …; calendare și box-uri; postări personale; **conținut educațional**»; r.56: «**Reels și Stories:** se propun în plan ca format (Andreea, 14.11.2026).»
- `00` r.7: «tipul de conținut (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și formatul (carusel, poză, reel) rămân axe separate; … Rubrica spune CE serie este postarea.» `02` r.6: cele 5 rubrici = «coloana vertebrală a contului». `content_strategy.md` r.21 (aplicat 17.11): «Subiectele din profil … rămân subiecte posibile; structura o dau rubricile.» `director_marketing.md` r.84: «rubricile sunt axa de structura». `preferinte.md` r.964: titlul §8 fusese schimbat din «Tipuri» în «Formate și materiale» (15.11).
- Rezultat: 1) profilul nu pomenește deloc rubricile, deși alte patru fișiere îl numesc sursa «formatelor și materialelor» și trimit la el; un executant care citește doar profilul nu vede structura în vigoare. 2) «conținut educațional» (r.55) e TIP, nu format; titlul «Formate și materiale» îl acoperă doar prin «materiale». 3) Ritmul, programul săptămânal și comentariile pe alte conturi (`01` §8, §9) nu sunt în profil; nu e conflict (ritmul e loc unic în `content_strategy.md` r.11; programul e exemplu, `preferinte.md` r.901).
- Câștigă: `00` r.7, `02`, `content_strategy.md` r.11 (ritm) și r.21 (mix).
- Corectură propusă (text de aprobat, rând nou după r.56): «- **Structura contului (Andreea, 14.11.2026):** cele 5 rubrici editoriale (`context/abordare-noua/02-rubrici-editoriale.md`). Lista de mai sus cuprinde subiecte, formate și tipuri posibile; rubrica spune ce serie este postarea, iar tipul (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și formatul sunt axe separate. Ritmul: `context/content_strategy.md`, „Ritm si mix de continut”.» Pentru r.55: eticherata «N7» (intern) se scoate: «(Andreea, 13.10)».

**9. r.60 (§9): copie lungă a regulii «ce se inventează» (al treilea loc), plus două lacune față de `01` r.64**
- Profil r.60: «experiențe sau rezultate inventate care **nu au fost aprobate de Andreea** … Precizare (Andreea, 06.10; actualizată 13.10): … PROPUSĂ … `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` … (Andreea, 21–22.10; excepție permanentă; domeniu și limite: `content_agent/REGULI-COMUNE.md`, sectiunea 1). Prețuri, produse, ce conține produsul, cifre, afirmații medicale și păreri ale altora nu se inventează deloc, nici cu aprobare. **Excepție (Andreea, 12.11, seria «Studio»):** … vezi `prompts/studio_campanie.md`.»
- `REGULI-COMUNE.md` r.8–10 (loc unic, «la orice diferență câștigă acest fișier») și §6 r.38 (Studio): același conținut, cu detaliile (acord pentru rezultatul altcuiva, citat real cu URL). Conținutul copiei din profil nu diferă ca sens de loc unic (verificat rând cu rând: ✓), dar `CLAUDE.md`, «Loc unic», spune că fișele «trimit» acolo cu o linie.
- Rezultat: 1) a treia scriere a aceleiași reguli, cu risc de divergență la orice modificare ulterioară (ex. la «Permise: rezultatul real al altcuiva» din RC r.10, care în profil lipsește). 2) Lacune față de `01` r.64 («nu transforma pagina într-un catalog de produse»; «nu considera că mai multe postări = mai multă creștere»): profilul zice că e sursa «ce nu se folosește», dar nu le are (cea de-a doua e în `content_strategy.md` r.11, r.132; prima nu o găsesc într-un fișier activ de reguli, doar în `01` r.64).
- Câștigă: `REGULI-COMUNE.md` §1 și §6 (loc unic) pentru conținutul regulii; `01` r.64 pentru ce a spus ea în 14.11.
- Corectură propusă (text de aprobat, profil r.60, a doua parte): «… o experiență sau recenzie nouă pe care nu a spus-o poate fi doar PROPUSĂ și intră în postare numai după aprobarea ei explicită, postare cu postare; prețuri, produse, ce conține produsul, cifre, afirmații medicale și păreri inventate ale altora nu se inventează deloc, nici cu aprobare (Andreea, 21–22.10; loc unic: `content_agent/REGULI-COMUNE.md`, secțiunea 1; seria «Studio» are excepție aprobată 12.11: `REGULI-COMUNE.md` §6, `prompts/studio_campanie.md`).» Pentru lacune, Grupa 4, pct. 2.

**10. r.3 și statutul profilului: aliniere la `CLAUDE.md` r.56 și la copiile din prompturi**
- Profil r.3: «**SURSĂ DE REFERINȚĂ pentru toți agenții … La conflict cu `brand.md`, `audience.md`, `content_strategy.md`, `identitate_vizuala.md`, `tone_of_voice.md` sau șabloanele din `prompts/`, câștigă acest profil; excepție: `context/abordare-noua/` (14.11.2026) câștigă și peste profil.**»
- `00` r.5: «1) ce spune Andreea acum (acest folder + `context/preferinte.md`, intrările din 14.11) › 2) profilul strategic …». `CLAUDE.md`, «Prioritate la conflict» (r.56): «Fata de profilul strategic: deciziile ei din 14.11 incoace (`abordare-noua/` si intrarile din 14.11 din `preferinte.md`) il bat; cele mai vechi de 14.11 NU.»
- Copii: `CLAUDE.md` r.54: «La conflict cu `brand.md`, `audience.md`, `content_strategy.md`, … profilul castiga.» (fără excepție în același rând; r.56 și r.135 o dau); `prompts/instagram_post_prompt.md` r.7, `instagram_photo_prompt.md` r.7, `instagram_carousel_prompt.md` r.7, `instagram_stories_prompt.md` r.7, `instagram_reels_prompt.md` r.8: «la conflict castiga profilul (aprobat 2026-10-06).» (fără excepție).
- Rezultat: profilul (r.3) numește doar `abordare-noua/`; deciziile ei din 14.11+ din `preferinte.md` (ex. paleta flexibilă, publicul, ritmul) câștigă și ele (`CLAUDE.md` r.56, `00` r.5). Cele cinci prompturi și `CLAUDE.md` r.54 repetă «câștigă profilul» fără excepție: un executant care citește doar prompt-ul ar da profilului prioritate peste ele. Nu e conflict nerezolvabil (r.56 și r.135 din `CLAUDE.md` îl rezolvă), dar copiile pot diverge.
- Câștigă: `CLAUDE.md` r.56 / `00` r.5 (locul unic al ordinii).
- Corectură propusă (text de aprobat): profil r.3 → «… câștigă acest profil; excepție: `context/abordare-noua/` și deciziile ei din 14.11 încoace din `context/preferinte.md` câștigă și peste profil (`CLAUDE.md`, „Prioritate la conflict”).» `CLAUDE.md` r.54, la sfârșitul rândului: «… profilul castiga, cu excepția `abordare-noua/` și a deciziilor ei din 14.11 încoace (vezi „Prioritate la conflict”).» Cele cinci prompturi, în loc de «la conflict castiga profilul (aprobat 2026-10-06)»: «ordinea la conflict: `CLAUDE.md`, „Prioritate la conflict”.» (prompturile sunt fișierele 21+ din registru; se tratează acolo sau în lotul de aplicare).

**11. r.32: ipoteza [H] a echipei într-un fișier «completat doar din răspunsurile Andreei»**
- Profil r.3: «Se completează **doar din răspunsurile Andreei** (cuvintele ei = sursa). Ce nu a spus rămâne `[DE CONFIRMAT]`.» Profil r.32: «Observat (nu motivul ei): toate sunt carusele cu poză reală de produs pe copertă … [H] la a treia, trimiterile mari față de comentarii sugerează un format care se trimite prietenelor; ipoteză, nu concluzie.»
- Rezultat: rândul e etichetat corect ([H], «nu motivul ei»), dar e opinia agentului într-un fișier care se declară făcut doar din cuvintele ei. Nu contrazice nicio regulă de conținut; contrazice declarația de la r.3. Același tip (r.36): numele conturilor de referință vin din «rezumate de căutare», dar ea le-a aprobat explicit (06.10, «Aprob tot»), deci r.36 e în regulă.
- Câștigă: r.3 (principiul fișierului), dar fără pagubă; decizia ei (Grupa 4, pct. 4).
- Corectură propusă (după decizie): fie rândul r.32 se mută/șterge, fie r.3 devine «… din răspunsurile Andreei; observațiile echipei sunt marcate [H]».

### Rânduri comparate fără nepotrivire (verificate ✓)
- r.5–12 (nișa «Makeup pe primul loc, skincare pe locul doi»; subiectele; skincare «tema secundară») ✓ `brand.md` r.7, `content_strategy.md` r.98, `audience.md` r.11; «postări personale, ocazional» ✓ `content_strategy.md` r.15 (Beauty Diaries), `02`.
- r.16 (ce caută publicul) ✓ `audience.md` r.12.
- r.19–20 (obiectiv general; etapa de creștere; fără colaborări presupuse) ✓ `brand.md` r.11–12 (PR = obiectiv pe termen lung), `01` r.6; `01` r.56 («colaborări cu micro-creatoare de beauty») e altă categorie decât «colaborări/PR de la branduri» și e în brief-ul neaprobat ca plan (`01` r.3) ✓ (nu se bat).
- r.21 (≥100 persoane unice, 3 luni) ✓ `director_marketing.md` r.48 (aceeași țintă). Orizont diferit de r.23 ✓ (vezi pct. 2).
- r.22 lista de cinci indicatori ✓ `01` r.55, `director_marketing.md` r.47, `director-marketing.md` r.38 (vezi pct. 3 doar pentru adnotare).
- r.23 ținte de testare 30 de zile: cifrele ✓ `01` r.59 (4.000–6.000; pondere; net pozitiv), alege doar 3 din 5 ținte din `01`; formularea «nu rezultate garantate» ✓ `01` r.58. Statut: `01` r.3 («Neaprobat ca plan; datele … nu sunt verificate în repo»); în `preferinte.md` nu există o intrare separată de aprobare pentru cele 4.000–6.000 (grep «4000/6000/4.000»: 0), dar sunt cuvintele ei (§10 din textul ei). Neclar doar ca statut, nu ca sens (Grupa 2).
- r.26–32 (postări preferate, capturi) ✓ `preferinte.md` r.371 (14.10, «da, scrie-le în profil»), nu sunt reguli; r.32 vezi pct. 11.
- r.35–36 (conturi de referință; fără cifre verificate) ✓ fișierul citat există (`Glob`: `content_agent/outputs/rapoarte/2026-10-06-conturi-referinta-ipoteze.md`); conținutul nu l-am citit (fișa interzice `outputs/`).
- r.39–41 (ton: sincer, «tu», 2–3 emoji) ✓ `tone_of_voice.md` r.13 («Maximum 2-3 emoji pe caption»); «plafon, nu obligație» ✓.
- r.44 excepția Studio ✓ `REGULI-COMUNE.md` §6, `studio_campanie.md` r.10, `identitate_vizuala.md` r.27, r.36.
- r.46 «fotografiile reale cu fața ei NU sunt interzise, doar nu obligatorii» ✓ `reguli_imagini.md` r.8.
- r.52 (X vs Y) ✓ `CLAUDE.md` «Reguli de conținut», pct. 6 (există); r.55 (educațional fără notele ei) ✓ `CLAUDE.md` pct. 2–3.
- r.56 (Reels și Stories se propun în plan) ✓ `REGULI-COMUNE.md` §2, `content_strategy.md` r.7, r.11, `preferinte.md` r.850.
- r.59 (reclamă, ton corporatist) ✓ `brand.md` r.37–39, `tone_of_voice.md` r.19–21; r.61 (doar pentru algoritm) ✓ `verificare.md` r.65 (trimite la «profil sec.9» ✓ secțiunea există); r.62 (before/after senzaționalist) ✓ `brand.md` r.38; r.63 (afirmații medicale interzise) ✓ `REGULI-COMUNE.md` r.10; r.64 ✓ `tone_of_voice.md` r.7.
- Trimiterile spre profil verificate ✓ (grep «profil §N»): §3 (`brand.md` r.11), §4 (`preferinte.md` r.371), §7 (`reguli_imagini.md` r.8, `identitate_vizuala.md` r.40, `studio_campanie.md` r.10), §8 (`CLAUDE.md` r.48, r.122, `agent-postare.md` r.54, `instagram_post_prompt.md` r.59), §9 (`verificare.md` r.65, `director_marketing.md` r.147, `director-marketing.md` r.106, `studio_campanie.md` r.10): toate secțiunile citate există și au conținutul la care se trimite. «`research.md` r.19 profil (`REGULI-COMUNE.md`, secțiunea 3)» ✓.
- Piloni, procente, Glow Diary, Threads, Canva, comentariu fixat, poza reală ca rezervă, «ilustrație AI», mix 80/20, «7 pe săptămână»: 0 apariții în profil ✓.
- Reguli imposibile: niciuna ✓. Pasul 0 (tip → surse): profilul nu definește Fișa de surse; r.52–55 sunt în acord cu `CLAUDE.md` pct. 2, 3, 6 ✓.
- `abordare-noua/05` (analiza de duminică) și `06` (Studio): profilul nu le acoperă; `06` r.14–17 (conflicte cu «să nu arate ca reclamă») e tratat în profil r.44, r.59 ✓.

### Grupa 2 — neconfirmate
- Dacă ținta de 3 luni (≥100 persoane unice, r.21) mai e activă alături de cele 30 de zile din `01` §10, sau a fost înlocuită: nicio intrare din 14.11+ nu o schimbă (`preferinte.md`, grep), nicio intrare nu o confirmă din nou.
- Dacă cele 4.000–6.000 vizualizări (profil r.23) sunt „aprobate” ca obiective: `01` r.3 spune neaprobat ca plan; nu am găsit decizie datată separată.
- Dacă `knowledge/poze/statistici/2026-11-14-instagram-insights.md` și rapoartele din `outputs/` (necitite) conțin cifre care să schimbe ceva din §3/§4.
- Dacă prompturile și fișele agenților mai repetă formulări din profil (ex. «Instagram feed», ținta de 100 persoane) altfel decât profilul: doar fragmente de grep.
- PP7 (TikTok video) ca întrebare deschisă în `preferinte.md` r.883/886 și rezolvat la r.888 («aprob PP7»): nu am citit r.888 și urmele; deci nu confirm dacă r.49 («carusele foto pentru TikTok și Instagram») e complet față de decizia TikTok video.

### Grupa 3 — ipoteze
- **«Indicatori de context» (pct. 4):** probabil adăugați de echipă în 14.11 din rapoartele directorului (vizualizările totale = context); nu am găsit în `preferinte.md` decizia care i-ar fi pus. Ipoteză, nu fapt.
- **§4 «Postări preferate» (r.28–32):** probabil rămâne ca arhivă de inspirație, fără efect de regulă; poate ea vrea să rămână doar cele trei postări, fără observațiile echipei.
- **Titlurile de secțiune «Formate și materiale» (r.48):** probabil rămân; o schimbare în «Subiecte, formate și tipuri» ar lămuri pct. 8, dar e preferință de cuvinte.
- **«Aprob tot» (06.10) ca statut al întregului fișier:** probabil statutul acoperă doar textul din 06.10, iar rândurile cu «Andreea, 13.10 / 14.10 / 14.11 / 21–22.10 / 12.11» au aprobarea lor în `preferinte.md`. Nu am găsit rând fără sursă datată în afara pct. 4 și pct. 11.

### Grupa 4 — decizii care aparțin Andreei
1. **Indicatorii de context (pct. 4):** rămân «vizualizările totale și retenția» (profil), «vizualizările totale și like-urile» (director) sau altceva? Și ținta de 3 luni (≥100 persoane unice) rămâne alături de țintele de 30 de zile?
2. **Lacune față de `01` r.64 (pct. 9):** se adaugă la «Ce nu vrea» «nu transforma pagina într-un catalog de produse» și «mai multe postări ≠ mai multă creștere», sau rămân doar în `01` și `content_strategy.md`?
3. **Trăsăturile ei (pct. 7):** profilul păstrează precizarea din 14.11 întreagă (4 locuri) sau doar o trimitere la `identitate_vizuala.md` regula 7? Și rândul r.46, prima propoziție, în varianta propusă?
4. **Observația [H] din r.32 (pct. 11):** rămâne, se mută sau se șterge?
5. **Texte de aprobat înainte de aplicare:** pct. 1, 2, 3, 5, 6, 8, 9, 10 în forma propusă; pct. 4, 7, 11 după deciziile 1, 3, 4.
6. **Secțiunea 10 (pct. 5):** o ștergem întreagă (recomandat) sau o păstrăm cu alt titlu?

## B. Ordinea de prioritate pe punct (`CLAUDE.md`, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `REGULI-COMUNE.md` §3, `preferinte.md` r.1000 | loc unic; precedent `audience.md` |
| 2 | `01` r.59 (30 de zile); r.21 rămâne pentru 3 luni | 14.11 bate 06.10 |
| 3 | `01` r.55; precedent `preferinte.md` r.1000 | adnotare istorică |
| 4 | neclar | nicio sursă a ei; decizia ei |
| 5 | r.21, r.26–32, r.35–36 | secțiune duplicat |
| 6 | `03` (14.11), `identitate_vizuala.md` r.45 | `00` r.5 |
| 7 | `04` r.13, `01` §7 | 14.11 |
| 8 | `00` r.7, `02`, `content_strategy.md` r.11, r.21 | 14.11 |
| 9 | `REGULI-COMUNE.md` §1, §6 (loc unic); `01` r.64 | loc unic; 14.11 |
| 10 | `CLAUDE.md` r.56, `00` r.5 | locul unic al ordinii |
| 11 | r.3 (principiul fișierului) | decizia ei |

## C. Fișiere citite

**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/context/instagram_brand_strategy_profile.md` r.1–69; cererea r.1–56; `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–45; `content_agent/context/abordare-noua/` `01` r.1–64, `02` r.1–49, `03` r.1–19, `04` r.1–13, `05` r.1–11, `06` r.1–18; `.claude/agents/auditor-reguli.md` r.1–86 (fișa mea); `content_agent/context/content_strategy.md` r.1–168; `content_agent/context/brand.md` r.1–67; `content_agent/context/audience.md` r.1–24; `content_agent/context/identitate_vizuala.md` r.1–74; `content_agent/context/tone_of_voice.md` r.1–100; `content_agent/context/reguli_imagini.md` r.1–65; `content_agent/audit/fisier-08-content-strategy.md` r.1–240 (precedent și format).
- `content_agent/CLAUDE.md`: primit integral în mesajul de pornire (nu l-am recitit cu `Read`).

**Parțial (intervale exacte):**
- `content_agent/context/preferinte.md`: r.794–801 și r.990–1034 (`Read`); fragmente de grep (r.55–59, r.119–123, r.163, r.181–183, r.194, r.233–245, r.267, r.335–371, r.391, r.401–441, r.490–495, r.650–678, r.742–760, r.787, r.796–805, r.826, r.847–850, r.883–886, r.904, r.964, r.982, r.1000, r.1027, r.1036). Restul necitit («la nevoie», `REGULI-COMUNE.md` §4).
- `content_agent/audit/fisier-15-audience.md`: r.1–40 (`Read`).
- `content_agent/prompts/studio_campanie.md`: r.8–11 (`Read`); în rest grep pe «profil».
- `content_agent/prompts/director_marketing.md`: r.40, r.47–51, r.66–67, r.84, r.147 (grep); `.claude/agents/director-marketing.md`: r.38, r.47, r.106 (grep).
- Grep pe «profil §N / profil sec.» și «profilul strategic» în `.claude/agents/*.md`, `content_agent/*.md`, `content_agent/context/*.md`, `content_agent/prompts/*.md` (rezultate: toate trimiterile verificate la pct. din secțiunea A și în «comparate fără nepotrivire»).
- `Glob`: `abordare-noua/`, `context/`, `.claude/agents/`, `audit/`, `outputs/rapoarte/2026-10-06-conturi-referinta-ipoteze.md` (existența).

**Necitite (motiv):** `orchestrator.md`, `unelte.md` (nu au legătură cu profilul în afara a ce e în `CLAUDE.md`), `verificare.md` (doar r.65 prin grep), `content_agent/prompts/` (în afara fragmentelor), toate fișele din `.claude/agents/` (în afara fragmentelor și a fișei mele), `context/limba_romana_beauty.md`, `plan_continut.md`, `hashtaguri.md`, `haine_folosite.md`, `STARE.md`, `knowledge/` (inclusiv `knowledge/curs/`, văzut doar prin grep la pct. 1), rapoartele din `audit/` în afara 08 și a primelor 40 de rânduri din 15, `outputs/` (interzis fișei: conținut făcut). Motiv: cererea e pe un singur fișier, comparat cu referințele numite în ea; lista obligatorie din fișa mea (tot `prompts/`, tot `.claude/agents/`, `orchestrator.md`, `verificare.md`, `unelte.md`, `limba_romana_beauty.md`) nu e citită integral. **Verificare incompletă; nu dau CURAT.** Declar completă doar comparația profilului cu `abordare-noua/` (00–06), GRESELI, `REGULI-COMUNE.md`, `CLAUDE.md`, `brand.md`, `audience.md`, `content_strategy.md`, `tone_of_voice.md`, `identitate_vizuala.md`, `reguli_imagini.md`. **NEVERIFICAT:** potrivirea cu prompturile și fișele agenților dincolo de grep (inclusiv existența altor copii ale formulărilor din profil); sursele datate din `preferinte.md` neparcurse; conținutul `outputs/rapoarte/2026-10-06-conturi-referinta-ipoteze.md`; `knowledge/`; r.888 din `preferinte.md` (PP7).

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ pct. 2 (r.21/r.67 vs r.23 și `01` r.59, același fișier); ✗ pct. 4 (r.23 «retenția» vs `director_marketing.md` r.47 «like-urile»; neclar); ✗ pct. 11 (r.3 vs r.32, declarație vs conținut); ✓ nicio pereche de reguli la fel de noi ale ei care se bat
- Reguli învechite: ✗ pct. 1 (r.15), pct. 3 (r.22), pct. 6 (r.44–45, paleta/lumina vs `03`), pct. 10 (r.3; «câștigă profilul» fără excepție în `CLAUDE.md` r.54 și 5 prompturi); ✓ Threads, Story oprit, Canva, comentariu fixat, poza reală ca rezervă, piloni/procente, Glow Diary, «ilustrație AI» = 0 apariții
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ pct. 5 (§10 repetă §3/§4/§5), pct. 7 (trăsăturile ei în 4 locuri), pct. 9 (regula «ce se inventează» în 3 locuri)
- Trimiteri rupte: ✓ niciuna (secțiunile profilului citate din alte fișiere există; `outputs/rapoarte/2026-10-06-conturi-referinta-ipoteze.md` există; `CLAUDE.md` pct. 6 există)
- Reguli imposibile: ✓ niciuna
- Sursă și statut: ✓ r.15, r.22, r.46, r.56 au Andreea + dată + intrare în `preferinte.md`; ✗ r.23 «Indicatori de context» fără sursă; ✗ r.23 țintele 30 de zile fără intrare de aprobare separată (cuvintele ei în `01` §10, neaprobat ca plan); ✗ r.32 [H] într-un fișier «doar din răspunsurile ei»
- Modificare propusă înainte de aplicare: nu se aplică (nu am primit una)
- Aceeași sarcină, instrucțiuni diferite: ✗ pct. 4 (indicatorii de context, profil vs director); ✗ pct. 10 (ordinea la conflict: profil r.3 / `CLAUDE.md` r.54 / prompturi vs `CLAUDE.md` r.56)
- Conflict important marcat BLOCANT: ✓ niciun conflict nerezolvabil în siguranță; 0 BLOCANT
- Pasul 0 (tip → surse): ✓ nu se bate cu `CLAUDE.md` pct. 1–7 (profil r.52, r.55)
- Aliniere la `abordare-noua/` (00–06): ✓ public, indicatori 1–5, Reels/Stories în plan, trăsăturile ei, Studio; ✗ pct. 2, 6, 8 (rubrici lipsă din profil), 10
- Puncte deschise din cerere: ✓ tratate (r.15 → 1; r.22–23 → 3–4; §8 → 8; §7 → 6–7; §9 → 9; §10 → 5; «profilul … are prioritate» → 10; piloni, procente, «Glow Diary» → 0 apariții)
- Evidența fișierelor și cele patru grupe: ✓ (C; Grupele 1–4)
- Fiecare constatare are citatele, fișier:rând, regula care câștigă și corectura: ✓ (pct. 4, 7, 11 doar după decizie)
- Nu am modificat reguli; nu am atins `outputs/` (doar `Glob` pe existența unui fișier); am scris doar în `content_agent/audit/`: ✓
- «Dezvoltarea observațiilor» (`REGULI-COMUNE.md` §1): nu se aplică fișei mele

## E. Pentru orchestrator
CONFLICTE, **0 BLOCANT**. 11 puncte. Verificare incompletă (completă doar pentru comparația cu fișierele numite la C); NEVERIFICAT restul.

- **De aplicat după aprobarea textului exact (fără întrebare de fond, doar sursă clară):** pct. 1 (r.15), 3 (r.22), 5 (ștergerea §10, precedentul `audience.md`), 10 (r.3 + `CLAUDE.md` r.54 + cele 5 prompturi).
- **Cer decizia ei (Grupa 4):** pct. 4, 7, 9 (lacune), 11; pct. 2, 6, 8 au text propus de aprobat.
- **Găsite în trecere, în afara fișierului 13 (de confirmat la fișierele lor):** `CLAUDE.md` r.54 și `prompts/instagram_{post,photo,carousel,stories,reels}_prompt.md` r.7–8 (ordinea la conflict, pct. 10); `prompts/director_marketing.md` r.47 vs profil r.23 (pct. 4); `knowledge/curs/prompt_hookuri.md` r.28 («fără limită de țară sau de vârstă»; material de curs).
- După aplicare: grep pe tot repo-ul (în afara `outputs/`) pe «înlocuiește «fără limită», «înlocuiește lista din 06.10», «Neclar / de completat», «la conflict castiga profilul», «Nicio țintă pentru urmăritori»; apoi rulez pe lotul atins.
