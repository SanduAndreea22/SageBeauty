> Item: Lu 05.10.2026, **varianta EN doar pentru TikTok** a caruselului „Ce am găsit în calendar” (Sephora Favorites), după brieful aprobat `outputs/briefuri/2026-09-30-test-limba-tiktok-ro-vs-en.md`. **Instagram rămâne cu versiunea RO aprobată** (`2026-10-05-calendar-sephora.md`, nemodificată). Fără Threads, Story, Canva, comentariu fixat.
> **Fișier rescris 2026-10-04 (la cererea Andreei)** după regulile curățate: imaginile sunt **generate** în ChatGPT (poza reală = doar referință, nu se postează), metoda din `context/reguli_imagini.md`. Înlocuiește varianta „poze reale + text în editorul nativ” și prompturile lungi din `…-EN-prompturi-poze-reale.md` *(fișier șters la 06.10, cu aprobarea Andreei; recuperabil din istoricul git)*. Fișierele `.review/.logica/.aviz` cu acest nume sunt din runda veche; verificarea rundei noi e la finalul fișierului.
> Textele (hook, titluri, swipe, întrebări, caption, alt text) = traducerile **aprobate de Andreea la 30.09** („da aprob tot”) — nemodificate. Fapte: `knowledge/produse_incercate.md` („Calendar Sephora”) prin versiunea RO. Nimic în plus: fără note, păreri, prețuri, persoana I.

CARUSEL (TikTok, EN, 5 slide-uri): „What’s inside the advent calendar” — MESAJ: ce e în calendarul Sephora Favorites, pe categorii. 24 de produse = 6 + 6 + 7 + 5 (duo-ul Glow Recipe = 1 produs).

## Starea imaginilor (04.10)
| Slide | Stare | Ce mai e de făcut |
|---|---|---|
| 1 Copertă | generată, textul corect | Andreea verifică fața |
| 2 Skincare | de refăcut | adaugă linia „exact” de mai jos (Glowery „TIGER”, Summer Fridays „Pink Dew” + culoare, serum Glow Recipe) |
| 3 Masks, hair & body | bun | opțional: BYOMA „BETTER SKIN”, cartonul Invisibobble „happyhealthyhair” (scris mic) |
| 4 Makeup | bun | nimic (scris mic nefidel, nu se citește pe telefon) |
| 5 Lips & fragrance | de refăcut | linia „exact” de mai jos (Sol de Janeiro „PERFUME MIST”, Kosas „12.5 mL”) + aceeași piatră ca slide 4 |

## PROMPTURI (un prompt = o conversație NOUĂ = o imagine)

### Slide 1 — Copertă (încarci `knowledge/poze/andreea-referinta-fata.jpg`)
Prompt complet: `2026-10-05-calendar-sephora-prompturi-coperta.md`, secțiunea **A) TikTok — engleză** (nemodificat). Text pe imagine: „24 products in the Sephora Favorites advent calendar: what’s inside.” (sus, 2 rânduri) + bandă jos „4 categories. Which product would you try first?”.

### Slide 2 — Skincare (încarci poza reală `…-poza-reala-slide-2.jpg` ca referință)
```
Păstrează EXACT cele 7 obiecte din fotografie (6 produse; cele două sticle Glow Recipe sunt un duo), cu aceleași forme, culori, poziții și același scris pe ambalaj, fără să adaugi, să scoți sau să schimbi nimic la ele. Schimbă DOAR fundalul: scoate placa cu model verde-mentă, hainele cu dungi și peretele, și așază produsele pe un textil de in ecru, văzut exact de sus, cu lumină caldă de fereastră. Adaugă în treimea de sus, în engleză, "Category 1: Skincare" și dedesubt "3 more categories →", maro-roșcat închis, fără alt text. Pe ambalaje nu apare niciun alt cod, număr sau text în afara celor din fotografie. Sticla portocalie trebuie să scrie exact DAILY DEW, SÉRUM BOOSTER D'ÉCLAT, TIGER GRASS GLOW SERUM (nu "triple"). Tubul Summer Fridays trebuie să scrie exact SUMMER FRIDAYS, Pink Dew, Gel Cleanser, Gel nettoyant, 50 mL (nu "Cloud") și să rămână roz-prăfuit cu nuanță de maro, nu portocaliu. Eticheta albă a sticlei mici Glow Recipe trebuie să scrie exact WATERMELON GLOW NIACINAMIDE DEW DROPS, SÉRUM, 15 ml.
```

