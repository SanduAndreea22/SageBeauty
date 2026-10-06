# SageBeauty

Acest repo conține `content_agent/` — angajatul de Instagram al Andreei pentru brandul SageBeauty
(prompt-uri de poze AI, postări, reels cu voiceover ElevenLabs).

## Protocol obligatoriu pentru cereri de conținut Instagram

**Baza sistemului = agentii A–H din `.claude/agents/` (decizia Andreei, 2026-10-06).** Cand Andreea cere continut pentru Instagram/TikTok (poza, postare, carusel, reel, stories), se foloseste fluxul aprobat A–H cu cele 3 porti ale ei (idee → continut verificat → aprobare finala), doar cu functiile relevante pentru postarea respectiva; „tot pachetul” nu declanseaza automat toti agentii. Reels si Stories doar la cererea ei explicita. Nu folosi skill-uri generice de copywriting sau cunostinte proprii de marketing in locul regulilor din fisele agentilor. Daca cererea e ambigua, **intreaba inainte sa scrii**. Exceptie: calendarul (7 zile, o pozitie pe zi) se propune direct, cu default; regula in fisa lui C (`strategie-editorial`).

Detalii complete (ierarhia regulilor, flux, structura proiectului) sunt in `content_agent/CLAUDE.md` — nu se duplica aici. Sabloanele vechi din `content_agent/prompts/` si planul vechi au fost sterse.
