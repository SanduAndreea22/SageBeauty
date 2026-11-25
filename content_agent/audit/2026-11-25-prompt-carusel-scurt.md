# Propunere: promptul scurt `instagram_carousel_prompt.md` (cerere Andreea, 25.11.2026: «Hai sa facem si prompt bine pentru carusel»)

**Natura raportului:** sarcină de redactare, nu audit. Nu am modificat nimic în repo; scriu doar acest raport. Cererea: `content_agent/delegari/cereri/2026-11-25-auditor-reguli-prompt-carusel.md`.

**Verdict: CONFLICTE (rezolvabile; niciun BLOCANT) și VERIFICARE INCOMPLETĂ** (vezi F). Textul propus (A) e complet. Promptul actual are 163 de rânduri, textul propus are ~95. Șase pasaje depind de decizia Andreei (D1–D6); două modificări din fișa `agent-carusel.md` sunt consecințe ale cererii ei (punctul 3: formatul într-un singur loc) și cer aprobare prin protocol (D4).

---

## A. TEXTUL COMPLET AL PROMPTULUI (de pus în `content_agent/prompts/instagram_carousel_prompt.md`, doar după aprobare)

Marcajele `[DECIZIE Dn]` arată pasajele care depind de ea (secțiunea D); se șterg la aplicare. Titlurile «Structura» și «Format de livrare» rămân neschimbate, fiindcă alte fișiere trimit la ele (secțiunea E).

````markdown
# Agent 4 — Generator de carusel (Instagram)

> **Lista de citit și ordinea:** fișa `.claude/agents/agent-carusel.md`, secțiunea 4 (loc unic). Aici sunt metoda, structura, regulile de imagine și formatul de livrare. `[DECIZIE D6]` La TIP: STUDIO scrii doar textele; prompturile de imagine, lista de litere și alt textul nu se scriu după acest fișier (fișa, §3; `REGULI-COMUNE.md` §6; `prompts/studio_campanie.md`).

## Idee, brief, argument
- **Brief de la director:** dacă itemul din planul activ are un brief (câmpul „Brief”, fișier în `outputs/briefuri/`), îl citești primul; obiectivul, mesajul, hook-ul și faptele din el au prioritate față de alegerile tale.
- **Un singur mesaj principal pe carusel.** Dacă ideea are două mesaje, alegi unul și îl propui pe celălalt ca idee separată.
- **Argumentul înainte de slide-uri (Andreea, 11.10):** înainte să scrii textele, scrii în fișier, în 3 propoziții: teză → motivul (EXPERIENȚĂ/MIXT: dovada din `knowledge/`; EDUCAȚIONAL: cunoștință general acceptată sau [F] din raportul `research`, dacă există) → concluzia. Textele de pe slide-uri sunt propoziții întregi, în română vorbită, nu fragmente completate într-un șablon; fiecare verdict sau concluzie e precedat de propoziția care îl justifică (un „deci” / „de-aia” trebuie să fie adevărat logic); fără întrebări fără complement („Ce observ?”), fără sensuri duble (GRESELI 1). Nu scrii „sursa nu spune mai mult” fără căutarea din pasul 1 al fișei (toate mențiunile produsului, nu doar blocul principal; ex.: motivul „nu rezonează cu fondul MUP” pentru Estée e în clarificarea din 02.10). Închei cu un „Test argument”: pentru fiecare verdict, propoziția care îl justifică.
- Fiecare slide se înțelege singur: `context/limba_romana_beauty.md`, 4c.

## Structura (doar la carusel CU TEXT PE IMAGINI; mai multe poze fără text pe imagini = postare, 17.10)
**Numărul de slide-uri (LOC UNIC; Andreea, 14.11.2026: «la slide-uri ar trebui sa nu existe o regula in care sa spunem cate slide-uri trebuie»):** il aleg directorul la brief si executantul, dupa idee, **fara minim sau maxim fixat**; un slide exista doar daca spune ceva (fara umplutura). Raman: text pe imagini si imagine pe fiecare slide, un sfat/o idee pe slide, testul coperta + ultimul slide. Celelalte fisiere trimit aici.

1. **Slide 1 — coperta:** imagine puternică (rezultatul, problema vizibilă sau o comparație) + titlu scurt care e hook-ul — o problemă pe care publicul o recunoaște pe loc (`tone_of_voice.md`, „Hook-uri”).
2. **Slide-urile din mijloc:** câte un sfat/punct pe slide, fiecare cu o imagine care **arată exact sfatul de pe el** (nu o imagine generică de beauty pusă lângă text).
3. **Un slide „înainte și după” sau „greșit vs corect”, UNDE SE POTRIVEȘTE ideii** (nu obligatoriu): imagine împărțită în două, cu etichetă clară pe fiecare parte. Imaginea e ilustrație de stil, nu dovadă sau rezultat real (`reguli_imagini.md` §1; `identitate_vizuala.md`, regula 2).
4. **Penultimul slide — rezumat rapid, făcut să fie salvat; OPȚIONAL** (la alegerea directorului/executantului; nu se pune dacă ar repeta doar ce s-a văzut): toate punctele într-o listă scurtă, peste o imagine liniștită (ex.: blat cu produsele, lumină naturală), fără altă cerere peste întrebare; salvarea apare doar dacă e acțiunea principală din brief (o singură acțiune; `verificare.md`, „Rolul postării”).
5. **Ultimul slide — încheiere, cum cere brief-ul** (concluzie, verdict sau întrebare; locul întrebării, dacă există, îl alege directorul la brief: `context/tone_of_voice.md`, „Intrebarea finala si fraza de trimitere”), cu imagine, nu doar text. `[DECIZIE D2]`

