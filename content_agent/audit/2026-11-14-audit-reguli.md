> Raport livrat de `auditor-reguli` în conversație (Etapa 3, 14.11.2026), salvat cuvânt cu cuvânt de orchestrator la cererea Andreei. Textul de mai jos nu a fost modificat. Observațiile de coordonare nu fac parte din raport.

---

# AUDIT REGULI — FULL PROJECT AUDIT & CLEANUP (14.11.2026)

Autor: `auditor-reguli`. Cerere: `content_agent/audit/00-cererea-andreei-full-project-audit.md` (citită integral în copia locală, rd. 1–140; link-ul GitHub NU l-am deschis, deci NEVERIFICAT dacă `main` e identic cu copia locală).

**Notă de livrare.** Raportul e în acest mesaj. Nu l-am scris în `content_agent/audit/`, pentru că restricția de execuție a acestei sesiuni interzice fișierele-raport. Orchestratorul îl poate salva ca `content_agent/audit/2026-11-14-audit-reguli.md`. Nu am modificat nicio regulă și n-am atins `outputs/`.

## VERDICT: CONFLICTE (5 BLOCANTE: nr. 1, 2, 3, 4, 5) + VERIFICARE INCOMPLETĂ
- **NU dau CURAT.** NEVERIFICAT rămâne tot ce e listat în secț. 9 (ex.: `preferinte.md` necitit, tot `knowledge/`, tot `outputs/`).
- **Răspuns la întrebarea centrală a cererii («toți agenții folosesc aceeași structură editorială și aceleași definiții?»): NU.**
  - Doar `director-marketing` primește folderul `abordare-noua/` (`.claude/agents/director-marketing.md:63`). Ceilalți 13 agenți și toate cele 7 prompturi nu cunosc rubricile.
  - Citire integrală a fișelor și grep: 0 apariții ale numelor rubricilor în `.claude/agents/` și `prompts/`, 0 apariții ale folderului `abordare-noua` (cu o excepție în director, rd. 66 din prompt). Rubricile apar doar în `STARE.md:6`, în `preferinte.md` (grep) și în `abordare-noua/`.
- **Context:** există deja `audit/2026-11-14-audit-reset-sistem.md` (domeniu restrâns, scris azi) și `audit/2026-11-14-audit-reguli-dupa-aplicare.md`. Nu sunt rapoarte anterioare ale acestei cereri (domeniu diferit), deci toate punctele de mai jos sunt NOU față de cererea de acum. Unde le-am reconfirmat direct în sursă, spun asta.

---

## 1. INVENTARUL (evidența citirii: vezi secț. 9)
Citit integral: GRESELI, REGULI-COMUNE, `content_agent/CLAUDE.md` (primit în context, fără numere de rând, citat după secțiune), `orchestrator.md`, `verificare.md`, `unelte.md`, `STARE.md`, profilul strategic, `abordare-noua/00–05`, toate cele 14 fișe din `.claude/agents/`, toate cele 8 din `prompts/`, `context/` cu excepția `preferinte.md`, ambele rapoarte din `audit/` din 14.11.

---

## 2. ARHITECTURA EDITORIALĂ: cele 5 rubrici (cererea, pct. 2)

Forma originală, nemodificată de mine (`abordare-noua/02-rubrici-editoriale.md`):
- **01 Beauty Stories** — «Povești în care produsele devin parte dintr-un moment.» Identică cu cererea ei (rd. 7–13).
- **02 The Honest Verdict** — «Review-uri reale, fără obligația de a lăuda produsul.» (rd. 15–21)
- **03 Beauty Face-Off** — «Comparăm produse și invităm oamenii să aleagă.» (rd. 23–29)
- **04 Beauty Diaries** — «Momente personale, preferințe și ritualuri.» (rd. 31–37)
- **05 The Beauty Club** — «Oamenii nu doar citesc, ci participă.» (rd. 39–45)
- Completare (rd. 47–49): educaționalul poate apărea în orice rubrică; nu e rubrică separată. Nu le-am redenumit și nu le-am modificat.

### Constatări (grupa 1: confirmate direct în sursă)

**1. BLOCANT — CONFLICT REGULI: denumiri diferite pentru aceleași rubrici**
- A (`02:15, 23, 39`): «The Honest Verdict», «Beauty Face-Off», «The Beauty Club».
- B (`03-directie-vizuala-pe-rubrici.md:7, 9, 11`): «Honest Reviews», «Comparisons», «Community». În același fișier (rd. 3), Beauty Diaries «nu are stil descris».
- În plus, `01:35, 37, 25`: «Review-uri sincere», «Comparații și teste», «comunitate».
- Ambele fișiere sunt ale ei, din 14.11, și nu pot fi puse în ordine. `preferinte.md` (grep) înregistrează diferența, fără s-o rezolve.
- Corectură propusă (decide Andreea): ce nume din `03` corespunde cărei rubrici din `02`, și ce stil are Beauty Diaries. Nu propun eu nume. Fișiere afectate: `03` (la cererea ei) și `00-CITESTE-ma.md` (o linie de echivalență).

**2. BLOCANT — CONFLICT REGULI: trei structuri «de 5» sau «de 4» fără legătură declarată**
- **Rubrici** (`02`): 5, numerotate 01–05.
- **Piloni noi** (`01:35–39`): 5 cu procente, numerotați 1–5, cu alt conținut (Review-uri 30%, Educație 25%, Comparații 20%, Personalitate 15%, Skincare 10%).
- **Piloni vechi** (Educație/Culise/Dovadă/Valori), cu reguli complete în `content_strategy.md:103–106` și `:143–163`. Mai apar în: `prompts/director_marketing.md:55–56, 108–118`; `verificare.md:55–58`; `agent-stories.md` rd. 15; `instagram_reels_prompt.md:10–12`; `instagram_stories_prompt.md:9–11`; tabelul «Loc unic» din `CLAUDE.md` («Structură educațională / piloni»).
- Nicăieri nu scrie cum se leagă. `00:7` spune doar că rubricile nu sunt tipuri de conținut.
- Nu aleg. Câștigă, după `00:5`, textele ei de azi (`01`, `02`), dar documentele vechi nu sunt actualizate și nu-mi aparține să aleg corespondența.
- Corectură: Andreea stabilește relația piloni noi ↔ rubrici ↔ piloni vechi. Apoi: `CLAUDE.md`, `content_strategy.md`, `verificare.md`, șablonul din `prompts/director_marketing.md:106–138`.

