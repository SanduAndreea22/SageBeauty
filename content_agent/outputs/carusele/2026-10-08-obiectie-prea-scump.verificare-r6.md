# Verificare R6 — carusel „E prea scump pentru ce face?” (2026-10-08)

Verificat de la zero, pe regulile din 06.10: `verificare.md`, `CLAUDE.md`, `tone_of_voice.md` („Caption IG”), profilul, `produse_incercate.md`, `reguli_imagini.md`, brief `2026-10-02-obiectie-prea-scump.md`. Am comparat și descrierile din prompturi cu cele 4 poze de produs încărcate (nu sunt imagini generate încă, deci nu e comparație de imagini §5).

## VERDICT: RESPINS (6 puncte picate, toate reparabile; nu e BLOCANT)

Nu e nimic BLOCANT: niciun fapt de produs inventat, niciun conflict de reguli pe care ordinea de prioritate să nu-l rezolve. Punctele 1 și 2 cer o decizie a directorului/Andreei dacă executantul nu le repară.

## Puncte picate

1. **Lipsește slide-ul „greșit vs corect”** (`verificare.md` §3: „minimum un slide gresit vs corect”; `instagram_carousel_prompt.md`, structura pct. 3).
   Citat: „DEROGARE DE APROBAT DE DIRECTOR — fără slide «greșit vs corect»”.
   Derogarea nu o poate acorda executantul și nu e notată ca aprobată în `preferinte.md`. Nu e conflict real de reguli: contrastul poate fi „prețul” vs „cât folosesc / ce observ”, fără împărțire pe produse scump/ieftin. Până nu aprobă directorul sau Andreea, rămâne picat.

2. **Brief neîndeplinit: nu apare nimic „nu recumpăr”, iar setul sugerează ierarhie după preț.**
   - Brief, „Unghi”: „exemple de «ador» … și un exemplu de «nu neapărat recumpăr» (Terre de Mars), ca să nu pară că scuză prețul”.
   - Brief, „Funcția de încredere”: „spune deschis ce nu recumpără”. Brief, „Îndoiala”: „ador ≠ «merită orice»”. Brief, „De evitat”: „ierarhie după preț”.
   - Conținut: „Renunț explicit la exemplul «nu» și nu inventez unul” și „(B) … exclusă (nicio sursă)”. Afirmația „nicio sursă” e greșită: `produse_incercate.md` r. 25 are Terre de Mars, „Nu neaparat — il tine mai mult pt experienta senzoriala”. Fiind din GoodieBox, nu se spune „cumpărat”.
   - Rezultat: 4 din 4 sunt „îl recumpăr”. Cele 3 scumpe (slide 2-4) n-au nicio problemă, iar singura problemă („La căldură apare sebumul”) e la singurul „accesibil” (slide 5). Cititoarea poate înțelege „scump = fără probleme, accesibil = sebum”. Conținutul recunoaște singur: „Teza e afirmată, nu demonstrată”.
   - Cum se repară: folosește faptul real (Terre de Mars) sau o decizie explicită a directorului, notată. Dacă rămâne varianta actuală, directorul trebuie să o aprobe expres.

3. **Prima frază din caption IG fără cuvinte-cheie reale** (`verificare.md` §5b-IG; prompt carusel „Prima fraza din caption”: ten gras / produsele ei).
   Citat: „Prima frază din caption: … (cuvinte-cheie: preț, recumpăr; «scump»/«accesibil» sunt pe imagini)”.
   Caption-ul „Prețul nu-mi spune dacă recumpăr; mă uit la cât îl folosesc și la ce observ 🤍” nu are niciun produs, nicio marcă și nici „ten gras”. „dacă recumpăr” fără obiect e și neclar (același text în caption-ul TikTok).

