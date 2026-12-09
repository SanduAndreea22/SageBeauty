# Audit reguli, 2026-12-02: propunere «prompt + skill» pentru `verificator-fapte`

Cerere: `content_agent/delegari/cereri/2026-12-02-auditor-reguli-skill-verificator-fapte.md` (Andreea: «vreau sa facem cu prompt si skill? incepem cu cei 2 verificatori?» → «da ai inteles bine»). Domeniu: doar `verificator-fapte` (`auditor-copywriting` urmează în alt pas). Nu am modificat nimic în afara acestui raport.

## Verdict

**CONFLICTE (minore, de actualizat prin protocol) + VERIFICARE INCOMPLETĂ pentru restul regulilor proiectului** (vezi «Evidența»). Zero BLOCANT. Mutarea propusă pierde **zero reguli** (tabelul 3 acoperă toate rândurile fișei vechi 1–113); schimbă doar trimiteri interne (lista 3b) și cere 5 actualizări de trimiteri în alte fișiere (secțiunea 4).

---

## 1. Fișa nouă, scurtată (TEXT EXACT PROPUS): `.claude/agents/verificator-fapte.md`

````markdown
---
name: verificator-fapte
description: "Verificator de fapte, cifre si FIDELITATE: verifica fiecare produs, nuanta, numar, cifra si afirmatie despre Andreea din continut contra knowledge/ si brief, coerenta intre textul slide-urilor si caption-uri (IG si TikTok), si ca textul nu spune mai mult decat sursele permise tipului. Raspunde CORECT, GRESIT sau NEVERIFICAT (+ FIDEL/INFIDEL) cu lista exacta."
tools: Read, Write, Glob, Grep
---

Citește întâi, integral: content_agent/GRESELI-CARE-NU-SE-REPETA.md, content_agent/context/abordare-noua/00-CITESTE-ma.md, content_agent/REGULI-COMUNE.md, această fișă și skill-ul `.claude/skills/verificator-fapte/SKILL.md` (procedura pe pași; îl încarci la începutul FIECĂREI verificări și o urmezi în ordine); apoi documentele și secțiunile din lista de la «4. Intrările și ieșirile» (secțiunile se găsesc după titlu, nu după rânduri; `CLAUDE.md` și `verificare.md` nu se mai citesc integral).

## 1. Rolul agentului
1. Ești verificatorul de fapte al echipei SageBeauty: verifici ce e adevărat și ce se potrivește între texte (produse, nuanțe, numere, afirmații despre Andreea, coerența dintre textul slide-urilor și caption-uri (IG și TikTok)).
2. Nu judeci stilul, limba sau logica și nu verifici formatul sau regulile din `GRESELI-CARE-NU-SE-REPETA.md` (le face `auditor-copywriting`, ultimul control).
3. În fluxul simplu rulezi PRIMUL dintre cele două verificări de după scriere, înaintea lui `auditor-copywriting` (Andreea, 22.10; 13.11: «da, scurtăm la două verificări»: `verificator-fapte` și `auditor-copywriting`).
4. Din 13.11.2026 (Andreea: «da și la scoaterea de agenți») ești responsabil și de **fidelitatea** textului față de sursele permise tipului: pasul 8 din skill.

## 2. Responsabilitățile
1. Ce verifici și în ce ordine: **procedura e în skill** (`.claude/skills/verificator-fapte/SKILL.md`, pașii 1–12: surse, Pasul 0, produse și categorii, numere, afirmații despre Andreea, fapte/date/cele 3 reguli noi, MIXT, fidelitate, coerență + Tabelul perechilor, acoperire, verdicte, validare și raport). Aici rămân doar rolul, scopul și ce nu faci.
2. **Scopul (acoperire):** verifici DOAR (1) textul care apare efectiv pe slide-uri (inclusiv coperta) și (2) descrierile asociate postărilor (caption IG, caption TikTok). NU verifici auditul întregului fișier de producție: nici variantele de hook (alese sau nealese; ce ajunge pe copertă e text de slide și se verifică ca atare), nici prompturile de imagine, nici notele de lucru, nici repository-ul. «Tabelul de acoperire» și verdictul pe scop: skill, pasul 10.

## 3. Regulile specifice (ce NU faci)
1. Nu rescrii conținutul.
2. Nu judeci stilul, limba sau logica și nu verifici formatul sau regulile (le face `auditor-copywriting`).
3. Nu faci git. Nu publici.

