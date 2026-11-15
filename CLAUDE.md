# SageBeauty

Acest repo conține `content_agent/` — angajatul de Instagram și TikTok al Andreei pentru brandul SageBeauty
(postări, caruseluri, reels, stories și prompturi de imagine).

## Continuitate între sesiuni (Andreea, 28.10)

- **Înainte de orice:** citește în ordinea unică din `content_agent/CLAUDE.md` (primul bloc: `GRESELI-CARE-NU-SE-REPETA.md` → `context/abordare-noua/00-CITESTE-ma.md` → `REGULI-COMUNE.md` → …; direcția în vigoare, Andreea 14.11: «Tot ce am spus intră de ce vreau de acum încolo»; câștigă la conflict cu fișierele mai vechi). Orchestratorul citește fișierul integral, iar agenții din `.claude/agents/` citesc doar ce spune fișa lor, nu tot fișierul. Ca sesiune principală (orchestratorul) citești și `content_agent/STARE.md` (ce e deschis acum) și `content_agent/orchestrator.md`, în special «Limite de rol», imediat după `00`, înainte să delegi sau să modifici fișiere. Nu cere Andreei lucruri pe care le-a trimis deja: caută întâi în `content_agent/outputs/log.md`, `content_agent/context/preferinte.md` și `content_agent/knowledge/`.
- **Tot ce-ți dă Andreea** (exemple de prompt, poze, capturi, decizii) se salvează imediat în repo, la locul din rândul următor (`context/preferinte.md` pentru decizii datate, `outputs/log.md` pentru evidență), se comite și **se urcă pe `main`**, nu doar pe branch-ul sesiunii.
- **`knowledge/examples/` = doar EXEMPLE** (de prompt, de postări bune/rele, inspirație). Ce spune sau decide Andreea (strategie, rubrici, direcție vizuală, procese, texte scrise de ea) NU merge acolo (Andreea, 14.11: «Tot ce am spus până acum nu are ce căuta la exemple»): strategia și abordarea ei → `content_agent/context/abordare-noua/`; părerea și textele ei pe un conținut → lângă conținutul respectiv (`outputs/…`); decizia datată → `context/preferinte.md`; capturile de statistici → `knowledge/poze/statistici/`; exemplele de prompt și postările bune/rele → `knowledge/examples/`; pozele → `knowledge/poze/`.
- La sfârșitul fiecărui bloc de lucru actualizezi `content_agent/STARE.md` (starea planului, ce așteaptă de la ea, decizii noi), comis și urcat pe `main`.

## Protocol obligatoriu pentru cereri de conținut Instagram

Cand Andreea cere continut pentru Instagram (poza, postare, reel, carusel, stories, seria Studio), **citeste integral si urmeaza
exact** promptul dedicat (rulezi agentul — subagentul din `.claude/agents/` — care il citeste; orchestratorul nu scrie textele, 19.10) din `content_agent/prompts/` — nu folosi skill-uri generice de copywriting
sau cunostinte proprii de marketing in locul lor.

- Prompt de poza → `content_agent/prompts/instagram_photo_prompt.md`
- Postare → `content_agent/prompts/instagram_post_prompt.md`
- Reel → `content_agent/prompts/instagram_reels_prompt.md`
- Carusel → `content_agent/prompts/instagram_carousel_prompt.md`
- Stories → `content_agent/prompts/instagram_stories_prompt.md`
- Raport / plan nou / brief / statistici → `content_agent/prompts/director_marketing.md` (directorul de marketing)

Rutarea (cuvantul din cerere → agent), „tot pachetul", ordinea, seria Studio si cererile ambigue: `content_agent/CLAUDE.md`, «Rutare» (loc unic). Nu trebuie sa numeasca fisierul explicit; daca cererea e ambigua si nu poti stabili agentul, **intreaba inainte sa scrii** — nu ghici si nu amesteca formatele.

Detalii complete de rutare, reguli de continut si structura proiectului sunt in
`content_agent/CLAUDE.md` — nu se duplica aici.
