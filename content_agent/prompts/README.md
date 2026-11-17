# Cum se folosește content_agent — SageBeauty

> Ordinea de citire: `content_agent/CLAUDE.md`, primul bloc, «Ordinea unică de citire» (loc unic; GRESELI → `abordare-noua/00` → `REGULI-COMUNE.md` → fișa ta).

Direct în Claude Code, pe acest repo. Nu trebuie configurat nimic. Într-o conversație pe
`SageBeauty`, ceri direct, de exemplu:

```
Da-mi un prompt de poza pentru un review de ser cu vitamina C.
```

sau

```
Scrie-mi o postare despre [idee].
```

sau

```
Fa-mi un reel despre [idee].
```

sau

```
Fa-mi stories pentru caruselul cu [idee].
```

(Stories se fac mereu dintr-un continut deja generat — daca nu spui pentru care, se ia cel mai
recent din `outputs/log.md`.)

Claude rulează agentul potrivit (subagentul din `.claude/agents/`, care citește ce spune fișa lui; orchestratorul nu scrie textele, 19.10). Nu trebuie să numești fișierul explicit — rutarea (cuvântul din cerere → agent) e în `content_agent/CLAUDE.md`, «Rutare». Poți cere și mai multe deodată («tot pachetul pentru ideea X»); definiția „pachet”, ordinea și excepțiile: `content_agent/CLAUDE.md`, «Rutare».

**Seria «Studio» (12.11):** cuvintele de rutare și fluxul: `content_agent/CLAUDE.md`, «Rutare», și `studio_campanie.md` (loc unic).

**Raport, plan nou, brief sau statistici:** `prompts/director_marketing.md` (rutare: `content_agent/CLAUDE.md`).

## Folosire zilnică

```
[Poza / Postare / Reel / Carusel / Stories] despre [idee]. [orice detalii despre produs/experienta, daca e cazul]
```

Ce se poate întreba (și doar prin orchestrator) e în `GRESELI-CARE-NU-SE-REPETA.md`, regula 5.
