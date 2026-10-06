# SageBeauty

Acest repo conține `content_agent/` — angajatul de Instagram al Andreei pentru brandul SageBeauty
(prompt-uri de poze AI, postări, reels cu voiceover ElevenLabs).

## Protocol obligatoriu pentru cereri de conținut Instagram

**Baza sistemului = agentii A–H din `.claude/agents/` (decizia Andreei, 2026-10-06).** Cand Andreea cere continut pentru Instagram/TikTok (poza, postare, carusel, reel, stories), se foloseste fluxul aprobat A–H, doar cu functiile relevante pentru postarea respectiva. **Andreea aproba doar PLANUL (ideile); verificarea si aprobarea finala sunt ale echipei** (decizia ei 06.10); **planul activ** e `content_agent/outputs/rapoarte/2026-10-06-plan-7-zile-draft.md`. **„Vreau sa facem plan” = plan de postari: mergi direct la C (`strategie-editorial`), care propune planul urmator pe baza planului activ, a `outputs/log.md` si a strategiei aprobate — nu intreba ce fel de plan.** „tot pachetul” nu declanseaza automat toti agentii. Reels si Stories doar la cererea ei explicita. Nu folosi skill-uri generice de copywriting sau cunostinte proprii de marketing in locul regulilor din fisele agentilor. **Andreea vrea sa fie intrebata cat mai putin:** intrebi doar cand NU poti continua fara un fapt pe care doar ea il are (ex. o poza, o nota, o experienta); in rest actionezi pe defaulturi rezonabile din reguli si spui dupa ce ai ales.

Detalii complete (ierarhia regulilor, flux, structura proiectului) sunt in `content_agent/CLAUDE.md` — nu se duplica aici. Sabloanele vechi din `content_agent/prompts/` si planul vechi au fost sterse.