**Structura din curs: hook → valoare → re-hook → payoff → încheiere** (payoff = răspunsul pentru care a rămas, dat clar înainte de încheiere).
- **Re-hook la mijloc:** un slide din mijloc **redeschide curiozitatea** prin conținut (o surpriză, un contrast, o schimbare de direcție), nu printr-un anunț scris pe imagine. Nu promite ce nu livrează.
- **Retenție (Andreea, 11.10):** interesul vine din conținut: subiect, fapte/experiențe, o poveste care se leagă de la un slide la altul. Slide-ul 2 dă deja un răspuns util complet. Fără „Urmează…” pe imagini (GRESELI 10).
- **Firul caruselului:** slide-urile se leagă prin conținut; dacă sunt numerotate („5 greșeli”), coperta spune câte sunt; toate folosesc același cuvânt pentru puncte (greșeli / pași / mituri); rezumatul are un titlu; întrebarea (dacă brief-ul o pune) numește exact la ce răspunzi („Tu pe care greșeală o faci? Scrie-mi numărul, 1-5”), nu pronume vagi. Test: coperta + ultimul slide se înțeleg singure și promit același lucru (`verificare.md` §3, „Firul”).

## Ce livrezi pentru fiecare slide
- **Tipul de compoziție** (prim-plan față / macro textură / produs pe blat / split greșit-corect / mână în acțiune) — nu același tip de două ori la rând.
- **Descrierea imaginii**, gata de copy-paste în ChatGPT (în română): ce se vede exact, unghi, lumină, culori, unde rămâne spațiu liber pentru text. La același nivel de detaliu ca exemplul din `instagram_photo_prompt.md`; la slide-urile cu produse: metoda din `context/reguli_imagini.md` §2B (prompt scurt).
- **Textul exact de pe imagine** și **unde stă** (ex.: treimea de sus, peste fundal). Textul se cere direct în prompt, între ghilimele, cu poziția și stilul lui, în română, iar promptul descrie și zona liberă pentru text (`reguli_imagini.md` §2B). Fără limită de cuvinte (GRESELI 7).
- **Lista cuvintelor cu ă, â, î, ș, ț** de confirmat pe imagine, lângă fiecare prompt cu text (`reguli_imagini.md` §5).

## Reguli pentru prompturile de imagine
- **Art direction «Beauty Editorial» (Andreea, 19.11.2026; textul ei: `context/abordare-noua/07-art-direction-beauty-editorial.md`):** `[DECIZIE D1]` înainte de prompturi scrii în fișier: conceptul vizual al caruselului, compoziția fiecărui slide, fotografia necesară și elementele grafice comune (`abordare-noua/07`, «Proces»). Reguli: fiecare slide are compoziție diferită; titlul nu stă în aceeași poziție pe toate; produsul e elementul central; fără aspect de template; fără aglomerare cu text; produsul fidel pozei de referință. Estetica din `07` (paleta, studio photography, luxury) și direcția cu cele 5 concepte sunt exemple, nu obligație.
- **Repeți în fiecare prompt elementele fixe:** format vertical 4:5, lumina după rubrică și brief (`abordare-noua/03`; implicit lumină naturală, temperatura după idee), tonul paletei din `identitate_vizuala.md`, realism (pori, textură reală, nu airbrushed) și „nu schimba trăsăturile feței din poza de referință” când apare fața — generatorul nu ține minte stilul de la un slide la altul.
- **Fiecare prompt cere O SINGURĂ imagine, nu un colaj.** Adaugi mereu: „o singură imagine, nu un colaj sau grid cu mai multe casete”. **Excepție:** slide-ul split greșit/corect, unde ceri explicit „o singură imagine împărțită vertical în două jumătăți”, și nimic în plus.
- **Mâini în cadru (Andreea, 22.10):** la imaginile cu fața ei nu pui mâini în cadru (AI-ul le deformează); mâinile apar doar când sunt esențiale și atunci cu «cinci degete bine formate pe fiecare mână».
- **Textele mici de pe obiectele din fundal** (citate pe cană, bilețele, titluri de cărți) sunt ok (Andreea, 23.09; le-a păstrat intenționat pe coperta din 23.09); nu le interzici în prompt, doar să rămână mici și în fundal, fără să concureze cu textul slide-ului.
- **Restul regulilor de imagine** sunt în `reguli_imagini.md` (produse reale la orice tip și poza lipsă §5b; aceeași suprafață pe tot setul §2C; text greșit pe imagine și retușul unei litere §4; verificarea imaginilor §5) și în `identitate_vizuala.md` („Toate imaginile = prompturi pentru ChatGPT”, excepțiile, blocul de fidelitate a feței).

