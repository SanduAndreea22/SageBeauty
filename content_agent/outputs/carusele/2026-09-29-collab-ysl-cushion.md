> Item **C1** din `context/plan_continut.md` („Cerute de Andreea în afara planului”), după brief-ul `outputs/briefuri/2026-09-29-collab-ysl-cushion.md`, secțiunea **„Varianta 4 slide-uri v2 (structura Andreei)”**, aprobată de director.
> **Prietena = Amelia**: IG **@_.amelias._28**, TikTok **@amelia.stanciu**. Acordul ei pentru imagine AI și citat e **CONFIRMAT** (`knowledge/collab/prietena-ysl-cushion.md`).
> **Platforme: TikTok (photo mode) + Instagram feed, ca postare Collab.** Fără Threads, fără Story (nici share).
> **Status: draft, runda 6.** Fapte doar din `knowledge/produse_incercate.md` (YSL, „părerea completă”) și `knowledge/collab/prietena-ysl-cushion.md`. Citatele sunt cuvânt cu cuvânt, scurtate doar cu „…”. Fără cifre de preț.
>
> **Cum e făcut fiecare slide (runda 6, aprobată de Andreea):**
> - **Slide 1, coperta:** cushion ÎNCHIS, cu fața Ameliei după poza nouă (`amelia-referinta-2-vara.jpg`). Editare în ChatGPT.
> - **Slide 2 (Andreea) și slide 3 (Amelia):** imagini AI cu cushion-ul ÎNCHIS în mână, capacul roz matlasat spre cameră. Fără interior, fără oglindă.
> - **Slide 4 (doar produsul):** **NU se generează cu AI.** Se face în Canva din poza REALĂ `knowledge/poze/ysl-skin-affair-cushion-deschis.jpg`. Motivul: ChatGPT desena roz în interiorul cushion-ului deschis, deși interiorul e negru cu auriu.
>
> **Ce s-a schimbat de-a lungul rundelor:**
> - Coperta cu două capace: în realitate capacul roz matlasat și capacul cu oglindă sunt același capac (roz pe față, oglinda pe dos). De aceea cushion-ul e închis pe copertă și pe slide-urile 2 și 3.
> - Poza Ameliei: selfie-ul a fost înlocuit cu `amelia-referinta-2-vara.jpg`, pentru că Amelia nu s-a recunoscut în coperta generată.
> - Fraza de trimitere e APROBATĂ de Andreea (2026-09-29, „da aprob fraza”).
> - Comentariul fixat TikTok are „dar nu pare gras” (~142 de caractere), de arătat directorului.
> - Abatere de la brief, de consemnat: `…-deschis-sus.jpg` e exclusă (în oglinda ei se vede reflexia Andreei cu telefonul). **Nu o folosi.**
> - Prețul Ameliei e doar pe slide 3, nu și în caption. Variantele mai vechi sunt în git.

CARUSEL: Collab YSL cushion, „Același produs, două note” (4 slide-uri) — MESAJ PRINCIPAL: Același fond de ten, două note sincere: 9/10 de la mine pentru că finish-ul e luminos, dar nu pare gras, 7/10 de la Amelia pentru că preferă mai multă acoperire. Nota arată ce caută fiecare.

Cuvântul-fir al setului: **„notă / note”** (copertă, slide 2, slide 3).
Întrebarea (aceeași peste tot): **„Cu cine ești de acord: 9 sau 7?”** Apare pe slide 2, slide 4, caption IG și caption TikTok.

---

## Ce încarci în ChatGPT la fiecare slide

