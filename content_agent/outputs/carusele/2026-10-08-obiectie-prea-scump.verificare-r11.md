# Verificare R11 — carusel „prea scump” (verificator, 11.10, pas 1 din 4)

Citite integral: `2026-10-08-obiectie-prea-scump.md`, `...PACHET-GENERARE.md`, `verificare.md`, `CLAUDE.md`, `prompts/instagram_carousel_prompt.md`, `tone_of_voice.md`, `reguli_imagini.md`, `brief` (istoric), `log.md`, `haine_folosite.md`, `preferinte.md` (DELEGARE 11.10), `produse_incercate.md`, `brand.md`; pozele reale ale produselor (Rare, Terre de Mars, MUP, Estée, YSL) văzute pentru prompturi.
Limita de cuvinte pe slide e ANULATĂ (Andreea, 11.10) și nu e verificată.

## VERDICT: RESPINS

### Puncte picate (citat exact + regulă)

**P1. Numărători vechi rămase (cerut explicit).** Limita e anulată, dar în `...obiectie-prea-scump.md` au rămas:
- r. 9: „**Cuvinte pe imagine (numărate din nou în R10 …): copertă 23, slide 2 = 29, 3 = 24, 4 = 29, 5 = 30, 6 = 30, 7 = 28, 8 = 20.**”
- r. 59: „**23 de cuvinte.**” (copertă)
- cifrele în paranteză după fiecare text de pe imagine: r. 59, 68 („(6)… (9)… (14)… (≤30)”), 78, 88, 98, 108 („(17) (limita)”), 119, 130
- r. 177-188: tot tabelul „**Numărători runda 10**” (Slide / Calcul / Cuvinte)
- r. 208: „toate slide-urile ≤ 30 cuvinte”
- r. 25 din registru nu e afectat. `PACHET-GENERARE.md`: curat (fără numărători).
Regulă: `verificare.md` §3b „Lungime (2026-10-11, Andreea): NU mai există limita de cuvinte”; cerința ta „numărători vechi nu au rămas”.

**P2. Instrucțiunea de culoare terracotta nu se potrivește cu textul de pe slide (4 din 5 slide-uri-produs), în ambele fișiere** (rândurile de prompt din .md r. 66, 76, 86, 96 și PACHET r. 59, 75, 91, 107). ChatGPT va primi o frază-țintă care nu există:
- Slide 2: text „…iar asta e motivul pentru care îl recumpăr.” vs. instrucțiune „doar "deci îl recumpăr." în terracotta”
- Slide 3: text „De-asta îl recumpăr.” vs. „doar "așa că îl recumpăr." în terracotta”
- Slide 4: text „…așa că îl recumpăr.” vs. „doar "deci îl recumpăr." în terracotta”
- Slide 5: text „…deci l-aș recumpăra.” vs. „doar "deci îl recumpăr." în terracotta”
(Slide 6 se potrivește.) Regulă: `verificare.md` §3b „Coerență” + §Imagini „text exact”; `reguli_imagini.md` §3 (numele/textele trebuie exacte).

**P3. Notele din .md contrazic textele reale de pe slide-uri (documentația nu mai descrie ce se generează).**
- r. 69 (slide 2): „**cuvântul „finisul” leagă „gras” de produs, nu de ten**” și „Pe față = complement al echipei” — în textul de pe imagine nu apare nici „finisul”, nici „Pe față” (textul e „Atunci pe piele arată luminos, dar nu pare gras…”). Deci ambiguitatea „gras = ten sau produs?” (plângerea Andreei) NU e rezolvată în text, deși fișierul spune că da; apare în plus „tenul meu gras” pe slide 3 (alt sens al lui „gras”).
- r. 198, 200 (Test argument): citează „Pe față, finisul e luminos, dar nu pare gras”, „Pe față, cu el nu apare sebum”, „Pe piele nu observ un rezultat vizibil, ci mirosul și spuma fină”, „așa că îl recumpăr” la Rare — nimic din astea nu e textul curent. Testul nu probează textul real.
- r. 59: „cu complementul „pe față”” — pe imagine scrie „pe piele”.
- r. 169, 216-217 (rezerve): trimit la „finisul”, „pentru zilele reci” — absente din text.
Regulă: `verificare.md` §3b „Coerență: fără contradicții… (slide, caption, TikTok, alt text)” + §6 „Argumentul se ține”; `instagram_carousel_prompt.md` „Test argument” (trebuie făcut pe textul final).