**3. BLOCANT — CONFLICT REGULI: coliziune de nume între rubrica «Beauty Stories» și formatul «Stories»**
- `CLAUDE.md` rădăcină, «Protocol obligatoriu», ruta: «"stories"/"story" → Agent 5» (`agent-stories`). `content_agent/CLAUDE.md`, «Rutare»: același lucru.
- Dar «Stories» Instagram sunt oprite: `REGULI-COMUNE.md:17`, `unelte.md:22`, `agent-stories.md:12` și rd. 16.
- O cerere «Beauty Stories» (rubrica 01, care poate fi o postare, un carusel etc.) ar fi rutată automat la `agent-stories`.
- Nimic nu spune că rubrica e exceptată de la cuvântul-cheie. Rubrica e CE, formatul e CUM (cererea, pct. 3).
- Corectură propusă (decide Andreea): în `content_agent/CLAUDE.md` «Rutare» și `CLAUDE.md` rădăcină, o frază: rutarea pe cuvânt se face după format, iar «Beauty Stories» e rubrică, nu format. Plus rutarea pe 2 pași (rubrică, apoi format).

**4. BLOCANT — CONFLICT REGULI: «tip», «format», «rubrică», «serie» nedelimitate**
- `content_agent/CLAUDE.md`, «Ce faci»: «Cinci tipuri de continut, fiecare cu propriul agent» (poză/postare/reel/carusel/stories), deci formate numite «tipuri».
- `00-CITESTE-ma.md:7`: «tipul de conținut (EXPERIENȚĂ / EDUCAȚIONAL / MIXT) și formatul (carusel, poză, reel) rămân axe separate».
- Aceeași confuzie în `log.md` («tip: carusel»), în `instagram_*_prompt.md`/«Dupa livrare» (`photo:140`, `carousel:158`, `post:109`, `stories:110`) și în `agent-reels.md:87`.
- `studio_campanie.md:10` («Tip NOU de conținut: STUDIO») și `CLAUDE.md`, «Selecția informațiilor», pct. 7 pun o SERIE drept «TIP» alături de EXPERIENȚĂ/EDUCAȚIONAL/MIXT. Studio poate fi la rândul lui «editorială, educațională, experiențială sau mixtă» (`studio_campanie.md:10`), deci un tip în interiorul unui tip.
- Studio e și o serie recurentă care nu e printre cele 5 rubrici. Statutul față de «coloana vertebrală» nu e spus.
- Brief-ul: `prompts/director_marketing.md:106–109` are `BRIEF #[N] — [tip] — [idee]`, `Pilon`, `Tip: crestere/brand`, `TIP DE CONTINUT`. Nu are câmp «Rubrică» și nu are câmp «Format». Deci «idee, apoi rubrică, apoi format» (cererea, pct. 3) nu poate fi respectată de niciun agent.
- Corectură propusă (decide Andreea): denumiri unice (rubrică / format / tip-sursă / tip-obiectiv / serie) în `content_agent/CLAUDE.md` («Ce faci», «Rutare»), în șablonul de brief și în cele 5 prompturi de executant. Unde intră Studio.

**5. BLOCANT — CONFLICT REGULI: Studio (vizual propriu) vs recognoscibilitate**
- A (`04-identitate-vizuala-recunoastere.md:7`): «Vreau ca cineva să recunoască o postare de-a noastră înainte să citească numele contului.»
- B (`studio_campanie.md:10`): excepție de la «să nu arate ca reclamă», cu vizual propriu. `visual-designer.md` rd. 29 (regula 6): «Nu repeți estetica, paleta sau compoziția postării Studio anterioare». `creative-director.md` regula 4: variație între concepte.
- `03:19` (tot ea, 14.11) citează caruselul Studio cu tubul portocaliu ca exemplu bun de accent de culoare. Deci textele ei nu se contrazic direct, dar nu spun cum se împacă Studio cu «o singură recognoscibilitate».
- `preferinte.md` (grep, intrarea despre 04): «Tensiune de rezolvat la calendar... decide ea». `STARE.md:15`: întrebare deschisă.
- Corectură: decide Andreea. După decizie: `studio_campanie.md`, `identitate_vizuala.md` (care e deja marcat «nu se modifică până nu spune ea»).

### Greșit încadrat sau neclar (decide Andreea, nu BLOCANT)
- `STARE.md` conține idei fără rubrică (au doar tip/format). Nu le încadrez eu.
- Încadrări posibile, doar ca propunere (toate cer decizia ei):
  - fond vs BB/CC: Face-Off.
  - «Merită banii?»: Honest Verdict.
  - Studio «Singura culoare caldă»: Beauty Stories (aceasta e interpretarea mea, nu a ei).
  - «cum mă vede ChatGPT»: Diaries sau Club (ambiguu).
- Tipul implicit al rubricilor nu e spus. Exemplu: Face-Off = X vs Y. Conform `CLAUDE.md`, «Selecția informațiilor», pct. 6, X vs Y este EDUCAȚIONAL, fără părerile ei. Dar `02:23` («invităm oamenii să aleagă») și `01:37` («două produse cu același efect, prețuri diferite; același produs în două condiții») sună a test personal, deci a EXPERIENȚĂ.
- Ea însăși a pus «Cream vs. Powder» la 03 în listă (`02:27`) și l-a pomenit la 04 (`02:48`). `preferinte.md` îl notează fără s-o decidă. Nu hotărăsc eu locul.

