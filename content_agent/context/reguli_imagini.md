# Reguli pentru imagini — SURSA UNICĂ (curățat 2026-10-04, la cererea Andreei)

> Aici e tot ce contează pentru imaginile generate. Dacă o regulă din alt fișier (`preferinte.md`,
> `unelte.md`, `identitate_vizuala.md`, prompturile agenților) o contrazice pe una de aici, **câștigă fișierul ăsta**.
> Ordinea generală de prioritate la orice conflict: vezi `CLAUDE.md` („Prioritate la conflict”); la imagini, acest fișier castigă imediat după ce spune Andreea și după profil.

## 1. Cine ce face
- **Echipa** scrie prompturile. **Andreea** le lipește în ChatGPT și generează imaginile. Echipa **nu generează și nu vede**
  imaginea până nu i-o trimite Andreea.
- **Excepție (Andreea, 2026-10-06):** o poză reală fără produs (un loc, un moment, ex. Kong) se poate posta ca atare, fără generare; regula de mai jos privește slide-urile cu produse. Poze reale cu fața ei: **nu sunt interzise și nu sunt obligatorii** (Andreea, 13.10); se folosesc când ea le dă (ex. postarea personală); imaginile AI cu fața ei rămân în strategie (profil §7).
- Pozele ei reale de produse din `knowledge/poze/` servesc ca referință în ChatGPT. Pozele noi făcute de ea (ex. swatch-uri în magazin, 15.11.2026) se pot posta când directorul le pune în plan și ea aprobă explicit; echipa nu i le cere „pentru postare".
- **Scene cu produse, swatch-uri și aplicare (Andreea, 14.11.2026):** echipa scrie prompturi și pentru texturi, detalii de ambalaj, swatch-uri și scene în care Andreea își aplică un produs (ex. un blush), din poza reală a produsului și, când apare, poza ei de față ca referință (§5b). Nuanța din swatch se verifică față de produsul real. Limita rămâne regula Dovadă (`content_strategy.md`): aceste imagini sunt stil/atmosferă și demonstrație, nu dovadă; nu se prezintă drept rezultat real măsurat sau înainte/după.

## 2. Metoda standard
**A. Coperta / portret cu fața ei** — prompt complet într-o conversație NOUĂ, cu poza de referință a feței încărcată:
blocul de fidelitate a feței (`identitate_vizuala.md`) + scena + textul exact de pe imagine. Model: `outputs/carusele/2026-10-05-calendar-sephora-prompturi-coperta.md`.

**B. Slide-uri cu produse (calendare, cutii, flat lay)** — Andreea încarcă poza ei reală ca REFERINȚĂ. Imaginea
**postată este cea generată**, nu poza reală. Promptul (scurt, în română, un slide = o conversație nouă = o imagine):

```
Păstrează EXACT cele N produse din fotografie, cu aceleași forme, culori, poziții și același scris pe ambalaj, fără să adaugi, să scoți sau să schimbi nimic la ele. Schimbă DOAR fundalul: scoate [fundalul din poză: placa cu model, hainele, peretele] și așază produsele pe [SUPRAFAȚA FIXĂ A SETULUI], cu lumină naturală de fereastră (temperatura luminii după idee, nu obligatoriu caldă; N1, 13.10). Adaugă în treimea de sus, în engleză/română, "[titlu]" și dedesubt "[rând mic]", maro-roșcat închis, fără alt text. Pe ambalaje nu apare niciun alt cod, număr sau text în afara celor din fotografie. [Linii „pe X trebuie să scrie exact …", doar dacă ChatGPT a greșit anterior pe produsul respectiv.]
```
Promptul se scrie **din poza încărcată** (numărul și numele produselor se citesc din poză, nu din memorie sau din altă poză).

**C. Aceeași suprafață/fundal pe toate slide-urile unui carusel** (nu o suprafață diferită per slide).

## 3. Scrisul de pe ambalaje — ce se poate și ce nu
- **Numele mari de pe produse și numărul de produse trebuie să fie exacte.** Dacă nu sunt, slide-ul se refă.
- **Scrisul mic (ingrediente, mililitri, subtitluri)** ChatGPT nu îl poate reproduce exact, de nicio dată. Se listează separat în raport; decide Andreea dacă îl acceptă. Nu se promite că un prompt îl rezolvă.

## 4. Când o imagine iese cu greșeli
- **Nu se „editează" imaginea** (regula Andreei 2026-09-29: prompturile de corectură/editare nu merg; 21.10: «nu se editează» = nu corectezi prin ChatGPT; retușul LOCAL de o literă/un diacritic, cu originalul păstrat și verificat mărit, e permis după regula din 18.10 de mai jos și NU e «editare» sau Canva). Clarificare 2026-10-06: „nu se editează” = nu continui aceeași conversație ChatGPT cu un prompt de corectură; metoda din §2B (conversație NOUĂ, cu poza ei ca referință, „Păstrează EXACT… Schimbă DOAR fundalul”) rămâne valabilă. Se trimite **promptul COMPLET din nou**, plus linia „pe [produs] trebuie să scrie exact [text din poză]".
- Linia „exact" se ia **din poza reală** (citită de echipă), nu din memorie.
- Dacă după a doua generare scrisul mare tot e greșit, echipa spune **clar și o dată** ce rămâne greșit, fără bucle de variante noi; decide Andreea.
- **Greșeli mici de text — retușul se oferă PRIMUL (Andreea, 2026-10-18):** dacă greșeala e doar o literă sau un diacritic într-un cuvânt, iar imaginea e în rest bună, i se spune de la început (de orchestrator) că poate fi retușată (litera o corectează orchestratorul cu PIL, originalul rămâne salvat, apoi `verificator-imagini` verifică mărit, ca la blush slide 7) și i se oferă asta înaintea refacerii imaginii. Refacerea cu promptul complet rămâne pentru greșeli mari (cuvinte lipsă, produs greșit, text peste față). Decide Andreea.
- **Nu se propune niciodată poza reală ca rezervă / „plan B"** (Andreea a refuzat explicit, de 3 ori, 2026-10-04). Doar dacă cere ea.

