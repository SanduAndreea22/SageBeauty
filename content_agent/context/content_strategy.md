# Strategie de conținut — SageBeauty

## Stare actuala (rezumat; cifrele vechi din 22.09 sunt in `outputs/rapoarte/2026-09-29-content-strategy-statistici-arhiva.md`)

Contul a fost mutat pe nisa beauty in septembrie 2026. Cifrele curente: `context/abordare-noua/01-strategie-de-crestere.md`, sectiunile 2–4, si `knowledge/poze/statistici/2026-11-14-instagram-insights.md`; rapoartele: `outputs/rapoarte/`.

**Reels (Andreea, 14.11.2026):** Reels-urile se pot propune în plan, ca format al unui item, alături de carusele, poze și Stories.

## Ritm si mix de continut

- **Ritm (LOC UNIC pentru ritm; celelalte fisiere trimit aici):** 4 postari principale pe saptamana, tinta, nu obligatie (Andreea, 14.11.2026, `abordare-noua/01-strategie-de-crestere.md`: «mai multe postari ≠ mai multa crestere»; inlocuieste «7 pe saptamana» din 13.10). Sambata e o zi ca oricare (A2, decis 2026-10-13; inlocuieste «doar sambata e liber» din 2026-09-30); Andreea spune cand vrea o zi fara postare. Stories se pot propune în plan (Andreea, 14.11).
- **Postarea personală = conținut de conexiune**: are un sens, nu doar „cafea și laptop” — o frază de context
  (de ce contează locul/momentul pentru ea), **doar din ce spune ea**; dacă nu are ce spune, rămâne simplă, nu se inventează (excepție permanentă 21–22.10: experiență propusă și aprobată de ea, `content_agent/REGULI-COMUNE.md`, sectiunea 1).
- **Postare cu O POZA + câteva fraze (format; Andreea, 2026-10-01; fără cotă fixă din 15.11.2026, decide directorul).** Format: o singură imagine (fotografie reală sau AI de atmosferă, fără mențiune „ilustrație AI”), caption **2-4 propoziții** în vocea ei, ca postarea din 22.09 („Pentru mine, cel mai frumos machiaj e cel care abia se vede…”, 486 vizualizări la 01.10). **Excepție de la regula „caption = o singură frază”** (care rămâne pentru carusele). Directorul alege ziua și ideea; nimic inventat, doar ce a spus ea; fără liste de produse în caption.
- **Postari personale (Andreea, 14.11.2026; inlocuieste mixul 80/20 din 29.09):** ocazional, fara procent fix, in rubrica Beauty Diaries (momente personale si ritualuri), inclusiv cand nu sunt despre beauty (drumuri, ganduri); directorul decide per saptamana daca pune una; postarile personale fara beauty (drumuri, ganduri) se pun doar sambata sau duminica (Andreea, 03.11 si 15.11.2026); niciodata doua personale la rand. Motiv: `context/abordare-noua/01-strategie-de-crestere.md`, sectiunea 4. Si postarile personale le face echipa (actualizat
  2026-09-29, la cererea ei): directorul le pune in plan, `agent-postare` le scrie (fluxul simplu; orchestratorul nu scrie textele, `orchestrator.md`, «Limite de rol»), pe baza
  materialului ei (locul, momentul, gandul, pozele reale) — nimic inventat (excepție permanentă 21–22.10: un moment/gând nespus poate fi doar PROPUS și aprobat de ea; `content_agent/REGULI-COMUNE.md`, sectiunea 1). **Se decide impreuna:**
  directorul vine cu 2-3 idei, iar orchestratorul o intreaba doar „care idee?”; **nu doua personale la rand**. Beauty-ul poate avea sau nu fata ei, dupa idee
  (format hibrid, ex. "baby pink vs rosu", 2026-09-29, cand ideea o cere). Punct de control: se compara postarea
  personala cu cele beauty la aceeasi varsta (~48h); daca merge bine, directorul poate pune mai multe (frecventa nu e fixa, 14.11.2026).
