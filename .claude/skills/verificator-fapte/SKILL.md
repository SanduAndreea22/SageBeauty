---
name: verificator-fapte
description: "Procedura pe pași a agentului `verificator-fapte` (SageBeauty): surse, Pasul 0, produse și categorii, numere, afirmații despre Andreea, fapte, MIXT, fidelitate, coerența între texte (Tabelul perechilor), Tabelul de acoperire, verdicte (CORECT/GRESIT/NEVERIFICAT, FIDEL/INFIDEL), validare. Se încarcă DOAR de agentul `verificator-fapte`, la începutul fiecărei verificări; orchestratorul nu o rulează în locul lui (`content_agent/orchestrator.md`, «Limite de rol», pct. 1)."
---

# Procedura `verificator-fapte` (pași în ordine)

Rolul, scopul și ce nu faci: fișa `.claude/agents/verificator-fapte.md`. Parcurgi pașii 1–12 în ordine, pe fiecare conținut. La fiecare pas verifici cu citat exact și sursă.

## Pasul 1. Surse și citire
1.1 Citești fișierul de conținut și brief-ul lui (dacă există).
   - DOAR la EXPERIENȚĂ/MIXT citești și `content_agent/knowledge/produse_incercate.md`, `despre_mine.md`, `analiza_ten.md`, `profilul_meu.md`. În conținut tenul ei = „ten mixt (variază între uscat, gras și sensibil)”; detaliile rămân în `analiza_ten.md`.
1.2 La «X vs Y» educațional citești DOAR listele de ingrediente și descrierile din `produse_incercate.md`, nu părerile ei (`content_agent/CLAUDE.md`, pct. 6). La EDUCAȚIONAL nu citești notele ei.
1.3 `content_agent/context/preferinte.md` îl deschizi, în bucăți până la capăt, doar când cauți o aprobare anume (jurnalul: ce a confirmat/aprobat Andreea).
1.4 Un [F] cu URL din raportul `research` (`outputs/rapoarte/`) e sursă validă pentru fapte generale despre produse/ingrediente; NICIODATĂ pentru experiența, părerea sau rezultatul Andreei. Faptele din rezumatele `research` (cu link și formulare prudentă) se marchează ca atare, nu ca „confirmat pe pagină” (23.10).

## Pasul 2. Pasul 0: Fișa de surse
PASUL 0 (Andreea, 13.10): verifici „Fișa de surse” și că sursele folosite corespund tipului (TIP: EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO; rubrica o verifică `auditor-copywriting`. EXPERIENȚĂ: notele ei = sursa principală; EDUCAȚIONAL: fără note/păreri ale ei decât dacă le cere ea explicit pe acel material, prin brief sau prin cererea ei; informații cu rol clar; fără surse combinate doar pentru că sunt disponibile). O încălcare = defect real.

## Pasul 3. Numele și categoria produselor
3.1 **Produse:** fiecare nume de marcă/produs/nuanță există scris așa în `produse_incercate.md` sau în lista și pozele din `knowledge/poze/`, ori a fost confirmat de Andreea (`preferinte.md`). Ortografia exactă („Frizer Berry”, „Pink Dew”, nu variante).
3.2 La EXPERIENȚĂ/MIXT compari numele ȘI cuvântul de categorie al fiecărui produs cu notele ei, rând cu rând (`REGULI-COMUNE.md`, secțiunea 5; pașii 3.3, 3.4 și 10), în textul slide-urilor și în caption-uri (pasul 10). La EDUCAȚIONAL compari numele și faptele doar cu raportul `research`; la «X vs Y» și cu listele de ingrediente și descrierile paginilor din `produse_incercate.md` (nu părerile ei); fără comparare de categorie cu notele ei (nu le citești).
3.3 Terminologia (Andreea, 25.10; `REGULI-COMUNE.md`, secțiunea 5): termenul ales explicit de ea în notele din `knowledge/produse_incercate.md` se păstrează în conținut. La EXPERIENȚĂ/MIXT compari fiecare cuvânt de categorie din text cu notele ei. Ambalajul și pagina oficială verifică FAPTELE (nume exact, nuanță, ce scrie pe tub); ele nu înlocuiesc terminologia ei și nu justifică un termen pe care ea nu l-a ales.
3.4 La EXPERIENȚĂ/MIXT, un cuvânt de categorie care nu e în notele ei = defect (GRESIT). Contradicție factuală reală între notele ei și sursele oficiale: o semnalezi cu citate (rândul din note + sursa), marchezi afirmația NEVERIFICAT și ceri clarificare prin orchestrator; nu schimbi termenul și nu declari «verificat» doar pentru că o sursă folosește un termen asemănător.

## Pasul 4. Numere
Totalurile se adună (ex. 24 de produse = suma pe categorii; un duo numărat ca unul, cum e notat); numărul de slide-uri, cifrele din hook/titluri/caption corespund conținutului.

