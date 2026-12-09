# Audit reguli, 26.11.2026: ce blochează «postările wow» și textul exact de pus în fișiere

Cerere: `delegari/cereri/2026-11-26-auditor-reguli-implementare-propuneri.md` (cuvintele Andreei: «Vreau sa implementam sa facem postari wow», «O să iasă următoarele poze fix la fel»).
Nu s-a modificat nimic în afara acestui raport. Protocolul (`CLAUDE.md`, «Protocolul de gestionare a regulilor»): textul de mai jos e propus, se aplică doar după aprobarea ei pe textul exact (pasul 3), apoi eu verific aplicarea (pasul 5).

## VERDICT: CONFLICTE (cu BLOCANT pe 4 puncte) · VERIFICARE INCOMPLETĂ (nu dau CURAT)

Pe scurt:
- Echipa avea dreptate: tiparul vine din text scris în reguli, nu doar din execuție. Sunt 8 locuri care cer explicit același decor, aceeași lumină și un bloc de text de o treime (secțiunea A).
- Cele mai multe propuneri se pot pune în fișe și prompturi fără conflict (secțiunea B).
- 4 propuneri se bat cu reguli scrise de ea (secțiunea C, BLOCANT): produsul «element central» (07), «o treime din imagine» (GRESELI 7), etalonul vizual ca pas nou în flux, mâna + fața ei (22.10). Fără decizia ei nu pot fi aplicate.
- Locul cel mai important de schimbat e `reguli_imagini.md` §2B (șablonul de prompt) și §2C. Cât timp acolo scrie «suprafața fixă a setului», orice fișă rescrisă tot dă același decor.

## 0. Evidența citirii

**Citite integral:** `delegari/cereri/2026-11-26-auditor-reguli-implementare-propuneri.md`; `GRESELI-CARE-NU-SE-REPETA.md`; `CLAUDE.md` (content_agent); `REGULI-COMUNE.md`; `context/abordare-noua/00, 01, 02, 03, 04, 07`; `outputs/planuri/2026-11-26-propuneri-echipa-creatii-demne-colaborari.md`, `…-director-raspuns-3-tipuri-vizual.md`, `…-agent-carusel-raspuns-tipar-imagini.md`; `.claude/agents/agent-carusel.md, agent-postare.md, agent-poza.md, director-marketing.md, creative-director.md, visual-designer.md, research.md`; `prompts/instagram_carousel_prompt.md, instagram_post_prompt.md, instagram_photo_prompt.md, director_marketing.md, studio_campanie.md`; `context/reguli_imagini.md`; `context/identitate_vizuala.md`; fișa mea (din cerere).

**Citite parțial:** `context/tone_of_voice.md` rd. 27–101 (rd. 1–26 necitite); `verificare.md` rd. 58–77 și 212–217 (restul doar prin Grep); `verificator-imagini.md` rd. 30–54; `context/preferinte.md` rd. 1226–1241 și 1366–1376 (restul doar prin Grep după titluri și cuvinte-cheie); `instagram_brand_strategy_profile.md` doar rd. găsite prin Grep (16, 31, 43, 59); `context/content_strategy.md` doar prin Grep; `outputs/planuri/2026-11-23_11-29-plan.md` doar rd. 41–49 din Grep; `auditor-copywriting.md` și `unelte.md` doar Grep (0 rezultate pentru «suprafață/treime/lumină»).

**Necitite (motiv: nu erau în cererea ei sau nu s-a ajuns la ele):** `abordare-noua/05`, `06`; `orchestrator.md`; `unelte.md` (integral); `verificare.md` (integral); `instagram_brand_strategy_profile.md` (integral); `limba_romana_beauty.md`; `brand.md`, `audience.md`; `agent-reels.md`, `agent-stories.md`, `verificator-fapte.md`, `arbitru.md`, `auditor-copywriting.md` (integral); `prompts/instagram_reels_prompt.md`, `instagram_stories_prompt.md`; `outputs/log.md`; imaginile și carusele deja făcute (nu se verifică conținut).

**Consecință:** NEVERIFICAT dacă `orchestrator.md`, `unelte.md`, `verificare.md` (rest), profilul și fișele reels/stories mai conțin texte care blochează. Cele găsite prin Grep sunt în A. Domeniul cererii a rămas neschimbat; ce am găsit în afara lui e doar semnalat (A, rândurile marcate «în afara domeniului»), fără text propus.

**Grupe de constatări**
- *Confirmate direct în sursă:* tot din A și B, cu fișier:rând.
- *Neconfirmate:* cifrele echipei (83,8% bărbați, +492% TikTok, 130–170 viz., 1.099 / 7.546 viz.) nu le-am verificat în capturi; sunt cifre din rezumatul propunerilor, nu din sursă. 83,8% apare în `01` §3 ca dată a ei. În texte de mai jos nu pun nicio cifră din acestea.
- *Ipoteze:* că regula 07 citită ca bifă e cauza principală (spusă de `agent-carusel`, necitit de mine în imaginile generate); că lipsa unei etape de etalon contează.
- *Decizii ale Andreei:* secțiunea C.

---

## A. Texte existente care BLOCHEAZĂ propunerile

