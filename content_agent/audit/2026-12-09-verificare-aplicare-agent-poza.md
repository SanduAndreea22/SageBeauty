# Verificare după aplicare (pasul 5 din protocol): `agent-poza` citește doar fișa, promptul și pachetul (cererea 363)

Data: 2026-12-09. Autor: `auditor-reguli`. Cererea: `content_agent/delegari/cereri/2026-12-09-auditor-reguli-verificare-agent-poza.md` (citită integral, nemodificată). Referință: `audit/2026-12-09-agent-poza-fisa-skill-pachet.md` (citit integral, rd. 1–300). Lot: `.claude/agents/agent-poza.md`, `content_agent/prompts/instagram_photo_prompt.md`, `content_agent/orchestrator.md` (bulletul «Pachetul `agent-poza`», rd. 70).
**Nu am modificat nicio regulă, fișă, prompt sau fișier din `outputs/`. Am scris doar acest raport.**

**VERDICT: CONFLICTE (minore), fără BLOCANT. VERIFICARE INCOMPLETĂ: nu dau CURAT** (lista de citit obligatorie din fișa mea nu a fost parcursă integral; secțiunea 5).

## 0. Pe scurt
1. Textele aprobate sunt aplicate: F0–F8, P1–P10 și bulletul din orchestrator corespund raportului (cu mici diferențe la punctele 1.1–1.2). Abaterea aprobată «Format 4:5.» e în 3b, punctul 29.
2. Trimiterile «3b, punctul N» duc corect, cu o singură excepție de conținut: prompt rd. 66 «față rotundă» (punctul 2.1).
3. Contradicția C2 (cine scrie descrierea) e NEREZOLVATĂ, așa cum a spus și `preferinte.md` rd. 1624: așteaptă textul exact aprobat (punctul 3.1).
4. Un punct NOU: șablonul scurt cu produse nu mai e identic în `agent-poza`, `agent-postare`, `agent-carusel` și sursa lui (punctul 4.1).

## 1. (1) Textele aplicate = textele din raport
Comparat prin citirea ambelor texte, punct cu punct (nu cu un instrument de diferență pe caractere).

| Text | Unde | Statut |
|---|---|---|
| F0 (`tools: Read, Write, Edit, Grep`; «Citește doar fișa, promptul de poză și pachetul.») | agent-poza.md rd. 3–4 | ✓ aplicat |
| F1 (citirea, rd. 7) | rd. 7 | ✓ cu diferența 1.1 |
| F2 | rd. 13 | ✓ |
| F3 (7 trimiteri) | rd. 16–21 | ✓ |
| F4 (§3 scurt, 10 puncte) | rd. 24–34 | ✓ |
| F5 (blocul 3b, 37 de puncte) | rd. 36–86 | ✓ în ansamblu; abaterea aprobată la punctul 29 («Format 4:5.», rd. 76) |
| F6 (§4 pachet; «Primești») | rd. 89–92 | ✓ |
| F8 (§6) | rd. 107–111 | ✓ |
| P1–P10 | prompt rd. 4, 5, 7, 9, 22, 27, 30, 41–42, 65–66, 75–76, 123 | ✓ aplicate |
| 2.C (pachetul) | orchestrator.md rd. 70 | ✓ aplicat identic cu textul din raport |
| Î7 (fără skill separat) | `.claude/skills/` are doar `verificator-fapte`, `editor-carusel`, `auditor-copywriting` | ✓ |
| Î6 (fața și mâna rămâne deschisă) | nicio regulă nouă în fișă sau prompt; `preferinte.md` rd. 1624 o ține deschisă | ✓ |

**1.1 (formal) Rd. 7 al fișei se termină fără punct.** Raportul are `…<regula B>».` (cu punct după ghilimele); fișa are `…<regula B>»` și nimic după. Corectură: adaugă «.» la sfârșitul rd. 7, în `.claude/agents/agent-poza.md`.

**1.2 (diferență de stil, nu de text) Prompt rd. 66** are «ochi cazuti, fata rotunda» fără diacritice, ca restul promptului vechi; textul din P8 era cu diacritice. Nu schimbă sensul. Nicio corectură cerută.

