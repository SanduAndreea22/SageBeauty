# Review verificator — „Ce am găsit în calendar” (Lu 05.10.2026)

Fișier verificat: `outputs/carusele/2026-10-05-calendar-sephora.md` (versiunea scurtată 28/26/29/31, hook A ales de director).
Contra: `verificare.md` (§1-6, excepția B, §5b-IG, §5d), `context/preferinte.md` (banner + regulile 30.09), `context/haine_folosite.md`, brief, `knowledge/produse_incercate.md` (Calendar Sephora, recalcul final 24), `.hook-ales.md`, `.aviz.md`, `log.md`.

## VERDICT: RESPINS

Conținutul publicabil (texte, hook, caption, hashtag-uri, alt text, cifre) trece. Cad două erori operaționale din documentul de lucru și trei incoerențe minore. Sunt reparații scurte, dar unul dintre puncte (ordinea pozelor pe slide 4) ar strica direct generarea în ChatGPT, așa că nu aprob.

## Puncte picate

1. **Ordinea pozelor încărcate pe slide 4 contrazice promptul (`verificare.md` §4, prompt complet și fără ambiguitate).**
   - Tabelul „Ce încarci în ChatGPT”: `| 4 | -06, -05, -19, -26, -07, -02, -17 |` (spray-ul One/Size al 4-lea).
   - Promptul A slide 4 cere: „cu `-06`, `-05`, `-19`, `-07`, `-02`, `-17`, `-26` încărcate, în această ordine” și numerotează „(4) Rare Beauty … (5) Tarte … (6) Mario … (7) One/Size”.
   - Cine urmează tabelul încarcă spray-ul ca poza 4, iar ChatGPT îl asociază cu „(4) Rare Beauty”. Risc real de produse amestecate.
   - Tabelul „Mapare produs → fișier” pentru slide 4 are aceeași ordine greșită (One/Size înaintea Rare Beauty).
   - Reparație: tabelul de încărcare la `-06, -05, -19, -07, -02, -17, -26` (ordinea promptului); opțional același ordin în tabelul de mapare.

2. **Sol de Janeiro apare de două ori în tabelul de mapare, slide 5 (cerința „exact o dată”, brief + instrucțiunea ta).**
   - Rândurile `| 5 | Sol de Janeiro Cheirosa 91 | -03 | …` apar înainte și după Haus Labs, deci 25 de rânduri pentru 24 de produse.
   - Slide-ul propriu-zis (prompt, listă, alt text) îl are o singură dată; numărătoarea 6+6+7+5 = 24 rămâne corectă. Eroarea e doar în tabelul de mapare.
   - Semnalat și în `.aviz.md` (igienă, punctul 1), încă neaplicat. Reparație: ștergi rândul dublu.

3. **Număr de poze contradictoriu în același fișier.**
   - Rândul 3: „toate 21 deschise și potrivite cu produsele”. Titlul tabelului de mapare: „toate cele 33 de poze deschise, `-01..-33`”. Pe disc există 33 de fișiere (`-01..-33`).
   - Semnalat în `.aviz.md` (igienă, punctul 2), încă neaplicat. Reparație: uniformizat la 33.

4. **Numărătoare greșită de cuvinte la hook-urile neselectate (tabelul de hook-uri, `verificare.md`: „cifrele se numără”).**
   - C: „Ce e în calendarul Sephora Favorites: doar lista, fără păreri.” este trecut ca 11 cuvinte; numărat = **10**.
   - E: „Înainte să-ți iei un calendar de beauty, vezi ce conține unul.” este trecut ca 12; numărat = **11**.
   - Numărătoarea greșită e preluată și în motivarea `.hook-ales.md` (C „11 cuvinte”, E „12”). Nu afectează alegerea lui A (10 cuvinte, 61 de caractere, corecte). Reparație: 10 și 11.

5. **Fir: teaserele de swipe numesc categoriile diferit (`verificare.md` §3: „acelasi cuvant pe tot setul”).**
   - Titluri: „Măști, păr, corp” și „Buze, parfum”.
   - Slide 2: „Încă 3 categorii: măști, machiaj, buze →” (fără „păr, corp”, fără „parfum”).
   - Slide 3: „machiaj, buze-parfum”. Slide 4: „buze și parfum”. Caption: „măști-păr-corp … buze și parfum”.
   - Nu e fals, dar același lucru are 3 denumiri. Reparație recomandată: teaserele să reia numele din titluri (ex. „măști-păr-corp, machiaj, buze-parfum”). Atenție: schimbă numărul de cuvinte de pe slide 2 (28) și slide 4 (29), care trebuie renumărat și aprobat de director. Alternativa e ca directorul să accepte varianta actuală explicit.