---

## 3. CONTRADICȚII: etalonul `abordare-noua/` vs restul regulilor
Ordinea după `00-CITESTE-ma.md:5`: Andreea acum (abordare-noua, `preferinte.md` din 14.11) › profil › restul. Între două lucruri spuse tot azi, câștigă cel mai nou.

**Statut neclar al etalonului (punctul 7 din fișă):**
- `00-CITESTE-ma.md:3` îl declară «direcția în vigoare».
- `01-strategie-de-crestere.md:3` spune: «brief către director... Neaprobat ca plan; nu schimbă `plan_continut.md` până spune ea «da»».
- `STARE.md:171`: «Da la sprint» s-a spus pe 14.11 (plan 16–22.11 aprobat), apoi `STARE.md:180`: planul e pe PAUZĂ. Statutul lui `01` ca regulă în vigoare vs. ca brief neaprobat trebuie clarificat de ea.

| # | A (etalon, Andreea 14.11) | B (restul) | Ce câștigă după `00:5` | Corectură / decizie |
|---|---|---|---|---|
| 6 Public | `01:25` «femei 24–35 ani, din România» | `REGULI-COMUNE.md:20` «FĂRĂ limită de țară și de vârstă (22.10)»; profil §2 rd. 15; `audience.md:23`; `prompts/director_marketing.md:19`; `director-marketing.md` rd. 31 (regula 4); `research.md` regula 19 (RC §3) | `01`. Textele vechi sunt neactualizate | Decide Andreea dacă `01:25` înlocuiește RC §3. Apoi RC §3 + profil §2 + `audience.md` + 3 prompturi/fișe |
| 7 Reels | `01:42` «35% Reels», `:44` «produsul, textura, aplicarea sau rezultatul, nu imagini decorative», `:51` «Joi: Reel» | `content_strategy.md:7` «decizia ei, nu se readuce în discuție»; profil §8 rd. 56; `agent-reels.md:14, 31` («doar avatar... fără cadre separate de mâini/produs»); `instagram_reels_prompt.md:47`; `brand.md:17` | `01` (textul ei, mai nou). Dar `STARE.md:15` o listează ca întrebare deschisă | **DECIDE ANDREEA** (reluarea planului) |
| 8 Stories | `01:8, 51–52, 56`: «Stories constant», «Marți: Story...» | `REGULI-COMUNE.md:17`; `CLAUDE.md` «Platforme»; `unelte.md:22`; profil §8 rd. 56; `agent-stories.md:12, 16` | `01` | **DECIDE ANDREEA** |
| 9 TikTok | `01`: 0 apariții ale cuvântului TikTok | `REGULI-COMUNE.md:17`; toate prompturile și fișele livrează TikTok | – | **DECIDE ANDREEA**: `01` omite TikTok sau îl exclude? |
| 10 Ritm | `01:52` «4 postări principale pe săptămână»; `:64` «mai multe postări ≠ mai multă creștere» | `content_strategy.md:11` «7 pe săptămână, țintă» (LOC UNIC ritm); `prompts/director_marketing.md:85`; `director-marketing.md` regula 16 | `01` | **DECIDE ANDREEA** |
| 11 KPI | `01:55, 59` (prioritate non-urmăritori; 4.000–6.000 vizualizări/30 zile) | profil §3 rd. 22–23 (indicatori: salvări etc.; vizualizările = context); `prompts/director_marketing.md:49–50` | `01` | **DECIDE ANDREEA** |
| 12 Fotografii reale | `01:48` «fotografii reale cu produsele, swatch-uri, aplicarea produselor...» | `reguli_imagini.md:11` «Andreea nu face poze noi», `:37` «poza reală nu se propune»; `unelte.md:14` «poza reală cu produse nu se postează (2026-10-04)»; `agent-poza.md` reg. 22, 24; `agent-postare.md` reg. 19 | `01` (14.11 > 04.10). **Dar regula e imposibilă pentru echipă** (fișă pct. 6): echipa nu fotografiază și Andreea a spus că nu face poze. Cine produce fotografiile? | **BLOCANT — CONFLICT REGULI**: decide Andreea cine face fotografiile |
| 13 Chip AI | `01:32, 48` «nu mai folosim aproape exclusiv același chip feminin generat AI» | profil §7 rd. 46; `identitate_vizuala.md` rd. 7 și rd. 71–75; `agent-poza.md` reg. 19; `CLAUDE.md` «Trăsăturile fetei... nu se schimbă niciodată» | parțial compatibile | **DECIDE ANDREEA** |
| 14 «Dau note» | `01:35` «Am dat 2/10...»; `02:21` «Nota mea după testare» | `prompts/director_marketing.md:86–87`; `director-marketing.md` regula 17: «dau note doar dacă cere ea» | `01/02` (ea le cere acum) | CORECTĂM la cererea ei (a se șterge restricția) |
| 15 Review negativ | `01:35` «Produse scumpe care m-au dezamăgit», «Ce produse nu aș mai cumpăra» | `verificare.md:56` (poziție, nu atac); `tone_of_voice.md:98`; `content_strategy.md:148–156` | Limita nu e scrisă | **DECIDE ANDREEA** |
| 16 Comentarii | `01:56` «comentarii autentice pe conturi relevante»; `02` rubrica Club | `STARE.md:172` «Hai să las-o asta cu comentarii. Nu am timp» (tot 14.11, fără oră) | – | **DECIDE ANDREEA** (cine a spus ultima) |
| 17 Postări personale non-beauty | `02` Diaries: exemple doar beauty | profil §1 rd. 12 («postări personale, ocazional»); `brand.md:21–30`; `content_strategy.md:15–22`; `director-marketing.md` reg. 22, 24 | – | **DECIDE ANDREEA**: unde intră (Luxury Life, ChatGPT) |
| 18 Paleta (patru versiuni) | `03:13–18`: antracit, ivory, gri rece, roz pudrat, teracotă («de testat») | `instagram_photo_prompt.md:86` «crem/neutru»; `identitate_vizuala.md:44–48` nude/roz/piersică/terracotta; `brand.md:19` «flexibilă»; `agent-poza.md` reg. 20 | `03` (de testat, nu aplicat) | **DECIDE ANDREEA**; `identitate_vizuala.md` rămâne neschimbat până spune ea |
| 19 Compoziție | `04:7` | `agent-carusel.md` reg. 23 «compoziții diferite»; `verificare.md:78`; `instagram_photo_prompt.md:39–52` «nu ai șablon fix» | `04` | **DECIDE ANDREEA**: ce fixează «cum arată o postare de-a noastră» |
| 20 Text puțin vs fără limită | `03:11` Community «text puțin» | GRESELI rd. 13 (regula 7) «Fără limită de cuvinte pe slide» | – | **DECIDE ANDREEA** |
| 21 Lumină | `03:5` Beauty Stories «fotografie cinematică» | `identitate_vizuala.md:27` «lumină naturală, nu de reclamă»; `agent-poza.md` reg. 13 | – | **DECIDE ANDREEA** |