## 2. (2) Trimiterile «3b, punctul N»
Verificate toate cele din fișă (rd. 16, 18, 19, 20, 21, 26, 28, 29, 32, 34, 3b rd. 51, 52, 64, 76, 83) și din prompt (rd. 5, 7, 9, 22, 41–42, 65–66). Duc la punctul potrivit: 5 = rubrica; 12 = ce nu inventezi; 13 = terminologia; 18 = textul de pe imagine; 19 = descrierea; 21 = pe imagini; 23 = două interpretări; 24–33 = imagini; 28 = fața ei; 29 = metoda; 30 = nivelul de detaliu; 31 = machiaj și haine; 33 = imagine cu greșeli. «Punctele 7–12» (în 19) și «7–8 și 10» (în prompt rd. 22) sunt corecte.

**2.1 (NOU, minor) Prompt rd. 65–66 trimite la «3b, punctul 31 (ochi albastri, ochi căzuți, față rotundă; …)», dar punctul 31 nu conține «față rotundă».** Raportul de referință (C6) a lăsat deliberat afară «Forma feței» din 3b (recomandare de aplicație, «punct de plecare, nu adevăr absolut»); textul P8, aprobat, a păstrat totuși cuvintele în paranteză. Prompt și 3b nu spun același lucru. Corectură propusă (decide Andreea): în `prompts/instagram_photo_prompt.md` rd. 66, scoate «, fata rotunda» (varianta recomandată, ca 3b să rămână singura sursă) SAU adaugă «față rotundă» în 3b, punctul 31 din `.claude/agents/agent-poza.md` rd. 78.

## 3. (3) Rămășițe de lectură și text vechi
**Prompt rd. 22–24, 69–70, 77–81 (cele numite în cerere):** nu mai sunt. Locurile lor azi: rd. 22 (notele vin în pachet), rd. 65–66 (3b, punctul 31), rd. 75–76 («din `good_posts.md` din pachet»). Nu am găsit în prompt nicio instrucțiune «citește» spre un fișier din afara pachetului. Trimiterile rămase (rd. 5, 9, 16, 55, 67–69, 73–74, 115–118, 127) arată proveniența unui fapt, iar bannerul P1 (rd. 4) spune că nu sunt lecturi. Două reziduuri mici:
- **3.2 (minor) Prompt rd. 26–28:** «ii propui un plan nou la cererea ei» vs fișă rd. 25 și 3b, punctul 17: «ceri plan nou prin orchestrator». Agentul nu propune planuri (le face directorul). Corectură propusă: «ceri plan nou prin orchestrator, la cererea ei», în `instagram_photo_prompt.md` rd. 27–28.
- **3.3 (minor) Prompt rd. 67–68:** «la slide-urile cu produse promptul e scurt» e vorbire de carusel, într-un prompt de poză singură; 3b, punctul 29 spune «la mai multe imagini». Corectură propusă: «la imaginile cu produse promptul e scurt», în `instagram_photo_prompt.md` rd. 67–68.

**3.1 (NEREZOLVAT, cunoscut) C2: cine scrie descrierea.**
- A: «Scrii textul scurt de descriere pentru Instagram (când Andreea postează doar poza)» (`agent-poza.md` rd. 20); 3b, punctul 19: «o scrii când Andreea postează doar poza, fără postare completă» (rd. 64); `agent-postare.md` rd. 74 (3b, punctul 24): «Pentru poza singură fără postare completă, textul scurt de descriere îl scrie `agent-poza`».
- B: «`agent-poza` scrie doar promptul imaginii și descrierea, cu textul exact primit de la tine» (`agent-postare.md` rd. 80, 3b, punctul 28; la fel `prompts/instagram_post_prompt.md` rd. 54). La poza singură cu text-hook, `agent-postare` scrie deja caption-ul de 2–4 propoziții (`agent-postare.md` rd. 74), deci apar două texte pentru aceeași postare.
- Statut: Andreea a hotărât (Î2: «descrierea doar când postez poza singură, fără postare completă»), iar `preferinte.md` rd. 1624 trece alinierea ca de făcut «după aprobarea ei pe text exact». Textul exact nu e încă aplicat. Corectura propusă în raportul de referință (C2): `instagram_post_prompt.md` rd. 54 și `agent-postare.md` rd. 80 → «`agent-poza` scrie doar promptul imaginii, cu textul exact primit de la tine; descrierea o scrie doar când nu există caption de la `agent-postare`». Nu e BLOCANT (decizia ei există). NEVERIFICAT până la aplicare.
- Neclar și în fișa `agent-poza`: «postare completă» nu e definită. La poza singură cu text-hook, ea postează «doar poza», dar are caption de la `agent-postare`. De precizat în același lot, în 3b, punctul 19.

