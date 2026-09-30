# Review verificator — „Ce am găsit în calendar” (Lu 05.10.2026), runda 2

Fișier verificat: `outputs/carusele/2026-10-05-calendar-sephora.md` (versiunea NOUĂ: slide-uri 2–5 cu titlu de categorie, lista celor 24 în caption, B primă / A secundară, hook A).
Contra: `verificare.md` (§1–6; excepții acceptate: varianta B, fără „greșit vs corect”, fără rezumat separat), `context/preferinte.md` (banner + reguli 30.09 + „doar titlu” 30.09), `context/haine_folosite.md`, brief `outputs/briefuri/2026-10-05-calendar-sephora.md`, lista celor 24 din `knowledge/produse_incercate.md`, `.review.md` vechi.

## VERDICT: RESPINS

Conținutul e în mare curat (24 produse, hook A, cifre, persoana I). Rămân trei puncte de reparat: o eroare operațională veche nerezolvată (ordinea pozelor pe slide 4 în tabelul de încărcare), o numărătoare greșită în notă (propoziții caption) și o abatere nemarcată de la „doar titlu”.

## Puncte picate

1. **Ordinea pozelor încărcate pe slide 4 încă contrazice promptul (punctul 1 din review-ul vechi, NEREZOLVAT). `verificare.md` §4: prompt complet, fără ambiguitate.**
   - Tabelul „Ce încarci în ChatGPT”, rândul slide 4: `| 4 | -06, -05, -19, -26, -07, -02, -17 |` (One/Size pe poziția 4).
   - Promptul A slide 4: „cu `-06`, `-05`, `-19`, `-07`, `-02`, `-17`, `-26` încărcate, în această ordine”, cu „(4) Rare Beauty … (5) Tarte … (6) Mario … (7) One/Size”.
   - Cine urmează tabelul încarcă spray-ul ca poză 4 și ChatGPT îl asociază cu „(4) Rare Beauty”: produse amestecate. Tabelul de mapare are acum ordinea corectă; rămâne greșit doar tabelul de încărcare.
   - Reparație: tabel la `-06, -05, -19, -07, -02, -17, -26`.

2. **Numărătoare greșită în notă (cifrele se numără): nota de sub caption spune „6 propoziții”, textul are 5.**
   - Propozițiile reale: (1) „24 de produse … ce e înăuntru.” (2) „Calendarul l-am cumpărat de cum a apărut.” (3) lista „Skincare: … Phlur Vanilla Skin 🤍.” (o singură propoziție, corect) (4) „Ce produs din calendar ai încerca primul?” (5) „Scrie-l în comentarii 👇 și trimite postarea prietenei …” (o propoziție, cu „și”).
   - Nota enumeră „Scrie-l în comentarii” și „trimiterea” ca două propoziții separate și totalizează 6, peste limita 3–5 din `verificare.md` §2. Textul respectă 3–5 (sunt 5); doar nota e greșită și, citită literal, declară o încălcare.
   - Reparație: „5 propoziții” și lista corectă (hook; fapt; listă; întrebare; „Scrie-l … și trimite …”).

3. **Abatere nemarcată de la „doar titlu” (Andreea, 30.09, `preferinte.md`): „slide-uri 2–5 cu DOAR un titlu de categorie … fără liste de nume”.**
   - Fișierul declară în status și în „Regulă comună” „DOAR titlul categoriei”, dar pe fiecare slide 2–5 adaugă un al doilea rând: „Încă 3 categorii →”, „Încă 2 categorii →”, „Ultima categorie →”, iar pe slide 5 întrebarea „Ce produs din calendar ai încerca primul?”. Titlurile au și prefixul „Categoria N:” (Andreea a dat exemplele „Skincare”, „Machiaj”, „Păr și corp”, „Buze și parfum”).
   - Doar întrebarea de pe slide 5 e marcată `[DE APROBAT]`; rândurile „Încă N categorii →” și prefixul „Categoria N:” nu apar în lista „De confirmat / de aprobat” și contrazic „doar titlu” literal. Ele acoperă cerința de retenție (§3, motiv de swipe), deci pot rămâne, dar trebuie decise de Andreea, nu introduse pe ascuns.
   - Reparație (alege una): (a) adaugă la punctul 4 din „De confirmat / de aprobat”: „rândul mic «Încă N categorii →» și prefixul «Categoria N:» pe slide 2–5 = [DE APROBAT] (variantă strictă: doar «Skincare», «Măști, păr și corp» etc.)” și corectează formularea „DOAR titlul” din status/„Regulă comună” ca să spună „titlu + rând mic de swipe”; sau (b) scoate rândurile mici.