**P4. Preț pe imagine: „350 lei” (slide 2, titlu + alt text) — conflict de reguli/surse.**
- `knowledge/produse_incercate.md` r. 225 (aceeași intrare care dă prețul): „**pe imagine nu apare suma (nu s-a cerut)**”.
- `context/brand.md` r. 42: „nu ai CTA de cumpărare, oferte sau **prețuri în conținut**”.
- Brief (istoric, dar în ultima versiune de lucru): „Nu se folosesc: nicio sumă”, „De evitat: orice sumă în lei”.
- Echipa a introdus suma la R10 („singurul preț cunoscut”) — afirmație falsă: `produse_incercate.md` r. 131-138 are în listele ei Rare Beauty fond 215 lei, Estée concealer 183 lei, MUP concealer 120 lei (nesigure/„de confirmat”, nu „plătite” confirmat). Un singur preț pe un singur slide din trei scumpe = incoerent pentru cititor (§3b Coerență).
Nu am găsit nicio cerere a Andreei de a afișa prețul. Ordinea de prioritate nu rezolvă (profilul nu are regulă pe prețuri, Andreea n-a cerut). **BLOCANT — CONFLICT REGULI: „350 lei” pe imagine/alt text (decizie echipă R10) vs. brand.md r. 42 + nota din produse_incercate.md r. 225 + brief „nicio sumă”; orchestratorul oprește etapa; decide Andreea (recomandare: fără sumă pe imagine, „din cele scumpe” ca la slide 3-4).**

**P5. Retenție (§3) — două sub-puncte nerespectate.**
- „întrebarea pentru comentarii apare și pe coperta sau pe slide-ul 2”: .md r. 59: „„Ce machiaj ai recumpărat de mai multe ori?” rămâne DOAR pe slide 8.” (pe copertă e doar banda „Întrebările mele…”, nu întrebarea pentru comentarii).
- „slide-ul 2 dă… un motiv de swipe”: slide 2 se termină doar cu „→” (navigare, nu motiv). Teaser real există abia la slide 4.
Regulă: `verificare.md` §3 „Retentie (2026-09-24)”; `instagram_carousel_prompt.md` „Retenție”. Nu e anulată de nicio decizie citată.

**P6. Persoana I fără sursă / extinsă peste sursă.**
- Slide 2 „Îl folosesc ocazional…” — „ocazional” = frecvență pe care Andreea n-a declarat-o (sursa 29.09: „l-aș folosi când vreau ca machiajul să arate mai sofisticat”, condițional; fișierul însuși: „nu e o frecvență declarată”). Slide 6 refuză explicit să inventeze frecvență („nu se inventează”), slide 2 o inventează → inconsecvent și la limita „nicio experiență nouă atribuită ei” (preferinte.md DELEGARE). Marcat „DECIS DE ECHIPA”, dar tot cade sub limita delegării. Recomandare: cuvintele ei („îl folosesc când vreau ca machiajul să arate mai sofisticat”), fără „ocazional”.
- Slide 6 „îmi plac **doar** mirosul și spuma” — „doar” e adăugat; sursa mai are „consistență cremoasă… deloc lipicioasă”. Risc mic, de scos „doar” sau de înlocuit cu „mai ales”.
Regulă: `verificare.md` §1 (sursă pentru fraza la persoana I; fapt/experiență neinventată).

