# Simplificarea echipei de verificare și reparațiile la arbitru (13.11.2026)

Decizii Andreea: «1 da, 2 da» (reparații arbitru, auditul `2026-11-13-audit-reguli-arbitru.md`) și «da și la scoaterea de agenți». Fără git, fără atingerea conținutului de postări.

## Fișiere create
- `.claude/agents/editor.md` (nou: înlocuiește `evaluator-romana` etapa 1 + `corector-logica`; tools Read, Write, Glob, Grep; citește doar textele de publicat).

## Fișiere mutate (în `.claude/agents-retrase/`, cu notă de 2 rânduri la început)
- `evaluator-romana.md`, `corector-logica.md`, `verificator.md`. Corpul fișelor e neschimbat (istoric); nu mai sunt în `.claude/agents/`, deci nu se încarcă ca agenți.

## Fișiere modificate
**Partea 1 (arbitru):**
- `.claude/agents/arbitru.md` (rescris): ierarhia cu 5 trepte scoasă, regula «sursa și faptele câștigă» (A); exemplul din §2 ajustat; D explicit (fără reverificare de la agentul care a picat; Grep + `paznic-reguli` + `auditor-copywriting`; dacă pică pe același fragment = BLOCANT); E (Reguli verificate ✓/✗, NEVERIFICAT în verdict, format «BLOCANT — CONFLICT REGULI: A vs B», `verificare.md` + `tone_of_voice.md` la citit); F (lista «ce rămâne la Andreea» doar aici, §4); G (§7 vechi scos: deciziile stau în fișier, pomenite doar la BLOCANT); lista verificatorilor admiși (`editor`, `verificator-fapte` la fidelitate/formulare; NU `paznic-reguli`, `auditor-copywriting`, `verificator-imagini`); precizarea Studio (blocajele de formulare merg tot la arbitru; experiențele imaginare aprobate prin decizia finală, `REGULI-COMUNE.md` §6, nu sunt «nespuse de ea»); raport cu secțiune nouă la al doilea blocaj pe același conținut.
- `content_agent/CLAUDE.md`: regula BLOCANT (B, F, obs. 3: BLOCANT de formulare reparabil de arbitru; lista duplicată scoasă, rămâne trimiterea la `arbitru.md`); «Limita de runde» (B, ținta ~7–8 apeluri); «Bucla de reparație» cu excepția D; tabelul «Loc unic».
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md`: regula 11 (B), 14, 5.
- `content_agent/orchestrator.md`: pasul nou 3d (arbitrul), excepții la rândurile BLOCANT/«ajunge la Andreea» (C), pasul 3/3b/4, rapoarte, paragraful «Editor, o singură rulare, orb».
- Fișe, B (trimitere la `content_agent/CLAUDE.md`, «Problema importantă = BLOCANT», fără copii ale regulii): `agent-carusel.md`, `agent-reels.md`, `agent-stories.md`, `verificator-fapte.md`, `auditor-copywriting.md`, `paznic-reguli.md`. (`evaluator-romana`, `corector-logica`, `verificator` au fost retrase, deci copia veche a regulii a rămas doar în ele, ca istoric.)

**Partea 2 (echipă):**
- `.claude/agents/verificator-fapte.md`: secțiunea nouă «Fidelitate» (F1–F6), descriere, ordinea (după `editor`), raport `.fapte.md` cu secțiune FIDEL/INFIDEL.
- `.claude/agents/agent-postare.md`, `verificator-imagini.md`: nume de agenți în flux.
- `content_agent/REGULI-COMUNE.md` (§1 fraza cu ordinea, §4 excepția `editor` orb, §5 `editor`), `verificare.md` (§6, 3 rânduri), `context/limba_romana_beauty.md` («Verificarea ca editor nativ»: `editor` în loc de evaluator/corector; 4c(d) înlocuit, vezi mai jos), `prompts/studio_campanie.md` (pașii 6, 7, 8, 10), `prompts/README.md` (excepția 4c(d) scoasă), `context/plan_continut.md` (o linie cu fluxul activ, rând 133).
- `content_agent/context/preferinte.md`: intrare nouă la sfârșit (cerută).

## Consecință de semnalat (decizie implicită, neaprobată separat)
Cu un singur cititor (`editor`) dispare «dezacordul dintre cele două parafraze», singura întrebare permisă către Andreea din `limba_romana_beauty.md` 4c(d). Am înlocuit-o cu «nepotrivire parafrază–mesaj intenționat = defect, se repară, fără întrebare» în `limba_romana_beauty.md`, `GRESELI` 5, `orchestrator.md` (3b, 4), `prompts/README.md`, `studio_campanie.md`. Dacă vrea Andreea să păstreze o întrebare, trebuie reintrodusă expres.

## Referințe rămase la agenții retrași (și de ce)
- Istoric datat, nemodificat: `content_agent/STARE.md`, `outputs/log.md`, `context/preferinte.md` (intrări vechi), `outputs/**` (rapoarte, `_verificari/`), `outputs/rapoarte/2026-11-13-audit-reguli-arbitru.md`, `knowledge/curs/tema-laborator-hookuri.md` (rând 64, material de curs).
- Fișele retrase în `.claude/agents-retrase/` (conținut vechi, intenționat).
- Explicative, nu descriu flux activ: `editor.md` (de unde provine), `verificator-fapte.md` rd. 12, 13, 55 («fosta etapă 2»), `CLAUDE.md` rd. 146 și 148 («înlocuiește…»), `verificare.md` rd. 210, `studio_campanie.md` rd. 32, `orchestrator.md` rd. 10 (citat al Andreei din 22–23.10) și rd. 49, `limba_romana_beauty.md` rd. 80 («Evaluator, 22.10», atribuire istorică).
- `unelte.md` și `prompts/README.md` nu numeau agenții retrași (grep), deci nu au necesitat schimbări de nume.

## Ce NU am putut citi/verifica
- Nu am rulat `auditor-reguli` și nu am rulat agenți (cerut). Verificarea a fost doar prin Grep după numele agenților retrași și «a doua picare = BLOCANT»; nu am recitit fiecare fișă integral după modificare.
- Nu am citit integral `STARE.md`, `log.md`, restul `preferinte.md`, `prompts/director_marketing.md`, `prompts/instagram_*.md`, `agent-poza.md`, `director-marketing.md`, `research.md`, `creative-director.md`, `visual-designer.md`, `auditor-reguli.md` (doar Grep pe nume; nu au avut potriviri relevante). Pot exista formulări de flux fără numele agenților (ex. «verificatorul», «cei doi cititori») pe care Grep-ul nu le-a prins.
- Citit integral: `CLAUDE.md`, `GRESELI`, `REGULI-COMUNE.md`, `orchestrator.md`, raportul de audit, `arbitru.md`, `evaluator-romana.md`, `corector-logica.md`, `verificator-fapte.md`, `paznic-reguli.md`; parțial (liniile relevante): `auditor-copywriting.md`, `agent-*`, `verificator.md`, `verificare.md`, `limba_romana_beauty.md` (rd. 1–30 + Grep), `studio_campanie.md`.
- Pe parcurs am observat că un commit WIP («aplicare reguli arbitru + simplificare agenți», `8e79817`) conținea deja o parte din modificările mele la momentul verificării `git status` (efectuat în afara acestei sarcini; eu n-am rulat git). `git status` arată acum doar 4 fișiere nemodificate-încă-comise; restul nu l-am putut compara cu un diff curat.
- De făcut de orchestrator: `git` (commit/push pe `main`), `auditor-reguli` pe lot (lista fișierelor de mai sus), reflectarea în `STARE.md`.
- Neverificat: dacă `.claude/agents-retrase/` e ignorat de Claude Code ca director de agenți (presupun că da, doar `.claude/agents/` se încarcă).
