# Cerere către auditor-reguli (19.11.2026, 01:00)

## Cererea Andreei (cuvânt cu cuvânt, din conversație)
«Tu verifici din aceste fișiere ce este in contradicție cu abordarea noua.»
«Legat de contracții acum primul fisier e aliniat cu noua abordare...daca se contrazice cu alte fisiere se contrazice cu noua abordare si le luam pe rand oricum fișierele»
«dar vezi sa nu verifici si agentii retrasi da?» (agenții retrași din `.claude/agents-retrase/` NU se verifică)
«da» (răspuns la: «Urmează fișierul 42, `verificator-imagini.md`. Pornesc agentul?»)

Lista (salvată): `content_agent/audit/lista-comparatie-abordare-noua.md`, fișierul nr. 42 (`.claude/agents/verificator-imagini.md`).

## Adăugiri tehnice ale orchestratorului (separate de cerere)
- Execuți DOAR fișierul nr. 42: `.claude/agents/verificator-imagini.md`. Te oprești după el. NU verifica `.claude/agents-retrase/` (editor, paznic-reguli, evaluator-romana).
- Referința: `content_agent/context/abordare-noua/00–06` (integral; în special `03` și `04`) și intrările din `content_agent/context/preferinte.md` datate 14.11.2026–19.11.2026; citește TOATE rândurile acelor intrări (de la prima intrare din 14.11, rd. ~708, până la sfârșitul fișierului), fără goluri. Fișierele 1–7, 9–21 și 23–41 sunt deja aliniate (în special `context/reguli_imagini.md`, aliniat azi, `audit/comparatie-18-reguli-imagini.md`). Compară fișa direct cu abordarea nouă; folosește fișele aliniate azi ca model de formulări.
- Puncte de verificat în mod special: (a) excepția 14.11 la «câștigă fișierul-sursă»/BLOCANT; (b) lista de citit fără `abordare-noua/00`–`06`; (c) planul pe pauză, frontmatter «item din plan», ce primește (de la orchestrator, imaginile primite de la Andreea); (d) adnotări istorice despre agenți retrași, etichete vechi (A12, N4 etc.); (e) produse reale la orice tip (§5b) și poza lipsă; pozele reale făcute de ea (swatch-uri) postate în plan, aprobate — cum le tratează verificatorul (nu se compară cu un prompt, ci cu poza de referință?); «Andreea nu face poze»; (f) fața ei: trăsături fidele, poza de referință, unele postări doar produs; Reels (colaj 5×3) — dacă fișa le acoperă; Studio (imagini AI cu etichete native); (g) textul pe imagini în română; verificarea mărită (≥2x), «NEVERIFICAT ≠ bun»; (h) stilul/lumina după rubrică (`03`), paleta flexibilă; (i) prețuri pe imagini; (j) registrul de haine (articol ȘI culoare, orchestratorul, nu la Studio); (k) regula 'a doua generare → BLOCANT' (A, imagini) — excepția 14.11 nu se aplică imaginilor (ele nu sunt conflict între reguli), doar verifică; (l) trimiteri vechi, reguli șterse la 17.11.
- Criteriul (Andreea): raportezi doar ce e în CONTRADICȚIE cu abordarea nouă (citat din referință, fișier și rând + citat din fișier, rând + textul propus). Diferențele dintre fișiere fără legătură cu abordarea nouă nu se raportează acum. Ce lipsește sau n-are acoperire în cuvintele ei (propus pentru ștergere), separat, scurt.
- Raport: `content_agent/audit/comparatie-42-verificator-imagini.md`, scurt; nu modifici nicio regulă, nu atingi `outputs/`. Rezumat final de max. 10 rânduri (câte contradicții, ce n-ai putut verifica).
