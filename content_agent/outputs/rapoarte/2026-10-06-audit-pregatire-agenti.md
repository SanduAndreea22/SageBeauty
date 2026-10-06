# Audit G: pregatirea agentilor (2026-10-06, la cererea Andreei). Inlocuieste versiunea veche a fisierului (era de dinaintea retragerii agentilor vechi). Nu s-a modificat nicio regula.
**Verdict: CONFLICTE. FLUX OPRIT pentru orice postare noua** (Andreea: „pana nu sunt gata nu facem nimic”). Cititi integral: toate cele 11 fise `.claude/agents/`, `ai_system_manager.md`, `content_agent/CLAUDE.md`, `/CLAUDE.md`, `preferinte.md` (rd.1-214, in 2 pagini: o singura citire e taiata de limita de 25k tokeni), `reguli_imagini.md`, `audit-reguli-pierdute.md`, `comparatie-agenti-noi-vs-vechi.md`, `melodii_folosite.md`, `hook_uri_folosite.md`. NU citit: `haine_folosite.md`, `profil_frumusete.md`, profilul strategic, strategia draft, `decizii-neclaritati…md` (unde sunt definite codurile N1–N17), `knowledge/` in afara de existenta fisierelor. Notă: rapoartele din `outputs/rapoarte/` le-am citit la cererea coordonatorului (iese din rd.9 al fisei G).
Sigle: A ai-system-manager, B research, C strategie-editorial, D creare-continut, E continut-vizual, F qa-text, G auditor, H analiza-crestere, I registru-continut, VI verificator-imagini, CM = `content_agent/CLAUDE.md`, R = `/CLAUDE.md`, S = `ai_system_manager.md`, P = `preferinte.md`.

## 1. Cerintele Partea II (scop / intrari / instrumente / responsabilitati / limite / rezultat / comunicare / calitate / ceri)
- **A**: scop rd.18, limite rd.25, ceri rd.84 OK. Lipsesc „Comunicare” si „Calitate” ca sectiuni (doar §0 rd.13 si §11-13). **Instrumente: autocontradictie** `tools:` rd.4 = Read/Write/Edit/Glob/Grep; rd.12 „nu are unealta de a porni alti agenti”, dar rd.21 „Poti… rula agentii…, face git”, rd.48 „git (commit local…)”, „cercetare web”. Rd.9 „Nu adauga reguli noi”, dar §0, 7a, 7b sunt reguli noi (statut: P rd.211 acopera doar 7b; 7a/I nu are nicio intrare in P).
- **B**: toate 9 puncte OK (rd.8-16). Frontmatter rd.3 „Doar cu cercetare aprobata” contrazice rd.10 (subiecte fara aprobare). Intrari fara `preferinte.md` si `produse_incercate.md`: poate propune idei refuzate/fara fapte (C rd.26: „fara ele nu le propui”).
- **C**: toate OK. Rezultat rd.17 nu listeaza `.hook-ales.md`/`.aviz.md` (sunt la rd.14-15, ok).
- **D**: toate OK (rd.8-16). **E**: toate OK (rd.8-16). **G**: toate 9 responsabilitati OK (rd.11).
- **F**: lipsesc etichetele „Scop” si „Instrumente/acces” (rd.9 „Primesti/Citesti”); restul OK (rd.18-22, 43).
- **H**: toate OK (rd.8-16); „log de performanta” rd.13 ambiguu (alt fisier sau sectiune in `log.md`).
- **I** (nu e in spec; A-H = spec): are Scop/Rezultat/Comunicare/Calitate/Ceri. „Comunicare: doar prin fisiere” (rd.23) dar „Rezultat: raspuns de 3-6 randuri” (rd.22), fara fisier-raport indicat.
- **VI**: fara Scop/Comunicare/Calitate/„Ceri interventia” (poza reala lipseste: „spui”, rd.12, dar nu cui) si fara linia de prioritate.