| Slide | Ce încarci |
|---|---|
| 1 (copertă, **editare**, cushion ÎNCHIS + fața Ameliei) | coperta deja generată + `knowledge/collab/amelia-referinta-2-vara.jpg` (doar fața; ignori ochelarii, fundalul și cerceii) + `knowledge/poze/ysl-skin-affair-cushion-capac.jpg` + `knowledge/poze/ysl-skin-affair-cushion-eticheta-ln1.jpg` |
| 2 (Andreea, 9/10, cushion ÎNCHIS) | `knowledge/poze/andreea-referinta-fata.jpg` + `ysl-skin-affair-cushion-capac.jpg` + `ysl-skin-affair-cushion-eticheta-ln1.jpg` |
| 3 (Amelia, 7/10, cushion ÎNCHIS) | `knowledge/collab/amelia-referinta-2-vara.jpg` (doar fața; ignori ochelarii, fundalul și cerceii) + `ysl-skin-affair-cushion-capac.jpg` + `ysl-skin-affair-cushion-eticheta-ln1.jpg` |
| 4 (doar produsul) | **fără ChatGPT.** Se face în Canva din poza reală `knowledge/poze/ysl-skin-affair-cushion-deschis.jpg` (vezi slide 4) |

Nu folosi `ysl-skin-affair-cushion-deschis-sus.jpg` nicăieri. Slide-urile 1-3 se generează în ChatGPT, slide-ul 4 în Canva. Toate pozele necesare sunt în repo.
Sunteți amândouă blonde. Verifică pe fiecare imagine că fețele nu s-au amestecat: tu ai ochii albaștri, Amelia are ochii căprui, sprâncene foarte definite și gene lungi.
Haine, aceleași ca pe copertă: **Andreea** poartă un pulover fin, subțire, bordo-vișiniu; **Amelia** poartă o cămașă din in bej-nisip, cu gulerul desfăcut.

---

SLIDE 1 (coperta) — HOOK: Specific (cifre exacte) + contrast — COMPOZIȚIE: portret cu două persoane, cadru mediu-apropiat
**Coperta e deja generată și aprobată** (textul, etichetele, Andreea). Rămâne cu cushion-ul ÎNCHIS. Se refolosește prin editare, cu fața nouă a Ameliei.

**De ce cushion ÎNCHIS:** prima generare a arătat două capace, un disc roz matlasat în față și, în spate, un capac auriu cu oglindă. În realitate e un singur capac: pe față roz matlasat, cu logo YSL auriu, iar pe dosul lui, aurie, oglinda rotundă. Nu există un capac roz separat.

**Amelia pe copertă:** Amelia nu s-a recunoscut în coperta generată cu `amelia-referinta-selfie.jpg`. Andreea a trimis altă poză, `knowledge/collab/amelia-referinta-2-vara.jpg` (ten bronzat, sprâncene foarte definite, gene lungi, machiaj de ochi cald-bronz, păr lung cu balayage caramel). De aceea promptul de editare schimbă și fața femeii din dreapta, nu doar produsul. Dacă editarea nu iese bine, coperta se regenerează de la zero, tot cu poza nouă.

**Prompt de EDITARE** (încarci coperta + `amelia-referinta-2-vara.jpg` + `ysl-skin-affair-cushion-capac.jpg` + `ysl-skin-affair-cushion-eticheta-ln1.jpg`):
Editează imaginea încărcată (coperta). Femeia din dreapta trebuie să fie cea din poza amelia-referinta-2-vara.jpg. Folosește doar fața din acea poză; ignoră ochelarii de soare de pe cap, fundalul din poză și cerceii. Aceeași față, aceleași trăsături: ochii căprui, sprâncene definite, gene lungi, ton natural luminos al pielii, păr lung cu balayage caramel exact ca în poză. Nu schimba trăsăturile feței. Păstrează hainele ei (cămașa de in bej-nisip), poziția și încadrarea. Femeia din stânga (Andreea) rămâne exact la fel. Păstrează absolut tot restul exact cum este: părul Andreei, hainele, machiajul, pozițiile, lumina, fundalul, încadrarea, formatul 4:5, textul "Același fond de ten YSL: eu îi dau 9, ea 7." și "Două note, două motive →" și etichetele "9/10" și "7/10". Produsul din mâna femeii din stânga rămâne UN SINGUR cushion YSL Skin Affair Soft Glow Cushion Foundation (nuanța LN1), ÎNCHIS, ținut în palmă, cu capacul roz matlasat, cu logo YSL auriu, spre cameră, exact ca în poza ysl-skin-affair-cushion-capac.jpg. Este un singur capac: roz matlasat pe față. Nu se vede oglinda, nu se vede interiorul, nu există un al doilea capac sau disc, nici auriu, nici roz, și nicio piesă separată. Pe ambalaj nu apare niciun alt cod, număr sau text în afară de logo-ul YSL și ce se vede în pozele de referință. Nu schimba nimic altceva. O singură imagine, nu un colaj.

