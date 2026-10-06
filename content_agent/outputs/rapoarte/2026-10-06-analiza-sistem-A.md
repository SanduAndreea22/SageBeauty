# Analiza de sistem A (spec ai_system_manager.md rd.47-56) — 2026-10-06
Autor: A. FARA postari; doar citire + acest raport. Nimic modificat/aplicat. Verdict: **SISTEMUL NU E GATA** (conditii mai jos). Fapt = cu fisier:rand; ipoteza = marcata.
**Citit integral:** fisa A (`.claude/agents/ai-system-manager.md`), spec canonica, `content_agent/CLAUDE.md`, `preferinte.md` (214 r., 2 pagini), cele 10 fise din `.claude/agents/`, comparatie, audit-reguli-pierdute, control-A Banana, log.md, registrele melodii/hook-uri, audit-pregatire, audit-integritate, decizii-neclaritati, arhitectura-draft. **Necitit:** profilul `instagram_brand_strategy_profile.md`, strategia 06.10, flux-de-lucru-draft, `reguli_imagini.md`, `haine_folosite.md` (pct 8 pe profil/strategie = doar prin CLAUDE.md/preferinte/audituri). **Nu pot verifica** daca `registru-continut` e apelabil ca subagent in sesiunea curenta (agent nou, vezi 7.7).

## Cand s-a respectat „Analizeaza periodic” (ai_system_manager.md rd.47)
**Niciodata ca analiza periodica.** Dovezi: spec nu da frecventa/responsabil (rd.47-56); fisa A §9 recunoaste „nu exista inca un jurnal de probleme recurente” (rd.64); `CLAUDE.md` nu contine nicio revizie periodica (grep „periodic/Revizie” = 0; auditul `audit-reguli-dupa-schimbari.md:65-66` citeaza un „Revizie periodica CLAUDE.md:81-84” care nu mai exista); evaluarile 15.10/~29.10 (fisa A §13) masoara PERFORMANTA contului, nu arhitectura.
Ce a existat, ad-hoc, 06.10, la cerere: `arhitectura-sistemului-draft` (acum istoric), audit-pregatire + audit-integritate + audit-reguli-pierdute (G: reguli/fisiere, nu responsabilitati/flux), `comparatie-agenti-noi-vs-vechi` (facuta de sesiunea principala, nu de A). Aceasta e **prima analiza pe cele 9 puncte** facuta de A ca agent separat.

## 1-2. Agenti si responsabilitati (fapte)
A coordonator+controale TRECE/STOP (fisa A §0,§2c) · B research (subiecte fara aprobare, restul web cu aprobare; `research.md:10`) · C brief, alege hook, aviz, calendar 7 zile (`strategie-editorial.md:11-17`) · D text in 2 pasi, reels/stories la cerere (`creare-continut.md:11`) · E prompturi + `.vizual.md` (`continut-vizual.md:13`) · F QA 3 verdicte + pas 0 brief (`qa-text.md:11-16`) · `verificator-imagini` (compara cu poza reala) · G auditor reguli (nu citeste `outputs/`, `auditor-reguli.md:9`) · H analiza din capturi (`analiza-crestere.md:9`) · `registru-continut` (I; haine/melodii/hook-uri, `registru-continut.md:3-13`). Total 11 fise (10 pe litera + A).

## 3. Date/fisiere/instrumente
Registrele exista acum: `context/haine_folosite.md`, `melodii_folosite.md`, `hook_uri_folosite.md` (backfill 06.10; ex-lacuna P8 din control-A:52 e inchisa). Fisele citesc doar fisiere existente (Glob: profil, strategie, plan-7-zile, audit-zonele-1-2, good/bad_posts, profilul_meu, analiza_ten, despre_mine, produse_incercate — toate exista). Web doar B. Niciun agent n-are Bash/Task/git (A: Read/Write/Edit/Glob/Grep).

## 4. Comunicare
Doar prin fisiere (`CLAUDE.md:60`; fisele „Comunicare”). **Nimeni nu poate porni pe nimeni in afara dispecerului** (A nu are Task, fisa A §0 rd.12). Dispecerul = singurul „motor”; A il poate opri doar prin raport, nu tehnic. Daca dispecerul sare un control, A afla abia la urmatorul apel (fisa A §0 rd.15) = limita structurala, nu defect de fisa.

