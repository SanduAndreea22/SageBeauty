# Audit reguli, pe lot — simplificarea echipei de verificare (13.11.2026)

**Verdict: CONFLICTE** (nu CURAT). Nu e niciun conflict între două reguli scrise nerezolvabil în siguranță, deci niciun «BLOCANT — CONFLICT REGULI». O **DECIZIE NEAPROBATĂ** (punctul 1) trebuie prezentată Andreei. **Verificare incompletă**: vezi «Ce NU am citit». Ce nu am citit rămâne **NEVERIFICAT**; nu dau verdict CURAT.

Nu am modificat nicio regulă și n-am atins `outputs/` în afară de acest raport.

## DECIZIE NEAPROBATĂ
**1. Întrebarea către Andreea din `limba_romana_beauty.md` 4c(d) a fost scoasă fără aprobare separată.**
- Raportul aplicatorului: `outputs/rapoarte/2026-11-13-simplificare-agenti.md:25-26`: «decizie implicită, neaprobată separat… Dacă vrea Andreea să păstreze o întrebare, trebuie reintrodusă expres».
- Acum: `context/limba_romana_beauty.md:15` (4c(d)): «cu un singur cititor nu mai există dezacord între doi cititori; dacă parafraza editorului nu se potrivește cu mesajul intenționat, textul se repară… și Andreea nu e întrebată». La fel în `orchestrator.md:11` (3b) și `:37`, `editor.md:53`, `prompts/studio_campanie.md:33`. Din `GRESELI-CARE-NU-SE-REPETA.md:11` (regula 5) și `prompts/README.md:47` întrebarea a dispărut din lista de excepții.
- Problemă suplimentară: `context/preferinte.md:695` pune consecința sub «Andreea a aprobat…», deși ea a aprobat doar «1 da, 2 da» și «da și la scoaterea de agenți». Pare aprobare acolo unde n-a existat. Corectura: orchestratorul îi cere Andreei un «da/nu» pe această consecință. Până atunci, în `preferinte.md:695` consecința se notează ca «propusă, neaprobată separat».
- Câștigă: ce spune Andreea acum. Dacă tace sau cere să rămână întrebarea, se reintroduce în `limba_romana_beauty.md` 4c(d) (loc unic), iar GRESELI 5, `orchestrator.md`, `README.md`, `studio_campanie.md` se aliniază.

## DE CORECTAT

**2. Trimitere ruptă la agent retras, în text activ: `corector-logica`.**
- `verificare.md:23` (§0, MIXT): «`corector-logica` verifică în plus că experiența și explicația nu sunt amestecate în aceeași propoziție fără semnal».
- Câștigă fișa activă: `editor` e orb (nu vede Fișa de surse, deci nu poate separa experiența de explicație), iar `verificator-fapte.md:27-28` (§2.3) cere doar «marchezi ✗ dacă o afirmație de explicație sună ca părerea ei sau invers». Verificarea «amestecate în aceeași propoziție fără semnal» **s-a pierdut** (vezi punctul d).
- Corectură: în `verificare.md:23`, înlocuiește `corector-logica` cu `verificator-fapte`. În `verificator-fapte.md` §2.3 adaugă: «și că experiența și explicația nu sunt amestecate în aceeași propoziție fără semnal». Prin protocol, cu aprobarea ei.

**3. Trimitere ruptă: «evaluator, corector» în fluxul simplu.**
- `context/brand.md:26`: «trec prin fluxul simplu (evaluator, corector, paznic)».
- Corectură: «(editor, verificator-fapte, paznic-reguli, auditor-copywriting)», aliniat cu `CLAUDE.md:148`.

**4. Trimitere ruptă: «înainte de evaluator», în trei prompturi active.**
- `prompts/instagram_post_prompt.md:5`, `prompts/instagram_carousel_prompt.md:5`, `prompts/instagram_reels_prompt.md:6`: «orchestratorul o intreaba inainte de evaluator».
- Câștigă `CLAUDE.md:63` și `REGULI-COMUNE.md` §1 (rândul 8): întrebarea se pune «după hook și ÎNAINTE de editor/paznic».
- Corectură: «inainte de editor», în cele trei prompturi.

