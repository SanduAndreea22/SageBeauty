# Propunere de curățare a repo-ului — DRAFT pentru aprobare (2026-10-06)

> **STATUS (actualizat 06.10): punctele 1.1 și 1.2 APROBATE de Andreea („Aprob tot de la 1”) și APLICATE** (9 dubluri șterse, verificate identice byte cu byte și nereferite). **Restul (2.x, 3.x, 5) rămân propuneri neaprobate.** Fiecare punct de mai jos se aprobă **separat** („Aprob 1.1, 2.1…"); aprobarea unuia nu o acoperă pe celelalte. Nu ating `outputs/postari/`, `outputs/reels/`, `outputs/carusele/` (postările) și rapoartele, cum ai cerut, decât unde scrie explicit mai jos și doar dacă aprobi.
> Legendă: **[F]** fapt verificat în repo · **[H]** ipoteză · **[P]** propunere. Limită: „nereferit" înseamnă că numele fișierului nu apare în niciun `.md`; **nu înseamnă „nefolosit"** (multe imagini sunt referite doar prin folder).

## PROBLEMA
Repo-ul are **689 MB** în `content_agent/` (469 de fișiere urmărite în git). Greutatea e aproape toată în imagini: `knowledge/curs/` (304 MB, 65 de slide-uri + 1 PDF), `knowledge/poze/` (394 MB: calendarele Sephora ~144 MB și GoodieBox ~106 MB), capturi în `outputs/rapoarte/` (16 MB). Există și dubluri și fișiere marcate deja ca înlocuite.

## DOVEZI **[F]**
- **9 imagini sunt dubluri identice byte cu byte** (~31,7 MB).
- 3 fișiere + 2 fișe de agent sunt marcate explicit „ÎNLOCUIT / SUPERSEDAT".
- `outputs/stories/` (3 fișiere): Stories sunt oprite din 27.09.
- 33 de poze Sephora din 30.09 sunt înlocuite pentru slide-urile TikTok de cele 4 poze reale din 02.10; **niciuna nu e referită pe nume** în vreun `.md`.
- Ștergerea nu micșorează istoricul git (fișierele rămân în istoric).

## IMPACT
Repo greu de clonat și de navigat; risc de confuzie (fișiere vechi lângă cele active). Fără risc de pierdere dacă folosim **arhivare** în loc de ștergere unde nu e dublură pură.

## CAUZĂ
Capturi și poze originale păstrate integral, fără politică de arhivare; fișiere „înlocuite" lăsate pe loc; dubluri la încărcare.

## SOLUȚII și RECOMANDARE (punct cu punct)

### 1. DE ȘTERS — dubluri pure (recomandat)
| # | Ce | Dovadă | Recomandare |
|---|---|---|---|
| **1.1** | 8 poze Sephora 30.09 identice cu alte 8: șterg `…calendar-sephora-30, -25, -22, -24, -23, -32, -31, -33` și păstrez `-16, -20, -17, -19, -18, -14, -15, -13` | identice byte cu byte; niciuna nu e referită pe nume | **Șterge** (~28 MB) |
| **1.2** | `knowledge/poze/glowdiary/glowdiary-10-de-ce.jpg` (identic cu `glowdiary-04.jpg`) | identice byte cu byte; niciuna referită pe nume | **Șterge** (păstrez `glowdiary-04.jpg`) |
*Notă:* într-un document mai vechi (`idei_in_asteptare.md`) scria „poze duplicate (lăsate așa)". Aprobarea ta de acum o înlocuiește doar dacă o dai explicit.

### 2. DE ARHIVAT — mutat în `arhiva/` (nu șters), cu index
| # | Ce | De ce | Recomandare |
|---|---|---|---|
| **2.1 — APROBAT de Andreea („Poți să ștergi și 2.1”) și APLICAT ca ȘTERGERE, nu arhivare; recuperabil din istoricul git** | `outputs/carusele/2026-10-05-calendar-sephora-EN-prompturi-imagini.md` (marcat ÎNLOCUIT) și `…EN-prompturi-poze-reale.md` (prompturi lungi, înlocuite de cele scurte din `…EN-tiktok.md`) | învechite, descriu poze/metode vechi | **Arhivează** |
| **2.2 — APROBAT de Andreea („Poți să ștergi și 2.2”) și APLICAT ca ȘTERGERE, nu arhivare; recuperabil din istoricul git. Notă: propunerea recomanda ștergerea după rularea noii verificări pe fișierul rescris; aceea NU s-a rulat încă.** | `…calendar-sephora-EN-tiktok.review.md`, `.logica.md`, `.aviz.md` (runda veche; textul a fost rescris la 04.10) | descriu versiunea veche a fișierului | **Arhivează** (după ce se rulează noua verificare pe fișierul rescris) |
| **2.3** | `outputs/stories/` (3 fișiere) | Stories oprite din 27.09 | **Arhivează** |
| **2.4** | restul de 25 de poze Sephora din 30.09 (după 1.1) | înlocuite pentru TikTok de pozele din 02.10; pot fi sursă pentru faptele despre produse | **Arhivează**, nu șterge |
| **2.5 — APROBAT de Andreea („Poți să ștergi și 2.5”) și APLICAT ca ȘTERGERE, nu arhivare; recuperabil din istoricul git. Referințele active din `CLAUDE.md` și din protocolul testului au fost actualizate.** | agenții supersedați `strategie-analiza.md` și `continut.md` | înlocuiți de agenții separați | **Arhivează** (propun după testul în paralel) |

### 3. DE DECIS DE TINE — **APROBAT 06.10 de Andreea: „Mută-le în arhivă” (3.1–3.4 mutate în `content_agent/arhiva/`, cu `INDEX.md`; nimic șters)**
| # | Ce | De ce contează | Opțiuni |
|---|---|---|---|
| **3.1** | `knowledge/curs/` — 65 de slide-uri JPG, 304 MB | sursa regulilor din curs; conținutul e deja în notițele `.md` | păstrez / **mut slide-urile în arhivă** / le comprim (redimensionare) |
| **3.2** | `knowledge/collab/amelia-*` (4 poze ale unei terțe persoane) | decizia ta din 30.09: rămân cât timp e activ Collab-ul, apoi se reevaluează | **Collab-ul e închis?** Dacă da, le arhivez sau le șterg, cum decizi |
| **3.3** | `knowledge/poze/personal/figma-*` (5 capturi de design) | nu au legătură cu beauty | păstrez / mut în afara repo-ului |
| **3.4** | pozele calendarelor Sephora 02.10 și GoodieBox (~106 MB) | le folosim la comparația imaginilor | păstrez până se postează și se verifică; apoi arhivare / comprimare |

### 4. NU ATING (fără aprobare separată)
`outputs/postari/`, `outputs/reels/`, `outputs/carusele/` (postările), rapoartele din `outputs/rapoarte/`, `outputs/log.md`, toate fișierele de reguli active, agenții activi, `.gitkeep`.

### 5. Alte verificări (fără ștergere)
- **Adresa repo-ului:** la fiecare `push`, GitHub spune „This repository moved. Please use … SanduAndreea22/SageBeauty.git". Remote-ul local folosește încă numele vechi (`SageBeauty-`). **Propun** `git remote set-url` pe adresa nouă (nu șterge nimic).
- **Repo privat?** N-am putut verifica din sesiune (căutarea pe GitHub a eșuat). Verifică tu în GitHub → Settings, mai ales că repo-ul conține capturi cu date personale.
- **Reorganizarea `preferinte.md`** (regulile active vs. istoricul) rămâne o propunere separată (spec §7), nu face parte din asta.
- **Istoricul git** rămâne mare chiar după ștergeri; micșorarea lui cere rescriere de istoric (riscantă), pe care **nu** o propun.

## APROBARE
Spune-mi punctele aprobate (ex. „Aprob 1.1, 1.2, 2.1, 2.3"). Pentru 3.x îmi spui ce opțiune alegi.

## IMPLEMENTARE (doar după aprobare)
Aplic exact punctele aprobate. Arhivarea = mutare în `content_agent/arhiva/` cu un `INDEX.md` (ce, de unde, când, de ce). Fără ștergeri în afara celor aprobate. Commit separat per grup, ca să se poată reveni.

## TESTARE
După aplicare: (1) confirm cu `git status` că doar fișierele aprobate s-au schimbat; (2) caut referințe rupte către fișierele mutate; (3) rulez `auditor-reguli` pe repo; (4) îți raportez ce s-a schimbat.
