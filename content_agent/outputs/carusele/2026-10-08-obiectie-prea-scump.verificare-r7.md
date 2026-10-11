# Verificare R7 — carusel „E prea scump pentru ce face?” (2026-10-08, 8 slide-uri, runda 6)

Verificat de la zero contra `verificare.md`, `CLAUDE.md`, `tone_of_voice.md` („Caption IG”), profilului, `produse_incercate.md`, `reguli_imagini.md` și brief-ului. Am recitit cele 5 poze de produs (YSL deschis-curat, Rare Beauty din glow-produse-01, Estée, MUP, Terre de Mars din baie-produse-corp) și am comparat descrierile din prompturi cu ele. Nu sunt imagini generate încă, deci nu e comparație §5.

## VERDICT: RESPINS (2 puncte noi, mici, reparabile cu o linie fiecare; cele 6 puncte vechi sunt rezolvate). Nimic BLOCANT.

## Punctele din R6

| # | Punct R6 | Stare | Observație |
|---|---|---|---|
| 1 | Lipsea slide „greșit vs corect” | **REZOLVAT** | Slide 7: „Prețul spune: cât costă.” vs „Eu mă uit la: cât îl folosesc și ce observ.”, split vertical; derogarea scoasă. (Vezi punctul nou N1 despre titlul rezumatului.) |
| 2 | Brief neîndeplinit: niciun „nu recumpăr”, ierarhie după preț | **REZOLVAT** | Slide 6 Terre de Mars: „Verdict: nu neapărat îl recumpăr.”; sursa `produse_incercate.md` r. 25 („Nu neaparat — il tine mai mult pt experienta senzoriala”); fără „cumpărat”, fără preț. Rămâne observația O1. |
| 3 | Prima frază din caption fără cuvinte-cheie reale | **REZOLVAT** | „Fond de ten, concealer, cushion, scump sau accesibil: nu prețul decide dacă recumpăr un machiaj…” — cuvinte-cheie reale, obiect clar („un machiaj”), o singură frază, 5 hashtag-uri, 1 emoji. Caption TikTok: 2 propoziții, 4 hashtag-uri. |
| 4 | Prompt YSL descria capacul roz din altă poză | **REZOLVAT** | Slide 2 descrie acum ce se vede în `ysl-skin-affair-cushion-deschis-curat.webp` (baza aurie, capac negru cu pufuleț și bandă cu logo auriu, oglinda cu ramă aurie, cushion-ul bej-auriu în inel negru) + „nimic roz”. Rare/Estée/MUP corespund pozelor (Rare: sticlă mată bej-gri, capac crem, „Rare Beauty” pe verticală, doar sticla din stânga; Estée: capac auriu-șampanie, „ESTĒE LAUDER / Double Wear / Stay-in-Place Concealer / Correcteur anti-cernes”; MUP: pompă închisă, „LIQUID WATER PROOF FOUNDATION”, „PROFESSIONAL SERIES”, „30ml”). Fără „1N” și „2 NBW” în text. Rămâne observația O2 (formă). |
| 5 | Hook atribuit greșit | **REZOLVAT** | „Propus de executant și ales de director (aviz R6: H1 confirmat)”; 6 variante; tip „Înainte să faci X” diferit de ultimele 2 din log (06.10 Contraintuitiv, 07.10 Specific); titlu TikTok 53 caractere = hook. |
| 6 | Limita de ten pe imagine / „la mine” | **REZOLVAT** | „la mine” pe slide 2, 3, 4, 5; limita „Ce observ e valabil la mine: ten gras, deshidratat.” pe slide 8; „La ce n-am încercat deloc…” scos. |

## Puncte noi picate

