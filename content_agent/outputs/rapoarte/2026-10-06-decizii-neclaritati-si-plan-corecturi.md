# Deciziile Andreei la neclaritățile din audit + plan de corecturi (2026-10-06)

> **STATUS:** deciziile N1–N17 de mai jos sunt **APROBATE de Andreea** (mesajul ei din 06.10, care le declară „decizie aprobată, aplicată doar unde există efectiv un conflict”). Textul e rezumat fidel; formularea ei integrală e în conversație.
> **Aplicat deja:** doar N16 (corecția 27–43% → 19–43%, cu notă de trasabilitate în 3 locuri).
> **Neaplicat:** restul. Planul de mai jos arată **exact ce s-ar schimba și doar unde există un conflict real** cu aceste decizii. Se aplică după „Aprob” (poate fi pe grupe). Nu se modifică nicio regulă care nu intră în conflict.

## 1. Deciziile (rezumat)
- **N1** Agentul nu inventează experiențe/opinii/rezultate personale și nu le prezintă ca ale ei. Poate reformula informații furnizate de ea; dacă are nevoie de o formulare care nu rezultă din ele, o propune marcată `[DE APROBAT]`; ea decide; după aprobare se poate folosi.
- **N2** „Nu două personale la rând” și „cel puțin 1 personală/săptămână” **nu mai sunt reguli ferme**. Pilonul E orientativ, fără țintă. Frecvența activă = strategia aprobată (3 beauty + 1 flexibilă, minim 2, fără „eșec”).
- **N3** „Următorul item din plan” ≠ idee aprobată; ideea trece prin poarta 1. Strategia aprobată > șabloane/reguli vechi (E1 = 6–7 cuvinte; 4–7 slide-uri).
- **N4** Profilul 06.10 = sursa principală; deciziile ulterioare > regulile vechi; `CLAUDE.md` trebuie să reflecte ierarhia; planul din 29.09 nu e autoritate separată; fișierele de context se interpretează conform ierarhiei.
- **N5** Fotografii reale permise ca material când ea le furnizează/alege; fața ei rămâne AI; „imagine reală pe fiecare slide” ≠ obligația de fotografii reale (imagine realistă generată rămâne AI); agentul nu presupune că ea face poze noi — întreabă.
- **N6** Imaginile generate le verifică formal `verificator-imagini` (după generare, înainte de poarta 3); coordonatorul poate semnala, dar nu e verificatorul formal. Refacerea promptului/imaginii se face înainte de aprobarea finală.
- **N7** Grila „unde se pierde urmăritorul” nu e regulă activă; poate rămâne ca istoric/ipoteză; reactivare doar prin propunere aprobată separat.
- **N8** 3–5 h = timpul ei de lucru cu sistemul (include generarea și regenerarea imaginilor, aprobări etc.), nu durata totală; publică manual; la 15.10 se măsoară timpul real; 3–5 h = limită estimată, nu valoare măsurată.
- **N9** Reels: doar șablon în D, doar la cererea ei; „3–5 propoziții” nu e regulă universală activă.
- **N10** „Tot pachetul” = fluxul aprobat cu cele 3 porți, doar funcțiile relevante pentru acea postare (nu automat toți A–H).
- **N11** „Aprob” se referă doar la ce s-a cerut; nu e permisiune generală pentru modificări structurale sau `git push`; modificările structurale cer aprobare explicită înainte de push.
- **N12** „Să nu pară generată de AI” = calitate/realism, nu ascundere; o imagine AI nu se prezintă ca fotografie reală; „ilustrație AI” nu se adaugă automat; cerințele de etichetare ale platformei se tratează separat, nu se ignoră.
- **N13** „Citirea orchestratorului” = verificare internă a coordonatorului, nu etapă obligatorie care blochează postarea; fără etapă/agent nou.
- **N14** Regulile aprobate „în bloc” (30.09) rămân active doar dacă sunt compatibile cu ierarhia actuală; fără reconfirmare individuală. Emoji: plafon maxim 2–3, nu obligație.
- **N15** Nu se anulează automat postări/materiale existente; ce e postat rămâne neatins; itemii neimplementați din calendarul vechi și GoodieBox 06.10 **nu mai sunt obligații active** (rămân în istoric, nu se execută automat); GoodieBox 06.10 nu se publică fără decizie explicită nouă.
- **N16** Corectare 27–43% → 19–43% cu trasabilitate. **APLICAT.**
- **N17** Obiectiv: profil beauty credibil → primele colaborări/pachete PR; urmăritorii = indicator, nu scop separat. Praguri fixe de repetare (2 / 2–3) nu se fixează; ideile nu se validează/invalidează automat după un număr fix; experimentele se evaluează după protocolul lor, cu suficiente repetări.

