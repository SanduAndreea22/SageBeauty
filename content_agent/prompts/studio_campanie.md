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
5. **Textul de pe imagini [fără wordmark/logo/slogan: decizie propusă de orchestrator, de confirmat]:** în română, scurt, editorial (stare/idee/întrebare), cu litere clare, lizibil pe telefon (ș ț cu virgulă); **fără beneficii inventate, fără sloganuri ale brandului, fără wordmark/logo de brand adăugat ca element grafic** (rămâne doar ce e scris pe ambalajul real din poza de referință). Textul nu repetă caption-ul.
6. **Marcare AI (decizia Andreei, 12.11):** imaginile sunt generate AI. **NU se adaugă mențiuni precum «imagine generată cu AI» în caption, în textele caruselului sau pe imagini.** Dacă Instagram/TikTok cer declararea conținutului generat cu AI, aceasta se face EXCLUSIV prin funcțiile native de etichetare ale platformei, de către Andreea la postare; agenții nu introduc astfel de mențiuni în conținutul editorial. În `-PENTRU-ANDREEA.md` stă doar un reminder scurt pentru ea să activeze eticheta nativă (instrucțiune pentru ea, nu conținut de postare). Nu se prezintă ca fotografii oficiale ale brandului. Caption-ul rămâne în limitele din `tone_of_voice.md` (nu se mai adaugă nicio linie de marcare).
7. **Variație:** nu se repetă aceeași estetică, paletă sau compoziție în două postări Studio consecutive; fiecare produs/brand primește identitate vizuală potrivită. Aceeași regulă de nerepetare a ideilor ca la restul (`CLAUDE.md`, ultimele 7 postări din `outputs/log.md`).
8. **Ritm [propus de orchestrator, de confirmat]:** probă, **1 postare Studio pe săptămână**, doar din planul aprobat (după 17.11); măsurată ca restul (24h/48h; plus vizite profil și urmăritori noi, vezi `outputs/rapoarte/2026-11-12-retentie-si-follow.md`). Nu se postează nimic fără aprobarea ei.
9. **Concepte neașteptate (Andreea, 12.11):** agentul poate și trebuie să propună și concepte COMPLET neașteptate, nu doar să reproducă estetica brandurilor premium (ex. un produs într-un context neașteptat, o poveste vizuală neobișnuită, un format surprinzător, umor, joc, contrast). La fiecare rundă de 3 concepte, **cel puțin unul** iese din estetica «luxury/editorială». Limitele rămân aceleași: produs real, poza ei ca referință, fără ambalaj sau beneficii inventate, vocea ei, imagini AI marcate; neașteptatul e în idee și în vizual, nu în fapte.
10. **Proactivitate controlată:** `creative-director` propune concepte, combinații de produse și idei de serii DOAR ca propuneri către orchestrator (→ `director-marketing`, care decide planul); nu intră nimic în plan fără «da» de la Andreea.

## Format (decizia Andreei, 12.11)
Postarea Studio e un **carusel, făcut ca celelalte carusele ale noastre** (Instagram carusel + TikTok photo mode, un prompt = o imagine, același pachet de postare), NU o postare «grid» de profil (imagine tăiată în 3 postări separate lângă ele pe profil). Panorama (mai jos) rămâne doar un procedeu vizual în interiorul caruselului: slide-uri care continuă unul din altul la swipe.

## Panorama (aprobată de Andreea, 12.11, ca excepție pentru TIP: STUDIO)
Se folosește doar când conceptul o justifică; nu e obligatorie. Fluxul obișnuit SageBeauty rămâne 4:5. Andreea generează O SINGURĂ imagine lată (3 panouri 4:5 lipite = raport 12:5; un prompt = o cerere = o imagine); orchestratorul o taie în 3 slide-uri 4:5 cu PIL (originalul se păstrează; `unelte.md`); textul nu stă pe linia de tăiere. `verificator-imagini` verifică fiecare slide mărit ȘI continuitatea dintre slide-uri.