## Minore (nu blochează, de curățat la același pas)

- Titlurile interne ale secțiunilor: „SLIDE 3 — CATEGORIA 2: MĂȘTI, PĂR, CORP” și „SLIDE 5 — … BUZE, PARFUM” nu reiau denumirea din titluri („Măști, păr și corp”, „Buze și parfum”). Doar document de lucru; textele publicabile sunt consecvente.
- Antetul caption-ului promite „numele complete”, dar unele sunt prescurtate față de sursă: „Sephora 12HR Setting Powder” (sursă: „Setting & Mattifying Powder”), „Makeup By Mario Master Mattes” (fără „The Neutrals”), „Glow Recipe Watermelon duo”. Prescurtările sunt acceptabile; ar fi de trecut la `[DE APROBAT]` sau de aliniat pe „Setting & Mattifying Powder”, pentru coerență cu sursa și cu textul de pe ambalaj din B/A.

## Puncte din review-ul vechi

| # vechi | Punct | Stare |
|---|---|---|
| 1 | Ordinea pozelor slide 4 în tabelul de încărcare | **NEREZOLVAT** (punctul 1 de mai sus) |
| 2 | Sol de Janeiro dublu în tabelul de mapare | Rezolvat: 24 rânduri, o dată fiecare (6+6+7+5) |
| 3 | „21” vs „33” poze | Rezolvat: 33 peste tot; pe disc există `-01..-33` (verificat) |
| 4 | Cuvinte hook C/E | Rezolvat: C = 10, E = 11 (numărat; A = 10, 61 caractere; B 9, D 9, F 11) |
| 5 | Denumirea categoriilor în teasere | Nerelevant acum: teaserele sunt „Încă N categorii”, fără nume; numele categoriilor identice în titluri, caption IG, TikTok și alt text |
| „Abatere” | Fără „greșit vs corect” / rezumat | Scutit conform cererii; e notat explicit în fișier |

## Ce a trecut (verificat punct cu punct)

**Cele 24 de produse în caption IG, exact o dată (duo Glow Recipe = 1):** Skincare 6 (Glowery, Drunk Elephant, Glow Recipe duo, Tatcha, Aestura, Summer Fridays); măști, păr și corp 6 (Laneige, BYOMA, Gisou, Color Wow, Rituals, Invisibobble); machiaj 7 (Huda, Sephora powder, Merit, Rare Beauty, Tarte, Mario, One/Size); buze și parfum 5 (Kosas, Sephora Lip Tint, Haus Labs, Sol de Janeiro, Phlur). Confruntat cu 1–24 din `produse_incercate.md` (recalcul final 30.09): nimic lipsă, nimic în plus, nimic dublat. Aceeași împărțire 6+6+7+5 în tabelul de mapare, prompturile A și B, alt text și caption TikTok (mărci: 6+6+7+5).

**Numărători (cifrele se numără, săgețile nu):**
- Hook A = 10 cuvinte, 61 caractere (numărat literă cu literă).
- Copertă: 10 + banda „4 categorii. Ce produs ai încerca primul?” = 7.
- Slide 2 = 3+3 = **6**; slide 3 = 6+3 = **9**; slide 4 = 3+2 = **5**; slide 5 = 5+7 = **12**. Toate coincid cu tabelul și cu notele de sub prompturi.
- Hashtag-uri: IG 5 (max 5), TikTok 4 (3–5). Emoji în caption IG: 2 (🤍 👇).

**Hook A peste tot:** copertă (două rânduri, aceeași propoziție), titlu TikTok, alt text 1, prima frază IG. Identic. Tip „Detaliu concret”, nou față de ultimele 3 din log (Confesiv 30.09, Curiozitate 01.10, Adresare directă 02.10); 6 variante A–F, tipuri diferite; ales de director; fără formule care inventează experiență.

