# Audit reguli COMPLET (toate fișierele de reguli), 15.11.2026

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-15-1500-auditor-reguli-complet.md` (cererea Andreei: «Vreau curățenie la abordare», «Eu nu înțeleg nimic. Dacă îți spun că totul să se alinieze la noua abordare. De ce nu se face acest lucru?», «Eu aș scoate tot ce contrazice abordarea nouă», «A. Dar aș vrea să caute o dată pe toate») și cererea ei inițială `content_agent/audit/00-cererea-andreei-full-project-audit.md` (citită integral). Domeniul: TOATE fișierele de reguli, fără `outputs/`. N-am modificat nicio regulă, n-am atins `outputs/` (doar `Glob` pentru existența fișierelor citate) și n-am rulat git (fișa îl interzice). Rapoartele anterioare nu sunt suprascrise.

## VERDICT: CONFLICTE (0 BLOCANT) — VERIFICARE PARȚIAL INCOMPLETĂ

- **Niciun BLOCANT.** Fiecare punct de mai jos are un câștigător clar (decizie datată a Andreei sau locul unic) sau e o decizie care îi aparține ei (Grupa 4) și nu oprește niciun flux în curs.
- **Răspuns scurt la «De ce nu se face?»:** cele 9 puncte din raportul de azi-dimineață (`2026-11-15-audit-reguli-lot-2.md`) sunt aplicate (secțiunea B). Căutarea mecanică pe cele 6 formulări cerute dă rezultat curat pe 5 din 6; a șasea («plan nou») mai are o rămășiță mică (pct. 5). Ce a rămas sunt altfel de probleme decât rămășițele din rapoartele de până acum: (a) cuvinte cu două sensuri («tip», «stories»), (b) un rol fără titular cât timp planul e pe pauză (rubrica unei postări), (c) dubluri ale aceluiași text în 2–3 locuri, (d) trei lucruri pe care numai ea le poate decide.
- **NEVERIFICAT:** (a) că textele aplicate sunt identice cu cele aprobate în conversație (fără git și fără conversație); (b) coloana «Rubrica / unghi» din `outputs/log.md` (`outputs/` exclus); (c) `context/preferinte.md` r.1–795 (citit doar la nevoie: r.796–940 + grep + r.466–470); (d) `STARE.md` r.61–189 (nu e pe lista fișei; citit r.1–60 + grep); (e) `knowledge/` (în afară de câteva rânduri din 3 fișiere și `Glob` pentru existență); (f) dacă lista de fișiere de reguli din domeniu e completă.

## Forma cerută de Andreea (PĂSTRĂM / CORECTĂM / ARHIVĂM / ELIMINĂM)
- **PĂSTRĂM:** tot ce e aliniat și verificat în secțiunea B + secțiunea D (✓); textul ei din `abordare-noua/01–05` (nemodificat).
- **CORECTĂM** (formulare de ajustat, text exact de aprobat de ea): pct. 1, 2, 4, 5, 7 (partea cu `limba_romana_beauty.md`), 9, 10, 14, 16, 17.
- **ELIMINĂM** (dublură, un singur loc): pct. 6, 7 (copiile).
- **ARHIVĂM / MUTĂM** (doar cu aprobarea ei, nu se șterge nimic): pct. 15.
- **DECIDE ANDREEA:** pct. 3, 8, 11, 12, 13 + hashtag-uri (Grupa 4).
- Nu s-a găsit nicio regulă care să mai ceară ceva din «vechea abordare» (piloni, 80/20, 7 pe săptămână, Threads, comentariu fixat, avatar/voiceover, Canva, «categoria din», «tip = creștere/brand», «Stories nu marchează itemi»). Grep pe fișierele active: apariții doar ca istoric (`preferinte.md`, `plan_continut.md` corp istoric, `STARE.md` istoric) sau ca interdicție curentă.

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. Rutarea «stories» din `CLAUDE.md` rădăcină nu are excepția «Beauty Stories»**
- A: `/CLAUDE.md` r.27: «… "stories"/"story" → Agent 5». Nicio excepție.
- B: `content_agent/CLAUDE.md` r.35–38 («Rutare — obligatoriu»): «cuvantul „Beauty Stories”, cu majuscule, e rubrica 01, nu o cerere de Stories»; `00-CITESTE-ma.md` r.9 (nume exacte ale rubricilor); preferinte 14.11 («„Beauty Stories” (rubrica 01) nu e cerere de Stories»).
- Câștigă: `content_agent/CLAUDE.md` r.38 (loc unic pentru rutare; `CLAUDE.md` rădăcină trimite acolo, r.31–32). Riscul concret: o cerere «postare Beauty Stories» citită după rădăcină ajunge la `agent-stories`.
- Corectură propusă (CORECTĂM), `/CLAUDE.md` r.27: după `"stories"/"story" → Agent 5` se adaugă «(nu și „Beauty Stories”, rubrica 01: vezi `content_agent/CLAUDE.md`, «Rutare»)».

**2. «Tip» are încă două sensuri: format și tip de conținut (denumiri diferite pentru același concept)**
- `00-CITESTE-ma.md` r.7: «tipul de conținut (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și formatul (carusel, poză, reel) rămân axe separate». Dar «tip» = FORMAT în: `content_agent/CLAUDE.md` r.25 («Cinci tipuri de continut» = poză, postare, reel, carusel, stories); instrucțiunile pentru rândul de log: `instagram_photo_prompt.md` r.138 («tip: poza»), `instagram_post_prompt.md` r.107, `instagram_reels_prompt.md` r.95, `instagram_carousel_prompt.md` r.156 («tip: carusel»), `instagram_stories_prompt.md` r.109 («tip: stories»), `agent-reels.md` r.85, `agent-stories.md` r.92; «coloana „Tip” = stories»: `instagram_stories_prompt.md` r.36, `agent-stories.md` r.19; `instagram_brand_strategy_profile.md` r.48 («8. Tipuri de conținut» = carusele, poze, review-uri, comparații…, un amestec de formate și materiale); `director_marketing.md` r.83 («tipuri de continut» din profil).
- Câștigă: `00-CITESTE-ma.md` r.7 + preferinte 15.11 (SS1–SS5: «Tip» = tipul de conținut). Aceeași operație care a rezolvat «tip = creștere/brand» (acum «scop») lipsește pentru «tip = format».
- Corectură propusă (CORECTĂM, fișierele de mai sus): în instrucțiunile pentru log «tip: carusel» → «format: carusel»; `CLAUDE.md` r.25 «Cinci tipuri de continut» → «Cinci formate»; profil §8 titlul → «Formate și materiale» (cu aprobarea ei, profilul fiind fișier aprobat). NEVERIFICAT: cum se numește coloana din `outputs/log.md` (`outputs/` exclus); dacă se numește «Tip», se redenumește odată cu instrucțiunile.

**3. Rubrica unei postări nu are titular cât timp planul e pe pauză**
- `orchestrator.md` r.27: rândul din log cere «rubrica în coloana „Rubrica / unghi”». `director-marketing.md` r.25: «Tu atribui rubrica, formatul și tipul fiecărui item, în plan și în brief». `orchestrator.md` r.9 (Limite de rol, pct. 3): orchestratorul nu face analiză specializată. `CLAUDE.md` r.58: pauza = «fără brief-uri … din plan»; `agent-carusel.md` r.35 / `agent-postare.md` r.37 etc.: în pauză, «doar ideea ei sau brieful». Executanții nu citesc `02-rubrici-editoriale.md` (doar `00-CITESTE-ma.md`, care are numele, nu definițiile; `02` e pe lista directorului, `director-marketing.md` r.66). Fără brief nu există rubrică atribuită, iar cine scrie rubrica în log nu e numit.
- Ordine de prioritate: nu se aplică (lipsă de responsabilitate, nu contradicție). Nu aleg.
- Propunere (text exact, de aprobat): decizia îi aparține Andreei (Grupa 4, pct. 4).

**4. Banner din `instagram_post_prompt.md` rămas pe regula veche a întrebării**
- A: `instagram_post_prompt.md` r.12–13: «întrebarea + fraza de trimitere doar la postarea cu o poza / caption lung; la caption de o frază nu mai sunt obligatorii».
- B: `tone_of_voice.md` r.39: «nu există un loc obligatoriu pentru întrebare. Unde stă … alege directorul de marketing la brief»; fraza de trimitere «OPȚIONALĂ peste tot»; `instagram_post_prompt.md` r.58 (aceeași fișă): «O intrebare, DOAR daca brief-ul o pune in caption».
- Câștigă: `tone_of_voice.md` r.39 (locul unic, 14.11). Corectură (CORECTĂM), `instagram_post_prompt.md` r.12–13: se scoate paranteza «întrebarea + fraza … nu mai sunt obligatorii» și rămâne «— vezi `tone_of_voice.md`, „Caption IG”».

**5. «Plan nou» fără «la cererea ei» în 4 prompturi (rămășița celei de-a șasea formulări căutate)**
- A: `instagram_photo_prompt.md` r.30–31, `instagram_post_prompt.md` r.43–44, `instagram_reels_prompt.md` r.30–31, `instagram_carousel_prompt.md` r.38–39: «Daca nu exista plan aprobat (doar draft) sau s-a epuizat, ii propui un plan nou inainte sa continui».
- B: `CLAUDE.md` (content_agent) r.58 și r.61 («ii propui un plan nou la cererea ei (nu continui pe cont propriu)»); `content_strategy.md` r.40 («cat timp planul e pe pauza, doar la cererea ei»); fișele agenților au clauza («cât timp planul e pe pauză, doar ideea ei sau brieful»).
- Câștigă: `CLAUDE.md` r.61 + preferinte 14.11 (T1–T3), 15.11 (XX). Corectură (CORECTĂM): în cele 4 prompturi, după «ii propui un plan nou» se adaugă «(la cererea ei; în pauză, nu)».
- Notă: restul căutării mecanice: `urmatorul item` — toate aparițiile au clauza pauzei; `categoria din` — 0; `tipul (creștere` — 0; `Ordinea citirii (26.10` — 0; `Stories doar daca` — toate spun «itemul din plan sau Andreea le cere» (în acord cu `CLAUDE.md` r.19).

**6. «Loc unic» pentru platforme apare de două ori în aceeași tabelă (și textul e copiat în 2 locuri)**
- A: `content_agent/CLAUDE.md` r.110: «Platforme (doar TikTok + Instagram feed) | `CLAUDE.md` (sectiunea „Ce faci”)». B: `content_agent/CLAUDE.md` r.115: «Ce se inventează / platforme / public / citire integrală … | `REGULI-COMUNE.md`; fișele … și `CLAUDE.md` doar trimit acolo». Textul regulii e scris întreg și în `CLAUDE.md` r.19 și în `REGULI-COMUNE.md` r.17–18.
- Câștigă: `REGULI-COMUNE.md` §2 (rândul 115 e mai nou, 22.10, și acoperă și fișele). Corectură (ELIMINĂM dublura): rândul 110 se șterge din tabelă; `CLAUDE.md` r.19 devine trimitere la `REGULI-COMUNE.md` §2 (sau se păstrează în ambele, dar fără rând «loc unic» dublu).

**7. Aceleași texte scrise întreg în mai multe locuri, fără rând în «Loc unic» sau cu loc unic nerespectat**
- «Dezvoltarea observațiilor»: tabela `CLAUDE.md` r.112 spune loc unic `REGULI-COMUNE.md` §1 (limitele: GRESELI 16). Cele 3 limite sunt scrise întreg în: `GRESELI` r.22 (regula 16), `REGULI-COMUNE.md` r.6, `limba_romana_beauty.md` r.47–50. Preferinte 14.11 (AA0–AA5) a înlocuit copiile din `tone_of_voice.md`, `verificare.md` și prompturi, dar nu și pe cele din `limba_romana_beauty.md` și `REGULI-COMUNE.md` §1. Câștigă locul unic. Corectură (ELIMINĂM): `limba_romana_beauty.md` r.47–50 → trimitere la `GRESELI` 16 / `REGULI-COMUNE.md` §1 (păstrând exemplele concrete, r.56–77, care nu sunt dublură).
- Cele 11 puncte de copywriting: copiate integral în `verificare.md` r.84–163 și în `auditor-copywriting.md` r.83–159 (intenționat, 22.10), dar `CLAUDE.md` «Loc unic» nu are rând pentru ele; la o diferență nu e scris care câștigă. Corectură (CORECTĂM): un rând în tabela «Loc unic»: «Cele 11 puncte de copywriting | `verificare.md` §3b; `auditor-copywriting.md` e copie».
- Ordinea de prioritate: copiată întreagă și în `verificator-imagini.md` r.32 (vezi pct. 10).

**8. Regulă fără sursă și în tensiune cu lista «Cuvinte de evitat»**
- A: `auditor-copywriting.md` r.166: «Reguli de decizie ale Andreei (nu le marchezi): titlurile-etichetă cu un substantiv urmate de explicație («SPF-ul.», «Primerul.», «Sebumul.») sunt acceptate». Fără dată și fără sursă; în `preferinte.md` apare doar «Sebumul» ca text de slide aprobat (r.469), nu ca regulă.
- B: `limba_romana_beauty.md` r.81 și r.17 (4c a): «Titluri-notiță și adjective substantivate („De la fluid la gros.”, „Baza.”): titlul trebuie să fie frază/sintagmă completă» (Andreea, 22.10); `auditor-copywriting.md` r.31 (aplică lista).
- Câștigă: neclar (două reguli ale ei, nedatate cea dintâi). Nu aleg. Marcat în Grupa 4, pct. 5 (nu BLOCANT: nu blochează nimic acum, dar un agent poate aplica fie una, fie cealaltă pe același titlu, ex. «Primerul.» vs «Baza.»).

**9. Retușul și tăierea panoramei de către orchestrator nu sunt acoperite de «materiale derivate»**
- A: `unelte.md` r.11 și r.13, `reguli_imagini.md` r.37, `orchestrator.md` r.52: orchestratorul retușează litera (PIL) și taie panorama; originalul rămâne «lângă imagine».
- B: `orchestrator.md` r.8 (Limite de rol, pct. 2) definește materialul derivat permis ca «decupaje, ecrane, marcaje» cu sufixul `.derivat` și rând în jurnalul delegărilor; r.12 (excepții de la «nicio modificare fără aprobare») nu numește imaginile retușate sau tăiate; r.34 «nu execută sarcini specializate».
- Câștigă: deciziile Andreei din 18–22.10 (retuș) și 12.11 (panoramă), care atribuie explicit pasul orchestratorului; lipsește doar legătura cu pct. 2 din Limite de rol (sufix, jurnal). Corectură (CORECTĂM, `orchestrator.md` r.8): «decupaje, ecrane, marcaje, retușul de o literă și tăierea panoramei (cu originalul păstrat; unelte.md)».

**10. Ordinea de prioritate e scrisă în patru feluri; două se contrazic asupra profilului**
- A: `content_agent/CLAUDE.md` r.56: preferința «recentă» din `preferinte.md` «NU bate profilul strategic» (N8, 13.10); lanțul: Andreea acum › profil › reguli_imagini › CLAUDE.md › preferinte. B: `00-CITESTE-ma.md` r.5: «1) ce spune Andreea acum (acest folder + `context/preferinte.md`, intrările din 14.11) › 2) profilul strategic». Copie întreagă a lanțului în `verificator-imagini.md` r.32; `REGULI-COMUNE.md` r.3 și profil r.3 trimit la `CLAUDE.md`.
- Câștigă: `00-CITESTE-ma.md` r.5 (Andreea 14.11, mai nou; `CLAUDE.md` r.56 însuși dă întâietate lui «ce spune Andreea acum»). Efect practic mic acum (profilul a fost aliniat), dar regula e contradictorie ca text.
- Corectură (CORECTĂM): `CLAUDE.md` r.56, în primul rang: «(inclusiv `context/abordare-noua/` și intrările din 14.11 din `preferinte.md`)»; `verificator-imagini.md` r.32: lanțul copiat → «vezi `CLAUDE.md`, „Prioritate la conflict”».

**11. «Andreea nu face poze noi» e infirmat de un fapt (swatch, 15.11) și se bate cu 01 §7**
- `reguli_imagini.md` r.11: «Andreea nu face poze noi și nu scoate fotografii „pentru postare”. Pozele ei reale de produse … servesc doar ca referință»; `unelte.md` r.14: «poza reala cu produse nu se posteaza»; preferinte 14.11 (r.802): «Andreea nu face poze noi». Față de: `abordare-noua/01-strategie-de-crestere.md` r.48 (§7): «Introducem: fotografii reale cu produsele, swatch-uri, texturi, aplicarea produselor …»; preferinte 15.11 (r.879): «Am făcut primul swatch în magazin».
- Câștigă: pentru fotografiile din 01, decizia 14.11 (r.802: se acoperă cu imagini generate); pentru faptul nou (swatch real) nu există decizie. Este întrebarea 3 din raportul de azi-dimineață, rămasă la director (preferinte r.925), deci rămâne text care afirmă un fapt depășit. Nu e BLOCANT (nicio postare cu poză reală nu e în lucru). Vezi Grupa 4, pct. 1.

**12. Cotă de format fixă vs «fără procente fixe»**
- A: `content_strategy.md` r.14: «Postare cu O POZA + câteva fraze: cel puțin 1 pe săptămână (regulă Andreea, 2026-10-01)»; `director-marketing.md` r.52 (regula 24): «cel puțin o postare cu O poză + câteva fraze pe săptămână». B: `content_strategy.md` r.22: «formatul se alege per item, fără procente fixe (Andreea, 14.11.2026)»; preferinte 15.11 (r.903–904): procentele din 01 «nu sunt obligatorii. Directorul decide». O cotă minimă nu e un procent, dar limitează aceeași alegere. Vezi Grupa 4, pct. 2.

**13. Pornirea unui item Studio cât timp planul e pe pauză**
- A: `orchestrator.md` r.46: «Un item Studio se pornește când e în planul aprobat de Andreea»; `studio_campanie.md` r.73 la fel. B: `content_agent/CLAUDE.md` r.58: pauza = «se face doar ce cere ea explicit»; r.35 (Rutare): «seria Studio»/«campanie creativă» sunt cuvinte de rutare. Regulile nu spun ce se întâmplă dacă ea cere explicit Studio fără item în plan (Studio 1 Dr. PAWPAW a fost cerut explicit: `STARE.md` r.9). Lacună, nu contradicție. Vezi Grupa 4, pct. 3.

**14. Trimitere imprecisă la «blocul de fidelitate»**
- `agent-reels.md` r.31 și r.43, `instagram_reels_prompt.md` r.47, `agent-poza.md` r.54, `agent-postare.md` r.53, `agent-stories.md` r.48 trimit la «blocul de fidelitate din `reguli_imagini.md` §5b». §5b (r.51–53) nu conține blocul; spune că se folosește «blocul de fidelitate din `identitate_vizuala.md`». Textul blocului: `identitate_vizuala.md` r.72–76. Corectură (CORECTĂM): trimiterea directă la `identitate_vizuala.md` (bloc de fidelitate) în cele 6 locuri. Impact mic (trimiterea merge în două salturi).

**15. Textul ei de proces, ținut la `knowledge/examples/` (contra regulii din 14.11)**
- A: `studio_campanie.md` r.3 citează ca «Brief original» `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md` (există). B: `/CLAUDE.md` r.10: «`knowledge/examples/` = doar EXEMPLE … Ce spune sau decide Andreea (strategie, rubrici, direcție vizuală, procese, texte scrise de ea) NU merge acolo». Fișierul e din 12.11 (înainte de regula din 14.11). Câștigă `/CLAUDE.md` r.10. Corectură (ARHIVĂM/MUTĂM, doar cu aprobarea ei, nimic nu se șterge): se propune mutarea în `content_agent/context/abordare-noua/` sau lângă `prompts/studio_campanie.md`, cu actualizarea trimiterii din r.3. `knowledge/examples/2026-11-14-hook-uri-primele-2-secunde.md` e etichetat «idee/inspirație [H]», deci rămâne la locul lui.
- Mic, același loc: `/CLAUDE.md` r.9 enumeră `knowledge/examples/` printre locurile unde se salvează «tot ce-ți dă Andreea (… decizii)», iar r.10 spune că deciziile nu merg acolo. Corectură: din r.9 se scoate «decizii» din lista care include `examples/`, sau r.9 trimite la r.10.

**16. `STARE.md` e rămas în urmă față de regulile și fapte de azi**
- `STARE.md` r.3: «Starea la zi, 14.11.2026»; r.19: «Auditorul NU a rulat pe lot»; r.22: «Dacă pornim `auditor-reguli` pe lot». Față de: `delegari/jurnal-delegari.md` rândurile 13–16 (lot aliniere și lot 2, rulate 14–15.11) și `preferinte.md` r.879–940 (15.11). Regula: `/CLAUDE.md` r.11 («La sfârșitul fiecărui bloc de lucru actualizezi `STARE.md`»); `orchestrator.md` r.12 (a) îl permite fără aprobare. Corectură (CORECTĂM, evidență): `STARE.md` secțiunea de sus se aduce la 15.11 (auditor rulat de 2 ori, 9 + 9 puncte aplicate, swatch Rhode, ce așteaptă de la ea).

**17. Mici divergențe de formulare (fără efect acum)**
- `director_marketing.md` r.3 și cele 4 bannere «PASUL 0» din prompturi enumeră tipurile «EXPERIENȚĂ / EDUCAȚIONAL / MIXT»; `CLAUDE.md` («Selecția informațiilor», pct. 7) și `director_marketing.md` r.123 adaugă STUDIO. Corect pentru executanții fluxului obișnuit; pentru director (r.3) lista e incompletă. Corectură: «(+ STUDIO la slotul Studio)» în `director_marketing.md` r.3.
- `studio_campanie.md` r.46: caption «în limitele de acolo (propoziții, max 2–3 emoji, max 5 hashtag-uri)» vs `tone_of_voice.md` r.35 (carusel cu text pe imagini = o singură frază). Studio e carusel cu text; auditorul judecă după `TIP:`/`tone_of_voice.md` (`auditor-copywriting.md` r.169), deci nu se bat în practică. Corectură: «propoziții» → «lungimea din `tone_of_voice.md`, „Caption IG”» în `studio_campanie.md` r.46.
- `haine_folosite.md` r.43–44: lista de culori nefolosite «nu se mai ține» (toate luate); regula «nu repeta articol ȘI culoare» devine tot mai greu de respectat (38 de rânduri). Observație pentru viitor, nu defect acum.

### Grupa 2 — neconfirmate
- Coloana «Rubrica / unghi» și denumirea coloanei de format din `outputs/log.md` (`outputs/` exclus).
- Dacă textele aplicate = textele aprobate (fără git; jurnalul `preferinte.md` r.861–940 le descrie, nu le reproduce).
- Hashtag-uri: `instagram_post_prompt.md` r.59 și `agent-postare.md` r.15 («fără hashtag-uri generice uriașe») vs seturile date de ea la `hashtaguri.md` (r.6–15: #BeautyReviews, #LuxuryBeauty, #BeautyCommunity; 14.10, «alegeri de pornire»). Neconfirmat dacă seturile ei sunt excepție de la regula veche; nu am găsit în `preferinte.md` (r.796–940 + grep) o decizie care să o spună.
- `STARE.md` r.61–189 și `preferinte.md` r.1–795 pot conține reguli vechi; verificate doar prin grep (termenii căutați: pilon, 80/20, ElevenLabs, avatar, voiceover, Canva, Threads, «Tip», «categoria din»: aparițiile active sunt istoric sau interdicții curente).

### Grupa 3 — ipoteze
- Rămășițele de la pct. 1, 2, 4, 5 vin din aplicarea pe liste de fișiere alese, fără trecere cu grep pe toate formulările (aceeași cauză ca în raportul de azi-dimineață). Pentru lotul următor, formulările de căutat mecanic: `tip:`/`Tip` (format), `plan nou`, `la cererea ei`, `reguli_imagini.md` §5b (bloc de fidelitate), `Platforme`, `loc unic`.
- Copia lui `/CLAUDE.md` încărcată în contextul acestei sesiuni (cu `00-CITESTE-ma.md` înaintea lui `GRESELI`) era mai veche decât fișierul de pe disc (`/CLAUDE.md` r.8: `GRESELI` primul, aliniat cu preferinte 15.11 YY). Probabil context încărcat înainte de modificarea din 15.11; fișierul de pe disc e corect.
- `01-strategie-de-crestere.md` r.3 («Neaprobat ca plan; nu schimbă `plan_continut.md`») și `00-CITESTE-ma.md` r.3 («direcția în vigoare») par să vorbească despre lucruri diferite (planul vs strategia), nu să se bată. Nu e nevoie de text nou.

### Grupa 4 — decizii care aparțin Andreei
1. **Poze reale cu produse/swatch** (pct. 11): poza de swatch făcută de ea (Rhode, nuanțe amestecate) poate fi și postată, sau rămâne doar referință? Și, dacă da, se șterge din `reguli_imagini.md` r.11 «Andreea nu face poze noi»? (Directorul a primit ideea la decizie, 15.11; textul regulii rămâne deocamdată un fapt depășit.)
2. **Cota «cel puțin o postare cu O poză pe săptămână»** (pct. 12): rămâne (regulă din 01.10) sau o înlocuiește «formatul îl alege directorul, fără procente fixe»?
3. **Studio cât timp planul e pe pauză** (pct. 13): poate porni la cererea ei explicită («seria Studio») fără item în plan, sau doar din plan aprobat?
4. **Rubrica unei postări fără brief** (pct. 3): cine o atribuie când nu există plan/brief (directorul, la cerere; executantul, propusă în Fișa de surse; sau nu se trece)? Aceeași întrebare pentru coloana din log.
5. **Titluri-etichetă** (pct. 8): «SPF-ul.», «Primerul.» sunt acceptate (`auditor-copywriting.md` r.166) sau se aplică «titlurile trebuie să fie frază/sintagmă completă» (`limba_romana_beauty.md` r.81)?
6. **Brief-ul Studio din `knowledge/examples/`** (pct. 15): îl muți (unde) sau rămâne unde e?
7. **Hashtag-uri** (Grupa 2): seturile ei din `hashtaguri.md` (generice) sau regula «specifice temei»?

## B. Statut față de raportul anterior (`2026-11-15-audit-reguli-lot-2.md`) și cel dinaintea lui (`2026-11-14-audit-reguli-lot-aliniere.md`)

| # (lot 2) | Punct | Statut | Verificat în |
|---|---|---|---|
| 1 | `identitate_vizuala.md` r.60 / `instagram_carousel_prompt.md` r.98 «produs fără poză»; condiția «din planul 16–22.11» | REZOLVAT | `identitate_vizuala.md` r.60 și r.68 consistente; `instagram_carousel_prompt.md` r.97–98 cu cele două cazuri; `reguli_imagini.md` r.53 și `CLAUDE.md` r.121 fără condiția de dată |
| 2 | Pauza planului în «Pasul următor», «Ideea de conținut», `agent-reels.md`, `content_strategy.md` r.40 | REZOLVAT (cu o rămășiță: pct. 5 de azi) | photo r.141/143, post r.111–114, reels r.99–102, stories r.114–115, carousel r.164, `agent-reels.md` r.20/26/38, `content_strategy.md` r.40 |
| 3 | `00-CITESTE-ma.md` în bannere, README, `/CLAUDE.md`; poziția lui `orchestrator.md` | REZOLVAT | bannere r.4–5 în 5 prompturi; `prompts/README.md` r.3; `/CLAUDE.md` r.8; `content_agent/CLAUDE.md` r.7 |
| 4 | «Tip» vs «scop» (creștere/brand) | REZOLVAT; NOU: «tip» = format (pct. 2 de azi) | `director_marketing.md` r.52, r.105 («Scop»); `director-marketing.md` r.38; `content_strategy.md` r.129 |
| 5a/5b | `orchestrator.md` r.24 (poza lipsă) și r.20 (mesajul către ea) | REZOLVAT | `orchestrator.md` r.20, r.24 |
| 6 | `profilul_meu.md` bio și prețuri | REZOLVAT | `profilul_meu.md` r.14, r.64 (grep) |
| 7 | `plan_continut.md` banner vs corp «reguli permanente» | REZOLVAT | `plan_continut.md` r.1 numește ce rămâne activ (personale Sa/Du, niciodată două la rând); r.9 și r.94 marcate istoric |
| 8 | Rubrică vs categorie în instrucțiunile pentru log | REZOLVAT în instrucțiuni; NEVERIFICAT coloana din log | photo r.138, post r.107, reels r.95, carousel r.156, stories r.109, `agent-reels.md` r.85, `agent-stories.md` r.92; `content_strategy.md` r.69 |
| 9 | Divergențe mici (photo r.141, profil r.3, RC r.38, `agent-reels.md` regulile duble, `haine_folosite.md`) | REZOLVAT | photo r.141; profil r.3; `REGULI-COMUNE.md` r.38; `agent-reels.md` regulile 1–18; `haine_folosite.md` r.40–41 în tabel |
| G4/1 | «Maxim o zi liberă» | REZOLVAT de ea (15.11: scoasă) | `plan_continut.md` r.1; `content_strategy.md` r.11 |
| G4/2 | O singură ordine de citire | REZOLVAT (GRESELI primul) | `/CLAUDE.md` r.8; `content_agent/CLAUDE.md` r.7 |
| G4/3 | Swatch real: doar referință sau și postat | NEREZOLVAT (rămâne la director; textul vechi încă afirmă contrariul) | pct. 11 de azi |
| G4/4 | Condiția «din planul 16–22.11» | REZOLVAT (scoasă) | `reguli_imagini.md` r.53 |

Din raportul `2026-11-14-audit-reguli-lot-aliniere.md`: punctele 1 (BLOCANT poza lipsă), 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 sunt toate REZOLVATE sau trecute prin raportul din 15.11 (tabelul lui B); nu am găsit regresii. NOU în acest raport: pct. 1–17 de mai sus (pct. 5 = rămășiță a lot 2, pct. 11 = a patra decizie rămasă deschisă).

## C. Fișiere citite

**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–44; `/CLAUDE.md` r.1–32 (fișierul de pe disc); `content_agent/orchestrator.md` r.1–65; `content_agent/verificare.md` r.1–223; `content_agent/unelte.md` r.1–29; `content_agent/context/instagram_brand_strategy_profile.md` r.1–69.
- `content_agent/context/abordare-noua/` 01 (r.1–64), 02 (r.1–49), 03, 04, 05 (integral).
- `.claude/agents/` (13 din 14, integral): `agent-carusel` r.1–116, `agent-postare` r.1–103, `agent-poza` r.1–102, `agent-reels` r.1–99, `agent-stories` r.1–102, `director-marketing` r.1–109, `arbitru` r.1–49, `auditor-copywriting` r.1–222, `creative-director` r.1–43, `research` r.1–95, `verificator-fapte` r.1–113, `verificator-imagini` r.1–99, `visual-designer` r.1–45.
- `content_agent/prompts/` (toate 8): `README.md` r.1–64, `director_marketing.md` r.1–154, `instagram_photo_prompt.md` r.1–143, `instagram_post_prompt.md` r.1–115, `instagram_reels_prompt.md` r.1–102, `instagram_carousel_prompt.md` r.1–164, `instagram_stories_prompt.md` r.1–117, `studio_campanie.md` r.1–94.
- `content_agent/context/` (fără `preferinte.md`): `content_strategy.md` r.1–168, `tone_of_voice.md` r.1–100, `identitate_vizuala.md` r.1–76, `reguli_imagini.md` r.1–61, `brand.md` r.1–82, `audience.md` r.1–36, `limba_romana_beauty.md` r.1–85, `hashtaguri.md` r.1–18, `haine_folosite.md` r.1–48, `plan_continut.md` r.1–197.
- `content_agent/delegari/cereri/2026-11-15-1500-auditor-reguli-complet.md` r.1–18; `content_agent/audit/00-cererea-andreei-full-project-audit.md` r.1–140; `content_agent/delegari/jurnal-delegari.md` r.1–23; `content_agent/delegari/cereri/README.md` r.1; `content_agent/audit/2026-11-15-audit-reguli-lot-2.md` r.1–140 și `content_agent/audit/2026-11-14-audit-reguli-lot-aliniere.md` r.1–102 (pentru comparație).

**Din text primit în context, nu cu `Read`:** `content_agent/CLAUDE.md` (integral, încărcat în conversație); numerele de rând citate din el (r.7, 19, 25, 35, 38, 56, 58, 61, 110, 112, 115, 121) le-am luat cu `Grep`, restul sunt estimate și pot diferi cu 1–2 rânduri. Fișa mea (`.claude/agents/auditor-reguli.md`): citită r.1–20 cu `Read`; textul integral l-am primit în prompt (neverificat rând cu rând pe disc).

**Parțial:** `content_agent/context/preferinte.md` r.466–470, r.796–941 (Read) + grep pe tot fișierul (r.1–795 necitite integral); `content_agent/STARE.md` r.1–60 (Read) + grep (r.61–189 necitite); `content_agent/knowledge/profilul_meu.md` (grep: r.14, r.64); `knowledge/examples/2026-11-14-hook-uri-primele-2-secunde.md` r.1–10; `knowledge/profil/README.md` r.1–24.

**Necitite (motiv):** `outputs/` (interzis; doar `Glob` pentru existență: toate fișierele citate din `outputs/` verificate există); `.claude/agents-retrase/` (retrase; doar existența); `knowledge/` în rest (nu e fișier de reguli; existența fișierelor citate verificată cu `Glob`: `knowledge/curs/*`, `examples/*`, `poze/andreea-referinta-fata.jpg`, `poze/personal/`, `poze/statistici/`, `poze/swatch-magazin/`); alte rapoarte din `audit/` (`2026-11-14-audit-reguli.md`, `…-dupa-aplicare*.md`, `…-audit-reset-sistem.md`) și alte cereri din `delegari/cereri/` (nu sunt reguli).
**Citit în plus (regula «aplicabilă într-un document necitit»):** `delegari/jurnal-delegari.md`, `audit/2026-11-14-audit-reguli-lot-aliniere.md` (pentru comparația cerută de orchestrator).

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ (pct. 4 banner vs `tone_of_voice.md` r.39; pct. 8 `auditor-copywriting.md` r.166 vs `limba_romana_beauty.md` r.81; pct. 10 `CLAUDE.md` r.56 vs `00-CITESTE-ma.md` r.5; pct. 11 `reguli_imagini.md` r.11 vs fapt/01 §7)
- Reguli învechite: ✗ (pct. 5 «plan nou» fără pauză; pct. 11 «nu face poze noi»; pct. 16 `STARE.md`)
- Ordinea de prioritate indicată: ✓ pentru pct. 1, 4, 5, 6, 7, 10, 15; pct. 3, 8, 11, 12, 13 nu se pot decide după ordine (lipsă de regulă sau două reguli ale ei) → Grupa 4, nu BLOCANT
- Dubluri care pot diverge: ✗ (pct. 6, 7, 10)
- Trimiteri rupte: ✓ (niciuna ruptă; fișierele și secțiunile citate există) / ✗ doar trimitere imprecisă (pct. 14)
- Reguli imposibile: ✓ (nimic cerut care să nu se poată face; observație haine, pct. 17)
- Sursă și statut: ✗ (pct. 8: regulă fără dată/sursă); ✓ pentru deciziile 14–15.11 din `preferinte.md`; NEVERIFICAT textul aplicat = textul aprobat
- Aceeași sarcină, instrucțiuni diferite: ✗ (pct. 1, 4, 9, 13)
- Pasul 0 (tip → surse): ✓ nicio contradicție între regulile Pasului 0 și restul; STUDIO în `CLAUDE.md` pct. 7 și `REGULI-COMUNE.md` §6; lista incompletă la director = pct. 17
- Rubrici vs formate (cererea ei inițială): ✓ rubricile au aceleași 5 nume în `00-CITESTE-ma.md` r.9, `02`, `content_strategy.md` r.15/98, `director_marketing.md` r.103, `director-marketing.md` r.18/24/25; formatul și tipul rămân axe separate (r.7 din `00`); ✗ doar pct. 1–3
- Fiecare agent primește aceleași informații strategice de bază (cererea ei inițială, pct. 6): ✓ toate cele 14 fișe citesc `GRESELI`, `00-CITESTE-ma.md`, `REGULI-COMUNE.md` în prima propoziție; executanții primesc rubrica prin brief (pct. 3: fără brief nu există)
- BLOCANT marcat: ✓ (niciun conflict nerezolvabil în siguranță; cele deschise sunt decizii ale ei, fără flux oprit)
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓
- Citire integrală: ✗ parțial (`preferinte.md` r.1–795, `STARE.md` r.61–189, `knowledge/` necitite; text aplicat vs aprobat și log NEVERIFICAT) → «verificare parțial incompletă», fără verdictul CURAT

## E. Pentru orchestrator
CONFLICTE, 0 BLOCANT, verificare parțial incompletă (git, `preferinte.md` r.1–795, `STARE.md` r.61–189, coloana din log, `knowledge/`). 17 puncte de tratat prin protocol (text exact de aprobat de Andreea înainte de aplicare; nu se șterge nimic fără aprobare) și 7 întrebări în Grupa 4. Pct. 16 (`STARE.md`) este evidență și o poți actualiza fără aprobare (`orchestrator.md` r.12). Ce ar rezolva rapid «De ce nu se face»: aprobarea pct. 1, 2, 4, 5, 6, 10, 14 (corecturi mici, fără decizie nouă a ei). După aplicare rulez din nou pe lotul atins.
