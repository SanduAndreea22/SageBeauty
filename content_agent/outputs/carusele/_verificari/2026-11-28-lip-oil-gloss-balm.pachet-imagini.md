# Pachet pentru verificator-imagini: Sa 28, «Ulei de buze, gloss și balsam de buze» (pregătit de orchestrator, 26.11.2026)

Imaginile le-a generat Andreea și le-a trimis în chat (în ordine afișată: copertă, ulei, gloss, balsam, «Cum alegi», «Pe scurt», «Cum se deosebesc»). Orchestratorul le-a copiat și le-a numerotat după ROLUL din conținut, nu după ordinea primirii.

Fișierul de conținut (texte exacte + prompturile + «Litere de confirmat» pe fiecare imagine): `content_agent/outputs/carusele/2026-11-28-lip-oil-gloss-balm.md` (secțiunile «Textele slide-urilor» și «Prompturi de imagine»).

| Slide | Imaginea generată | Poze reale de referință (încărcate de ea în prompt) | Decupaje mărite 3x (benzi cu suprapunere, de sus în jos) |
|---|---|---|---|
| 1 copertă | `2026-11-28-lip-oil-gloss-balm-imagini/slide1.png` | `knowledge/poze/buze/2026-09-30-buze-07-nyx-gisou-nuante.jpg` + `…-buze-04-alix-nl-gosh.jpg` | `…-imagini/decupaje/slide1-banda1-3x.png` … `banda3` |
| 2 ulei | `…/slide2.png` | `…-buze-07-nyx-gisou-nuante.jpg` | `decupaje/slide2-banda1..3-3x.png` |
| 3 gloss | `…/slide3.png` | `…-buze-10-alixavien-nuante.jpg` | `decupaje/slide3-banda1..3-3x.png` |
| 4 balsam | `…/slide4.png` | `…-buze-04-alix-nl-gosh.jpg` | `decupaje/slide4-banda1..3-3x.png` |
| 5 «Cum se deosebesc…» | `…/slide5.png` | `…-buze-07…` + `…-buze-04…` | `decupaje/slide5-banda1..3-3x.png` |
| 6 «Cum alegi…» | `…/slide6.png` | `…-buze-07…` + `…-buze-04…` | `decupaje/slide6-banda1..3-3x.png` |
| 7 «Pe scurt…» | `…/slide7.png` | `…-buze-07…` + `…-buze-04…` | `decupaje/slide7-banda1..3-3x.png` |

Toate căile imaginilor sunt relative la `content_agent/outputs/carusele/`; pozele reale sunt în `content_agent/knowledge/poze/buze/`.

Date tehnice constatate la copiere: slide-urile 1–6 au 1122×1402 px (4:5); slide-ul 7 are 1086×1448 px (3:4), deci alt raport decât cerut în prompt (4:5). Menționat la verificare, fără concluzii din partea orchestratorului.

Dacă un decupaj nu acoperă un cuvânt, spune-o: NEVERIFICAT. Raportul final: `content_agent/outputs/carusele/_verificari/2026-11-28-lip-oil-gloss-balm.imagini.md`.