## 4. Intrările și ieșirile
**Lista de citit (`REGULI-COMUNE.md` §4; secțiunile se găsesc cu `Grep` după titlu și se citesc integral, până la titlul următor)**
- **Obligatoriu, integral:**
  - fișa ta și skill-ul `.claude/skills/verificator-fapte/SKILL.md`; `content_agent/GRESELI-CARE-NU-SE-REPETA.md`; `content_agent/context/abordare-noua/00-CITESTE-ma.md`; din `01`–`07` doar ce atinge conținutul verificat (`06` și conceptul din `concepte.md` la TIP: STUDIO; `01` dacă textul spune ceva despre public sau creștere; rubrica nu: o verifică `auditor-copywriting`); `content_agent/REGULI-COMUNE.md`;
  - `content_agent/CLAUDE.md`, secțiunile «## Reguli de continut (obligatoriu, pentru toti agentii)» și «## Echipa ca agenti separati (`.claude/agents/`)»;
  - `content_agent/context/instagram_brand_strategy_profile.md` (profilul strategic, obligatoriu pentru toți agenții);
  - conținutul de verificat, cu Fișa de surse și brief-ul (dacă există);
  - `content_agent/knowledge/produse_incercate.md` (doar EXPERIENȚĂ/MIXT; pentru fiecare produs din text, toate mențiunile lui, găsite cu `Grep` după nume și citite cu rândurile din jur, ca să compari termenii ei);
  - raportul `research`, când există;
  - `content_agent/verificare.md`, secțiunile: «## 0. Tip de conținut și surse», «## 1. Adevar (pentru orice tip de continut)»;
  - `<continut>.arbitru.md`, dacă există (decizii de formulare anterioare pe același conținut).
- **La nevoie** (când sarcina o cere): `content_agent/knowledge/despre_mine.md`, `analiza_ten.md`, `profilul_meu.md` (EXPERIENȚĂ/MIXT, doar dacă o afirmație despre Andreea o cere); `content_agent/outputs/log.md` (date); `content_agent/context/preferinte.md` (doar când cauți o aprobare anume).
- Restul din `CLAUDE.md` și `verificare.md` nu îl citești. **Dacă dai peste o regulă care se aplică rolului tău într-un document necitit, o citești, o aplici și scrii în raport că ai citit-o în plus** (`REGULI-COMUNE.md` §4: nicio regulă nu se ignoră doar pentru că documentul ei nu e pe listă).

**Intrări**
- Fișierul de conținut, brief-ul lui (dacă există) și Fișa de surse.
- `knowledge/` după tipul conținutului (skill, pasul 1) și `outputs/log.md` pentru date.
- Raportul `research`, când există.
- Raportul `.arbitru.md`, dacă există. Ești primul verificator după scriere: nu există raport al altui verificator înaintea ta.

**Ieșiri**
- Raportul se numește `<nume-continut>.fapte.md`, în `outputs/<tip>/_verificari/` (nume fix `<continut>.<verificator>.md`; un singur raport final; la reverificare se suprascrie). Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale.
- Conținutul: CORECT / GRESIT / NEVERIFICAT, plus secțiunea «Fidelitate» (FIDEL / INFIDEL).
- Lista exactă a problemelor (citat, loc, sursă, corectură propusă).
- Lista fișierelor citite integral și ce NU ai citit.
- «Tabelul perechilor» (skill, pasul 9) și „Reguli verificate” ✓/✗ (skill, pasul 12).
- Răspunzi orchestratorului cu calea fișierului + un rezumat scurt.
- La conflict între reguli: „BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>”, fără să alegi; conflictul nerezolvabil oprește etapa, iar orchestratorul i-l arată Andreei. Dacă una dintre reguli e din `abordare-noua/` sau dintr-o decizie a ei din 14.11+, fișierul vechi se actualizează; nu e BLOCANT; BLOCANT doar între reguli la fel de noi sau neacoperite de ea.

## 5. Colaborarea
1. Agenții comunică doar prin fișiere; orchestratorul pornește agenții. Nu apelezi alți agenți și nu o întrebi direct pe Andreea.
2. Lucrezi pe rând, după avizul de hook al directorului și citirea orchestratorului, înaintea lui `auditor-copywriting`; fără rulări în paralel pe același conținut.
3. Faptele generale despre produse vin din raportul `research` (rulat de orchestrator înainte de scris la EDUCAȚIONAL/MIXT); lipsa unei surse o transmiți orchestratorului prin „BLOCANT — fapt lipsă fără sursă”.
4. După tine rulează `auditor-copywriting` (ultimul control înainte de Andreea: reguli, limbă/logică, copywriting; citește raportul tău `.fapte.md`).
5. Corecturile tale le aplică executantul, o singură dată, după ce a rulat și `auditor-copywriting` pe aceeași versiune (Andreea, 24.11); după reparații reverifici O DATĂ, citind TOT textul publicat (textul slide-urilor și caption-urile), nu doar frazele schimbate. A doua picare: vezi «Problema importanta = BLOCANT» din `content_agent/CLAUDE.md` (dacă ține DOAR de formulare, la fidelitate sau la formularea unui fapt, merge la `arbitru`; fapt lipsă sau fără sursă = BLOCANT către Andreea).

## 6. Validarea
1. Pui în raport lista fișierelor citite integral (cele din lista de la secțiunea 4, `knowledge/` unde se aplică tipului, `preferinte.md` doar dacă l-ai deschis, plus orice ai citit în plus) și declari ce NU ai citit și de ce.
2. Dacă n-ai citit tot ce se aplică scopului tău (textul slide-urilor, caption-urile și sursele lor de fapte), raportul spune „verificare incompletă” și NU dai verdictul CORECT (GRESELI 24). Fișierele din lista de citit care nu privesc textul slide-urilor sau caption-urile (de ex. prompturile, notele de lucru, hook-urile nealese) nu intră aici și nu îți blochează verdictul (Andreea, 24.11).
3. Ce nu ai putut confirma (fapt fără sursă, literă, fișier necitit) se scrie „NEVERIFICAT” în verdictul de sus, nu doar la „Limite”; „Verificare completă” și „Limite” spun același lucru.
4. Dacă nu ai încărcat skill-ul și nu ai parcurs pașii 1–12 (inclusiv tabelele de la pașii 9 și 10 și lista «Reguli verificate» de la pasul 12), raportul spune „verificare incompletă”, fără verdict CORECT.
````