**3.4 (minor) Formatul livrării, `agent-poza.md` rd. 94:** «`PROMPT DE POZA (…)` și `TEXT SCURT PENTRU DESCRIERE`» fără condiție, în timp ce rd. 20, 3b punctele 19 și 34 spun «când e cazul». Corectură propusă: rd. 94 → «… și, când e cazul (3b, punctul 19), `TEXT SCURT PENTRU DESCRIERE`», în `agent-poza.md`.

**Fișierele comune, neactualizate (cunoscut, amânat de ea «la sfârșit»; `preferinte.md` rd. 1625):** `REGULI-COMUNE.md` §4 (excepția pentru `agent-poza`), `content_agent/CLAUDE.md` rd. 7 și tabelul «Loc unic», `GRESELI-CARE-NU-SE-REPETA.md` rd. 5 (azi menționează doar `editor-carusel`). Până atunci aceste fișiere încă spun că `agent-poza` citește tot ce spune fișa (listă veche), deci se bat cu fișa nouă. Nu le raportez ca BLOCANT: decizia ei le amână. Sunt tot NEREZOLVATE.

## 4. (4) Contradicții cu sursele și cu `agent-carusel` / `agent-postare`
**4.1 (NOU, dublă sursă care a început să diverge) Șablonul scurt cu produse.**
- `agent-poza.md` rd. 76 (3b, punctul 29): «…în afara celor din fotografie. Format 4:5.»
- `agent-postare.md` rd. 85 (3b, punctul 33) și `agent-carusel.md` rd. 82: același șablon, terminat la «…în afara celor din fotografie.», fără «Format 4:5.».
- Sursa lui (`context/reguli_imagini.md` §2B): fără «4:5» (Grep: 0 rezultate).
- Abaterea e aprobată (Î5), iar 4:5 apare oricum în `agent-postare.md` rd. 86 și 89 și `agent-carusel.md` rd. 86 (ca regulă generală, nu în șablon). Dar 3b, punctul 29 se declară «copie», iar raportul de referință (C3) a cerut ca blocurile de imagine să se actualizeze «în același lot». Corectură propusă (decide Andreea): ori adaugă «Format 4:5.» și în cele două fișe (și, dacă vrea, în `reguli_imagini.md` §2B), ori notează în 3b, punctul 29 că adaosul e doar al lui `agent-poza`. Fișiere: `agent-postare.md`, `agent-carusel.md`, `reguli_imagini.md`.

**4.2 (minor) Regula conflictului scrisă în patru locuri în fișa `agent-poza`**, cu formulări care diverg: rd. 7 (fără excepție), rd. 33 și rd. 37 (cu excepția `abordare-noua/` / decizie din 14.11+: «nu e BLOCANT»), rd. 104 (cu excepția și cu «BLOCANT doar între reguli la fel de noi»). Rd. 7 spune, fără excepție, «BLOCANT — CONFLICT REGULI» și se poate citi ca bătând excepția. Corectură propusă: rd. 7, ultima propoziție → «Dacă o regulă din context se bate cu 3b, aplici ce spune 3b în introducerea lui (rd. 37).» și păstrezi o singură formulare completă (rd. 37), în `agent-poza.md`.

**4.3 Compuneri verificate, fără conflict:** 3b, punctul 19 (2–4 propoziții, max 5 hashtag-uri, 2–3 emoji, fraza de trimitere în propoziții, 09.12) cu `agent-postare.md` rd. 74–75 ✓; cele 11 puncte (3b, punctul 22) cu `agent-postare.md` rd. 77 ✓ (aceleași exceptări «7, parțial 8»); blocul de fidelitate (3b, punctul 28) cu `agent-postare.md` rd. 84 ✓; «Produse reale pe imagini» (punctul 27) cu `agent-postare.md` rd. 83 ✓; «Nu se folosește la Studio» cu `REGULI-COMUNE.md` rd. 41 ✓; «Către `agent-poza`: doar textul de pe poză» (`agent-postare.md` rd. 118) cu 3b, punctul 18 și pachetul (8) ✓; pachetul `agent-poza` (orchestrator rd. 70) cu pachetele `agent-postare` (rd. 69) și `agent-carusel` (rd. 68) ✓ (diferențele sunt cele așteptate: fără `hashtaguri.md`, fără hook, cu livrările recente pentru machiaj). Nu am găsit alte contradicții cu `agent-carusel.md` în ce am parcurs (doar prin Grep, secțiunea 5).

