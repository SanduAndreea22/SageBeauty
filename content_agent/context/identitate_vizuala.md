# Identitate vizuală — SageBeauty

> **Pentru imaginile generate (metoda, verificare, ce nu se mai face) vezi `context/reguli_imagini.md` — sursa unica.**
>
> Reguli vizuale pentru **tot** continutul de feed (carusele, postari cu poza) — din brief-ul de
> director de creatie dat de Andreea pe 2026-09-23. Inlocuieste stilul vechi de carusel (iconite
> line-art pe fundal plat), pe care Andreea l-a gasit "nu asa wow": curat, dar plat, nu oprea
> scroll-ul. [DE AJUSTAT de Andreea] — agentul respecta ce e scris aici, **cu exceptia a ce contrazice profilul aprobat 06.10 (§7): paleta, tonul si tipografia sunt DIRECTIE, nu reguli fixe** (decizia Andreei, N4).

## Regula de baza

**Fara slide-uri/poze cu doar iconite si text pe fundal simplu.** Fiecare imagine are un element
vizual real: fata, piele, produs, textura sau o mana care aplica ceva.

## Reguli vizuale (obligatorii doar unde nu contrazic profilul aprobat 06.10 — paleta/tonul/tipografia sunt directie)

1. **Aproape, nu de departe.** Pielea si produsul se vad de aproape: textura fondului de ten,
   stralucirea, porii, rezultatul pe ten. Macro si prim-planuri, nu cadre largi goale.
2. **Arati, nu doar spui.** Problema si solutia se vad in imagine — ex: fond de ten crapat/cu pete
   pe zona T vs fond care arata proaspat. Textul confirma ce se vede, nu il inlocuieste.
3. **Compozitie diferita pe fiecare slide.** Rotesti intre: prim-plan pe fata, macro pe textura,
   produs pe masa/blat (flat lay sau unghi 45°), comparatie in doua parti (split), mana in actiune
   (aplica, intinde, tapoteaza). Nu repeti acelasi aranjament de doua ori la rand in acelasi set.
4. **Textul ocupa maximum o treime din imagine si sta peste ea**, nu in locul ei — intr-o zona
   linistita a pozei (fundal, umar, blat), cu contrast suficient (umbra fina sau banda
   semitransparenta in culoarea paletei, nu casete opace mari).
5. **Lumina naturala, culori calde, aspect de viata reala — nu de reclama.** Lumina de fereastra,
   ora de aur, baie/masa de machiaj reala. Fara produse plutind in aer.
   **Exceptie — portretele "wow" cu Andreea** (look-uri, coperte, poze de sine statatoare): au voie
   la lumina difuza de studio si fundal simplu (gri perlat etc.), ca in poza "no-makeup makeup" din
   `knowledge/examples/good_posts.md` — etalonul pe care Andreea l-a placut cel mai mult. Conditia
   e aceeasi: realism total al pielii, nu aspect de reclama retusata.
6. **Realism:** piele cu textura reala (pori, mici imperfectiuni, asimetrie usoara), nu
   aspect plastic/airbrushed de AI — aceeasi regula ca in `prompts/instagram_photo_prompt.md`.
7. **Trasaturile fetei din poza de referinta nu se schimba niciodata.**

## Paletă — ce leaga postarile in feed

> **Actualizat 2026-10-06 (Andreea, profil aprobat):** paleta de mai jos = **directie, nu regula fixa**; imaginile nu trebuie sa arate toate aproape identic. Directia: natural, apropiat, feminin, curat si luminos, produsul si pielea bine vizibile, senzatie de beauty premium fara aer de reclama. Imaginile AI cu fata ei raman in strategie; accentul e pe **consistenta si calitatea** lor.

Paleta nu mai e "fundalul cardului" — e **tonul general al imaginilor si culoarea textului
suprapus**, folosite ca directie coerenta (nu identic) pe slide-urile unui set, ca postarea sa se recunoasca in feed:

- **Ton general al imaginii:** cald — nude, roz pudrat, piersica, lumina aurie; fundaluri reale in
  aceste nuante (prosop, blat, perete, lenjerie) acolo unde se poate