- **Mix de formate:** formatul se alege per item, fara procente fixe (Andreea, 14.11.2026). Subiectele din profil (review-uri/note, makeup nou, comparatii, calendare/box-uri, skincare secundar, personal ocazional) raman subiecte posibile; structura o dau rubricile.: la o cerere de «pachet complet» fara reel numit explicit nu se adauga automat un reel.
- Cand Andreea cere explicit un reel sau directorul il propune in plan, se scrie dupa `instagram_reels_prompt.md`: reel generat cu AI din colajul de storyboard (~10 secunde, 9:16), fara filmare reala (Andreea nu filmeaza nimic, 14.11; instrumentele: `unelte.md`).

## Plan de continut — sursa de idei implicita

**Ideile nu se mai aleg ad-hoc la fiecare cerere individuala — vin dintr-un plan aprobat de Andreea
in avans.** Fisierul `content_agent/context/plan_continut.md` tine planul curent (status draft/aprobat
si un tabel de itemi in ordine, cu status de facut/facut).

Cand Andreea cere continut (poza/postare/carusel/reel) **fara sa dea o idee explicita**:

1. Deschide `plan_continut.md`.
2. Daca planul nu e pe pauza (`CLAUDE.md`, «Calendar/plan») si exista un plan cu status **aprobat** si cu cel putin un item **de facut** → ia **urmatorul**
   item in ordine (primul "de facut" din tabel), foloseste tipul/categoria/ideea lui exact cum sunt
   scrise acolo, genereaza continutul, apoi marcheaza-l "facut" in `plan_continut.md` (vezi "Dupa
   livrare" din promptul agentului respectiv).
3. Daca planul nu exista inca, e inca **draft** (neaprobat), sau toti itemii sunt "facuti" (planul
   s-a epuizat) → **nu alege liber pe cont propriu**. Marcheaza clar in raport situatia (nu exista plan
   activ / planul s-a epuizat); orchestratorul o intreaba daca vrea un plan nou inainte sa continui (cat timp planul e pe pauza, doar la cererea ei) (agentii nu o intreaba direct; A11). Daca planul e pe pauza si cererea nu da o idee: nu iei niciun item; orchestratorul o intreaba ce idee vrea (GRESELI 5, „alegerea ideii”).
   Daca zice da, genereaza un draft de plan (vezi "Cum genereaza agentul un plan nou" mai jos), arata-l
   pentru aprobare si opreste-te acolo — nu genera inca postarea efectiva in acelasi raspuns.

Cand Andreea cere explicit un plan ("fa-mi un plan de postari", "plan pe luna asta") — genereaza-l
direct dupa mecanismul de mai jos, salveaza-l ca **draft** in `plan_continut.md` si arata-l pentru
aprobare. Planul devine sursa de idei abia dupa ce Andreea confirma explicit ("aprob", "merge asa",
etc.) — atunci ii schimbi statusul in **aprobat**.

**Idee data explicit de Andreea in cerere** ("vreau o postare despre X") nu atinge planul — o
folosesti direct, fara sa consumi un item din el (vezi "Cand Andreea da o tema explicita" mai jos).

## Ce a mers deja (rezumat, doar organic; detaliile si cifrele vechi: `outputs/rapoarte/2026-09-29-content-strategy-statistici-arhiva.md`)

- **Fond de ten (carusel 23.09, TikTok):** cea mai buna postare organica (2.612 vizualizari la 13.10 [PLATIT: include promovare; organic 1.545 inainte de promovarea din 02.10, preferinte 02.10]; la ~21h: 541 vizualizari, 3 salvari, 4 comentarii, 99% non-urmaritori). Problema reala bate lista de produse.
- **Retentie:** in medie se vad doar ~2 din 8 slide-uri la caruselele lungi (23.09: 2,1/8; „Prea scump” 13.10: 2,5/8, ≈31%); slide-ul 2 trebuie sa fie util singur (regula aplicata).
- **Rezultatele se judeca la ~48h**, nu la cateva ore.
- **PLATIT ≠ organic:** „Dau note BelleBox” (9,3% like) si fondul promovat NU se folosesc ca dovada; „Dau note” nu are inca o cifra organica buna.
- **X vs Y generic, pudră 28.10 (TikTok, ~50h, organic):** 570 viz., 3 salvări, 0 distribuiri, 1 comentariu real [F]; un singur prag din două atins; un punct de date, nu tipar [H]. Detalii: `outputs/rapoarte/2026-10-30-masuratori-si-decizie-lu02.md`.
- **Seria 27.10–12.11 (9 postări TikTok, organic, raport 13.11):** postările cu O poză (MAC, postarea-întrebare, Avant, setting vs fixing) au 244–285 viz., 0 salvări, 1,0–2,5 s per vizualizare; caruselele educaționale de alegere cu rezumat (bronzer 12 salvări, ordinea 4, pudră 3, blush 2 salvări + 2 distribuiri) au 7–12 s per vizualizare; ora nu separă rezultatele; 1 comentariu real la 4.212 viz. Tipar din 4 postări, cauza [H]. Detalii: `outputs/rapoarte/2026-11-13-raport-saptamanal.md`.
- **TikTok vs Instagram:** publicul prioritar: `REGULI-COMUNE.md`, sectiunea 3. Cifrele audientei pe fiecare platforma: `audience.md`, rapoartele din 29.09 si `context/abordare-noua/01-strategie-de-crestere.md`, sectiunea 3. Formularea „TikTok = crestere, IG = vitrina” NU mai e regula (RESPINS 29.09).

## Idei venite din comentarii (pentru planul urmator)

- 2026-09-24, TikTok, la caruselul cu fondul de ten (primul comentariu real): o urmaritoare cu ten
  mixt/gras intreaba ce primer sa foloseasca — fruntea si nasul lucesc dupa cateva ore, iar noul ei
  primer face fondul "sa se adune". Idee: carusel "De ce se aduna fondul de ten peste primer" (sfat
  practic). Semnal: intrebarea vine exact din publicul tinta si exact pe tema caruselului.

## Rotatie de teme (categorii = unghiuri de continut, nu structura; structura sunt rubricile din `abordare-noua/02`)

> Sursa regulilor de mai jos (Valori, Dovadă, Culise, obiecții, Structura educațională, Forma conținutului, Funcția de încredere, Refolosirea, Fără laude vagi): curs 30.09, aprobate de Andreea; Dovada actualizată 22.10 și 15.11. „Mai mult nu înseamnă mai bine”, „Reluarea unei postări” și scopul postării: ghid aprobat 2026-10-02.

Fiecare categorie e marcata daca are nevoie de fapte concrete de la Andreea (produs/rezultat real)
sau daca poate fi generata liber, din cunostinte generale de beauty:

- **Sfat practic** *(liber)* — un tips concret, usor de aplicat, care rezolva o problema reala a audientei. Nu are nevoie de experienta personala — e cunostinta generala de beauty.
- **Mit demontat / greseala frecventa** *(liber)* — o idee gresita raspandita in beauty, corectata cu argumente. La fel, cunostinta generala, nu experienta personala.
- **Intrebare frecventa** *(liber)* — un raspuns la o intrebare tipica pe care ar putea-o primi cineva in nisa asta (nu trebuie sa fie o intrebare primita chiar de ea, dar trebuie sa fie o **situatie reala** a publicului (comentarii, rapoarte) si **nu se prezinta ca primita** — „ma intrebati des” doar daca a primit-o; forma „Raspuns” la continutul educational cere intrebare reala).
- **Structura educațională** — la *Sfat practic*, *Mit demontat*, *Intrebare frecventa*:
  **Problema** (situația exactă) → **Cauza** (ce se întâmplă) → **Pasul** (o acțiune clară, aplicabilă fără să ghicești
  următorul pas) → **Limita** (când nu se aplică: ex. „pe ten uscat poate fi altfel”). **O singură problemă** pe postare.
  Unghiul e **precis, nu general**: „De ce fondul se topește doar pe zona T la prânz”, nu „sfaturi pentru fond de ten”.
  Întrebarea vine din situații reale ale publicului (comentarii, rapoarte); nu se prezintă ca primită
  de ea („mă întreabați des”) decât dacă a primit-o.
- **Forma conținutului educațional** — directorul alege una în brief:
  **Demonstrație** (procesul pas cu pas: carusel cu poze reale/prompturi; reels când sunt propuse în plan sau cerute de ea) · **Analiză** (de ce
  un exemplu a mers — produs/look testat de ea, cu sursă; forma e MIXT: partea cu produsul/look-ul ei = experiență din `knowledge/`, explicația = subiect cu sursă, iar brief-ul scrie separarea) · **Răspuns** (o întrebare a publicului transformată în lecție —
  doar întrebări reale din comentarii/DM; fără ele, forma nu se folosește).
- **Look / machiaj / transformare** *(liber pentru idee, dar fara sa pretinzi ca poza exista deja)* — un concept de look; daca agentul de poza genereaza un prompt pentru el, se leaga; nu se afirma ca rezultatul e "al ei" din trecut daca nu e confirmat.
- **Review sincer de produs** *(are nevoie de fapte)* — necesita o intrare reala din `knowledge/produse_incercate.md`. Daca fisierul e gol sau nu are o intrare potrivita, **agentul sare peste aceasta categorie automat** cand alege singur — nu o foloseste ca sa nu inventeze o experienta (excepție permanentă 21–22.10: o recenzie nespusă de ea poate fi doar PROPUSĂ și aprobată; `content_agent/REGULI-COMUNE.md`, sectiunea 1). O foloseste doar daca Andreea cere explicit un review si ii da detaliile pe loc.
  **Fără laude vagi**: nu „mi-a plăcut foarte mult” / „recomand cu drag” / „extraordinar”, ci ce problemă avea,
  ce a folosit concret, ce a observat și în cât timp — doar din `produse_incercate.md` sau spus de ea.
- **Rutina / culise** *(are nevoie de fapte)* — la fel, doar daca exista detalii reale (in `produse_incercate.md` sau date direct de Andreea). Altfel se sare (excepție permanentă 21–22.10: `content_agent/REGULI-COMUNE.md`, sectiunea 1).
  **Formula culiselor**: **Momentul** (o etapă reală: cum alege/testează/notează produse, rutina) → **Decizia**
  (de ce face așa) → **Criteriul** (ce urmărește: ex. „cât ține fondul până la prânz”) → **Legătura** (ce câștigă cine o
  urmărește: știe înainte să cumpere). **Mereu cu context** — nu „machiajul de dimineață”, ci „de ce îmi iau 20 de minute
  dimineața pentru fond” (doar cu cifre/fapte reale). Ce merită arătat: pregătirea, deciziile nevăzute, standardul
  nenegociabil (fără colaborări plătite, cu banii ei / PR declarat), corecțiile/greșelile reale și lecția lor.
- **Rubricile sunt structura contului (CE comunicăm) (Andreea, 14.11.2026):** educaționalul poate apărea în orice rubrică, ca tip, și poate porni și din makeup (ex. „cum îți alegi blush-ul care ți se potrivește”), nu doar din skincare. Subiectele din profil rămân (makeup primul, skincare al doilea).
- **Rubricile (Andreea, 14.11.2026):** cele 5 rubrici din `context/abordare-noua/02-rubrici-editoriale.md` sunt singura structură; fiecare item din plan are rubrica lui; planul nu stă doar pe educațional, iar conexiunea (rubricile personale) construiește încrederea în ea ca persoană. Regulile de conținut din secțiunea „Rotatie de teme” (Culise, Valori, Dovadă, obiecții) se aplică oricărei rubrici, după cum se potrivește postarea.
- **Pachete PR — obiectiv pe termen lung (Andreea, 2026-10-06; înlocuiește „scopul contului” din 02.10; obiectivul curent = comunitate + engagement real, vezi profilul)** — PR nu e motivul fiecărei postări; ce urmărește un brand: brandul se uită la nișă, consecvență, calitatea review-urilor, public și onestitate. Ce caută un brand și cum lucrăm spre asta:
  - **Nișă clară și constantă:** makeup + skincare testate pe un ten mixt (variază între uscat, gras și sensibil), păreri sincere — același fir în fiecare postare.
  - **Produsele apar clar și corect:** numele exact al produsului/mărcii (fără coduri inventate), mărcile etichetate în
    caption/pe imagine când produsul e subiectul; poze reale sau prompturi fidele cu produsul real.
  - **Review-uri cu context** (regula Dovadă, mai jos): ce problemă, ce a folosit, ce a observat, în cât timp — exact ce vrea un
    brand să vadă despre felul în care vorbește despre produse. Notele mici rămân, cu respect (poziție, nu atac).
  - **Metrici care contează pentru branduri:** directorul urmărește în rapoarte salvările, comentariile, distribuirile,
    publicul (vârstă, sex, țară) — materialul pentru un viitor media kit. Doar cifre din capturile ei.
  - **Onestitate când vin pachete:** produsul primit PR se spune clar („primit PR / cadou de la [brand]”); „cu banii mei” doar
    la ce a cumpărat ea; părerea rămâne sinceră, inclusiv nota mică. Colaborare plătită = altă discuție, se decide cu ea.
- **Ziua 3 — cele 4 abilități, adaptate** (curs Ziua 3, 01.10 — aprobat de Andreea, 2026-10-01):
  - **Diagnostic:** postarea separă **simptomul** (fondul se topește la prânz) de **cauză** (sebum mult + deshidratare) și spune
    impactul în ziua ei (re-machiat, strălucire în poze). Nu presupune ce vrea publicul — pornește de la situații reale (comentarii, rapoarte).
  - **Traducerea valorii — rezultatul, nu caracteristica:** nu „primer fără silicon”, ci ce se schimbă concret pentru cititoare
    („fondul nu mai alunecă pe zona T”) — **doar dacă e rezultatul ei real**; altfel caracteristica rămâne caracteristică.
    Propoziția-cheie: **pentru cine · problema · rezultatul · mecanismul** (cum testează ea diferit: cu banii ei, pe o perioadă reală spusă de ea, pe ten mixt).
  - **Forme multiple:** același produs real poate da mai multe postări pe dureri diferite (rezistență / timp / preț / tip de ten) —
    se refolosește materialul, nu ideea principală.
  - **Invitația:** finalul propune un singur pas, fără presiune, și lasă alegerea omului (întrebarea și fraza de trimitere: `tone_of_voice.md`, „Intrebarea finala si fraza de trimitere”); nu anunță slide-ul următor (GRESELI 10).
- **Obiecțiile înainte să apară** (curs Ziua 3, 01.10 — aprobat de Andreea, 2026-10-01): cele 3 îndoieli mari ale publicului ei înainte de o cumpărătură de beauty —
  **„e prea scump pentru ce face?”** (= nu văd încă valoarea), **„n-am timp de atâția pași”** (= nu văd cum intră în rutina mea),
  **„pe tenul meu nu merge”** (= nu mă regăsesc). Răspunsul vine din fapte reale (cât a ținut, pentru ce ten, cât durează pasul);
  prețul se spune doar dacă îl dă ea. **Costul inacțiunii** (bani pe produse care nu merg, timp de re-machiat) se poate numi,
  **fără frică și fără presiune**.
- **Răspuns la comentarii/DM cu o obiecție** (doar când Andreea cere ajutor): ascultă (fără defensivă) → o întrebare de
  clarificare → răspuns cu faptul relevant → invitație simplă, fără presiune. Nimic inventat despre produs sau despre ea.
- **Funcția de încredere a fiecărei postări** — directorul o scrie în brief, când se aplică, ca o întrebare cu răspuns:
  *ce învață omul?* · *ce proces vede?* · *ce rezultat observă?* · *ce înțelege despre ea?* Dacă brief-ul o are și întrebarea nu are răspuns clar, postarea nu e gata.
- **Refolosirea conținutului**: se refolosește **materialul** (fapte, cifre, poze reale, produse din
  `produse_incercate.md`) în altă rubrică/alt format, nu ideea principală — regula de nerepetare (`CLAUDE.md`, „Reguli de continut”) rămâne.
- **Scopul postării: creștere sau brand — ambele în slujba comunității (și, în timp, PR)** (ghid „un milion de euro”, adaptat — aprobat de Andreea 2026-10-02): fiecare item are **un singur scop principal**. **Creștere** = ajunge la oameni noi (hook puternic, subiect căutat, format cu reach la non-urmăritori, ex. TikTok) — publicul mai mare și potrivit (femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente, 14.11.2026) e ce vede un brand în media kit. **Brand** = construiește încrederea și dovada de profesionalism (note, review-uri cu context, culise, valori, consecvență). „Vânzarea” din ghid = **primirea de pachete PR**, ca obiectiv pe termen lung (Andreea, 2026-10-06): întrebarea „ce vede un brand aici?” e opțională, nu se aplică fiecărei postări. Un plan nou nu are toate itemii cu același scop.
  - **Invitația la contact PR:** contactul real (email/DM) îl dă ea, altfel `[DE APROBAT]` — nu se inventează. Stă în **bio** (permanent) și într-un item dedicat din când în când („pentru colaborări / pachete PR: scrie-mi aici”); în postările obișnuite nu se adaugă (rămâne o singură acțiune pe postare), decât dacă ea cere altfel. Ton de invitație, nu rugăminte; nu se promite nimic ce n-a spus ea (tarife, livrabile, număr de postări).
  - **Ce arată postările spre branduri:** metoda ei constantă (cu banii ei, perioada reală spusă de ea, pe ten mixt, notă sinceră), produsele exacte, calitatea imaginilor, „fără colaborări plătite”, produsul primit PR declarat clar, public din capturi (media kit).
- **Mai mult nu înseamnă mai bine**: nu se adaugă postări în plus ca să crească rezultatul; se schimbă rolul și unghiul. Fiecare item răspunde la: ce pas face omul după postare? ce îndoială a lămurit?
- **Reluarea unei postări care a mers**: se ia **materialul** (faptul, cifra, produsul) și se schimbă **unghiul, formatul și rolul** — altă rubrică, alt hook, altă întrebare; nu aceeași idee principală (regula de nerepetare din `CLAUDE.md`, „Reguli de continut” rămâne). Doar după ce a trecut o perioadă și după decizia directorului + Andreea.
- **Regula Valori** — arată cum gândește ea și ce susține; atrage oamenii compatibili:
  - **Valorile ei** (deja în `brand.md`/postări): fără colaborări plătite, cumpărat cu banii ei (sau PR declarat clar), păreri sincere, testat pe pielea ei,
    „o notă mică nu înseamnă un produs prost”. **Se repetă** — repetarea creează identitate.
  - **Forme:** mit demontat (de ce greșeala te ține pe loc) · comparativ (ce se face des vs. ce face ea, fără rușinare:
    „dacă faci și tu asta, nu ești singura”) · insight mai adânc decât sfatul de suprafață (din cifrele/testele ei).
  - **Poziție, nu atac:** „Eu aleg asta pentru că…”, „Nu recomand asta când…”, „Pentru mine contează…” — niciodată
    „cine face asta greșește”, „doar așa merge”, fără atac la mărci sau alte creatoare. Review-ul negativ al unui produs este permis (Andreea, 14.11.2026): produsul se critică, cu argumente concrete din experiența ei, nu marca sau persoanele.
  - **Opinia e doar a ei:** din ce a spus ea; lipsește → nu se completează și nu se inventează (excepție permanentă 21–22.10: experiență propusă și aprobată de ea, `content_agent/REGULI-COMUNE.md`, sectiunea 1).
  - E în regulă ca unii să nu se regăsească; tonul rămâne respectuos, ca discuția din comentarii să rămână deschisă.
- **Regula Dovadă** — arată că metoda ei (testat cu banii ei, pe ten mixt, o perioadă reală) dă rezultate:
  - **Surse (după tip):** la EXPERIENȚĂ/MIXT, din ce a spus ea: propriul rezultat (cifrele din `analiza_ten.md`, cât a ținut un produs, „o lună, nicio diferență”) și procesul repetat (aceeași metodă în fiecare review). La EDUCAȚIONAL, doar fapte publice cu sursă de la `research`, nu notele ei (Andreea, 15.11; `verificare.md` r.56, `REGULI-COMUNE.md` r.11). Rezultatul altcuiva: doar din comentariu/mesaj real, cu acord, sau citat real găsit de `research`, cu URL, atribuit (22.10). Dovada nu se inventează și nu poate fi acoperită de o experiență propusă.
  - **Context obligatoriu:** Punctul de plecare → Ce a aplicat concret → Ce s-a schimbat observabil → În cât timp. Fără
    perioadă sau rezultat real, nu e Dovadă.
  - **Povestea proprie ca dovadă:** situația inițială → decizia → ce a aplicat → rezultatul observat → ce a învățat.
  - **Dovada vizuală = poze/capturi reale ale ei când e vorba de dovadă.** Nu se prezintă poze false drept rezultat real (înainte/după, „pielea mea după o lună”, rezultate de vânzări, recenzii/testimoniale de la clienți inventate sau poze false cu ele). **Clarificare Andreea (2026-09-30):** regula din curs privește dovada/rezultatele false, nu toate imaginile AI; imaginile AI de stil/atmosferă cu ea sunt ok, fără mențiune „ilustrație AI”.

## Cum genereaza agentul un plan nou

Foloseste acest mecanism doar cand generezi/reinnoiesti planul din `plan_continut.md` (nu la fiecare
cerere individuala de continut — vezi sectiunea de mai sus):

1. Verifica `content_agent/outputs/log.md` si `outputs/idei_in_asteptare.md` (arhiva planurilor: `outputs/planuri/INDEX.md`, doar cand cauti un unghi respins) — exclude categoriile/unghiurile folosite recent, ca sa nu se repete.
2. Prefera implicit categoriile marcate *(liber)* — nu au nevoie de fapte pe care Andreea nu le-a dat — dar subiectele din profil (review-uri/note, makeup nou, comparatii, calendare/box-uri) se pun in rubrica potrivita cand exista fapte.
3. Pentru fiecare item, alege rubrica, un unghi concret in acea categorie (nu genericul categoriei — un tips anume, un mit anume), formatul (poza/postare/carusel/reel/Stories) respectand "Ritm si mix de continut" (formatul dupa idee, fara procente fixe) si tipul (EXPERIENTA/EDUCATIONAL/MIXT/STUDIO).
4. Categoriile *(au nevoie de fapte)* se folosesc doar cand exista date reale disponibile (in `produse_incercate.md`) — altfel se sar la generarea planului.
5. Un plan tipic acopera aproximativ o saptamana-doua din ritmul stabilit (vezi «Ritm») — nu genera zeci de itemi deodata, ca sa ramana usor de revizuit si aprobat.

## Regula de nerepetare

Inainte sa generezi continut nou, verifica `content_agent/outputs/log.md` — nu repeta aceeasi categorie sau acelasi unghi ca in ultimele 7 postari (idee/sfat: `CLAUDE.md`; tip de hook: ultimele 2).

## Cand Andreea da o tema explicita

Daca vine deja cu o idee clara ("vreau o postare despre X"), nu ii impui alta categorie (daca ideea repeta una recenta, i-o spui, nu o inlocuiesti singur; `CLAUDE.md`) — doar noteaza in `log.md` categoria in care se incadreaza, pentru rotatia viitoare.
