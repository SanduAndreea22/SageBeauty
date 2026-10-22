# Verificare înainte de livrare — SageBeauty (Output Check)

> Litera **O** din ACTION framework. Fiecare agent din `prompts/` trece prin lista asta **inainte**
> sa-i arate Andreei continutul. Daca un punct pica, repari si verifici din nou — nu livrezi cu
> "mici probleme". Regulile de aici sunt aprobate (data intre paranteze = cand au fost
> adaugate). Puncte noi se adauga doar prin protocolul de gestionare a regulilor din `CLAUDE.md`, cu aprobarea Andreei (2026-10-06).

La final, in livrare, scrii lista frazelor la persoana I cu sursa fiecareia (la EXPERIENTA/MIXT; sursa unei opinii dezvoltate = nota ei din `knowledge/`; la EDUCATIONAL nu exista fraze despre experienta ei, deci lista e goala; E8, 2026-10-13), apoi linia `Verificare: ✅ toate punctele` (✅ doar daca nu a ramas nimic NEVERIFICAT; altfel enumeri ce a ramas) — sau, daca ceva nu se
poate respecta, ce anume si de ce (ex: „am dezvoltat parerea ta despre X din nota ta, fara marcaj”; doar la EXPERIENTA/MIXT).

> **Din 2026-09-27: TikTok + Instagram feed** (decizia Andreei). §5c (Threads) si orice Story Instagram (share
> sau set) **nu se mai aplica**; §5d = "verifica dupa postare ca descrierea a aparut pe TikTok si pe Instagram".

## 0. Tip de conținut și surse (Andreea, 2026-10-13) — se verifică PRIMUL
- [ ] **Excepția permanentă 21–22.10 (Andreea):** o experiență/recenzie/părere/moment nespus de ea e valid DOAR propus (marcat `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` până la aprobare) și aprobat explicit de ea, notat în Fișa de surse («experiență propusă, aprobată de Andreea, <data>») și în `preferinte.md`; după aprobare marcajul dispare (marcaj rămas în textul final = defect); fără aprobare = defect. Interzise și cu aprobare: prețuri, produse, ce conține produsul, cifre, afirmații medicale, păreri ale altora; la EDUCAȚIONAL nimic inventat. Locul unic: `content_agent/REGULI-COMUNE.md`, sectiunea 1.

- [ ] Există „Fișa de surse” la începutul fișierului: `TIP` / `SURSE FOLOSITE (cu rol)` / `SURSE EXCLUSE`.
- [ ] Tipul e corect pentru cerere (EXPERIENȚĂ / EDUCAȚIONAL / MIXT); dacă era neclar, s-a cerut clarificare.
- [ ] **Recenzie / experiență:** sursa principală = notele ei; opiniile sunt dezvoltate din ele, fără concluzii sau experiențe neexprimate de ea (excepție permanentă 21–22.10: o experiență nespusă de ea e doar PROPUSĂ și aprobată; `content_agent/REGULI-COMUNE.md`, sectiunea 1).
- [ ] **Educațional:** conținutul pornește de la temă, obiectiv și cerințe; informațiile sunt cunoștințe generale acceptate sau [F] cu sursă (`research`). **Nu apar notele/părerile ei** (note, păreri, „eu folosesc…”) decât dacă brief-ul le cere explicit. **„Fără «eu»” (A14, 2026-10-13) înseamnă: nu povestești experiențe, păreri, produse sau rezultate ale ei; formulele de adresare către public („Scrie-mi în comentarii”, „spune-mi”) sunt permise.**
- [ ] Fiecare informație folosită are un rol clar în sarcina curentă; nu s-au combinat surse sau contexte diferite doar pentru că erau disponibile.
- [ ] **MIXT (Andreea, 2026-10-13):** brief-ul scrie explicit ce parte e experiență („intră notele ei despre X”) și ce parte e subiect („explicația despre Y, cu sursă din `research`”); Fișa de surse listează sursa pe fiecare slide/paragraf. **`verificator-fapte` e responsabilul:** verifică fiecare afirmație față de sursa declarată (experiența față de notele din `knowledge/`, explicația față de `research`) și marchează ✗ dacă o afirmație de explicație sună ca părerea ei sau invers. `corector-logica` verifică în plus că experiența și explicația nu sunt amestecate în aceeași propoziție fără semnal; `paznic-reguli` verifică regula 17 pe fiecare parte separat.