Câștigă (conform `CLAUDE.md`, «Prioritate la conflict» și `00` rd. 5): `abordare-noua/07` (19.11, «Nu genera patru imagini aproape identice … variație reală între slide-uri»; reguli 1 și 3: compoziție diferită, titlul nu în aceeași poziție) și cererea ei din 26.11. Toate cele de mai jos sunt mai vechi sau sunt copii; se actualizează, fără BLOCANT, **cu excepția** punctelor care ating o regulă scrisă de ea (marcate «→ C»).

| # | Fișier:rând | Ce scrie acum | Ce se face |
|---|---|---|---|
| A1 | `reguli_imagini.md`:20 (șablonul §2B) | «așază produsele pe [SUPRAFAȚA FIXĂ A SETULUI], cu [lumina … ; implicit lumină naturală de fereastră]. Adaugă în treimea de sus … "[titlu]" și dedesubt "[rând mic]"» | Se rescrie (B1.a). Este sursa tuturor celorlalte copii. |
| A2 | `reguli_imagini.md`:27 (§2C) | «Aceeași suprafață/fundal pe toate slide-urile unui carusel (nu o suprafață diferită per slide).» | Se înlocuiește (B1.b). Contrazice direct `07` («variație reală») și cererea ei. |
| A3 | `reguli_imagini.md`:20 (aceeași linie) | «aceleași forme, culori, poziții» | → C3. Cu «poziții» identice, doar decorul se schimbă; plan și aranjament nu. |
| A4 | `reguli_imagini.md`:54–55 (§5b) | «nu obiecte generice»; produs fără poză: «se cere poza … sau itemul se mută» | Rămâne. Dar `outputs/planuri/2026-11-23_11-29-plan.md`:41 spune «imaginile rămân obiecte generice, cum a aprobat ea la text (13.11)». Plan vechi față de §5b din 14.11; nu e regulă de schimbat, e un text de plan de refăcut (vezi C7). |
| A5 | `identitate_vizuala.md`:24 (pct. 4) | «Textul tinteste o treime din imagine … si sta peste ea … intr-o zona linistita» | Se rescrie (B2.a): scoate «o treime» ca țintă, adaugă coperta cu text minim. → C2 pentru că se atinge GRESELI 7. |
| A6 | `GRESELI-CARE-NU-SE-REPETA.md`:13 (regula 7) | «o treime din imagine = țintă, nu limită, vezi `identitate_vizuala.md` pct. 4» | Trimiterea se actualizează odată cu A5 (B2.b). Fișierul e al ei, deci doar după aprobare. → C2 |
| A7 | `identitate_vizuala.md`:27 (pct. 5) | «Lumina naturala … nu de reclama» (fără mențiune că lumina se alege slide cu slide) | Se completează (B2.c); «naturală, nu de reclamă» rămâne neschimbat. |
| A8 | `identitate_vizuala.md`:42–43 (Paletă) | «tonul general al imaginilor si culoarea textului … pastrate la fel pe toate slide-urile» | Se completează (B2.d): constante = paletă, grăunte, tipografie; variază = decor, lumină, plan. Fără asta, «lumină diferită» pare să încalce paleta. |
| A9 | `prompts/instagram_carousel_prompt.md`:17 | penultimul slide «peste o imagine liniștită (ex.: blat cu produsele, lumină naturală)» | Se înlocuiește exemplul (B3.a): «blat cu produsele» e unul din locurile unde apare același decor. |
| A10 | `prompts/instagram_carousel_prompt.md`:28 | «(ex.: treimea de sus, peste fundal)» | Se înlocuiește exemplul (B3.b); un exemplu repetat devine implicit. |
| A11 | `prompts/instagram_carousel_prompt.md`:33 | «Repeți în fiecare prompt elementele fixe: … lumina după rubrică și brief (implicit lumină naturală …)» | Se rescrie (B3.c): lumina nu mai e «element fix». |
| A12 | `.claude/agents/agent-poza.md`:18, 42, 51 și `prompts/instagram_photo_prompt.md`:60 | «implicit lumină naturală» (4 locuri) | Se rescrie (B7). |
| A13 | `prompts/instagram_carousel_prompt.md`:32 și `.claude/agents/agent-carusel.md`:19 | regulile din 07 enumerate ca listă («fiecare slide are compoziție diferită; titlul nu stă în aceeași poziție…») + «Compoziția» descrisă doar ca tip | Se rescrie (B3.d, B4.b): ce înseamnă «compoziție diferită» (decor + lumină + plan + obiect central), nu doar unghi și colț de text. Asta e «07 citit ca bifă». |
| A14 | `prompts/director_marketing.md`:127, 99 și `.claude/agents/director-marketing.md`:39–40, 58 | «Imagine: ce trebuie sa se vada»; «în brief doar descrii ce trebuie să se vadă» | Se completează (B5.a, B5.b) cu ideea de copertă într-o frază. |
| A15 | `.claude/agents/agent-carusel.md`:17 și `instagram_carousel_prompt.md` (Format de livrare «VARIANTE HOOK»), `agent-postare.md`:18, `instagram_post_prompt.md`:74 | «minimum 5 variante» fără nicio cerință de conținut | Se completează (B4.a, B6.a). |
| A16 | `.claude/agents/verificator-imagini.md`:43 (pct. 10) | «Fundalul. Aceeași suprafață pe tot setul.» | **În afara domeniului.** Dacă A1–A2 se schimbă, verificatorul ar respinge slide-uri noi. Doar prima propoziție se schimbă; «Nicio urmă din fundalul real» rămâne. De inclus în lot. |
| A17 | `.claude/agents/verificator-imagini.md`:49 (pct. 14) | «DE REFACUT = … un produs lipsă / în plus / dublat, număr greșit» | **În afara domeniului.** Dacă un slide arată doar 1 din 3 produse (plan apropiat), verificatorul îl poate respinge ca «produs lipsă». Trebuie precizat că se compară cu produsele cerute în prompt, nu cu toată poza. De inclus în lot. |
| A18 | `verificare.md`:216 și :72–73 | «aceeasi suprafata pe tot setul» (bifa executantului), «Obiectele-subiect au forme diferite» | **În afara domeniului.** Executantul se verifică singur pe bifa veche și ar anula schimbarea. De inclus în lot. |
| A19 | `context/tone_of_voice.md`:98 și :84–86 | «Poziție, nu atac» (exemple la persoana I: «Eu aleg…») și «Fără clickbait» | **În afara domeniului** (loc unic al hook-urilor, `CLAUDE.md`). Vezi C8. |