**Variantă scurtă de editare (doar produsul, dacă fața Ameliei e deja refăcută):** „Înlocuiește produsul din mâna femeii din stânga cu un cushion ÎNCHIS, cu capacul roz matlasat cu logo YSL auriu spre cameră, după poza ysl-skin-affair-cushion-capac.jpg. Un singur obiect, fără al doilea capac. Nu schimba nimic altceva.”
Text pe imagine (neschimbat): Același fond de ten YSL: eu îi dau 9, ea 7. / Două note, două motive → — poziție: treimea de sus, peste perete; + etichete mici „9/10” (stânga, la Andreea) și „7/10” (dreapta, la Amelia) — poziție: la nivelul umerilor

SLIDE 2 — ANDREEA, 9/10 + MOTIV DE SWIPE + ÎNTREBARE — COMPOZIȚIE: prim-plan față, cu cushion-ul ÎNCHIS în mână
Imagine: Nu schimba trăsăturile feței din poza de referință: păstrează fața, ochii albaștri și forma sprâncenelor exact ca în poza încărcată. O singură imagine, nu un colaj sau grid cu mai multe casete. Fotografie ultrarealistă, nu generată vizibil de AI, format vertical 4:5. Prim-plan de la umeri în sus cu aceeași femeie ca în poza de referință, la o măsuță de machiaj lângă o fereastră, cu fața ușor întoarsă spre lumină, privire calmă spre obiectiv, un zâmbet mic. Ține în palmă, la nivelul bărbiei, UN SINGUR cushion YSL Skin Affair Soft Glow Cushion Foundation (nuanța LN1), ÎNCHIS, cu capacul roz matlasat, cu logo YSL auriu, spre cameră, exact ca în poza ysl-skin-affair-cushion-capac.jpg. Este un singur obiect, cu un singur capac: roz matlasat pe față. Nu se vede oglinda, nu se vede interiorul, nu există un al doilea capac sau disc și nicio piesă separată. Pe ambalaj nu apare niciun alt cod, număr sau text în afară de logo-ul YSL și ce se vede în pozele de referință.
Ten luminos și uniform, dar natural: strălucire discretă pe pomeți, fără aspect gras. Piele reală: pori vizibili pe nas și pe obraji, mici imperfecțiuni și nuanțe naturale, ușoară asimetrie a feței, fără aspect airbrushed sau plastic. Machiaj discret: fard bronz cald estompat pe pleoapă, ridicat spre coada sprâncenei, fără eyeliner, gene curbate, blush piersică sus pe pomeți, buze nude-rozalii satinate. Poartă un pulover fin, subțire, bordo-vișiniu, cu textura tricotului vizibilă. Părul blond liber, prins după o ureche, cu fire individuale vizibile. Ea ocupă jumătatea de jos și partea din dreapta a cadrului; treimea de sus e perete crem-nude estompat, liniștit. Lumină naturală caldă de fereastră, din dreapta, umbre moi. Tonuri calde: nude, crem, piersică, accente terracotta; aspect de viață reală, nu de reclamă.
În treimea de sus, peste peretele estompat, scrie cu font sans-serif îngroșat, maro-roșcat închis: "Nota mea: 9/10". Dedesubt, mai subțire: "„Finish-ul este luminos, dar nu pare gras… Tenul pare mai uniform, dar încă natural.”". Sub el, mic, cu terracotta: "Prietena mea i-a dat 7 →". Jos, într-o bandă îngustă semitransparentă crem, cu text mic maro-roșcat închis: "Cu cine ești de acord: 9 sau 7?". Tot textul ocupă maximum o treime din imagine. Rezoluție 4K.
Text pe imagine: Nota mea: 9/10 / „Finish-ul este luminos, dar nu pare gras… Tenul pare mai uniform, dar încă natural.” / Prietena mea i-a dat 7 → — poziție: treimea de sus; + Cu cine ești de acord: 9 sau 7? — poziție: bandă îngustă jos
*(30 de cuvinte, numărate cu cifrele: 3 + 14 + 5 + 8. Swipe-ul e adevărat și livrat: nota 7 e pe slide 3.)*