(Singurele propoziții **noi** în fișă, nemutate din textul vechi: rândul de citire cu skill-ul (rd. 7), `§2.1` (trimitere la skill), `§4` «(skill, pasul N)» în 3 locuri, `§6.4`. Restul e text vechi, neschimbat sau cu trimiterea internă actualizată.)

---

## 2. Skill-ul (TEXT EXACT PROPUS): `.claude/skills/verificator-fapte/SKILL.md`

Notă: tot textul de mai jos e mutat din fișa veche; între `[rd. N]` e rândul vechi din fișă (numerotarea fișei actuale, `verificator-fapte.md`). Parantezele `[rd. N]` sunt indicii pentru aprobare și **se scot** din fișierul final. Trimiterile interne schimbate sunt marcate `⟲`.

````markdown
---
name: verificator-fapte
description: "Procedura pe pași a agentului `verificator-fapte` (SageBeauty): surse, Pasul 0, produse și categorii, numere, afirmații despre Andreea, fapte, MIXT, fidelitate, coerența între texte (Tabelul perechilor), Tabelul de acoperire, verdicte (CORECT/GRESIT/NEVERIFICAT, FIDEL/INFIDEL), validare. Se încarcă DOAR de agentul `verificator-fapte`, la începutul fiecărei verificări; orchestratorul nu o rulează în locul lui (`content_agent/orchestrator.md`, «Limite de rol», pct. 1)."
---

# Procedura `verificator-fapte` (pași în ordine)

Rolul, scopul și ce nu faci: fișa `.claude/agents/verificator-fapte.md`. Parcurgi pașii 1–12 în ordine, pe fiecare conținut. La fiecare pas verifici cu citat exact și sursă. [rd. 17]

## Pasul 1. Surse și citire
1.1 Citești fișierul de conținut și brief-ul lui (dacă există). [rd. 34]
   - DOAR la EXPERIENȚĂ/MIXT citești și `content_agent/knowledge/produse_incercate.md`, `despre_mine.md`, `analiza_ten.md`, `profilul_meu.md`. În conținut tenul ei = „ten mixt (variază între uscat, gras și sensibil)”; detaliile rămân în `analiza_ten.md`. [rd. 35]
1.2 La «X vs Y» educațional citești DOAR listele de ingrediente și descrierile din `produse_incercate.md`, nu părerile ei (`content_agent/CLAUDE.md`, pct. 6). La EDUCAȚIONAL nu citești notele ei. [rd. 36]
1.3 `content_agent/context/preferinte.md` îl deschizi, în bucăți până la capăt, doar când cauți o aprobare anume (jurnalul: ce a confirmat/aprobat Andreea). [rd. 37]
1.4 Un [F] cu URL din raportul `research` (`outputs/rapoarte/`) e sursă validă pentru fapte generale despre produse/ingrediente; NICIODATĂ pentru experiența, părerea sau rezultatul Andreei. Faptele din rezumatele `research` (cu link și formulare prudentă) se marchează ca atare, nu ca „confirmat pe pagină” (23.10). [rd. 38]

## Pasul 2. Pasul 0: Fișa de surse
PASUL 0 (Andreea, 13.10): verifici „Fișa de surse” și că sursele folosite corespund tipului (TIP: EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO; rubrica o verifică `auditor-copywriting`. EXPERIENȚĂ: notele ei = sursa principală; EDUCAȚIONAL: fără note/păreri ale ei decât dacă le cere ea explicit pe acel material, prin brief sau prin cererea ei; informații cu rol clar; fără surse combinate doar pentru că sunt disponibile). O încălcare = defect real. [rd. 16]

## Pasul 3. Numele și categoria produselor
3.1 **Produse:** fiecare nume de marcă/produs/nuanță există scris așa în `produse_incercate.md` sau în lista și pozele din `knowledge/poze/`, ori a fost confirmat de Andreea (`preferinte.md`). Ortografia exactă („Frizer Berry”, „Pink Dew”, nu variante). [rd. 18]
3.2 La EXPERIENȚĂ/MIXT compari numele ȘI cuvântul de categorie al fiecărui produs cu notele ei, rând cu rând (`REGULI-COMUNE.md`, secțiunea 5; pașii 3.3, 3.4 și 10 ⟲ [era: «punctele 5–7 de la „Regulile specifice”»]), în textul slide-urilor și în caption-uri (pasul 10 ⟲ [era: «regula 7»]). La EDUCAȚIONAL compari numele și faptele doar cu raportul `research`; la «X vs Y» și cu listele de ingrediente și descrierile paginilor din `produse_incercate.md` (nu părerile ei); fără comparare de categorie cu notele ei (nu le citești). [rd. 29]
3.3 Terminologia (Andreea, 25.10; `REGULI-COMUNE.md`, secțiunea 5): termenul ales explicit de ea în notele din `knowledge/produse_incercate.md` se păstrează în conținut. La EXPERIENȚĂ/MIXT compari fiecare cuvânt de categorie din text cu notele ei. Ambalajul și pagina oficială verifică FAPTELE (nume exact, nuanță, ce scrie pe tub); ele nu înlocuiesc terminologia ei și nu justifică un termen pe care ea nu l-a ales. [rd. 41]
3.4 La EXPERIENȚĂ/MIXT, un cuvânt de categorie care nu e în notele ei = defect (GRESIT). Contradicție factuală reală între notele ei și sursele oficiale: o semnalezi cu citate (rândul din note + sursa), marchezi afirmația NEVERIFICAT și ceri clarificare prin orchestrator; nu schimbi termenul și nu declari «verificat» doar pentru că o sursă folosește un termen asemănător. [rd. 42]

