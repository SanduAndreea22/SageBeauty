# Comparația 35: `.claude/agents/arbitru.md` față de abordarea nouă

Cerere: `delegari/cereri/2026-11-18-1800-auditor-reguli-comparatie-35-arbitru.md`. Criteriu (Andreea): se raportează doar ce e în CONTRADICȚIE cu abordarea nouă. Nu am modificat nicio regulă și n-am atins `outputs/`. Model de formulări: `agent-stories.md` r.7 (aliniat 18.11), `comparatie-34-agent-stories.md`, `preferinte.md` r.1143–1156.

**Verdict: CONFLICTE** (5 puncte; niciun BLOCANT: în toate câștigă abordarea nouă sau o decizie datată a ei, fără conflict între două reguli la fel de noi). Verificare completă pentru fișierul 35 față de referință; limitările sunt la «Evidența citirii».

Aliniat deja: lista unică «ce rămâne la Andreea» (§4) nu contrazice cuvintele ei (fapte, experiențe nespuse, imagini, plan, publicare; precizarea Studio e în `REGULI-COMUNE.md` §6); picările pe «Cuvinte de evitat» rămân regulă încălcată, la Andreea (`preferinte.md` r.1038); §6 Studio: blocajele la `arbitru`, preferințele editoriale la `creative-director` (r.841 spune doar că `creative-director` decide sugestiile auditorului, nu blocajele); fără Threads/Story/Canva, fără E7/N2/A4/A10/B, fără «categoria/unghiul», fără piloni/Valori/Culise/Ziua 3/Diagnostic (grep); fără «item din plan», fără «Andreea nu face poze»/«mereu prompt», fără fața ei, rubrici sau Studio-hook în afară de punctul 5.

## Contradicții (referința câștigă; fișierul se corectează)

**1. «Câștigă fișierul-sursă» fără excepție (punctul a)**
- Fișier: r.7: «La diferență câștigă fișierul-sursă.»
- Câștigă: `abordare-noua/00` r.5 (abordarea nouă câștigă peste orice fișier mai vechi, fără întrebare); `preferinte.md` r.826 (14.11), r.1050 (17.11: «câștigă abordarea nouă»); formularea aplicată în `agent-stories.md` r.7 și celelalte fișe aliniate (r.1144–1156).
- Corectură (r.7): «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă.»

**2. «Orice alt conflict între reguli → Andreea» și «nicio ierarhie», fără excepția din 14.11 (punctul a)**
- Fișier: r.3 (descrierea): «ORICE alt conflict intre doua reguli scrise ramane «BLOCANT — CONFLICT REGULI» catre Andreea»; r.10: «Orice alt conflict între două reguli scrise nu e al tău: merge la Andreea.»; r.21: «Nu folosești nicio ierarhie între reguli (CLAUDE.md, «Prioritate la conflict», 12.10: ordinea doar propune, nu rezolvă singură).»; r.31 (§4 pct. 3): «Conflict între două reguli scrise, orice conflict care nu se reduce la «sursa și faptele câștigă» (§3).»
- Câștigă: `abordare-noua/00` r.5 («câștigă abordarea nouă fără întrebare … se anunță Andreei doar conflictele între două reguli la fel de noi sau neacoperite de ea»); `GRESELI-CARE-NU-SE-REPETA.md` r.3 (aceeași excepție, 14.11); `content_agent/CLAUDE.md`, «Prioritate la conflict» (excepția 14.11) și regula BLOCANT («ordinea de prioritate doar propune rezolvarea (exceptia din „Prioritate la conflict”)»); `preferinte.md` r.1050 («Orchestratorul nu mai cere aprobare pentru ce ea a spus deja»). Fișa citează ordinea din 12.10 fără excepția care a venit după ea.
- Corectură (r.21, după paranteză): «Excepție (Andreea, 14.11; `abordare-noua/00` r.5): dacă una dintre reguli e din `context/abordare-noua/` sau dintr-o decizie a ei din 14.11+ din `preferinte.md`, câștigă ea, fără BLOCANT; aplici formularea nouă și semnalezi în decizie că fișierul vechi se actualizează. BLOCANT scrii doar între două reguli la fel de noi sau pe care ea nu le-a acoperit.» În r.10, r.31 și în descrierea din r.3, la «orice alt conflict între două reguli scrise» se adaugă «în afara excepției din 14.11 (abordarea nouă câștigă)». Rămâne neschimbat: `arbitru` decide DOAR când alegerea se reduce la «sursa și faptele câștigă» (decizia ei din 13.11, nu contrazisă de abordarea nouă).