SLIDE 3 — AMELIA, 7/10 — COMPOZIȚIE: cadru mediu, profil 3/4, cu cushion-ul ÎNCHIS în mână
Imagine: Folosește doar fața din poza de referință; ignoră ochelarii de soare de pe cap, fundalul din poză și cerceii. Aceeași față, aceleași trăsături: ochii căprui, sprâncene definite, gene lungi, ton natural luminos al pielii, părul lung cu balayage caramel exact ca în poză. Nu schimba trăsăturile feței. O singură imagine, nu un colaj sau grid cu mai multe casete. Fotografie ultrarealistă, nu generată vizibil de AI, format vertical 4:5. Cadru mediu, femeia văzută din profil 3/4, așezată în fața unei oglinzi mici, într-o baie reală, dimineața, cu privirea spre obiectiv. Ține în palmă, la nivelul pieptului, UN SINGUR cushion YSL Skin Affair Soft Glow Cushion Foundation (nuanța LN1), ÎNCHIS, cu capacul roz matlasat, cu logo YSL auriu, spre cameră, exact ca în poza ysl-skin-affair-cushion-capac.jpg. Este un singur obiect, cu un singur capac: roz matlasat pe față. Nu se vede oglinda cushion-ului, nu se vede interiorul, nu există un al doilea capac sau disc și nicio piesă separată. Cealaltă mână stă relaxat pe blat. Nu apare niciun pufuleț, burete sau alt produs. Pe ambalaj nu apare niciun alt cod, număr sau text în afară de logo-ul YSL și ce se vede în pozele de referință.
Poartă o cămașă din in bej-nisip, cu gulerul desfăcut, cu textura inului vizibilă. Machiaj natural, discret, buze nude. Piele reală: pori, mici imperfecțiuni, nuanțe naturale, ușoară asimetrie, fără aspect airbrushed; nu arăta niciun rezultat special al fondului pe piele. Ea ocupă jumătatea de jos a cadrului; treimea de sus e faianță crem estompată. Lumină naturală caldă de fereastră, laterală, umbre moi. Tonuri calde: nude, crem, piersică, accente terracotta; aspect de viață reală, nu de reclamă.
În treimea de sus, peste faianța estompată, scrie cu font sans-serif îngroșat, maro-roșcat închis: "Nota ei: 7/10". Dedesubt, mai subțire, pe două rânduri separate: "„…eu prefer o bază cu mai multă acoperire…”" și "„…pentru mine prețul este destul de mare raportat la ceea ce oferă.”". Tot textul ocupă maximum o treime din imagine. Rezoluție 4K.
Text pe imagine: Nota ei: 7/10 / „…eu prefer o bază cu mai multă acoperire…” / „…pentru mine prețul este destul de mare raportat la ceea ce oferă.” — poziție: treimea de sus, peste faianță, două rânduri separate
*(23 de cuvinte: 3 + 8 + 12.)*

SLIDE 4 — FINAL: RE-HOOK + ÎNTREBARE — COMPOZIȚIE: poza reală a cushion-ului deschis, în Canva (fără AI)
**Produsul e REAL, fotografiat de Andreea. Fără AI.** Imaginea se face în Canva din `knowledge/poze/ysl-skin-affair-cushion-deschis.jpg` (din lateral, oglinda curată). Nu folosi `…-deschis-sus.jpg`.

