# Cerere 367 — auditor-reguli: verifică aplicarea la agent-stories (5 din 14) și scrie textele exacte rămase (10.12.2026)

Cererea Andreei (cuvânt cu cuvânt): «Ok pe recomandări, la toate 1–16. Î10: textul exact pentru identitate_vizuala.md îl scrie auditorul după răspuns. Aplică textele exacte.»

**Partea 1 — verificarea aplicării (pas 5 din protocol).** Lot: `.claude/agents/agent-stories.md`, `content_agent/prompts/instagram_stories_prompt.md`, `content_agent/orchestrator.md` (bulletul «Pachetul `agent-stories`»). Referință: `content_agent/audit/2026-12-09-agent-stories-fisa-skill-pachet.md` (F0–F8, 3b, P1–P10, 2.C).
Abateri cunoscute, mărturisite: (a) la F3 rd. 22, «(3b, punctele 8–18)» a fost pus înaintea punctului final al propoziției; (b) în 3b, după răspunsurile ei din 10.12.2026, orchestratorul a scos marcajul `[DE CONFIRMAT]` de la punctele 10, 11, 12, 19, 27, 29, 37 (rămâne la 4 și 35) și a scris în loc «(Andreea, 10.12.2026)»; la punctul 11 a pus «emoji-ul din sticker-ul slider se numără în acel unu»; la punctul 14, propoziția despre «text ADĂUGAT»; la punctul 37, în locul memento-ului: «Memento-ul … nu se aplică la Stories … fără regulă nouă despre eticheta AI»; referințele «(C2)», «(C4)», «(Î4)» etc. au fost scoase din 3b; (c) F8 rd. 102 (memento) a fost șters, după Î5.
Verifică: (1) textele aplicate = textele din raport, cu abaterile de mai sus; (2) trimiterile «3b, punctul N» duc la punctul potrivit; (3) rămășițe de lectură în afara fișă/prompt/pachet; (4) contradicții cu sursele citate și cu ceilalți patru agenți aplicați (în special «Format 4:5.» vs 9:16 la Stories); (5) `[DE CONFIRMAT]` doar unde trebuie; (6) dacă 3b mai conține trimiteri la conflicte din raport (C/Î).

**Partea 2 — texte exacte de propus (nu se aplică până o aprobă ea).** Pentru hotărârile ei din 10.12.2026 la care raportul nu dădea text exact:
1. Î10: rândul pentru `identitate_vizuala.md`, după rd. 8 (regulile 1, 5 și 6 se aplică și fundalului de Stories; lumina după rubrică). Atenție: după răspunsul ei, 3b punctul 35 poate pierde `[DE CONFIRMAT]`.
2. Î6: exemplele din prompt cu două emoji pe frame (rd. 50 «Slider emoji … 🧴» și rd. 55 «Raspunsul e in postarea de azi 👇») rescrise cu un singur emoji pe frame, emoji-ul sticker-ului slider numărat.
3. Î8a: fără pasul de 5 variante de hook la Stories (hook-ul vine din brief; fără brief îl alege agentul și scrie tipul în fișier); rândul de Stories din log notează «hook: <tip>» lângă sticker (la orchestrator). Texte exacte pentru 3b (punctul 17 și 38), prompt și `orchestrator.md` (instrucțiunea pentru rândul din log).
4. Î8b: `verificator-fapte` la Stories doar când setul are quiz cu cunoaștere generală sau o frază la persoana I; altfel `auditor-copywriting`. Texte exacte pentru 3b punctul 38 și `orchestrator.md`.
5. Î11: prompt rd. 66–67 aliniat («fără text ADĂUGAT în imagine; pe ambalaje doar scrisul din poza de referință») și, pentru lotul de la sfârșit, `verificator-imagini.md` rd. 33.
6. Î5: excepția pentru `verificare.md` §5d («nu se aplică la Stories»), pentru lotul de la sfârșit.
Nu modifici nimic. Rapoarte: `audit/2026-12-10-verificare-aplicare-agent-stories.md` (cu cele două părți).