**5. GRESELI 11 trimite la `arbitru` mai larg decât `arbitru.md`.**
- `GRESELI-CARE-NU-SE-REPETA.md:17` (regula 11): «dacă pică și a doua oară… dacă ține DOAR de formulare (logică, limbă, fidelitate față de sursele permise), mergi la `arbitru`». Fără restricție la verificatori. La fel `CLAUDE.md:148`.
- `arbitru.md:13` și `:33`: picările lui `paznic-reguli`, `auditor-copywriting`, `verificator-imagini` NU merg la arbitru. `auditor-copywriting.md:149`: «picările tale sunt reguli încălcate… nu merg la `arbitru`». Dar punctul 1 al auditorului este «gramatică și exprimare», adică «limbă», deci lectura literală din GRESELI 11 duce o a doua picare a auditorului la `arbitru`.
- Câștigă: `arbitru.md` §2/§4 (loc unic al listei, `CLAUDE.md:72` și `:137`). Corectură: în GRESELI 11 și `CLAUDE.md:148` adaugă «(doar picările lui `editor` și `verificator-fapte`; lista: `.claude/agents/arbitru.md`)».

**6. Excepția «fără reverificare după arbitru» lipsește din GRESELI 8/11.**
- `GRESELI-CARE-NU-SE-REPETA.md:14` (regula 8): «același agent re-verifică după reparații». Regula 11 nu pomenește excepția D.
- Excepția e scrisă la `CLAUDE.md:72` și `:152`, `orchestrator.md:12`, `arbitru.md:36-39`. GRESELI e citit PRIMUL de toți agenții și trimite doar la `CLAUDE.md`.
- Corectură: în GRESELI 11, după «mergi la `arbitru`», adaugă «(după decizia lui nu se reverifică de la agentul care a picat; `CLAUDE.md`, «Problema importantă = BLOCANT»)».

**7. `arbitru.md` nu spune ce face la Declanșator A cu un singur verificator.**
- `arbitru.md:10`: «NUMAI când alegerea se reduce la «sursa și faptele câștigă»». `:20` și `:21`: decide «numai dacă una dintre cele două cereri se reduce la…»; orice alt caz = «BLOCANT — CONFLICT REGULI». Dar `:14` (Declanșator A) include `editor` care pică de două ori pe claritate, fără altă cerere și fără conflict de reguli.
- Fără corectură, o a doua picare a lui `editor` pe logică pură ajunge fie la `arbitru`, care nu știe regula de decizie (rămâne doar `:22`, pct. 4), fie la Andreea, contrar GRESELI 11 și `CLAUDE.md:72`.
- Câștigă: `CLAUDE.md:72` / GRESELI 11 (așa a cerut Andreea, «1 da, 2 da»). Corectură în `arbitru.md` §3: «la Declanșator A fără cerere opusă: alegi formularea care satisface criteriul verificatorului și nu depășește sursele; dacă nu se poate, «BLOCANT — rămâne la Andreea»». Dacă orchestratorul nu poate formula fără ea, se prezintă Andreei.

**8. Verdictele din GRESELI 24 sunt învechite.**
- `GRESELI-CARE-NU-SE-REPETA.md:30`: lista «(BUN, APROBAT, CLAR = GATA DE GENERAT, CORECT, RESPECTAT, FIREȘTI, FLUENT; «APROBAT CU MODIFICĂRI»…)». `FLUENT` (evaluator) și `APROBAT CU MODIFICĂRI` (verificator) aparțin agenților retrași. Verdictele active: `FIRESC și CLAR` (`editor.md:25`), `CORECT` + `FIDEL` (`verificator-fapte.md:91`).
- Corectură: înlocuiește `FIREȘTI, FLUENT` cu `FIRESC și CLAR, FIDEL`; scoate sau marchează «(verificator retras)» la «APROBAT CU MODIFICĂRI». `CLAUDE.md:152` («APROBAT/CLAR/CORECT») se completează cu «FIDEL».

## OBSERVAȚII (formulări fără numele agentului, tint de apeluri, istoric)

**9. (c) Formulări fără nume.**
- `verificare.md:189`: «verificatorul controlează doar marcajul» (melodia TikTok); e `paznic-reguli`, după `verificare.md` §5b. Scrie numele.
- `CLAUDE.md:72`: «executantul repara, verificatorul reverifica»; înlocuiește cu «agentul care a picat reverifică».
- `context/reguli_imagini.md:46` și `:48`: «verificatorului» = `verificator-imagini`; inofensiv în context, dar scrie numele.
- `GRESELI-CARE-NU-SE-REPETA.md:19` (regula 13): nu spune CINE face verificarea «editor nativ» (acum `editor`).
- Nu am găsit: «cei doi cititori» în text activ în afară de negația din `limba_romana_beauty.md:15`; «etapa 1/etapa 2» doar ca istoric explicativ (`verificator-fapte.md:3,13,55`, `CLAUDE.md:148`, `orchestrator.md:49`, `studio_campanie.md:32`, `verificare.md:210`).

