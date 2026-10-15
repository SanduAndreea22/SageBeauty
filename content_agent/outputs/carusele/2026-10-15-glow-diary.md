# Glow Diary — jurnalul meu de beauty (carusel, plan 15.10)

## Fișa de surse (Pasul 0)
- **TIP:** EXPERIENȚĂ (culise, hibrid): povestea site-ului ei, în cuvintele ei.
- **SURSE FOLOSITE (rol):**
  - `knowledge/despre_mine.md`, secțiunea Glow Diary (textele confirmate de ea pe 29.09, „se pot cita”) — **singura sursă a textelor**.
  - Capturile reale `knowledge/poze/glowdiary/` 01, 04, 07 — **imaginile slide-urilor 2, 3, 4** (decupate, fără alt text adăugat).
  - `knowledge/poze/andreea-referinta-fata.jpg` — doar fața și părul, pentru slide-urile 1 și 5.
- **SURSE EXCLUSE:** prețurile de pe site (captura 07 se decupează deasupra casetei „Pe scurt”; 08 nu se folosește, are prețul sus), caruselul „Dau note”, colaborări/PR, notele altor produse, orice cifră despre site (vizite, număr de recenzii), „Descarcă pentru Story”, părerile cititoarelor (captura 09 nu se folosește).

## Argumentul (3 propoziții)
1. **Teza:** Glow Diary e jurnalul meu de beauty, unde scriu ce cred despre produsele pe care le cumpăr singură.
2. **Motivul (dovada de pe site, în cuvintele ei):** nu iau bani ca să spun că-mi place, nu aleg produsele dintr-un catalog, iar fiecare are nota mea și un „Îl recumpăr?”. 
3. **Concluzia:** dacă vrei să vezi ce am încercat și ce părere am, jurnalul e pe link-ul din bio.

## Variante de hook (min. 5; directorul alege)
**ALES de director (15.10, aviz DA): varianta 3, cu verb: „Mi-am făcut un jurnal de beauty în care nimeni nu mă plătește să spun că-mi place.”** (raport: `_verificari/2026-10-15-glow-diary.director.md`).

1. „Mi-am făcut un site doar pentru părerile mele despre makeup.” *(Detaliu concret)*
2. „Părerea mea despre un produs începe după ce îl cumpăr.” *(Curiozitate; din cuvintele ei: „părerea mea începe după ce apăs «cumpără»”)*
3. „Un jurnal de beauty în care nimeni nu mă plătește să spun că-mi place.” *(Confesiv; din hero-ul site-ului)*
4. „Am făcut un jurnal pentru tot ce cumpăr: ce mi-a plăcut, ce nu și dacă mai cumpăr.” *(Detaliu concret)*
5. „Nu aleg produsele dintr-un catalog. Le cumpăr, le folosesc și apoi îți spun.” *(Detaliu concret; din „De ce Glow Diary?”)*
6. „Mi-am făcut propriul jurnal de beauty.” *(Confesiv, simplu)*

## Texte pe imagini
1. **Copertă (imagine generată, cu fața ei):** `Mi-am făcut un jurnal de beauty în care nimeni nu mă plătește să spun că-mi place.`
2. **Captura 01 decupată** (hero-ul site-ului): textul de pe site, nemodificat: „Nu iau bani ca să spun că-mi place. Cumpăr produsele cu banii mei, le testez pe pielea mea și scriu exact ce cred, fie că-s de la drugstore sau de lux — contează doar dacă chiar merită banii. Fără sponsorizări, fără produse primite gratuit pentru recenzie.”
3. **Captura 04 decupată** („De ce Glow Diary?”): textul de pe site, nemodificat: „Pentru că părerea mea începe după ce apăs «cumpără». Nu aleg produsele dintr-un catalog ca să le descriu. Le aleg pentru că mă atrag, le cumpăr, le folosesc și apoi îți spun ce am descoperit. Nu încerc să spun că un produs este «cel mai bun». Îți spun ce mi-a plăcut, ce nu mi-a plăcut și dacă eu l-aș mai cumpăra. Pentru mine, un review bun nu înseamnă să găsești toate cuvintele potrivite pentru a lăuda un produs. Înseamnă să știi cum s-a simțit produsul în viața reală. Glow Diary este, până la urmă, jurnalul meu de beauty.”
4. **Captura 07 decupată** (pagina unui produs, fără preț): Supergoop Glowscreen SPF 30 cu sigiliul „Tested by Deea”, „Îl recumpăr”, „Cumpărat de la Sephora”, 5 stele, „nota mea”. Nu se adaugă text; e un exemplu real: pagina unui produs are nota ei și eticheta „Îl recumpăr”, adică răspunsul la „dacă eu l-aș mai cumpăra” de pe slide 3.
5. **Final (imagine generată, cu fața ei):** „Vrei să vezi ce am încercat până acum și ce părere am despre fiecare?” și dedesubt, mai subțire: „Glow Diary — link în bio, pe Instagram.”