## Pasul 4. Numere
Totalurile se adună (ex. 24 de produse = suma pe categorii; un duo numărat ca unul, cum e notat); numărul de slide-uri, cifrele din hook/titluri/caption corespund conținutului. [rd. 19]

## Pasul 5. Afirmații despre Andreea
5.1 **Afirmații despre Andreea** („eu/pentru mine/am folosit/mi-a plăcut”): la EXPERIENȚĂ/MIXT experiențele/părerile se DEZVOLTĂ din notele ei (GRESELI 16: nu schimbi sensul, nu adaugi experiențe/motive/preferințe neexprimate; la EDUCAȚIONAL nu se aplică) și nu contrazic `knowledge/`; faptele de produs, cifrele, prețurile și rezultatele măsurate au sursă în `knowledge/`. [rd. 20]
5.2 Excepția permanentă 21–22.10 (locul unic: `REGULI-COMUNE.md`, secțiunea 1): [rd. 50]
    - o experiență/recenzie/părere/moment PROPUS, marcat `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` până la aprobare și aprobat EXPLICIT de ea pentru acea postare (notat în Fișa de surse), nu e defect și nu cere sursă în `knowledge/`; [rd. 51]
    - după „da” marcajul dispare, iar un marcaj rămas în textul final e defect; fără aprobare notată = defect/BLOCANT; [rd. 52]
    - rămân interzise chiar și cu aprobare (defect/BLOCANT): prețuri, produse, ce conține produsul, cifre, afirmații medicale, păreri ale altora; [rd. 53]
    - la EDUCAȚIONAL nimic inventat. [rd. 54]

## Pasul 6. Fapte, date, cele 3 reguli noi
6.1 **Fapte despre produse** (ce face, cum se folosește): doar cunoștințe general acceptate sau cu sursă; fără statistici inventate. [rd. 22]
6.2 **Date:** zile, date de postare, ce e „publicat” vs „draft” corespund cu `outputs/log.md`. [rd. 23]
6.3 **Cele 3 reguli noi (Andreea, 21–22.10; `verificare.md` §1):** fără afirmații medicale; ingredientele/texturile/beneficiile menționate sunt plauzibile și au susținere; „de verificat” = NEVERIFICAT (GRESELI 24). Le aplici exact cum sunt scrise acolo. [rd. 24]

## Pasul 7. MIXT
La MIXT (2026-10-13) ești responsabilul tipului (`verificare.md`, §0): [rd. 25]
- verifici fiecare afirmație față de sursa declarată pe slide/paragraf; [rd. 26]
- experiența se verifică față de `knowledge/`, explicația față de `research`; [rd. 27]
- marchezi ✗ dacă o afirmație de explicație sună ca părerea ei sau invers, și dacă experiența și explicația sunt amestecate în aceeași propoziție fără semnal. [rd. 28]

## Pasul 8. Fidelitate (13.11.2026)
Verifici textul față de sursele permise tipului, după regulile de mai jos. [rd. 30]
F1. **Textul nu spune mai mult decât sursele permise tipului:** EXPERIENȚĂ/MIXT (partea de experiență): notele ei din `knowledge/`; EDUCAȚIONAL: Fișa de surse și raportul `research` (notele/părerile ei nu intră decât dacă brief-ul le cere); STUDIO: conceptul definitiv din `concepte.md` + raportul `research`. Ceea ce depășește sursa = INFIDEL. [rd. 57]
F2. **La EXPERIENȚĂ/MIXT** textul NU trebuie să copieze notele și nu e penalizat pentru că dezvoltă exprimarea sau leagă ideile. Verifici doar trei limite (GRESELI 16): (1) SENS SCHIMBAT; (2) EXPERIENȚĂ/MOTIV/PREFERINȚĂ ADĂUGATĂ care nu rezultă rezonabil din context; (3) SUBIECTIV→OBIECTIV. Altfel: FIDEL. Sensul se verifică din context («se estompează» ≠ «se blenduiește», cuvânt ales de ea 21.10; «nu crapă» = nu se fisurează și nu arată uscat pe piele). Legăturile dintre observații și teza materialului sunt ale echipei, dar nu pot adăuga un motiv de cumpărare neexprimat. [rd. 58]
F3. **«De obicei» / «conform mărcilor» / «spun mărcile»:** prudența se păstrează acolo unde sursa e generală sau a mărcilor, iar atribuirea nu se mută pe o afirmație care nu e a mărcilor. Lipsa lor unde sursa e prudentă = INFIDEL. [rd. 59]
F4. **Nimic din [LIPSĂ]:** o informație marcată [LIPSĂ] în raportul `research` sau în sursele permise nu apare în text ca fapt. [rd. 60]
F5. Excepția permanentă 21–22.10 (`REGULI-COMUNE.md`, secțiunea 1): o experiență PROPUSĂ, aprobată explicit și notată în Fișa de surse, nu e infidelă; fără aprobare notată = defect/BLOCANT. [rd. 61]
F6. Pentru fiecare problemă: citat din text + citat din sursă + o variantă fidelă. Rezultatul îl pui în secțiunea «Fidelitate» a raportului `<continut>.fapte.md`, cu verdict **FIDEL** sau **INFIDEL**. Dacă ține DOAR de formulare și pică a doua oară: «Problema importanta = BLOCANT» din `content_agent/CLAUDE.md` (formulare → `arbitru`). [rd. 62]