## 5. Responsabilitati neacoperite
1. **Declansarea analizei periodice a sistemului** (frecventa, cine, unde se noteaza) — niciuna definita (vezi sus).
2. **Jurnal de tipare recurente** — nu exista (fisa A rd.64). Tipar real deja vizibil: „declarat verificat fara dovada” la Banana (control-A:36-39: „A (controale)” scris inainte de control; F a verificat `.md`, nu FINAL; „aprobat «da»” fara sursa).
3. **Definitia „versiunii finale”**: cine produce FINAL si ce fisier verifica F (Banana: F pe `.md`+`.vizual.md`, FINAL are text nou, control-A:36). Neacoperit de fise.
4. **Masurarea timpului Andreei** pentru 15.10 (fisa A §13 cere; nimeni nu inregistreaza ore/runde). H nu o are in fisa.
5. **Git/copiere imagini**: fisa A §2 rd.21 promite „git” si „copia imaginile”, dar A nu are Bash → cade pe dispecer, nescris nicaieri cine anume.
6. Ordinea aviz C vs imagini: `strategie-editorial.md:15` cere `.imagini.md` la aviz, dar acel fisier apare dupa Poarta 2 (audit-pregatire:78, nerezolvat); dupa imagini nu exista aviz/decizie scrisa, doar „Poarta 3 = A”.

## 6. Dubluri / suprapuneri inutile
- **Format/reguli verificate de 3 ori:** F REGULI (`qa-text.md:26`), A §2c.3-4 (aceleasi: hashtag, emoji, caption, TikTok) si C aviz. A reface continutul lui F → cost fara castig; A ar trebui sa pazeasca PROCESUL (fisiere, ordine, versiune, `[DE APROBAT]`, registre, log), nu sa duplice F (propunere, schimba fisa A = aprobare ei).
- „Citit ca un strain” de 3 ori: F trecerea 3 (`qa-text.md:30`), `CLAUDE.md:56`, control-A pct (f).
- Paragraful „Reguli comune” copiat in 6 fise (B,C,D,E,G,H; audit-pregatire:88) — la o schimbare se modifica in 6 locuri.
- `verificator-imagini` + F + A „semnaleaza imagini” (fisa A §11) — rol dublu vag.

## 7. Blocaje / dependente (cu dovada)
1. **Contradictie canon vs fisa:** `ai_system_manager.md:4` si `CLAUDE.md:58` spun „rolul il exercita sesiunea principala”; fisa A §0 (rd.11-15) si `preferinte.md:213` spun A = agent separat. Canonul „nu se modifica fara aprobare” (rd.3) → decide Andreea.
2. **Fisa A se contrazice:** §0 „A nu poate porni agenti” vs §2 rd.21 „rula agentii”, „face git”, „copia imaginile”; `tools` fara Bash/Task.
3. **Root `CLAUDE.md` invechit:** spune „cele 3 porti ale ei (idee → continut verificat → aprobare finala)”, dar Andreea aproba doar calendarul (`preferinte.md:207,210`; `CLAUDE.md:59`). Risc: o sesiune noua o intreaba la 3 porti.
4. **C se contrazice:** `strategie-editorial.md:17` „fara hook in brief” vs `:26` „briefurile includ… hook-ul ales” (audit-pregatire pct 8; `preferinte.md:211` zice rezolvat, textul nu).
5. **D vs F la melodie:** D permite „sunet original” cand brief-ul cere (`creare-continut.md:24`); F cere melodie reala (`qa-text.md:26`; `preferinte.md:128,210`). Banana: P3 deschis (control-A:21). Nu e hotarat cine castiga.
6. **Fisiere/ierarhie:** deciziile Andreei din 06.10 sta in `preferinte.md` = nivel 6 (`CLAUDE.md:23`), sub fise (nivel 5); la conflict fisa↔decizie nu e clar cine castiga in practica (ipoteza: se aplica nivel 4 „decizii ulterioare”, dar nu e scris pe fisier).
7. **Agent nou dupa repornire (ipoteza, neverificata):** `registru-continut` si fisa A/G modificate azi pot sa nu fie incarcate ca tipuri de subagent pana la reincarcare (`/agents` sau repornire). Dispecerul trebuie sa confirme ca `ai-system-manager` si `registru-continut` se apeleaza efectiv (altfel se ruleaza fisa lipita in prompt = nu e „agent separat”).
8. **Banana (primul control real): STOP cu 7 probleme** (control-A:5,58-68); QA a ajuns la runda 4 (control-A:36) vs „maximum 2 runde” (`creare-continut.md:15`) = regula neaplicata.
9. **Evidenta:** `log.md` rd.24,27,28 cu statusuri suprapuse („draft … PUBLICAT”); rd.26 Kong „draft” vs `preferinte.md:177` publicat doar IG; rd.30 „planificat Jo”. Registru melodii: CONFLICT SURSE Kong, 07.10 „sunet original” (`melodii_folosite.md:12,16`).
10. **Munca de postari continua** desi Andreea a cerut oprire: exista brief+hooks pentru 09.10 si 11.10 (`outputs/briefuri/2026-10-09…`, `…-11-natasha-denona-e1.md`, `.hooks.md`) si rezervari de melodii/hook-uri „propus”. Nu se continua; raman ca draft.
11. Alte reziduuri (nu blocheaza agentii): `CLAUDE.md:60` propozitie taiata („pot rula”); arborele (`:64-76`) nu listeaza `melodii_folosite.md`, `hook_uri_folosite.md`, `registru-continut`; tabelul de echipa (`:58`) nu il include.

