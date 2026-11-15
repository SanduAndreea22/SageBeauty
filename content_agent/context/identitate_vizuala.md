# Identitate vizuală — SageBeauty

> **Pentru imaginile generate (metoda, verificare, ce nu se mai face) vezi `context/reguli_imagini.md` — sursa unica.**
>
> Reguli vizuale pentru **tot** continutul de feed (carusele, postari cu poza) — din brief-ul de
> director de creatie dat de Andreea pe 2026-09-23. Inlocuieste stilul vechi de carusel (iconite
> line-art pe fundal plat), pe care Andreea l-a gasit "nu asa wow": curat, dar plat, nu oprea
> scroll-ul. Agentul respecta ce e scris aici (statut: directie, vezi nota de la Paleta).

## Regula de baza

**Fara slide-uri/poze cu doar iconite si text pe fundal simplu.** Fiecare imagine are un element
vizual real: fata, piele, produs, textura sau o mana care aplica ceva.

## Reguli vizuale (obligatorii)

1. **Aproape, nu de departe.** Pielea si produsul se vad de aproape: textura fondului de ten,
   stralucirea, porii, rezultatul pe ten. Macro si prim-planuri, nu cadre largi goale.
2. **Arati, nu doar spui.** Problema si solutia se vad in imagine — ex: fond de ten crapat/cu pete
   pe zona T vs fond care arata proaspat. Textul confirma ce se vede, nu il inlocuieste.
3. **Compozitie diferita pe fiecare slide.** Rotesti intre: prim-plan pe fata, macro pe textura,
   produs pe masa/blat (flat lay sau unghi 45°), comparatie in doua parti (split), mana in actiune
   (aplica, intinde, tapoteaza). Nu repeti acelasi aranjament de doua ori la rand in acelasi set.
4. **Textul tinteste o treime din imagine (Andreea, 22.10: tinta, nu limita; daca prin scurtare se pierde sensul, textul ramane intreg, cu litere mari si clare, iar imaginea se aseaza in jurul lui; se verifica doar lizibilitatea pe telefon) si sta peste ea**, nu in locul ei — intr-o zona
   linistita a pozei (fundal, umar, blat), cu contrast suficient (umbra fina sau banda
   semitransparenta in culoarea paletei, nu casete opace mari).
5. **(Exceptie 12.11: seria «Studio» are vizual de campanie, vezi `prompts/studio_campanie.md`.)** **Lumina naturala, aspect de viata reala — nu de reclama; temperatura luminii (calda, neutra sau rece) se alege dupa idee, nu e obligatorie (N1, 2026-10-13).** Lumina de fereastra,
   ora de aur, baie/masa de machiaj reala. Fara produse plutind in aer.
   **Exceptie — portretele "wow" cu Andreea** (look-uri, coperte, poze de sine statatoare): au voie
   la lumina difuza de studio si fundal simplu (gri perlat etc.), ca in poza "no-makeup makeup" din
   `knowledge/examples/good_posts.md` — etalonul pe care Andreea l-a placut cel mai mult. Conditia
   e aceeasi: realism total al pielii, nu aspect de reclama retusata.
6. **Realism:** piele cu textura reala (pori, mici imperfectiuni, asimetrie usoara), nu
   aspect plastic/airbrushed de AI — aceeasi regula ca in `prompts/instagram_photo_prompt.md`.
7. **Trăsăturile ei (din poza de referință) rămân fidele și constante** (Andreea, 14.11.2026: «Trăsăturile mele rămân fidele și constante. Compozițiile, unghiurile, machiajul, expresiile și scenele pot varia, iar unele postări pot fi exclusiv despre produs.»).
8. **Recunoașterea vine din ce rămâne constant** (Andreea, 14.11.2026: «Vreau ca cineva să recunoască o postare de-a noastră înainte să citească numele contului»): trăsăturile ei, estetica premium curată, titluri ușor de citit și coerența paletei pe o postare. Compoziția variază; nu transformăm fiecare postare într-un design diferit. Excepție: seria „Studio” (vizual de campanie, `prompts/studio_campanie.md`).

## Paletă — ce leaga postarile in feed

> **Directie, nu paleta obligatorie** (profilul, 2026-10-06, secț. 7). Coerența pe un carusel rămâne (`reguli_imagini.md` §2C); nu se respinge o imagine doar pentru că iese din nuanțele de mai jos.

Paleta nu mai e "fundalul cardului" — e **tonul general al imaginilor si culoarea textului
suprapus**, pastrate la fel pe toate slide-urile ca postarea sa se recunoasca in feed:

- **Ton general al imaginii:** nude, roz pudrat, piersica sau, dupa idee, antracit, ivory, gri rece (paleta din `abordare-noua/03`, de testat; Andreea, 14.11.2026: paleta flexibila, nu toate postarile roz); lumina se alege dupa idee (nu obligatoriu aurie/calda; N1, 2026-10-13); fundaluri reale in
  aceste nuante (prosop, blat, perete, lenjerie) acolo unde se poate
- **Text suprapus:** alb cald/crem sau maro-roscat inchis, in functie de ce contrasteaza pe zona
  respectiva a pozei
- **Accent:** terracotta cald — pentru cifre, sublinieri, eticheta "gresit"/"corect", sageti fine
- Tipografie: sans-serif curat, titlu ingrosat mare, text de explicatie mai subtire; aceeasi pe tot setul

## Toate imaginile = prompturi pentru ChatGPT (decizia Andreei, 2026-09-24)

> **Andreea nu face poze. Fiecare imagine se livreaza ca prompt complet pentru ChatGPT, gata de
> copy-paste — fara exceptie la slide-urile cu produse** (exceptie 2026-10-06: poza reala fara produs, loc/moment, se poate posta ca atare — `reguli_imagini.md` §1). ("vreau prompturi pentru ChatGPT pentru poze, nu fac eu nimic".)
> Inlocuieste decizia din 2026-09-23 ("mix", cu `[POZA MEA]`) — `[POZA MEA]` nu se mai foloseste.

- **Fata, look-uri, piele** → prompt AI; Andreea incarca in ChatGPT poza ei de referinta.
- **Produse reale ale Andreei** (din `knowledge/produse_incercate.md`) → tot prompt AI, cu poza ei reala incarcata ca
  REFERINTA (nu se posteaza); metoda exacta in `context/reguli_imagini.md` §2B. Daca nu exista poza reala, nu se scrie promptul din memorie: alegi alt produs sau alt unghi, fara sa o intrebi, daca produsul nu e in lista ei; daca e in lista ei si lipseste poza, se cere poza o data, prin orchestrator (`reguli_imagini.md`: promptul se scrie din poza incarcata)
  **Ceri explicit: "pe ambalaje nu apare niciun alt cod, numar sau text in afara celor scrise aici"**
  — ChatGPT a inventat codul "120C" pe sticla Rare Beauty la postarea #3 (2026-09-24).
- **Produse reale, nu generice (decizia Andreei, 2026-09-25: "vreau sa fie produsele reale").** *(Se aplica la orice tip, inclusiv EDUCATIONAL — Andreea, 12.11/14.11, `context/reguli_imagini.md`.)*
  Orice produs cosmetic care apare in imagine (sticla, tub, paleta, pudra, demachiant) e un produs
  real al Andreei din `knowledge/produse_incercate.md`, descris fidel, cu nota "incarca poza
  produsului in ChatGPT ca referinta" si interdictia de coduri/texte inventate. **Nu se mai folosesc
  produse generice fara brand.** Daca ideea cere un produs pe care nu il are in lista (ex: o mascara
  anume), alegi alt produs din lista ei sau alt unghi, **fara sa o intrebi** (Andreea: fara intrebari de fapt); daca produsul e in lista ei, dar lipseste poza, se cere poza de la ea o data, scurt, prin orchestrator (`reguli_imagini.md`) — nu il inventezi si nu pui unul generic. Accesoriile simple
  (discuri de bumbac, hartie matifianta, servetele, prosop) pot ramane fara brand.
- Exceptie: continutul deja publicat ramane cum e.

## Bloc obligatoriu de fidelitate a fetelor (textul Andreei, 2026-09-29)

Pus in TOATE prompturile cu fete reale (una sau mai multe), adaptat la numarul de poze de referinta:

> Păstrează exact trăsăturile fiecărei femei din propria fotografie de referință. Fața femeii din stânga trebuie să fie identică cu fața din poza 1, iar fața femeii din dreapta trebuie să fie identică cu fața din poza 2. Nu modifica, nu stiliza și nu înfrumuseța trăsăturile. Nu schimba forma feței, ochii, sprâncenele, nasul, buzele, maxilarul, pomeții, proporțiile sau textura naturală a pielii. Nu amesteca trăsăturile celor două femei și nu le face să semene între ele. Fiecare femeie trebuie să rămână recognoscibilă imediat ca persoana din propria fotografie de referință. Păstrează imperfecțiunile și particularitățile reale ale feței, fără netezire, simetrizare sau efect de „beauty filter”.