**Caption IG:** 5 propoziții (3–5 ok), lista = o propoziție (cu „;” între categorii), prima frază cu cuvinte-cheie („calendarul Sephora Favorites”), întrebare specifică, fraza de trimitere la final (cere trimiterea, nu cumpărarea), fără preț/note/efecte/promisiuni. Alt text pe toate cele 5 imagini, descrie produsele.
**Caption TikTok:** 2 propoziții (1–2 ok), titlu = hook, 4 hashtag-uri, sunet calm fără titlu de melodie, „Comentariu fixat: NU” (regula 30.09). Imagini aceleași.

**`preferinte.md` / banner:** fără note, „x/10”, „am încercat/testat”, „am deja”, „abia aștept”, „merită/recomand”, efecte, prețuri (apar doar în listele de interdicții din notele de lucru); fără comparația Rare Beauty vs Anastasia; Rare Beauty fără tip; Huda fără nume de variantă; fără nuanțe; fără Canva (B = editorul nativ, excepția din `verificare.md` §4, cerută de Andreea 30.09), fără Threads/Story/reel; prompturi A complete, pentru conversație nouă, fără prompturi de corectură; hook ales de director, nu de Andreea. Fără sedilă (ş/ţ) în fișier; diacritice cu virguliță cerute în fiecare prompt.

**Haine:** pulover fin roșu-cărămiziu, nefolosit în `haine_folosite.md`, rândul 05.10 „așteaptă aprobare” există; singura haină din prompturile cu fața ei (doar coperta). Ideea (inventar „ce e în cutie”) nu repetă postările din log.

**Vizual:** compoziții variate (prim-plan → flat lay → 45° → flat lay pe piatră → frontal); fiecare prompt „O singură imagine, nu un colaj”, 4:5, realism, interdicție de cod/număr/text inventat pe ambalaj; pe copertă „Păstrează exact trăsăturile…”, textură reală a pielii, fără eyeliner; nicio față pe slide 2–5.

**Retenție / fir:** coperta anunță „4 categorii”; slide 2 = 6 produse vizibile + lista completă în caption + motiv de swipe; întrebarea pe copertă (scurt) și slide 5 (complet); coperta + slide 5 se înțeleg singure.

**Evidență:** rând 05.10 în `outputs/log.md` cu Status draft, descrie versiunea nouă (structura „doar titlu”, hook A, B primă). §5d „După publicare” prezent.

## Fraze la persoana I și sursa lor

| Frază | Unde | Sursă | Marcaj |
|---|---|---|---|
| „Calendarul l-am cumpărat de cum a apărut.” | Caption IG, propoziția 2 (singura) | `produse_incercate.md`, „Calendar Sephora Favorites — cum l-a obținut” (Andreea, 2026-09-30: „L-am cumpărat de cum a apărut”) | Fapt confirmat; formularea exactă `[DE APROBAT]` (corect marcată în fișier) |

Nicio altă frază la persoana I în textele publicabile (copertă, slide-uri, TikTok, alt text): restul sunt adresări către public sau impersonale. Hook B („Am cumpărat …”) e doar propunere nealeasă. `[DE APROBAT]` rămase în fișier: hook A (formulare), întrebarea, fraza de trimitere, haina, titlurile categoriilor. De adăugat: rândul mic „Încă N categorii →” și prefixul „Categoria N:” (punctul 3). `[DE CONFIRMAT]`: tip Rare Beauty, variantă Huda (nu blochează).

## Ce mai lipsește în flux (nu e vina conținutului)

- `verificare.md` §6 / `preferinte.md` 29.09: **corector-logica** nu a rulat pe versiunea nouă; rulează după reparații.
- Aviz director pe structura nouă.

## Reparații cerute (în ordine)

1. Tabelul „Ce încarci în ChatGPT”, slide 4 → `-06, -05, -19, -07, -02, -17, -26`.
2. Nota de sub caption IG: „5 propoziții”, cu enumerarea corectă.
3. „Doar titlu”: fie marchezi `[DE APROBAT]` rândul mic + „Categoria N:” și corectezi formularea „DOAR titlul”, fie scoți rândurile mici.
4. (Minor) aliniază denumirile din titlurile secțiunilor și numele din caption cu sursa.
5. Apoi corector-logica și o re-verificare rapidă (doar punctele 1–3).