### Observații fără respingere (de știut)
- Hook și ultimul slide: hook promite „două întrebări”, ultimul slide e altă întrebare (recumpărare) + „Am observat toate astea…” („astea” se leagă doar prin context). Acceptabil prin firul coperta+slide 7; de verificat de corector.
- Slide 7 stânga „prețul spune doar cât costă” = formulare generală, nu „pentru mine”; dreapta e personală. Acceptabil (nu atac, nu certitudine despre rezultat).
- Legăturile „deci/de-asta îl recumpăr” sunt interpretare a echipei, marcate DECIS DE ECHIPA (delegat 11.10) — OK după preferinte.md; slide 4 (nu mereu → recumpăr) rămâne cea mai slabă (recunoscut în fișier).
- Meta-adnotarea din paranteze de la caption IG (r. 139) trebuie scoasă la copy-paste.
- Citirea imaginilor-referință: prompturile se potrivesc cu pozele (Rare: corp bej-gri, capac crem; Estée: capac auriu, text vertical; MUP: logo + PROFESSIONAL SERIES 30ml; YSL: interior negru-auriu; Terre de Mars: tub alb capac negru). Slide 6 „culcat… văzut de sus” corespunde pozei (tub în diagonală, capacul jos).

## Reguli verificate (✓ / ✗)

**§1 Adevăr**
1. Experiențe/păreri/rezultate în knowledge sau marcate: ✗ (P6 „ocazional”; restul ✓ cu sursă sau DECIS DE ECHIPA)
2. Aprobare notată în preferinte.md: ✓ (DELEGARE 11.10 notată)
3. [PAREREA MEA]/[DE APROBAT] unde lipsește: ✓ (înlocuit cu DECIS DE ECHIPA, per delegare)
4. Fără statistici/cifre false: ✗ („350 lei = singurul preț cunoscut” e fals, vezi P4)
5. Expertiza = ce a testat: ✓
6. Păreri ca ale ei: ✓ (cu nota de la slide 7)
7. Sursă pentru fiecare frază la persoana I: ✓ lista există (r. 166-175), dar cu erori (P3, P6)

**§2 Text**
8. Hook o propoziție, tip diferit de ultimele 2 din log (07.10 Specific, 06.10 Contraintuitiv): ✓ („Înainte să faci X”)
9. Un singur mesaj: ✓
10. Haine/idee nerepetate: ✓ (corai-somon nou în registru; idee nouă)
11. Hook = situație reală, hook și ultimul rând: ✓ (cu observația de mai sus)
12. Rolul postării (o singură acțiune): ✓ (comentariul)
13. Încredere (dovadă): ✓ produse ale ei, fără PR
14. Îndoiala din brief („e prea scump?”) cu fapt real: ✓
15. Conținut educațional (Problemă→Cauză→Pas→Limită): ✓ (limita = „pe tenul meu gras, deshidratat”)
16. Alegerea hook-ului: ✓
17. Produse și PR (nume exacte, „cu banii mei” doar la cumpărate): ✓ (Terre de Mars fără „cumpărat”)
18. Ziua 3 (final fără presiune, rezultat concret): ✓
19. Funcția de încredere: ✓
20. Valori (poziție, nu atac): ✓
21. Dovadă (fără poze false): ✓ (nu se afirmă ilustrații ca rezultat; fără „ilustrație AI”)
22. Culise: nu se aplică
23. Hook: insight emoțional neinventat, tip Transformare nefolosit: ✓
24. Caption IG o propoziție, fără liste de produse, max 5 hashtag-uri: ✓ (5 hashtag-uri, 1 emoji)
25. Max 5 hashtag-uri și 2-3 emoji: ✓
26. Fără clișee/ton reclamă: ✓
27. Diacritice corecte (ș/ț cu virgulă): ✓ (0 sedile în ambele fișiere)
28. Nu doar pentru algoritm: ✓

**§3 Carusel**
29. Firul (coperta anunță, același cuvânt, rezumat cu titlu, întrebarea finală exactă): ✓ („două întrebări”; slide 7 rezumat; final „Ce machiaj ai recumpărat…”) — notă: „recumpăr” la slide 5/6 e condițional
30. Retenție: ✗ (P5)
31. Fiecare slide cu imagine reală: ✓
32. Re-hook la mijloc + ultimul slide = pas: ✓ (slide 4 → 5; „Scrie-mi în comentarii.”)
33. Compoziții diferite, minimum un greșit vs corect: ✓ (slide 7 split)
34. Obiecte-subiect cu forme diferite: ✓
35. Prompt: o singură imagine/4:5/realism/„nu schimba trăsăturile”: ✓