## 5. Verificarea înainte să se spună „bun" (`verificator-imagini`)
> **Actualizat 21.10 (Andreea, 20.10: orchestratorul nu face ce fac agenții):** verificarea o face `verificator-imagini`; orchestratorul pregătește decupajele mărite, citește critic raportul și nu declară «bun» singur. Pașii de mai jos sunt cei ai verificării, nu ai orchestratorului.
Când Andreea trimite imaginile generate:
1. **`verificator-imagini`** pune fiecare imagine **lângă poza reală** a aceluiași slide și compară produs cu produs: număr, ordine, culoare, nume mari, scris mic. Orchestratorul pregătește decupajele mărite și citește critic raportul.
2. Raportează în **două trepte**: (a) scris mare / nume / număr = trebuie exact; (b) scris mic = listat separat, decide ea.
3. Nimeni nu declară „bun" sau „curat" fără comparația asta. Dacă nu a existat poza reală la îndemână, se spune asta.

**Lista de control înaintea imaginilor (Andreea, 16.10, «aprob tot»):** pentru fiecare imagine cu text, în fișierul de livrare, lângă prompt, apare lista cuvintelor cu ă, â, î, ș, ț care trebuie confirmate pe imagine (ex.: «după», «întâmplat», «nuanța», «ieșit»). La verificare, `verificator-imagini` scrie pentru fiecare cuvânt litera pe care O VEDE (nu pe cea așteptată), pe decupajul mărit. **A doua cheie (Andreea, 22.10) = ochiul ei înainte de postare**; orchestratorul nu confirmă în locul `verificator-imagini` (20.10). La orice literă nevăzută: «NEVERIFICAT» (GRESELI 24), iar orchestratorul i-o spune. Dacă o greșeală de text ajunge la Andreea: la o literă sau un diacritic i se oferă PRIMUL retușul (§4, 18.10); la greșeli mari echipa îi dă imediat promptul refăcut, gata de lipit, cu linia exactă de corectat.

**Text pe imagini: verificare mărită (Andreea, 16.10; regula 23 din GRESELI).** Imaginile primite se verifică cu textele DECUPATE și MĂRITE (≥2x), cuvânt cu cuvânt față de textul exact. Pentru fiecare cuvânt cu ă, â, î, ș sau ț se confirmă litera (ă ≠ â). Dacă o literă nu a putut fi văzută, verdictul e «NEVERIFICAT», nu «BUN». Orchestratorul face decupajele și le dă lui `verificator-imagini` ca imagini separate.

## 5b. La EDUCAȚIONAL (Andreea, 13.10)
**Excepție (Andreea, 14.10; regula completă, loc unic: `CLAUDE.md`, «Selecția informațiilor», punctul 6):** la o postare educativă «X vs Y» despre produse numite de ea, produsele pot apărea pe imagini (metoda §2B, poza ei reală ca referință); părerile ei nu intră.
**(Exceptie 12.11: seria «Studio» = produse REALE cu poza ei ca referinta, imagini AI declarate doar prin etichetele native ale platformei; `prompts/studio_campanie.md`.)** **REGULĂ NOUĂ (Andreea, 12.11, confirmată 14.11: «O înlocuiește pe cea veche»; se aplică de acum; itemii deja aprobați cu obiecte generice, Vi 13 și Lu 16, rămân cum sunt): la EDUCAȚIONAL imaginile pot și trebuie să arate produse REALE (metoda §2B: poza ei reală ca referință), nu obiecte generice; părerile ei personale despre produse NU intră în text (tipul EDUCAȚIONAL rămâne: surse = research, listele de ingrediente, descrierile paginilor; `CLAUDE.md`, «Selecția informațiilor», 2). Fără produs real disponibil (poza lipsește): se cere de la Andreea sau itemul se mută.** *(Regula veche, 13.10: imagini generice la educațional; înlocuită.)* **Fața Andreei poate apărea sau nu: decide echipa după idee (A7, 2026-10-13); când apare, se folosește poza ei de referință și blocul de fidelitate din `identitate_vizuala.md`.**

## 6. Ce NU se mai face
- Canva (nicăieri). Imagini AI cu mențiunea „ilustrație AI". (Notă 12.11: nici la seria «Studio» nu se scrie mențiune AI în conținut; marcarea se face doar prin funcțiile native ale platformei; `prompts/studio_campanie.md`, regula 6.) Prompturi scrise pentru altă poză decât cea încărcată.
- Prompturi lungi de 600 de cuvinte cu liste de produse, când ea folosește metoda B (nu au funcționat mai bine decât cele scurte).
- „Variante" și teste multiple. Se decide și se livrează varianta cea mai sigură.

## 7. Comanda `/lifestyleshot` a Andreei (2026-10-02)
Andreea o folosește în ChatGPT cu poza ei reală încărcată (fără prompt scris): păstrează produsele și schimbă fundalul. E ok ca alternativă la metoda B; rezultatul se verifică la fel (§5).