## Abatere de la standard, nu blochează (decizie director/orchestrator)

- `verificare.md` §3 cere „minimum un slide greșit vs corect” și „rezumatul are titlu”. Setul nu are niciunul. Fișierul le declară „abatere din brief”, dar brief-ul nu le scutește explicit; doar fixează 5 slide-uri fără umplutură. Avizul directorului („Verdict: DA”) acoperă implicit. Recomand ca orchestratorul să noteze scutirea explicit (inventar = nu are „greșit/corect”) ca să nu reapară la altă verificare.

## Ce a trecut (verificat punct cu punct)

**Numărători (cifrele se numără, săgețile și „&” nu):**
- Copertă: hook 10 cuvinte, 61 de caractere cu punct (numărat); banda 7 cuvinte.
- Slide 2 = 3+3+3+3+4+2+4+6 = **28**. Slide 3 = 5+3+3+3+3+2+2+5 = **26**. Slide 4 = 3+4+3+3+2+3+3+4+4 = **29**. Slide 5 = 4+3+3+4+4+3+7+3 = **31**. Toate coincid cu fișierul și cu `.aviz.md`.
- Slide 5 are 31 (peste „~30” din brief), dar avizul directorului îl permite explicit („slide 5: ≤31 cu întrebarea”).
- Produse pe slide: **6 + 6 + 7 + 5 = 24**.

**Cele 24 de produse, exact o dată pe slide-uri:**

| # | Produs | Slide |
|---|---|---|
| 1 | Glowery | 2 |
| 2 | Tarte | 4 |
| 3 | Sol de Janeiro | 5 |
| 4 | Laneige | 3 |
| 5 | Sephora 12HR | 4 |
| 6 | Huda | 4 |
| 7 | Rare Beauty | 4 |
| 8 | Gisou | 3 |
| 9 | Kosas | 5 |
| 10 | Summer Fridays | 2 |
| 11 | BYOMA | 3 |
| 12 | Drunk Elephant | 2 |
| 13 | Sephora felt liner | 5 |
| 14 | Aestura | 2 |
| 15 | Invisibobble | 3 |
| 16 | Rituals | 3 |
| 17 | Mario | 4 |
| 18 | Glow Recipe duo (= 1 produs) | 2 |
| 19 | Merit | 4 |
| 20 | Color Wow | 3 |
| 21 | Tatcha | 2 |
| 22 | Phlur | 5 |
| 23 | One/Size On ’Til Dawn | 4 |
| 24 | Haus Labs Atomic Shake | 5 |

Nimic lipsă, nimic în plus, în prompturi, liste pe imagine, alt text și varianta B (excepția de doar tabelul de mapare, punctul 2).

**Hook A peste tot:** coperta (2 rânduri, aceeași propoziție), titlul TikTok, alt text 1, prima frază IG, rândul din caption. Identic în toate. Fără „peste 20”, fără „22”, fără mențiuni „provizoriu”. Hook: o propoziție, tip „Detaliu concret” (există în `tone_of_voice.md`), diferit de ultimele 2 din log (Curiozitate 01.10, Adresare directă 02.10), fără formule cu experiență inventată. Sunt 6 variante (A–F, ≥5, tipuri diferite); alegerea e a directorului (`.hook-ales.md`), Andreea nu alege (regula 30.09).
- Observație: hook-ul numește un obiect concret, nu o „situație” în sens strict. Directorul a argumentat situația („cine se gândește să-și ia un calendar”); accept.

**`preferinte.md` / banner:**
- Fără note, „x/10”, păreri, „am încercat/testat”, „am deja”, „abia aștept”, „merită/recomand”, efecte, prețuri (căutare text: apar doar în listele de interdicții din notele de lucru, nu în textele publicabile).
- Fără comentariu fixat TikTok („Comentariu fixat: NU”), fără „Toate notele mele sunt pe IG”.
- Fără comparația Rare Beauty vs Anastasia în textele publicabile; Rare Beauty pe slide 4 fără tip. Huda fără nume de variantă, fără „am deja”.
- Fără Canva, Threads, Story, reel. Promptul respectă „complet, conversație nouă, fără prompturi de corectură”.
- Directorul alege hook-ul, nu Andreea.