## 5. Evidența citirii
**Citite integral cu `Read`:** cererea; `audit/2026-12-09-agent-poza-fisa-skill-pachet.md` (rd. 1–300); `.claude/agents/agent-poza.md` (rd. 1–113); `content_agent/prompts/instagram_photo_prompt.md` (rd. 1–133).
**Citite parțial (intervale):** `orchestrator.md` rd. 64–71 (bulletul tău, rd. 70, și pachetele vecine; restul prin Grep pe «agent-poza»/«Pachetul»); `.claude/agents/agent-postare.md` rd. 66–85 (+ rd. 118 prin Grep); `prompts/instagram_post_prompt.md` rd. 50–57; `context/preferinte.md` rd. 1619–1625; `REGULI-COMUNE.md` rd. 36–45 (+ Grep pe «Excep»); GRESELI doar prin Grep («Excep», rd. 5).
**Doar prin Grep (rânduri potrivite):** `agent-carusel.md` (rd. 49, 70, 82, 86), `reguli_imagini.md` (0 potriviri pe «4:5»), restul `.claude/`, `prompts/`, `context/` (căutare «agent-poza» / «instagram_photo_prompt»). O căutare mai largă a fost oprită de limita de timp a instrumentului; am refăcut-o pe foldere separate (`.claude`, `prompts`, `context`, fișierele comune), deci acoperirea e completă pentru aceste foldere; `outputs/` nu a fost căutat (nu e în sarcină).
**În context, nedeschis:** `content_agent/CLAUDE.md` (dat de sistem), `/CLAUDE.md` din rădăcină, fișa mea.
**Necitite (motiv):** `GRESELI-CARE-NU-SE-REPETA.md` (integral), `abordare-noua/00`–`07`, `REGULI-COMUNE.md` (în afară de rd. 36–45), `verificare.md`, `unelte.md`, `context/instagram_brand_strategy_profile.md`, restul `context/` (`reguli_imagini.md`, `identitate_vizuala.md`, `tone_of_voice.md`, `content_strategy.md`, `limba_romana_beauty.md`), restul `prompts/`, restul fișelor din `.claude/agents/`, tot `.claude/skills/`: cererea e despre aplicarea la `agent-poza`, iar sursele fiecărui punct din 3b au fost citite la pasul 1 (raportul de referință, secțiunea 8). Nu le-am recitit în această rulare. `outputs/`: nu era în sarcină.
**NEVERIFICAT:** (1) Că fiecare punct din 3b e identic caracter cu caracter cu textul din raport (am comparat prin citire; diferențele găsite sunt cele de la 1.1–1.2 și abaterea aprobată). (2) Că textul din 3b e încă la zi față de surse (sursele nu au fost recitite azi). (3) Contradicții cu fișa `agent-carusel` dincolo de rd. 49, 70, 82, 86 (doar Grep). (4) Surse neconfirmate, cu statut deschis la ea: 3b, punctul 4 (ș/ț cu virgulă, `preferinte.md` 07.12), punctul 19 «fără liste de produse sau nuanțe» (`verificare.md` rd. 54) și «fără dată în sursă» la punctul 30 (Î8). (5) Că o rulare reală a agentului cu fișa nouă funcționează (netestat).