**10. Atribuiri istorice în fișa activă `editor.md`.**
- `editor.md:18`: «atențiile evaluatorului»; `:19`: «atențiile corectorului». Sunt etichete de proveniență, nu trimiteri la un flux. Pot rămâne, dar o cititoare/un agent le poate lua drept agenți activi. Propun «(preluate din `evaluator-romana`, retras)».
- `context/limba_romana_beauty.md:80`: «Evaluator, 22.10» (atribuire istorică).

**11. Ținta de apeluri.**
- `CLAUDE.md:148`: «~7–8 apeluri… (la carusele, cu `auditor-copywriting`; …)». Auditorul rulează și la postări (`CLAUDE.md:148`, `orchestrator.md:10`). Numărătoarea: executant, director, editor, fapte, paznic, auditor = 6; + `research` (EDUCAȚIONAL/MIXT) = 7; + `verificator-imagini` = 8. Parantezei îi lipsește «și la postări». Nu e contradicție de număr; `preferinte.md:695` și `studio_campanie.md:35` sunt aliniate.

**12. Alte.**
- `STARE.md:145` (document viu): «urmează orb etapa 1, apoi fapte, paznic, auditor». Pentru itemul Lu 16 în lucru, se actualizează în `STARE.md` de orchestrator (istoric datat, nu modificat de mine).
- `prompts/studio_campanie.md`: numerotarea sare de la 10 (rd. 35) la 12 (rd. 36); lipsește 11 (neutru).
- `.claude/agents/director-marketing.md:91`: «Avizul final aparține `paznic-reguli`». Preexistent, neschimbat de lot; fluxul nou are `auditor-copywriting` ultimul. Nu e conflict nou.

## (d) Acoperire: nimic pierdut din fond la agenții retrași?
- **Acoperit (✓):** testul orb/ecran/parafrază (`editor.md:15-16`); testul rezumatului (`:17`); calcuri, eliptice, formule de formular, cuvinte rare (`:18`); logică a-j (`:19`, preia cele 8 puncte și cele 10 ale corectorului, inclusiv «nu există minor», întrebarea fără complement, titlul care nu se înțelege singur); editor nativ + 4b DUBIOASĂ + `[CITAT SITE]` + «Cuvinte de evitat» + «makeup artiști» + terminologie (`:20-22`); listă de citit, `limba_romana_beauty.md` integral (`:39`); fără limită de cuvinte (`:29`); fidelitate F1-F6 (`verificator-fapte.md:55-61`): sens schimbat, adăugat, subiectiv→obiectiv, «de obicei», [LIPSĂ], excepția 21-22.10, «nu crapă», «se blenduiește»; Pasul 0: `verificator-fapte.md:16`; EDUCAȚIONAL fără note ale ei: F1.
- **Pierdut (✗):** (1) la MIXT, «experiența și explicația nu sunt amestecate în aceeași propoziție fără semnal» (corector 2.2): nu mai e la nimeni (punctul 2). (2) «Imaginea și textul spun același lucru» (corector pct. 6 din cele 8): nu e la `editor` (orb, doar texte); rămâne parțial la `verificator-imagini` după generare. Observație, nu defect de reguli: fostul corector avea descrierea imaginii, `editor` nu o are. (3) Lista frazelor la persoana I cu sursă (`verificare.md:8`, fostul `verificator` 2.6) nu mai are un verificator desemnat; `verificator-fapte.md` §2.2.3 verifică afirmațiile, nu lista. Observație.
- **Nu mai e cazul:** «Ordinea la corector» (parafraza salvată înainte de raportul evaluatorului): fără sens cu un singur agent.

