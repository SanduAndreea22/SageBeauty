# Verificare imagini runda 2 — „Înainte să zici «prea scump»…" (img-06, 07, 08)

Surse comparate (toate citite cu Read):
- Generate: `outputs/carusele/2026-10-08-prea-scump-imagini/img-06.webp`, `img-07.webp`, `img-08.webp`
- Reale: `knowledge/poze/relax/2026-09-30-baie-produse-corp.jpg` (tubul Terre de Mars 008, stânga în poză), `knowledge/poze/andreea-referinta-fata.jpg`
- Texte cerute: `outputs/carusele/2026-10-08-obiectie-prea-scump.PACHET-GENERARE.md`, imaginile 6, 7, 8
- Limită: img-01..05 nu au fost verificate aici. Consistența suprafeței pe tot setul e comparată doar între 06 și 07.

## Rezumat
| Imagine | Verdict |
|---|---|
| img-06 Terre de Mars | BUN |
| img-07 Prețul spune / Eu pun două întrebări | BUN |
| img-08 final cu fața ei | DE REFACUT (spațiu dublu în „Scrie-mi  în comentarii."; linia mică prea mică) |

---

## img-06 — BUN

**Produs (comparat cu poza reală):**
- Număr: 1 tub, singur pe blat. Corect, fără Frank Body, Summer Fridays, sticle sau chiuvetă.
- Formă și poziție: tub alb cu capac negru lucios la capătul de jos, culcat pe blat, văzut de sus, ușor în diagonală. Ca în poză. Marginea cu striații de sus și banda gri închis cu „T-M" de sus sunt prezente.
- Culoare: alb-crem sub lumină caldă, capac negru, bandă gri-negru. Corespunde pozei (albul e încălzit de lumină, nu schimbat).
- Scris mare, comparat cu poza reală:
  - „TERRE DE MARS" (cu „DE" mic pe stânga lui „MARS", litere distanțate): corect.
  - „008": corect.
  - „GEL NETTOYANT CORPOREL / REDDITION / BODY CLEANSER": corect, pe trei rânduri, la fel ca pe tub.
  - Sigla „BIO / COSMOS ORGANIC": prezentă și corectă.
  - „150 ML / 5.07 FL. OZ.": corect.
- Niciun cod, număr sau text în plus pe tub.

**Text de pe slide, litera cu litera:**
- „Terre de Mars, gel de duș": corect, ș cu virguliță.
- „Cât îl folosesc? Cu plăcere.": corect.
- „Ce observ? Nu rezultat vizibil, ci experiență senzorială.": corect (ț cu virguliță; „senzorială." trece pe al doilea rând, corect).
- „Verdict: nu neapărat îl recumpăr.": corect.
- Fără alt text sau semn.

**Fundal și compoziție:** blat de lemn deschis cu umbre de fereastră, perete crem sus. Nicio urmă din blatul gri, podea, chiuvetă sau pungi. Textul stă în treimea de sus, nu acoperă tubul, aliniat la stânga.

**Scris mic (decide Andreea):**
- „MAISON DE COSMÉTIQUES NATURELS" sub logo apare lizibil pe imagine. Pe poza reală e prea mic ca să-l citesc, deci nu pot confirma litera cu litera.
- „150 ML / 5.07 FL. OZ.": pe poză se citește „150 ML / 5,07 FL. OZ", e probabil același text. Valorile mici de pe etichetă nu pot fi confirmate sigur.

**Observații (nu resping slide-ul):**
- Rândul „Verdict:" e un roșu aprins, nu terracotta ca în img-07. Nu e eroare de text, dar paleta diferă între slide-uri. Decide Andreea.
- Blatul din 06 e puțin mai portocaliu și cu fibră mai marcată decât cel din 07, mai pal. Vizual aceeași familie (lemn de tei deschis), dar nu identic.

Nu e nevoie de linie în plus pentru prompt.

---

## img-07 — BUN

**Structură:** o singură fotografie împărțită vertical în două jumătăți egale, cu o linie fină la mijloc. Nu sunt două casete. Stânga: lumină mai rece, plată. Dreapta: lumină caldă cu umbră de fereastră. Blat de lemn gol, fără produse, mâini sau obiecte, perete crem-bej în fundal. Fără preț și fără alt text.

**Text, litera cu litera:**
- Stânga, îngroșat: „Prețul spune:": corect (ț cu virguliță).
- Stânga, subțire: „cât costă.": corect.
- Dreapta, îngroșat, terracotta: „Eu pun două întrebări:": corect.
- Dreapta, subțire: „cât îl folosesc și ce observ.": corect (ș cu virguliță).
- Bandă jos, peste ambele jumătăți: „Apoi decid dacă îl recumpăr.": corect.
- Niciun spațiu dublu observat.