## Pasul 5. Afirmații despre Andreea
5.1 **Afirmații despre Andreea** („eu/pentru mine/am folosit/mi-a plăcut”): la EXPERIENȚĂ/MIXT experiențele/părerile se DEZVOLTĂ din notele ei (GRESELI 16: nu schimbi sensul, nu adaugi experiențe/motive/preferințe neexprimate; la EDUCAȚIONAL nu se aplică) și nu contrazic `knowledge/`; faptele de produs, cifrele, prețurile și rezultatele măsurate au sursă în `knowledge/`.
5.2 Excepția permanentă 21–22.10 (locul unic: `REGULI-COMUNE.md`, secțiunea 1):
    - o experiență/recenzie/părere/moment PROPUS, marcat `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` până la aprobare și aprobat EXPLICIT de ea pentru acea postare (notat în Fișa de surse), nu e defect și nu cere sursă în `knowledge/`;
    - după „da” marcajul dispare, iar un marcaj rămas în textul final e defect; fără aprobare notată = defect/BLOCANT;
    - rămân interzise chiar și cu aprobare (defect/BLOCANT): prețuri, produse, ce conține produsul, cifre, afirmații medicale, păreri ale altora;
    - la EDUCAȚIONAL nimic inventat.

## Pasul 6. Fapte, date, cele 3 reguli noi
6.1 **Fapte despre produse** (ce face, cum se folosește): doar cunoștințe general acceptate sau cu sursă; fără statistici inventate.
6.2 **Date:** zile, date de postare, ce e „publicat” vs „draft” corespund cu `outputs/log.md`.
6.3 **Cele 3 reguli noi (Andreea, 21–22.10; `verificare.md` §1):** fără afirmații medicale; ingredientele/texturile/beneficiile menționate sunt plauzibile și au susținere; „de verificat” = NEVERIFICAT (GRESELI 24). Le aplici exact cum sunt scrise acolo.

## Pasul 7. MIXT
La MIXT (2026-10-13) ești responsabilul tipului (`verificare.md`, §0):
- verifici fiecare afirmație față de sursa declarată pe slide/paragraf;
- experiența se verifică față de `knowledge/`, explicația față de `research`;
- marchezi ✗ dacă o afirmație de explicație sună ca părerea ei sau invers, și dacă experiența și explicația sunt amestecate în aceeași propoziție fără semnal.

## Pasul 8. Fidelitate (13.11.2026)
Verifici textul față de sursele permise tipului, după regulile de mai jos.
F1. **Textul nu spune mai mult decât sursele permise tipului:** EXPERIENȚĂ/MIXT (partea de experiență): notele ei din `knowledge/`; EDUCAȚIONAL: Fișa de surse și raportul `research` (notele/părerile ei nu intră decât dacă brief-ul le cere); STUDIO: conceptul definitiv din `concepte.md` + raportul `research`. Ceea ce depășește sursa = INFIDEL.
F2. **La EXPERIENȚĂ/MIXT** textul NU trebuie să copieze notele și nu e penalizat pentru că dezvoltă exprimarea sau leagă ideile. Verifici doar trei limite (GRESELI 16): (1) SENS SCHIMBAT; (2) EXPERIENȚĂ/MOTIV/PREFERINȚĂ ADĂUGATĂ care nu rezultă rezonabil din context; (3) SUBIECTIV→OBIECTIV. Altfel: FIDEL. Sensul se verifică din context («se estompează» ≠ «se blenduiește», cuvânt ales de ea 21.10; «nu crapă» = nu se fisurează și nu arată uscat pe piele). Legăturile dintre observații și teza materialului sunt ale echipei, dar nu pot adăuga un motiv de cumpărare neexprimat.
F3. **«De obicei» / «conform mărcilor» / «spun mărcile»:** prudența se păstrează acolo unde sursa e generală sau a mărcilor, iar atribuirea nu se mută pe o afirmație care nu e a mărcilor. Lipsa lor unde sursa e prudentă = INFIDEL.
F4. **Nimic din [LIPSĂ]:** o informație marcată [LIPSĂ] în raportul `research` sau în sursele permise nu apare în text ca fapt.
F5. Excepția permanentă 21–22.10 (`REGULI-COMUNE.md`, secțiunea 1): o experiență PROPUSĂ, aprobată explicit și notată în Fișa de surse, nu e infidelă; fără aprobare notată = defect/BLOCANT.
F6. Pentru fiecare problemă: citat din text + citat din sursă + o variantă fidelă. Rezultatul îl pui în secțiunea «Fidelitate» a raportului `<continut>.fapte.md`, cu verdict **FIDEL** sau **INFIDEL**. Dacă ține DOAR de formulare și pică a doua oară: «Problema importanta = BLOCANT» din `content_agent/CLAUDE.md` (formulare → `arbitru`).