**N1. Firul „două întrebări” nu ajunge pe slide-ul rezumat; nota de sus afirmă altceva** (`verificare.md` §3 Firul: „acelasi cuvant pe tot setul; rezumatul are titlu”).
Citat (nota de sus): „Cuvinte-fir: **„două întrebări”** (copertă, slide 7)”. Textul real de pe slide 7: „Prețul spune:” / „cât costă.” / „Eu mă uit la:” / „cât îl folosesc și ce observ.” / „Apoi decid dacă îl recumpăr.” — sintagma „două întrebări” nu apare. Ea apare doar pe copertă; slide 7 (rezumatul) nu are titlu care s-o reia, iar slide 8 nu o reia. Cititoarea nu vede închiderea promisiunii de pe copertă în cuvintele ei. Fie slide 7 reia „două întrebări” (ex. în rândul din dreapta sau în titlu), fie se corectează nota și se justifică pe ce se bazează firul. Repararea nu schimbă numărul de cuvinte peste ~25.

**N2. Prompt slide 6 (Terre de Mars) se contrazice în poziție** (`reguli_imagini.md` §2B: „aceleași … poziții”; descrierea trebuie să fie din poza încărcată).
Citat: „COMPOZIȚIE: tub alb în picioare, de sus, ușor oblic (ca în poză)” și, în prompt, „așază tubul, singur, în picioare, pe un blat”. În `2026-09-30-baie-produse-corp.jpg` tubul stă culcat pe blat, văzut de sus, cu capacul negru în jos în cadru. „În picioare” (vertical, frontal) ≠ „de sus, ușor oblic, ca în poză”; ChatGPT poate ieși cu tubul în picioare, frontal, sau culcat — nesigur. Se alege o singură poziție, una care corespunde pozei („culcat pe blat, văzut de sus, capacul în jos, ca în poză”). Același tip de tensiune, mai mică, la slide 5: în poză flaconul e ținut în mână, iar promptul cere „în picioare, frontal… (ca în poză)”; e acceptabil fiindcă mâna se scoate explicit, dar „ca în poză” nu e exact.

## Observații (nu pică singure)

- **O1. Asimetrie rămasă:** cele 3 produse „scump” nu au nicio problemă, singura problemă (sebum la căldură) e la singurul „accesibil” (slide 5); Terre de Mars (slide 6) nu poartă eticheta scump/accesibil, deci nu rupe tiparul. Directorul a acceptat riscul („ieftin = sebum”) în aviz R6; corectorul/directorul confirmă că slide 7 îl compensează suficient. Nu inventează fapte, e „poziție, nu atac” (la mine, la căldură).
- **O2. Lungimea prompturilor de produs:** ~190-260 de cuvinte față de modelul scurt din §2B (~110). §6 interzice doar variantele de ~600 de cuvinte cu liste de produse; nu pică, dar e abatere de la model.
- **O3. Slide 6 vs coperta:** coperta promite „Cu exemple din machiajul meu.”, iar slide 6 e gel de duș (titlul spune „gel de duș”, deci onest). Corectorul decide dacă se înțelege.
- **O4. Slide 6, „Cât îl folosesc? Cu plăcere.”** răspunde la atitudine, nu la frecvență (ca la celelalte). Sursa există (r. 25); e chestiune de logică, pentru corector.
- **O5. Slide 7 e un blat gol** cu text (regula „imagine reală pe fiecare slide, nu iconiță pe fundal plat”): e scenă fotografică, nu iconiță, deci ok, dar e cel mai „gol” slide; de urmărit la generare.
- **O6. Formă:** Rare Beauty (3) și MUP (5) sunt două flacoane înalte cu pompă, Estée (4) și Terre (6) două tuburi; neconsecutive, deci ok (regula „forme diferite” e satisfăcută prin culoare/poziție).
- **O7. Evidență:** rândul din `log.md` și registrul `haine_folosite.md` spun încă „draft, runda 4” pentru 08.10; de actualizat la „runda 6, 8 slide-uri” (nu pică conținutul).
- **O8. Aviz R6** a fost dat pe versiunea cu 6 slide-uri; versiunea cu 8 slide-uri (slide 6 Terre, slide 7 contrast) are nevoie de aviz nou și de logică/fapte noi (cum spune și fișierul).

## Ce a trecut (verificat)