## 2. Plan de corecturi — DOAR unde există conflict real (de aprobat)

**Grupa A — ierarhie și rutare (N3, N4, N10, N11, N13)**
1. `content_agent/CLAUDE.md` L41 (ierarhia): adaug la nivelul profilului „deciziile aprobate ulterior de Andreea” și „strategia aprobată 06.10” deasupra șabloanelor/regulilor vechi; precizez că `verificare.md`, `unelte.md`, `tone_of_voice.md`, `content_strategy.md`, `brand.md`, `audience.md`, `identitate_vizuala.md`, `plan_continut.md` sunt interpretate conform ei (N4).
2. `content_agent/CLAUDE.md` L45–48 + L53–54 („iei următorul item”, „alege altă categorie”): înlocuit cu „itemul din plan se **propune**; ideea o aprobă Andreea la poarta 1” (N3).
3. `content_agent/CLAUDE.md` L33–36 și `/CLAUDE.md` L19–22 („tot pachetul”): „se rulează funcțiile relevante din fluxul aprobat, cu cele 3 porți” (N10).
4. `content_agent/CLAUDE.md` L99 și `verificare.md` L116 („citirea orchestratorului”): reformulat ca verificare internă a coordonatorului, nu etapă obligatorie (N13).
5. `ai-system-manager.md` L25 și `unelte.md` L16 (git): „commit/push doar pentru ce a aprobat explicit; aprobarea unei postări nu acoperă modificări structurale sau push” (N11). `verificare.md` L129–131 (reparare autonomă a draft-urilor): conflict direct cu N11 → înlocuit cu „se raportează și se propune; nu se repară fără aprobare”.
6. `content_agent/CLAUDE.md` L49–51, `verificare.md` L18/L25–27, `tone_of_voice.md` L25, `preferinte.md` L36 (fraza „nu contează că inventezi”): aliniat la formularea N1 (reformulare a informațiilor ei; formulare nouă = `[DE APROBAT]`; fără a o prezenta ca experiență a ei fără aprobare). Convenția `[PAREREA MEA]` din `tone_of_voice.md` L25, carusel L108, postare L65 → `[DE APROBAT]` (N1).

**Grupa B — frecvență, personal, repetări (N2, N17, N15)**
7. `content_strategy.md` L36–44 (una personală / „nu două la rând” / „cel puțin 1”), `brand.md` L26–27, `plan_continut.md` L35 și L55 (80/20 rigid, „niciodată două personale la rând”), `preferinte.md` L50, L153, L198: marcate ca **înlocuite** (în `preferinte.md` doar marcaj de statut, nu ștergere) sau reformulate la „orientativ” (N2).
8. `content_strategy.md` L220–224, L258 și `director_marketing.md` L70 (ritm 4–5 „fix”; structura de 5 roluri): aliniat la 3+1, minim 2 (N2/N17). `preferinte.md` L71–72 („singura zi liberă = sâmbătă”) marcat înlocuit.
9. `haine_folosite.md` L29 și `content_strategy.md` L262 (praguri 2 / 2–3): marcate „orientativ, nu prag fix” (N17).
10. `brand.md` L12 („obiectiv de lucru: creștere”): reformulat — urmăritorii = indicator, scopul = profil credibil → PR (N17).
11. `plan_continut.md` / `outputs/log.md`: itemii neimplementați din calendarul vechi marcați „istoric, nu obligație activă”; GoodieBox 06.10 marcat „draft, RESPINS la QA, nepublicabil fără decizie nouă”; rândul „2026-10-08 (planificat Jo)” marcat la fel; **fără ștergeri, postările deja publicate neatinse** (N15). Statusul S1 (publicat 30.09) corectat doar dacă e evident din fișier.
12. `plan_continut.md` L29, L96, L114–115 (comentariu fixat) și planul din 29.09 ca autoritate (N4): marcat „nu e autoritate separată; subordonat strategiei 06.10”.