## Format de livrare
```
FIȘA DE SURSE (la începutul fișierului): TIP: … / SURSE FOLOSITE (cu rol): … / SURSE EXCLUSE: … / RUBRICA: … / EXPERIENTE PROPUSE: <propozițiile marcate> / nu
ARGUMENT (3 propoziții: teză → motiv → concluzie)
CARUSEL: [titlul intern] — MESAJ PRINCIPAL: [o propoziție]
VARIANTE HOOK (minimum 5, directorul alege): [1…5]
ART DIRECTION (înainte de prompturi): concept vizual: … / compoziție pe slide: … / fotografia necesară: … / elemente grafice comune: …

SLIDE 1 (coperta) — HOOK: [tipul folosit] — COMPOZIȚIE: [tip]
Încarci: [calea pozei de referință din `knowledge/poze/` sau «nimic»]
Imagine: [prompt complet în română, pentru ChatGPT]
Text pe imagine: [textul exact] — poziție: [unde]
Litere de confirmat: [cuvintele cu ă, â, î, ș, ț]

SLIDE 2 — COMPOZIȚIE: [tip]
Încarci: [...]
Imagine: [...]
Text pe imagine: [...] — poziție: [...]
Litere de confirmat: [...]

... (până la ultimul slide; marchează slide-ul GREȘIT vs CORECT, REZUMAT și ÎNTREBAREA, dacă brief-ul o pune)

TEST ARGUMENT: [pentru fiecare verdict, propoziția care îl justifică]

CAPTION IG: [O SINGURĂ FRAZĂ; excepție: carusel de recenzie a unui produs = 2 propoziții. Lungimea, emoji și ce nu repetă din imagini: `context/tone_of_voice.md`, „Caption IG” (loc unic); fără liste de produse/nuanțe (rămân în alt text)]
HASHTAG-URI IG: [max 5, alese liber, cu legătură cu contul: `context/tone_of_voice.md`]
Prima frază din caption: [conține cuvintele pe care le-ar căuta publicul — doar din faptele ei, ex. „ten gras”, numele produselor/brandurilor reale — în vocea ei, fără liste de cuvinte]
Fraza de trimitere: [opțională; `tone_of_voice.md`, „Intrebarea finala si fraza de trimitere”]
Alt text: [câte o propoziție pe imagine/slide, despre ce se vede]

VARIANTA TIKTOK (aceleași imagini, photo mode):
Titlu: [scurt, max ~60 caractere, 1 emoji, într-o formulare DIFERITĂ de coperta (GRESELI 22)]
Caption: [1-2 propoziții scurte; întrebarea, dacă brief-ul o pune în caption, intră în ele]
Hashtag-uri: [max 5, alese liber, cu legătură cu contul: `context/tone_of_voice.md`]
Sunet: [melodie propusă `[DE APROBAT]`: "Titlu" – Artist (existența o verifică Andreea în aplicație); volum mic; alternativă: sunet original]

LISTA FRAZELOR LA PERSOANA I, CU SURSA: [goală la EDUCAȚIONAL]
Verificare: ✅ … (✅ doar dacă nu a rămas nimic NEVERIFICAT)
Sfaturi/idei spuse: [3–5 cuvinte-cheie]
```
````

Observații despre A:
- Art direction (A, secțiunea «Reguli pentru prompturile de imagine», primul punct, de la «înainte de prompturi scrii…» până la «…nu obligație») e **cuvânt cu cuvânt** pasul 5 din fișa `agent-carusel.md` rd. 19 (verificat caracter cu caracter la citire; textul propus la punctul 4 al cererii). Diferă doar prefixul propriu promptului («Art direction «Beauty Editorial» (Andreea, 19.11.2026…)»), nu textul regulilor.
- Câmpurile **adăugate în format** (`Încarci:`, `Litere de confirmat:`, `ART DIRECTION`, Fișa de surse, `ARGUMENT`, `TEST ARGUMENT`, lista persoanei I, `Verificare`, `Sfaturi/idei spuse`) nu sunt reguli noi: fiecare există deja în fișa actuală (rd. 15, 18, 19, 21–22, 46), în `sablon-PENTRU-ANDREEA.md` (rd. 62, 66) și în `reguli_imagini.md` §5 (rd. 49). Lipseau din formatul din prompt, de aceea fișa îl completa cu «plus: …» (rd. 46).
- Am scris mai sus cu ortografia din prompturile existente doar acolo unde citez textul Andreei cuvânt cu cuvânt (rd. «Numărul de slide-uri», citat fără diacritice cum e în `preferinte.md`/`CLAUDE.md`); restul are diacritice. La aplicare, orchestratorul poate normaliza diacriticele doar în pasajele mele, nu în citatul ei.

