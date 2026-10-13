# Poza — Rutina mea pe zone · sprâncene: rutina corectă, pas cu pas (item #5a din plan) — runda 6
>
> **Runda 6 (2026-09-27):** caption TikTok — "primii doi sunt și în rutina mea zilnică" mutat la inceput (reformularea corectorului), ca sa nu para parte din pasul 3.
>
> **Imagine generata (2026-09-27), verificata de orchestrator:** `outputs/poze/imagini/2026-09-27-rutina-zone-sprancene.png` — text exact, eticheta seriei, cifre 1-2-3 pe produsele corecte (Brow Freeze, Brow Powder Duo, Brow Wiz), pensula ABH cu spoolie, pensula Notino cu capatul plat alb-gri la spranceana; niciun cod inventat. Minor acceptat: literele "NOTINO" usor deformate pe maner.

> **Runda 5 (2026-09-27), doar corecturile cerute:**
> - Verificator (RESPINS): caption-ul TikTok e redus la 2 propozitii (pasii + ordinea ei, apoi
>   intrebarea da/nu); linia de verificare e corectata.
> - Corector (NECLAR): "la începutul sprâncenei" in loc de "în față"; "Anastasia Beverly Hills (ABH)"
>   la prima aparitie pe IG si TikTok, iar pe Threads "Anastasia Beverly Hills"; Story cu "Scrie-mi
>   «da» sau «nu»". Nu am adaugat nimic la citatul Brow Wiz.
> - Restul e neschimbat fata de runda 4.