**Grupa C — imagini, vizual (N5, N6, N12, N14)**
13. `identitate_vizuala.md` L53–55 („fără excepție, fiecare imagine = prompt”) și `content_agent/CLAUDE.md` L27 / `verificare.md` L65 („imagine reală pe fiecare slide”): clarificat — fața ei = AI; fotografii reale (produse/obiecte/locuri/personale) doar când le alege ea; „imagine reală” = realistă, nu obligatoriu fotografie; nu se presupune că ea face poze noi, se întreabă (N5). `reguli_imagini.md` L10–11: aceeași clarificare (nu e interdicție absolută).
14. `unelte.md` L22, `reguli_imagini.md` §5 (L37–41), `verificare.md` L135: verificarea formală = `verificator-imagini`; coordonatorul poate semnala (N6). `qa-text.md`: adaug `reguli_imagini.md` la „Citești” doar dacă rămâne rol de verificare a prompturilor (altfel nu); de confirmat.
15. `identitate_vizuala.md` L5–8, L15, L41–48, `brand.md` L19, `haine_folosite.md` L26, carusel L20–21/L87–89, postare L24: „obligatorii/paletă fixă” → „direcție”, în acord cu profilul §7 și L39 din `identitate_vizuala.md` (N4/profil).
16. `instagram_photo_prompt.md` L86: „să nu pară generată de AI” → „realism, nu ascundere; nu se prezintă ca fotografie reală; fără mențiune automată; etichetarea platformei se tratează separat” (N12).
17. Emoji: nicio schimbare de regulă (plafon deja corect). Doar `instagram_brand_strategy_profile.md` L67 (tabel §10: „fără număr fix”) ajustat la „plafon 2–3, nu obligație”, ca să nu mai contrazică L41 (N14). *Fișier aprobat — se atinge doar cu aprobarea ta explicită pe acest punct.*

**Grupa D — Reels/Stories, grila, timp (N7, N8, N9)**
18. `instagram_reels_prompt.md` L64 (caption 3–5 propoziții): „în funcție de brief; nu regulă universală” (N9). „Pasul următor … Stories” din photo L141–142, reels L99–101, stories L121–123 eliminat (conflict cu „doar la cererea ei”, deja aprobat; confirmat de N9). `instagram_stories_prompt.md` L83–84 (3–4 Stories/săptămână) eliminat.
19. `director_marketing.md`: notă „RETRAS 06.10; conținut istoric; grila «unde se pierde urmăritorul» nu e regulă activă” (N7 + retragerea deja aprobată).
20. `plan_continut.md` L14, `identitate_vizuala.md` L53–54 („nu fac eu nimic”): aliniate la N8 (3–5 h = timpul ei cu sistemul, inclusiv imagini; se măsoară la 15.10). Aceeași clarificare în `ai-system-manager.md` L62 și `strategie-editorial.md` L11.

**Grupa E — direcția ta deja aprobată, nu mai ține de N-uri (conflicte cu retragerea directorului și fluxul A–H, aprobate anterior)**
21. `/CLAUDE.md` L17 și `content_agent/CLAUDE.md` L16–18, L132: rutarea la `director_marketing.md` → trimite la fluxul A–H (C/H).
22. Mențiunile active ale agenților retrași (`brand.md`, `content_strategy.md`, `tone_of_voice.md` L73, `plan_continut.md`, `content_agent/CLAUDE.md` L99–100).
23. `qa-text.md` (raportul merge la C pentru avizul strategic, nu direct la ea) și `strategie-editorial.md` (`.imagini.md` nu se cere la aviz).
24. Șabloanele photo/carusel/postare/Stories: promptul de imagine = E (corpul șabloanelor), „alege-o singur” din subsoluri → poarta 1, hook cu ≥5 variante.
*Aceste puncte nu depind de N-urile de azi; sunt conflicte cu decizii mai vechi. Le trec aici ca să le aprobi separat.*

## 3. Ce NU se schimbă (fără conflict cu deciziile)
Plafonul de emoji în fișe/șabloane; fișele B și `verificator-imagini`; `ai_system_manager.md`; strategia 06.10 (în afară de corecția N16); toate fișierele din `arhiva/`; `outputs/postari|reels|carusele`.

## 4. Neclarități noi, apărute din deciziile tale
- **N6/F:** vrei ca `qa-text` să mai verifice prompturile de imagine (și deci să citească `reguli_imagini.md`), sau doar `verificator-imagini` verifică imaginile, iar prompturile le verifică tot `qa-text`? (Punctul 14.)
- **N3/N4:** strategia 06.10 intră explicit în ierarhia din `CLAUDE.md` (propun deasupra nivelului 5)? Punctul 1 depinde de asta.
- **N15:** pentru „itemii neimplementați” — vrei să rămână în `plan_continut.md` marcați „istoric”, sau mutați într-o secțiune separată „istoric”? (Propun marcaj în loc, nu mutare.)
