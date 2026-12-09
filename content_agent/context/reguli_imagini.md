# Reguli pentru imagini — SURSA UNICĂ

> Aici e tot ce contează pentru imaginile generate.

## 1. Cine ce face
- **Echipa** scrie prompturile. **Andreea** le lipește în ChatGPT și generează imaginile. Echipa **nu generează și nu vede**
  imaginea până nu i-o trimite Andreea.
- **Excepție (Andreea, 2026-10-06):** o poză reală fără produs (un loc, un moment, ex. Kong) se poate posta ca atare, fără generare; regula din §2B privește slide-urile cu produse. Poze reale cu fața ei: **nu sunt interzise și nu sunt obligatorii** (Andreea, 13.10); se folosesc când ea le dă (ex. postarea personală); imaginile AI cu fața ei rămân în strategie (profil §7).
- Pozele ei reale de produse din `knowledge/poze/` servesc ca referință în ChatGPT. Pozele noi făcute de ea (ex. swatch-uri în magazin, 15.11.2026) se pot posta când directorul le pune în plan și ea aprobă explicit; echipa nu i le cere „pentru postare".
- **Scene cu produse, swatch-uri și aplicare (Andreea, 14.11.2026):** echipa scrie prompturi și pentru texturi, detalii de ambalaj, swatch-uri și scene în care Andreea își aplică un produs (ex. un blush), din poza reală a produsului și, când apare, poza ei de față ca referință (§2A; blocul de fidelitate din `identitate_vizuala.md`). Nuanța din swatch se verifică față de produsul real. Limita rămâne regula Dovadă (`content_strategy.md`): aceste imagini sunt stil/atmosferă și demonstrație, nu dovadă; nu se prezintă drept rezultat real măsurat sau înainte/după.

## 2. Metoda standard
**A. Coperta / portret cu fața ei** — prompt complet într-o conversație NOUĂ, cu poza de referință a feței încărcată:
blocul de fidelitate a feței (`identitate_vizuala.md`) + scena + textul exact de pe imagine. Model: `outputs/carusele/2026-10-05-calendar-sephora-prompturi-coperta.md`.

**B. Slide-uri cu produse (calendare, cutii, flat lay)** — Andreea încarcă poza ei reală ca REFERINȚĂ. Imaginea
**postată este cea generată**, nu poza reală (excepție: pozele reale făcute de ea, din §1). Promptul (scurt, în română (la reel, prompturile A și B sunt în engleză: `prompts/instagram_reels_prompt.md`), un slide = o conversație nouă = o imagine):

```
Păstrează EXACT cele N produse din fotografie, cu aceleași forme, culori, poziții și același scris pe ambalaj, fără să adaugi, să scoți sau să schimbi nimic la ele. Schimbă DOAR fundalul: scoate [fundalul din poză: placa cu model, hainele, peretele] și așază produsele pe [SUPRAFAȚA FIXĂ A SETULUI], cu [lumina și atmosfera, după idee și rubrică; implicit lumină naturală de fereastră]. Adaugă în treimea de sus, în română, "[titlu]" și dedesubt "[rând mic]", [culoarea textului, după contrast și paletă], fără alt text. Pe ambalaje nu apare niciun alt cod, număr sau text în afara celor din fotografie. [Linii „pe X trebuie să scrie exact …", doar dacă ChatGPT a greșit anterior pe produsul respectiv.]
```
Promptul se scrie **din poza încărcată** (numărul și numele produselor se citesc din poză, nu din memorie sau din altă poză).
Lumina, atmosfera și culoarea textului se aleg după direcția vizuală a rubricii (`context/abordare-noua/03-directie-vizuala-pe-rubrici.md`) și după paleta din `identitate_vizuala.md`.

**B2. Texturi, swatch-uri, detalii de ambalaj și scene de aplicare (§1)** — tot conversație nouă, cu poza reală a produsului încărcată ca referință și, când apare fața ei, poza ei de referință + blocul de fidelitate; produsul rămâne exact cel din poză.

**C. Aceeași suprafață/fundal pe toate slide-urile unui carusel** (nu o suprafață diferită per slide).

**La seria Studio** promptul îl scrie `visual-designer` după `prompts/studio_campanie.md`; de aici se aplică doar poza reală a produsului ca referință și verificarea imaginilor (§3, §5).

## 3. Scrisul de pe ambalaje — ce se poate și ce nu
- **Numele mari de pe produse și numărul de produse trebuie să fie exacte.** Dacă nu sunt, slide-ul se refă.
- **Scrisul mic (ingrediente, mililitri, subtitluri)** ChatGPT nu îl poate reproduce exact, de nicio dată. Se listează separat în raport; decide Andreea dacă îl acceptă. Nu se promite că un prompt îl rezolvă.