> Item #5a din `context/plan_continut.md`. Rescris complet dupa **runda 2 a brief-ului**
> (`outputs/arhiva/briefuri/2026-09-27-item-5a-sprancene.md`), in urma schimbarii de directie a Andreei ("o
> rutina corecta, nu neaparat ce folosesc eu", cu Brow Wiz inclus), si dupa
> `prompts/instagram_photo_prompt.md`.
> Pasii sunt din ghidurile oficiale ABH (`produse_incercate.md`, "Rutina corecta de sprancene cu
> produsele ei — dupa ABH") si se scriu ca "cum se face", nu ca "eu fac asa". Notele si citatele ei
> apar la fiecare pas.
>
> **Pastrat din review-urile anterioare:**
> - Brow Freeze = "ceara de sprâncene" ("Brow Styling Wax"), nu gel.
> - Pensula Notino are firele capatului plat alb-gri; doar spirala e neagra.
> - Eticheta seriei nu are numar.
> - Citatele intre ghilimele sunt exacte.
> - Threads are maximum 2 propozitii.
> - Andreea nu primeste nicio cerere de munca in plus (nici decupare, nici poze noi).
> - Pasul urmator e o singura propunere.
> - Formularea "aceeași tânără din poza 1" nu poate fi citita gresit.

## Pentru Andreea — ce poze incarci in ChatGPT si in ce ordine

Incarci **5 poze**, exact in ordinea asta, pentru ca promptul se refera la ele prin numar. Sunt deja
toate in repo, deci nu trebuie sa faci nimic altceva:

1. **Poza ta de referinta** (fata ta, cea pe care o folosesti mereu).
2. `content_agent/knowledge/poze/abh-brow-freeze-deschis.jpg`: Brow Freeze, borcanul cu ceara si capacul auriu-roze.
3. `content_agent/knowledge/poze/abh-brow-powder-duo-deschis.jpg`: Brow Powder Duo deschis, cu cele doua nuante.
4. `content_agent/knowledge/poze/abh-brow-powder-duo-ash-brown-si-brow-wiz.jpg`: pentru creionul Brow Wiz.
5. `content_agent/knowledge/poze/pensule-sprancene-notino-abh.jpg`: ambele pensule (Notino argintie, ABH neagra).

**Nu incarca** `abh-brow-freeze-eticheta.jpg`, ca sa nu apara coduri pe ambalaj. Promptul ii spune deja
lui ChatGPT ce sa ia din fiecare poza si ce sa ignore.

PROMPT DE POZA (gata de copy-paste in ChatGPT, cu cele 5 poze atasate in ordinea de mai sus):
Nu schimba trăsăturile feței: fața este exact cea din poza 1 (ochi albaștri, păr blond, ten deschis-mediu), fără nicio modificare a formei ochilor, a nasului, a frunții sau a structurii sprâncenelor. Din pozele atașate folosește doar obiectele numite aici, reproduse fidel (formă, culoare, material, logo), și ignoră orice altceva apare în ele: din poza 2 doar borcanul ABH Brow Freeze, din poza 3 doar paleta ABH Brow Powder Duo, din poza 4 doar creionul ABH Brow Wiz, din poza 5 ambele pensule. Pe ambalaje nu apare niciun alt cod, număr sau text în afara celor scrise aici și nu se adaugă niciun alt produs sau obiect. O singură imagine, nu colaj. Fotografie ultrarealistă, format vertical 4:5, împărțită în două zone clare. Sus, pe aproximativ două treimi din imagine: prim-plan strâns pe zona sprâncenei; aceeași tânără din poza 1 stă la o măsuță de machiaj, întoarsă trei sferturi spre stânga, spre o fereastră care nu se vede în cadru; cadrul prinde fruntea, o sprânceană și ochiul de sub ea, tâmpla și o parte din obraz; fața ocupă partea dreaptă, iar în stânga-sus se vede doar un perete neted, crem-piersică, ușor estompat. Pielea are textura naturală a pielii reale: pori vizibili pe frunte și pe obraz, fire fine de puf pe tâmplă, mici imperfecțiuni și nuanțe naturale de culoare, o ușoară asimetrie a feței, fără finish plastic, netezit sau airbrushed. Părul blond e dat pe spate și prins lejer la ceafă, cu câteva fire subțiri libere lângă tâmplă, ca fruntea și sprânceana să rămână libere. Sprânceana arată rezultatul complet: fire periate în sus și fixate (efectul unei ceri transparente, fire individuale vizibile, nelipite într-o masă), umplute natural cu pudră maro cenușie (ash brown), o nuanță mai deschisă la începutul sprâncenei și una puțin mai închisă de la arc spre coadă, estompat, cu câteva fire fine definite discret în zonele rare, fără contur desenat și fără margini dure. Restul machiajului e discret: ten uniform cu textura vizibilă, o urmă foarte fină de fard piersică-cald pe pleoapa mobilă, fără eyeliner, gene doar ușor curbate. Mâna ei dreaptă ține lângă sprânceană pensula dublă Notino din poza 5 (mâner metalic argintiu, subțire și lucios, cu „NOTINO” scris cu litere albe de-a lungul lui; la un capăt o pensulă mică și plată cu fire scurte deschise la culoare, alb-gri, la celălalt o periuță spirală neagră), cu capătul plat spre sprânceană, într-un gest ușor pe direcția firelor, fără produs vizibil pe pensulă; unghii scurte, naturale, cu ojă nude transparentă. Ca îmbrăcăminte se vede doar umărul și marginea gulerului unui pulover tricotat fin, caramel-camel, cu guler rotund și ochiuri vizibile. Jos, pe aproximativ o treime din imagine: marginea unei măsuțe din lemn deschis, în prim-plan, mai aproape de obiectiv și ușor neclară, cu exact trei produse așezate pe un singur rând, cu spații egale, de la stânga la dreapta: 1) borcanul ABH Brow Freeze din poza 2, închis — borcan mic, rotund, transparent-mat, cu ceara transparentă vizibilă prin pereți și capac rotund auriu-roze lucios pe care scrie doar „ANASTASIA” și dedesubt „BEVERLY HILLS”, cu litere negre; 2) paleta ABH Brow Powder Duo din poza 3, deschisă — compact rotund negru lucios, cu oglinda rotundă din capac ridicată în spate și cele două jumătăți de pudră mată vizibile, stânga maro-taupe mai deschis, dreapta maro-cenușiu mai închis; 3) creionul ABH Brow Wiz din poza 4 — creion subțire, negru, cu vârful fin retras, pe care scrie „BROW WIZ” cu litere auriu-roze și „ANASTASIA BEVERLY HILLS” cu litere auriu-roze, ca în poză. În fața celor trei produse, culcată orizontal, stă pensula neagră ABH din poza 5 — mâner negru, subțire și lucios, cu periuță spirală neagră la un capăt și cu „ANASTASIA BEVERLY HILLS” scris cu litere auriu-roze pe mâner. Lângă fiecare produs, puțin deasupra lui, stă o cifră mică într-un cerc crem cu contur fin terracotta și cifra scrisă în terracotta: 1 lângă borcan, 2 lângă paletă, 3 lângă creion; fără nume de pași și fără săgeți. Pe măsuță nu mai e nimic altceva: nicio cană, nicio floare, niciun alt produs. Lumină naturală de dimineață dinspre fereastra din stânga, caldă și moale, care cade lateral pe sprânceană și pe produse și scoate în evidență fiecare fir și textura pudrei, cu umbre moi spre dreapta; paletă caldă de crem, piersică, caramel și maro; aspect de viață reală, ca o poză făcută acasă, nu de reclamă. Text peste imagine, doar în zona liniștită a peretelui din stânga-sus, fără să atingă sprânceana, ochiul, mâna sau produsele: sus, un rând mic, subțire, cu litere sans-serif terracotta cald: „Rutina mea pe zone · sprâncene”; dedesubt, pe două rânduri, cu litere sans-serif îngroșate, maro-roșcat închis, destul de mari ca să se citească pe telefon: „Rutina corectă de sprâncene are 3 pași, iar pe al treilea îl folosesc doar uneori.” Scrie cu diacritice corecte, exact textul dat, fără alte cuvinte; textul ocupă cel mult o treime din imagine. Stil ultrarealist, foarte detaliat, rezoluție 4K, minimum de elemente în fundal, 4:5.