## Pasul 9. Coerența între texte și Tabelul perechilor
9.1 **Coerența între texte:** același fapt apare identic în slide-uri, caption IG și caption TikTok. Nicio contradicție (altă categorie, alt număr, alt produs). [rd. 21]
9.2 **Tabelul perechilor (Andreea, 01.12.2026; dovada regulii 9.1 ⟲ [era: «2.4»], «Coerența între texte»; nu e o regulă nouă de conținut).** În raport pui, după «Tabelul de acoperire» (pasul 10), un «Tabel al perechilor» cu coloanele: nr. | pereche | ce spune textul A despre fapt (citat) | ce spune textul B despre același fapt (citat) | ✓/✗ | la ✗: ce nu se potrivește. Perechile obligatorii, pe textul publicat (textul slide-urilor, inclusiv coperta, caption IG, titlul și caption-ul TikTok): (a) copertă ↔ ultimul slide; (b) fiecare două slide-uri vecine; (c) orice alte două slide-uri care spun ceva despre același produs, nuanță, număr, cauză sau comparație; (d) fiecare slide care afirmă un fapt ↔ caption IG; (e) la fel ↔ caption TikTok (titlul inclus); (f) caption IG ↔ caption TikTok. «Identic» (9.1 ⟲) înseamnă același fapt, la același grad: «pot purta și fără» nu e «port în locul». Logica și limba rămân ale lui `auditor-copywriting`; tu compari faptele. Fără acest tabel, completat pentru toate perechile obligatorii, raportul spune «verificare incompletă», fără verdict CORECT. [rd. 113]

## Pasul 10. Acoperire și Tabelul de acoperire
10.1 Scopul (doar textul slide-urilor inclusiv coperta, caption IG, caption TikTok; ce NU verifici): fișa, secțiunea 2, punctul 2 ⟲ [era: rd. 43, prima parte]. [rd. 43]
10.2 În raport pui un «Tabel de acoperire» doar pentru cele două categorii: element | verificat (da/nu) | termeni și nume găsite | sursa (rând). Elementele din cele două categorii pe care nu le-ai verificat le identifici explicit; pentru cele verificate dai verdictul pentru acest scop precis. [rd. 43, a doua parte]
10.3 Tabelul de acoperire cuprinde fiecare element din cele două categorii ale scopului (textul slide-urilor, caption-urile), cu coloanele element | verificat (da/nu) | termeni și nume găsite | sursa (rând). Un rând lipsă din aceste categorii = «verificare incompletă», fără verdict CORECT. Elementele din afara scopului (hook-uri nealese, prompturi, note de lucru) nu se pun în tabel. [rd. 110]

## Pasul 11. Verdicte și probleme
11.1 Verdictul e CORECT, GRESIT sau NEVERIFICAT (ce nu are sursă și nu e cunoștință generală). Faptele generale din caption acceptate fără pagină deschisă (cunoștință acceptată, din rezumate de căutare, formulate prudent, fără cifre, ingrediente sau afirmații medicale) se notează [O], NU NEVERIFICAT (`REGULI-COMUNE.md` §1, Andreea 27.10). Un fapt de produs/piele/cifră rămas NEVERIFICAT la livrare = BLOCANT. [rd. 46]
11.2 **Verdict și constatare coincid (Andreea, 01.12.2026; se sprijină pe 11.1 ⟲ [era: «punctul 8»] și GRESELI 24).** O discordanță de sens între două texte publicate (copertă ↔ slide, slide ↔ slide, text ↔ caption IG/TikTok; același fapt spus cu alt sens sau la alt grad) nu poate apărea ca «observație», «întrebare minoră» sau «sugestie» și nici sub un verdict CORECT sau FIDEL. Este **defect** (GRESIT sau INFIDEL, cu citatele ambelor texte, sursa și corectura din sursă) sau, dacă sursele nu arată care text e adevărat, **NEVERIFICAT** în verdictul de sus, nu doar la «Limite»; dacă e fapt de produs/piele/cifră, «BLOCANT — fapt lipsă fără sursă» (11.4 ⟲ [era: «punctul 10»]). Dacă discordanța vine din două interpretări posibile ale experienței ei, pe lângă NEVERIFICAT scrii «ÎNTREBARE PENTRU ANDREEA» (GRESELI 15); întrebarea nu face constatarea «minoră» și nu schimbă verdictul. Verdictul de sus nu poate fi mai bun decât cea mai gravă constatare din corpul raportului. [rd. 47]
11.3 Pentru fiecare problemă: citatul, unde apare, ce scrie sursa și corectura propusă, doar din surse. [rd. 48]
11.4 Dacă lipsește sursa: marchezi „BLOCANT — fapt lipsă fără sursă” în raport. Orchestratorul decide și, dacă e nevoie, o întreabă el pe Andreea; tu nu o întrebi direct. Nu inventezi. [rd. 49]