**§3b Text înainte de imagini**
36. Flux: ✓ (la nivel de text final; cu P3 la documentare)
37. Hook susținut de restul: ✓
38. Coerență (slide/caption/TikTok/alt text/cifre): ✗ (P2, P3, P4)
39. Verificabil (fără absolute): ✓ („la mine”, „pe tenul meu”)
40. CTA clar la ultimul slide: ✓
41. Argumentul se ține (fraze întregi, fără sensuri duble): ✗ („gras” rămâne dublu: P3)
42. Lungime (limită anulată, text lizibil): ✓ — nimic de verificat; lizibilitatea pe telefon se vede la imagini

**§4 Poza/portret (aplicat pe slide 1 și 8)**
43. 4:5; textura pielii; haina; machiaj discret fără eyeliner: ✓
44. Produse reale, prompt complet ChatGPT, fără [POZA MEA]: ✓
45. Interdicție cod/text pe ambalaj: ✓ (slide 2-6; „1N”, „2 NBW” interzise explicit)

**§5 Reel/Stories:** nu se aplică.

**§5b TikTok**
46. Titlu = hook (53 caractere ✓ numărat), caption 1-2 propoziții, 3-5 hashtag-uri (4), melodie reală „Pink + White” – Frank Ocean (+ alternativă), marcată DECIS DE ECHIPA (delegat 11.10, în loc de [DE APROBAT]): ✓

**§5b-IG**
47. Prima frază cu cuvinte-cheie reale (fond, concealer, cushion; mărci în hashtag-uri): ✓
48. Fraza de trimitere (nu e obligatorie la caption de o frază): ✓ / nu se aplică
49. Alt text pentru fiecare imagine: ✓ (8)
50. Niciun comentariu fixat: ✓ („NU”)
51. Coperta cu fața ei: ✓ (recomandare)

**§5d** Dacă lipsește „Verifică după postare că descrierea a apărut pe fiecare platformă”: ✗ minor — nu apare în fișierul caruselului (de adăugat la livrare; nu pică conținutul).

**§6 Plan și evidență**
52. Citirea orchestratorului ca om nou: se aplică orchestratorului (neevaluat aici)
53. Corector-logică CLAR: în așteptare (pasul 2)
54. Verificator-fapte CORECT: în așteptare (pasul 3)
55. Verificator-imagini: nu se aplică încă (imagini negenerate)
56. Verificatorul independent înainte de Andreea: ✓ (acest raport)
57. Ideea din plan_continut / dată de Andreea: ✓
58. Salvat, rând în log (Status draft), item marcat: ✓ rând în log; status în log e „RUNDA 9”, de actualizat la R11 (de făcut de orchestrator)
59. Reverificare drafturi la schimbare regulă: ✓ (aceasta)

**Imagini generate / prompturi (reguli_imagini.md)**
60. §2B metoda standard (Păstrează EXACT… Schimbă DOAR fundalul, un slide = o conversație nouă): ✓
61. §2C aceeași suprafață slide 2-7 (lemn de tei foarte deschis): ✓
62. §3 nume mari exacte; scris mic separat: ✓ (MUP „MAKE-UP…” notat pentru Andreea)
63. §4 fără propunere de poză reală ca rezervă: ✓
64. §6 fără Canva / „ilustrație AI” / variante: ✓
65. Prompt scris din poza încărcată: ✓ (comparat cu pozele)
66. Text de pe imagine exact vs. instrucțiune de culoare: ✗ (P2)
67. Comparația imagini generate vs poze reale (§5): nu se aplică (nu există imagini)

## De reparat înainte de pasul 2 (corector-logică)
1. Șterge toate numărătorile de cuvinte (P1).
2. Aliniază instrucțiunile terracotta cu textul exact, în .md și PACHET (P2).
3. Refă notele „Surse” și „Test argument” pe textul curent; decide dacă „gras” se dezambiguizează în text (P3).
4. Preț: scoate „350 lei” din imagine/alt text sau lasă decizia Andreei (BLOCANT P4).
5. Adaugă întrebarea pentru comentarii pe copertă sau slide 2 + motiv de swipe pe slide 2 (P5).
6. Scoate „ocazional” (și „doar” de la slide 6) sau păstrează cuvintele ei exacte (P6).
