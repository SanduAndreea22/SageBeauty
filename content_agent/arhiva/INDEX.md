# Arhivă — fișiere mutate din repo (2026-10-06)

> Mutate la cererea și cu aprobarea Andreei („Mută-le în arhivă”), din propunerea `outputs/rapoarte/2026-10-06-propunere-curatare-repo.md`, punctele 3.1–3.4. **Nimic nu a fost șters.** Mutarea s-a făcut cu `git mv` (istoricul fișierelor se păstrează). Dimensiunea repo-ului **nu scade** prin mutare.
> **Cum se recuperează un fișier:** `git mv content_agent/arhiva/<folder>/<fișier> <locația originală din tabel>`. Documentele care citează fișierele pe nume (ex. notițele din curs, raportul Collab YSL, `log.md`, `produse_incercate.md`) rămân neschimbate; numele fișierelor sunt aceleași, doar folderul s-a schimbat.
> **Pentru verificarea imaginilor** (`verificator-imagini`): pozele din `calendar-goodiebox-poze` și `calendar-sephora-02-10-poze-reale` se mută înapoi în `knowledge/poze/…` când se verifică imaginile generate pentru acele postări.

| Punct | Folder în arhivă | Fișiere | MB | Locația originală | De ce |
|---|---|---|---|---|---|
| 3.1 | `arhiva/curs-slide-uri/` | 65 | 304 | `knowledge/curs/` | slide-urile din curs; conținutul e în notițele `.md` (rămase în `knowledge/curs/`, ca și PDF-ul) |
| 3.2 | `arhiva/collab-amelia-poze/` | 4 | 2 | `knowledge/collab/` | poze ale unei terțe persoane (Collab YSL); decizie: rămân doar cât timp e nevoie |
| 3.3 | `arhiva/personal-figma-capturi/` | 5 | 1 | `knowledge/poze/personal/` | capturi de design fără legătură cu beauty |
| 3.4a | `arhiva/calendar-goodiebox-poze/` | 27 | 106 | `knowledge/poze/goodiebox-calendar/` | poze de referință pentru calendarul GoodieBox; necesare doar la verificarea imaginilor |
| 3.4b | `arhiva/calendar-sephora-02-10-poze-reale/` | 4 | 16 | `knowledge/poze/sephora-calendar/` | cele 4 poze reale Sephora din 02.10; necesare doar la verificarea imaginilor |

## Agenții vechi — retrași la 2026-10-06
> La cererea Andreei („Vreau ca agenții vechi să nu mai ruleze”): fișele au fost mutate din `.claude/agents/` în `arhiva/agenti-vechi/` cu `git mv`, deci **nu mai sunt disponibili ca agenți** și nu mai rulează. Nimic șters. Recuperare: `git mv content_agent/arhiva/agenti-vechi/<agent>.md .claude/agents/<agent>.md` (doar cu aprobarea ei).

| Agent retras | Rolul preluat de |
|---|---|
| `director-marketing` | `strategie-editorial` (C) + `analiza-crestere` (H) + `research` (B) |
| `agent-carusel`, `agent-postare`, `agent-poza`, `agent-stories`, `agent-reels` | `creare-continut` (D, text; Stories/Reels doar la cererea ei) + `continut-vizual` (E, prompturi de imagine) |
| `verificator`, `corector-logica`, `verificator-fapte` | `qa-text` (F) |