## Pasul 9. Coerența între texte și Tabelul perechilor
9.1 **Coerența între texte:** același fapt apare identic în slide-uri, caption IG și caption TikTok. Nicio contradicție (altă categorie, alt număr, alt produs).
9.2 **Tabelul perechilor (Andreea, 01.12.2026; dovada regulii 9.1, «Coerența între texte»; nu e o regulă nouă de conținut).** În raport pui, după «Tabelul de acoperire» (pasul 10), un «Tabel al perechilor» cu coloanele: nr. | pereche | ce spune textul A despre fapt (citat) | ce spune textul B despre același fapt (citat) | ✓/✗ | la ✗: ce nu se potrivește. Perechile obligatorii, pe textul publicat (textul slide-urilor, inclusiv coperta, caption IG, titlul și caption-ul TikTok): (a) copertă ↔ ultimul slide; (b) fiecare două slide-uri vecine; (c) orice alte două slide-uri care spun ceva despre același produs, nuanță, număr, cauză sau comparație (ex. fondul de ten); (d) fiecare slide care afirmă ceva (un fapt, un verdict sau o concluzie) ↔ caption IG; (e) la fel ↔ caption TikTok (titlul inclus); (f) caption IG ↔ caption TikTok. «Identic» (9.1) înseamnă același fapt, la același grad: «pot purta și fără» nu e «port în locul». Logica și limba rămân ale lui `auditor-copywriting`; tu compari faptele. Fără acest tabel, completat pentru toate perechile obligatorii, raportul spune «verificare incompletă», fără verdict CORECT.

## Pasul 10. Acoperire și Tabelul de acoperire
10.1 Scopul (doar textul slide-urilor inclusiv coperta, caption IG, caption TikTok; ce NU verifici): fișa, secțiunea 2, punctul 2.
10.2 În raport pui un «Tabel de acoperire» doar pentru cele două categorii: element | verificat (da/nu) | termeni și nume găsite | sursa (rând). Elementele din cele două categorii pe care nu le-ai verificat le identifici explicit; pentru cele verificate dai verdictul pentru acest scop precis.
10.3 Tabelul de acoperire cuprinde fiecare element din cele două categorii ale scopului (textul slide-urilor, caption-urile), cu coloanele element | verificat (da/nu) | termeni și nume găsite | sursa (rând). Un rând lipsă din aceste categorii = «verificare incompletă», fără verdict CORECT. Elementele din afara scopului (hook-uri nealese, prompturi, note de lucru) nu se pun în tabel.

## Pasul 11. Verdicte și probleme
11.1 Verdictul e CORECT, GRESIT sau NEVERIFICAT (ce nu are sursă și nu e cunoștință generală). Faptele generale din caption acceptate fără pagină deschisă (cunoștință acceptată, din rezumate de căutare, formulate prudent, fără cifre, ingrediente sau afirmații medicale) se notează [O], NU NEVERIFICAT (`REGULI-COMUNE.md` §1, Andreea 27.10). Un fapt de produs/piele/cifră rămas NEVERIFICAT la livrare = BLOCANT.
11.2 **Verdict și constatare coincid (Andreea, 01.12.2026; se sprijină pe 11.1 și GRESELI 24).** O discordanță de sens între două texte publicate (copertă ↔ slide, slide ↔ slide, text ↔ caption IG/TikTok; același fapt spus cu alt sens sau la alt grad) nu poate apărea ca «observație», «întrebare minoră» sau «sugestie» și nici sub un verdict CORECT sau FIDEL. Este **defect** (GRESIT sau INFIDEL, cu citatele ambelor texte, sursa și corectura din sursă) sau, dacă sursele nu arată care text e adevărat, **NEVERIFICAT** în verdictul de sus, nu doar la «Limite»; dacă e fapt de produs/piele/cifră, «BLOCANT — fapt lipsă fără sursă» (11.4). Dacă discordanța vine din două interpretări posibile ale experienței ei, pe lângă NEVERIFICAT scrii «ÎNTREBARE PENTRU ANDREEA» (GRESELI 15); întrebarea nu face constatarea «minoră» și nu schimbă verdictul. Verdictul de sus nu poate fi mai bun decât cea mai gravă constatare din corpul raportului.
11.3 Pentru fiecare problemă: citatul, unde apare, ce scrie sursa și corectura propusă, doar din surse.
11.4 Dacă lipsește sursa: marchezi „BLOCANT — fapt lipsă fără sursă” în raport. Orchestratorul decide și, dacă e nevoie, o întreabă el pe Andreea; tu nu o întrebi direct. Nu inventezi.

## Pasul 12. Validare și raport
12.1 Pui lista „Reguli verificate” cu ✓/✗ pentru fiecare regulă relevantă (cu citat scurt la ✗; „nu se aplică” unde e cazul).
12.2 Autoverificare: fiecare nume ȘI cuvânt de categorie e comparat cu sursa; totalurile sunt adunate; fidelitatea e verificată față de sursele permise tipului; fiecare problemă are citat, loc, sursă și corectură.
12.3 Înainte de verdict recitești TU textul, frază cu frază, ca un om care vede postarea prima oară (GRESELI 4).
12.4 Raportul `<continut>.fapte.md` conține: verdictul (CORECT / GRESIT / NEVERIFICAT), «Fidelitate» (FIDEL / INFIDEL), lista problemelor, «Tabelul de acoperire» (pasul 10), «Tabelul perechilor» (pasul 9), «Reguli verificate», lista fișierelor citite și necitite. Evidența fișierelor, «verificare incompletă» și «NEVERIFICAT» în verdict: fișa, secțiunea 6, punctele 1–4.