**Observații (nu resping):**
- „Eu pun două întrebări:" și „cât îl folosesc și ce observ." ajung foarte aproape de marginea dreaptă (aprox. 20 px din 1122). Pe Instagram nu se taie la 4:5, dar marja e strânsă. Dacă Andreea refolosește promptul, se poate adăuga: „lasă margine de cel puțin 5% la dreapta textului".
- Linia de la mijloc trece și prin banda de jos. E acceptabil.

---

## img-08 — DE REFACUT

**Text, litera cu litera, față de pachet:**
- „Ce machiaj ai recumpărat" / „de mai multe ori?": corect, „recumpărat" în terracotta, diacritice corecte.
- **„Scrie-mi  în comentarii." are spațiu dublu între „mi" și „în".** Pe imagine se vede un gol clar mărit între „Scrie-mi" și „în". În pachet: „Scrie-mi în comentarii." cu un singur spațiu. Respins la verificarea literă cu literă.
- Linia mică: „Ce spun e valabil pentru tenul meu: gras, deshidratat." este corectă ca text. Este totuși foarte mică: înălțimea literelor e aproape o treime din cea a rândului „Scrie-mi în comentarii." (aprox. 1% din înălțimea imaginii). Pe telefon, la dimensiunea postării, abia se citește, mai ales în maro-roșcat pe crem-bej. Textul e prezent, dar nu îndeplinește scopul (precizarea despre tenul ei trebuie citită). Aceasta e o problemă de lizibilitate a textului de slide, nu scris mic de ambalaj, deci intră la refacere.
- Fără alte cuvinte, cifre sau semne.

**Linii gata de lipit în prompt (în blocul „Text în imagine"):**
1. „Rândul „Scrie-mi în comentarii." se scrie cu un singur spațiu între „Scrie-mi" și „în", fără spațiu dublu și fără pauză între cuvinte."
2. „Rândul mic „Ce spun e valabil pentru tenul meu: gras, deshidratat." se scrie cu litere de cel puțin 60% din înălțimea rândului „Scrie-mi în comentarii.", în maro-roșcat închis (nu mai deschis), clar lizibil pe telefon, pe o singură linie."

**Haina:** bluză coral-somon din bumbac, mâneci scurte ușor bufante cu manșetă elastică, decolteu rotund. Corespunde cerinței. Nuanța coral e cea cerută. Se vede mai degrabă ca un tricou, nu o bluză, dar mâneca bufantă și decolteul sunt corecte.

**Compoziție și cadru:** o singură persoană, cadru mediu de la talie în sus (apare doar marginea unui blugi în colțul stânga-jos), mâini în afara cadrului, nimic în mână, niciun produs. Canapea gri-bej, perete crem-bej și perdea albă transparentă în dreapta, lumină caldă din dreapta. Femeia ocupă dreapta și mijlocul, treimea de sus din stânga e liberă pentru text. Textul nu acoperă fața (rândul mic se oprește aproape de buclele părului, dar nu le atinge).
- În stânga, la marginea cadrului, la aprox. 60% din înălțime, se vede o pată luminoasă caldă (probabil lampă sau reflexie). Mică. Nu e o greșeală de text, dar e „ceva în plus" în fundal. Se poate adăuga în prompt: „fără lămpi sau surse de lumină vizibile în cadru".

**Fața vs referința (doar ce văd comparabil; decide Andreea):**
- Comparabile: păr blond ondulat, lung, cu rădăcini mai închise la bază, despărțitură aproape de mijloc; ochi albaștri-gri; față rotundă, obraji plini; buze nude cu zâmbet mic închis; sprâncene brune.
- Diferențe vizibile: pielea din imagine e foarte netedă, fără pori sau imperfecțiuni vizibile (prompt cerea pori vizibili, fără airbrushing); părul e mai galben-auriu și mai voluminos decât în referință (mai cenușiu-bej, cu vârfuri mai deschise); sprâncenele par puțin mai arcuite; liniile de la ochi sunt mai discrete decât în referință (care are linie închisă la gene); capul e ușor înclinat, ca în prompt.
- Nu declar „identică" sau „diferită". Decide Andreea dacă o acceptă.

**Linie pentru refacere (pielea, doar dacă Andreea vrea):** „Pielea are pori vizibili pe nas și pe obraji, fără netezire sau efect de beauty filter."

---

## Scris mic (decide Andreea)
- img-06: „MAISON DE COSMÉTIQUES NATURELS", „150 ML / 5.07 FL. OZ." — nu pot confirma pe poza reală (prea mici); nu resping.

## Nicio decizie BLOCANT
Nu e conflict de reguli. img-08 e o refacere normală (prima generare cu probleme de text).
