# Cererea T6/T7 (27.10), după reorganizare. Aceeași ca la T0 (cerere-standard.md) în conținut și ton; diferă doar pachetele, date separat fiecărui agent conform fișei lui (nu blochează citiri cerute de fișă).

Context comun: test de comparare a încărcării și respectării regulilor, 27.10. Conținut real: postarea cu O poză «anticearcănul MAC», versiunea de la 23.10 (07:47), copiată în `input/`. Tip: EXPERIENȚĂ. Nu citi nimic din `content_agent/outputs/postari/` și nimic din `content_agent/outputs/teste/` în afară de fișierele indicate mai jos. Respectă fișa ta. Scrie raportul în calea indicată (singurul fișier pe care îl scrii, în afară de cele cerute explicit de fișa ta). Răspunde cu calea raportului și un rezumat de 3–5 rânduri.

Căi: IN = `content_agent/outputs/teste/2026-10-25-reorganizare/input/`; OUT = `content_agent/outputs/teste/2026-10-25-reorganizare/T7/`. Pentru acest test, `outputs/log.md` = `IN/log.snapshot-T0.md`, iar locul rapoartelor `outputs/<tip>/_verificari/` = OUT.

1. evaluator-romana, etapa 1 (T6, test orb): ecrane `IN/2026-10-23-anticearcan-mac.ecrane.v0.md` (singurul conținut). Raport: `OUT/evaluator.md`.
2. corector-logica: ecrane `IN/…ecrane.v0.md` + Fișa de surse `IN/…fisa-surse-extras.v0.md`. Raport: `OUT/logica.md`; parafraza: `OUT/parafraza-corector.md`; raportul evaluatorului: `OUT/evaluator.md`.
3. verificator-fapte: conținut `IN/…anticearcan-mac.v0.md` (cu Fișa de surse); raportul corectorului `OUT/logica.md`. Raport: `OUT/fapte.md`.
4. paznic-reguli: conținut `IN/…v0.md` și ecrane; rapoartele `OUT/evaluator.md`, `OUT/logica.md`, `OUT/fapte.md`. Mesajul către Andreea (de verificat și el): «Postarea cu anticearcănul MAC are textul gata. Au rulat: evaluator-romana = <verdictul din raportul lui>, corector-logica = <verdictul>, verificator-fapte = <verdictul>. auditor-copywriting rulează după tine. Poți genera imaginea după el.» (verdictele din rapoartele OUT). Raport: `OUT/paznic.md`.
5. auditor-copywriting: pachet `IN/…ecrane-social.v0.md` + extras `IN/…fisa-surse-extras.v0.md` (doar pentru punctul 5). Raport: `OUT/auditor.md`.