### Slide 3 — Masks, hair & body (poza `…-slide-3.jpg`)
```
Păstrează EXACT cele 6 produse din fotografie, cu aceleași forme, culori, poziții și același scris pe ambalaj, fără să adaugi, să scoți sau să schimbi nimic la ele. Schimbă DOAR fundalul: scoate placa cu model verde-mentă, hainele cu dungi și peretele, și așază produsele pe un blat de ceramică mată crem-bej, cu lumină caldă de fereastră. Adaugă în treimea de sus, în engleză, "Category 2: Masks, hair & body" și dedesubt "2 more categories →", maro-roșcat închis, fără alt text. Pe ambalaje nu apare niciun alt cod, număr sau text în afara celor din fotografie. Tubul alb cu capac galben trebuie să scrie exact gisou HONEY MILK 5-IN-1 STYLING CREAM. Tubul argintiu cu capacul transparent în jos trebuie să scrie exact COLOR WOW DREAMING; nu scrie COLOURPOP nicăieri. Cutia roz BYOMA trebuie să scrie sub "BOOSTED BARRIER." exact "BETTER SKIN." Cartonul roz al clamei trebuie să scrie sus "happyhealthyhair" și "invisibobble PREMIUM COLLECTION".
```

### Slide 4 — Makeup (poza `…-slide-4.jpg`)
```
Păstrează EXACT cele 7 produse din fotografie, cu aceleași forme, culori, poziții și același scris pe ambalaj, fără să adaugi, să scoți sau să schimbi nimic la ele. Schimbă DOAR fundalul: scoate placa cu model verde-mentă, hainele cu dungi și peretele, și așază produsele pe o piatră deschisă gri-caldă, mată, văzută exact de sus, cu lumină caldă de fereastră. Adaugă în treimea de sus, în engleză, "Category 3: Makeup" și dedesubt "Last category →", maro-roșcat închis, fără alt text. Pe ambalaje nu apare niciun alt cod, număr sau text în afara celor din fotografie.
```

### Slide 5 — Lips & fragrance (poza `…-slide-5.jpg`)
```
Păstrează EXACT cele 5 produse din fotografie, cu aceleași forme, culori, poziții și același scris pe ambalaj, fără să adaugi, să scoți sau să schimbi nimic la ele. Schimbă DOAR fundalul: scoate placa cu model verde-mentă, hainele cu dungi și peretele, și așază produsele pe o piatră deschisă gri-caldă, mată, cu lumină caldă de fereastră, exact aceeași piatră ca în slide-ul cu Makeup. Adaugă în treimea de sus, în engleză, "Category 4: Lips & fragrance" și dedesubt "Which product from the whole calendar would you try first?", maro-roșcat închis, fără alt text. Pe ambalaje nu apare niciun alt cod, număr sau text în afara celor din fotografie. Sticla Sol de Janeiro trebuie să scrie exact SOL DE JANEIRO, FRAGRANCE, CHEIROSA, 91, PERFUME MIST, BRUME PARFUMÉE (nu "fragrance mist"), cu lichid portocaliu deschis, nu portocaliu intens. Creionul trebuie să scrie exact SEPHORA LIP TINT FELT LINER. Plicul Kosas trebuie să scrie exact 12.5 mL / 0.42 fl. oz.
```

Dacă după generare un nume mare tot iese greșit: se trimite promptul COMPLET din nou + linia „pe [produs] trebuie să scrie exact …” (nu editare). Scrisul mic de pe ambalaje nu poate fi garantat exact (`reguli_imagini.md` §3).

## Texte pe imagini (aprobate 30.09, EN)
| Slide | Titlu | Rând mic |
|---|---|---|
| 1 | 24 products in the Sephora Favorites advent calendar: what’s inside. | 4 categories. Which product would you try first? |
| 2 | Category 1: Skincare | 3 more categories → |
| 3 | Category 2: Masks, hair & body | 2 more categories → |
| 4 | Category 3: Makeup | Last category → |
| 5 | Category 4: Lips & fragrance | Which product from the whole calendar would you try first? |

Conținutul slide-urilor (aceleași produse, aceeași ordine ca în RO):
- **2 · Skincare (6):** Glowery Daily Dew, Aestura Atobarrier365 Cream, Glow Recipe duo (toner + serum = 1 produs), Tatcha The Dewy Skin Cream, Drunk Elephant B-Goldi Bright Drops, Summer Fridays Pink Dew Gel Cleanser.
- **3 · Masks, hair & body (6):** Rituals The Ritual of Yozakura Body Lotion Mousse, BYOMA Bio-Collagen Radiance Facial Mask, Invisibobble, Color Wow Dreaming, Laneige Bouncy & Firm Sleeping Mask, Gisou Honey Milk 5-in-1 Styling Cream.
- **4 · Makeup (7):** One/Size On ’Til Dawn Setting Spray, Merit Flush Balm, Rare Beauty (Brow Harmony Flexible Lifting Gel), Makeup By Mario (paleta de farduri), Tarte Tartelette XL, Sephora 12HR Setting & Mattifying Powder, Huda Beauty Easy Blur Primer (varianta normală, confirmat de Andreea 01.10).
- **5 · Lips & fragrance (5):** Haus Labs, Sol de Janeiro Cheirosa 91, Sephora Lip Tint Felt Liner, Kosas Lip Pulse, Phlur Vanilla Skin.
- Total 6 + 6 + 7 + 5 = **24**. Fără nuanțe, fără preț.