## 4. Când o imagine iese cu greșeli
- **Imaginea nu se „editează” prin ChatGPT** (Andreea, 2026-09-29): nu continui aceeași conversație cu un prompt de corectură. Se trimite **promptul COMPLET din nou**, într-o conversație nouă (§2B), plus linia „pe [produs] trebuie să scrie exact [text din poză]”. Retușul local de o literă sau un diacritic (mai jos) e permis și nu e «editare» sau Canva.
- Linia „exact" se ia **din poza reală** (citită de echipă), nu din memorie.
- Dacă după a doua generare scrisul mare tot e greșit, echipa spune **clar și o dată** ce rămâne greșit, fără bucle de variante noi; decide Andreea.
- **Greșeli mici de text — retușul se oferă PRIMUL (Andreea, 2026-10-18):** dacă greșeala e doar o literă sau un diacritic într-un cuvânt, iar imaginea e în rest bună, i se spune de la început (de orchestrator) că poate fi retușată (litera o corectează orchestratorul cu PIL, originalul rămâne salvat, apoi `verificator-imagini` verifică mărit) și i se oferă asta înaintea refacerii imaginii. Refacerea cu promptul complet rămâne pentru greșeli mari (cuvinte lipsă, produs greșit, text peste față). Decide Andreea. Denumirea fișierului derivat (sufix `.derivat`) și rândul din jurnal: `orchestrator.md`, „Limite de rol”, pct. 2.
- **Nu se propune niciodată poza reală ca rezervă / „plan B”** (Andreea, 2026-10-04). Doar dacă cere ea. Excepțiile (poză reală fără produs; pozele noi făcute de ea, puse în plan și aprobate): §1.

## 5. Verificarea înainte să se spună „bun" (`verificator-imagini`)
> Verificarea o face `verificator-imagini`; orchestratorul pregătește decupajele mărite, citește critic raportul și nu declară «bun» singur (Andreea, 20.10).
Când Andreea trimite imaginile generate:
1. **`verificator-imagini`** pune fiecare imagine **lângă poza reală** a aceluiași slide și compară produs cu produs: număr, ordine, culoare, nume mari, scris mic.
2. Raportează în **două trepte**: (a) scris mare / nume / număr = trebuie exact; (b) scris mic = listat separat, decide ea.
3. Nimeni nu declară „bun" sau „curat" fără comparația asta. Dacă nu a existat poza reală la îndemână, se spune asta.

**Lista de control înaintea imaginilor (Andreea, 16.10, «aprob tot»):** pentru fiecare imagine cu text, în fișierul de livrare, lângă prompt, apare lista cuvintelor cu ă, â, î, ș, ț care trebuie confirmate pe imagine (ex.: «după», «întâmplat», «nuanța», «ieșit»). La verificare, `verificator-imagini` scrie pentru fiecare cuvânt litera pe care O VEDE (nu pe cea așteptată), pe decupajul mărit. **A doua cheie (Andreea, 22.10) = ochiul ei înainte de postare**; orchestratorul nu confirmă în locul `verificator-imagini` (20.10). La orice literă nevăzută: «NEVERIFICAT» (GRESELI 24), iar orchestratorul i-o spune. Dacă o greșeală de text ajunge la Andreea: la o literă sau un diacritic i se oferă PRIMUL retușul (§4, 18.10); la greșeli mari echipa îi dă imediat promptul refăcut, gata de lipit, cu linia exactă de corectat.

**Text pe imagini: verificare mărită (Andreea, 16.10; regula 23 din GRESELI).** Imaginile primite se verifică cu textele DECUPATE și MĂRITE (≥2x), cuvânt cu cuvânt față de textul exact. Pentru fiecare cuvânt cu ă, â, î, ș sau ț se confirmă litera (ă ≠ â). Dacă o literă nu a putut fi văzută, verdictul e «NEVERIFICAT», nu «BUN». Orchestratorul face decupajele și le dă lui `verificator-imagini` ca imagini separate. Decupajele sunt material derivat: `orchestrator.md`, „Limite de rol”, pct. 2.

## 5b. Produse reale pe imagini, la orice tip (Andreea, 12.11 și 14.11.2026)
- Imaginile arată produsele ei REALE (metoda §2B: poza ei reală ca referință), nu obiecte generice, inclusiv la EDUCAȚIONAL. La EDUCAȚIONAL părerile ei personale despre produse nu intră în text (`CLAUDE.md`, „Selecția informațiilor”, punctul 2; comparația «X vs Y»: punctul 6, loc unic).
- Produs din lista ei, dar fără poză: se cere poza de la ea o dată, scurt, prin orchestrator, sau itemul se mută. Produs care nu e în lista ei: alt produs sau alt unghi, fără întrebare (Andreea, 14.11.2026).
- Seria «Studio»: `prompts/studio_campanie.md` (loc unic; acolo nu se cere poza, se alege alt produs).
- Fața ei poate apărea sau nu: decide echipa după idee; când apare, poza ei de referință și blocul de fidelitate din `identitate_vizuala.md`.

## 6. Ce NU se mai face
- Canva (nicăieri; Andreea, 19.11.2026: «Canva nu se folosește», confirmat 09.12.2026: «Canva NU … Rămânem la ChatGPT, cu prompturi de imagine»). Imagini AI cu mențiunea „ilustrație AI". (Notă 12.11: nici la seria «Studio» nu se scrie mențiune AI în conținut; marcarea se face doar prin funcțiile native ale platformei; `prompts/studio_campanie.md`, „Limite”, pct. 3.) Prompturi scrise pentru altă poză decât cea încărcată.
- Prompturi lungi de 600 de cuvinte cu liste de produse, când ea folosește metoda B (nu au funcționat mai bine decât cele scurte).
- „Variante" și teste multiple ale aceleiași imagini. Se decide și se livrează varianta cea mai sigură.

## 7. Comanda `/lifestyleshot` a Andreei (2026-10-02)
Andreea o folosește în ChatGPT cu poza ei reală încărcată (fără prompt scris): păstrează produsele și schimbă fundalul. E ok ca alternativă la metoda B; rezultatul se verifică la fel (§5).