## 1. Adevar (pentru orice tip de continut)
- [ ] **Fara afirmatii medicale (Andreea, 2026-10-21):** nimic de tipul «vindeca», «trateaza acneea», «elimina definitiv», «rezultate garantate» despre piele sau produse; efectele se spun ca observatii (la EXPERIENTA/MIXT: «la mine…», «pare…»; la EDUCATIONAL, fara «eu»: «poate», «de obicei»), nu ca tratament. Risc la reclame/platforma.
- [ ] **Plauzibil si verificabil (Andreea, 2026-10-21):** ingredientele, texturile si beneficiile mentionate sunt plauzibile si au sustinere (`knowledge/`, raport `research` cu sursa, sau cunostinta generala acceptata); un efect al unui ingredient care NU e cunostinta generala acceptata si nu are sursa nu trece. (La EDUCATIONAL nu se folosesc notele ei din `knowledge/`, in afara listelor «X vs Y»; sursa = `research` sau cunostinta generala.)
- [ ] **«De verificat» ≠ corect (Andreea, 2026-10-21; leaga de GRESELI 24):** cand nu esti sigur de o afirmatie despre un produs sau un ingredient, o marchezi «de verificat» (= NEVERIFICAT, GRESELI 24) in raport si NU o consideri corecta; nu o treci ca «bun». Daca la livrare ramane NEVERIFICAT un fapt de produs/piele/cifra, devine BLOCANT (`CLAUDE.md`).

> **Fidelitate = ideea, nu cuvintele (Andreea, 2026-10-11):** textul nu trebuie sa foloseasca exact cuvintele ei, dar trebuie sa transmita cam aceeasi idee. Se accepta reformulari (ex. „gras” → „lucios”, cu aceeasi idee); NU se accepta fapte noi, frecvente sau cifre nedeclarate, nici o idee schimbata.

- [ ] **Dezvoltarea observatiilor (Andreea, 2026-10-12/13; inlocuieste «puteti inventa» din 11.10):** experientele, parerile si formularile in vocea ei se dezvolta din observatiile ei, fara marcaj si fara sa fie intrebata (exceptie permanenta 21–22.10: experienta/recenzie/parere nespusa de ea = doar propusa, marcata `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]`, cu aprobarea ei; loc unic `CLAUDE.md`). **Nu se inventeaza** fapte despre produse (ingrediente, caracteristici), cifre, preturi sau rezultate masurate. Daca exista deja un fapt in `knowledge/`, nu il contrazici. **Formularea de experiențe/păreri se face DOAR la EXPERIENȚĂ/MIXT și doar în limitele regulii «dezvolți, nu copiezi» (nu schimbi sensul; nu adaugi experiențe, motive sau preferințe neexprimate; nu faci subiectivul obiectiv); la EDUCAȚIONAL nu există experiențe de formulat. Interdicția de a inventa fapte, cifre, prețuri ține la TOATE tipurile.**
- [ ] Nicio statistica, cifra, pret sau caracteristica de produs inventata; sfaturile sunt cunostinte general acceptate sau un [F] cu URL din raportul `research` (sursa valida pentru fapte generale, nu pentru experienta/parerea Andreei).
- [ ] **Expertiza = ce a testat ea**, nu un titlu: fără „ca makeup artist / specialist / dermatolog” sau autoritate profesională pe care n-o are. (curs 30.09, regulă aprobată: „fă reguli din toate”)
- [ ] Parerile ei sunt formulate ca ale ei ("pentru mine"), nu ca adevar universal.
- [ ] Frazele despre produse, cifre si preturi au sursa in `knowledge/`; experientele/parerile dezvoltate din notele ei nu contrazic `knowledge/`. **(Doar la continut de tip EXPERIENTA/MIXT; la EDUCATIONAL vezi §0: fara note/pareri ale ei, fapte cu sursa.)**