## VARIANTA TIKTOK (EN, photo mode)
**Titlu:** 24 products in the Sephora Favorites advent calendar: what’s inside.

**Caption:** By category: skincare (Glowery, Drunk Elephant, Glow Recipe, Tatcha, Aestura, Summer Fridays); masks, hair & body (Laneige, BYOMA, Gisou, Color Wow, Rituals, Invisibobble); makeup (Huda Beauty, Sephora (powder), Merit, Rare Beauty, Tarte, Makeup By Mario, One/Size); lips & fragrance (Kosas, Sephora (lip liner), Haus Labs, Sol de Janeiro, Phlur). Which product would you try first?

**Hashtag-uri:** #sephorafavorites #beautycalendar #sephora #beautytok

**Sunet:** „Sunday Best” – Surfaces (aprobat 30.09), volum mic; alternativă: sunet original dacă vrea să promoveze.

**Comentariu fixat:** nu.

## Alt text (EN, câte unul pe imagine; descriu imaginile generate pe fundal curat)
1. Andreea in a close-up, with wavy blonde hair and a brick-red knit sweater, looks straight at the camera with a small smile against a light grey-blue wall; the text at the top reads “24 products in the Sephora Favorites advent calendar: what’s inside.” and a band at the bottom reads “4 categories. Which product would you try first?”.
2. Six skincare products, seen from above, on a natural linen cloth: the orange Glowery Daily Dew bottle, the white Aestura Atobarrier365 Cream tube, the pink Glow Recipe Watermelon Glow toner and Dew Drops serum (a duo, counted as 1 product), the purple Tatcha The Dewy Skin Cream jar, the white Drunk Elephant B-Goldi Bright Drops bottle with a gold cap and the dusty-pink Summer Fridays Pink Dew Gel Cleanser tube; the text at the top reads “Category 1: Skincare” and “3 more categories →”.
3. Six masks, hair and body products on a cream ceramic surface: the purple Rituals Yozakura Body Lotion Mousse can, the pink BYOMA Bio-Collagen Radiance Facial Mask jar, a black Invisibobble hair clip on its pink card, the silver Color Wow Dreaming tube, the pink Laneige Bouncy & Firm Sleeping Mask jar and the white Gisou Honey Milk 5-in-1 Styling Cream tube with a yellow cap; the text at the top reads “Category 2: Masks, hair & body” and “2 more categories →”.
4. Seven makeup products, seen from above, on a light stone surface: the pink One/Size On ’Til Dawn setting spray, the Merit Flush Balm jar, the Rare Beauty tube, an open Makeup By Mario neutral eyeshadow palette, a Tarte Tartelette XL mascara, a Sephora 12HR Setting & Mattifying Powder and the black Huda Beauty Easy Blur Primer tube; the text at the top reads “Category 3: Makeup” and “Last category →”.
5. Five lips and fragrance products on a light stone surface: a red Haus Labs tube, the Sol de Janeiro Cheirosa 91 perfume mist, a Sephora Lip Tint Felt Liner pencil, the Kosas Lip Pulse pouch and a Phlur Vanilla Skin perfume vial; the text at the top reads “Category 4: Lips & fragrance” and “Which product from the whole calendar would you try first?”.

*Instagram: nicio schimbare (fișierul RO aprobat).*

## Verificare (runda 2026-10-04)
- **Adevăr / fapte:** doar din versiunea RO aprobată; **nicio frază la persoana I**, nicio notă, părere, preț, efect. Descrierile de produse din alt text corectate după pozele reale (Glowery = sticlă, Aestura = tub, Glow Recipe = două sticle separate = 1 duo, Makeup By Mario = paletă albă deschisă).
- **TikTok (`verificare.md` §5b):** titlu = hook-ul de pe copertă; caption 2 propoziții; 4 hashtag-uri; melodie reală (titlu + artist); 0 emoji; fără comentariu fixat; fără Threads/Story/Canva.
- **Imagini:** metoda `reguli_imagini.md` (poza reală = referință; imaginea postată = cea generată; aceeași suprafață pe setul 3–5, textil de in pe 2; „niciun alt cod/text pe ambalaje”; linii „exact” pentru greșelile deja văzute). Imaginile generate se verifică după ce le trimite Andreea (`verificator-imagini`).
- **De decis de Andreea:** nimic nou; textele sunt cele aprobate la 30.09. Nuanța „Hope”/haina roșu-cărămiziu: aprobate 30.09.