4. **Promptul slide 2 (YSL) descrie ce nu e în poza încărcată** (`reguli_imagini.md` §2B: „Promptul se scrie din poza încărcată”).
   Citat: „capac exterior roz matlasat cu logo auriu, întors în sus, cu oglindă rotundă pe interior”.
   În `ysl-skin-affair-cushion-deschis-curat.webp` se văd oglinda cu ramă aurie, baza aurie, capacul negru cu pufuleț și logo YSL auriu. Capacul exterior roz matlasat NU se vede; vine din altă poză (`ysl-skin-affair-cushion-capac.jpg`, `produse_incercate.md` r. 225-237). Prompt scris din altă poză decât cea încărcată, cu risc de roz în interior (propriul „nimic roz înăuntru” se contrazice). La celelalte 3 produse descrierea corespunde pozelor (Rare Beauty: sticlă mată cu pompă crem-bej și „Rare Beauty” pe verticală; Estée: capac auriu-șampanie, „ESTĒE LAUDER”, „Double Wear”; MUP: pompă neagră, „LIQUID WATER PROOF FOUNDATION”, „PROFESSIONAL SERIES”, „30ml”).
   Formă: §2B cere prompt scurt („Păstrează EXACT … Schimbă DOAR fundalul”). Cele 4 prompturi de produs sunt blocuri de ~250 de cuvinte care schimbă și unghiul (45°, frontal, flat lay de sus, lateral) față de poza de referință. Nu e interzis explicit sub 600 de cuvinte, dar se abate de la modelul din §2B.

5. **Hook: alegerea e atribuită greșit** (`CLAUDE.md`: „executantul propune minimum 5 variante, directorul o alege”).
   Citat: „H1 … **Alegerea mea / decizia orchestratorului.**”.
   Propunerile sunt 6, deci cerința minimă e îndeplinită. Alegerea nu aparține executantului sau orchestratorului: se scrie „propus: H1; alege directorul”. Tipul (Înainte să faci X) diferă de ultimele 2 din log (Specific 07.10, Contraintuitiv 06.10): OK. Titlul TikTok are 53 de caractere, corect.

6. **Limita de ten nu e vizibilă pe imagini; observațiile nu sunt formulate ca ale ei.**
   Brief: „Limita: … pe alt ten poate fi altfel (ea: ten gras, deshidratat)”. `tone_of_voice.md`: „la mine / pe ten gras” când rezultatul depinde de ten.
   Conținut: limita de ten e „doar în alt text”, deși însuși conținutul spune că ar încăpea pe slide 6 (~4 cuvinte). „Nu crapă, e hidratant” (slide 3) și „Luminos, nu gras” (slide 2) sunt scrise ca fapt, fără „la mine”; sursa (r. 380) spune „la ea, pe ten gras/deshidratat”. Repară: „la mine” pe slide 3 și limita de ten pe imagine.

## Observații (nu pică singure)

- Coperta are 2 propoziții plus banda: „Înainte să zici «prea scump», pune-ți două întrebări.” + „Apoi verdictul.” Hook-ul în sine e o singură propoziție; verifică la aviz dacă „Apoi verdictul.” rămâne.
- „Verdict: îl recumpăr.” apare identic pe slide 2, 3 și 4: firul e clar, dar corectorul de logică trebuie să confirme că „fiecare punct spune ceva nou”.
- Rare Beauty (slide 3) și MUP (slide 5) sunt două flacoane înalte cu pompă. Regula „forme diferite” e satisfăcută prin culoare și compoziție, dar forma e apropiată.
- Brief 5 slide-uri vs 6 în conținut: nota spune „MUP adăugat la cererea Andreei”. Nu am găsit sursa acestei cereri în fișierele citite, o verifică directorul.
- Textul de pe slide 5 are 30 de cuvinte și limita „o treime din imagine” e strânsă. Verifică la generare.

## Ce a trecut