Restul de conflicte din auditul `reset-sistem` (ordinea de citire, prioritatea, pauza etc.) le tratez în secț. 4.

---

## 4. ALTE CONTRADICȚII, REGULI ÎNVECHITE, DUBLURI, TRIMITERI, ROLURI (confirmate direct în sursă)

**22. BLOCANT — CONFLICT REGULI: ordinea de prioritate**
- A (`00-CITESTE-ma.md:5`): abordare-noua › profil › fișiere mai vechi; «fără să-i mai cerem confirmare pentru fiecare diferență».
- B: `content_agent/CLAUDE.md`, «Prioritate la conflict»: «ORICE conflict real se anunță Andreei»; «profilul câștigă». Reluat în `auditor-reguli.md` regula 6 («profilul câștigă») și `arbitru.md` §3 pct. 3 («nicio ierarhie între reguli»).
- Ambele sunt ale ei. Câștigă după timp `00:5` (14.11), dar toți agenții citesc varianta veche; nu primesc `00`.
- Corectură: aprobare Andreea. `CLAUDE.md` «Prioritate la conflict» + «Ordinea unică de citire» + 14 fișe (o linie).

**23. Ordinea de citire**
- `00-CITESTE-ma.md:3`: etalonul se citește înainte de orice conținut sau plan, «directorul și toți agenții».
- Doar `director-marketing.md:63` îl pune în listă. `content_agent/CLAUDE.md` «Ordinea unică de citire» (1 GRESELI → 2 RC → 3 fișa → 4 profil → 5 restul) nu conține nici `abordare-noua/`, nici `STARE.md`.
- `CLAUDE.md` rădăcină are două «Înainte de orice» diferite (primul: `00-CITESTE-ma`, apoi `STARE.md`; al doilea: GRESELI, apoi `content_agent/CLAUDE.md`).
- Câștigă `00` (texte ale ei). Corectură: un singur «Înainte de orice» în `CLAUDE.md` rădăcină și în `content_agent/CLAUDE.md`, plus lista de citit din cele 13 fișe lipsă.

**24. Regula produselor reale la EDUCAȚIONAL (14.11) contrazisă în 10 locuri**
- Locul unic este `reguli_imagini.md:52` (și rândul din tabelul «Loc unic», `CLAUDE.md`): la EDUCAȚIONAL imaginile pot și trebuie să arate produse REALE.
- Dar mențin regula veche («imagini generice, fără mărci»):
  - `verificare.md:177`;
  - `identitate_vizuala.md:62`;
  - `instagram_photo_prompt.md:79–81`;
  - `instagram_carousel_prompt.md:99`;
  - `agent-carusel.md` rd. 60 (regula 26);
  - `agent-postare.md` rd. 53 (regula 20);
  - `agent-poza.md` rd. 54 (regula 23);
  - `agent-stories.md` rd. 49 (regula 21);
  - `agent-reels.md` rd. 45 (regula 16);
  - `verificator-imagini.md` rd. 29 (regula 1), care se contrazice cu propria regulă 12 (rd. 42).
- Câștigă `reguli_imagini.md` (loc unic). Corectură prin protocol în cele 10 fișiere.

**25. Planul: pauza**
- `CLAUDE.md`, «Calendar/plan»: «pauza SCOASĂ (Andreea, 2026-10-06)»; `prompts/director_marketing.md:77`: «pauza a fost scoasa (06.10)».
- Actual: `plan_continut.md:1, 3` și `STARE.md:6, 180`: planul e pe PAUZĂ (14.11).
- În același `plan_continut.md`: rd. 1 «Nu există plan activ nou» vs rd. 5 «PLAN ACTIV din Lu 16.11 (aprobat 14.11)». `STARE.md:9` mai are «postare planificată Mi 18.11».
- Corectură: formularea «pauza e activă din 14.11» în `CLAUDE.md` și `director_marketing.md:77`; clarificat un singur banner în `plan_continut.md`. Decide Andreea.
- `plan_continut.md:91–201`: planul vechi 04.11–10.11 este încă păstrat integral, deși Ma 10 e postat (`STARE.md:145, 148`) și chiar rd. 91 spune «de arhivat după ce e postat». Mutarea cere aprobarea ei (`orchestrator.md:12`).

**26. Studio: limita pe săptămână**
- `studio_campanie.md:73` și `CLAUDE.md` («Loc unic»): «cel mult un carusel Studio pe săptămână».
- `STARE.md:171` și `plan_continut.md:5`: «Studio 1–2/săptămână aprobată». Regula aprobată de ea nu e scrisă în locul unic.
- Corectură: `studio_campanie.md` + `CLAUDE.md`, după aprobare pe text.