**Canva, pas cu pas:**
1. **Design nou, dimensiune personalizată:** 1080 × 1350 px (4:5).
2. **Fundal:** culoare crem / nude deschis (de exemplu #F3E7DC). Aceeași paletă ca pe celelalte slide-uri.
3. **Poza:** încarcă `ysl-skin-affair-cushion-deschis.jpg`. Dacă ai Canva Pro, apasă „Elimină fundalul” (Background Remover). Fără Pro, decupează poza la marginile cushion-ului și rotunjește colțurile. Nu retușa produsul și nu adăuga nimic în interior.
4. **Poziție:** poza mare, centrată în treimea de jos (cushion-ul ocupă ~60% din lățime). Lasă spațiu liber deasupra.
5. **Text sus** (font sans-serif, ex. Montserrat sau Poppins), culoare maro-roșcat închis (~#5A2E24):
   - „Totuși, la două lucruri avem aceeași părere:”, îngroșat, mărime medie;
   - „Ambalajul e superb. Finish-ul e luminos.”, subțire;
   - „Dar nota tot o dăm diferit.”, subțire, terracotta (~#C2654A);
   - „Cu cine ești de acord: 9 sau 7?”, îngroșat, mai mare.
6. **Jos, mic, terracotta:** „Scrie doar cifra 👇”.
7. Textul ocupă maximum o treime din imagine, cu contrast bun pe fundalul crem. Descarcă PNG sau JPG, 1080 × 1350.
Text pe imagine: Totuși, la două lucruri avem aceeași părere: / Ambalajul e superb. Finish-ul e luminos. / Dar nota tot o dăm diferit. / Cu cine ești de acord: 9 sau 7? / Scrie doar cifra 👇 — poziție: sus, pe fundal crem (poza cu produsul în treimea de jos)
*(30 de cuvinte: 7 + 6 + 6 + 8 + 3. „superb” și „luminos” sunt cuvinte din ambele citate, redate fără ghilimele; „Dar nota tot o dăm diferit” reia ce spune coperta, „9 vs 7”, fără fapt nou.)*

**Prompt de rezervă (doar dacă vrei totuși AI la slide 4):** încarci `ysl-skin-affair-cushion-deschis.jpg` și scrii: „Reproduce EXACT poza încărcată, cu cushion-ul deschis, pe fundal crem-nude, format vertical 4:5, cu produsul mare în treimea de jos și spațiu liber deasupra. Nicio parte roz în imagine; interiorul e negru cu auriu, cu capacul interior negru, pufulețul negru cu bandă de satin și logo YSL auriu, buretele bej-auriu în inel negru. Capacul cu oglindă e ridicat în spate, cu oglinda rotundă spre cameră. Un singur obiect. Nu adăuga nicio piesă, niciun cod, număr sau text în afară de logo-ul YSL. O singură imagine, nu un colaj.” Apoi adaugi textul în Canva. Verifică riguros: dacă apare orice roz în interior, renunți la AI și folosești varianta Canva cu poza reală.

**Important pentru generare:** slide-urile 1-3 se generează în ChatGPT, fiecare într-o cerere separată: încarci pozele din tabelul de sus, dai un prompt, primești o imagine și abia apoi treci la următorul. Dacă textul iese greșit, generezi imaginea fără text (zona liberă e descrisă) și îl pui în Canva. Pe fiecare imagine verifică:
- să fie **un singur** cushion, ÎNCHIS, cu un singur capac roz matlasat, fără oglindă, interior sau al doilea capac;
- să nu apară coduri sau texte care nu sunt pe produsul tău;
- fețele să fie ale voastre: tu cu ochii albaștri, Amelia cu ochii căprui, sprâncene definite și gene lungi;
- după generare, arată-i Ameliei imaginea ei (coperta și slide 3) și **nu posta până nu confirmă ea că se recunoaște**. Prima poză generată după selfie nu i s-a părut ea.

---

CAPTION (Instagram, Collab) — HOOK: Specific + contrast
Același fond de ten cushion, YSL Skin Affair Soft Glow în nuanța LN1, două note: eu i-am dat 9/10, @_.amelias._28 i-a dat 7/10. Eu, pentru că finish-ul este luminos, dar nu pare gras; ea, pentru că preferă o bază cu mai multă acoperire 🤍. Pe scurt, nota arată ce caută fiecare. Cu cine ești de acord: 9 sau 7? 👇 Trimite postarea prietenei cu care nu ești niciodată de acord la machiaj.

HASHTAG-URI: #yslbeauty #cushionfoundation #fonddeten #daunote #reviewsincer

VARIANTA TIKTOK (aceleași imagini, photo mode):
Titlu: Același fond de ten YSL: eu îi dau 9, ea 7 🤍
Caption: Același fond de ten cushion YSL Skin Affair, două note sincere, cu @amelia.stanciu. Cu cine ești de acord: 9 sau 7?
Hashtag-uri: #daunote #ysl #fonddeten #makeupreview #makeupromania
Sunet: calm, în trend în zona beauty/makeup, volum mic (să nu acopere lectura slide-urilor); nu un titlu anume
Comentariu fixat (versiune nouă din runda 3: are „dar nu pare gras”, ~142 de caractere; de arătat directorului): Eu, 9/10: finish luminos, dar nu pare gras. Ea, 7/10: preferă mai multă acoperire. Toate notele mele sunt pe IG, fixate sus: andreea.sandu22

INSTAGRAM — CREȘTERE (plan aprobat 2026-09-29):
Prima frază din caption: „Același fond de ten cushion, YSL Skin Affair Soft Glow în nuanța LN1, două note: eu i-am dat 9/10, @_.amelias._28 i-a dat 7/10.” Cuvintele-cheie sunt: fond de ten cushion, YSL Skin Affair Soft Glow, LN1. „Ten gras” l-am lăsat intenționat pe dinafară: lângă „nu pare gras” ar sugera că fondul controlează sebumul.
Fraza de trimitere (la final, după întrebare): „Trimite postarea prietenei cu care nu ești niciodată de acord la machiaj.” — APROBATĂ de Andreea (2026-09-29, aprobare explicită: „da aprob fraza”)
Alt text (Setări avansate → Scrie textul alternativ, câte unul pe imagine):
1. Andreea și prietena ei, Amelia, una lângă alta; Andreea ține în palmă fondul de ten cushion YSL Skin Affair închis, cu capacul roz matlasat, iar lângă ele sunt notele 9/10 și 7/10.
2. Andreea, în prim-plan, ține fondul de ten cushion YSL închis lângă bărbie, cu nota ei, 9/10.
3. Amelia, din profil, ține fondul de ten cushion YSL închis în palmă, cu nota ei, 7/10.
4. Fondul de ten cushion YSL Skin Affair deschis, fotografiat de aproape: capac cu oglindă ridicat, interior negru cu margine aurie, pufuleț negru și burete auriu, sub întrebarea „Cu cine ești de acord: 9 sau 7?”.
Comentariu fixat TikTok: e postare cu note, deci rândul „Toate notele mele sunt pe IG, fixate sus: andreea.sandu22” e la finalul comentariului fixat de mai sus. Nu apare pe copertă și nici în caption.

## Collab: cum publici

- **Instagram:** publici tu, de pe contul tău. Pe ecranul final (înainte de „Distribuie”) intri la **Etichetează persoane → Invită un colaborator** și o alegi pe **@_.amelias._28**. **Amelia trebuie să accepte invitația**, altfel postarea nu apare pe profilul ei și nici la urmăritorii ei. Pune și alt text-ul la **Setări avansate → Scrie textul alternativ**, pe fiecare imagine.
- **TikTok:** o menționezi în caption: **@amelia.stanciu** (e deja în caption-ul de mai sus). Apoi fixezi comentariul de mai sus.
- Pe IG, coperta cu fețele voastre are prioritate. E prima Collab, așa că nu avem o țintă, doar comparăm cu reperele din brief.

**După publicare:** verifică dacă descrierea a apărut și pe TikTok, și pe Instagram, și pe profilul Ameliei după ce acceptă. La ~48h trimite capturile:
- IG: spectatori, % non-urmăritori, urmăriri din postare, vizite de profil, distribuiri;
- TikTok: rata de like, comentarii, slide-uri văzute și secunde pe vizualizare.

**Pasul următor:** după runda scurtă (verificator, apoi corector-logica), editezi coperta cu promptul de editare, generezi slide-urile 2 și 3 în ChatGPT și faci slide-ul 4 în Canva, din poza reală.

---

## Verificare

Fraze la persoana I (și afirmații despre Andreea sau Amelia), cu sursa:

- **Copertă și titlul TikTok:** „eu îi dau 9, ea 7”. 9/10 vine din `produse_incercate.md`, 7/10 din `knowledge/collab/prietena-ysl-cushion.md`. Textul e neschimbat, deja aprobat.
- **Slide 2:**
  - „Nota mea: 9/10” e nota din `produse_incercate.md`.
  - Citatul „Finish-ul este luminos, dar nu pare gras… Tenul pare mai uniform, dar încă natural.” e cuvânt cu cuvânt. Lipsesc „iar aspectul este foarte fin și elegant” și propoziția despre ambalaj, iar tăietura e marcată cu „…”. Sensul nu se schimbă (decizia din brief v2).
  - „Prietena mea i-a dat 7 →” e nota ei (`prietena-ysl-cushion.md`); „prietena mea” e Amelia, așa cum a spus Andreea.
- **Slide 3:** „Nota ei: 7/10” + două fragmente exacte din citatul Ameliei, scurtate cu „…”. Unul dintre ele e prețul, fără cifre, așa cum a decis brief-ul. Nu se spune ce ten are ea.
- **Slide 4:** „superb” apare în ambele citate („arată superb” / „absolut superb”), la fel „luminos” („Finish-ul este luminos” / „plăcut și luminos”); pe imagine sunt redate fără ghilimele, ca „Ambalajul e superb. Finish-ul e luminos.” „Totuși, la două lucruri avem aceeași părere:” reia faptul 4 din brief. „Dar nota tot o dăm diferit.” reia coperta (9 și 7), fără fapt nou.
- **Caption IG:**
  - „eu i-am dat 9/10” e nota ei.
  - „pentru că finish-ul este luminos, dar nu pare gras” vine din citatul Andreei.
  - „preferă o bază cu mai multă acoperire” e citatul Ameliei, redat indirect.
  - „Pe scurt, nota arată ce caută fiecare.” e mesajul din brief.
  - Prețul nu mai e în caption, pentru că e deja pe slide 3. Așa nu se dublează.
- **Comentariul fixat TikTok:** „finish luminos, dar nu pare gras” și „preferă mai multă acoperire” sunt redate indirect din citate. Versiunea are „dar nu pare gras” (~142 de caractere), față de runda 2, deci directorul trebuie să o vadă.
- **Fraza de trimitere** „Trimite postarea prietenei cu care nu ești niciodată de acord la machiaj.”: **APROBATĂ de Andreea** (2026-09-29, aprobare explicită, răspuns direct la întrebare: „da aprob fraza”). Nu mai e `[DE APROBAT]`.
- **Ce nu apare nicăieri:**
  - nicio frază nouă pusă în gura Ameliei;
  - niciun „scump”, „ieftin” sau „merită banii” în afara citatului ei;
  - nicio afirmație despre controlul sebumului, cât rezistă fondul sau cât acoperă.

Puncte verificate:
- **Adevăr:** citatele sunt cuvânt cu cuvânt, scurtate doar cu „…”. Părerile sunt formulate ca ale fiecăreia și nu reiese că una ar avea dreptate. Pe slide-urile 3 și 4 nu se vede niciun rezultat pe piele.
- **Produs real:**
  - **Coperta, slide 2 și slide 3** au cushion-ul ÎNCHIS, cu capacul roz matlasat spre cameră, după `ysl-skin-affair-cushion-capac.jpg` și eticheta LN1. Fiecare prompt cere un singur obiect, un singur capac, fără oglindă, interior sau al doilea capac. Motivul: capacul roz și capacul cu oglindă sunt același capac, iar ChatGPT desenase roz și în interior.
  - **Slide 4** e produsul REAL, din poza Andreei `ysl-skin-affair-cushion-deschis.jpg`, făcut în Canva, fără AI. Interiorul e negru cu auriu, cu capac interior negru, pufuleț negru cu bandă de satin și logo YSL auriu, burete bej-auriu în inel negru (`produse_incercate.md`). Promptul de rezervă AI cere „nicio parte roz” și „reproduce exact poza”.
  - Poza `-deschis-sus.jpg` e exclusă. Nu apar alte coduri sau texte (§4).
- **Fețe:** pe slide 2 promptul cere „nu schimba trăsăturile” + ochi albaștri + fără eyeliner. Pe slide 3 cere „folosește doar fața din poză” (ignoră ochelarii, fundalul și cerceii) + „nu schimba trăsăturile” + ochi căprui, sprâncene definite, gene lungi. Nu mai cere pistrui (nu apar în poza `amelia-referinta-2-vara.jpg`). Hainele sunt aceleași ca pe copertă. Slide 4 nu are fețe.
- **Text:**
  - Hook-ul are o propoziție de 11 cuvinte cu cifrele.
  - Slide 2 are 30 de cuvinte cu cifrele (3 + 14 + 5 + 8), la plafonul de ~30.
  - Slide 3 are 23 de cuvinte, slide 4 are 30 (7 + 6 + 6 + 8 + 3).
  - Caption-ul IG are 5 propoziții, cu 2 emoji.
  - Sunt 5 hashtag-uri pe IG și 5 pe TikTok.
  - Diacriticele sunt corecte peste tot.
- **Fir și retenție:**
  - Coperta anunță „două note, două motive”. Slide 2 dă nota 9 cu motivul ei și trimite spre nota 7, iar slide 3 o dă.
  - Întrebarea apare pe slide 2 și pe slide 4.
  - Slide 4 e re-hook + încheiere.
  - Coperta și slide 4 se înțeleg împreună.
- **Vizual:**
  - Compozițiile nu se repetă la rând: portret cu două persoane → prim-plan față → cadru mediu cu profil 3/4 → produsul real, deschis, pe fundal crem.
  - Slide-urile 1-3 sunt prompturi ChatGPT complete (o singură imagine, 4:5, lumină caldă, paleta setului, realism, text în maximum 1/3). Slide 4 e din poză reală, cu instrucțiuni Canva, fără AI.
- **Abateri acceptate de director la cererea Andreei:** 4 slide-uri în loc de 6-10, niciun split („greșit vs corect”), niciun slide separat de rezumat. Rezumatul („Pe scurt…”) e în caption. Slide 4 nu e generat cu AI, ci din poza reală a produsului (decizia Andreei, runda 6).
- **Platforme:**
  - TikTok + Instagram feed, fără Threads și fără Story.
  - Există varianta TikTok și blocul de creștere IG, cu alt text pentru 4 slide-uri (slide 4 descrie produsul real, deschis).
  - Collab: IG → @_.amelias._28; TikTok → @amelia.stanciu.
  - Am inclus amintirea §5d.
- **Plan și evidență:** rândul din `outputs/log.md` e actualizat (draft). C1 rămâne „de făcut” în plan. Urmează verificatorul, apoi corector-logica.

Verificare (runda 6): produsul e închis pe copertă și pe slide 2 și 3, iar slide 4 e poza reală în Canva. Textele, numărătorile de cuvinte, caption-urile, comentariul fixat și fraza de trimitere aprobată sunt neschimbate. Nu rămâne nimic blocant. De verificat la generare, nu se poate confirma din text: un singur cushion închis, cu un singur capac, pe copertă, slide 2 și slide 3, iar Amelia să se recunoască.