**Decupajele (în galeria telefonului, doar „crop”, fără text adăugat; 4:5 = 1080 × 1350 px, din capturile originale de 1080 × 2340):**
- Slide 2 — `glowdiary-01.jpg`: y = 150 la y = 1500 (de la sigla „glow diary by Deea” până după butonul „Despre mine →”; fără pozele cu produse de jos).
- Slide 3 — `glowdiary-04.jpg`: y = 330 la y = 1680 (de la „De ce Glow Diary?” până la „jurnalul meu de beauty.”, fără titlul următor).
- Slide 4 — `glowdiary-07.jpg`: y = 493 la y = 1843 (fotografia produsului, numele, „Îl recumpăr”, stelele; **se oprește înainte de caseta „Pe scurt”, unde apare prețul**).

## Prompturi pentru imaginile generate

> Fiecare imagine = o conversație NOUĂ în ChatGPT. Încarci `andreea-referinta-fata.jpg` (doar fața și părul). Aceeași bluză și același perete la ambele. Haină: **bluză din bumbac albastru-petrol, decolteu rotund** (nouă în `haine_folosite.md`). Fără prețuri, fără mărci, fără «Urmează…».

### Imaginea 1 (copertă)
**Încarci:** `andreea-referinta-fata.jpg`

```
Păstrează exact trăsăturile femeii din fotografia de referință încărcată. Fața trebuie să fie identică cu fața din poză. Nu modifica, nu stiliza și nu înfrumuseța trăsăturile. Nu schimba forma feței, ochii, sprâncenele, nasul, buzele, maxilarul, pomeții, proporțiile sau textura naturală a pielii. Femeia trebuie să rămână recognoscibilă imediat ca persoana din fotografia de referință. Păstrează imperfecțiunile și particularitățile reale ale feței, fără netezire, simetrizare sau efect de „beauty filter”. Folosește din poză DOAR fața și părul; ignoră bluza și fundalul din poză.
O singură imagine, nu un colaj sau grid cu mai multe casete. Fotografie ultrarealistă, nu generată vizibil de AI, format vertical 4:5. O singură persoană în cadru, nimeni altcineva, nici în fundal, nici într-o oglindă. Prim-plan de la piept în sus: aceeași femeie, ochi albaștri, păr blond ondulat, lung, lăsat liber, ușor aplecată spre cameră, privire directă spre obiectiv, un zâmbet mic, cunoscător. Poartă o bluză din bumbac albastru-petrol, cu decolteu rotund. Machiaj discret, natural, fără eyeliner, gene cu puțină mascara, buze în culoarea lor naturală. Piele reală: pori vizibili, mici imperfecțiuni, ușoară asimetrie, fără aspect airbrushed sau plastic. Nu ține nimic în mână, niciun produs în cadru. Lumină naturală de fereastră, din stânga, umbre moi. Fundal: perete neted, crem-bej, mat, fără obiecte. Tonuri: crem-bej, albastru-petrol, accent terracotta la text.
Text în imagine, exact, cu diacritice (ș și ț cu virgulă, nu sedilă), font sans-serif: în treimea de sus, peste perete, îngroșat, mare, maro-roșcat închis: "Mi-am făcut un jurnal de beauty în care nimeni nu mă plătește să spun că-mi place.". Nu scrie niciun alt cuvânt, cifră, logo sau semn. Tot textul ocupă maximum o treime din imagine și nu acoperă fața. Rezoluție 4K.
```

### Imaginile 2, 3, 4
Nu se generează: sunt capturile decupate, de mai sus.

### Imaginea 5 (final)
**Încarci:** `andreea-referinta-fata.jpg`