TEXT SCURT PENTRU DESCRIERE (Instagram) — HOOK: curiozitate
Rutina corectă de sprâncene are 3 pași, iar pe al treilea îl folosesc doar uneori. După ghidul Anastasia Beverly Hills (ABH): ceara Brow Freeze, pudra Brow Powder Duo, apoi creionul Brow Wiz pentru detalii, doar dacă e nevoie; primii doi pași sunt și în rutina mea zilnică, în aceeași ordine. Tu folosești și creion la sprâncene? 🤎

#sprancene #rutinasprancene #anastasiabeverlyhills

VARIANTA TIKTOK (aceeasi imagine, photo mode):
Titlu: Rutina corectă de sprâncene are 3 pași, iar pe al treilea îl folosesc doar uneori.
Caption: Pașii, după ghidul Anastasia Beverly Hills (ABH), iar primii doi sunt și în rutina mea zilnică: 1. ceara Brow Freeze, cu firele periate în sus; 2. pudra Brow Powder Duo, nuanța deschisă la începutul sprâncenei, cea închisă de la arc spre coadă; 3. creionul Brow Wiz pentru detalii, doar dacă e nevoie. Tu folosești și creion la sprâncene, „da” sau „nu”? 👇
Hashtag-uri: #sprancene #rutinasprancene #pudrasprancene #anastasiabeverlyhills #makeupromania
Comentariu fixat (il scrii tu imediat dupa publicare si il fixezi):
Notele mele pentru produsele din poză:
1. ABH Brow Freeze, ceară de sprâncene — 100/10: „Cel mai bun produs pentru sprâncene pe care l-am încercat până acum.”
2. ABH Brow Powder Duo, Ash Brown — 100/10: „Inițial nu mi-a plăcut deloc culoarea. După prima aplicare însă... m-am îndrăgostit de ea.”
3. ABH Brow Wiz, Soft Brown, creion — 6/10, îl folosesc doar uneori: „Este un produs bun, cu o precizie foarte mare... Însă pentru mine nu este indispensabil, prefer alte produse pentru un efect mai natural și rapid.”
Pensulele mele: cu pensula dublă Notino iau cu un capăt ceara și cu celălalt pudra; cu pensula neagră ABH îmi periez sprâncenele, fără produs.
Pașii sunt după ghidurile ABH „How to Use Brow Freeze”, „How to use Brow Powder Duo” și „Rediscover Your Brow Routine” (anastasiabeverlyhills.com).
Sunet: instrumental calm, acustic, de dimineata, volum mic, fara voce peste text
Test de cautare (optional): titlul si caption-ul contin "sprâncene", iar hashtag-urile acopera "rutina sprancene" si "pudra sprancene". La ~48h verifica in statistici daca apar vizualizari din "Cautare".

VARIANTA THREADS:
Text: Rutina corectă de sprâncene, după ghidul Anastasia Beverly Hills, are 3 pași: ceara, pudra și, doar dacă e nevoie, creionul pentru detalii; primii doi sunt și în rutina mea zilnică, iar creionul îl folosesc doar uneori. Voi folosiți și creion la sprâncene?
Imagine: aceeasi poza (optional). Fara hashtag-uri.