## Predări între agenți (intrări → ieșiri)
| De la → la | Ce se transmite | Ce livrează cel care primește |
|---|---|---|
| `research` → `creative-director` | fapte verificate despre produsele alese (nume exact, descriere oficială [O], URL) sau NEVERIFICAT | 3 concepte (≥1 neașteptat) în `outputs/studio/AAAA-LL-ZZ-concepte.md`, fiecare cu STRUCTURĂ SLIDE-URI (rolul fiecărui slide, fără text) |
| Andreea → orchestrator | alege un concept; orchestratorul scrie în fișier linia `ALES: concept N (data)` | — |
| `creative-director` → `agent-carusel` | conceptul ales + structura pe slide-uri + produsul exact | DOAR texte: text scurt pe fiecare slide, caption IG, titlu/caption TikTok, hashtag-uri, alt text; fără prompturi de imagine |
| `agent-carusel` → `visual-designer` | textele finale (după aviz director), conceptul, structura, calea pozei de referință a produsului | art direction + un prompt complet per slide (sau unul pentru panoramă), cu «Încarci: poza X» și checklist de verificare mărită |
| `visual-designer` → orchestrator | fișierul de art direction + prompturi | orchestratorul asamblează `-PENTRU-ANDREEA.md` și rulează verificările |
`director-marketing` decide dacă și când intră o campanie Studio în plan; `creative-director` nu decide calendarul și nu introduce autonom produse sau campanii în plan (propunerile lui merg la orchestrator → director).

## Fluxul (4 roluri ale Andreei → agenții noștri)
0. **Itemul Studio intră întâi în planul aprobat** (`director-marketing`, cu «da» de la ea; probă = intră în limita de 1–2 experimente per plan, `prompts/director_marketing.md`). Pasul 0: TIP: STUDIO în Fișa de surse (`CLAUDE.md`, punctul 7).
1. **01 Beauty Researcher = `research`:** doar fapte despre produsele alese din produsele ei reale: există, denumire exactă, descriere oficială, lansare, cu URL; nu propune idei (fișa lui); ce nu poate deschide (site blocat) rămâne NEVERIFICAT.
2. **02 Creative Director = `creative-director`:** 3 concepte (≥1 neașteptat) cu structura pe slide-uri (fără text); Andreea alege; orchestratorul înregistrează alegerea.
3. **04 Social Media Strategist = `agent-carusel`:** scrie DOAR textele (text scurt pe fiecare slide, caption IG, TikTok), în vocea ei, 3–5 slide-uri (excepție de la 4–8 pentru Studio), minimum 5 variante de hook; `director-marketing` alege hook-ul și dă avizul; orchestratorul citește ca o cititoare nouă.
4. **03 Visual Designer = `visual-designer`:** primește textele de pe imagini de la pasul 3 și scrie art direction + prompturile complete (singurul care scrie prompturile de imagine la Studio; `agent-carusel` și `agent-poza` nu le scriu).
5. Verificări: `evaluator-romana` (2 etape) → `corector-logica` → `verificator-fapte` → `paznic-reguli` → `auditor-copywriting` (ultimul) → Andreea generează imaginile → `verificator-imagini` (mărit, slide cu slide).
Fișiere: `outputs/studio/AAAA-LL-ZZ-nume-campanie.md` + `...-PENTRU-ANDREEA.md` (singura notă permisă acolo: reminder-ul de marcare AI); verificările în `outputs/studio/_verificari/`. La Studio, dacă lipsește poza reală a produsului, orchestratorul o întreabă pe Andreea (excepție de la «alegi alt produs fără să întrebi» din `identitate_vizuala.md`/`verificare.md`).

## Quality control (la fiecare campanie)
Produs real? Denumire corectă (sursă)? Poza ei folosită ca referință? Coerență vizuală pe slide-uri? Text lizibil? Diferențiere față de campaniile generice și de postarea Studio anterioară? Imaginea AI nu e prezentată ca reproducere oficială sau fidelă a ambalajului? Reminderul pentru eticheta nativă AI e în fișierul pentru Andreea, iar în caption/texte nu apare nicio mențiune AI? Descrierea nu sună a reclamă oficială?