## Reguli verificate
- Ordinea fluxului (executant → director → orchestrator citește → editor → verificator-fapte → paznic → auditor → imagini → verificator-imagini): ✓ identică în `CLAUDE.md:148`, GRESELI 11, `orchestrator.md:7-12,28`, `editor.md:51`, `verificator-fapte.md:12,100`, `paznic-reguli.md:80`, `auditor-copywriting.md:146`, `agent-carusel.md:105`, `agent-postare.md:93`, `plan_continut.md:133`, `studio_campanie.md:22`, `verificare.md:210-213`. ✗ doar fișierele din punctele 3 și 4.
- Limita de runde (o trecere + o reverificare; a doua picare → `arbitru` dacă doar formulare, altfel Andreea): ✓ consecvent în `CLAUDE.md:72,148`, GRESELI 11, `orchestrator.md:8,12`, fișe; ✗ ambiguitatea punctelor 5, 6, 7.
- Excepția «fără reverificare după arbitru»: ✓ `CLAUDE.md:72,152`, `orchestrator.md:12`, `arbitru.md:36-39`; ✗ lipsește din GRESELI 8/11 (punctul 6).
- Ținta ~7–8 apeluri: ✓ (punctul 11, observație).
- Referințe rămase la agenți retrași în text activ: ✗ `verificare.md:23`, `context/brand.md:26`, 3 prompturi (puncte 2-4). Restul = istoric/explicativ, conform listei aplicatorului: ✓ (grep verificat pe `.claude/agents/`, `prompts/`, `context/` fără `preferinte.md`, `unelte.md`, `verificare.md`, `orchestrator.md`, `CLAUDE.md`, `GRESELI`, `REGULI-COMUNE`).
- Formulări fără numele agenților: ✗ observațiile din punctul 9.
- Ordinea de prioritate la conflict: pentru punctele 5-7 câștigă `arbitru.md` (loc unic al listei) la 5, `CLAUDE.md:72`/Andreea 13.11 la 7; punctul 1 = decizia Andreei acum.
- `unelte.md`, `prompts/README.md`: ✓ fără nume retrase, fără întrebare despre parafraze.
- Platforme (TikTok + IG), public, inventat/nu: nu atinse de lot ✓ (neschimbate în `REGULI-COMUNE.md` §1-3).
- Trimiterea REGULI-COMUNE §4 (excepția `editor` orb) ↔ `editor.md:7`: ✓ coerente.
- `arbitru.md` (reparații A-G din auditul anterior): ✓ ierarhia cu 5 trepte scoasă, lista «ce rămâne la Andreea» doar în §4, D explicit, E (Reguli verificate/NEVERIFICAT) prezent. Comparația punct cu punct A-G nu am făcut-o, raportul `2026-11-13-audit-reguli-arbitru.md` nu l-am citit (vezi mai jos).

## Fișiere citite integral
`content_agent/GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md`, `CLAUDE.md` (content_agent), `orchestrator.md`, `verificare.md`, `unelte.md`, `context/limba_romana_beauty.md`, `outputs/rapoarte/2026-11-13-simplificare-agenti.md`, `.claude/agents/editor.md`, `arbitru.md`, `verificator-fapte.md`, `paznic-reguli.md`, `auditor-copywriting.md`, `.claude/agents-retrase/evaluator-romana.md`, `corector-logica.md`, `verificator.md`, `prompts/README.md`, `prompts/studio_campanie.md` (rd. 18-37, inclusiv pașii 6-13).
Parțial: `context/preferinte.md` rd. 690-696 (intrarea din 13.11) și Grep pe tot fișierul; `agent-carusel.md` rd. 98-109; `director-marketing.md` rd. 84-95; `context/brand.md` rd. 22-29; `auditor-reguli.md` rd. 1-5 (fișa mea, cum a cerut task-ul).

## Ce NU am citit (de aceea «verificare incompletă» / NEVERIFICAT)
- Integral, doar prin Grep după nume/formulări: `.claude/agents/agent-postare.md`, `agent-reels.md`, `agent-stories.md`, `agent-poza.md`, `research.md`, `creative-director.md`, `visual-designer.md`, `verificator-imagini.md`, `director-marketing.md` (rest), `agent-carusel.md` (rest), `prompts/director_marketing.md`, `prompts/instagram_photo_prompt.md`, `instagram_post_prompt.md`, `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`. Pot exista formulări de flux fără nume pe care Grep-ul nu le-a prins (căutat: evaluator, corector, verificatorul/-ii, cititor(i), cei doi, etapa, parafraz, dezacord).
- Doar prin Grep: `context/tone_of_voice.md`, `content_strategy.md`, `identitate_vizuala.md`, `reguli_imagini.md`, `instagram_brand_strategy_profile.md`, `audience.md`, `plan_continut.md` (doar rd. 133).
- `context/preferinte.md` (în afară de intrarea din 13.11), `STARE.md`, `outputs/log.md`: istoric datat, exceptat.
- Raportul `outputs/rapoarte/2026-11-13-audit-reguli-arbitru.md` (punctele A-G): nu l-am citit; statusul A-G nu e comparat.
- `.claude/agents-retrase/` nu apare în `.claude/agents/`: Glob confirmă că cele 3 fișe nu sunt în directorul de agenți. Că Claude Code ignoră `agents-retrase/` nu pot confirma (NEVERIFICAT, ca în raportul aplicatorului).