## 2. Contradictii intre fise (fisier:rand)
1. **Hook in brief**: C rd.17 „fara hook in brief” vs C rd.26 „briefurile includ… hook-ul ales”; mai mult C rd.26 „vezi mai jos” (criteriile sunt SUS, rd.14). Decizia exista (P rd.211 pct.5): rd.26 e text uitat.
2. **Melodie**: D rd.24/F rd.26/P rd.210 = aleasa de agent, fara aprobare; **P rd.128 inca spune `[DE APROBAT]`**, nemarcat ÎNLOCUIT (statut neclar). D nu are web, I rd.21 „nu propui melodii neverificate” → D rd.13 „titlu si artist reale” nu are sursa de verificat (risc de piesa inventata).
3. **Sursa pentru „melodie nefolosita”**: D rd.24 „verifici log/preferinte”; D rd.9 si I spun registrul `melodii_folosite.md`; **F nu citeste registrele** (rd.9) si nu verifica melodia/hook-ul in ele.
4. **Formatul de livrare D vs E**: D rd.13/36 = text, caption, TikTok, alt text, lista persoana I; E rd.13 „un singur fisier per carusel” cu CAPTION si HASHTAG-URI la final (il copiaza din D: doua versiuni pot diverge) vs E rd.13 „Rezultat `<nume>.vizual.md`” separat. E rd.13 „fara note de echipa si fara intrebari” vs E rd.26/28 (`[CONTRADICTIE — DE APROBAT]`, `[DE APROBAT]` in `.vizual.md`).
5. **Haine**: E rd.26 „orientativ, nu prag fix” vs I rd.19 „articol SAU culoare” strict vs P rd.82 „nu mai repeta hainele” vs P rd.210 „culori nefolosite”. Cere decizie. E rd.26 are paranteza dubla (rd.26 „(orientativ…) (registrul; …)”).
6. **Pas 0 (F) vs C**: C rd.17 verifica el brief-ul, F rd.11 il reverifica, dar F ruleaza dupa D+E (CM rd.58; F rd.9 citeste `.hook-ales.md`/`.vizual.md`): brief neclar e prins dupa ce D si E au lucrat pe el. A rd.36 asteapta „3 verdicte”, F produce 4 (cu Brief).
7. **„Intreaba” vs „nu intreba”**: R rd.9 „intreaba inainte sa scrii” + CM rd.18 vs C rd.11 (calendar: propui direct, o singura intrebare) vs P rd.210/rd.1(6) „o singura intrebare”. Exceptia exista doar in C; R/CM nu o spun. E rd.28 „ceri Andreei o poza” vs `reguli_imagini.md` rd.10 „nu presupune poze noi; intreaba” (compatibil, dar formulari diferite).
8. **Cine scrie log**: A rd.14/40 (la livrare) + A rd.41 (dupa publicare) + H rd.13 („log de performanta”) + CM rd.59 „asistentul actualizeaza `log.md`” = trei scriitori, un fisier, fara delimitare.
9. **Prompt**: `reguli_imagini.md` rd.20/45 („scurt”, 600 cuvinte = nu) vs E rd.13 „promptul COMPLET” + P rd.1(7) „complet”. Pentru slide cu produse bate nivelul 3, dar E nu o spune.
10. **A separat vs S si CM**: S rd.4 si CM rd.58 „rolul il exercita sesiunea principala” vs A rd.12 / P rd.213 (A separat, dispecer). A rd.67 (A creeaza agenti fara sa intrebe) vs S rd.22/242 (crearea unui agent cere aprobare) si A rd.9 („sursa canonica castiga”): doua cuvinte ale Andreei (P rd.206 vs S) la acelasi nivel → **CONFLICT REGULI, decide ea**. I (litera I) nu apare in S rd.4, CM rd.58, CM rd.71-73 (doar `haine_folosite.md` listat).
11. **R rd.9 (se incarca in orice sesiune)**: „fluxul aprobat A–H cu cele 3 porti ale ei” vs CM rd.59, P rd.207/210 (ea aproba DOAR calendarul). Text invechit chiar in fisierul pe care il vede dispecerul.
12. **Hook nerepetat**: P rd.12 (nici formularea, nici tema, verifici si postarile publicate) vs D rd.9/F rd.26 (doar `log.md`, „tip variat”). Doar C rd.17 si I cer „si postarile publicate”.

## 3. Dubluri si suprapuneri
A rd.55 copie aproape verbatim a CM rd.59 (cu fraza „Ea genereaza imaginile…” de doua ori). Lista campurilor de brief apare de doua ori in C (rd.17 lunga, rd.26 scurta, diferite). „Reguli comune” copiat in 6 fise. Duplicatul haina/hook/melodie e verificat de E, C, F, I si A (5 locuri). Intelegerea hook-ului (<2 s, situatie reala) e atat in C rd.14 cat si in F rd.28 (F nu trebuie sa judece alegerea, F rd.38).