**27. Studio: «nu începe până aprobă arhitectura» vs fapte**
- `studio_campanie.md:73` și `orchestrator.md:46`: nu începe nicio campanie înainte ca Andreea să aprobe arhitectura.
- `STARE.md:158`: «O aprob» pe campania Studio 1 (Dr. PAWPAW). `STARE.md:156`: «Așteaptă... aprobarea arhitecturii».
- Nu am găsit confirmare directă că arhitectura e aprobată. NEVERIFICAT; decide Andreea sau se actualizează statusul.

**28. Reguli cu statut de propunere folosite ca reguli**
- `limba_romana_beauty.md:17` punctul 4c(d): «[PROPUS 13.11, de confirmat de Andreea]». `orchestrator.md:22` (3b) îl aplică. `STARE.md:166`: așteaptă «da/nu».
- `studio_campanie.md:18`: «tendință = ≥3 surse independente [prag propus de orchestrator]»; `studio_campanie.md:43` «[citirea mea a deciziei, de confirmat]»; `studio_campanie.md:96–97`: «Citiri ale orchestratorului, încă de confirmat». Dar `REGULI-COMUNE.md:39` le prezintă ca regulă fermă.
- `auditor-copywriting.md:47, 65`: «Regulă fără proveniență confirmată... se păstrează provizoriu».
- Corectură: Andreea confirmă sau retrage; până atunci marcajul trebuie să fie același în toate locurile.

**29. Regula întrebării (ștearsă 14.11) apare încă**
- `tone_of_voice.md:39, 41`: regula «o singură întrebare, fără reluare» ȘTEARSĂ.
- Dar: `instagram_carousel_prompt.md:66` «întrebarea nu se reia pe alt slide»; `auditor-copywriting.md:30` (5(d)): «...și că nu se reia»; `studio_campanie.md:46` «întrebare la final conform regulii» și `:76` criteriul (e) «o întrebare naturală pentru final».
- Câștigă `tone_of_voice.md` (loc unic, 14.11). CORECTĂM cele 4 locuri.

**30. Texte moarte și fraze incomplete**
- Bannere «nu se mai aplică» fără secțiuni de aplicat: `instagram_photo_prompt.md:19–22`; `instagram_post_prompt.md:17–21, 113`; `instagram_carousel_prompt.md:11–15, 164`; `instagram_reels_prompt.md` (la fel). `verificare.md:200` «5c (scos...)». ELIMINĂM textul mort, după aprobare.
- Frază necompletată: `verificare.md:164` și `auditor-copywriting.md:163` («Regula de bază: (...fraza a rămas necompletată...)»).
- «păstrând stilul Glow Diary»: `verificare.md:159`, `auditor-copywriting.md:158`. Glow Diary e un site (`brand.md:18`), nu un stil definit. Denumire apropiată de «Beauty Diaries» (rubrica 04): risc de confuzie.
- Typo: `GRESELI-CARE-NU-SE-REPETA.md:12` («în limitele regulii 16 în limitele regulii 16»). `GRESELI:15` («Cum ai grijă de limita ei», «ei» neclar).

**31. Dubluri care pot diverge (un singur loc propus)**
- 11 puncte de copywriting: `verificare.md:85–164` = `auditor-copywriting.md:85–163` (text copiat). Loc unic propus: `verificare.md`.
- Paragraful «Terminologia (Andreea, 25.10)» ×5 (`agent-postare.md` rd. 62, `agent-carusel.md` rd. 74, `agent-poza.md` rd. 60, `agent-stories.md` rd. 55, `agent-reels.md` rd. 52) = `REGULI-COMUNE.md` §5. Loc unic: RC §5.
- Blocul «Dezvoltarea observațiilor» (bold) copiat în `tone_of_voice.md:25`, `verificare.md:32`, `instagram_carousel_prompt.md:110`, `instagram_post_prompt.md:70`, `instagram_reels_prompt.md:51`. Loc unic: RC §1.
- Blocul «PLATFORME» în 6 prompturi (RC §2); bannerul «Pasul 0» în 5 prompturi (`CLAUDE.md`).
- Caption: `verificare.md:60` spune «fără cifre repetate aici» și apoi repetă cifrele; același lucru în `instagram_photo_prompt.md:127`, `agent-carusel.md` rd. 46 (regula 16), `agent-poza.md` rd. 35 (regula 8). Loc unic: `tone_of_voice.md` (Caption IG).
- `unelte.md:19` conține cifre de performanță (94%, 91%) într-un fișier de unelte.

**32. Roluri suprapuse și responsabilități neclare**
- Patru agenți scriu prompturi de imagine: `agent-poza`; `agent-postare` (`agent-postare.md` rd. 52, regula 19, deși cheamă regulile lui `agent-poza`); `agent-carusel` (rd. 56–59, regulile 22–25); `visual-designer` (la Studio). Rolul lui `agent-poza` nu se mai deosebește clar de al celorlalți.
- `auditor-copywriting` Partea B, pct. 13 și 15 («Nu rămân fișiere vechi sau contradictorii») = sarcina `auditor-reguli`.
- Cine atribuie rubrica unei idei: nicio fișă nu spune (director? brief? orchestrator?).
- Cine asigură coerența rubrică–tip–format: nimeni.
- Analiza de duminică: proprietar = directorul în `prompts/director_marketing.md:66`; lipsește din responsabilitățile din `.claude/agents/director-marketing.md` (§2, §3). Lista de citit a promptului (`director_marketing.md:11–14`) nu conține `abordare-noua`, dar fișa o conține (`:63`): aceeași sarcină, instrucțiuni diferite.