**3. Lista de citit fără `abordare-noua/01`–`06` (punctul b)**
- Fișier: r.7: «`content_agent/context/abordare-noua/00-CITESTE-ma.md` și această fișă. Apoi …»; lista nu conține `01`–`06`.
- Câștigă: `abordare-noua/00` r.3 («Se citesc înainte de orice conținut sau plan (directorul și toți agenții)»); `REGULI-COMUNE.md` r.3 și §4 («`00` … (și `01`–`06` înainte de orice conținut sau plan)»); `preferinte.md` r.1066, r.1144–1156.
- Corectură (r.7): după «`content_agent/context/abordare-noua/00-CITESTE-ma.md`» se adaugă «(și `01`–`06` înainte de orice conținut sau plan)», ca în `agent-stories.md` r.7.

**4. Adnotare istorică despre agenți retrași (punctul d)**
- Fișier: r.13: «`paznic-reguli` și `editor` sunt retrași (13.11.2026).»
- Câștigă: `preferinte.md` r.976 și r.988 (adnotările despre agenți retrași, șterse), r.1141 (comparația 29) și r.1144, r.1147 (comparațiile 30, 31: adnotarea despre `editor` și `paznic-reguli` ștearsă); r.826 («texte vechi … se șterg sau se înlocuiesc, nu se explică»).
- Corectură (r.13): se șterge propoziția «`paznic-reguli` și `editor` sunt retrași (13.11.2026).» Restul rândului rămâne.

**5. «Hook ales de director» fără Studio (punctul h) — minoră**
- Fișier: r.32 (§4 pct. 4): «Imagini (nu corespund, a doua generare), plan, produs ales, hook ales de director, sunet, fraza de trimitere aprobată de ea.»
- Câștigă: `preferinte.md` r.841 și `content_agent/CLAUDE.md` («Hook-ul»: la Studio coperta o alege `creative-director`); formulare comparabilă în `agent-carusel.md` (r.1144).
- Corectură (r.32): «… hook ales de director (la Studio: `creative-director`) …». Efectul: alegerea hook-ului nu e al lui `arbitru` nici la Studio.

## Ce lipsește sau n-are acoperire în cuvintele ei (propus pentru ștergere/decizie; nu contradicții)
- r.37, titlul «## 5. După decizia ta (D, aprobat 13.11)»: eticheta «D» nu trimite la nimic care mai există (literă dintr-o listă de întrebări); propus: «## 5. După decizia ta (aprobat 13.11)». Conținutul secțiunii (fără reverificare, control Grep, `auditor-copywriting` la final) e în `CLAUDE.md` («Echipa ca agenti separati», excepția «1 da, 2 da»); fără conflict.
- r.10 și r.13 «din 13.11.2026 echipa are două verificări»: fapt datat, nu contrazice nimic; propus: se lasă.
- Nu am găsit în fișă nimic despre planul pe pauză, frontmatter «item din plan», Stories, Reels, rubrici sau fața ei: nimic de aliniat.

## Puncte verificate fără contradicție
(a) lista «ce rămâne la Andreea» (§4) față de `GRESELI` 5, 16 și `REGULI-COMUNE.md` §1: aliniat; excepția permanentă 21–22.10 și precizarea Studio la pct. 2: aliniate cu `REGULI-COMUNE.md` §6. (c) planul pe pauză: fișa nu cere nimic din plan. (e) fără E7, N2, A4, A10, B; eticheta «D» r.37 la «lipsă». (f) fără «categoria/unghiul». (g) lista unică (§2, §4): citate verificate față de `GRESELI` 11, `CLAUDE.md` («Echipa ca agenti separati», tabelul «Loc unic»): fără contradicții cu cuvintele ei. (h) fără «Andreea nu face poze»/«mereu prompt», fața ei, rubrici: nu apar. Titlurile citate din `CLAUDE.md` («Reguli de continut (obligatoriu, pentru toti agentii)», «Echipa ca agenti separati») și din `verificare.md` (§0–§3: titlurile există, grep) sunt corecte.