Fără prețuri/sume, fără PR/contact PR, fără „cu banii mei”, fără Terre de Mars / toner / Tatcha în text; fără ierarhie declarată; platforme doar TikTok + IG feed; fără comentariu fixat, Canva sau Story. Caption IG = o singură frază, 5 hashtag-uri, 1 emoji, fără liste de produse. TikTok: titlu = hook, caption 2 propoziții, 4 hashtag-uri, melodie reală marcată `[DE APROBAT]`. Alt text pentru toate 6 imaginile. Haina corai-somon nu e în `haine_folosite.md` înainte de acest carusel și e înregistrată. Re-hook real (slide 4 → slide 5), slide 2 util singur cu motiv de swipe, întrebarea de final pe coperta (banda) și slide 6, ultimul slide cu o singură acțiune. 4:5, „o singură imagine”, bloc de fidelitate și realism pe slide 1 și 6, interdicția codurilor/textelor inventate pe ambalaje (fără „1N”, „2 NBW”). Numărătorile de cuvinte (17/29/21/28/30/26) verificate: corecte. „Poziție, nu atac”: ok. Ton, diacritice: ok. Nu e „doar pentru algoritm”: obiectiv de creștere/comentarii, PR doar ca obiectiv pe termen lung (nefolosit ca motiv).

## Fraze la persoana I și sursa lor

| Fraza | Sursă | Stare |
|---|---|---|
| „Verdict: îl recumpăr” (YSL, Rare Beauty, Estée) | Andreea 02.10, `produse_incercate.md` r. 380 („NORMAL”) | sursă |
| „Verdict: tot îl recumpăr” (MUP) | r. 66: „L-ar recumpăra” (25.09) | **[DE APROBAT]** (formulat ferm) |
| „Cât îl folosesc? Ocazional, când vreau machiaj sofisticat” (YSL) | 29.09: „l-aș folosi când vreau ca machiajul să arate mai sofisticat”; „ocazional” e rezumatul agentului | **[DE APROBAT]** pentru „ocazional” |
| „Ce observ? Luminos, nu gras.” (YSL) | 29.09: „luminos, dar nu pare gras” | sursă |
| „Cât îl folosesc? Alternez cu fondul MUP.” (Rare Beauty) | 02.10 (r. 383) | sursă |
| „Ce observ? Nu crapă, e hidratant.” (Rare Beauty) | 02.10 (r. 380), dat pentru Rare + Estée împreună; repartizarea e a agentului | **[DE APROBAT]** (repartizare; „la mine” lipsește, pct. 6) |
| „Cât îl folosesc? Nu mereu; mai des alte concealere.” (Estée) | 02.10 (r. 383; MAC/Rodial) | sursă |
| „Ce observ? Sebumul nu apare la mine.” (Estée) | 02.10: „nu am sebum”, adaptat | **[DE APROBAT]** |
| „Printre cele mai accesibile ale mele.” (MUP) | 30.09 (MUP și Alix Avien, fără prețuri) | sursă |
| „Cât îl folosesc? Alternez cu Rare Beauty, când vreau ceva mai lejer.” (MUP) | 02.10 + 25.09 („îl poartă doar când are nevoie de ceva mai lejer”) | sursă; combinația celor două e a agentului, de arătat la aviz |
| „Ce observ? La căldură apare sebumul.” (MUP) | 25.09 (r. 66) | sursă |
| „Scump sau accesibil, prețul nu-mi spune dacă merită.”; „Scump sau accesibil, două întrebări:”; caption „Prețul nu-mi spune dacă recumpăr; mă uit la cât îl folosesc și la ce observ” | teza directorului | **[DE APROBAT]** |
| „La ce n-am încercat deloc, nu pot spune dacă merită.” | limita din brief | **[DE APROBAT]** |
| „Pune-ți două întrebări”, „Apoi verdictul.”, „Ce ai recumpărat de mai multe ori?”, melodia | propuneri agent | **[DE APROBAT]** |
| Alt text 6: „Andreea are ten gras, deshidratat” | `analiza_ten.md` | sursă |

Nicio frază la persoana I nemarcată fără sursă. „Scump” la YSL, Rare Beauty și Estée se sprijină pe premisa ei din 02.10 („machiajul meu e în mare parte scump”), nu pe preț.

Verificare: ❌ nu toate punctele (pct. 1-6 de mai sus). După reparație: re-verificare, corector-logică, `verificator-fapte`, aviz director; după generare, `verificator-imagini` compară cu pozele reale (§5).

După publicare: verifică dacă descrierea a apărut și pe TikTok, și pe Instagram.
