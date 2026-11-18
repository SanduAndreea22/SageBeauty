# Unelte — SageBeauty (Implementation)

> Litera **I** din ACTION framework: cu ce se executa fiecare pas si cine il face. Agentul nu
> promite nimic ce nu poate face singur si nu publica nimic.

| Pas | Unealta | Cine face | Note din practica |
|---|---|---|---|
| Scrie continutul (text, prompturi, script) | Claude Code, pe acest repo | agentul | citeste `context/`, `knowledge/`, `prompts/` direct din fisiere |
| Genereaza imaginile | ChatGPT (generator de imagine) | Andreea | **un prompt = o cerere = o imagine** — mai multe deodata dau colaj; poate greși diacriticele și scrisul mic, de aceea se verifică mărit (`context/reguli_imagini.md` §5) |
| Corecteaza o imagine cu greseli | ChatGPT, **prompt COMPLET din nou** + linia „pe [produs] trebuie sa scrie exact …” (NU editare/corectura prin ChatGPT — regula Andreei 2026-09-29; exceptie: retusul local de o litera, vezi urmatorul rand) | Andreea | vezi `context/reguli_imagini.md` §4 |
| Retus local de o litera/un diacritic (Andreea, 22.10) | PIL (Python), originalul pastrat langa imaginea retusata, apoi `verificator-imagini` reverifica pe decupaj marit | orchestratorul | `context/reguli_imagini.md` §4; nu e Canva si nu e «editare». Denumirea fișierului derivat (sufix `.derivat`) și rândul din jurnal: `orchestrator.md`, „Limite de rol”, pct. 2. |
| Decupaje marite ≥2x ale textelor de pe imagini (Andreea, 22.10) | PIL (Python) | orchestratorul pregateste, `verificator-imagini` verifica | `context/reguli_imagini.md` §5. Denumirea fișierului derivat (sufix `.derivat`) și rândul din jurnal: `orchestrator.md`, „Limite de rol”, pct. 2. |
| Tăiere panoramă Studio în 3 slide-uri (Andreea, 12.11; doar TIP: STUDIO) | PIL (Python), originalul păstrat lângă slide-urile tăiate, apoi `verificator-imagini` verifică fiecare slide și continuitatea | orchestratorul | `prompts/studio_campanie.md`; nu e Canva și nu e colaj. Denumirea fișierului derivat (sufix `.derivat`) și rândul din jurnal: `orchestrator.md`, „Limite de rol”, pct. 2. |
| Text pe imagine | ChatGPT (textul in prompt) | Andreea | **fara Canva** (Andreea, 2026-09-29: „fara Canva!!!”) |
| Imagini cu produsele ei reale (exceptie: comanda `/lifestyleshot`, fara prompt scris, la alegerea Andreei — `reguli_imagini.md` §7) | ChatGPT, cu poza ei reala incarcata ca REFERINTA; imaginea postata e cea generata | Andreea (doar copy-paste) | metoda standard: `context/reguli_imagini.md` §2B (fața ei în scenele de aplicare și swatch-uri: din poza ei de referință; trăsăturile rămân fidele); agentul livreaza mereu prompt complet (2026-09-24). Excepție: pozele reale făcute de ea (ex. swatch-uri) se postează doar dacă directorul le pune în plan și ea aprobă (`reguli_imagini.md` §1). |
| Cautare web (fapte publice, tendinte, conturi de referinta) | WebSearch/WebFetch | `research`, la cererea orchestratorului | rezultat in `outputs/rapoarte/`; executantii nu cauta pe web, faptele publice le aduce `research`; unele site-uri sunt blocate de proxy |
| Colaj de storyboard pentru reels | ChatGPT | Andreea | vezi `prompts/instagram_reels_prompt.md` |
| Video pentru reels din colaj | Gemini sau CapCut AI | Andreea | vezi `prompts/instagram_reels_prompt.md` |
| Stories (2–3 frame-uri 9:16, din conținut existent, doar în plan sau la cererea ei) | ChatGPT pentru fundalul 9:16 (fără text în imagine); textul și sticker-ul (sondaj/quiz/slider) se pun direct în Instagram | Andreea | `agent-stories` livrează textul, sticker-ul și promptul de fundal; vezi `prompts/instagram_stories_prompt.md` |
| Analiza de duminică (`context/abordare-noua/05`) | capturile de statistici trimise de Andreea (`knowledge/poze/statistici/`) | `director-marketing`, pornit de orchestrator doar când cere ea sau trimite capturile | nu pornește singură; raport în `outputs/rapoarte/` |
| Publicare Instagram | aplicatia Instagram (feed și Reels) | Andreea | manual; hashtag-uri: `context/tone_of_voice.md` |
| Publicare TikTok | aplicatia TikTok (photo mode — carusele si poze single — si video, pentru Reels) | Andreea | aceleasi imagini ca pe Instagram; agentul livreaza "Varianta TikTok" (titlu, caption scurt, hashtag-uri (`context/tone_of_voice.md`), melodie propusă (titlu + artist, [DE APROBAT])). |
| Salvare si istoric | `outputs/`, git (push pe `main`); fișierele de evidență: `orchestrator.md`, „Limite de rol”, pct. 6 (a); **repo-ul (link dat de Andreea, 2026-10-07): https://github.com/SanduAndreea22/SageBeauty** | orchestratorul | |

> Platforme și Stories: `REGULI-COMUNE.md`, secțiunea 2 (loc unic).

## Ce NU poate face agentul

- Nu genereaza imagini singur si nu vede rezultatul pana nu i-l trimite Andreea; cand i-l trimite, `verificator-imagini` il compara cu poza reala inainte sa se spuna „bun” (`context/reguli_imagini.md` §5).
- Nu publica si nu programeaza postari.
- Nu vede statisticile contului — le primeste doar ca screenshot-uri de la Andreea.