**33. Fișierul `orchestrator.md`: BLOCANTELE din raportul «dupa-aplicare» (1 și 2)**
- Reconfirmat în text: pct. 3 (rd. 9) enumeră acum explicit pașii de coordonare (citirea ca cititor nou, controlul Grep, compararea parafrazei, citirea critică). Pct. 6 (rd. 12) enumeră excepțiile de scriere (Fișa de surse, `haine_folosite.md`, statusul din plan, derivatele).
- Cele două BLOCANTE din `audit/2026-11-14-audit-reguli-dupa-aplicare.md` par acoperite în textul de acum. Nu am însă un raport «după aplicare» pentru ele: statut PARȚIAL.
- Rămâne: `orchestrator.md:59` («rapoartele vechi trec în `_verificari/`») este o mutare fără subiect; pct. 6 nu o enumeră.

---

## 5. CURĂȚENIA: PĂSTRĂM / CORECTĂM / ARHIVĂM / ELIMINĂM (propuneri; nimic aplicat)

**PĂSTRĂM**
- GRESELI 1–4, 8–10, 13–15, 18–21, 23–24; RC §1, §4, §5; Pasul 0 din `CLAUDE.md`.
- Protocolul regulilor, regula BLOCANT, lista de 14 agenți (= 14 fișiere în `.claude/agents/`, reconfirmat).
- `orchestrator.md` (coordonare, «PENTRU-ANDREEA», rapoarte); `unelte.md` rd. 9–13, 24–28.
- `abordare-noua/00–05` (textele ei, nemodificate).
- `tone_of_voice.md` (loc unic caption/întrebare/hook); `reguli_imagini.md` (loc unic imagini).
- Fluxul executant → director → `verificator-fapte` → `auditor-copywriting` → Andreea → `verificator-imagini`; `arbitru`.

**CORECTĂM**
- Rutare pe 2 pași, câmpurile «Rubrică» și «Format» în brief; trimiterea la `abordare-noua/` în cele 13 fișe lipsă (nr. 1–4, 22–23).
- Cele 10 locuri cu produse generice la EDUCAȚIONAL (nr. 24).
- Cele 4 locuri cu regula întrebării (nr. 29).
- «Pauza SCOASĂ» (nr. 25); `plan_continut.md` (banner dublu).
- Limita Studio (nr. 26); marcajele [PROPUS] (nr. 28).
- Typo și titlul GRESELI (nr. 30); RC §3, profil §2 și `audience.md` după decizia pe public (nr. 6).
- `agent-reels.md` regula 2 și 14, `agent-stories.md` regulile 1–3 și 16, după deciziile pe Reels/Stories.
- `instagram_photo_prompt.md:79–86` (paleta crem/neutru, produse doar la EXPERIENȚĂ/MIXT) după decizia pe paletă/produse.

**ARHIVĂM (mutare, nu ștergere; câte un «da» per fișier sau secțiune)**
- `STARE.md` de la rd. 19 («Istoric (neșters)»): stări rezolvate, reguli anulate (ex. rd. 38 «ANULAT 30.10»). Ea a cerut să nu se șteargă planurile și postările (`STARE.md:3`), deci doar mutare.
- `content_agent/CLAUDE.md`: secțiunile «Prima revizie (2026-09-23)», «Roadmap real», «Fișiere active adăugate recent» (dublură cu «Structura proiectului»).
- `plan_continut.md:91–201`: planul vechi 04.11–10.11, după ce Ma 10 e postat (condiția din rd. 91 e îndeplinită după `STARE.md:145, 148`).

**ELIMINĂM (text duplicat sau mort, nu fișiere; aprobare per fișier)**
- Dublurile din nr. 31, păstrând locul unic.
- Bannerele «nu se mai aplică» (nr. 30) și rd. 200 din `verificare.md`.
- Regulile cu proveniență neconfirmată (`auditor-copywriting.md:47, 65`) DOAR după decizia ei.
- Nu propun ștergerea niciunui fișier.

---

## 6. VERIFICAREA FIECĂRUI AGENT (cererea, pct. 6)
Legendă: ✓ = fișa conține; ✗ = absent; parțial = parțial; n/a = nu se aplică.

| Agent | Poziționare (01 §1) | 5 rubrici (nume din 02) | Rubrici ≠ formate | Identitate vizuală (03/04) | Copywriting | Responsabilități | Dublare |
|---|---|---|---|---|---|---|---|
| director-marketing | ✓ prin citire (`:63`) | parțial (citește, nu aplică) | ✗ (brief: Pilon/Tip) | parțial (citește 03/04) | ✓ | ✓ (analiza de duminică lipsește din fișă) | cu `creative-director` la idei |
| agent-postare | ✗ | ✗ | ✗ | ✗ (identitatea veche) | ✓ | ✓ | scrie promptul de poză = zona `agent-poza` |
| agent-carusel | ✗ | ✗ | ✗ | ✗ (reg. 23) | ✓ | ✓ | «text și vizual» = zona `visual-designer` |
| agent-poza | ✗ | ✗ | ✗ | ✗ (reg. 20 crem/neutru) | ✓ | ✓ | cu `agent-postare` |
| agent-reels | ✗ | ✗ | ✗ | nu citește identitatea vizuală | ✓ | ✓ | – |
| agent-stories | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ | – |
| creative-director | ✗ | ✗ | ✗ | ✗ | ✓ (nu scrie texte) | ✓ | cu director la idei |
| visual-designer | ✗ | ✗ | ✗ | ✗ (reg. 6) | n/a | ✓ | cu `agent-carusel`/`agent-poza` la prompturi |
| verificator-fapte | ✗ | ✗ | ✗ | n/a | n/a (declarat) | ✓ | parțial cu `auditor-copywriting` |
| verificator-imagini | ✗ | ✗ | ✗ | ✗ (nu verifică recognoscibilitate) | n/a | ✓ (reg. 1 vs 12 contradictorii) | – |
| auditor-copywriting | ✗ | ✗ | ✗ | punctul 3 «consistență cu identitatea», fără definiție | ✓ | ✓ | Partea B vs `auditor-reguli` |
| auditor-reguli | ✗ | ✗ | ✗ | n/a | n/a | ✓ | – |
| research | ✗ (public din RC §3) | ✗ | ✗ | n/a | n/a | ✓ | – |
| arbitru | ✗ | ✗ | ✗ | n/a | n/a | ✓ | – |

