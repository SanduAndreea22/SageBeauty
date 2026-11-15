# Unelte — SageBeauty (Implementation)

> Litera **I** din ACTION framework: cu ce se executa fiecare pas si cine il face. Agentul nu
> promite nimic ce nu poate face singur si nu publica nimic.

| Pas | Unealta | Cine face | Note din practica |
|---|---|---|---|
| Scrie continutul (text, prompturi, script) | Claude Code, pe acest repo | agentul | citeste `context/`, `knowledge/`, `prompts/` direct din fisiere |
| Genereaza imaginile | ChatGPT (generator de imagine) | Andreea | **un prompt = o cerere = o imagine** — mai multe deodata dau colaj; redă bine textul cu diacritice |
| Corecteaza o imagine cu greseli | ChatGPT, **prompt COMPLET din nou** + linia „pe [produs] trebuie sa scrie exact …” (NU editare/corectura prin ChatGPT — regula Andreei 2026-09-29; exceptie: retusul local de o litera, vezi urmatorul rand) | Andreea | vezi `context/reguli_imagini.md` §4 |
| Retus local de o litera/un diacritic (Andreea, 22.10) | PIL (Python), originalul pastrat langa imaginea retusata, apoi `verificator-imagini` reverifica pe decupaj marit | orchestratorul | `context/reguli_imagini.md` §4; nu e Canva si nu e «editare» |
| Decupaje marite ≥2x ale textelor de pe imagini (Andreea, 22.10) | PIL (Python) | orchestratorul pregateste, `verificator-imagini` verifica | `context/reguli_imagini.md` §5 |
| Tăiere panoramă Studio în 3 slide-uri (Andreea, 12.11; doar TIP: STUDIO) | PIL (Python), originalul păstrat lângă slide-urile tăiate, apoi `verificator-imagini` verifică fiecare slide și continuitatea | orchestratorul | `prompts/studio_campanie.md`; nu e Canva și nu e colaj |
| Text pe imagine | ChatGPT (textul in prompt) | Andreea | **fara Canva** (Andreea, 2026-09-29: „fara Canva!!!”); poza reala cu produse se poate posta doar daca directorul o pune in plan si ea aproba (15.11.2026; `reguli_imagini.md` §1) |
| Imagini cu produsele ei reale (exceptie: comanda `/lifestyleshot`, fara prompt scris, la alegerea Andreei — `reguli_imagini.md` §7) | ChatGPT, cu poza ei reala incarcata ca REFERINTA; imaginea postata e cea generata | Andreea (doar copy-paste) | metoda standard: `context/reguli_imagini.md` §2B; agentul livreaza mereu prompt complet (2026-09-24) |
| Cautare web (fapte publice, tendinte, conturi de referinta) | WebSearch/WebFetch | `research`, la cererea orchestratorului | rezultat in `outputs/rapoarte/`; executantii nu cauta pe web, faptele publice le aduce `research`; unele site-uri sunt blocate de proxy |
| Colaj de storyboard pentru reels | ChatGPT | Andreea | vezi `prompts/instagram_reels_prompt.md` |
| Video pentru reels din colaj | Gemini sau CapCut AI | Andreea | vezi `prompts/instagram_reels_prompt.md` |
| Publicare Instagram (feed) | aplicatia Instagram | Andreea | manual; max 5 hashtag-uri |
| Publicare TikTok | aplicatia TikTok (photo mode — carusele si poze single — si video, pentru Reels) | Andreea | aceleasi imagini ca pe Instagram; agentul livreaza "Varianta TikTok" (titlu, caption scurt, 3-5 hashtag-uri, melodie propusă (titlu + artist, [DE APROBAT])). Pe TikTok ajunge la public nou: primul carusel 94% non-urmaritori, 91% femei [PLATIT: postare promovata; cifra organica de verificat] |
| Salvare si istoric | `outputs/`, `outputs/log.md`, git (push pe `main`); **repo-ul (link dat de Andreea, 2026-10-07): https://github.com/SanduAndreea22/SageBeauty** (GitHub a mutat repo-ul de la „SageBeauty-”) | orchestratorul | |

> **Din 2026-09-27 Andreea publica pe TikTok + Instagram feed** — fara Threads (randurile despre el au fost scoase); Stories doar in plan sau la cererea ei (14.11.2026).

## Ce NU poate face agentul

- Nu genereaza imagini singur si nu vede rezultatul pana nu i-l trimite Andreea; cand i-l trimite, il compara cu poza reala inainte sa spuna „bun” (`context/reguli_imagini.md` §5).
- Nu publica si nu programeaza postari.
- Nu vede statisticile contului — le primeste doar ca screenshot-uri de la Andreea.