---

## B. CE S-A SCOS ȘI UNDE RĂMÂNE (promptul actual → locul unde există regula)

Rândurile sunt din `prompts/instagram_carousel_prompt.md` actual (1–163). «Rămâne» = rămâne în A. Verificat direct în fișierele citite integral (F).

| Prompt actual | Statut | Unde există regula (fișier:rând sau secțiune) |
|---|---|---|
| 4 (ordinea citirii) | scos, înlocuit cu un rând de trimitere la fișă | `CLAUDE.md`, «Ordinea unică de citire» (primul bloc); fișa `agent-carusel.md` rd. 7 |
| 5 (Pasul 0, Fișa de surse) | scos | `CLAUDE.md`, «Reguli de continut», «Selecția informațiilor» (pasul 0, câmpurile); fișa rd. 15; `GRESELI` 17 (rd. 23); `verificare.md` rd. 17–18. Câmpul din Fișă rămâne în formatul din A |
| 7 (citește profilul) | scos | fișa rd. 7 (profilul e în rândul de sus al fișei); `CLAUDE.md`, «Prioritate la conflict» |
| 9 (nota „Curs”: `knowledge/curs/` doar la nevoie) | scos | **fără echivalent literal.** Efect păstrat prin fișă: lista ei de citit nu cere `knowledge/curs/`; formulele sunt în `tone_of_voice.md` (rd. 52–100) și `verificare.md`; „nimic inventat mai presus de orice formulă”: `REGULI-COMUNE.md` rd. 5–11. Vezi D5 |
| 11–12 (PLATFORME) | scos | `REGULI-COMUNE.md` §2 (rd. 17–18); câmpurile TikTok rămân în formatul din A; regula melodiei: `verificare.md` rd. 183–184 |
| 14–18 (a doua listă de citit) | scos | fișa rd. 35–43 (pașii 1, 2, 3, 5); `produse_incercate.md` doar la EXPERIENȚĂ/MIXT: fișa rd. 36; log, ultimele 7 postări: fișa rd. 16, 37; `CLAUDE.md`, «Reguli de continut» (nerepetare) |
| 20–23 (rol, „revistă făcută în baie”, imagine reală pe fiecare slide) | scos | fișa rd. 10–11; imagine reală pe fiecare slide: `identitate_vizuala.md` rd. 9–12 și `verificare.md` rd. 69–70 |
| 26 (slide-ul se înțelege singur) | scos, rămâne o linie de trimitere | `limba_romana_beauty.md` rd. 17 (4c); fișa rd. 56 |
| 28 (limba română naturală, «sens → frază») | scos | `limba_romana_beauty.md` rd. 5–25, 58–79; `GRESELI` 13 (rd. 19); `REGULI-COMUNE.md` rd. 6–10; fișa rd. 39 |
| 30–31 (argument, Test argument, grep după mențiuni) | rămâne, scurtat | fraza despre grep: fișa rd. 36 (pasul 1) + exemplul Estée rămâne în A |
| 33–38 (nu alegi ideea liber; plan activ; plan în ciornă) | scos | fișa rd. 16, 25; `CLAUDE.md`, «Ideea vine din planul aprobat»; `content_strategy.md` rd. 24–46 |
| 40–42 (brief de la director) | rămâne | prioritatea brief-ului față de alegerile executantului nu e în fișă: rămâne în prompt |
| 44–45 (un singur mesaj; celălalt, idee separată) | rămâne | «un singur mesaj»: fișa rd. 16, `tone_of_voice.md` rd. 15; «propune-l ca idee separată» doar aici |
| 47–60 (Structura, număr slide-uri, 5 puncte) | rămâne, scurtat | număr de slide-uri = loc unic aici (`CLAUDE.md`, tabelul «Loc unic»). Exemplul „prim-plan cu fața ei, privire complice” de la punctul 5 scos (D2) |
| 62 (retenție) | rămâne, scurtat | `GRESELI` 10 (rd. 16); `verificare.md` rd. 67 |
| 64 (structura din curs; «caption o singură frază (Andreea, 2026-10-01; înlocuiește „3-5 propoziții” din 30.09)») | structura rămâne; **nota despre caption scoasă** | `tone_of_voice.md` rd. 35 (loc unic al caption-ului; intrarea veche „3-5 propoziții” nu mai apare nicăieri în regulile active, cu excepția acestui rând; găsit prin Grep în `CLAUDE.md`, `REGULI-COMUNE.md`, `verificare.md`, `context/*.md`, `prompts/*.md`) |
| 65–66 (re-hook, încheiere firească) | re-hook rămâne; încheierea e contopită în punctul 5 | re-hook: `knowledge/curs/notite.md` rd. 7 trimite la prompt, deci rămâne aici; `verificare.md` rd. 71 |
| 68–72 (firul caruselului) | rămâne, scurtat | `verificare.md` rd. 64–66 |
| 76–82 (ce livrezi pe slide) | rămâne, scurtat; scoase: „Fiecare imagine = prompt pentru ChatGPT, excepția pozelor reale” și „fără limită de cuvinte” ca text propriu | prompt pentru ChatGPT și excepții: `identitate_vizuala.md` rd. 52–66 și `reguli_imagini.md` §1; fără limită de cuvinte: `GRESELI` 7 (rd. 13); o treime din imagine, țintă: `identitate_vizuala.md` rd. 24 |
| 86–87 (art direction) | înlocuit cu textul din fișă, pasul 5 | `abordare-noua/07` rd. 21–39 (regulile 1–8 și «Proces»; forma, ambalajul, culoarea, logo-ul și «nu patru imagini aproape identice» sunt acolo: rd. 27, 39). **Scoase din prompt:** «Lista cu aceste puncte o scrii în fișier» (e în fișă, formulat ca «scrii în fișier»), «Directia aleasa de ea…» ca decizie (devine exemplu; D1) |
| 88–90 (elemente fixe în fiecare prompt) | rămâne | `verificare.md` rd. 74–75 are doar lista de control; motivul («generatorul nu ține minte stilul») și obligația de a le repeta sunt doar aici |
| 92–94 (o singură imagine; excepția split) | rămâne | `verificare.md` rd. 74 (listă de control); regula și excepția doar aici |
| 95–96 (text în prompt între ghilimele; retușul oferit întâi) | text în prompt rămâne; retușul și „prompt nou complet doar la greșeli mari” scoase; anecdota «ChatGPT l-a redat corect… la caruselul din 2026-09-23» scoasă | `reguli_imagini.md` rd. 36–40 (retuș, prompt complet); `unelte.md` rd. 10–11, 14; `abordare-noua/07` rd. 47 + `preferinte.md` rd. 1237 (textul se generează în prompt, Canva nu) |
| 97–99 (produse reale ale Andreei, poza lipsă) | scos | `reguli_imagini.md` rd. 53–57 (§5b), 16–22 (§2B); `identitate_vizuala.md` rd. 57–65; `verificare.md` rd. 170–173 |
| 100 (mâini în cadru) | rămâne | **nu există în alt loc** (Grep în `context/` fără `preferinte.md`, `prompts/`; `CLAUDE.md`, `REGULI-COMUNE.md`, `GRESELI`, `verificare.md` citite integral: absent) |
| 101–103 (texte mici din fundal) | rămâne, scurtat | **nu există în alt loc ca regulă** (sursa: `preferinte.md` rd. 36 și `knowledge/examples/good_posts.md` rd. 40: exemple, nu regulă) |
| 105–110 (reguli de conținut: nu inventa, experiențe, fără limită de cuvinte, feedback de stil) | scos | `REGULI-COMUNE.md` rd. 5–15; `GRESELI` 6, 7, 16; fișa rd. 26, 29 (feedbackul îl notezi în fișierul tău) |
| 112–142 (format de livrare) | rămâne, rescris | adăugat tot ce completa fișa (rd. 46). Scoase din format: «Andreea o lipește la Setări avansate → Scrie textul alternativ» (instrucțiune pentru ea: `sablon-PENTRU-ANDREEA.md` rd. 29) și titlul secțiunii «INSTAGRAM — CRESTERE (plan aprobat 2026-09-29, …)» (sursa e în `verificare.md` rd. 186) |
| 128 (caption; hook și întrebare deja în postare; fraza poate fi chiar întrebarea) | scurtat la trimitere | `tone_of_voice.md` rd. 35, 39, 41 |
| 144–145 («genereaza fiecare slide ca o cerere separata») | scos | `reguli_imagini.md` rd. 17 (§2B: «un slide = o conversație nouă = o imagine»); `unelte.md` rd. 9; `sablon-PENTRU-ANDREEA.md` rd. 12 |
| 147–150 (verificare înainte de livrare) | scos | fișa rd. 22 (pasul 8), 55–57 (§6) |
| 152–161 (după livrare: salvare, rând în log, feedback, „spui scurt”, fără întrebări de fapt) | scos | fișa rd. 22, 29, 30, 46–47; `orchestrator.md` rd. 32 (rândul din log), rd. 24 și «Limite de rol» |
| 163 («Ideea de conținut a Andreei: [introdu ideea]») | scos | fișa rd. 16, 25; `README.md` rd. 33 (agentul pornește din conversație/brief, nu din șablon de completat) |

