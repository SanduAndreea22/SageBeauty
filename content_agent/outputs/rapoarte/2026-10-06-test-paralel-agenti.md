# Test în paralel — agenții noi vs. lanțul vechi (aprobat de Andreea, 2026-10-06)

> **ÎNCHIS la 06.10:** Andreea a cerut ca agenții vechi să nu mai ruleze și au fost retrași (`arhiva/agenti-vechi/`). **Testul în paralel nu se mai desfășoară.** Noul lanț se evaluează direct pe postările reale, cu indicatorii din tabel (erori găsite de Andreea după QA, runde de refăcut, apeluri de agent, ore ale ei, conflicte de reguli); nu mai există lanț vechi cu care să comparăm, doar linia de bază din Etapa 2 și cifrele proprii.

> **REVIZUIT 06.10 (după „câte un agent pe literă”):** agenții noi sunt acum `research` (B), `strategie-editorial` (C), `creare-continut` (D), `continut-vizual` (E), `qa-text` (F) + `verificator-imagini`, `auditor-reguli` (G), `analiza-crestere` (H); fuziunile `strategie-analiza` și `continut` au fost șterse la 06.10 (cu aprobarea Andreei). Protocolul de comparație de mai jos rămâne valabil (în locul numelor `strategie-analiza`/`continut` se citesc agenții separați corespunzători).
> Agenții vechi rămân **intacți** până vedem rezultatele; nimic nu se retrage fără aprobarea ei. Agenții noi: `strategie-analiza`, `continut`, `qa-text` (+ `verificator-imagini`, `auditor-reguli` păstrați). Nu s-au rulat încă; primul test = următoarele postări reale (07.10 „Tested by Deea", 08.10, încă una).

## Cum se rulează
1. **Postarea de test 1 (07.10):** brief de la `director-marketing` (vechi) ȘI de la `strategie-analiza` (nou) → se compară brief-urile (nu se scriu două postări).
2. **Postarea de test 2 (08.10):** conținutul îl scrie lanțul vechi; **același draft** trece prin verificările vechi (`verificator`, `corector-logica`, `verificator-fapte`) ȘI prin `qa-text` → se compară problemele găsite.
3. **Postarea de test 3:** conținutul îl scrie `continut` (nou), din același brief; trece prin `qa-text` + `verificator-imagini` după ce Andreea generează imaginile → se compară cu o postare similară scrisă de lanțul vechi (runde, probleme).
4. Postarea care se publică rămâne cea aprobată de Andreea; testul nu o întârzie și nu adaugă muncă pentru ea.

## Ce se măsoară (per test)
| Indicator | Lanț vechi | Lanț nou |
|---|---|---|
| Probleme reale găsite înainte să vadă Andreea | | |
| Probleme prinse de Andreea după verificare (indicatorul principal) | | |
| Probleme ratate de unul și prinse de celălalt (lista) | | |
| Runde de refăcut | | |
| Apeluri de agent | | |
| Timp consumat de Andreea (auto-raportat) | | |
| Conflicte de reguli apărute | | |

## Reguli de decizie (propuse; decide Andreea)
- Dacă `qa-text` **ratează o problemă reală** pe care lanțul vechi o prinde → se separă la loc trecerea respectivă și se reia testul.
- Dacă noul lanț găsește cel puțin cât cel vechi, cu mai puține apeluri și fără probleme prinse de Andreea după → propun retragerea celor vechi, **doar cu aprobarea ei**.
- Nicio concluzie după un singur test; minimum 2–3 postări. Rezultatele se raportează pe FAPTE / IPOTEZE / RECOMANDĂRI.
- Limite: eșantion mic, postări diferite, cost real pe apel necunoscut; limita de utilizare a fost atinsă o dată (06.10).