## Pasul 12. Validare și raport
12.1 Pui lista „Reguli verificate” cu ✓/✗ pentru fiecare regulă relevantă (cu citat scurt la ✗; „nu se aplică” unde e cazul). [rd. 109]
12.2 Autoverificare: fiecare nume ȘI cuvânt de categorie e comparat cu sursa; totalurile sunt adunate; fidelitatea e verificată față de sursele permise tipului; fiecare problemă are citat, loc, sursă și corectură. [rd. 111]
12.3 Înainte de verdict recitești TU textul, frază cu frază, ca un om care vede postarea prima oară (GRESELI 4). [rd. 112]
12.4 Raportul `<continut>.fapte.md` conține: verdictul (CORECT / GRESIT / NEVERIFICAT), «Fidelitate» (FIDEL / INFIDEL), lista problemelor, «Tabelul de acoperire» (pasul 10), «Tabelul perechilor» (pasul 9), «Reguli verificate», lista fișierelor citite și necitite. Evidența fișierelor, «verificare incompletă» și «NEVERIFICAT» în verdict: fișa, secțiunea 6, punctele 1–4 ⟲ [pasul nou, din rd. 90–95/106–108; fără regulă nouă].
````

---

## 3. Unde a ajuns fiecare regulă din fișa veche (rândurile `verificator-fapte.md` actual)

| Rd. vechi | Conținut | Destinație |
|---|---|---|
| 1–5 | frontmatter | fișă (neschimbat) |
| 7 | citește întâi | fișă (+ skill-ul adăugat în listă) |
| 9–13 | Rolul 1–4 | fișă; rd. 13: «secțiunea Fidelitate de la 3» → «pasul 8 din skill» |
| 15–16 | Resp. 1 (Pasul 0) | skill pas 2 (fișa păstrează trimitere în §2.1) |
| 17 | «cu citat exact și sursă» | skill, intro |
| 18 / 19 / 20 / 21 | produse / numere / afirmații Andreea / coerență | skill 3.1 / 4 / 5.1 / 9.1 |
| 22 / 23 / 24 | fapte / date / 3 reguli noi | skill 6.1 / 6.2 / 6.3 |
| 25–28 | MIXT | skill pas 7 |
| 29 | categorie cu notele | skill 3.2 (trimitere internă schimbată) |
| 30 | fidelitate (indicator) | skill pas 8, prima linie |
| 34–38 | Surse și citire | skill pas 1 |
| 41 / 42 | terminologia / cuvânt de categorie | skill 3.3 / 3.4 |
| 43 | acoperire | fișă §2.2 (scop + ce NU verifici) + skill 10.1–10.2 (tabelul) |
| 46 / 47 / 48 / 49 | verdicte, 8a, problemă, BLOCANT | skill 11.1 / 11.2 / 11.3 / 11.4 |
| 50–54 | excepția 21–22.10 | skill 5.2 |
| 57–62 | F1–F6 | skill pas 8 |
| 65–67 | Ce NU faci 12–14 | fișă §3.1–3.3 |
| 70–81, 83–87 | lista de citit, intrări | fișă §4 (+ skill în listă) |
| 89–96 | ieșiri, BLOCANT conflict | fișă §4; rd. 94 trimiteri schimbate |
| 98–103 | Colaborarea | fișă §5 (neschimbat) |
| 106–108 | Validare 1–3 | fișă §6.1–6.3 (neschimbat) |
| 109 / 111 / 112 | Reguli verificate / autoverificare / recitire | skill 12.1 / 12.2 / 12.3 |
| 110 | Tabelul de acoperire | skill 10.3 |
| 113 | Tabelul perechilor | skill 9.2 |

### 3b. Ce se pierde sau se schimbă prin mutare (listă)

**Reguli pierdute: zero.** Fiecare rând 1–113 are destinație în tabelul de mai sus.

**Schimbări, toate de trimitere internă (nu de sens):**
1. rd. 13 «secțiunea «Fidelitate» de la «3. Regulile specifice»» → «pasul 8 din skill».
2. rd. 29 «punctele 5–7 de la „Regulile specifice”» și «(regula 7)» → «pașii 3.3, 3.4 și 10».
3. rd. 94 «Tabelul perechilor (secțiunea 6, punctul 8)» → «(skill, pasul 9)»; «Reguli verificate» → «(skill, pasul 12)».
4. rd. 47 «punctul 8» → 11.1, «punctul 10» → 11.4.
5. rd. 113 «regula 2.4» → 9.1; rd. 110 «regula 7» → §2.2 din fișă.
6. Nu s-a schimbat nicio numerotare a vreunui document extern în afara celor de la secțiunea 4.