**Reguli fără echivalent în alt loc, păstrate în A:** brief de la director cu prioritate (rd. 40–42); «celălalt mesaj, ca idee separată» (rd. 45); numărul de slide-uri (rd. 48); structura slide 1/mijloc/penultim/ultim (rd. 50–60); re-hook (rd. 65); elementele fixe (rd. 88–90); o singură imagine și excepția split (rd. 92–94); mâini în cadru (rd. 100); texte mici din fundal (rd. 101–103); câmpurile formatului (rd. 114–142).

---

## C. CONSTATĂRI (sursă contradictorie, dublură, învechit) — cu regula care câștigă și corectura

1. **Art direction în două locuri, diferite.** Prompt rd. 86–87 («estetica din el e exemplu, nu obligatorie» + «Directia aleasa de ea… (19.11, verbatim)» ca direcție aleasă; lista cu puncte; «forma, ambalaj, culoare, logo») vs fișa rd. 19 («Estetica din `07` … și direcția cu cele 5 concepte sunt exemple, nu obligație»). Regula care câștigă: decizia ei din 25.11 («Estetica aia e doar exemplu», `preferinte.md` rd. 1350; «Procedura din 25a … OBLIGATORIE, estetica din `07` e exemplu», rd. 1371) peste `abordare-noua/07` rd. 3 («Direcție în vigoare»), care rămâne verbatim. Corectura: prompt = textul din fișă (A, punctul 1 din «Reguli pentru prompturile de imagine»). Fișier: `prompts/instagram_carousel_prompt.md`. Vezi D1 și D7.
2. **Două liste de citit pentru aceeași sarcină.** Prompt rd. 4, 7, 14–18 (profil, brand, audience, tone_of_voice, content_strategy, identitate_vizuala, produse_incercate, log) vs fișa rd. 7 și 35–43 (lista pe pași, 22 de documente). Regula care câștigă: fișa (`REGULI-COMUNE.md` rd. 24: «lista din fișa ta»; cererea ei, punctul 2). Corectura: scoase din prompt, un rând de trimitere (A, primul rând). Fișier: `prompts/instagram_carousel_prompt.md`.
3. **Formatul de livrare în două locuri, diferit.** Prompt rd. 114–142 (nu are Fișa de surse, argumentul, lista persoanei I, `Verificare`, «Sfaturi/idei spuse», `Încarci`, literele de confirmat) vs fișa rd. 46 (le adaugă cu «plus: …»). Regula care câștigă: promptul (`CLAUDE.md`, «Loc unic»; cererea ei, punctul 3). Corectura: formatul complet în prompt (A); fișa rd. 46 devine trimitere (D4). Fișiere: prompt și `.claude/agents/agent-carusel.md`.
4. **Notă lipită, învechită:** prompt rd. 64 «caption … o singură frază (Andreea, 2026-10-01; înlocuiește „3-5 propoziții” din 30.09)». Singurul loc din regulile active care mai pomenește «3-5 propoziții» (Grep pe `CLAUDE.md`, `REGULI-COMUNE.md`, `verificare.md`, `context/*.md`, `prompts/*.md`; `preferinte.md` rd. 156 e istoric). Regula care câștigă: `tone_of_voice.md` rd. 35. Corectura: scoasă (A).
5. **Dublură care poate diverge:** prompt rd. 62 («Fără „Urmează…”»), rd. 82 și 109 («fără limită de cuvinte»), rd. 97–99 (produse reale), rd. 105–108 (nu inventa, experiențe) repetă `GRESELI` 10 și 7, `reguli_imagini.md` §5b, `REGULI-COMUNE.md` §1. Regula care câștigă: locul unic. Corectura: scoase sau reduse la trimitere (A, secțiunea B).
6. **Trimiteri care depind de promptul actual și rămân valabile după rescriere** (nu se rup): «Structura» (număr de slide-uri): `CLAUDE.md` rd. 32, 125, 189; `verificare.md` rd. 68; `prompts/director_marketing.md` rd. 124; `.claude/agents/director-marketing.md` rd. 39; `prompts/studio_campanie.md` rd. 10; `tone_of_voice.md` rd. 35 (număr de slide-uri); «Format de livrare»: fișa rd. 46; re-hook: `knowledge/curs/notite.md` rd. 7. A păstrează titlurile «Structura» și «Format de livrare» și re-hook-ul.
7. **Tensiune de interpretare, nu conflict (vezi D3):** `GRESELI` 7 («fără limită de cuvinte pe slide») vs `abordare-noua/07` regula 8 («Nu aglomera imaginile cu text», 19.11, mai nouă). Ambele sunt păstrate în A (prima ca trimitere, a doua în paragraful de art direction). Câștigă 07 la conflict real (mai nou, e a ei); `identitate_vizuala.md` rd. 24 le împacă («textul rămâne întreg … se verifică doar lizibilitatea»).
8. **Capcană, nu conflict:** «mână în acțiune» ca tip de compoziție (prompt rd. 76–77; `identitate_vizuala.md` rd. 22–23; `reguli_imagini.md` §1 «scene în care Andreea își aplică un produs») vs «Mâini în cadru» (rd. 100: nu pui mâini la imaginile cu fața ei, decât când sunt esențiale). Compatibile: tipul «mână în acțiune» fără față, sau mâna esențială cu «cinci degete bine formate». A păstrează ambele fraze neschimbate.
9. **Divergență mică:** prompt rd. 68–69 «dacă sunt numerotate, coperta spune câte sunt» vs `verificare.md` rd. 64 «coperta poate anunța CÂTE sunt». Nu se contrazic (condiționat vs permisiv). A păstrează formularea condiționată din prompt; dacă ea vrea doar permisiunea, se schimbă o frază.
10. **Neclar ca statut (fără sursă proprie):** prompt rd. 86 «direcția cu cele 5 concepte» devine «exemplu, nu obligație» doar prin textul fișei aprobat de ea («2. Aprob», `preferinte.md` rd. 1370–1371); intrarea din `preferinte.md` pomenește explicit doar «estetica din `07`». Vezi D1.