## 2. Text

- [ ] Primul rand / coperta e un hook de **o singura propozitie**, dintr-un tip din `tone_of_voice.md`,
      diferit de ultimele 2 din `outputs/log.md`.
- [ ] Un singur mesaj principal.
- [ ] **Haine și ideea principală nu se repetă** *(Andreea, 2026-09-30)*: hainele (articol ȘI culoare) din prompturile de imagine cu Andreea nu apar în `context/haine_folosite.md`; ideea principală / argumentul central nu repetă o postare recentă (`outputs/log.md`; idee/sfat: ultimele 7 postări, `CLAUDE.md`; tip de hook: ultimele 2). Haina nouă se adaugă în registru.
- [ ] Hook: numește o **situație reală** a publicului (nu un subiect general), se înțelege în <2 secunde, iar
      hook-ul și ultimul rând promit același lucru. Formulele care ar implica experiență/date inventate
      („oamenii mă întreabă", „am vorbit cu cineva", „cel mai popular subiect") nu apar fără fapt real.
      *(Hook Lab, Andreea 2026-09-30)*
- [ ] **Rolul postării** (regulă din curs, aprobată de Andreea 2026-09-30: „fă reguli din toate”): postarea cere **o singură acțiune principală**, cea din „Ce produce” din brief. Întrebarea de final și fraza de trimitere: regula unică în `tone_of_voice.md`, „Caption IG” (lungime și când sunt obligatorii), dar nu se adaugă alte cereri peste ele (salvează + urmărește + intră pe link în aceeași postare = pică).
- [ ] **Încredere (dacă brief-ul are câmpul „Dovada de încredere”):** există cel puțin o dovadă reală (testat pe pielea ei, cumpărat de ea sau PR declarat, fără colaborări plătite, cifră concretă) — cu sursă. Excepție: postările pe care Andreea le-a vrut explicit fără persoana I (ex. calendar 05.10, buze 02.10) — brief „niciuna — decizia Andreei”.
- [ ] **Îndoiala** din brief („merge pe tenul meu?” / „e reclamă?” / „cât l-ai folosit?”) primește răspuns în text, cu fapt real. Camp gol/lipsa in brief → punct neaplicabil.
- [ ] **Conținut educațional** (curs 30.09, regulă aprobată: „fă reguli din toate”): o singură problemă, precisă (nu „sfaturi pentru…”); are Problema → Cauza → Pasul → Limita; pasul e o acțiune pe care cititoarea o face fără să ghicească ce urmează; limita spune când nu se aplică.
- [ ] **Alegerea hook-ului** (Hook Lab, regulă aprobată 30.09: „fă reguli din toate”): relevant acum, detaliu concret, curiozitate care nu ascunde sensul, sună ca ea, fără cuvinte inutile, fără certitudini absolute acolo unde rezultatul depinde de tipul de ten.
- [ ] **Produse și PR** (obiectiv Andreea 2026-09-30): numele produselor/mărcilor exacte; un produs primit PR e marcat clar („primit PR / cadou”), iar „cu banii mei” apare doar la produse cumpărate de ea.
- [ ] **Ziua 3** (curs Ziua 3, 01.10 — aprobat de Andreea, 2026-10-01): simptomul e separat de cauză; se spune rezultatul concret (real), nu doar caracteristica; finalul invită fără presiune („acum sau niciodată”, frică = pică); costul inacțiunii, dacă apare, e real și fără ton de frică.
- [ ] **Funcția de încredere** (doar dacă brief-ul o are; curs 30.09, regulă aprobată: „fă reguli din toate”): întrebarea pilonului din brief (ce învață / ce proces vede / ce rezultat observă / ce înțelege despre ea) are răspuns clar în conținut.
- [ ] **Valori** (curs 30.09, regulă aprobată: „fă reguli din toate”): poziție, nu atac (fără „cine face asta greșește”, fără atac la mărci/creatoare); opinia e dezvoltată din nota ei (fără experiențe noi neexprimate decât cele aprobate de ea, excepția permanentă 21–22.10); comparativul nu rușinează publicul.
- [ ] **Dovadă** (curs 30.09, regulă aprobată: „fă reguli din toate”; 22.10: Dovada ține de EDUCAȚIONAL, deci excepția experiențelor propuse nu se aplică și nimic nu se inventează; rezultatul real al altcuiva doar din mesaj real cu acord sau citat real cu URL de la `research`, atribuit): are punct de plecare, ce a aplicat, rezultat observabil și perioadă — toate reale, din notele ei (nu inventate); fără laude vagi („recomand cu drag”, „mi-a plăcut foarte mult”) în locul faptelor; **nu se prezintă poze false drept dovadă/rezultat real** (înainte/după, „pielea mea după o lună”, rezultate de vânzări, recenzii/testimoniale de la clienți inventate sau poze false cu ele) — clarificat de Andreea 30.09: regula din curs privește dovada falsă, NU imaginile AI de stil/atmosferă cu ea (acelea sunt ok, **fără mențiune „ilustrație AI”** în postare sau alt text); rezultatul altcuiva doar din mesaj real, cu acord.
- [ ] **Culise** (curs 30.09, regulă aprobată: „fă reguli din toate”): are context (nu „cafea și laptop”); Momentul → Decizia → Criteriul → Legătura; momentul și decizia sunt reale, din ce a spus ea. Postarea personală are sens doar din cuvintele ei.
- [ ] **Hook:** insight-ul emoțional nu e o trăire inventată a ei; tipul Transformare doar cu înainte/după real; coperta de tip pattern interrupt e legată direct de mesaj.
- [ ] **Caption IG = regula unica din `tone_of_voice.md` („Caption IG”)**: lungimea, intrebarea finala, fraza de trimitere, hashtag-urile si emoji: doar acolo, fara cifre repetate aici (carusel cu text pe imagini: o fraza; postare cu mai multe poze fara text: 2-4 propozitii; excepția recenziei de produs: 2 propoziții); hook-ul și întrebarea sunt pe imagini; fără liste de produse/nuanțe în caption (rămân în alt text și pe slide-uri); max 5 hashtag-uri. Caption-urile deja aprobate pentru 02.10, 03.10 și 05.10 rămân neschimbate. *(Înainte: 3-5 propoziții cu întrebare specifică.)*
- [ ] **Maximum 5 hashtag-uri** *(limita Instagram, 2026-09-23)* si **maximum 2-3 emoji**.
- [ ] Fara clisee goale ("glow up", "self-care", "in lumea de azi"), fara ton de reclama.
- [ ] Diacritice corecte in tot textul care apare pe imagini.
- [ ] **Suna ca o prietena care povesteste** si are sens citit de un om care nu o cunoaste (Andreea, 2026-10-11; `GRESELI-CARE-NU-SE-REPETA.md`).

- [ ] **Nu doar pentru algoritm (profil sec.9, 2026-10-06):** postarea are un motiv pentru public sau pentru obiectivul din profil; nu urmareste doar o tendinta.

## 3. Carusel (in plus fata de 1-2)

- [ ] **Firul:** coperta poate anunta CATE sunt ("5 greseli"), nu CE urmeaza; acelasi cuvant pe tot setul;
      rezumatul are titlu; intrebarea finala numeste exact la ce raspunzi. Test: coperta + ultimul
      slide se inteleg singure. *(2026-09-23: "Care dintre ele e a ta?" — neclar.)*
- [ ] **Retentie (Andreea, 2026-10-11):** caruselul e atat de interesant (prin continut) incat cineva vrea sa vada toate pozele; slide-ul 2 da un raspuns util complet. **Fara „Urmeaza…” pe imagini si fara intrebarea pentru comentarii mutata pe coperta.**
- [ ] Fiecare slide are o imagine reala (fata, piele, produs, textura, mana) — niciun slide cu
      iconita pe fundal plat. *(2026-09-23: v1 "nu e asa wow".)*
- [ ] **Re-hook** (regulă din curs, aprobată de Andreea 2026-09-30: „fă reguli din toate”): un slide din mijloc redeschide curiozitatea prin conținut (surpriză, contrast), nu prin anunț scris; ultimul slide spune următorul pas (o acțiune).
- [ ] Compozitii diferite, nu acelasi tip de doua ori la rand; un slide gresit vs corect doar unde se potriveste ideii (A5, 2026-10-13).
- [ ] Obiectele-subiect au forme diferite (nu doua "picaturi"). *(2026-09-23.)*
- [ ] Fiecare prompt de imagine: "o singura imagine, nu colaj", 4:5, realism, "nu schimba
      trasaturile fetei" cand apare fata.

## 3b. Textul caruselului, inainte de generarea imaginilor (cerere Andreea, 2026-10-11)

### Audit de copywriting pentru carusele (Andreea, 22.10 — regulile ei, textul ca atare)
**Se aplică textului de pe fiecare slide al caruselului, înainte de imagini.** Cine verifică ce: punctul 1 și 2 = `evaluator-romana`; punctul 3 = `paznic-reguli` (și `agent-carusel` la scriere); punctul 4 = `corector-logica` (cu 4c din `context/limba_romana_beauty.md`); punctul 5 = `verificator-fapte`. `agent-carusel` le respectă de la scriere.

**1. Corectitudine gramaticală și exprimare**
- Identifică greșelile de gramatică, ortografie, punctuație și exprimare.
- Verifică dacă textul sună natural, fluent și firesc în limba română.
- Elimină repetițiile, formulările rigide și traducerile literale care nu sună natural.
- Verifică scrierea corectă a denumirilor produselor, brandurilor, ingredientelor și termenilor din beauty.

**2. Ton și stil editorial**
- Verifică dacă textul are un ton feminin, modern, rafinat și specific universului beauty, fără să devină artificial sau exagerat de comercial.
- Elimină clișeele, formulările generice și expresiile care sună ca o reclamă obișnuită.
- Asigură un echilibru între un ton prietenos, informații utile și o prezentare estetică a produselor.

**3. Consistență cu identitatea**
- Verifică dacă toate textele susțin aceeași identitate vizuală și editorială.
- Asigură coerența între carusele despre skincare, makeup, produse noi, recomandări, comparații și rutine de beauty.
- Evită schimbările bruște de ton, de la elegant și informativ la agresiv comercial sau excesiv de familiar.
- Verifică dacă mesajele se potrivesc unui brand de beauty content, nu unui magazin online sau unui brand care produce propriile cosmetice, dacă acest lucru nu este explicit.

**4. Claritate și utilitate pentru cititoare**
- Verifică dacă ideea fiecărui slide se înțelege din prima lectură.
- Identifică formulările vagi, ambigue sau prea tehnice.
- Asigură-te că cititoarea înțelege ce este produsul, ce caracteristici are și de ce ar putea fi relevant pentru ea.
- Adaptează explicațiile la publicul interesat de machiaj și skincare, fără să presupui că toate cititoarele au cunoștințe avansate despre ingrediente sau tehnici.
- Păstrează informațiile utile și elimină detaliile care nu contribuie la mesajul slide-ului.

**5. Corectitudinea informațiilor despre beauty**
- Verifică dacă afirmațiile despre ingrediente, formule, beneficii, mod de utilizare și rezultate sunt corecte și susținute de surse credibile, atunci când este necesar.
- Nu inventa beneficii, ingrediente, concentrații, rezultate sau caracteristici ale produselor.


- [ ] **Slide ca ecran (Andreea, 22.10):** fiecare titlu si text de slide se inteleg singure, fara imagine si fara slide-urile vecine; fara titluri-notita, adjective substantivate sau cuvinte scurtate (`context/limba_romana_beauty.md`, 4c; verifica `evaluator-romana` si `corector-logica`).

Textele se verifica **inainte** ca Andreea sa genereze pozele (generarea costa timp; textul se repara ieftin). Analiza o face `corector-logica` pe criteriile de mai jos, slide cu slide (fisa lui), verdict GATA DE GENERAT / DE REPARAT (= CLAR / NECLAR; același verdict, două denumiri):

- [ ] **Flux:** fiecare slide continua ideea anterioara; fara salturi, repetari sau informatii lipsa.
- [ ] **Hook:** promisiunea din primul slide e sustinuta de restul caruselului.
- [ ] **Coerenta logica:** fara contradictii de sens intre slide, caption si TikTok (cifrele si faptele le verifica `verificator-fapte`, 22.10).
- [ ] **Promisiuni absolute (22.10):** „garantat”, „cel mai bun”, „mereu” semnalate doar ca logica/claritate; sustinerea in `knowledge/` o verifica `verificator-fapte`.
- [ ] **CTA:** ultimul slide are un CTA clar, potrivit cu ce a promis caruselul.
- [ ] **Argumentul se ține (2026-10-11):** fiecare verdict decurge din propoziții anterioare; fraze întregi, în română vorbită, fără fragmente de șablon, fără întrebări fără complement, fără sensuri duble. Rolul echipei = creatori de conținut, nu generatori de text.
- [ ] **Lungime (2026-10-11, Andreea):** NU mai exista limita de cuvinte pe slide. Logica are prioritate: textul e cat are nevoie ca motivul sa se vada. Se taie doar ce nu adauga nimic (repetari), nu ca sa intre intr-un numar; slide-ul ramane lizibil pe telefon.

## 4. Poza / portret

- [ ] 4:5 pentru feed (9:16 doar la Stories/Reels). *(2026-09-22.)*
- [ ] Textura reala a pielii ceruta explicit — nu "piele impecabila". *(2026-09-22.)*
- [ ] Haina: vezi punctul cu registrul `context/haine_folosite.md` (articol si culoare nerepetate); machiajul difera de ultimele 2-3 poze din log (exceptie: produsul subiect).
      *(2026-09-22: roz + nude la fiecare poza.)*
- [ ] Machiajul porneste de la `knowledge/profil_frumusete.md`, fara eyeliner grafic.

- [ ] La produse reale: promptul interzice explicit orice alt cod/text pe ambalaj in afara celor din poza incarcata.
      *(2026-09-24: "120C" inventat de ChatGPT pe Rare Beauty.)*
- [ ] **Produsele din imagini sunt produsele reale ale Andreei** (din `produse_incercate.md`, cu poza
      de referinta) — niciun produs cosmetic generic fara brand; lipseste unul → alegi alt produs sau alt unghi (fara sa o intrebi). *(2026-09-25.)* **Doar la tipul EXPERIENTA/MIXT (Andreea, 2026-10-13: „Da”). La EDUCATIONAL imaginile arata texturi, aplicare si obiecte generice, fara marca si fara produsele ei (exceptie «X vs Y» intre produse numite de ea, 14.10: `content_agent/CLAUDE.md`, «Selectia informatiilor», pct. 6).**
- [ ] **Fiecare imagine cu produse e un prompt complet pentru ChatGPT** (exceptie: poza reala fara produs, loc/moment, ex. Kong — `reguli_imagini.md` §1) — niciun `[POZA MEA]`, nicio cerere ca
      Andreea sa fotografieze ceva. *(2026-09-24: "vreau prompturi pentru ChatGPT, nu fac eu nimic".)*
      *(Varianta B — poze reale cu text în editorul nativ — a fost cerută 30.09, apoi respinsă de Andreea 04.10: poza reală nu se mai propune. Metoda curentă: `context/reguli_imagini.md`.)*

## 5. Reel / Stories

- [ ] Reel 15-30s, doar avatar, text pe ecran pe fiecare cadru, voiceover curat fara adnotari.
- [ ] Stories: 2-3 frame-uri, pornesc de la un continut existent, max 1 emoji pe frame, fundal 9:16.

## 5b. Varianta TikTok (carusel / postare)

- [ ] Exista sectiunea "Varianta TikTok": titlu = scurt, într-o formulare diferită de coperta (nu o copiază; GRESELI 22, tone_of_voice.md), caption 1-2 propozitii, 3-5 hashtag-uri,
      melodie propusă marcată `[DE APROBAT]` (titlu + artist; existența o verifică Andreea în aplicație, verificatorul controlează doar marcajul; alternativă: sunet original) — Andreea, 2026-09-30: „vreau și melodie”. Imaginile sunt aceleasi.

## 5b-IG. Crestere pe Instagram (plan aprobat 2026-09-29)

- [ ] Prima fraza din caption-ul IG are cuvinte-cheie reale (ten gras; la EXPERIENTA/MIXT si produsele ei), in vocea ei, nu lista de cuvinte.
- [ ] Fraza de trimitere: optionala (E7, 2026-10-13; `tone_of_voice.md`, „Caption IG”); la caption-urile deja aprobate ramane la final.
- [ ] Exista alt text pentru fiecare imagine/slide.
- [ ] **Niciun comentariu fixat** pe TikTok *(Andreea, 2026-09-30: „nu vreau comentarii de fixat”)*; trimiterea la IG doar în bio și caption.
- [ ] *(test in curs, nu regula confirmata — profil/Andreea 2026-10-06; recomandare, nu motiv de respingere)* Coperta cu fata ei are prioritate la ce se posteaza pe IG. Devine regula doar cand exista date si decide Andreea.

## 5c. (scos 2026-09-30 — Threads oprit din 2026-09-27)

## 5d. Dupa publicare (amintire pentru Andreea)

- [ ] In livrare, la final: "Verifica dupa postare ca descrierea a aparut pe fiecare platforma."
      *(2026-09-25: caruselul cu fondul de ten a stat pe Instagram fara descriere.)*

## 6. Plan si evidenta

- [ ] **Citirea orchestratorului ca un om care vede postarea prima oara** (Andreea, 2026-09-30): slide cu slide; constatarile ii sunt spuse Andreei la livrare; firul nu se leaga → inapoi la agent.

- [ ] **Corectorul de logica (`corector-logica`) a raspuns CLAR (= GATA DE GENERAT)** inainte de livrare — textele se inteleg
      din prima si fiecare punct spune ceva nou. *(2026-09-26, cerut de Andreea dupa waterproof A si B.)*

- [ ] *(in fluxul simplu, dupa `corector-logica`, 22.10; `CLAUDE.md`, sectiunea „Echipa ca agenti separati”)* **`verificator-fapte` a raspuns CORECT** (produse, nuante, numere, coerenta intre slide-uri/caption/alt text/TikTok) inainte de aviz.
- [ ] **`verificator-imagini`** a comparat imaginile generate cu pozele reale (cand exista imagini) inainte sa se spuna „bun”.

- [ ] **`paznic-reguli` (sau `verificator`, in cazuri speciale) ruleaza inainte ca Andreea sa vada continutul.** *(2026-09-25: poza #5 si Stories B livrate fara verificator → review RESPINS dupa livrare.)*

- [ ] Ideea vine din `context/plan_continut.md` (planul activ aprobat, sau a dat-o Andreea explicit).
- [ ] Dupa livrare: salvat in `outputs/`, rand in `outputs/log.md` cu **Status: draft** (+ «Sfaturi/idei spuse», 3–5 cuvinte-cheie, scrise de executant), item marcat "facut" in plan.
- [ ] **Cand se schimba o regula** (in orice fisier din `context/` sau aici), treci prin aceasta lista
      toate randurile din log cu Status **draft** si repara-le — continutul nepublicat nu ramane pe
      reguli vechi. Cand Andreea spune ca a postat ceva, Status devine **publicat**.

## Imagini generate (regulile complete: `context/reguli_imagini.md`)
- [ ] Prompturile de imagine respecta metoda standard (`reguli_imagini.md` §2): produse din poza incarcata, aceeasi suprafata pe tot setul, „niciun alt cod/text pe ambalaje”.
- [ ] Imaginile primite de la Andreea sunt comparate de `verificator-imagini` cu poza reala, produs cu produs, in doua trepte (scris mare / scris mic), cu textele decupate si marite (GRESELI 23), INAINTE ca orchestratorul sa spuna „bun” (§5). Poza reala nu se propune ca rezerva la slide-urile cu produse (poza reala fara produs: exceptie, `reguli_imagini.md` §1).