SHARE IN STORY (Instagram, obligatoriu):
Dupa publicare, distribuie postarea in Story cu un singur rand de text: „Tu folosești și creion la sprâncene? Scrie-mi «da» sau «nu». Pașii sunt în postare.” (fara alte sticker-e).

**Verifica dupa postare ca descrierea a aparut pe fiecare platforma** (Instagram, TikTok, Threads).

## Verificare rapida a imaginii generate (pentru Andreea, inainte sa postezi)

- [ ] Fata e a ta (trasaturi neschimbate), pielea are pori si textura, nu arata netezita.
- [ ] Spranceana nu e acoperita de text sau de mana si nu arata "desenata".
- [ ] Jos sunt exact 3 produse, in ordinea 1 Brow Freeze, 2 Brow Powder Duo, 3 Brow Wiz, plus pensula neagra ABH culcata in fata lor. In mana e pensula argintie Notino, cu firele capatului plat deschise la culoare.
- [ ] Cifrele 1-2-3 stau langa produsele potrivite.
- [ ] Pe ambalaje nu apar coduri, numere sau texte inventate (cazul "120C").
- [ ] Textul e exact cel din prompt, cu diacritice, fara "1/5".

Daca ChatGPT aglomereaza sau deformeaza produsele dupa 2-3 incercari, nu schimbam compozitia singuri:
imi spui ce iese, iar varianta de rezerva o decide directorul (brief: pensula ABH iese din imagine si
ramane doar in text).

---

## Formulari personale propuse (optionale) — nu apar in textele gata de postat

- Hook-ul "Eu pe al treilea îl sar" din brief **nu se foloseste**, pentru ca e fals: Brow Wiz il
  folosesti "uneori folosesc, alteori nu" (`produse_incercate.md`, 2026-09-27). Varianta fara referire
  la tine, daca o preferi: „Rutina corectă de sprâncene are 3 pași, dar al treilea e opțional.”
- **Capatul pensulei Notino din imagine** (capatul plat spre spranceana) — **[DE APROBAT]**. Ca folosesti
  Notino pentru ceara si pudra e confirmat, dar nu si care capat e pentru ce, deci pe pensula nu apare
  produs.

## Verificare

Fraze la persoana I / despre Andreea, cu sursa:

| Fraza | Unde | Sursa | Status |
|---|---|---|---|
| „Rutina corectă de sprâncene are 3 pași, iar pe al treilea îl folosesc doar uneori.” | imagine, IG, TikTok (titlu) | 3 pasi: ghidurile ABH (`produse_incercate.md`, "Rutina corecta... dupa ABH"); "îl folosesc doar uneori": `produse_incercate.md`, "Brow Wiz la ea" ("uneori folosesc, alteori nu", 2026-09-27) | ok |
| „6/10, îl folosesc doar uneori” | TikTok (comentariu fixat) | `produse_incercate.md`: nota 6/10 + "Brow Wiz la ea" | ok |
| „creionul îl folosesc doar uneori” | Threads | idem | ok |
| „primii doi pași sunt și în rutina mea zilnică, în aceeași ordine” / „primii doi sunt și în rutina mea zilnică” | IG, TikTok, Threads | `produse_incercate.md`, "Rutina de machiaj de zi cu zi" (ceara → pudra) + concluzia din sectiunea ABH ("ordinea ei e exact cea recomandata de brand") | ok |
| „Rutina mea pe zone · sprâncene” | imagine | seria aprobata in `plan_continut.md`; fara numar | ok |
| „Notele mele...” + cele 3 citate (Brow Freeze, Powder Duo, Brow Wiz) | TikTok (comentariu fixat) | `produse_incercate.md`, Makeup notat, citate exacte (Brow Wiz prescurtat cu "..." ca in brief, fara cuvinte schimbate). 6/10 = "pentru mine nu este indispensabil", nu critica | ok |
| „cu pensula dublă Notino iau cu un capăt ceara și cu celălalt pudra; cu pensula neagră ABH îmi periez sprâncenele, fără produs” | TikTok (comentariu fixat) | `produse_incercate.md`, "Pensule de sprancene" (confirmat 2026-09-27); nu spune care capat pentru ce | ok |
| Pasii 1-2-3 (firele periate in sus; nuanta deschisa la inceputul sprancenei, cea inchisa de la arc spre coada; creion pentru detalii, doar daca e nevoie) | IG, TikTok, Threads, imagine | ghidurile ABH (`produse_incercate.md`), scrise ca "după ghidul Anastasia Beverly Hills", nu ca "eu fac asa" | ok |
| „Tu folosești și creion la sprâncene? Scrie-mi «da» sau «nu». Pașii sunt în postare.” | Story | intrebare, nu afirmatie despre ea | ok |
| „Eu pe al treilea îl sar.” (din brief) | nicaieri | contrazice "uneori folosesc, alteori nu" | respins, nefolosit |
| Capatul plat al pensulei Notino spre spranceana | imagine | care capat pentru ce nu e confirmat | [DE APROBAT] |

