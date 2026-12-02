# Cerere Andreea, 02.12.2026 (către auditor-reguli), cuvânt cu cuvânt

«dar stii ce as fi vrut la skill sa nu apara citeste fisa x...sa aiba efectiv regulile din fisa x acolo» → «da facem dupa ce se termina cei doi agenti» → «Da, începe cu skill-urile»

## Adăugire tehnică (nu e cuvântul ei)
Skill-ul `verificator-fapte` (`.claude/skills/verificator-fapte/SKILL.md`) trebuie să conțină EL regulile din fișa agentului (`.claude/agents/verificator-fapte.md`), fără formulări «vezi fișa» / «fișa, secțiunea N = loc unic». Fișa rămâne doar cu identitatea (nume, descriere, unelte), o propoziție de rol și instrucțiunea de a citi skill-ul cu `Read` și a-l urma (mecanismul aprobat 02.12; fără `skills:`). Domeniu: scrie TEXTUL EXACT propus (nu modifica nimic): (1) skill-ul complet; (2) fișa scurtată; (3) tabel de mapare: fiecare rând al fișei actuale are destinație în skill sau rămâne în fișă; ideal zero reguli pierdute; (4) ce trimiteri externe se rup (CLAUDE.md, orchestrator.md, REGULI-COMUNE.md, prompts/, verificare.md, alte fișe și skill-ul celuilalt verificator) și corectura fiecăreia; (5) lista citirilor obligatorii (lista de citit din fișă) se mută în skill sau rămâne în fișă: propune și motivează într-o frază (ea vrea regulile în skill; lista de citit e o regulă).
Raport în `audit/2026-12-02-skill-complet-verificator-fapte.md`.