---

## B. Textul EXACT de adăugat sau înlocuit, pe fișier

Legendă: **ÎNLOCUIEȘTE** = textul din ghilimele înlocuiește rândul indicat. **ADAUGĂ** = rând nou după rândul indicat. Textele marcate «[după C#]» se aplică doar dacă ea aprobă decizia respectivă.

### B1. `context/reguli_imagini.md` (loc unic al imaginilor)

**B1.a. Șablonul §2B (rd. 20), ÎNLOCUIEȘTE** propoziția «Schimbă DOAR fundalul … fără alt text.» cu:

> Schimbă DOAR ce cere slide-ul: scoate [fundalul din poză: placa cu model, hainele, peretele] și așază produsele în [DECORUL ACESTUI SLIDE: alt decor, alt plan (apropiat, mediu sau larg) și altă lumină decât la slide-urile vecine, alese după idee și rubrică], cu [lumina și atmosfera slide-ului]. Adaugă, în română, "[titlu]" [și dedesubt "[rând mic]", doar dacă slide-ul îl are], așezat [POZIȚIA TEXTULUI, diferită de la un slide la altul: colț, margine, bandă pe o zonă liniștită], [culoarea textului, după contrast și paletă], fără alt text.

Restul rândului (prima propoziție, «Pe ambalaje nu apare…», linia «pe X trebuie să scrie exact …») rămâne neschimbat. [Cuvântul «poziții» din prima propoziție: după C3.]

**B1.b. §2C (rd. 27), ÎNLOCUIEȘTE** tot rândul cu:

> **C. Coerența unui carusel (Andreea, 19.11, `abordare-noua/07`; 26.11):** vine din paletă, grăunte (același fel de fotografie și de textură), tipografie și din produsele și fața ei, fidele pozei de referință; nu din același blat. Decorul, lumina și planul pot și trebuie să difere de la un slide la altul; nu patru imagini aproape identice.

**B1.c. §5b, ADAUGĂ** după rd. 54:

> - O imagine fără produs cosmetic (față, mână, textură, un obiect fără brand ca metaforă) e permisă când ideea o cere. Produsul cosmetic generic, fără brand, rămâne interzis.

**B1.d. §2B2 (rd. 25), ADAUGĂ** la sfârșit:

> Același produs din aceeași poză de referință poate apărea în mai multe slide-uri, cu decor, plan, unghi și lumină diferite (ex. lip oil: 3 poze reale, 4–7 slide-uri).

### B2. `context/identitate_vizuala.md`

**B2.a. Pct. 4 (rd. 24–26), ÎNLOCUIEȘTE** cu:

> 4. **Imaginea e ideea, textul vine după ea și stă peste imagine, nu în locul ei,** într-o zonă liniștită a pozei (fundal, umăr, blat), cu contrast suficient (umbră fină sau bandă semitransparentă în culoarea paletei, nu casete opace mari). **Coperta are text minim:** hook-ul (una, cel mult două propoziții scurte, `tone_of_voice.md`, «Hook-uri»), fără bloc de text care acoperă o parte mare din imagine. Pe celelalte slide-uri textul are cât cere sensul, cu litere mari și clare, fără limită de cuvinte (GRESELI 7, Andreea 22.10: dacă prin scurtare se pierde sensul, textul rămâne întreg și imaginea se așază în jurul lui); se verifică lizibilitatea pe telefon. Poziția textului diferă de la un slide la altul (`abordare-noua/07`, regula 3). [după C2]

**B2.b. `GRESELI-CARE-NU-SE-REPETA.md` regula 7 (rd. 13), ÎNLOCUIEȘTE** «(logica are prioritate; o treime din imagine = țintă, nu limită, vezi `context/identitate_vizuala.md` pct. 4, 22.10)» cu «(logica are prioritate; coperta are text minim, celelalte slide-uri cât cere sensul; vezi `context/identitate_vizuala.md` pct. 4)». [după C2; fișierul e al ei]

**B2.c. Pct. 5 (rd. 27), ADAUGĂ** după «Lumina naturala, aspect de viata reala — nu de reclama;»:

> lumina se alege după idee, slide cu slide: ora, direcția, locul și temperatura pot diferi de la un slide la altul (fereastră dimineața, lumină de seară, lumină moale direcțională, umbre);

(restul propoziției, «temperatura luminii … nu e obligatorie», rămâne.)

**B2.d. «Paletă» (rd. 42–43), ÎNLOCUIEȘTE** propoziția «Paleta nu mai e … ca postarea sa se recunoasca:» cu:

> Paleta nu mai e "fundalul cardului" — e **tonul general al imaginilor si culoarea textului suprapus**, păstrate la fel pe toate slide-urile ca postarea să se recunoască. Decorul, lumina și planul pot varia de la un slide la altul în limitele paletei; grăunțele fotografiei și tipografia rămân aceleași pe tot setul:

**B2.e. Pct. 3 (rd. 21–23), ADAUGĂ** la sfârșit:

> Compoziția înseamnă decor, lumină, plan și obiectul central, nu doar unghiul camerei.

### B3. `prompts/instagram_carousel_prompt.md`

**B3.a. Rd. 17, ÎNLOCUIEȘTE** «(ex.: blat cu produsele, lumină naturală)» cu «(decor, plan și lumină alese după idee, altele decât la slide-urile vecine)».

**B3.b. Rd. 28, ÎNLOCUIEȘTE** «(ex.: treimea de sus, peste fundal)» cu «(ex.: colț, margine sau bandă pe o zonă liniștită a imaginii; poziția diferă de la un slide la altul)».

**B3.c. Rd. 33, ÎNLOCUIEȘTE** tot punctul cu:

> - **Repeți în fiecare prompt ce rămâne constant pe tot setul:** format vertical 4:5, tonul paletei din `identitate_vizuala.md`, tipografia, grăunțele fotografiei, realism (pori, textură reală, nu airbrushed) și „nu schimba trăsăturile feței din poza de referință” când apare fața: generatorul nu ține minte stilul de la un slide la altul. **Decorul, lumina și planul le scrii nou la fiecare slide, diferite de ale slide-urilor vecine** (lumina după rubrică și brief, `abordare-noua/03`; nu o scrii ca implicit).

**B3.d. Rd. 32 (art direction), ADAUGĂ** la sfârșit:

> «Compoziție diferită pe slide» înseamnă decor, lumină, plan și obiect central diferite, nu același blat din alt unghi cu titlul în alt colț. Dacă două slide-uri ar putea fi schimbate între ele fără să se observe, se refac.

**B3.e. «Structura», slide 1 (rd. 14), ADAUGĂ** la sfârșit:

> Imaginea copertei e ideea (idee într-o frază în brief); textul de pe ea e minim, fără bloc mare.

**B3.f. «Format de livrare», rd. 45 (ART DIRECTION), ÎNLOCUIEȘTE** cu:

> ART DIRECTION (înainte de prompturi): idee de copertă (o frază) / concept vizual: … / pe slide: decor, lumină, plan, obiect central: … / constant pe tot setul (paletă, grăunte, tipografie): … / fotografia necesară: … / elemente grafice comune: …

**B3.g. «Format de livrare», rd. 44 (VARIANTE HOOK), ÎNLOCUIEȘTE** cu:

> VARIANTE HOOK (minimum 5, din care cel puțin 2 cu poziție clară; directorul alege): [1…5]

**B3.h. Etalon vizual, ADAUGĂ** după rd. 45 (ART DIRECTION) [după C4]:

> ETALON VIZUAL (înainte de restul prompturilor): prompturile coperții și ale unui slide din mijloc se livrează primele. Andreea le generează, verificatorul de imagini le verifică, iar abia apoi se scriu prompturile celorlalte slide-uri. Etalonul nu e „variantă” și nu consumă o rundă (`reguli_imagini.md` §6).

### B4. `.claude/agents/agent-carusel.md`

**B4.a. Pasul 3 (rd. 17), ÎNLOCUIEȘTE** cu:

> 3. **Hook-uri.** Minimum 5 variante, în fișierul de livrare, înainte de text, din care cel puțin 2 cu poziție clară (o judecată pe care cititoarea o poate accepta sau contrazice: «eu aleg X pentru că», «nu recomand Y când»; la EDUCAȚIONAL judecata se sprijină pe faptele din `research`, nu pe părerea ei). Te oprești: directorul alege hook-ul și dă avizul.

**B4.b. Pasul 5 (rd. 19), ÎNLOCUIEȘTE** cu:

> 5. **Imagini.** Imaginea e ideea, textul vine după ea. Înainte de prompturi scrii în fișier: ideea de copertă într-o frază (cea din brief; dacă ai una mai bună, o scrii cu motivul), conceptul vizual, pentru fiecare slide decorul, lumina, planul și obiectul central (diferite de ale slide-urilor vecine), ce rămâne constant (paleta, grăunțele, tipografia), fotografia necesară și elementele grafice comune (`abordare-noua/07`, «Proces»). Regulile din `07` le citești ca idee, nu ca bife: două slide-uri nu pot fi același blat din alt unghi cu titlul în alt colț. Pentru fiecare slide: tipul de compoziție, promptul (în română, pentru ChatGPT), textul exact de pe imagine cu poziția lui și lista cuvintelor cu ă, â, î, ș, ț de confirmat. Coperta are text minim. Produsul fidel pozei de referință; fără aspect de template; fără aglomerare cu text. Estetica din `07` (paleta, studio photography, luxury) și direcția cu cele 5 concepte sunt exemple, nu obligație.

**B4.c. Pas nou 5b, ADAUGĂ** după pasul 5 [după C4]:

> 5b. **Etalon.** Livrezi mai întâi prompturile coperții și ale unui slide din mijloc; după ce orchestratorul spune că etalonul a fost generat și verificat, scrii restul prompturilor în același stil (`instagram_carousel_prompt.md`, «Format de livrare»).

**B4.d. Regula 3 (rd. 27), ADAUGĂ** la sfârșit [după C5]:

> Mâna și gestul pot fi motivul unui slide când ideea o cere; la imaginile cu fața ei, vezi decizia din C5.

### B5. `.claude/agents/director-marketing.md` și `prompts/director_marketing.md`

**B5.a. `prompts/director_marketing.md` rd. 127, ÎNLOCUIEȘTE** «Imagine: ce trebuie sa se vada (…)» cu:

> Imagine: **ideea de copertă într-o frază** (imaginea la care se oprește cititoarea; la poză: ideea cadrului) + ce trebuie să se vadă (prompturile le scrie executantul, după `context/reguli_imagini.md`; Andreea le generează în ChatGPT). La TIP: STUDIO nu se completează: conceptul și coperta sunt ale `creative-director`.

**B5.b. `.claude/agents/director-marketing.md` rd. 40 (regula 11), ÎNLOCUIEȘTE** cu:

> 11. Nu scrii prompturi de imagine (le scrie executantul, după `reguli_imagini.md`); în fiecare brief scrii câmpul «Imagine»: ideea de copertă într-o frază, plus ce trebuie să se vadă. Executantul poate propune o idee mai bună, cu motivul scris în fișier. La TIP: STUDIO nu se aplică.

(Rd. 58, regula 29, rămâne; rd. 39, lista obligatorie, deja conține «Imagine».)

**B5.c. `prompts/director_marketing.md`, Sarcina 2, pct. 3 (rd. 83), ADAUGĂ** la sfârșit:

> **Variația formatelor și a vizualului (propunere echipă, 26.11):** unde ideea o cere, propui și un Reel construit pe un singur gest, Stories cu sondaj (de obicei la The Beauty Club) și confruntări de păreri (Beauty Face-Off); la 1–2 carusele pe săptămână nu se adaugă altele fără motiv. Fiecare item are, în „De ce” sau în brief, ideea de copertă sau de cadru într-o frază. Un singur experiment vizual per plan, cu cifra care îl confirmă luată din capturi la 48 de ore, comparat cu un item făcut pe tiparul vechi (cele 1–2 experimente per plan din pct. 4 rămân limita). O sesiune foto cu produsele ei în lumini sau locuri diferite poate fi item de plan; o aprobă ea (`reguli_imagini.md` §1). Pentru colaborări: un grup de postări cu aceeași privire (`abordare-noua/04`), fără promisiuni de reach. Planul are cel puțin un item din fiecare rubrică [după C9].

**B5.d. `.claude/agents/director-marketing.md` rd. 47 (regula 18), ADAUGĂ** la sfârșit: «Variația formatelor și a vizualului: `prompts/director_marketing.md`, Sarcina 2, pct. 3 (loc unic).»

### B6. `.claude/agents/agent-postare.md` și `prompts/instagram_post_prompt.md`

**B6.a. Fișa, regula 3 (rd. 20), ADAUGĂ** la sfârșit:

> Cel puțin 2 din cele 5 variante au poziție clară (o judecată asumată, specifică, cu un detaliu concret, nu un subiect general).

**B6.b. Fișa, regula 11 (rd. 40), ÎNLOCUIEȘTE** cu:

> 11. Un singur mesaj principal, spus ca o poziție clară: o judecată pe care cititoarea o poate accepta sau contrazice (la EDUCAȚIONAL judecata se sprijină pe fapte, nu pe părerea ei; fără atac, `tone_of_voice.md`, «Poziție, nu atac»). Postarea oferă ceva concret (un sfat, o comparație, un rezultat vizibil).

**B6.c. Fișa, regula 19 (rd. 52), ADAUGĂ** la sfârșit:

> Poza reală (nu imagine generată) intră doar când brieful sau planul o prevede și Andreea a aprobat (`reguli_imagini.md` §1); nu alegi tu între poză reală și prompt. Nu faci colaj din poze.

**B6.d. `prompts/instagram_post_prompt.md` rd. 74, ÎNLOCUIEȘTE** «VARIANTE HOOK (minimum 5, directorul alege)» cu «VARIANTE HOOK (minimum 5, din care cel puțin 2 cu poziție clară; directorul alege)».

**Întrebarea la care se răspunde cu o cifră sau un nume, nu mereu la final:** deja scris în `tone_of_voice.md` rd. 39 («nu există un loc obligatoriu pentru întrebare … alegere simplă … sau întrebare de părere»), cu locul ales de director la brief. **Nu se adaugă nimic** (Andreea 18.11: «nu înțeleg de ce mai pui o regulă când există deja»).
**Public față de țintă:** deja în `REGULI-COMUNE.md` §3. Nu se adaugă nimic.

### B7. `.claude/agents/agent-poza.md` și `prompts/instagram_photo_prompt.md`

**B7.a. Fișa rd. 18 (pct. 3), ÎNLOCUIEȘTE** «implicit lumină naturală, aspect de viață reală;» cu «lumina o alegi după idee (ora, direcția, locul, temperatura), diferită de ultimele 2–3 poze din `outputs/log.md`, cu aspect de viață reală, nu de reclamă;».

**B7.b. Fișa rd. 42 (regula 13), ÎNLOCUIEȘTE** «implicit lumină naturală (`identitate_vizuala.md`, regula 5)» cu «lumina după idee (`identitate_vizuala.md`, regula 5: naturală, aspect de viață reală, nu de reclamă)».

**B7.c. Fișa rd. 51 (regula 20), ÎNLOCUIEȘTE** «lumină naturală, aspect de viață reală, nu de reclamă» cu «lumina aleasă după idee, cu aspect de viață reală, nu de reclamă».

**B7.d. `instagram_photo_prompt.md` rd. 60, ÎNLOCUIEȘTE** «implicit lumina naturala, aspect de viata reala» cu «lumina o alegi dupa idee si diferita de ultimele 2–3 poze, aspect de viata reala, nu de reclama».

**B7.e. Fișa, regula 11 (rd. 40), ADAUGĂ** la sfârșit:

> Lumina și momentul zilei diferă și ele de ultimele 2–3 poze.

**B7.f. Fișa, regula 17 (rd. 46), ADAUGĂ** la sfârșit:

> O poză singură arată un detaliu real care se vede din scroll (un gest, o textură, un obiect al ei), nu doar fața. Când apare produsul în viața ei, numele mare de pe ambalaj trebuie să se citească; scrisul mic nu poate fi cerut (`reguli_imagini.md` §3).

(Copertele de carusel cu față + un element de contrast nu sunt ale `agent-poza` (fișa lui, rd. 10: la caruseluri promptul îl scrie `agent-carusel`). Dacă ea vrea ideea, se pune în B3.e, nu aici: «când apare fața, coperta poate avea un element de contrast».)

### B8. `.claude/agents/creative-director.md`

**B8.a. Rularea 2 (rd. 17), ADAUGĂ** înaintea propoziției «alegi conceptul definitiv»:

> pentru fiecare concept scrii **imaginea-afiș**: una–două propoziții care descriu în cuvinte imaginea pe care o ține minte cititoarea (ce se vede și ce simte), fără paletă, compoziție, lumină sau format (acelea sunt ale `visual-designer`); fiecare concept are și un **miez de format** (ex. decupaj de film în 3 cadre, obiectul ca într-un muzeu), iar structura se scrie după imaginea-afiș, un slide = o informație sau o emoție;

**B8.b. Regula 4 (rd. 25), ADAUGĂ** la sfârșit:

> Nici același mod de a „tăia” lumea (cadrare, distanță, tipul obiectului central) la două Studio la rând.

### B9. `.claude/agents/visual-designer.md`

**B9.a. Responsabilități, pct. 3 (rd. 17), ADAUGĂ** la sfârșit:

> Decizi un cadru-amintire pe campanie (imaginea pe care o ține minte cititoarea, în linie cu imaginea-afiș a `creative-director`). Coperta nu poartă bloc de text mare: titlul scurt primit de la `agent-carusel` îl tratezi tipografic ca parte din imagine, fără să schimbi cuvintele (regula 3). Coerența între slide-uri vine din paletă, grăunte și tipografie, nu din același blat; decorul, lumina și planul diferă pe slide. Mâna și gestul pot fi motivul unui slide când conceptul o cere (cinci degete bine formate pe fiecare mână).

**Neinclus:** «Jo 26 fără obiecte generice» și «poze în folosință pentru lip oil» nu sunt ale `visual-designer` (fișa lui: doar seria Studio; Jo 26 și Sa 28 sunt făcute de `agent-carusel`, `director-marketing`). Se rezolvă prin B1.c și prin planul nou, nu aici.
«Experiment cu cifră» e al directorului (B5.c); «panorama doar unde o cere conceptul» e deja în fișă (rd. 25, regula 2).

### B10. `.claude/agents/research.md`

**Responsabilități, pct. 1 (rd. 19), ADAUGĂ** la sfârșit:

> La cerere (din brieful directorului, «de cercetat: …»): 3–5 conturi beauty de referință (din România și din străinătate), cu URL și ce fac vizual și editorial, descris fără să propui concepte; întrebările reale ale publicului; un raport despre ce cer brandurile de la creatoare mici (surse cu URL, [F]/[O]; cifre doar cu sursă, altfel [LIPSA]); referințe vizuale cu URL, etichetate [SURSĂ DE INSPIRAȚIE]. Tot cu regulile 5–12 (nu propui idei, hook-uri sau plan).

---

## C. Ce necesită decizia ei

**BLOCANT — CONFLICT REGULI** înseamnă că textul afectat nu se aplică până decide ea (nu pot alege eu între două reguli care se contrazic; `GRESELI` rd. 3).

| # | Conflict | Statut | Ce ar face fiecare variantă |
|---|---|---|---|
| C1 | **BLOCANT — CONFLICT REGULI:** `abordare-noua/07` rd. 22 regula 2 «Fotografia produsului trebuie să fie elementul central» (și rd. 4 din prompt/fișă: «produsul e elementul central») vs propunerea `agent-carusel`/`visual-designer`: «imaginea e ideea», «față/mână/textură», Jo 26 «metaforă fără produs». | Ea a scris 07 (19.11); propunerea e a echipei (26.11), nu decizie a ei. Cererea ei din 26.11 cere «wow», nu spune să renunțe la regula 2. | (a) Păstrăm regula: produsul central pe fiecare slide; B1.c nu se aplică; B4/B9 se scriu fără «față/mână/textură ca obiect central». (b) Regula 2 devine «produsul e central pe slide-urile despre produs; la altele, central e ce spune ideea (față, mână, textură)». Atunci rd. 22 din 07 rămâne verbatim (e al ei), iar B1.c și B4.b se aplică. |
| C2 | **BLOCANT — CONFLICT REGULI:** `GRESELI` 7 (rd. 13) și `identitate_vizuala.md` pct. 4: «o treime din imagine = țintă, nu limită» (Andreea 22.10) vs «coperta fără bloc de text» / «mai puțin text pe imagine» (propunere). | Deciziile ei din 22.10 sunt mai vechi, dar ale ei. Nu există o decizie ei din 14.11+ care să le schimbe. Nu e conflict pe «fără limită de cuvinte» (rămâne). Doar «o treime» ca țintă dispare. | (a) Aprobă B2.a + B2.b (text minim doar la copertă, restul cât cere sensul). (b) Lasă «o treime = țintă» și se aplică doar restul (poziție diferită, imagine ca idee); atunci A5 și A6 nu se schimbă. |
| C3 | `reguli_imagini.md`:20 «aceleași forme, culori, poziții» (metoda 29.09) vs «plan diferit pe slide» (propunere). Cu «poziții» identice, doar decorul se schimbă; la lip oil (3 poze reale pentru 4 slide-uri) tiparul se repetă. | Decizie de metodă (nu e conflict între reguli ale ei noi). | Propun: «aceleași forme, culori, proporții și același scris pe ambalaj; aranjamentul și planul pot fi schimbate dacă slide-ul o cere». Aprobare cerută pentru acest rând. |
| C4 | **BLOCANT — CONFLICT REGULI:** etalonul vizual înainte de prompturi (pas nou în flux) vs `CLAUDE.md`:143 (ordinea fluxului: text → verificatori → «Andreea generează», fără pas intermediar) și `GRESELI` 5 + `REGULI-COMUNE.md`:37–38 (la Studio ea nu e întrebată între pași). | Flux nou; necesită modificare în `CLAUDE.md` (loc unic) și `orchestrator.md` (necitit). | (a) Aprobă etalonul la carusele obișnuite, cu text exact în B3.h și B4.c; la Studio nu se aplică (autonomie). Se completează `CLAUDE.md`:143 și orchestratorul. (b) Fără etalon; B3.h și B4.c nu se aplică. |
| C5 | **BLOCANT — CONFLICT REGULI:** `instagram_carousel_prompt.md`:35 «Mâini în cadru (Andreea, 22.10): la imaginile cu fața ei nu pui mâini» vs «mână și gest» (agent-carusel, visual-designer, director: Reel cu un gest). | Doar când fața și mâna sunt în același cadru. Fără față, `identitate_vizuala.md` pct. 3 permite «mână în acțiune». | (a) Rămâne 22.10; mâna doar fără față. (b) Se ridică interdicția pentru gesturi simple, cu «cinci degete bine formate pe fiecare mână»; rd. 35 se rescrie. B4.d și B9.a se aplică în varianta (b). |
| C6 | `instagram_brand_strategy_profile.md`:43, 59 (Andreea 14.11: «nu arate ca reclamă»; «conținut care pare reclamă» în «ce nu se folosește») vs agent-carusel: «fotografii de campanie» pentru colaborări. | `07` (19.11) cere «luxury beauty editorial», ceea ce e mai nou și câștigă. «Editorial premium» nu e totuna cu «reclamă». | Textele din B nu schimbă «nu de reclamă». Dacă ea vrea efectiv aspect de campanie și în afara seriei Studio, trebuie o decizie explicită (excepția Studio e doar pentru Studio, `REGULI-COMUNE.md`:38). |
| C7 | Planul 23–29.11, rd. 41 «imaginile rămân obiecte generice, cum a aprobat ea la text (13.11)» vs `reguli_imagini.md` §5b (14.11): «nu obiecte generice … se cere poza sau itemul se mută». | §5b câștigă (mai nou). Planul trebuie rescris la brief, nu regula. | Nu se schimbă o regulă. Se spune ei că Jo 26 poate merge doar cu: poze reale cerute o dată (§5b) sau imagini fără produs cosmetic (B1.c, dacă aprobă C1). |
| C8 | «Hook specific și riscant» (agent-postare) vs `tone_of_voice.md`:84–86 «Fără clickbait … fără „NIMENI NU-ȚI SPUNE”» și :98 «Poziție, nu atac». Plus «Poziție, nu atac» are exemple la persoana I («Eu aleg…»), iar la EDUCAȚIONAL părerea ei nu intră. | «Riscant» nu are definiție. Am scris în B «poziție clară», nu «riscant». | Alege: (a) «riscant» = poziție asumată, fără atac și fără clickbait (deja acoperit de B6.a/B6.b, nu se scrie «riscant»); (b) altă definiție, de la ea. Loc unic al hook-urilor e `tone_of_voice.md` (în afara domeniului): propun să nu se atingă, B4.a/B6.a rămân în fișe. |
| C9 | «Plan cu cel puțin un item din fiecare rubrică» vs `content_strategy.md` «Ritm» (4 postări/săptămână, țintă) și planul 23–29.11 (4 itemi); sunt 5 rubrici. | Imposibil la 4 itemi pe un plan de o săptămână. | (a) «La planul cu cel puțin 5 itemi; sub 5, rubricile care lipsesc din ultimele 2 planuri»; (b) lăsăm doar în propunere. Textul din B5.c e marcat [după C9]. |
| C10 | Studio: «5 imagini fără cuvinte despre produs» vs `studio_campanie.md`:10–11 (Studio = carusel cu text pe imagini, nu postare «grid»), `CLAUDE.md`:32 («mai multe poze fără text = postare, nu carusel») și `agent-postare.md`:16 («La TIP: STUDIO `agent-postare` nu se folosește»). | Un set fără text pe imagini ar fi postare, iar fișele nu spun cine îi scrie caption-ul la Studio. | Nu am scris acest «miez de format» în B8.a (am pus doar exemple compatibile cu carusel, «decupaj în 3 cadre», «obiect ca într-un muzeu»). Dacă ea vrea și «imagini fără cuvinte» la Studio, trebuie schimbat `studio_campanie.md`:10–11 și stabilit cine scrie caption-ul. |
| C11 | «Alegerea produsului după cerere (TikTok)» (creative-director) vs `creative-director.md` rd. 16 (alege produsul înaintea `research`; are doar Read/Write/Glob/Grep, nu web). | Ar cere `research` înainte de rularea 1 sau cifre din capturile ei. Cifrele TikTok din propuneri sunt neverificate. | Nu am scris nimic în B8. Dacă aprobă: «la alegerea produsului poți folosi cererea doar din capturile ei (`knowledge/poze/statistici/`) sau dintr-un raport `research` deja existent». |
| C12 | «O postare pe săptămână „cu miez”» și «portrete cu ea în ritmul săptămânii» (agent-postare, agent-poza). | «Cu miez» nu are definiție. Portretele în ritm se bat cu `01` §7 («nu mai folosim aproape exclusiv același chip feminin generat AI», 14.11, câștigă) și cu `abordare-noua/04` («unele postări pot fi exclusiv despre produs»). | Nu am scris nimic. Dacă vrea «cu miez», spune cum se recunoaște; portretele rămân după idee (fără ritm fix). |
| C13 | Extinderea domeniului: A16, A17, A18, A19 (în afara domeniului din cerere). | Domeniul îl stabilește ea. | Dacă le include: verificator-imagini pct. 10 (prima propoziție, `aceeași suprafață pe tot setul` → «Coerența: paleta și grăunțele; decorul poate diferi»), pct. 14 (produsele se compară cu cele cerute în prompt), `verificare.md`:216 și :72–73 la fel; textele exacte le scriu la cerere. |

---

## D. Dubluri și trimiteri (pentru când se aplică B)

1. «Implicit lumină naturală» e scris în 6 locuri (A11, A12, `reguli_imagini.md`:20, `identitate_vizuala.md`:27). Loc unic propus: `identitate_vizuala.md` pct. 5 (B2.c); celelalte trimit acolo și nu repetă «implicit».
2. «Aceeași suprafață» e scris în `reguli_imagini.md` §2C (loc unic), `instagram_carousel_prompt.md`:37 (trimitere «aceeași suprafață pe tot setul §2C»: trebuie rescrisă după B1.b), `verificare.md`:216, `verificator-imagini.md`:43.
3. `instagram_carousel_prompt.md`:37 trimite la §2C cu textul vechi; la aplicare, ÎNLOCUIEȘTE «aceeași suprafață pe tot setul §2C» cu «coerența unui carusel §2C».
4. `agent-carusel.md`:19 și `instagram_carousel_prompt.md`:32 (art direction) sunt aceeași regulă în două locuri (aprobat 25.11 «identic cu pasul 5»): B4.b și B3.d trebuie aplicate împreună, altfel diverg.
5. Nu am adăugat reguli noi față de propunerile echipei; nu am propus agenți noi.

## E. Reguli verificate (✓/✗)

- ✓ Nu am modificat nicio regulă; am scris doar în `content_agent/audit/`.
- ✓ Nu am atins `outputs/` (am citit doar planurile/răspunsurile din `outputs/planuri/` indicate în cerere; conținutul făcut nu).
- ✓ Fiecare conflict are citatele, fișier:rând, regula care câștigă și corectura (A, C).
- ✓ Conflictele între o regulă a ei și propunere sunt marcate BLOCANT (C1, C2, C4, C5); cele rezolvate de 07/§5b (mai noi) nu sunt BLOCANT (A, C6, C7).
- ✓ Fără reguli noi în plus față de propuneri (B6 «întrebarea», «public» = fără modificare).
- ✓ Fără agenți noi.
- ✗ Verificare completă: nu (secțiunea 0, «Necitite»). NEVERIFICAT: `orchestrator.md`, `unelte.md`, `verificare.md` în afara rd. 58–77 și 212–217, restul fișelor din `.claude/agents/` și `abordare-noua/05`–`06`.
- ✓ Domeniul din cerere nu a fost extins (A16–A19 doar semnalate, fără text propus).
- ✓ Textul exact pentru fiecare propunere din domeniu e în B1–B10; ce nu poate fi aplicat fără decizie e în C.
