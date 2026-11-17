# Cerere către auditor-reguli (15.11.2026)

## Cererea Andreei (cuvânt cu cuvânt, din conversație)
«Vreau sa stergi tot ce tine de vechea abordare. Vreau curățenie la abordare.»

«Eu nu înțeleg nimic. Daca iti spun ca totul sa se alinieze la noua abordare. De ce nu se face acest lucru ?»

«Eu as scoate tot ce contrazice abordarea noua ... ca altfel umblem fisierele cu informații inutile»

«Rulează auditorul. Daca nu ne aliniem peste tot nu veți stii cum sa faceți postările»

«As vrea sa schimbam putin auditul. Poate sa verifice fisierele unul cate unul pe rand . Poate asa reușim sa rezolvam mai ușor»

«Dar ar trebui sa verifice fisierele in corelație cu noua abordare nu ?»

«Aleg A» (răspuns la întrebarea despre ordine: locurile unice întâi, apoi restul).

«Da» (răspuns la întrebarea «Pornesc auditorul pe fișierul 3?»; apoi «Da» pentru fișierul 4, `/CLAUDE.md` din rădăcină).

«Te rog sa înceapă auditul pentru orchestrator.md» (fișierul 11 din registru; ea l-a ales înaintea fișierelor 5–10).

«Unelte.md ce este ?» apoi «Pornește pe unelte.md» (fișierul 12 din registru).

«Verificare.md ce este ?» apoi «pornește pe verificare.md» (fișierul 10 din registru).

Cererea ei inițială de audit complet, cu domeniul și cerințele ei, e în `content_agent/audit/00-cererea-andreei-full-project-audit.md` (cuvânt cu cuvânt).

«Vrei sa trecem la folderul context ?» apoi «Începem cu audience ?» (fișierul 15 din registru, `context/audience.md`).

«Mergem la brand ?» (fișierul 14 din registru, `context/brand.md`).

«Aprob» (răspuns la mesajul orchestratorului care se încheia cu «Spune-mi pe care îl vrei următorul»; orchestratorul l-a citit ca acord pentru următorul fișier din ordinea registrului, fișierul 5, `context/tone_of_voice.md`).

«Reguli imagini l am facut ?» apoi «Da, pornește pe reguli_imagini.md» (fișierul 6 din registru).

«Da, pornește pe identitate_vizuala» (fișierul 7 din registru, `context/identitate_vizuala.md`).

«content_strategy.md il facem?» (fișierul 8 din registru, `context/content_strategy.md`).

«Haine folosite?» (fișierul 17 din registru, `context/haine_folosite.md`; ea l-a ales înaintea fișierelor 9, 13 și 16).

«hashtaguri.md?» (fișierul 16 din registru, `context/hashtaguri.md`).

«identitate_vizuala.md ?» (întrebare dacă a fost făcut; răspuns: da, fișierul 7, aplicat 17.11). «plan_continut.md ?» (fișierul 18 din registru, `context/plan_continut.md`; orchestratorul a citit-o ca pornire a auditului).

«La ce te referi prin profilul strategic ?» (explicat: `context/instagram_brand_strategy_profile.md`, fișierul 13). «Hai sa facem limba_romana_beauty.md» (fișierul 9 din registru, `context/limba_romana_beauty.md`).

«E ok pe rand fiecare fisier» (răspuns: audituri unul câte unul, rapoarte integrale). «Da, pornește profilul» (fișierul 13 din registru, `context/instagram_brand_strategy_profile.md`).

«Vrei sa mergem la folderul prompts ? Le luam pe rand fișierele.» / «Da, pornește README.md» (fișierul 19 din registru, `prompts/README.md`).

«Da, pornește director_marketing.md» (fișierul 20 din registru, `prompts/director_marketing.md`).

«Cum zici sa le facem ?» (răspuns: audituri în paralel pe prompturile 21–25; fișierul 21, `prompts/instagram_carousel_prompt.md`).

## Adăugiri tehnice ale orchestratorului (separate de cerere)
- Fișierul de verificat acum (nr. 21 din registrul `content_agent/audit/00-registru-fisier-cu-fisier.md`): `content_agent/prompts/instagram_carousel_prompt.md` (promptul pentru carusel). Doar acesta. Se compară cu fișa agentului corespunzător doar pentru diferențe, fără să se audițeze fișa.
- Referința pentru comparație: tot folderul `content_agent/context/abordare-noua/` (00–06), care câștigă la conflict; plus `content_agent/CLAUDE.md`, `REGULI-COMUNE.md`, GRESELI, `verificare.md`, `orchestrator.md`, `unelte.md`, `context/tone_of_voice.md`, `context/reguli_imagini.md`, `context/identitate_vizuala.md`, `context/limba_romana_beauty.md`, `context/content_strategy.md`, `context/audience.md`, `context/brand.md`, `context/haine_folosite.md`, `context/hashtaguri.md` (toate aplicate între 15.11 și 17.11).
- Ordinea de prioritate (decizia ei, 17.11: «Nu câștigă tone of voice..câștigă abordarea nouă!!!»): `context/abordare-noua/` și deciziile ei din 14.11+ din `context/preferinte.md` câștigă peste orice fișier mai vechi și peste locul unic; la «regula care câștigă» se pune primul temei de acest fel, iar locul unic apare doar ca loc unde e scrisă regula (`CLAUDE.md`, «Prioritate la conflict»; `.claude/agents/auditor-reguli.md` r.39).
- Puncte deschise din rapoartele anterioare care privesc acest fișier: r.29 (copie a «Rolul agentului» fără domeniu: doar EXPERIENȚĂ/MIXT/postări personale; raportul 9); r.82 «Andreea nu face poze» / «mereu prompt» (raportul 7: excepțiile sunt poza reală fără produs și pozele noi făcute de ea, aprobate în plan); r.96 «ChatGPT l-a redat corect, cu diacritice» (raportul 12); r.130 și r.135 hashtag-uri (aliniate 17.11: max 5, libere, cu legătură cu contul; de confirmat); r.139 «(E7, 2026-10-13)» (regulă înlocuită, raportul 5); r.7 ordinea la conflict (aliniată 17.11).
- Rămășițe ale vechii abordări de verificat: piloni, procente fixe, «Story obligatoriu», Threads, Canva, comentariu fixat, «Glow Diary» obligatoriu, `paznic-reguli`/`editor`/`evaluator-romana`, «Agent 1–5» ca nume, «Andreea nu face poze», «E7».
- Format: raportul scurt la început (verdict, punctele care cer decizia ei, cu textul exact propus), apoi detaliile; la fiecare punct «Câștigă» începe cu abordarea nouă când se aplică.
- Calea raportului: `content_agent/audit/fisier-21-carusel-prompt.md`.