```
Păstrează exact trăsăturile femeii din fotografia de referință încărcată. Fața trebuie să fie identică cu fața din poză. Nu modifica, nu stiliza și nu înfrumuseța trăsăturile. Nu schimba forma feței, ochii, sprâncenele, nasul, buzele, maxilarul, pomeții, proporțiile sau textura naturală a pielii. Femeia trebuie să rămână recognoscibilă imediat ca persoana din fotografia de referință. Păstrează imperfecțiunile și particularitățile reale ale feței, fără netezire, simetrizare sau efect de „beauty filter”. Folosește din poză DOAR fața și părul; ignoră bluza și fundalul din poză.
O singură imagine, nu un colaj sau grid cu mai multe casete. Fotografie ultrarealistă, nu generată vizibil de AI, format vertical 4:5. O singură persoană în cadru, nimeni altcineva, nici în fundal, nici într-o oglindă. Cadru mediu, de la talie în sus: aceeași femeie, ochi albaștri, păr blond ondulat, lung, lăsat liber, așezată relaxat, cu capul ușor înclinat, privind spre cameră cu un zâmbet cald, complice. Poartă o bluză din bumbac albastru-petrol, cu decolteu rotund. Machiaj discret, natural, fără eyeliner, gene cu puțină mascara, buze în culoarea lor naturală. Piele reală: pori vizibili, mici imperfecțiuni, ușoară asimetrie, fără aspect airbrushed sau plastic. Nu ține nimic în mână, niciun produs în cadru. Lumină naturală de fereastră, din stânga, umbre moi. Fundal: perete neted, crem-bej, mat, fără obiecte. Tonuri: crem-bej, albastru-petrol, accent terracotta la text.
Text în imagine, exact, cu diacritice (ș și ț cu virgulă, nu sedilă), font sans-serif: în treimea de sus, peste perete, îngroșat, mare, maro-roșcat închis: "Vrei să vezi ce am încercat până acum și ce părere am despre fiecare?" iar dedesubt, mai subțire și mai mic: "Glow Diary — link în bio, pe Instagram." Nu scrie niciun alt cuvânt, cifră, logo sau semn. Tot textul ocupă maximum o treime din imagine și nu acoperă fața. Rezoluție 4K.
```

## Instagram
Caption (o frază): Glow Diary e jurnalul meu de beauty, în care scriu sincer ce cred despre produsele pe care le cumpăr cu banii mei 🤍
Fraza de trimitere: —  (link-ul e în bio; pe ultimul slide scrie deja)
Hashtag-uri: #makeup #beautyromania #reviewuri #glowdiary #makeupromania

## TikTok (photo mode; aceleași imagini ca pe Instagram, dar cu imaginea 5 în varianta fără Instagram)
Titlu: Jurnal de beauty: nimeni nu mă plătește să spun că-mi place.
Caption: La fiecare produs din Glow Diary îți spun ce notă îi dau și dacă l-aș mai cumpăra. Scrie-mi în comentarii.
Hashtag-uri: #makeup #beautyromania #reviewuri #glowdiary
Sunet: melodie propusă `[DE APROBAT]`: „Sunday Morning” – Maroon 5 (calmă, nefolosită până acum la nicio postare; existența o verifici tu în aplicație), volum mic, să nu acopere lectura slide-urilor; alternativă: sunet original dacă vrei să promovezi. Fără comentariu fixat.

### Imaginea 5 — varianta pentru TikTok (fără mențiunea Instagram; text ales de Andreea, 15.10: „Despre ce produs ai vrea să-ți spun părerea?”)
**Încarci:** `andreea-referinta-fata.jpg`

```
Păstrează exact trăsăturile femeii din fotografia de referință încărcată. Fața trebuie să fie identică cu fața din poză. Nu modifica, nu stiliza și nu înfrumuseța trăsăturile. Nu schimba forma feței, ochii, sprâncenele, nasul, buzele, maxilarul, pomeții, proporțiile sau textura naturală a pielii. Femeia trebuie să rămână recognoscibilă imediat ca persoana din fotografia de referință. Păstrează imperfecțiunile și particularitățile reale ale feței, fără netezire, simetrizare sau efect de „beauty filter”. Folosește din poză DOAR fața și părul; ignoră bluza și fundalul din poză.
O singură imagine, nu un colaj sau grid cu mai multe casete. Fotografie ultrarealistă, nu generată vizibil de AI, format vertical 4:5. O singură persoană în cadru, nimeni altcineva, nici în fundal, nici într-o oglindă. Cadru mediu, de la talie în sus: aceeași femeie, ochi albaștri, păr blond ondulat, lung, lăsat liber, așezată relaxat, cu capul ușor înclinat, privind spre cameră cu un zâmbet cald, complice. Poartă o bluză din bumbac albastru-petrol, cu decolteu rotund. Machiaj discret, natural, fără eyeliner, gene cu puțină mascara, buze în culoarea lor naturală. Piele reală: pori vizibili, mici imperfecțiuni, ușoară asimetrie, fără aspect airbrushed sau plastic. Nu ține nimic în mână, niciun produs în cadru. Lumină naturală de fereastră, din stânga, umbre moi. Fundal: perete neted, crem-bej, mat, fără obiecte. Tonuri: crem-bej, albastru-petrol, accent terracotta la text.
Text în imagine, exact, cu diacritice (ș și ț cu virgulă, nu sedilă), font sans-serif: în treimea de sus, peste perete, îngroșat, mare, maro-roșcat închis: "Despre ce produs ai vrea să-ți spun părerea?" Nu scrie niciun alt cuvânt, cifră, logo sau semn. Tot textul ocupă maximum o treime din imagine și nu acoperă fața. Rezoluție 4K.
```