## 8. Respecta cerintele/obiectivele?
Da pe structura: nimic inventat (fise B-H „nimic inventat nemarcat”), fara publicare automata, Andreea aproba doar calendarul (fisa A §6), eticheta AI scoasa (`preferinte.md:208`), 3+1/min 2 (fisa A §16). **Nedovedit in practica:** nicio postare n-a trecut lantul complet nou (comparatie:49); Banana a picat la control. Pct 8 pe profil/strategie: necitite de mine (vezi sus).

## 9. Complexitate
Draftul de arhitectura promitea ~3 apeluri/postare (`arhitectura-draft:84`), cu limita API atinsa deja o data (`:8`). Acum, pe un carusel: registru, C brief, F pas 0, D1, C hook, D2, E, F, C aviz, A dupa fiecare etapa (~6-7 ori), verificator-imagini, registru la livrare = **~18-20 apeluri**; la 3+1 postari/sapt = 55-80 apeluri/sapt (ipoteza din numaratoare, nemasurata). Timpul Andreei NU creste (ea: calendar+ChatGPT+publicare, `preferinte.md:210`), dar creste latenta, riscul de limita API si de predari gresite. **Recomandari (propuneri, nu aplicate):** (a) A controleaza doar la Poarta 1, Poarta 2, Poarta 3 + cand dispecerul raporteaza o problema, nu dupa fiecare agent; (b) A nu reface verificarile F; (c) o singura rulare combinata `C: brief+aviz`; (d) pastram cei 11 agenti, nu mai cream; (e) un singur paragraf „Reguli comune” in `CLAUDE.md`.

## Conditii INAINTE de „GATA” (ordonate; verificabile)
1. Dispecerul confirma prin apel real ca `ai-system-manager`, `registru-continut`, `qa-text`, `strategie-editorial` etc. se pot porni ca subagenti (dovada: raspuns al fiecaruia).  
2. Andreea decide (o data, grupat): 7.1 (canon/CLAUDE.md `rolul A`), 7.5 (melodie: reala vs „sunet original”), 5.6 (aviz/imagini), 6 (reducerea controalelor A), versiunea finala (5.3).  
3. Se corecteaza (dupa aprobare) contradictiile 7.2, 7.3, 7.4, 7.11 (fise + CLAUDE.md), apoi G ruleaza pe fisierele schimbate si raporteaza CURAT.  
4. Se defineste „FINAL = fisierul verificat de F”; Banana re-rulat ca TEST de lant (nu publicare): P1-P9 din control-A inchise, A da TRECE cu dovada.  
5. Registre curate: statusuri Kong/GoodieBox/07.10 si randuri `log.md` 24-30 unificate (`registru-continut` + A).  
6. Un lant complet B→…→Poarta 3 cu agentii in forma finala, pe 1 postare de test, fara abateri, apeluri numarate.  
Pana la 1-6: nu se porneste nicio postare noua.

## Analiza periodica — PROPUNERE (de aprobat de Andreea)
- **Frecventa:** (i) la 15.10 (odata cu evaluarea cifrelor), (ii) ~29.10, apoi lunar; (iii) extraordinara dupa orice schimbare structurala aprobata sau dupa 2 STOP-uri pe acelasi punct.
- **Cine declanseaza:** dispecerul chema A la datele de mai sus (A nu are cum sa se auto-declanseze, fisa A rd.48); A cere prin dispecer rularea lui G (reguli) si H (cifre).
- **Continut:** cele 9 puncte din spec rd.47-56, cu fisier:rand + ore/runde/apeluri numarate pe postarile din perioada.
- **Unde se noteaza:** raport `outputs/rapoarte/AAAA-LL-ZZ-analiza-sistem-A.md` + un fisier nou `outputs/rapoarte/probleme-recurente.md` (tipar · exemple · cauza confirmat/ipoteza · propunere · status). Crearea acelui fisier = schimbare de structura → doar cu „Aprob”.
- Limita: fara memorie persistenta/monitorizare continua (fisa A rd.48); analiza ruleaza doar cand e chemata.

## Ce se intoarce la Andreea
Doar decizia grupata de la conditia 2 + „Aprob” pentru analiza periodica si fisierul de tipare. Nimic altceva nu e de la ea.
