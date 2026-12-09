# Audit reguli COMPLET, a patra rulare (15.11.2026)

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-15-1730-auditor-reguli-complet-2.md` (cuvintele Andreei: «Vreau sa stergi tot ce tine de vechea abordare. Vreau curățenie la abordare», «Eu nu înțeleg nimic. Daca iti spun ca totul sa se alinieze la noua abordare. De ce nu se face acest lucru ?», «Eu as scoate tot ce contrazice abordarea noua ... ca altfel umblem fisierele cu informații inutile», «Suntem la al 4 lea audit si tot mai găsește nepotriviri. Vreau sa stiu de ce ?», «Rulează auditorul. Daca nu ne aliniem peste tot nu veți stii cum sa faceți postările») și cererea ei inițială `content_agent/audit/00-cererea-andreei-full-project-audit.md` (citită integral). Domeniul: TOATE fișierele de reguli, fără `outputs/` (doar `Glob` pentru existența fișierelor citate). N-am modificat nicio regulă, n-am atins `outputs/`, n-am rulat git. Rapoartele anterioare nu sunt suprascrise.

## VERDICT: CONFLICTE (0 BLOCANT) — fără verdictul CURAT

- **Niciun BLOCANT.** Fiecare punct are un câștigător clar (decizie datată a Andreei sau loc unic) sau e o decizie care îi aparține ei (Grupa 4); niciun flux în curs nu e oprit.
- **Lista obligatorie din fișa mea a fost citită integral** (secțiunea C). **NEVERIFICAT:** (a) că textele aplicate sunt identice cu cele aprobate în conversație (fără git, fără conversație); (b) `context/preferinte.md` r.33–352, r.357–547, r.560–739 (fișier «la nevoie»: citit r.1–32, 353–356, 548–559, 740–971 + grep pe tot fișierul); (c) coloanele «Rubrica / unghi» și «Format» din `outputs/log.md` (`outputs/` exclus); (d) `knowledge/` (nu e fișier de reguli; doar existența fișierelor citate); (e) dacă lista de fișiere de reguli din domeniu e completă.
- **Starea față de raportul de azi-dimineață** (`2026-11-15-audit-reguli-complet.md`: 17 puncte + 7 decizii): 12 puncte REZOLVATE, 5 PARȚIAL (pct. 2, 8, 10, 11, 17), iar un sub-punct al pct. 15 (`/CLAUDE.md` r.9) NEREZOLVAT; din cele 7 decizii ale ei, 3 sunt aplicate complet (cota, Studio în plan, brief-ul Studio) și 4 doar în parte (swatch, rubrica fără brief, titlurile-etichetă, hashtag-urile). Noi: 17 puncte (secțiunea A), dintre care 8 (pct. 1, 2, 3, 6, 10, 13, 15, 16) sunt rămășițe ale deciziilor aplicate doar în parte.

## RĂSPUNS la «De ce mai găsește nepotriviri?» (cauze confirmate în sursă; ipotezele sunt la Grupa 3)

1. **Nicio verificare între loturile de aplicare.** Protocolul (`content_agent/CLAUDE.md`, «Protocolul de gestionare a regulilor», pasul 5) cere `auditor-reguli` după aplicare. După raportul complet de azi-dimineață s-au aplicat 9 loturi de decizii (`context/preferinte.md` r.945–970: AG1, AH1–AH11, AI, AJ, AK, AL, AM, AN, AO), iar `delegari/jurnal-delegari.md` r.23–25 arată că între rândul 18 (raportul complet) și rândul 19 (rularea de acum) nu a rulat nimeni. `STARE.md` r.19 scrie «TOATE tratate și aplicate», fără verificare.
2. **Decizia se aplică în fișierele numite în punct, nu în toate locurile unde apare aceeași idee.** Exemple verificate cu grep: decizia hashtag-urilor din 15.11 e aplicată în 2 din 8 locuri (pct. 1); câmpul «RUBRICA» din Fișa de surse e scris în 1 loc din 13 (pct. 3); sloganul «Andreea nu face poze» a rămas în 7 fișiere după ce `reguli_imagini.md` a permis pozele ei reale (pct. 2).
3. **Aceeași regulă e copiată în 10–25 de locuri** (14 fișe de agenți, 8 prompturi, 3–4 fișiere de context). «Loc unic» a rezolvat o parte din ele (ordinea de citire, platforme, dezvoltarea observațiilor), dar nu pe cele care au rămas ca bannere în prompturi și ca reguli numerotate în fișe.
4. **Curățenia a șters regulile vechi, dar a lăsat explicațiile despre ele.** `preferinte.md` r.826 (Andreea, 14.11): «texte vechi care contrazic abordarea nouă se șterg sau se înlocuiesc, nu se explică». În fișierele de reguli active rămân aproximativ 40 de adnotări de tip «înlocuiește X din <dată>», «regula … a fost ștearsă», «RESPINS» (pct. 9). Ele păstrează în text termenii vechi și fac fiecare grep pe «abordarea veche» să găsească rezultate.
5. **O parte din ce a spus Andreea trăiește doar în jurnal** (`preferinte.md`, `STARE.md`), nu într-un fișier pe care agenții îl citesc: ghilimelele din textele de pe imagini, adresarea cu «tu», programul și procentele din `01` ca exemple (pct. 7, 8).

Ce ar opri repetarea: (i) după fiecare aprobare, grep pe formularea veche în TOATE fișierele de reguli înainte de a declara «aplicat»; (ii) `auditor-reguli` pe lot după fiecare serie (pasul 5 din protocol), nu doar la cererea ei; (iii) pentru regulile copiate: trimitere la locul unic în loc de text copiat (ca la «Ordinea citirii»). Textele exacte de mai jos nu sunt aplicate; fiecare cere aprobarea ei.

## Forma cerută de Andreea (PĂSTRĂM / CORECTĂM / ARHIVĂM / ELIMINĂM)

- **PĂSTRĂM:** tot ce e aliniat și verificat în secțiunea B și D (✓); textul ei din `abordare-noua/01–05` (nemodificat); `preferinte.md` ca jurnal (neatins).
- **CORECTĂM** (text exact de aprobat): pct. 1, 2, 3, 6, 8, 10, 11, 12, 13, 14, 15, 16, 17.
- **ELIMINĂM** (note ale agenților / adnotări care explică reguli vechi): pct. 4 (notele din `06`), pct. 9 (adnotările istorice).
- **ARHIVĂM / MUTĂM** (doar cu aprobarea ei; nimic nu se șterge): pct. 5 (corpul istoric din `plan_continut.md`, ca variantă la decizia ei).
- **DECIDE ANDREEA:** pct. 7 (unde se scriu ghilimelele și adresarea cu «tu»), pct. 5 (arhivarea corpului planului), pct. 9 (ștergerea adnotărilor), plus Studio vs recognoscibilitate și hashtag-urile la TikTok/Studio (Grupa 4).
- Nu s-a găsit nicio regulă activă care să ceară ceva din abordarea veche enumerată de ea (piloni, 80/20, 7 pe săptămână, avatar/ElevenLabs/voiceover, Canva ca unealtă, Threads, comentariu fixat, «tip = creștere/brand», Reels doar la cererea ei, cota «o poză pe săptămână», «Stories nu marchează itemi»). Aparițiile sunt: interdicții curente (Canva, Threads, comentariu fixat), istoric (`preferinte.md`, `STARE.md` secțiunea «Istoric», corpul `plan_continut.md`) sau adnotări (pct. 9). Excepție reală: coloana «Pilon / funcție» din `plan_continut.md` r.35 (pct. 5).

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. Decizia hashtag-urilor (15.11) aplicată în 2 din 8 locuri**
- Decizia: `context/preferinte.md` r.943 pct. 7: «orice hashtag, dar să aibă legătură cu contul»; r.949 (AH): «Hashtag-uri libere, cu legătură cu contul (`instagram_post_prompt.md`, `agent-postare.md`)».
- Aplicat: `prompts/instagram_post_prompt.md` r.58 («alege-le liber … poți folosi și hashtag-uri generice»); `.claude/agents/agent-postare.md` r.46.
- Rămas pe regula veche: `prompts/instagram_carousel_prompt.md` r.130 «alege cele mai specifice temei, nu generale» și r.135 «[3-5, specifice temei]»; `prompts/instagram_reels_prompt.md` r.76 «cele mai specifice temei, nu generale»; `prompts/instagram_post_prompt.md` r.89 (TikTok) «[3-5, specifice temei]»; `.claude/agents/agent-reels.md` r.37 «cele mai specifice temei»; `prompts/studio_campanie.md` r.20 și r.38 («hashtag-uri conform `context/hashtaguri.md` … se aleg doar cele potrivite din seturile existente»).
- Contradicție directă (Instagram): `instagram_carousel_prompt.md` r.130 «nu generale» vs `instagram_post_prompt.md` r.58 «poți folosi și hashtag-uri generice». Câștigă: decizia ei din 15.11 (`CLAUDE.md` r.56: «ce spune Andreea acum»).
- Corectură propusă (text exact): la `instagram_carousel_prompt.md` r.130 și `instagram_reels_prompt.md` r.76, «alege cele mai specifice temei, nu generale» → «alege-le liber, cu condiția să aibă legătură cu contul (Andreea, 15.11.2026)»; la `agent-reels.md` r.37, «cele mai specifice temei» → «libere, cu legătură cu contul». TikTok (r.135, post r.89) și Studio (r.20, r.38): ea nu a spus dacă decizia se aplică și acolo, vezi Grupa 4, pct. 2.

**2. «Andreea nu face poze» și lista de excepții ignoră pozele reale făcute de ea (swatch, 15.11)**
- Regula nouă: `context/reguli_imagini.md` r.11: «Pozele noi făcute de ea (ex. swatch-uri în magazin, 15.11.2026) se pot posta când directorul le pune în plan și ea aprobă explicit»; `unelte.md` r.14; `preferinte.md` r.949 (AH).
- Rămas: `context/identitate_vizuala.md` r.54–55 «Andreea nu face poze. Fiecare imagine se livreaza ca prompt … fara exceptie la slide-urile cu produse (exceptie 2026-10-06: poza reala fara produs …)»; `prompts/instagram_photo_prompt.md` r.77; `prompts/instagram_post_prompt.md` r.59; `prompts/instagram_carousel_prompt.md` r.82–83; `.claude/agents/agent-poza.md` r.53; `.claude/agents/agent-postare.md` r.52; `verificare.md` r.177 (lista de excepții menționează doar «poza reală fără produs»).
- Câștigă: `reguli_imagini.md` r.11 (sursa unică la imagini, `reguli_imagini.md` r.3–5, și decizia ei din 15.11).
- Corectură propusă: în cele 7 locuri, «(excepție: poza reală fără produs …)» → «(excepție: pozele reale făcute de ea, `reguli_imagini.md` §1)», iar sloganul «Andreea nu face poze» se șterge (echipa scrie prompturi; asta e deja în fraza următoare).

**3. Câmpul «RUBRICA» din Fișa de surse există într-un singur loc**
- Decizia: `preferinte.md` r.949 («Rubrica fără brief: propusă de executant în Fișa de surse (`content_agent/CLAUDE.md` Pasul 0, `orchestrator.md`)»). Aplicat: `content_agent/CLAUDE.md` r.45 («`TIP: …` / `SURSE FOLOSITE …` / `SURSE EXCLUSE: …` / `RUBRICA: …`») și `orchestrator.md` r.27.
- Rămas fără câmp: bannerul «PASUL 0» din `instagram_photo_prompt.md` r.5, `instagram_post_prompt.md` r.5, `instagram_carousel_prompt.md` r.5, `instagram_reels_prompt.md` r.6 (+ șablonul r.57), `instagram_stories_prompt.md` r.5; fișele `agent-poza.md` r.16, `agent-postare.md` r.16, `agent-carusel.md` r.16, `agent-reels.md` r.19, `agent-stories.md` r.18; `verificare.md` r.17 («`TIP` / `SURSE FOLOSITE (cu rol)` / `SURSE EXCLUSE`»).
- Efect: executantul care citește doar fișa lui scrie o Fișă fără rubrică; `orchestrator.md` r.27 (rubrica în log «din brief; fără brief, cea propusă de executant în Fișa de surse») nu are de unde s-o copieze; `auditor-copywriting` verifică «Fișa de surse» fără să știe că are 4 câmpuri.
- Câștigă: `content_agent/CLAUDE.md` r.45 (loc unic, tabela «Loc unic», rândul «Pasul 0 / Fisa de surse»).
- Corectură propusă: în cele 5 bannere și 5 fișe, textul «(TIP / SURSE FOLOSITE cu rol / SURSE EXCLUSE)» → «(câmpurile sunt în `content_agent/CLAUDE.md`, «Selecția informațiilor …», Pasul 0)»; `verificare.md` r.17: se adaugă `RUBRICA`.

**4. `context/abordare-noua/06-brief-seria-studio.md` r.14–18: note vechi ale agentului, în folderul care câștigă la conflict**
- r.14–18: «Conflicte cu regulile actuale (de anunțat Andreei, nu se aleg pe tăcute) … `reguli_imagini.md` / `identitate_vizuala.md`: imagini cu produse reale doar la EXPERIENȚĂ/MIXT … Status: întrebat Andreea (12.11); nimic creat până la «da»».
- Nu sunt cuvintele ei (antetul r.1–2 spune ce e brief-ul; r.14–18 sunt adăugate de agent). Sunt depășite: Studio există (`prompts/studio_campanie.md`), iar produsele reale la EDUCAȚIONAL sunt permise (`reguli_imagini.md` r.52, `preferinte.md` r.832). Fiindcă `00-CITESTE-ma.md` r.5 spune că folderul câștigă la conflict, o citire literală a r.17 reînvie regula veche.
- Enumerări incomplete după mutarea din 15.11: `00-CITESTE-ma.md` r.3 și r.11 vorbesc de fișierele «01–05»; `.claude/agents/director-marketing.md` r.66 «(01 … 05 …)».
- Câștigă: `reguli_imagini.md` r.52 + `preferinte.md` r.832 (S1–S10) + `prompts/studio_campanie.md`.
- Corectură propusă: se șterg r.14–18 din `06` (nota agentului); `00-CITESTE-ma.md` r.11 și `director-marketing.md` r.66 adaugă «06 brief-ul seriei Studio».

**5. `context/plan_continut.md`: antet «PLAN ACTIV» și «Pasul următor» față de bannerul «nu există plan activ»**
- r.1 (banner): «Nu există plan activ … Corpul de mai jos e istoric». r.3: «# PLAN ACTIV Mi 11.11 – Ma 17.11.2026 — APROBAT». r.83 și r.197: «**Pasul următor:** pornești `research` pe termeni pentru Jo 12 și dai brief-ul agentului de postare?» / «dau brief-ul Mi 04 agentului de postare». r.35: coloana «Pilon / funcție» (pilonii au dispărut, `STARE.md` r.15; `preferinte.md` r.787, r.799).
- `content_agent/CLAUDE.md` r.165 descrie fișierul ca «planul de postari curent (draft/aprobat + itemi de facut/facut)».
- Câștigă: `content_agent/CLAUDE.md` r.58 + bannerul r.1 + `preferinte.md` r.744.
- Corectură propusă (minimă): r.3 → «# PLAN ISTORIC Mi 11.11 – Ma 17.11.2026 (era aprobat 09.11; acum pe pauză)»; r.83 și r.197 se șterg; `CLAUDE.md` r.165 → «planul curent: pe pauză; corpul fișierului e istoric». Varianta maximă (decide ea, Grupa 4, pct. 4): corpul istoric (r.3–197) se mută în `outputs/planuri/` (cu rând în `INDEX.md`), iar în `plan_continut.md` rămân bannerul și cele 2 reguli active; ea a cerut totuși să nu se șteargă planurile (`preferinte.md` r.777), deci mutarea nu șterge nimic.

**6. Ordinea de prioritate: «intrările din 14.11» e o limită de dată**
- `content_agent/CLAUDE.md` r.56: «ce spune Andreea acum (inclusiv `context/abordare-noua/` și intrările din 14.11 din `context/preferinte.md`, care câștigă peste orice fișier mai vechi) › profilul …» și, în același paragraf: o decizie recentă din `preferinte.md` «NU bate profilul strategic (N8, 2026-10-13)». `00-CITESTE-ma.md` r.5: «acest folder + `context/preferinte.md`, intrările din 14.11». `context/preferinte.md` r.13: «dar nu bat profilul; N8».
- Citit literal, o decizie din 15.11 sau de după (ex. cele din `preferinte.md` r.879–970) nu e în primul rang și «nu bate profilul». Ea nu a limitat regula la 14.11: «Tot ce am spus intră de ce vreau de acum încolo» (`00-CITESTE-ma.md` r.3).
- Câștigă: `00-CITESTE-ma.md` r.3 (Andreea, 14.11, fără limită de dată).
- Corectură propusă: `CLAUDE.md` r.56 și `00-CITESTE-ma.md` r.5: «intrările din 14.11» → «intrările din 14.11 încoace»; `preferinte.md` r.13: «dar nu bat profilul; N8» → «dar nu bat profilul decât dacă sunt din 14.11 încoace».

**7. Reguli date de ea care există doar în jurnal**
- «Fără ghilimele pe cuvintele puse în evidență în textele de pe imagini» (Andreea, 28.10): `preferinte.md` r.558; `STARE.md` r.72 (secțiunea «Istoric»). Nu apare în `tone_of_voice.md`, `limba_romana_beauty.md`, `verificare.md`, în fișele agenților sau în prompturi. În plus `.claude/agents/auditor-copywriting.md` r.53: «Nu raportezi cosmetice ca eșec (ghilimele, spații)» (neconfirmat dacă se referă la același lucru: Grupa 2).
- Adresarea cu «tu», niciodată «dumneavoastră» (Andreea, 27.10): `preferinte.md` r.550: «trecerea regulii în `REGULI-COMUNE.md` … așteaptă acordul ei»; `STARE.md` r.70. Statut: propusă, neconfirmată de 19 zile; agenții n-o citesc.
- Statut: ambele sunt decizii ale ei (sursă + dată), dar fără loc în fișierele pe care le citesc agenții. Nu e conflict; e lipsă de loc. Câștigă: nimic de ales. Decide ea unde se scriu (Grupa 4, pct. 3).

**8. `00-CITESTE-ma.md` nu spune că programul și procentele din `01` sunt doar exemple**
- `00-CITESTE-ma.md` r.11 spune doar «pilonii și procentele din 01 sunt înlocuite de rubrici». Jurnalul (`preferinte.md` r.901: «Programul săptămânal din 01 §8 … este doar un exemplu, nu un plan și nu o regulă»; r.904: procentele «nu sunt obligatorii. Directorul decide») are decizia ei, dar agenții nu citesc jurnalul. `01-strategie-de-crestere.md` r.42 (40/35/25), r.51 (Luni: review … Duminică: …) și r.59 (ținte 30 de zile) rămân cum a scris-o ea.
- Câștigă: `preferinte.md` r.901 și r.904 (Andreea, 15.11).
- Corectură propusă: `00-CITESTE-ma.md` r.11, după «sunt înlocuite de rubrici, 14.11»: «; procentele de format (§6), programul săptămânal (§8) și țintele de 30 de zile (§10) sunt exemple și ținte de testare, nu reguli: directorul decide formatul, ziua și rubrica fiecărui item (Andreea, 15.11)».

**9. Aproximativ 40 de adnotări despre reguli vechi în fișierele de reguli active (Andreea, 14.11: «nu se explică»)**
- Regula ei: `preferinte.md` r.826: «texte vechi care contrazic abordarea nouă se șterg sau se înlocuiesc, nu se explică».
- Exemple (grep «înlocuiește|ȘTEARSĂ|RESPINS|a fost ștearsă|Regula veche»): `tone_of_voice.md` r.39 (o jumătate de rând despre regula întrebării «ȘTEARSĂ», cu cele două cereri ale ei), r.41 («a fost ștearsă»), r.100 («limita de cuvinte a fost anulată»); `content_strategy.md` r.11 (două «inlocuieste»), r.15 («inlocuieste mixul 80/20»), r.17, r.60 («NU mai e regula (RESPINS 29.09)»), r.156; `reguli_imagini.md` r.52 («*(Regula veche, 13.10 …; înlocuită.)*»); `instagram_brand_strategy_profile.md` r.15, r.22; `REGULI-COMUNE.md` r.20; `brand.md` r.11, r.26; `identitate_vizuala.md` r.6, r.56; `limba_romana_beauty.md` r.9, r.30, r.69; `verificare.md` r.179; `GRESELI-CARE-NU-SE-REPETA.md` r.12, r.18, r.22; `orchestrator.md` r.21, r.39, r.60; `studio_campanie.md` r.4, r.37; `agent-postare.md` r.12, r.93; `agent-carusel.md` r.105. (Câteva apariții sunt cuvântul obișnuit «înlocuiește», ex. `verificare.md` r.121; numărul exact nu l-am verificat rând cu rând.)
- Efect: grep-ul pe un termen vechi (ex. «7 pe saptamana», «80/20», «fără limită de țară») găsește în continuare fișiere active; un agent poate lua explicația drept regulă.
- Câștigă: `preferinte.md` r.826 (Andreea, 14.11).
- Corectură propusă: se păstrează regula curentă cu sursa și data ei, iar propoziția despre regula veche se șterge (ex. `content_strategy.md` r.11: se scoate «inlocuieste «7 pe saptamana» din 13.10» și «inlocuieste «doar sambata e liber» din 2026-09-30»). Aprobarea ei pe lista de locuri (Grupa 4, pct. 5). Istoricul rămâne în `preferinte.md`.

**10. Rămășițe «tip» = format și «copertă cu fața ei» (după AM1–AM5)**
- `context/content_strategy.md` r.158: «un tip de continut (poza/postare/carusel/reel)»; `prompts/instagram_post_prompt.md` r.59 și `.claude/agents/agent-postare.md` r.54: «(tip aprobat în profil §8; 22.10)», iar §8 se numește acum «Formate și materiale de conținut». `00-CITESTE-ma.md` r.7: «tipul de conținut (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și formatul (carusel, poză, reel) rămân axe separate».
- `context/content_strategy.md` r.129: «Creștere = … ex. TikTok / copertă cu fața ei» (testul «coperta cu fața ei» a fost șters din `verificare.md`, `preferinte.md` r.883; `preferinte.md` r.56 îl numește recomandare, nu regulă; fața ei nu e obligatorie, `identitate_vizuala.md` r.35).
- Câștigă: `00-CITESTE-ma.md` r.7; `preferinte.md` r.964.
- Corectură propusă: `content_strategy.md` r.158 «un tip de continut (poza/postare/carusel/reel)» → «un format (poză/postare/carusel/reel)»; `instagram_post_prompt.md` r.59 și `agent-postare.md` r.54 «tip aprobat» → «format aprobat»; `content_strategy.md` r.129: se șterge «/ copertă cu fața ei».

**11. Secțiunea «Creștere pe Instagram» citează un plan din 29.09 din care părți au fost anulate**
- `verificare.md` r.191 «## 5b-IG. Crestere pe Instagram (plan aprobat 2026-09-29)»; `instagram_post_prompt.md` r.91 și `instagram_carousel_prompt.md` r.137: «INSTAGRAM — CRESTERE (plan aprobat 2026-09-29, `outputs/rapoarte/2026-09-29-plan-crestere-instagram.md`)»; exemplu «ten gras» la `verificare.md` r.193, `instagram_post_prompt.md` r.92–93, `instagram_carousel_prompt.md` r.138. Planul din 29.09 are părți anulate: comentariul fixat (`preferinte.md` r.79, 30.09) și Story (`preferinte.md` r.49). Raportul citat există (`outputs/rapoarte/2026-09-29-plan-crestere-instagram.md`).
- Statut: trimitere la un plan parțial anulat; nu e contradicție. Din el rămân active 3 lucruri: prima frază cu cuvinte-cheie, alt text, fraza de trimitere opțională.
- Corectură propusă: titlul → «Instagram: prima frază, fraza de trimitere, alt text»; se șterge «(plan aprobat 2026-09-29 …)»; în exemple, «ten gras» → «numele produsului sau al mărcii». (`ten gras` nu e interzis, dar bio-ul ei exclude un cont centrat pe el: `preferinte.md` r.45.)

**12. «Ultimul slide»: două formulări în `verificare.md` și în prompt**
- `verificare.md` r.76: «ultimul slide spune următorul pas (o acțiune)» vs `verificare.md` r.71: «ultimul slide încheie firesc (concluzie, verdict sau intrebare, dupa brief)» și `context/tone_of_voice.md` r.39 (locul unic): «ultimul slide încheie firesc (concluzie, verdict sau întrebare, după brief)». La fel în `instagram_carousel_prompt.md` r.68 («Încheierea spune următorul pas») față de r.61 («încheiere, cum cere brief-ul»).
- Câștigă: `tone_of_voice.md` r.39 (locul unic, 14.11).
- Corectură propusă: `verificare.md` r.76 și `instagram_carousel_prompt.md` r.68: «ultimul slide spune următorul pas» → «ultimul slide încheie cum cere brief-ul (`tone_of_voice.md`, «Intrebarea finala …»)»; «o singură acțiune» rămâne din «Rolul postării».

**13. `director-marketing.md`: «niciun reel propus din proprie inițiativă» și lista de tipuri fără STUDIO**
- `.claude/agents/director-marketing.md` r.104: «niciun reel propus din proprie inițiativă» vs r.45 (Reels și Stories «le poți propune în plan ca format») și `prompts/director_marketing.md` r.145 («Reels si Stories propuse doar ca format al unui item din plan»). r.29: «(EXPERIENȚĂ / EDUCAȚIONAL / MIXT)» vs `prompts/director_marketing.md` r.3 și r.123 (cu STUDIO).
- Câștigă: `prompts/director_marketing.md` r.145 și r.3 (decizia 14.11; `preferinte.md` r.790).
- Corectură propusă: r.104 → «Reels și Stories apar doar ca format al unui item din plan»; r.29 → «(EXPERIENȚĂ / EDUCAȚIONAL / MIXT; STUDIO la slotul Studio)».

**14. Arborele «Structura proiectului» din `content_agent/CLAUDE.md` nu arată folderul cu cea mai mare prioritate**
- `content_agent/CLAUDE.md` r.151–173 (arborele `context/`): lipsește `context/abordare-noua/` (menționat la r.7, r.56, r.137 ca prim în ordinea de citire și la conflict); la rădăcină lipsesc `GRESELI-CARE-NU-SE-REPETA.md` și `STARE.md`; r.165 vezi pct. 5.
- Câștigă: `CLAUDE.md` r.7, r.56.
- Corectură propusă: două rânduri în arbore: `│   ├── abordare-noua/    ← ce a spus Andreea din 14.11 (direcția în vigoare; câștigă la conflict)` și, la rădăcină, `GRESELI-CARE-NU-SE-REPETA.md`, `STARE.md`.

**15. `/CLAUDE.md` r.9 vs r.10 (din raportul anterior, pct. 15, partea mică): nerezolvat**
- `/CLAUDE.md` r.9: «Tot ce-ți dă Andreea (exemple de prompt, poze, capturi, decizii) se salvează imediat în repo (`knowledge/examples/`, `knowledge/poze/`, `outputs/log.md`, `context/preferinte.md`)» vs r.10: «`knowledge/examples/` = doar EXEMPLE … Ce spune sau decide Andreea … NU merge acolo».
- Câștigă: `/CLAUDE.md` r.10 (Andreea, 14.11).
- Corectură propusă: r.9: «(exemple de prompt, poze, capturi, decizii)» → «(exemple de prompt, poze, capturi, decizii; unde se salvează fiecare: r.10)».

**16. `limba_romana_beauty.md` r.17 (4c(a)) vs r.78 — «titlu-notiță» nedefinit față de «titlu-etichetă»**
- r.17: «fără adjective substantivate („fluid”, „gros”), fără cuvinte scurtate („hidratantă” …), fără titluri-notiță»; r.78 (Andreea, 15.11): titlurile-etichetă cu un substantiv complet urmate de explicație («SPF-ul.», «Primerul.») «se acceptă, dacă ecranul se înțelege singur». Decizia e aplicată în r.78 și în `auditor-copywriting.md` r.166, dar r.17 nu trimite la ea; cei doi termeni nu sunt definiți unul față de celălalt.
- Câștigă: r.78 (15.11).
- Corectură propusă: r.17, la sfârșitul lui (a): «(titlurile-etichetă din «Cuvinte de evitat» sunt acceptate, 15.11)».

**17. `STARE.md` r.19 declară «TOATE tratate și aplicate»**
- r.19: «17 puncte + 7 decizii ale ei, TOATE tratate și aplicate cu aprobarea ei pe texte exacte». Față de secțiunea B: pct. 2, 8, 11, hashtag-urile și rubrica sunt aplicate doar în parte.
- Câștigă: starea reală din fișiere. Corectură (evidență, o poate face orchestratorul fără aprobare, `orchestrator.md` r.12): r.19 se rescrie după aplicarea punctelor de mai sus.

### Grupa 2 — neconfirmate
- Dacă textele aplicate sunt cele aprobate (fără git; `preferinte.md` r.945–970 le descrie, nu le reproduce).
- `outputs/log.md`: coloanele «Rubrica / unghi» și «Format» (`outputs/` exclus).
- `auditor-copywriting.md` r.53 («ghilimele, spații») vs regula ei din 28.10 despre ghilimelele de pe cuvintele puse în evidență: nu știu dacă se referă la același lucru.
- `knowledge/profilul_meu.md`: raportul anterior (pct. 6, 15.11) l-a găsit aliniat; nu l-am recitit (fișier din `knowledge/`).
- `preferinte.md` r.33–352, r.357–547, r.560–739: pot conține reguli vechi neconfirmate; verificat doar prin grep pe termenii căutați (pilon, 80/20, avatar, Canva, Threads, «Tip», hashtag, ghilimele).

### Grupa 3 — ipoteze
- Rămășițele din pct. 1, 2, 3, 10 vin din aplicarea pe lista fișierelor numite în punct, fără grep pe formularea veche în tot repo-ul (aceeași cauză ca în rapoartele anterioare, dar acum pe decizii de după raportul complet).
- Rularea lui `auditor-reguli` doar la cererea ei (decizia ei din 14.11: «Lăsăm auditorul când spun eu», `preferinte.md` r.781) împreună cu protocolul care cere pasul 5 după fiecare serie înseamnă că lotul AG–AO a așteptat cererea de acum. Nu știu dacă ea a vrut asta; o notez ca posibilă cauză a pasului sărit.
- `plan_continut.md` (pct. 5) pare păstrat intenționat integral (ea: «Eu nu ți-am zis să ștergi planuri și postări», `preferinte.md` r.777); antetul «PLAN ACTIV» e probabil rămas neactualizat, nu intenționat.

### Grupa 4 — decizii care aparțin Andreei
1. **Studio vs recognoscibilitate.** `identitate_vizuala.md` r.36 (regula 8: «nu transformăm fiecare postare într-un design diferit») și `abordare-noua/04` r.6–7 vs `prompts/studio_campanie.md` r.10 («serie separată de restul feedului», vizual de campanie propriu) și r.47 («nu se repetă aceeași estetică, paletă, compoziție … în două postări Studio consecutive»). Jurnalul a notat tensiunea (`preferinte.md` r.760: «decide ea») și nu o închide nicăieri. Nu blochează (Studio 1 e deja aprobat de ea, 12.11), dar următoarele campanii Studio vor urma una din cele două. Întrebare: regula 8 se aplică și la Studio, sau Studio e exceptat?
2. **Hashtag-uri la TikTok și Studio.** Decizia «orice hashtag, dar să aibă legătură cu contul» (15.11) se aplică și la TikTok (`instagram_post_prompt.md` r.89, `instagram_carousel_prompt.md` r.135: «specifice temei») și la Studio (`studio_campanie.md` r.20, r.38: «doar cele potrivite din seturile existente»)?
3. **Unde se scriu ghilimelele (28.10) și adresarea cu «tu» (27.10)** (pct. 7): în `tone_of_voice.md` / `limba_romana_beauty.md` (ghilimele) și `REGULI-COMUNE.md` (tu), sau rămân doar în jurnal.
4. **Corpul istoric din `plan_continut.md`** (pct. 5): rămâne în fișier (cu antetele corectate) sau se mută în `outputs/planuri/`.
5. **Adnotările despre reguli vechi** (pct. 9): se șterg din fișierele active (istoricul rămâne în `preferinte.md`), pe lista de locuri de la pct. 9?

## B. Statut față de raportul anterior (`2026-11-15-audit-reguli-complet.md`) și lotul 2

| # (raport complet) | Punct | Statut | Verificat în |
|---|---|---|---|
| 1 | Rutarea «Beauty Stories» în `/CLAUDE.md` | REZOLVAT | `/CLAUDE.md` r.27 |
| 2 | «Tip» = format | PARȚIAL | rezolvat în instrucțiunile de log: `instagram_photo_prompt.md` r.138, `instagram_post_prompt.md` r.107, `instagram_reels_prompt.md` r.95, `instagram_carousel_prompt.md` r.156, `instagram_stories_prompt.md` r.109, `CLAUDE.md` r.25; rămas: pct. 10 de azi |
| 3 | Rubrica fără titular | REZOLVAT | loc unic: `CLAUDE.md` r.45, `orchestrator.md` r.27; copii nealiniate: pct. 3 de azi |
| 4 | Banner întrebare în `instagram_post_prompt.md` | REZOLVAT | `instagram_post_prompt.md` r.11–14 trimite la `tone_of_voice.md` |
| 5 | «Plan nou» fără «la cererea ei» | REZOLVAT | photo r.30–31, post r.42–43, reels r.30–31, carousel r.38–39 |
| 6 | «Loc unic» platforme dublat | REZOLVAT | tabela «Loc unic» are un singur rând; `CLAUDE.md` r.19 trimite la `REGULI-COMUNE.md` §2 |
| 7 | Dubluri dezvoltare + 11 puncte | REZOLVAT | `limba_romana_beauty.md` r.47; rând nou «Cele 11 puncte» în «Loc unic» |
| 8 | Titluri-etichetă | PARȚIAL | aplicat `limba_romana_beauty.md` r.78, `auditor-copywriting.md` r.166; rămas pct. 16 de azi |
| 9 | Retuș/panoramă la orchestrator | REZOLVAT | `orchestrator.md` r.8 |
| 10 | Ordinea de prioritate în 4 feluri | PARȚIAL | `CLAUDE.md` r.56 și `verificator-imagini.md` r.32 aliniate; rămas pct. 6 de azi (limita «14.11») |
| 11 | Pozele ei reale/swatch | PARȚIAL | aplicat `reguli_imagini.md` r.11, `unelte.md` r.14; rămas pct. 2 de azi |
| 12 | Cota «o poză pe săptămână» | REZOLVAT | `content_strategy.md` r.14; `director-marketing.md` (fără cota) |
| 13 | Studio cât timp planul e pe pauză | REZOLVAT | decizia ei 15.11 pct. 3; `CLAUDE.md` r.58 («doar ce cere ea explicit») acoperă cererea explicită |
| 14 | Trimiteri la blocul de fidelitate | REZOLVAT | `agent-reels.md` r.31, r.43; `instagram_reels_prompt.md` r.47; `agent-poza.md` r.54; `agent-postare.md` r.53; `agent-stories.md` r.48 |
| 15 | Brief Studio la `examples/` | REZOLVAT (brief-ul mutat în `abordare-noua/06`, `studio_campanie.md` r.3 actualizat); sub-punctul din `/CLAUDE.md` r.9: NEREZOLVAT | pct. 15 de azi |
| 16 | `STARE.md` rămas în urmă | REZOLVAT | `STARE.md` r.3 (15.11); NOU: afirmația r.19 (pct. 17 de azi) |
| 17 | Mici divergențe | PARȚIAL | `studio_campanie.md` r.46 și `director_marketing.md` r.3 aliniate; rămas `director-marketing.md` r.29 (pct. 13 de azi); observația `haine_folosite.md` (nu defect) neschimbată |
| G4/1–7 | Cele 7 decizii | 1 swatch: aplicat în parte (pct. 2); 2 cota: aplicat; 3 Studio în plan: aplicat; 4 rubrica: aplicat în parte (pct. 3); 5 titluri: aplicat în parte (pct. 16); 6 brief Studio: aplicat; 7 hashtag-uri: aplicat în parte (pct. 1) | |

Din lot 2 (`2026-11-15-audit-reguli-lot-2.md`) și lot aliniere (`2026-11-14-audit-reguli-lot-aliniere.md`): fără regresii față de ce a confirmat raportul complet de azi-dimineață (grep pe: «plan nou», «urmatorul item», «Ordinea citirii (26.10», «categoria din», «Tip» în instrucțiunile de log).

## C. Fișiere citite

**Integral (cu `Read`, de la prima la ultima linie):**
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/context/abordare-noua/00-CITESTE-ma.md` r.1–13; `content_agent/REGULI-COMUNE.md` r.1–44; `/CLAUDE.md` r.1–32; `content_agent/orchestrator.md` r.1–65; `content_agent/verificare.md` r.1–223; `content_agent/unelte.md` r.1–29; `content_agent/STARE.md` r.1–190; `content_agent/context/instagram_brand_strategy_profile.md` r.1–69.
- `content_agent/context/abordare-noua/` 01 (r.1–64), 02 (r.1–49), 03 (r.1–19), 04 (r.1–13), 05 (r.1–11), 06 (r.1–18).
- `content_agent/context/` (fără `preferinte.md`): `content_strategy.md` r.1–168, `tone_of_voice.md` r.1–100, `identitate_vizuala.md` r.1–76, `reguli_imagini.md` r.1–60, `limba_romana_beauty.md` r.1–82, `brand.md` r.1–82, `audience.md` r.1–36, `hashtaguri.md` r.1–18, `haine_folosite.md` r.1–48, `plan_continut.md` r.1–197.
- `content_agent/prompts/` (toate 8): `README.md` r.1–64, `director_marketing.md` r.1–154, `instagram_photo_prompt.md` r.1–143, `instagram_post_prompt.md` r.1–114, `instagram_carousel_prompt.md` r.1–164, `instagram_reels_prompt.md` r.1–102, `instagram_stories_prompt.md` r.1–117, `studio_campanie.md` r.1–94.
- `.claude/agents/` (toate 14): `auditor-reguli`, `agent-carusel`, `agent-postare`, `agent-poza`, `director-marketing`, `agent-reels`, `agent-stories`, `creative-director`, `visual-designer`, `auditor-copywriting`, `verificator-fapte`, `verificator-imagini`, `research`, `arbitru`.
- `content_agent/delegari/jurnal-delegari.md` r.1–25; `content_agent/delegari/cereri/README.md` r.1; cererea de azi r.1–19; `content_agent/audit/00-cererea-andreei-full-project-audit.md` r.1–140; `content_agent/audit/2026-11-15-audit-reguli-complet.md` r.1–173.