## 4. Dependente / blocaje
- **Nimeni nu poate porni alt agent** (nici A: rd.12). Tot lantul B→C→D→C→E→F→C→A→I atarna de dispecer; **niciun fisier pe care dispecerul il incarca automat (R, CM) nu spune „cheama-l pe A inainte de fiecare etapa”** (A rd.13 e in fisa lui A, pe care dispecerul n-o citeste ca regula). Fara asta controalele A pot fi sarite fara nimeni sa observe.
- **I**: rezervari (haina E, melodie D, hook C) cer 3 apeluri dispecer→I→A→agent pe postare; momentul nu e scris in CM rd.58. Backfill facut (registre existente), dar registrul de melodii/hook-uri contine postari 09.10 si 11.10 „propuse”, deci s-a pornit lucru pe postari viitoare.
- **E `[CONTRADICTIE — DE APROBAT]` culori** (calde vs reci; P rd.204) e inca deschisa → **blocheaza orice postare cu machiaj**, iar Andreea a spus ca aproba doar calendarul. Decizie necesara.
- C aviz rd.15 cere `.imagini.md`, care apare dupa poarta 2 (CM rd.58): imposibil in ordine.
- `[DE APROBAT]` blocheaza poarta 2, dar D rd.11/34 nu are varianta P rd.210 „se omite din postare”.
- F si H lipsa-capturi: H porneste doar cand Andreea trimite (CM: fara memento) — ok, dar fisa H nu o spune.
- **Citire integrala**: P are ~50k tokeni (taiat la 137 rd. dintr-o citire); A rd.45, C rd.9, D rd.9, F rd.9, I rd.27 o cer, nicio fisa nu spune sa citeasca pe pagini. Majoritatea e istoric invechit (Threads, Canva, comentariu fixat, directorul), unele fara marca de statut (rd.92, rd.128).
- Codurile N1–N17 din CM/fise/registre sunt definite doar intr-un raport din `outputs/` (necitit de mine): regulile nu au sursa identificabila in fisiere de reguli.

## 5. Regulile Andreei de azi, neaplicate
- A separat (P rd.213): in fisa A, **nu** in S/CM/R (pct.10).
- Citire integrala: A, C, D, F, I. **Lipseste la B, E, H** (nu au P in intrari); G nu o are ca regula.
- Aprobare doar calendar (P rd.210): in CM, C, A; contrazisa de R rd.9 (pct.11).
- **„Nu se pornesc postari fara «facem postarea X»”**: nu o gasesc in P (nici in fise); A rd.32 cere doar „Poarta 1”. Nerecordata → de propus, nu de adaugat.
- **Fara intrebari repetate**: A rd.45, C rd.11; D, B, E, H nu au regula.
- P rd.1–13: 2 (fara Canva) OK in A/D/E/F; 5 („gata” doar pe versiunea finala) doar in A rd.87; 4 (nu muta vina) doar A; 8 vezi pct.2.12; 9 prioritate OK in toate, in afara de VI.

## 6. Verdict per agent (corecturi de propus; nu le aplic fara aprobare)
- **A: NU-GATA.** (a) scoate/ajusteaza git, rulat agenti, web (rd.21, 48) conform `tools` rd.4 sau cere Andreei uneltele; (b) decizie Andreea: A creeaza agenti singur (rd.67) vs S rd.242; (c) aliniaza S/CM la „A separat”; (d) 7a: sursa/statut in P.
- **B: NU-GATA (minor).** Frontmatter rd.3; adauga `preferinte.md` + `produse_incercate.md` la intrari.
- **C: NU-GATA.** Rd.26 vs rd.17 (hook in brief) + „mai jos”; unifica lista campurilor de brief; avizul fara `.imagini.md` sau al doilea aviz (decide ea).
- **D: NU-GATA.** Sursa melodiei verificabile (D fara web) + unica sursa de „nefolosit” (registre); varianta „omite” pentru `[DE APROBAT]`; clarifica formatul vs E.
- **E: NU-GATA.** Format (un fisier vs `.vizual.md`; caption copiat); „fara note” vs `[DE APROBAT]`; haine strict/orientativ (decizie); decizia culori calde/reci.
- **F: NU-GATA.** Adauga registrele la „Citesti”; moment pentru pas 0 (inainte de D); eticheteaza Scop/Instrumente; A rd.36 sa numere si Brief.
- **G: GATA** (rd.5-16: toate 9 responsabilitati, limite, rezultat, ceri). Observatie de proces: cele 7 fise modificate azi nu au trecut prin G inainte (CM rd.57 cere G inainte de orice modificare de regula).
- **H: NU-GATA (minor).** Adauga `preferinte.md` la intrari; precizeaza „log de performanta”.
- **I: NU-GATA.** Fisier-raport clar; intrare in P (creare, statut); pozitia in CM/S; momentul rezervarilor.
- **VI: NU-GATA (minor).** „Ceri interventia”, comunicare (cui merge `.imagini.md`), linia de prioritate.

## 7. Decizii necesare de la Andreea (nu aleg eu)
(1) A creeaza agenti singur vs S §13; (2) A separat: actualizam S/CM? (3) haine: strict (articol SAU culoare) sau orientativ; (4) culori machiaj calde vs reci; (5) avizul lui C: inainte de imagini sau si dupa; (6) „facem postarea X”: o notam ca regula? (7) marcam P rd.92/128 ca ÎNLOCUITE; (8) R rd.9: cele 3 porti → doar calendarul.
Reorganizare propusa (nu aplicata): P in 2 fisiere (decizii active vs istoric), cu statut pe fiecare intrare; un paragraf unic „Reguli comune”; coduri N definite intr-un fisier de reguli, nu in `outputs/`.
