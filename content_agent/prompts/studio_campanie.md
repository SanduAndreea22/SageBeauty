# Seria «Studio» — campanii creative cu produse reale (LOC UNIC al regulilor seriei)

> Decizia Andreei, 12.11.2026: «Păstrăm autenticitatea. Produse reale, fotografiile mele ca referință, fără ambalaje inventate și fără beneficii fabricate. Imaginile AI sunt marcate corespunzător. Vocea rămâne a mea. Chiar dacă vizualul arată ca o campanie Dior, descrierea nu trebuie să sune ca o reclamă oficială Dior.» Brief original: `knowledge/examples/2026-11-12-brief-beauty-creative-studio.md`. Referință de format (nu de copiat): `knowledge/examples/2026-11-12-exemplu-carusel-panoramic-dior-lip-glow/`.

## Ce este
Un tip NOU de conținut: **STUDIO** = concept creativ de produs, 3–5 slide-uri, estetică editorială/«campanie» (Luxury Beauty Editorial, Pink Luxury, Minimalist Beauty, Cinematic Product Photography, Soft Glam, Beauty Still Life, panoramă pe 3 panouri etc.). Pe contul SageBeauty rămâne o serie separată; restul feedului nu se schimbă.
**Excepție aprobată (12.11)** de la «să nu arate ca reclamă» (profil §7/§9, `identitate_vizuala.md`, `reguli_imagini.md`): DOAR pentru seria Studio, DOAR la vizual. Tonul, vocea și faptele rămân ca până acum.

## Reguli (toate obligatorii)
1. **Produse reale, cu denumirea exactă.** Se verifică (agentul `research` + `knowledge/`). Nu se inventează produse, nuanțe, ingrediente, beneficii, rezultate. Ce nu se poate verifica se spune explicit (NEVERIFICAT).
2. **Poza reală a produsului = referință obligatorie** (de preferință fotografiile ei din `knowledge/poze/`). Fără poză: nu se scrie prompt de generare; se cere poza de la Andreea (orchestratorul o întreabă). Forma, proporțiile, culorile, capacul, eticheta nu se schimbă pentru a arăta mai bine. Fără ambalaje inventate.
3. **Fapte despre produs** doar din: listele de ingrediente date de ea, descrierile paginilor oficiale (scrise «conform mărcii», eticheta [O]) sau `research` cu URL. **Părerile ei NU intră** decât dacă le cere explicit (ca la EDUCAȚIONAL). Beneficiile din materialele brandului nu se scriu ca fapte proprii.
4. **Vocea e a Andreei.** Caption: prietenă care povestește, ca în `context/tone_of_voice.md` (fără ton de reclamă, fără «luxury copy», max 2–3 emoji, hashtag-uri max 5, întrebare la final conform regulii). Nu suna a reclamă oficială a brandului.
5. **Textul de pe imagini:** în română, scurt, editorial (stare/idee/întrebare), cu litere clare, lizibil pe telefon (ș ț cu virgulă); **fără beneficii inventate, fără sloganuri ale brandului, fără wordmark/logo de brand adăugat ca element grafic** (rămâne doar ce e scris pe ambalajul real din poza de referință). Textul nu repetă caption-ul.
6. **Marcare AI:** fiecare imagine e generată AI. Caption-ul se încheie cu o linie clară (ex. «Imagine generată cu AI, concept creativ») și în `-PENTRU-ANDREEA.md` stă reminder-ul să activeze eticheta de conținut AI din aplicație (Instagram/TikTok) la postare. Nu se prezintă ca fotografii oficiale ale brandului.
7. **Variație:** nu se repetă aceeași estetică, paletă sau compoziție în două postări Studio consecutive; fiecare produs/brand primește identitate vizuală potrivită. Aceeași regulă de nerepetare a ideilor ca la restul (`CLAUDE.md`, ultimele 7 postări din `outputs/log.md`).
8. **Ritm:** probă, **1 postare Studio pe săptămână**, doar din planul aprobat (după 17.11); măsurată ca restul (24h/48h; plus vizite profil și urmăritori noi, vezi `outputs/rapoarte/2026-11-12-retentie-si-follow.md`). Nu se postează nimic fără aprobarea ei.
9. **Proactivitate controlată:** agenții propun concepte, produse, combinații, serii sezoniere, dar nu intră nimic în plan fără «da» de la ea.

## Fluxul (4 roluri ale Andreei → agenții noștri)
01 Beauty Researcher = `research` (descoperă produse/lansări reale, cu surse) → 02 Creative Director = `creative-director` (3 concepte, Andreea alege) → 03 Visual Designer = `visual-designer` (art direction + prompturi complet, cu poza de referință) → 04 Social Media Strategist = `agent-carusel` (texte pe slide-uri, caption IG, TikTok, în vocea ei) + `director-marketing` (loc în plan, ritm, aviz, măsurare) → verificări ca la carusele: `evaluator-romana` (2 etape) → `corector-logica` → `verificator-fapte` → `paznic-reguli` → `auditor-copywriting` (ultimul) → Andreea generează → `verificator-imagini` (mărit, slide cu slide).
Fișiere: `outputs/studio/AAAA-LL-ZZ-nume-campanie.md` + `...-PENTRU-ANDREEA.md`; verificările în `outputs/studio/_verificari/`.

## Quality control (la fiecare campanie)
Produs real? Denumire corectă (sursă)? Poza ei folosită ca referință? Coerență vizuală pe slide-uri? Text lizibil? Diferențiere față de campaniile generice și de postarea Studio anterioară? Ambalajul nu e prezentat ca reproducere fidelă? Marcarea AI e prezentă? Descrierea nu sună a reclamă oficială?