## Evidența citirii
**Integral:** `.claude/agents/arbitru.md` (r.1–50); `GRESELI-CARE-NU-SE-REPETA.md` (r.1–30); `abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`; `REGULI-COMUNE.md` (r.1–45); cererea (r.1–15); `context/preferinte.md` r.700–1157 (de la intrarea din 13.11 la r.701, prin prima intrare din 14.11 de la r.708, până la sfârșitul fișierului; fără goluri); `content_agent/CLAUDE.md` (din contextul sesiunii, integral); `audit/comparatie-34-agent-stories.md` (model, r.1–71); `.claude/agents/agent-stories.md` (doar r.1–30, model de formulare).
**Parțial:** `verificare.md`: doar titlurile `##` (grep), pentru a verifica citările din fișă.
**Necitite:** `orchestrator.md`, `unelte.md`, profilul strategic, `limba_romana_beauty.md`, `tone_of_voice.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `verificator-fapte.md`, `auditor-copywriting.md`, `studio_campanie.md`, restul fișelor și al prompturilor: cererea limitează domeniul la fișierul 35 față de abordarea nouă. NEVERIFICAT: lista exactă a celor 11 puncte (§2 din fișă: «punctele 1–4 și 6–10 … nu punctul 5») față de `verificare.md` §3b (nu am citit §3b); e o diferență între fișiere, nu cu abordarea nouă. Nu am citit `preferinte.md` r.1–699 (decizii mai vechi de 14.11, nu pot suprascrie abordarea nouă).

## Grupe de constatări
- **Confirmate direct în sursă:** 1, 2, 3, 4, 5 (citate verificate în fișă și în referință).
- **Neconfirmate:** corespondența punctelor 1–4/6–10 vs 5 din cele 11 cu `verificare.md` §3b (necitit).
- **Ipoteze:** 5 (că omisiunea Studio la «hook ales de director» e o neglijență, nu o intenție); 4 (că adnotarea despre agenți retrași intră sub ștergerea deja aprobată pentru celelalte fișe).
- **Decizii care îi aparțin Andreei:** dacă excepția din 14.11 se scrie în `arbitru.md` așa cum e propus la pct. 2 (mai ales ce face `arbitru` când vede o diferență între fișier vechi și abordarea nouă: aplică și semnalează, nu BLOCANT); eticheta «D» r.37.

## Reguli verificate
✓ lista «ce rămâne la Andreea» (fapte, experiențe, imagini, plan, publicare) · ✓ precizarea Studio la experiențe imaginare · ✓ Studio: blocaje la `arbitru`, preferințe la `creative-director` · ✓ «Cuvinte de evitat» = regulă încălcată, la Andreea · ✓ fără E7/N2/A4/A10/B, fără «categoria/unghiul», fără reguli șterse la 17.11 · ✓ fără plan/Stories/Threads/Canva/fața ei/«Andreea nu face poze» · ✗ «câștigă fișierul-sursă» fără excepție, r.7 (pct. 1) · ✗ «orice alt conflict → Andreea» și «nicio ierarhie», fără excepția 14.11, r.3, r.10, r.21, r.31 (pct. 2) · ✗ lista de citit fără `abordare-noua/01`–`06`, r.7 (pct. 3) · ✗ adnotare despre agenți retrași, r.13 (pct. 4) · ✗ «hook ales de director» fără Studio, r.32 (pct. 5, minoră) · nu se aplică: Pasul 0/Fișa de surse, rubrici, Dau note, hashtag-uri.

Scris doar în `content_agent/audit/`; nicio regulă modificată; `outputs/` neatins.