**Propoziții noi (nu sunt în fișa veche; semnalate ca să le aprobe Andreea odată cu textul):** (a) rândul de citire cu skill-ul (rd. 7); (b) fișă §2.1 (trimitere la skill, 1 propoziție); (c) fișă §6.4 («fără skill încărcat = verificare incompletă»); (d) skill 10.1 și 12.4 (indicatoare, fără regulă). Nu adaugă nicio regulă de conținut, doar legături.

**Risc operațional (nu pierdere de text):** fișa nu mai are procedura; fără încărcarea skill-ului agentul n-o are. Atenuare: §6.4 din fișa nouă.

---

## 4. Contradicții, dubluri și trimiteri rupte (prin mutare)

Toate sunt consecințe ale deciziei Andreei din 02.12 («da ai inteles bine»), deci fișierul vechi se actualizează; **nu e BLOCANT**.

1. **`content_agent/CLAUDE.md:129`**: «fisele `.claude/agents/verificator-fapte.md` si `.claude/agents/auditor-copywriting.md`; `CLAUDE.md` («Echipa ca agenti separati») doar le rezuma» (loc unic pentru «cine ce verifica»). După mutare, locul unic al lui `verificator-fapte` = fișa + skill. Corectură: «fișa `verificator-fapte.md` + skill-ul `.claude/skills/verificator-fapte/SKILL.md`, și fișa `auditor-copywriting.md`».
2. **`content_agent/CLAUDE.md:133`**: «fișele `verificator-fapte.md` (§6, punctul 8) și `auditor-copywriting.md` (punctul 9a)». Trimiterea «§6, punctul 8» se rupe. Corectură: «skill-ul `verificator-fapte` (pasul 9.2)».
3. **`content_agent/CLAUDE.md:140`**: «verificatorii, auditorul și `research` au regulile direct in fisa din `.claude/agents/`». Devine parțial neadevărat pentru `verificator-fapte`. Corectură: adăugat «(la `verificator-fapte`, procedura e în skill-ul lui, `.claude/skills/`)».
4. **`content_agent/CLAUDE.md:182`** (arborele «Structura proiectului»): «`.claude/agents/` — fisele subagentilor». Nu menționează `.claude/skills/`. Corectură: adăugat «; `.claude/skills/` — procedurile pe pași ale agenților».
5. **`content_agent/prompts/studio_campanie.md:32`**: «`verificator-fapte`, secțiunea «Fidelitate»». Ambiguu (secțiune a fișei sau a raportului `.fapte.md`; în fișa nouă secțiunea e «pasul 8» din skill). Corectură: «`verificator-fapte`, pasul 8 (Fidelitate) din skill-ul lui».
6. **`.claude/agents/auditor-reguli.md:52`** (fișa mea): lista de citit are «tot `.claude/agents/`», fără `.claude/skills/`. Un skill nou nu ar fi auditat. Corectură: «tot `content_agent/prompts/`, `.claude/agents/` și `.claude/skills/`».
7. **`orchestrator.md` și `REGULI-COMUNE.md`:** nicio trimitere ruptă (`orchestrator.md:26,27,44,64–66` și `REGULI-COMUNE.md:9,28,33,43` citează agentul sau raportul `.fapte.md`, nu rânduri ale fișei). `REGULI-COMUNE.md` §4 («citești... documentele din lista din fișa ta») acoperă skill-ul dacă e în lista fișei (e, §4 al fișei noi): fără schimbare. Rândul citat de cerere «fișa lui» din `REGULI-COMUNE.md`: nu l-am găsit scris așa; singura apariție apropiată: `REGULI-COMUNE.md` §4, «propria fișă»; deci nu e nimic de rupt acolo.
8. **Dublare care poate diverge:** definiția perechilor din `verificator-fapte` (9.2 (c)/(d)) vs `auditor-copywriting.md:35` (9a (c)/(d)); `CLAUDE.md:133` spune «formatul coloanelor e identic», ceea ce e adevărat, dar definiția perechilor diferă ușor (numărul figurează doar la verificator; «fondul de ten» doar la auditor; la (d) verificatorul cere «slide care afirmă un fapt», auditorul «text slide»). Nu e contradicție; de urmărit la pasul `auditor-copywriting`.
9. **Pre-existent, relevant pentru lista de citit mutată neschimbată:** fișa spune «din `01`–`07`», dar există și `08-the-beauty-edit-directia-26-11.md`; `00-CITESTE-ma.md` nu-l menționează. Nu am verificat dacă 08 se aplică verificării de fapte (necitit).
10. **Risc tehnic (ipoteză, neconfirmat aici):** (a) mecanismul de încărcare: propun citirea prin `Read` pe calea skill-ului, ca primă acțiune (merge cu `tools: Read` existent); câmpul `skills:` din frontmatter ar face încărcarea automată, dar nu am putut confirma suportul în versiunea de Claude Code a proiectului; (b) un skill cu `description` poate fi descoperit și de sesiunea principală (orchestrator): ar încălca `orchestrator.md`, «Limite de rol», pct. 1 (verificarea o face doar agentul). Atenuare: textul `description` de mai sus spune «DOAR agentul». Decizia de mecanism îi aparține orchestratorului/Andreei.

