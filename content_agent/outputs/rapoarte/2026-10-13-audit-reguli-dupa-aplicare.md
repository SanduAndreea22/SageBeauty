# Audit reguli — DUPA APLICARE (2026-10-13)
Compar cu `2026-10-13-audit-reguli.md`. Nu am modificat nicio regula. Verificat prin recitire / cautare tintita in: CLAUDE.md (ambele), GRESELI, verificare.md, unelte.md (neschimbat), context/*.md, prompts/*.md, .claude/agents/*.md. Nu am citit `outputs/` (in afara rapoartelor).

**REZULTAT: CONFLICTE MINORE RAMASE — zero BLOCANT nou.** Cele 2 BLOCANT (inventare/marcaj, postare personala) sunt REZOLVATE.

## 1. Statusul punctelor din raportul anterior
| Pct. | Status | Dovada |
|---|---|---|
| 1 BLOCANT inventare/marcaj | REZOLVAT | profil:53 actualizat (13.10); brand.md:29, content_strategy.md:241, verificare.md:18,26,51, CLAUDE.md:45,59,68, verificator.md:10, director_marketing.md:137, post prompt:48,68-71 aliniate |
| 2 BLOCANT postare personala | REZOLVAT | GRESELI:11, director_marketing.md:87 („DOAR «care idee?»”), post prompt:68-69 |
| 3 CLAUDE r53 vs r68 | REZOLVAT | CLAUDE.md:68 („ORICE conflict real se anunta Andreei… ordinea doar propune”) |
| 4 clauza „DOAR EXPERIENTA/MIXT” | REZOLVAT | clauza rescrisa („Formularea… la EDUCAȚIONAL nu există experiențe de formulat. Interdicția de a inventa fapte… ține la TOATE tipurile”) in CLAUDE.md:59, verificare.md:26, tone_of_voice.md:25, carousel:107, post:71, fise r.20; GRESELI:23 curatat |
| 5 „intrebarea pentru un fapt” | REZOLVAT | post prompt:116-117 „nu o intrebare de fapt catre Andreea”; stories/reels/photo aliniate (de confirmat text complet r.105/r.127/r.144: contin „Pasul urmator (Next)”, nu am mai gasit sintagma veche) |
| 6 README:43 | REZOLVAT | prompts/README.md:43-44 |
| 7 exceptii GRESELI:11 | PARTIAL | vezi 2.3 |
| 8 Analiza/TIP in plan | PARTIAL | `plan_continut.md:32-37` au TIP; `content_strategy.md:175-178` neschimbat (vezi 2.4) |
| 9 research obligatoriu | REZOLVAT | carousel:32 („daca exista”) |
| 10 bloc „IG crestere” | NEVERIFICAT complet (nu am recitit r.135/r.94); de re-verificat la urmatoarea trecere |
| 11 „TIP: NECLAR” | PARTIAL | CLAUDE.md:44, GRESELI:23 ok; vezi 2.1 |
| 12 evaluator-romana | REZOLVAT | evaluator-romana.md:8 mutat pe etapa 2 |
| 13 verificator-imagini EDUCATIONAL | REZOLVAT | verificator-imagini.md:8, reguli_imagini.md:44 („5b. La EDUCAȚIONAL”) |
| 14 Pasul 0 la research/auditor | REZOLVAT | research.md:8 |
| 15 imagini loc unic | REZOLVAT | reguli_imagini.md §5b |
| 16 stories | REZOLVAT | stories prompt:77 marcat ISTORIC |
| 17 flux | REZOLVAT | GRESELI:17 trimite la CLAUDE.md; verificare.md:136,139 „la cazuri speciale / daca a rulat” |
| 18 „9 reguli” | REZOLVAT | CLAUDE.md:5 |
| 19 limite cuvinte | PARTIAL | vezi 2.5 |
| 20 „6 criterii” | REZOLVAT | corector-logica.md:34, verificare.md:78 |
| 21 arbore | REZOLVAT | CLAUDE.md:194-196 |
| 22 ordinea citirii | PARTIAL (spus de orchestrator) | `limba_romana_beauty` doar in carousel (2 aparitii), GRESELI in 5 prompturi — ok pentru „Ordinea citirii”; nu raportez |
| 23 mici | PARTIAL | auditor-reguli.md:29 REZOLVAT; restul vezi 2.6 |

## 2. Ramase (nou sau neaplicat) — niciunul BLOCANT

### 2.1 „Tip neclar → ceri clarificare” ramas in 14 locuri, fara mecanismul „TIP: NECLAR”
- Citat: `Tip neclar → ceri clarificare` / `Tip neclar = ceri clarificare` in banner-ul Pasul 0 din `instagram_{carousel,post,photo,reels,stories}_prompt.md:3` (r.5 in unele) si `.claude/agents/{agent-carusel,agent-poza,agent-postare,agent-reels,agent-stories,director-marketing}.md:8`; `verificare.md:17` „s-a cerut clarificare”.
- Contrazice (usor): `CLAUDE.md:44` si `GRESELI:23` (agentul scrie `TIP: NECLAR — de clarificat`, orchestratorul intreaba; agentii comunica doar prin fisiere).
- Castiga: `CLAUDE.md:44` (loc unic). **Corectura:** in cele 11 bannere → „Tip neclar → scrii `TIP: NECLAR — de clarificat` in Fisa (orchestratorul intreaba)”; `verificare.md:17` → „s-a marcat `TIP: NECLAR`”.

### 2.2 `[DE APROBAT]` ramas pe opinii/formulari in `plan_continut.md` (zona activa v2)
- `plan_continut.md:34`: „părerea ei despre Hope = `[DE APROBAT]`”; `:45`: „cum bei matcha (`[DE APROBAT]`)”; `:42`: „alege ea; toate `[DE APROBAT]`” (optiuni postare personala); `:32-33`: „teza, caption și melodia sunt `[DE APROBAT]`”, „Nota completă… `[DE APROBAT]`”.
- Contrazice: `GRESELI:12` / `CLAUDE.md:59` (opinii dezvoltate = fara marcaj; experienta neexprimata = nu intra). `[DE APROBAT]` pe **melodie** (cerut de `preferinte.md:128`) e legitim; pe **opinie/formulare** nu.
- Castiga: `CLAUDE.md:59` + profil:53 (13.10). **Corectura:** `plan_continut.md:34,45,42` — scos marcajul de pe opinii; „cum bei matcha” si „parerea despre Hope” = sau din notele ei existente, sau se alege alt exemplu (nu se intreaba).
- Notiune: `knowledge/produse_incercate.md:211,248` mai contin `[DE APROBAT]` (fisier de note, nu regula) — de curatat daca se doreste consecventa.

### 2.3 Intrebari de fapt in plan (neaplicat pct. 7b)
- `plan_continut.md:34` („Confirmă că Hope e blush-ul folosit de ea acum și părerea scurtă”), `:37` („Confirmă că încă pune primerul MUP pe toată fața”), `:52-57` („Ce are nevoie directorul de la Andreea”: „confirmă Hope + părerea scurtă”, „confirmă primerul + poze”, „A, B sau C (+ materialul pentru ea)”).
- Contrazice `GRESELI:11`. Castiga `GRESELI:11`. **Corectura:** coloana „Ce trebuie de la Andreea” = doar „aprobare idee / poze de generat”; r.56 → „A, B sau C” fara „materialul pentru ea”; confirmarile de fapt se scot (alt produs/unghi).
- Lista de exceptii din `GRESELI:11` nu include „sensul unei note imposibil de stabilit” (`GRESELI:21`, regula 15; `limba_romana_beauty.md:12` `[SENS NECLAR]` → orchestratorul intreaba). **Corectura:** adaugat la exceptii in `GRESELI:11`.

### 2.4 `content_strategy.md:175-178` — „Analiză” cu produse ale ei listata ca forma educationala
- Citat: forma „Analiză (de ce un exemplu a mers — produs/look testat de ea, cu sursă)” sub „Forma conținutului educațional”. Contrazice `CLAUDE.md:46-47` (la EDUCATIONAL notele ei nu intra). `plan_continut.md:34` a rezolvat cazul concret (TIP: MIXT), dar regula generala nu.
- Castiga `CLAUDE.md:44-49`. **Corectura:** linia 176-177 → „Analiză (produs/look testat de ea) = tip MIXT, doar daca brief-ul o cere”.

### 2.5 Limite de cuvinte ramase
- `plan_continut.md:135` (sectiunea „Reguli noi… aprobate 29.09” inca activa prin r.201-222): „slide 2 max. ~25-30 cuvinte”, `:161`, `:203` („slide 2 max. ~30 cuvinte”), `:212`, `:217` („hook ~8-10 cuvinte”); `instagram_photo_prompt.md:16` („~8–10 cuvinte”). Contrazic `GRESELI:13` (fara limita de cuvinte pe slide) si `verificare.md:86`.
- Castiga `GRESELI:13`. **Corectura:** marcat `[ISTORIC: limita anulata 11.10]` pe r.135/161/203/212/217; photo prompt:16 → „o propozitie scurta”. (`tone_of_voice.md` nu mai contine „Maxim ~8–10”; OK.)

### 2.6 Mici
- Formularea de deschidere „experientele… se pot inventa” / „le poti inventa” ramane in primul enunt al clauzei (CLAUDE.md:59, verificare.md:26, tone_of_voice.md:25, carousel:107, post:71, 8 fise r.20) — apoi clauza o restrange. Corect logic acum, dar textul canonic repetat in ~14 locuri inca nu e inlocuit de trimitere la `CLAUDE.md:59` (dublura care poate diverge). **Propunere:** in copii = „Inventare/dezvoltare: vezi `CLAUDE.md:59` (loc unic)”. Tabelul `CLAUDE.md:114` inca spune „experiente/pareri da”: → „opinii dezvoltate din notele ei da; experiente neexprimate nu”.
- `CLAUDE.md:110-117` (tabel loc unic) nu are randul „Pasul 0 / Fisa de surse” si nici „produse reale doar EXPERIENTA/MIXT” (acum in `reguli_imagini.md`) — adauga 2 randuri. Fisa are inca 3 denumiri de campuri: `CLAUDE.md:44` (SURSE FOLOSITE/SURSE EXCLUSE), `verificare.md:16`, `director_marketing.md:113-115` („Surse permise/excluse”).
- `verificare.md:51` („toate reale, din notele ei (nu inventate)”) — consistent cu regula 16 pentru Dovada; ok. Culise (`:52`) de recitit la urmatorul audit.
- Statut: `preferinte.md:283-285` noteaza aprobarea „Da” a ambelor BLOCANT si aplicarea pct. 1–23 ✓.
- Trimiteri rupte: niciuna (toate fisierele citate exista; `context/plan_istoric.md` apare doar ca propunere in `plan_continut.md:26`).

## Reguli verificate
- ✓ BLOCANT 1 si 2 inchise; ✓ GRESELI 5/6/11/17 coerente intre ele
- ✗ Pasul 0 „tip neclar” — neuniform in 11 bannere (2.1)
- ✗ „fara marcaj / fara intrebari de fapt” — ramasite in `plan_continut.md` (2.2, 2.3)
- ✗ „fara limita de cuvinte” — ramasite in plan/photo prompt (2.5)
- ✓ prioritate: CLAUDE.md:53 = :68
- ✓ imagini EDUCATIONAL: reguli_imagini §5b = identitate_vizuala:62 = verificare:99 = carousel:97 = verificator-imagini:8
- Nu se aplica: continutul din `outputs/`