**Din text primit în context, nu cu `Read`:** `content_agent/CLAUDE.md` (integral, încărcat în conversație); numerele de rând din el (r.19, 25, 45, 56, 58, 151–173, 165) le-am luat cu `Grep`; celelalte trimiteri la el, prin titlu.

**Parțial:**
- `content_agent/context/preferinte.md`: r.1–32 (antetul), r.353–356, r.548–559, r.740–971 cu `Read`; grep pe tot fișierul (hashtag, ghilimele, «dumneavoastră», pilon, 80/20, Canva, Threads, «Tip»). Necitit: r.33–352, r.357–547, r.560–739 (fișier «la nevoie»; REGULI-COMUNE.md §4).
- `content_agent/audit/2026-11-15-audit-reguli-lot-2.md` r.1–40 (context pentru comparație).

**Necitite (motiv):** `outputs/` (interzis; `Glob` pentru existență: toate fișierele din `outputs/` citate în regulile citite există, inclusiv `outputs/rapoarte/2026-09-29-plan-crestere-instagram.md`, `…2026-11-12-retentie-si-follow.md`, `outputs/planuri/2026-11-16_11-22-ciorna-plan.md`, `outputs/carusele/2026-10-05-calendar-sephora-prompturi-coperta.md`); `knowledge/` (nu e fișier de reguli; `Glob` pentru `swatch-magazin/`, `produse_incercate.md`, `profilul_meu.md`, `good_posts.md`, `examples/2026-11-14-hook-uri-primele-2-secunde.md`); `.claude/agents-retrase/` (retrase, doar existența); celelalte rapoarte din `audit/` și celelalte cereri din `delegari/cereri/` (nu sunt reguli).
**Citit în plus (regula «aplicabilă într-un document necitit»):** `delegari/jurnal-delegari.md` și `audit/2026-11-15-audit-reguli-complet.md` (pentru comparația cerută de orchestrator).

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ (pct. 1: `instagram_carousel_prompt.md` r.130 vs `instagram_post_prompt.md` r.58; pct. 2: `identitate_vizuala.md` r.54 vs `reguli_imagini.md` r.11; pct. 12: `verificare.md` r.76 vs r.71)
- Reguli învechite: ✗ (pct. 2, 4, 5, 10, 11, 13; pct. 9 pentru adnotări)
- Ordinea de prioritate indicată pentru fiecare conflict: ✓ (pct. 1, 2, 3, 6, 12, 15, 16 au câștigător; pct. 7 și Grupa 4 nu se decid după ordine)
- Dubluri care pot diverge: ✗ (pct. 1, 2, 3, 12: aceeași regulă în 5–13 locuri)
- Trimiteri rupte: ✓ (toate fișierele citate există; vezi secțiunea C) / trimiteri imprecise sau incomplete: ✗ (pct. 4: enumerarea 01–05; pct. 14: arbore)
- Reguli imposibile: ✓ (nimic cerut care să nu se poată face; observația `haine_folosite.md` din raportul anterior rămâne neschimbată)
- Sursă și statut: ✗ (pct. 7: reguli ale ei fără loc și una cu statut «așteaptă acordul» de 19 zile; pct. 11: trimitere la plan parțial anulat); ✓ pentru deciziile 14–15.11 din `preferinte.md`; NEVERIFICAT: textul aplicat = textul aprobat
- Aceeași sarcină, instrucțiuni diferite: ✗ (pct. 1 hashtag-uri, pct. 3 conținutul Fișei de surse, pct. 12 ultimul slide)
- Pasul 0 (tip → surse): ✓ regulile Pasului 0 nu se bat între ele și cu restul (`CLAUDE.md` «Selecția informațiilor», pct. 1–7; `REGULI-COMUNE.md` §5–6; `verificare.md` §0; `director_marketing.md` r.3, r.123); ✗ doar copiile câmpului RUBRICA (pct. 3) și lista de tipuri de la director (pct. 13)
- Rubrici vs formate (cererea ei inițială): ✓ aceleași 5 nume în `00-CITESTE-ma.md` r.9, `02`, `content_strategy.md` r.15/98, `director_marketing.md` r.103, `director-marketing.md` r.53; formatul și tipul rămân axe separate; ✗ pct. 10 (resturi «tip» = format)
- Fiecare agent primește aceleași informații strategice de bază (cererea ei inițială, pct. 6): ✓ toate cele 14 fișe cer `GRESELI`, `00-CITESTE-ma.md`, `REGULI-COMUNE.md` în prima propoziție; ✗ doar câmpul RUBRICA lipsește din 5 fișe (pct. 3)
- Fără mențiuni ale vechii abordări (cererea ei din 14–15.11): ✗ doar adnotările (pct. 9), `plan_continut.md` r.35 și r.3 (pct. 5)
- BLOCANT marcat: ✓ (niciun conflict nerezolvabil în siguranță; Studio vs recognoscibilitate e decizie a ei, nu oprește fluxul)
- Nu am modificat reguli; nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓
- Citire completă: lista obligatorie din fișă ✓; NEVERIFICAT: text aplicat vs aprobat, `preferinte.md` (parțial), coloanele din log, `knowledge/` → fără verdictul CURAT

## E. Pentru orchestrator
CONFLICTE, 0 BLOCANT. Verificare completă pe lista obligatorie din fișă; NEVERIFICAT: text aplicat vs aprobat (fără git), `preferinte.md` r.33–352 / 357–547 / 560–739, coloanele din `outputs/log.md`, `knowledge/`.

- 17 puncte de tratat prin protocol (text exact de aprobat de Andreea înainte de aplicare; nimic nu se șterge fără aprobare). Cele mai multe sunt rămășițe ale deciziilor ei deja aprobate (pct. 1, 2, 3, 6, 10, 16): aplicarea lor completă nu cere decizie nouă, doar completarea locurilor omise.
- Fără aprobare (evidență, `orchestrator.md` r.12): pct. 17 (`STARE.md` r.19), după aplicarea celorlalte.
- 5 decizii ale ei în Grupa 4.
- Recomandare de proces: la fiecare aprobare, grep pe formularea veche în tot repo-ul înainte de «aplicat», și o rulare a mea pe lot după fiecare serie (pasul 5 din protocol). După aplicarea punctelor, rulez din nou pe lotul atins.
