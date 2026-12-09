# Comparația 43: `.claude/agents/visual-designer.md` cu abordarea nouă (19.11.2026)

Cerere: `delegari/cereri/2026-11-19-0200-auditor-reguli-comparatie-43-visual-designer.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă. Nu am modificat nicio regulă și nu am atins `outputs/`. Agenții retrași nu au fost verificați.

**Verdict: CONFLICTE (3 contradicții). Fără BLOCANT** (în toate trei câștigă abordarea nouă / deciziile 14.11+, iar fișa se actualizează).

## A. Contradicții cu abordarea nouă

**1. «La diferență câștigă fișierul-sursă» și BLOCANT, fără excepția din 14.11 (punctul a)**
- Fișa, rd. 7: «Sursa de adevăr pentru regulile seriei: content_agent/prompts/studio_campanie.md. La diferență câștigă fișierul-sursă.»
- Fișa, rd. 41: «Dacă două reguli se bat cap în cap: «BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>».»
- Câștigă: `abordare-noua/00-CITESTE-ma.md` rd. 5 («Unde un fișier vechi spune altceva decât acest folder ... câștigă acest folder»); `GRESELI-CARE-NU-SE-REPETA.md` rd. 3 (excepția 14.11: câștigă abordarea nouă, fără anunț; se anunță doar conflictele între reguli la fel de noi sau neacoperite); `preferinte.md` rd. 1050–1051 și rd. 1144 («Excepția la „câștigă fișierul-sursă” se aplică și celorlalte fișe pe măsură ce le comparăm»).
- Corectură propusă (în `visual-designer.md`, formulele din fișele aliniate azi):
  - rd. 7, ultima propoziție: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+ din `preferinte.md`, care câștigă.»
  - rd. 41: «Dacă două reguli se bat cap în cap: «BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>». Excepție (Andreea, 14.11): dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, câștigă ea, fără BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea.»

**2. Lista de citit fără `abordare-noua/01`–`06` (punctul b)**
- Fișa, rd. 7: «Citește întâi, integral: ... abordare-noua/00-CITESTE-ma.md, content_agent/REGULI-COMUNE.md ... și această fișă». Rd. 33 («Citești:») nu cuprinde `01`–`06` (nici `03`, `04` sau `06`).
- Câștigă: `abordare-noua/00` rd. 3 («Se citesc înainte de orice conținut sau plan (directorul și toți agenții)»); `REGULI-COMUNE.md` rd. 3 și §4 rd. 24 (`01`–`06` înainte de orice conținut sau plan, de director și executanți); `preferinte.md` rd. 1057 și rd. 1144.
- Corectură propusă: rd. 33, la «Citești:» se adaugă `content_agent/context/abordare-noua/01`–`06` (în special `03` direcția vizuală pe rubrici, `04` recognoscibilitate și fața ei, `06` brieful seriei Studio), ca în `agent-carusel.md`. Variantă selectivă (ca la `research`/`verificator-imagini`, 40–42): `00` apoi `03`, `04`, `06`; restul doar dacă conceptul le atinge. Alegerea variantei: Andreea.

**3. RUBRICA lipsește din Pasul 0 al fișei (punctul c)**
- Fișa, rd. 15: «Pasul 0: `TIP: STUDIO` și Fișa de surse la începutul fișierului.»; rd. 34 («Primești») nu cuprinde rubrica. Nicăieri în fișă nu apare «RUBRICA».
- Câștigă: `abordare-noua/00` rd. 9 (cele cinci rubrici, numele exacte) + `02`; `preferinte.md` rd. 979 (D3: Studio are rubrică) și rd. 982 (rubrica la Studio o propune `creative-director`); `studio_campanie.md` rd. 91 («Fișa de surse (`TIP: STUDIO`, ..., RUBRICA ...) o scrie fiecare agent în fișierul lui»); `REGULI-COMUNE.md` rd. 39.
- Corectură propusă (în `visual-designer.md`):
  - rd. 15: «Pasul 0: `TIP: STUDIO` și Fișa de surse la începutul fișierului, cu RUBRICA preluată din `concepte.md` (propusă de `creative-director` din cele 5; numele exacte: `context/abordare-noua/02-rubrici-editoriale.md`).»
  - rd. 34, la «Primești:» se adaugă «rubrica (din `concepte.md`)».

## B. Lipsă sau fără acoperire în cuvintele ei (propuse spre decizie, nu contradicții)

- **Direcția vizuală pe rubrică (`03`) vs. autonomia vizuală (punctul d).** Fișa dă autonomie totală pe paletă, lumină, stil (rd. 10, 17). `03` dă stil pe rubrică (Beauty Stories cinematic etc.), dar Studio e exceptat (`identitate_vizuala.md` regula 8; `studio_campanie.md` rd. 10 «vizualul seriei e separat»; D1, `preferinte.md` rd. 979). Nu e contradicție. De decis de Andreea: dacă direcția pe rubrică (`03`) e doar sursă de inspirație pentru visual-designer sau nu intră deloc la Studio. Până atunci: nimic de schimbat.
- **Pauza planului (punctul c).** Fișa nu pomenește calendarul sau pauza; visual-designer nu pornește singur (e pornit de orchestrator după `agent-carusel`), deci nu există conflict. Frontmatter «item din plan»: nu există în fișă (nimic de șters). Clauza de pauză nu e necesară aici.
- **Trăsăturile ei fidele (punctul e).** Rd. 28 («Fața ei apare doar dacă conceptul o cere; atunci se aplică `reguli_imagini.md` și blocul de fidelitate din `identitate_vizuala.md`») e în acord cu `abordare-noua/04` («Trăsăturile mele rămân fidele și constante. Compozițiile, unghiurile, machiajul, expresiile și scenele pot varia»). Opțional: «trăsăturile rămân fidele (`identitate_vizuala.md`, regula 7)». Nu e contradicție.
- **Recognoscibilitatea (`04`).** Fișa cere compoziție diferită pe slide (rd. 26) și nu repetă estetica postării Studio anterioare (rd. 31); Studio e exceptat de la regula 8 (D1). Nicio modificare.
- **Diferență între fișiere, fără legătură cu abordarea nouă (nu se raportează acum):** alt textul pus de `visual-designer` (`studio_campanie.md` rd. 30; `REGULI-COMUNE.md` rd. 41) nu apare în responsabilitățile fișei (rd. 4, rd. 35). Notat doar ca informație, nu ca punct al comparației.

## C. Verificate, fără contradicție cu abordarea nouă
- (f) Panorama «12:5 tăiată în 3» (rd. 17) și zona de cusătură: conform `studio_campanie.md` rd. 31 și 79; rămâne. Formatul 4:5 pe slide: neschimbat.
- (g) Poza reală a produsului din repo ca referință obligatorie (rd. 24) și «nu ceri poza la Andreea» (rd. 24): conform `studio_campanie.md` Limite pct. 1 și `preferinte.md` rd. 871 (Studio neschimbat). Fișa nu conține «Andreea nu face poze»/«mereu prompt»; nu pomenește pozele ei reale (nu e conflict). Imagini AI: rd. 26 și 30 (fără mențiuni AI; marcarea de Andreea prin funcțiile native ale platformei) conform `studio_campanie.md` Limite pct. 3.
- (h) Textul pe imagini în română, litere clare (rd. 26); fără hashtag-uri în fișă; paletă și lumină la alegerea lui (rd. 17), deci flexibile (compatibil cu `preferinte.md` rd. 817).
- (i) Registrul de haine: absent; Studio exceptat (`preferinte.md` rd. 1030).
- (j) Adnotări istorice și etichete vechi (A12, N4, N2, E7, A4, `editor`, `paznic-reguli`, `evaluator`, Threads, Canva, «categoria», piloni): căutate cu Grep în fișă, nu există. «rolul 03» (rd. 10) este numerotarea celor trei roluri Studio (la fel «rolul 02» în `creative-director.md`), nu o etichetă veche.
- (k) Povești imaginare la Studio (D4): rd. 20 («fără să schimbi conceptul, povestea sau faptele») nu intră în conflict; nu se șterge nimic.
- Fără logo/wordmark/slogan și fără mențiuni AI (rd. 26, 30): conform `studio_campanie.md` Limite pct. 3.

## D. Evidența surselor
- **Citite integral:** cererea; `.claude/agents/visual-designer.md` (45 rd.); `GRESELI-CARE-NU-SE-REPETA.md` (30 rd.); `abordare-noua/00`–`06`; `REGULI-COMUNE.md` (45 rd.); `prompts/studio_campanie.md` (94 rd.); `context/identitate_vizuala.md` (74 rd.); `context/reguli_imagini.md` (65 rd.); `audit/comparatie-38-creative-director.md` (model); `context/preferinte.md` rd. 700–1181 (de la prima intrare din 14.11, rd. 708, până la ultimul rând al fișierului, fără goluri).
- **Primit în context, nu deschis ca fișier:** `content_agent/CLAUDE.md` (text dat în contextul sesiunii); trimiterile la el nu sunt verificate pe fișier.
- **Necitite (nu țin de comparația pe un singur fișier):** `preferinte.md` rd. 1–699 (anterior 14.11); `orchestrator.md`, `verificare.md`, `unelte.md`, profilul strategic, `tone_of_voice.md`, `knowledge/examples/...dior-lip-glow/README.md` (citat de fișă, doar existența confirmată prin Glob), restul prompturilor și fișelor. Nu declar verificat nimic în afara fișierului nr. 43. Verificarea cerută (contradicție cu abordarea nouă, pe fișierul 43) este completă; **NEVERIFICAT:** numerele de rând din `content_agent/CLAUDE.md`.

## E. Constatările pe grupe
- **Confirmate direct în sursă:** A1, A2, A3 (citate cu rând din ambele părți); căutarea Grep fără etichete vechi.
- **Neconfirmate:** rândurile din `content_agent/CLAUDE.md` (nu l-am deschis ca fișier).
- **Ipoteze:** A2, varianta selectivă (`00` + `03`, `04`, `06`) ca alternativă la `01`–`06` integral (după precedentul 40–42).
- **Decizii care îi aparțin Andreei:** dacă direcția pe rubrică (`03`) intră sau nu la Studio (B); varianta de citire (integral sau selectiv, A2); restul urmează deciziile ei deja luate.

## F. Reguli verificate
- ✗ «Câștigă fișierul-sursă» / BLOCANT cu excepția 14.11 (A1)
- ✗ Lista de citit cu `abordare-noua/01`–`06` (A2)
- ✗ RUBRICA în Pasul 0 / Fișa de surse la Studio (A3)
- ✓ Fața ei: trăsături fidele, blocul de fidelitate (rd. 28)
- ✓ Recognoscibilitate: Studio exceptat (D1)
- ✓ Panoramă 3 slide-uri, formatul imaginilor
- ✓ Poza reală de referință; produse reale din repo; fără poză cerută la Andreea
- ✓ Imagini AI declarate doar prin etichetele native; fără logo/slogan/mențiuni AI
- ✓ Text pe imagini în română; paleta/lumina flexibile
- ✓ Fără piloni, «categoria», Threads, Canva, agenți retrași, A12/N4/N2/E7/A4
- ✓ Povești imaginare (D4) neatinse
- Nu se aplică: pauza planului (fișa nu ține calendarul), registrul de haine (Studio exceptat), hashtag-uri, ritm

Verificări: nicio regulă modificată; nu am atins `outputs/`; am scris doar în `content_agent/audit/`.