---

## D. PASAJE CARE DEPIND DE DECIZIA ANDREEI (marcate în A)

- **D1. «direcția cu cele 5 concepte» = exemplu, nu obligație** (A, art direction). Aprobată prin fișă (25.11), dar nu scrisă separat în `preferinte.md`. Varianta A: ca acum (exemplu). Varianta B: «Beauty Magazine ca bază + Macro & Texture Story pentru fotografii + The Honest Review pentru structură» redevine direcția ei aleasă (19.11, `07` rd. 43–45), iar fișa și promptul se actualizează amândouă. Procedura (concept vizual, compoziție pe slide, fotografie, elemente grafice) rămâne obligatorie în ambele (decizia 25.11).
- **D2. Exemplul «prim-plan cu fața ei, privire complice spre cameră»** de la ultimul slide (rd. 59–60) e scos în A. Motiv: `abordare-noua/04` («unele postări pot fi exclusiv despre produs»), `07` regula 2 (produsul central). Dacă îl vrea, revine ca exemplu.
- **D3. Cât de scurt e «nu aglomera cu text»** (constatarea 7): ea spune dacă regula 8 din `07` schimbă ceva la «fără limită de cuvinte» (GRESELI 7). A nu schimbă nimic; doar le păstrează pe amândouă.
- **D4. Fișa `agent-carusel.md` rd. 46 («Scrii …»)** trebuie adaptată, altfel formatul rămâne în două locuri (cererea, punctul 3). Text propus (înlocuiește rd. 46):
  > **Scrii** în `content_agent/outputs/carusele/AAAA-LL-ZZ-titlu-scurt.md`, exact în formatul din `prompts/instagram_carousel_prompt.md` («Format de livrare»), cu toate câmpurile lui.
  
  Pasul 5 din fișă (rd. 19) rămâne identic cu textul din prompt (cererea, punctul 4). Opțional (risc de divergență între două copii identice): pasul 5 să trimită la prompt în loc să repete art direction. Cere protocolul (modificare de fișă aprobată).
