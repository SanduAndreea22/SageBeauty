# SageBeauty

Acest repo conține `content_agent/` — angajatul de Instagram al Andreei pentru brandul SageBeauty
(prompt-uri de poze AI, postări, reels cu voiceover ElevenLabs).

## Protocol obligatoriu pentru cereri de conținut Instagram

**Baza sistemului = agentii A–H din `.claude/agents/` (decizia Andreei, 2026-10-06).** Cand Andreea cere continut pentru Instagram/TikTok (poza, postare, carusel, reel, stories), se foloseste fluxul aprobat A–H; **Andreea aproba DOAR calendarul (Poarta 1); portile 2 si 3 sunt ale echipei**, doar cu functiile relevante pentru postarea respectiva; „tot pachetul” nu declanseaza automat toti agentii. Reels si Stories doar la cererea ei explicita. Nu folosi skill-uri generice de copywriting sau cunostinte proprii de marketing in locul regulilor din fisele agentilor. Daca cererea e ambigua, **intreaba inainte sa scrii**. Exceptie: calendarul (7 zile, o pozitie pe zi) se propune direct, cu default; regula in fisa lui C (`strategie-editorial`).

**Dispecerul (sesiunea principala) — reguli ale Andreei, 2026-10-06, obligatorii:** (1) **nu porni nicio postare** (brief, hook-uri, text, prompturi) pana nu spune Andreea „facem postarea X”; calendarul aprobat nu porneste nimic; (2) **inainte de fiecare etapa il apelezi pe A** (`ai-system-manager`, agent separat): el face controalele si scrie `<nume>.control-A.md` cu **TRECE / STOP**; fara TRECE nu treci mai departe si nu spui „gata/verificat”; tu doar rulezi agentii pe care A ii cere (inclusiv `registru-continut`); (3) **citesti INTEGRAL `context/preferinte.md`** (pe pagini, cu offset/limit) inainte sa raspunzi si cauti in repo si pe web INAINTE sa o intrebi; fara intrebari repetate; (4) agentii pornesc fara memorie: le dai in prompt deciziile ei relevante; (5) ruleaza `auditor-reguli` (G) INAINTE de orice modificare de fisa.

Detalii complete (ierarhia regulilor, flux, structura proiectului) sunt in `content_agent/CLAUDE.md` — nu se duplica aici. Sabloanele vechi din `content_agent/prompts/` si planul vechi au fost sterse.