**Haine:** roșu-cărămiziu, pulover fin, nefolosit în `haine_folosite.md` (listat la „nefolosite”); rândul 05.10 există deja în registru, marcat „așteaptă aprobare”. Singura haină din prompturile cu fața ei (doar coperta). Ideea (inventar „ce e în cutie”) nu repetă notele, rutina, combinațiile din log.

**Excepția varianta B:** prezentă pe slide-urile 2–5 (cu produse), livrată alături de A, cu text în editorul nativ, fără Canva. Conformă cu `verificare.md` §4.

**Format / vizual / text:**
- Fiecare prompt: „O singură imagine, nu un colaj”, 4:5, realism ceruțat, „Păstrează exact trăsăturile” pe copertă, interdicție de cod/număr/text inventat pe ambalaj.
- Compoziții alternate: prim-plan, flat lay, 45°, flat lay (piatră), frontal.
- Nicio față pe slide 2–5. Buze fără ruj pe copertă (ochi albaștri și păr blond conform `profil_frumusete.md`).
- Nicio sedilă (ş/ţ) în fișier; diacritice cu virguliță cerute în fiecare prompt.
- Caption IG: 5 propoziții, 2 emoji (🤍 👇), 5 hashtag-uri. Întrebarea „Ce produs din calendar ai încerca primul?” e specifică. TikTok: titlu = hook, caption 2 propoziții, 4 hashtag-uri, sunet calm fără titlu de melodie.
- §5b-IG: prima frază cu cuvinte-cheie („calendarul Sephora Favorites”), fraza de trimitere prezentă (cere trimiterea, nu cumpărarea), alt text pe toate cele 5 imagini, coperta cu fața ei.
- §5d: „După publicare: verifică dacă descrierea a apărut și pe TikTok, și pe Instagram.” prezent.
- Retenție: slide 2 = răspuns complet (6 nume) + motiv de swipe; întrebarea apare pe copertă (scurt) și slide 5 (complet), nu pe 2–4.
- Log: rând 05.10 cu Status draft prezent.

## Fraze la persoana I și sursa lor

| Frază | Unde | Sursă | Marcaj |
|---|---|---|---|
| „L-am cumpărat de cum a apărut.” | Caption IG, propoziția 3 (singura) | `produse_incercate.md`, „Calendar Sephora Favorites — cum l-a obținut” (Andreea 30.09: „L-am cumpărat de cum a apărut”) | Fapt confirmat; formularea exactă marcată `[DE APROBAT]` în fișier (corect) |

Nu am găsit altă frază la persoana I în textele publicabile (copertă, slide-uri 2–5, titlu/caption TikTok, alt text). Restul frazelor sunt adresate publicului („ai încerca”, „Scrie-l”, „Trimite”) sau impersonale. Marcate corect `[DE APROBAT]` în fișier: hook A (formulare), întrebarea, fraza de trimitere, haina, prescurtările numelor. `[DE CONFIRMAT]` rămase, care nu blochează: tip Rare Beauty, variantă Huda, alegerea A/B.

## Ce mai lipsește în flux (nu e vina conținutului)

- `verificare.md` §6: **corector-logica nu a rulat încă** pe versiunea finală (regula „nu spune gata/verificat fără a citi versiunea finală”, `preferinte.md` 29.09). Rulează după reparații.
- `plan_continut.md` ține la „Ce urmează dupa (05.10 →)” încă „Lu 05.10 — #11 Glow Diary” (rândul 79), deși ea a aprobat calendarul pe 05.10 (rândul 235). De marcat „făcut” la livrare și de clarificat ordinea (nu e în sarcina executantului).

## Reparații cerute (în ordine)

1. Tabelul de încărcare slide 4 la ordinea promptului (punctul 1).
2. Șters rândul dublu Sol de Janeiro din tabelul de mapare (punctul 2).
3. „21” → „33” în rândul 3 (punctul 3).
4. Cuvinte hook C = 10, E = 11 (punctul 4).
5. Denumirea categoriilor în teaserele de swipe (punctul 5) sau acceptare explicită de director.
6. Apoi corector-logica pe versiunea finală și retrimitere la verificator pentru re-verificare rapidă (nu rescriu eu).