- **D5. Nota «Curs» (rd. 9)**, scoasă. Dacă vrea ca regula «`knowledge/curs/` se deschide doar când cauți o formulă» să rămână scrisă, propun o linie în fișă §4: «La nevoie: `knowledge/curs/notite.md`, `prompt_hookuri.md`, doar când cauți o formulă anume.» Altfel nu se schimbă nimic (fișa nu le listează, deci nu se citesc).
- **D6. Rândul de Studio** din primul paragraf (A) e o trimitere la fișă §3 și `REGULI-COMUNE.md` §6, nu o regulă nouă; îl adaug fiindcă promptul actual e citit și la Studio (`orchestrator.md` rd. 52 cere ca la Studio să nu se aplice «metoda de carusel obișnuită pentru prompturi»). Ea decide dacă rândul rămâne.

---

## E. VERIFICĂRI ALE CERINȚELOR DIN CERERE

1. *Nicio regulă nu se pierde:* ✓ pe tabelul B (fiecare regulă scoasă are echivalent cu fișier:rând; cele fără echivalent sunt păstrate). Excepție declarată: nota «Curs» (rd. 9), fără echivalent literal (D5).
2. *O singură listă de citit:* ✓ (A are doar trimitere la fișă).
3. *Formatul într-un singur loc:* ✓ în A; **cere modificarea fișei rd. 46 (D4)**, altfel rămân două.
4. *Art direction identic cu pasul 5:* ✓ (A = fișa rd. 19, după «Înainte de prompturi scrii în fișier»).
5. *Fără reguli noi, fără note lipite, fără mențiuni cu dată degeaba:* ✓ A reia sau trimite. Păstrate cu dată doar sursele regulilor unice: 14.11 (număr de slide-uri), 19.11 (art direction), 11.10 (argument, retenție), 22.10 (mâini), 23.09 (texte mici), 17.10 (carusel cu text), pentru statut (verificare după dată/sursă). Scoase: «2026-10-01 înlocuiește 3-5», «2026-09-23 caruselul», «plan aprobat 2026-09-29», «(2026-10-13)» ș.a.
6. *Listele cerute:* «ce s-a scos și unde rămâne» = B; pasaje dependente = D.

---

## F. EVIDENȚA FIȘIERELOR