## Alt text
1. Andreea, cu păr blond ondulat și bluză albastru-petrol, privește spre cameră și zâmbește ușor. Pe imagine scrie: „Mi-am făcut un jurnal de beauty în care nimeni nu mă plătește să spun că-mi place.”
2. Captură din site-ul Glow Diary: titlul „Nu iau bani ca să spun că-mi place.” și textul despre produsele cumpărate cu banii ei, fără sponsorizări.
3. Captură din Glow Diary, secțiunea „De ce Glow Diary?”: părerea ei începe după ce apasă „cumpără”; spune ce i-a plăcut, ce nu i-a plăcut și dacă l-ar mai cumpăra.
4. Captură din Glow Diary: pagina produsului Supergoop Glowscreen SPF 30, cu sigiliul „Tested by Deea”, „Îl recumpăr”, cumpărat de la Sephora, 5 stele.
5. Andreea zâmbește relaxată spre cameră. Pe imagine scrie: „Vrei să vezi ce am încercat până acum și ce părere am despre fiecare? Glow Diary — link în bio, pe Instagram.”

## Test argument (verdict → propoziția care îl justifică)
- „Nu iau bani ca să spun că-mi place” → fraza de pe site, în slide 2 („Fără sponsorizări, fără produse primite gratuit pentru recenzie”).
- „Cumpăr cu banii mei” → același text, slide 2.
- „Spun și dacă l-aș mai cumpăra” → slide 3 („dacă eu l-aș mai cumpăra”), arătat concret pe slide 4 („Îl recumpăr”, 5 stele).
- „Vrei să vezi ce am încercat” → slidurile 2–4 au arătat cum e făcut jurnalul; slide 5 spune unde e.

## Rolul fiecărei informații
| Slide | Informația | Rol | Sursa |
|---|---|---|---|
| 1 | hook | Problema / promisiunea | director (alege) |
| 2 | nu iau bani, cumpăr cu banii mei, fără sponsorizări | Dovada | captura 01 = textul site-ului; `despre_mine.md` |
| 3 | părerea începe după „cumpără”, ce mi-a plăcut / nu / dacă mai cumpăr | Metoda | captura 04; `despre_mine.md` (confirmat 29.09) |
| 4 | sigiliul „Tested by Deea”, nota, „Îl recumpăr”, Sephora | Exemplu real | captura 07 |
| 5 | invitație la site | CTA (o singură acțiune) | brief plan 15.10 |

## Note pentru Andreea
- Textul „Părerea mea” de pe pagina produsului (captura 08) nu e folosit: are preț sus și nu are diacritice (scris „aplica usor”, „dimineata”). Dacă vrei un slide cu el, îl corectezi întâi pe site.
- Slide-urile 2–4 sunt capturi decupate, nu imagini generate (decizia din plan 15.10: „capturi reale ale site-ului”). Dacă preferi imagini generate și acolo, spune-mi și le facem prin metoda din `reguli_imagini.md` §2B, dar scrisul mic nu iese exact.


## Slide-urile 2–4 gata decupate (14.10)
Fișierele 1080 × 1350 px, făcute din capturile telefonului (fără preț, fără text adăugat), sunt în `outputs/carusele/glow-diary-imagini/`: `glow-diary-slide-2.jpg`, `glow-diary-slide-3.jpg`, `glow-diary-slide-4.jpg`. Andreea le salvează și le urcă în ordinea 1–5. Capturile de pe desktop trimise de ea (14.10) sunt orizontale și mici, nu se folosesc.