- **Text suprapus:** alb cald/crem sau maro-roscat inchis, in functie de ce contrasteaza pe zona
  respectiva a pozei
- **Accent:** terracotta cald — pentru cifre, sublinieri, eticheta "gresit"/"corect", sageti fine
- Tipografie: sans-serif curat, titlu ingrosat mare, text de explicatie mai subtire; aceeasi pe tot setul

## Toate imaginile = prompturi pentru ChatGPT (decizia Andreei, 2026-09-24)

> **Andreea nu face poze. Fiecare imagine se livreaza ca prompt complet pentru ChatGPT, gata de
> copy-paste — fara exceptie.** ("vreau prompturi pentru ChatGPT pentru poze, nu fac eu nimic".)
> Inlocuieste decizia din 2026-09-23 ("mix", cu `[POZA MEA]`) — `[POZA MEA]` nu se mai foloseste.
>
> **CLARIFICAT 06.10 (Andreea, N5/N8):** regula se aplica imaginilor generate; fotografiile reale (produse, obiecte, locuri, postari personale) pot fi folosite cand le furnizeaza sau le alege ea (nu e interdictie absoluta); imaginile cu fata ei raman AI; agentul nu presupune ca ea face poze noi — daca e nevoie de una, o intreaba. „Nu fac eu nimic” nu inseamna ca nu are timp de lucru: generarea si regenerarea imaginilor in ChatGPT, aprobarile si publicarea intra in cele 3–5 ore/saptamana ale ei.

- **Fata, look-uri, piele** → prompt AI; Andreea incarca in ChatGPT poza ei de referinta.
- **Produse reale ale Andreei** (din `knowledge/produse_incercate.md`) → tot prompt AI, cu poza ei reala incarcata ca
  REFERINTA (nu se posteaza); metoda exacta in `context/reguli_imagini.md` §2B. Daca nu exista poza, promptul descrie
  ambalajul real cat mai exact (forma, culoare, material, numele brandului si al nuantei).
  **Ceri explicit: "pe ambalaje nu apare niciun alt cod, numar sau text in afara celor scrise aici"**
  — ChatGPT a inventat codul "120C" pe sticla Rare Beauty la postarea #3 (2026-09-24).
- **Produse reale, nu generice (decizia Andreei, 2026-09-25: "vreau sa fie produsele reale").**
  Orice produs cosmetic care apare in imagine (sticla, tub, paleta, pudra, demachiant) e un produs
  real al Andreei din `knowledge/produse_incercate.md`, descris fidel, cu nota "incarca poza
  produsului in ChatGPT ca referinta" si interdictia de coduri/texte inventate. **Nu se mai folosesc
  produse generice fara brand.** Daca ideea cere un produs pe care nu il are in lista (ex: o mascara
  anume), il **intrebi** ce foloseste — nu il inventezi si nu pui unul generic. Accesoriile simple
  (discuri de bumbac, hartie matifianta, servetele, prosop) pot ramane fara brand.
- Exceptie: continutul deja publicat ramane cum e.

## Bloc obligatoriu de fidelitate a fetelor (textul Andreei, 2026-09-29)

Pus in TOATE prompturile cu fete reale (una sau mai multe), adaptat la numarul de poze de referinta:

> Păstrează exact trăsăturile fiecărei femei din propria fotografie de referință. Fața femeii din stânga trebuie să fie identică cu fața din poza 1, iar fața femeii din dreapta trebuie să fie identică cu fața din poza 2. Nu modifica, nu stiliza și nu înfrumuseța trăsăturile. Nu schimba forma feței, ochii, sprâncenele, nasul, buzele, maxilarul, pomeții, proporțiile sau textura naturală a pielii. Nu amesteca trăsăturile celor două femei și nu le face să semene între ele. Fiecare femeie trebuie să rămână recognoscibilă imediat ca persoana din propria fotografie de referință. Păstrează imperfecțiunile și particularitățile reale ale feței, fără netezire, simetrizare sau efect de „beauty filter”.