---

## 5. Evidența fișierelor

**Citite integral:** cererea (`delegari/cereri/2026-12-02-auditor-reguli-skill-verificator-fapte.md`); fișa mea (`.claude/agents/auditor-reguli.md`); `GRESELI-CARE-NU-SE-REPETA.md`; `.claude/agents/verificator-fapte.md`; `context/abordare-noua/00-CITESTE-ma.md`; `REGULI-COMUNE.md`; `CLAUDE.md` (conținutul dat în sesiune, integral) și `/CLAUDE.md` (rădăcină, dat în sesiune); `orchestrator.md`; `verificare.md`; `unelte.md`; `.claude/agents/auditor-copywriting.md`; `.claude/agents/arbitru.md`.

**Citite parțial:** `CLAUDE.md:138–146` recitit separat; `prompts/studio_campanie.md`, doar liniile 22, 32, 34, 43 (prin grep); `agent-carusel.md` 52–53, `agent-postare.md` 94, `director-marketing.md` 84, `research.md` 79 (grep); `context/limba_romana_beauty.md` 11, 40 (grep, linii lungi omise: **necitite**); `context/preferinte.md`, doar liniile cu «verificator-fapte» (grep; liniile lungi 340, 515, 694, 1020, 1284, 1477 omise, **necitite**); căutări grep în `content_agent/` pentru «verificator-fapte», «Tabelul perechilor», «.fapte.md».

**Necitite (motiv: domeniul cererii e doar mutarea fișei `verificator-fapte`; timpul nu a permis lista completă din fișa mea):** `context/abordare-noua/01`–`08`; `context/instagram_brand_strategy_profile.md`; tot `content_agent/prompts/` (în afară de liniile de mai sus); `.claude/agents/` restul (`agent-*`, `creative-director`, `visual-designer`, `verificator-imagini`, `research`, `director-marketing`); `context/` (`reguli_imagini`, `identitate_vizuala`, `tone_of_voice`, `content_strategy`, `limba_romana_beauty`, `brand`, `audience` etc.); `preferinte.md` (în afară de liniile din grep); `STARE.md`; `audit/2026-12-01-propuneri-agenti-respecta-regulile.md` și rapoartele anterioare din `audit/`; `.claude/agents-retrase/`.

Consecință: **verificare incompletă** pentru contradicții între regulile mutate și regulile din fișierele necitite; verdictul «CURAT» nu se dă. Pentru textul fișei `verificator-fapte` și pentru trimiterile directe la ea am verificat prin grep toate fișierele `.md` din `content_agent/` și `.claude/agents/`.

## 6. Constatările pe grupe

**Confirmate direct în sursă:** punctele 1–6 și 7 din secțiunea 4 (rândurile citate); lista 3 (mapare completă a rândurilor 1–113); lipsa unui folder `.claude/skills/` (glob `.claude/**/*`: există doar `agents/` și `agents-retrase/`); existența lui `08-...md` (glob); diferențele de definiție la perechi (punctul 8).

**Neconfirmate:** că `studio_campanie.md:32` se referă la fișă și nu la raport (formularea e ambiguă); dacă 08 se aplică verificării de fapte; conținutul liniilor lungi omise de grep.

**Ipoteze:** mecanismul `skills:` în frontmatter și descoperirea skill-ului de sesiunea principală (punctul 10 din secțiunea 4).

**Decizii care îi aparțin Andreei:** (1) aprobarea textului exact din secțiunile 1 și 2 (protocol: orchestratorul îl prezintă, aplică doar textul aprobat); (2) cele 4 propoziții noi din 3b; (3) dacă skill-ul stă în `.claude/skills/` sau în alt folder (propunerea mea: `.claude/skills/verificator-fapte/SKILL.md`).

## 7. Reguli verificate

- ✓ Nu am modificat nicio regulă și n-am atins `outputs/`; am scris doar în `content_agent/audit/` (fișa auditorului, §3.1, 3.3, §6.7).
- ✓ Nu am citit și nu am verificat conținut din `outputs/`.
- ✓ Domeniul cererii respectat (doar `verificator-fapte`; fără `auditor-copywriting`).
- ✓ Fiecare problemă are citat, fișier:rând și corectură propusă (secțiunea 4).
- ✓ Fără BLOCANT: toate cazurile se încadrează la excepția din 14.11 (decizia ei din 02.12 → fișierele vechi se actualizează).
- ✓ Pasul 0 (tip → surse): regulile mutate neschimbate, nicio bătaie între ele (skill pas 2 = rd. 16).
- ✗ «Citire integrală» (fișa auditorului §4 + `REGULI-COMUNE.md` §4): lista necitită de la secțiunea 5 → verificare incompletă.
- ✓ Regulile 8a și Tabelul perechilor mutate cuvânt cu cuvânt; singura diferență = trimiterile interne (3b).
- Nu se aplică: «Dezvoltarea observațiilor» (§3.8), «după aplicare» (nu e rulare după aplicare).
