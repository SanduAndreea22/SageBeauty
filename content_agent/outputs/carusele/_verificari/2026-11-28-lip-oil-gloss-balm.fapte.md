# Raport verificator-fapte — carusel Sa 28 «Lip oil, lip gloss și lip balm» (24.11.2026), rularea 1
Transcriere de orchestrator a raportului din reply. Fișier verificat: `outputs/carusele/2026-11-28-lip-oil-gloss-balm.md`, «LIVRARE (Pasul 2)». Sursa de fapte: `outputs/rapoarte/2026-11-24-research-lip-oil-gloss-balm.md`.

## VERDICT
- **Fapte: GRESIT** (2 defecte de coerență între texte: D1, D2). Nu a găsit fapt inventat, medical, cifră, preț sau notă de-a ei.
- **Fidelitate: INFIDEL**, doar pe formulare (D3–D5): lipsește prudența «de obicei» unde sursa e a mărcilor (F3), plus două extinderi mici.
- **NEVERIFICAT (nu blochează):** N1, tipul de hook și data Studio 1 din log.
- **BLOCANT:** niciunul; niciun conflict de reguli. Defectele le repară executantul; reverifică același verificator o dată.

## DEFECTE
**D1. GRESIT — Slide 4: textul din listă ≠ textul din promptul imaginii 4.** Listă: «…și un finisaj natural, spre satinat. **Se poate pune și sub gloss.**»; prompt 4: «…spre satinat. **Balsamul se poate pune și sub gloss.**» Faptul are sursă ([F] Ulta, research pct. 2). Corectură: o singură formă în ambele locuri; alegerea formei: executantul.
**D2. GRESIT — Alt text 7 ≠ prompt 7 și concept.** Alt 7: «…grupate în colțul din dreapta-jos…; deasupra sunt trei rânduri de rezumat și concluzia «Nu sunt același produs…»». Prompt 7 și Compoziție: rândurile în stânga, concluzia «Jos, pe toată lățimea». Corectură: «…în stânga sunt trei rânduri de rezumat, iar jos concluzia «…»». Pentru `verificator-imagini`/auditor: «jos, pe toată lățimea» pare să se suprapună cu produsele din colțul dreapta-jos (o cincime din cadru).
**D3. INFIDEL (F3) — slide 4, fără prudență.** «Are o textură densă, aproape solidă, și un finisaj natural, spre satinat.» / «Limita lui: dă puțin luciu, iar la balsamul colorat culoarea e modestă.» Sursa (research 1.3 b, c, f): «în general»; «puțin luciu și culoare modestă» e formularea Ulta pentru **balsamul colorat**. Corectură: «De obicei are o textură densă, aproape solidă, și un finisaj natural, spre satinat.» și «Limita lui: de obicei dă puțin luciu, iar la balsamul colorat culoarea e modestă.» La fel în prompt 4.
**D4. INFIDEL (F3) — slide 5 (4 rânduri) și mai ușor slide 7.** Rânduri absolute: «uleiul de buze e fluid, glossul e mai gros, balsamul e dens»; «unul discret, unul mare, unul natural, spre satinat»; «puțină / mai multă / transparent sau o nuanță fină». Sursele sunt ale mărcilor («în general / de obicei»). Excepție: rândul «Scopul» e susținut direct de ipsy («lip oil is for lip care and lip gloss is for cosmetic use»). Slide 7: «Balsamul de buze: hidratează și dă puțin luciu.» / «Uleiul de buze: îngrijește ușor și dă un luciu discret.» Corectură minimă: «de obicei» în titlul slide 5 («Cum se deosebesc de obicei ulei de buze, gloss și balsam de buze») și slide 7 («Pe scurt, de obicei: ce face fiecare pe buze»), sau în fiecare rând.
**D5. INFIDEL (F2/F3, mic) — slide 3, limita glossului.** «…poate fi lipicios sau greu pe buze; unele formule noi nu sunt.» Research 1.2 f: «poate fi lipicios și, la unele formule, greu când e dat în straturi» (Osea; Ulta); «multe glossuri noi nu sunt lipicioase» (ipsy) privește doar lipiciul. Varianta fidelă: «de obicei e mai gros și poate fi lipicios; la unele formule se simte greu când e dat în straturi, iar multe formule noi nu sunt lipicioase.» La fel slide 7 («poate fi lipicios sau greu»). Aceeași lipsă, mai ușoară, la slide 2 prima propoziție («are o textură fluidă și îngrijește ușor buzele, cu un luciu discret, natural»), fără «de obicei».
**N1. NEVERIFICAT (nerepetare):** tipul de hook al Studio 1 PAWPAW 24.11 nu e în `log.md`; confirmate: Luxury Life 21.11 19:20, Sprâncene 19.11 22:06, Kylie 20.11 20:41.

## Fidelitate — ce e FIDEL
Slide 2 (efect, fluid, transparent/nuanță fină, limita «luciu mai discret decât glossul»); slide 3 (luciu mare ca de sticlă, «pară mai pline», mai multă culoare, mai gros); slide 4 (hidratează, strat care păstrează umezeala, textură densă, se poate pune sub gloss); slide 6 (alegerea); slide 7 (rezumat fără nimic nou). F4 [LIPSĂ]: nimic din ținută/ore, «uleiul hidratează, gloss-ul nu», «poate usca», «crăpate/chapped», tratament, ingrediente, mărci în text, cifre. Experiență a ei: nu apare; niciun marcaj rămas; Fișa de surse corectă. F3 încălcată doar la D3–D5. Dacă repararea nu trece la reverificare: `arbitru` (formulare), nu Andreea.

## Alte observații (nu defecte de fapt)
- Numele de pe ambalaj în prompturi/alt text: «ALIX AVIEN PARIS»; pe produs «ALiX AViEN» stilizat cu «i»; decide `verificator-imagini`.
- Alt text 1, 3, 4 numește mărcile (descriere a ambalajului); brief: mărcile nu apar în textul adăugat pe imagini; alt textul nu e text adăugat pe imagine; semnalat auditorului la «mărci în texte».
- Pentru `auditor-copywriting` (formă): titlul TikTok «fiecare face altceva» reia concluzia slide 7; slide 5 rezumă apropiat de 2–4; slide 7 mică repetiție față de 5.
- Sunet «Sweet Life» – Frank Ocean: nefolosit în `outputs/` și `delegari/` (doar «Pink + White» în 2026-10-11 căutat); verifică Andreea în aplicație.
- Hashtag-uri IG 5 (ultimele două în `hashtaguri.md`); TikTok 4; titlu TikTok ~44 caractere + 1 emoji.

## Reguli verificate: ✗ coerență între texte (D1, D2); ✗ fidelitate F1–F6 (D3, D4, D5); restul ✓.
## Citit: fișa, GRESELI, abordare-noua 00/01/02/06, RC, profil, fișierul de conținut, research 24.11, brief Sa 28, verificare.md §0–§1, `orchestrator.md` (r. 59–66), pozele buze-04/07/10, log.md r. 195–208 + Grep, hashtaguri (Grep). Necitit: produse_incercate/despre_mine/analiza_ten/profilul_meu (EDUCAȚIONAL), preferinte.md, log.md r. 1–194, abordare-noua 03/04/05/07, linkurile din research.
Pasul propus: executantul corectează D1–D5; același verificator reverifică o dată; `auditor-copywriting` la final.