**Modificări propuse pe agent (toate cer aprobarea ei, pe text exact):**
- **Toți 14:** o trimitere comună în lista de citit la `abordare-noua/00` (direcție și ordine de prioritate), `02` (rubrici) și `01 §1` (poziționare), și linia de prioritate aliniată la `00:5`.
- **director-marketing:** câmpurile «Rubrică»/«Format» separate în șablon; analiza de duminică în §2; lista de citit din `prompts/director_marketing.md:11–14` aliniată cu fișa; reg. 16–17 (ritm, «dau note»).
- **agent-postare / agent-carusel / agent-poza / agent-stories / agent-reels:** rubrica din brief înaintea formatului; regula produselor reale la EDUCAȚIONAL (nr. 24); `agent-poza` reg. 10–11, 20 și `agent-carusel` reg. 23 după deciziile 18–19; `agent-reels` reg. 2 și 14 și `agent-stories` reg. 1–3, 16 după deciziile pe Reels/Stories; clarificat cine scrie promptul de imagine.
- **creative-director / visual-designer:** reg. 4 / reg. 6 după decizia 5.
- **verificator-imagini:** reg. 1 aliniată la `reguli_imagini.md:52`.
- **auditor-copywriting:** 5(d) (întrebarea); definiția lui «identitate» la punctul 3; proveniența pct. 11/20 după decizia ei.
- **auditor-reguli / arbitru:** reg. 6 / §3 pct. 3 aliniate la `00:5`.
- **research:** `research.md` regula 19 (public) după decizia pe public. **verificator-fapte:** doar trimiterea comună.

---

## 7. VERIFICAREA DE CONSISTENȚĂ (încheierea cerută)
**Nu, sistemul NU este consistent.**
- Toți agenții folosesc aceeași ordine de fișiere (GRESELI → RC → fișă → profil), dar NU aceeași structură editorială (rubrici) și NU aceleași definiții (rubrică / format / tip / pilon / serie).
- Primesc aceleași informații strategice de bază: 1 din 14 (director), parțial.
- Cele 5 rubrici sunt aplicate corect de 0 din 14 agenți; recunoscute (citite) de 1.

---

## 8. Constatările în cele 4 grupe
**Grupa 1 — confirmate direct în sursă:** nr. 1–5, 6–21, 22–33 (toate cu fișier:rând). Public, Reels, Stories, ritm, KPI și fotografiile reale au fost reconfirmate prin citire directă a ambelor părți. Rubricile apar doar în `director-marketing.md:63` (indirect) și în `abordare-noua/`, `STARE.md:6`, `preferinte.md` (grep).

**Grupa 2 — neconfirmate (NEVERIFICAT):**
- Dacă `main` de pe GitHub e identic cu copia locală a cererii.
- Dacă arhitectura Studio a fost aprobată (nr. 27).
- Textul exact al lui `preferinte.md` pentru intrările din 14.11 (am văzut doar linii din grep; fragmentele lungi au fost omise de unealtă).
- Conținutul `knowledge/` (produse_incercate, despre_mine, analiza_ten etc.) și al `outputs/` (inclusiv `idei_in_asteptare.md`, `planuri/INDEX.md`, `log.md`, `retro/`).
- Dacă raportul v1 al auditului `reset-sistem` (din `outputs/rapoarte/`) mai există. Fișa mea interzice citirea lui `outputs/`.
- Numerotarea de rând din `content_agent/CLAUDE.md` (text primit în context, fără numere).

**Grupa 3 — ipoteze:**
- Că `01:32, 48` («același chip feminin generat AI») se referă la fața ei în imaginile generate (interpretare; ea n-a precizat).
- Că «tipul implicit» al rubricilor Face-Off și Diaries ar putea cere schimbarea regulii X vs Y (`CLAUDE.md`, pct. 6) dacă ea vrea păreri personale în comparații.
- Că `01` ar trebui tratat ca regulă (după `00`) și nu ca brief neaprobat (`01:3`): depinde de statutul pe care i-l dă ea.

**Grupa 4 — decizii care aparțin Andreei (lista acțiunilor cerută la pct. 7.8):**
1. Corespondența numelor din `03` cu cele din `02` (nr. 1).
2. Relația rubrici ↔ piloni noi ↔ piloni vechi ↔ tip-sursă ↔ tip-obiectiv ↔ Studio (nr. 2, 4, 5).
3. Rutarea pentru «Beauty Stories» (nr. 3) și rutarea pe două pași.
4. Public țintă: `01:25` sau RC §3 (nr. 6).
5. Reels, Stories, TikTok, ritm (4 vs 7), KPI (nr. 7–11).
6. Fotografii reale: cine le face (nr. 12). **BLOCANT.**
7. Chip AI, «dau note», review negativ, comentarii, postări personale non-beauty (nr. 13–17).
8. Paleta, compoziția, textul puțin, lumina cinematică (nr. 18–21).
9. Prioritatea și ordinea de citire (nr. 22–23).
10. Statutul lui `01` (brief sau regulă), arhitectura Studio, limita Studio 1 vs 1–2, pauza planului, marcajele [PROPUS] (nr. 25–28).
11. Arhivarea: `STARE.md` istoric, secțiunile din `CLAUDE.md`, planul vechi din `plan_continut.md`.
12. Eliminarea textelor moarte și a dublurilor (nr. 30–31).
13. Ce înseamnă pentru audit «planurile editoriale și ideile de conținut» (ambiguitate de domeniu): fișa mea interzice citirea `outputs/`, dar `idei_in_asteptare.md` și `outputs/planuri/` sunt acolo. Nu mi-am extins domeniul; aștept decizia.