Fără prețuri/sume; fără PR/contact PR/„cu banii mei”/„primit”; platforme doar TikTok + IG feed; fără comentariu fixat, Canva, Story, „ilustrație AI”. Caption IG o singură frază, 5 hashtag-uri, 1 emoji; caption TikTok 2 propoziții, melodie reală marcată `[DE APROBAT]`. Alt text pentru toate cele 8 imagini. Hook de o propoziție, 8 cuvinte. Retenție: slide 2 util singur cu motiv de swipe; întrebarea pentru comentarii pe copertă (banda) și slide 8; re-hook real (slide 4 „Urmează o problemă →” livrat pe slide 5; slide 5 „Urmează unul diferit →” livrat pe slide 6); ultimul slide are o singură acțiune. Numărători de cuvinte refăcute și corecte: 21 / 25 / 24 / 25 / 24 / 25 / 19 / 20. Prompturi: 4:5, „o singură imagine, nu colaj”, fidelitate față pe 1 și 8 (doar față și păr), interdicția codurilor/textelor pe ambalaje, aceeași suprafață (tei foarte deschis) pe 2-7, diacritice cu virguliță. Haina corai-somon (bumbac, mâneci bufante) apare în registru doar la acest carusel. Poziție, nu atac: ok; limita de ten pe imagine: ok.

## Fraze la persoana I și sursa lor

| Fraza | Sursă | Stare |
|---|---|---|
| „Îl recumpăr” (YSL, Rare Beauty, Estée) | Andreea 02.10, `produse_incercate.md` r. 380 | sursă |
| „Îl recumpăr” (MUP) | r. 66 („L-ar recumpăra”, 25.09) | **[DE APROBAT]** (formulat ferm) |
| „Nu neapărat îl recumpăr”; „Cu plăcere”; „nu un rezultat vizibil, ci experiența senzorială” (Terre de Mars) | r. 25, cuvintele ei | sursă; slide-ul ca atare **[DE APROBAT]** (decizia echipei) |
| „Ocazional”; „pentru ocazii”; „îl recumpăr, pentru ocazii” (YSL) | 29.09 („l-aș folosi când vreau ca machiajul să arate mai sofisticat”); legătura = interpretare | **[DE APROBAT]** (marcat în fișier) |
| „Luminos, nu gras, la mine” (YSL) | 29.09 | sursă |
| „Alternez cu alt fond” (Rare) | 02.10, r. 383 | sursă |
| „La mine: nu crapă, e hidratant” (Rare) | 02.10, r. 380; repartizarea Rare/Estée e adaptare | **[DE APROBAT]** (marcat) |
| „Nu mereu” (Estée) | 02.10, r. 383 | sursă |
| „La mine, nu am sebum” (Estée) | r. 380; repartizare | **[DE APROBAT]** (marcat) |
| „Îl recumpăr, deși nu mereu” (Estée) | legătura verdict-frecvență | **[DE APROBAT]** (marcat) |
| „Alternez cu Rare Beauty” (MUP) | 02.10, r. 383 | sursă |
| „La mine, la căldură apare sebum” (MUP; „aproximativ jumătate de zi” în alt text) | 25.09, r. 66 | sursă |
| „Accesibil” (MUP) | 30.09 (comparativ, fără prețuri) | sursă |
| „Scump” pe slide 2-4 | r. 380 („Makeup scump pe care îl recumpără”) + premisa 02.10 | sursă (fără preț) |
| „Prețul spune: cât costă. / Eu mă uit la… / Apoi decid dacă îl recumpăr.”; caption-uri; hook | teza echipei | **[DE APROBAT]** (marcat) |
| „Cu exemple din machiajul meu”; „Ce machiaj ai recumpărat de mai multe ori?”; „Scrie-mi în comentarii”; „Ce observ e valabil la mine: ten gras, deshidratat.”; melodia; haina | propuneri echipă / `analiza_ten.md` pentru ten | **[DE APROBAT]** (marcate; tenul are sursă) |

Nicio frază la persoana I nemarcată fără sursă.

Verificare: ❌ nu toate punctele (N1, N2). După reparație: re-verificare scurtă (R8), apoi corector-logică, `verificator-fapte` și aviz director pe versiunea de 8 slide-uri; după generare, `verificator-imagini` compară cu pozele reale (§5, două trepte).

După publicare: verifică dacă descrierea a apărut și pe TikTok, și pe Instagram.