Puncte verificate:
- **Adevar (§1):** pasii vin din ghidul ABH, cu sursa numita in comentariul fixat. Experienta ei apare
  doar unde e confirmata: ordinea zilnica, notele, citatele, pensulele. Nu scrie "am aflat", nu spune ca
  ordinea ei ar fi fost gresita si nu da nicio regula universala in numele ei. Brow Wiz e prezentat ca
  pas optional, cu citatul ei cinstit, nu desfiintat. Ceara e numita peste tot "ceară".
- **Hook (§2):** de tip curiozitate, o singura propozitie, diferit de ultimele doua din log (detaliu
  concret, adresare directa). E livrat in text: pasul 3 e optional dupa ghid, iar in comentariul fixat
  sunt nota 6/10, "îl folosesc doar uneori" si citatul ei. Varianta "îl sar" din brief nu s-a folosit,
  pentru ca e falsa.
- **Un singur mesaj:** 3 pasi (ceara → pudra → creion optional), iar primii doi sunt si in rutina ei.
- **Intrebare:** da/nu, raspuns dintr-un cuvant, legata de pasul optional si de nota 6/10. Apare pe
  TikTok, Threads, IG si in Story.
- **IG:** 3 propozitii, 1 emoji, 3 hashtag-uri; "Anastasia Beverly Hills (ABH)" e scris complet la
  prima aparitie. **TikTok (§5b):** titlu = hook. Caption-ul are **2 propozitii** (runda 5): pasii 1-2-3
  + ordinea ei, apoi intrebarea cu „da” sau „nu”. In plus: 1 emoji, 5 hashtag-uri, tip de sunet,
  comentariu fixat cu notele, pensulele si sursa. "ABH" e explicat la prima aparitie, iar pasul 2 spune
  "la începutul sprâncenei". Citatul Brow Wiz nu e completat cu nimic (fara "adică ceara și pudra").
  **Threads (§5c):** 2 propozitii, cu "Anastasia Beverly Hills" scris complet, fara emoji si fara
  hashtag-uri. **Story:** un rand care spune unde se raspunde ("Scrie-mi «da» sau «nu»").
  **§5d:** amintirea despre descriere e prezenta.
- **Imagine (§4):** 4:5, 4K, ultrarealist, o singura imagine pe doua zone, trasaturi neschimbate,
  textura reala a pielii, fara eyeliner, pulover caramel-camel (diferit de pozele recente, fara 5a).
  Apar doar cele 3 produse reale + 2 pensule, fiecare cu poza ei de referinta si descris dupa poza
  (Notino cu fire alb-gri si spirala neagra). Interdictie explicita de coduri si texte. Cifrele 1-2-3
  sunt fara nume de pasi. Nu e flat lay si nu e grila. Textul ocupa maximum o treime si nu acopera
  spranceana, mana sau produsele.
- **Plan (§6):** idee din `plan_continut.md` (#5a) + brief runda 2. Randul existent din log e actualizat
  (nu dublat), Status draft. Itemul nu e marcat "facut".

Verificare (runda 6): ✅ punctele de mai sus, inclusiv punctul picat in runda 4: caption-ul TikTok
avea 4 propozitii, iar acum are 2, conform §5b. Au trecut si cele 3 clarificari cerute de corector
(inceputul sprancenei, ABH explicat, Story). Nu am rulat independent verificatorul si corectorul pe
runda 6: verificator APROBAT, corector CLAR. Un singur element e [DE APROBAT]: capatul pensulei Notino din imagine.

**Pasul urmator:** generezi imaginea in ChatGPT cu cele 5 poze de referinta, in ordinea din lista de sus.
