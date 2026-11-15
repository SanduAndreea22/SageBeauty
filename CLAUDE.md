# SageBeauty

Acest repo conține `content_agent/` — angajatul de Instagram al Andreei pentru brandul SageBeauty
(prompt-uri de poze AI, postări, reels generate cu AI).

## Continuitate între sesiuni (Andreea, 28.10)

- **Înainte de orice:** citește `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (regulile scurte ale Andreei), apoi `content_agent/context/abordare-noua/00-CITESTE-ma.md` (direcția în vigoare, Andreea 14.11: «Tot ce am spus intră de ce vreau de acum încolo»; câștigă la conflict cu fișierele mai vechi), apoi `content_agent/STARE.md` (ce e deschis acum) și `content_agent/CLAUDE.md` (ordinea unică de citire; orchestratorul îl citește integral, iar agenții din `.claude/agents/` citesc doar ce spune fișa lor, nu tot fișierul). Dacă ești sesiunea principală (orchestratorul), citește și `content_agent/orchestrator.md`, în special «Limite de rol», înainte să delegi sau să modifici fișiere. Nu cere Andreei lucruri pe care le-a trimis deja: caută întâi în `content_agent/outputs/log.md`, `content_agent/context/preferinte.md` și `content_agent/knowledge/`.
- **Tot ce-ți dă Andreea** (exemple de prompt, poze, capturi, decizii) se salvează imediat în repo (`knowledge/examples/`, `knowledge/poze/`, `outputs/log.md`, `context/preferinte.md`), se comite și **se urcă pe `main`**, nu doar pe branch-ul sesiunii.
- **`knowledge/examples/` = doar EXEMPLE** (de prompt, de postări bune/rele, inspirație). Ce spune sau decide Andreea (strategie, rubrici, direcție vizuală, procese, texte scrise de ea) NU merge acolo (Andreea, 14.11: «Tot ce am spus până acum nu are ce căuta la exemple»): strategia și abordarea ei → `content_agent/context/abordare-noua/`; părerea și textele ei pe un conținut → lângă conținutul respectiv (`outputs/…`); decizia datată → `context/preferinte.md`; capturile de statistici → `knowledge/poze/statistici/`.
- La sfârșitul fiecărui bloc de lucru actualizezi `content_agent/STARE.md` (starea planului, ce așteaptă de la ea, decizii noi), comis și urcat pe `main`.

## Protocol obligatoriu pentru cereri de conținut Instagram

Cand Andreea cere continut pentru Instagram (poza, postare, reel), **citeste integral si urmeaza
exact** promptul dedicat (rulezi agentul — subagentul din `.claude/agents/` — care il citeste; orchestratorul nu scrie textele, 19.10) din `content_agent/prompts/` — nu folosi skill-uri generice de copywriting
sau cunostinte proprii de marketing in locul lor.

- Prompt de poza → `content_agent/prompts/instagram_photo_prompt.md`
- Postare → `content_agent/prompts/instagram_post_prompt.md`
- Reel → `content_agent/prompts/instagram_reels_prompt.md`
- Carusel → `content_agent/prompts/instagram_carousel_prompt.md`
- Stories → `content_agent/prompts/instagram_stories_prompt.md`
- Raport / plan nou / brief / statistici → `content_agent/prompts/director_marketing.md` (directorul de marketing)

Nu trebuie sa numeasca fisierul explicit — rutezi automat pe baza cuvantului din cerere ("poza"/
"prompt de poza" → Agent 1; "postare"/"caption" → Agent 2; "reel"/"reels" → Agent 3; "carusel" → Agent 4; "stories"/"story" → Agent 5; nu și „Beauty Stories”, rubrica 01: vezi `content_agent/CLAUDE.md`, «Rutare»). Daca cere mai
multe deodata, ruleaza-le pe rand ("tot pachetul": definitia in `content_agent/CLAUDE.md`, «Rutare»), in ordine: poza → postare → reel/carusel → stories. Daca cererea e ambigua si nu
poti stabili care agent, **intreaba inainte sa scrii** — nu ghici si nu amesteca formatele.

Detalii complete de rutare, reguli de continut si structura proiectului sunt in
`content_agent/CLAUDE.md` — nu se duplica aici.