---

## 9. EVIDENȚA FIȘIERELOR CITITE
**Integral:** `00-cererea-andreei-full-project-audit.md` (1–140); `GRESELI-CARE-NU-SE-REPETA.md` (1–30); `REGULI-COMUNE.md` (1–43); `orchestrator.md` (1–65); `verificare.md` (1–227); `unelte.md` (1–28); `STARE.md` (1–181, citit în două bucăți); `context/instagram_brand_strategy_profile.md` (1–69); `context/abordare-noua/00–05` (integral); `context/brand.md`, `audience.md`, `identitate_vizuala.md`, `content_strategy.md`, `tone_of_voice.md`, `reguli_imagini.md`, `limba_romana_beauty.md`, `plan_continut.md`, `hashtaguri.md`, `haine_folosite.md`; toate cele 14 fișe din `.claude/agents/` (`auditor-reguli`, `director-marketing`, `agent-postare`, `agent-carusel`, `agent-poza`, `agent-reels`, `agent-stories`, `auditor-copywriting`, `verificator-fapte`, `verificator-imagini`, `arbitru`, `research`, `creative-director`, `visual-designer`); toate cele 8 din `prompts/` (`README`, `director_marketing`, `studio_campanie`, `instagram_carousel_prompt`, `instagram_stories_prompt`, `instagram_photo_prompt`, `instagram_post_prompt`, `instagram_reels_prompt`); `audit/2026-11-14-audit-reset-sistem.md` (1–268); `audit/2026-11-14-audit-reguli-dupa-aplicare.md` (1–109). `content_agent/CLAUDE.md` și `CLAUDE.md` rădăcină: textul complet primit în context (fără numere de rând).

**Parțial:** `context/preferinte.md`: NECITIT efectiv; doar rândurile returnate de un grep țintit (rd. 729–778, cu mai multe linii lungi omise de unealtă). Lista rămâne NEVERIFICATĂ pentru restul.

**Necitit (cu motiv):**
- `knowledge/` (toate fișierele): nu e în lista obligatorie a fișei; cererea ei le include («documentele de referință»), deci verificarea e incompletă pe acest punct.
- `outputs/` (inclusiv `log.md`, `idei_in_asteptare.md`, `planuri/`, `briefuri/`, `rapoarte/`, `_verificari/`): fișa mea interzice (regula 3.2).
- `delegari/cereri/*` și `delegari/jurnal-delegari.md`: nu sunt în lista obligatorie; nu le-am deschis.
- `.claude/agents-retrase/`: fișiere retrase; neverificate.
- Pagina GitHub a cererii: nedeschisă.

**Verificare incompletă** pentru domeniul larg al cererii (toate materialele). Pentru reguli (fișele, prompturile, `context/`, fișele din `.claude/agents/`): completă, cu excepția lui `preferinte.md`.

---

## 10. REGULI VERIFICATE
- Contradicții între reguli: ✗ (nr. 1–5, 6–21, 22–29)
- Reguli învechite (pauza «SCOASĂ», regula întrebării, bannere moarte): ✗ (nr. 25, 29, 30)
- Ordinea de prioritate indicată pentru fiecare conflict: ✓ unde se poate; ✗ nerezolvabile marcate BLOCANT (nr. 1–5, 12, 22)
- Dubluri care pot diverge, cu loc unic propus: ✗ (nr. 31)
- Trimiteri rupte: ✓ pentru cele verificate (`abordare-noua/00–05`, `studio_campanie.md`, `audit/`, `delegari/`, 14 fișe = 14 fișiere); NEVERIFICAT pentru `outputs/retro/`, `outputs/planuri/INDEX.md`
- Reguli imposibile: ✗ (nr. 12 fotografii reale; `01:56` acțiuni pe platformă, colaborări)
- Sursă și statut (Andreea + dată): ✗ pentru nr. 28; ✓ pentru restul reglementărilor 14.11
- Aceeași sarcină, instrucțiuni diferite: ✗ (nr. 24, 29, 32; lista de citit a directorului)
- Pasul 0 (tip → surse): ✓ nu se bat între ele; tensiune cu rubricile (X vs Y) pusă la «decide Andreea»; STUDIO lipsește din bannerele celor 5 prompturi și din `director_marketing.md:3` (minor)
- BLOCANT marcat la fiecare conflict nerezolvabil: ✓ (nr. 1, 2, 3, 4, 5; plus 12 și 22)
- Nu am modificat nicio regulă: ✓ · nu am atins `outputs/`: ✓ · nu am scris fișiere în repo: ✓ (raportul e în acest mesaj)
- Domeniul respectat, fără extindere: ✓ (ambiguitatea cu `outputs/` raportată, nu rezolvată singură)
- Citire integrală a listei din fișă: ✗ (`preferinte.md` doar grep; `knowledge/` și `outputs/` necitite)
- Regula 9 (nu formulez experiențe): nu se aplică

## 11. Pentru orchestrator
**Rezultat: CONFLICTE.** BLOCANT: nr. 1, 2, 3, 4, 5, plus 12 (fotografii reale) și 22 (ordinea de prioritate). Verificare incompletă (secț. 9). Fluxul afectat: rutarea cererilor (nr. 3, 4), brief-ul (nr. 2, 4) și orice plan nou. Planul e pe pauză, deci nimic nu rulează pe regulile contradictorii până reia ea.

Prezintă-i Andreei raportul integral și nu aplica nimic fără aprobarea ei pe textul exact (protocolul `CLAUDE.md`, pașii 2–6). După aplicare mă rulezi din nou pe lot (pasul 9). Observațiile de coordonare se scriu separat, sub raport.