## 6. Constatările pe grupe
**Confirmate direct în sursă:** 1.1 (rd. 7 al fișei, fără punct); 2.1 (prompt rd. 66 vs 3b punctul 31, rd. 78); 3.1 (`agent-poza.md` rd. 20, 64; `agent-postare.md` rd. 74, 80; `instagram_post_prompt.md` rd. 54; `preferinte.md` rd. 1624); 3.2 (prompt rd. 27–28 vs fișă rd. 25); 3.3 (prompt rd. 67–68); 3.4 (fișă rd. 94 vs rd. 20, 64, 83); 4.1 (`agent-poza.md` rd. 76 vs `agent-postare.md` rd. 85, `agent-carusel.md` rd. 82, `reguli_imagini.md`: Grep); 4.2 (fișă rd. 7, 33, 37, 104); bulletul din orchestrator identic cu 2.C; fișierele comune neactualizate (`preferinte.md` rd. 1625).
**Neconfirmate:** secțiunea 5, NEVERIFICAT 1–5.
**Ipoteze:** (1) 4.1 nu produce probleme de format, fiindcă 4:5 e cerut și în 3b, punctul 30 și în §6; netestat. (2) Alinierea C2 se face cu textul din raportul de referință; Andreea nu l-a aprobat încă pe text exact.
**Decizii care îi aparțin Andreei:** 2.1 (scoți «față rotundă» din prompt sau o adaugi în 3b); 3.1 (textul exact pentru `instagram_post_prompt.md` rd. 54, `agent-postare.md` rd. 80 și definiția «postare completă»); 4.1 (propagi «Format 4:5.» sau nu); 4.2 și 3.2–3.4 sunt corecturi de redactare, tot cu aprobarea ei pe text exact (pasul 3 din protocol); fața și mâna în cadru (rămâne deschisă); momentul aplicării fișierelor comune.

## 7. Lista punctelor, cu statut (față de raportul de referință)
- C1 (GRESELI 15 în fișă): REZOLVAT (3b, punctul 23).
- C2 (descrierea): NEREZOLVAT (3.1).
- C3 (dublă sursă a regulilor de imagine): PARȚIAL (rândurile din «Loc unic» nu sunt aplicate; apare 4.1).
- C4 (machiajul): REZOLVAT (pachetul, punctul 9, în fișă rd. 90 și orchestrator rd. 70).
- C5 (lista cu diacritice): REZOLVAT (3b, punctul 32).
- C6 (`profil_frumusete.md`): REZOLVAT, cu NOU 2.1.
- C7 (rămășițe de «citește»): REZOLVAT (P1–P10), cu NOU 3.2–3.3.
- C8 («Format 4:5.»): REZOLVAT (abatere aprobată), cu NOU 4.1.
- C9 (fața și mâna): rămâne deschisă, cum a hotărât ea.
- C10 (puncte fără dată): rămâne marcat, neconfirmat.
- C11 («Doar beauty» vs postări personale): neschimbat, în așteptarea alinierii `content_strategy.md` / `brand.md`.
- Fișierele comune: NEREZOLVATE, amânate de ea.
- NOU: 1.1, 2.1, 3.2, 3.3, 3.4, 4.1, 4.2.

## 8. Reguli verificate (✓ / ✗ / nu se aplică)
- Fișa mea §3 pct. 1, 3, 10 (nu modific reguli, scriu doar în `audit/`, fără git): ✓. Pct. 2 (nu citesc `outputs/`): ✓. Pct. 4 (domeniul din cererea ei, neextins): ✓. Pct. 5, 9, 11 (semnalez, citate cu fișier:rând și corectură, pasul 5 pe lot): ✓.
- Pct. 6–7 (BLOCANT): ✓, niciun conflict între reguli la fel de noi; 3.1 și 4.2 sunt acoperite de decizia ei (Î2) sau de regula 14.11 (fișierul vechi se actualizează).
- Pct. 8 (nu formulez experiențe): nu se aplică.
- Pct. 12 și §6 pct. 1–4 (evidența, NEVERIFICAT în verdict, fără CURAT): ✓ (secțiunea 5; verdict «VERIFICARE INCOMPLETĂ»).
- §2 pct. 11 (Pasul 0): ✓ (3b, punctele 6–11 neschimbate față de pasul 1).
- §6 pct. 5 (fiecare conflict are citate, fișier:rând, corectură): ✓ pentru 2.1, 3.1, 3.2, 3.3, 3.4, 4.1, 4.2.
- §6 pct. 7 (n-am modificat nicio regulă, n-am atins `outputs/`): ✓.
- §6 pct. 8 (statut pe fiecare punct din raportul anterior; raportul anterior nesuprascris): ✓ (secțiunea 7; raportul de referință neatins).
- GRESELI 24 (NEVERIFICAT ≠ bun): ✓.