**Citite integral:** `content_agent/CLAUDE.md` (primit integral în context, fără numere de rând); `.claude/agents/agent-carusel.md` (1–58); `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (1–30); `content_agent/REGULI-COMUNE.md` (1–45); `prompts/instagram_carousel_prompt.md` (1–163); `context/abordare-noua/00` (1–13), `01` (1–64), `02` (1–49), `03` (1–19), `04` (1–13), `07` (1–47); `context/reguli_imagini.md` (1–65); `context/identitate_vizuala.md` (1–74); `context/tone_of_voice.md` (1–100); `context/limba_romana_beauty.md` (1–83); `context/content_strategy.md` (1–132); `context/instagram_brand_strategy_profile.md` (1–65); `verificare.md` (1–217); `orchestrator.md` (1–70); `unelte.md` (1–31); `prompts/studio_campanie.md` (1–93); `prompts/README.md` (1–45); `prompts/instagram_photo_prompt.md` (1–138); `prompts/instagram_post_prompt.md` (1–112); `.claude/agents/agent-postare.md` (1–103); `.claude/agents/verificator-imagini.md` (1–102); `sablon-PENTRU-ANDREEA.md` (1–75); `knowledge/examples/2026-11-19-5-concepte-vizuale-social-media.text.derivat.md` (1–273); `audit/2026-11-25-agent-carusel-fisa-scurta.md` (1–219).
**Parțial:** `context/preferinte.md`, rd. 1205–1273 și 1325–1372 (citite), plus Grep țintit (rd. 35–36, 156 și intrări despre art direction); `prompts/director_marketing.md` (doar rd. 124, Grep); `.claude/agents/director-marketing.md` (doar rd. 39, Grep, linie lungă omisă); `knowledge/curs/notite.md` (doar rd. 7, Grep).
**Necitite (verificare incompletă):** `abordare-noua/05` și `06` (nu se aplică caruselului obișnuit, fișa nu le cere; `06` doar la Studio); `context/brand.md`, `audience.md`, `haine_folosite.md`, `hashtaguri.md`, `plan_continut.md`; `prompts/instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `director_marketing.md` (rest); `.claude/agents/`: toate în afară de cele trei citite (inclusiv `auditor-reguli.md`: fișa mi-a fost dată în cerere); `STARE.md`; `outputs/log.md`; `delegari/jurnal-delegari.md`; `knowledge/` (în afară de documentul din 19.11). Motiv: sarcină de redactare pentru un singur fișier; timpul alocat. Un Grep pe tot repo-ul («cinci degete») a expirat; l-am refăcut pe `context/` (fără `preferinte.md`) și `prompts/`, deci «mâinile în cadru nu există în alt loc» e confirmat doar acolo, în `CLAUDE.md`, `REGULI-COMUNE.md`, `GRESELI`, `verificare.md`; **NEVERIFICAT** în restul fișelor din `.claude/agents/` și în `knowledge/`.

## G. CONSTATĂRI PE GRUPE

1. **Confirmate direct în sursă:** C1 (prompt rd. 86–87 vs fișa rd. 19; `preferinte.md` rd. 1350, 1371), C2, C3, C4 (Grep «3-5 propozi»), C6 (trimiterile la «Structura» și «Format de livrare», rândurile citate), C7, C8, C9; tabelul B (rândurile citate).
2. **Neconfirmate:** că regula «mâini în cadru» lipsește din fișele necitite din `.claude/agents/`; că nu există alte referințe la prompt în fișele necitite.
3. **Ipoteze:** (a) promptul scurtat e urmat mai bine decât cel de 163 de rânduri: nu pot verifica; reduce volumul și scoate listele duble, dar nu garantează execuția; (b) formatul complet în prompt face copierea în `-PENTRU-ANDREEA.md` mai mecanică (câmpurile `Încarci` și `Litere de confirmat` coincid cu sablonul): nu am rulat o postare.
4. **Decizii care îi aparțin Andreei:** D1–D6 (D4 = modificare de fișă prin protocol). Aplicarea: orchestratorul, doar după aprobare; apoi rulez după aplicare (protocol, pasul 5).

## H. REGULI VERIFICATE

- Nicio regulă din prompt nu se pierde fără echivalent: ✓ (excepție declarată: nota «Curs», D5)
- O singură listă de citit (în fișă): ✓
- Format de livrare într-un singur loc: ✗ fără D4 (fișa rd. 46 încă repetă lista «plus: …»); ✓ cu textul propus la D4
- Art direction din prompt = pasul 5 din fișă: ✓ (A)
- Fără reguli noi / fără note lipite / fără mențiuni cu dată degeaba: ✓
- Listă «ce s-a scos și unde rămâne» și listă a pasajelor dependente de decizia ei: ✓ (B, D)
- Trimiteri existente la prompt rămân valabile: ✓ (C6)
- Ordinea de prioritate: pentru C1 câștigă decizia ei din 25.11 (`preferinte.md`), apoi `abordare-noua/07` verbatim; nu am marcat BLOCANT (excepția din 14.11): ✓
- BLOCANT: niciunul (nu există conflict între reguli la fel de noi): ✓
- Nu am modificat nicio regulă și n-am atins `outputs/`: ✓ (scris doar în `content_agent/audit/`)
- Citirea integrală a surselor relevante: ✗ parțial (F); **verdict CURAT nu se dă**, rămâne «verificare incompletă»
