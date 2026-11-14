# Corecturi mecanice din audit (A + B) — aplicate 22.10.2026

Sursa: `2026-10-21-audit-complet-A.md`, `…-B.md`; deciziile ei: `2026-10-22-decizii-audit.md` (aplicate în commit 7a78223). Unde decizia a schimbat o propunere, a câștigat decizia.

## Aplicate (în acest pas)
- **P5** trimitere la excepția permanentă: `verificare.md` §0 (Recenzie/experiență), `tone_of_voice.md` (Dezvoltarea observațiilor), `limba_romana_beauty.md` (limita 2), `content_strategy.md` (postarea personală, Review sincer, Rutina/culise).
- **P10** `verificare.md` (CLAR = GATA DE GENERAT, 2 locuri) + `GRESELI` 24 (adăugat FLUENT, GATA DE GENERAT; «APROBAT CU MODIFICĂRI» nu e final).
- **P11, P12** `verificare.md` (EDUCAȚIONAL fără `knowledge/`; ✅ doar dacă nu rămâne NEVERIFICAT).
- **P14** `verificare.md` (idee/sfat: ultimele 7; hook: ultimele 2), `content_strategy.md` (ultimele 7), `haine_folosite.md` (ultimele 7).
- **P15** `CLAUDE.md` (cele două bullet-uri de nerepetare unite; BLOCANT doar la idee cerută explicit de ea) + `content_strategy.md` (tema explicită a ei).
- **P23** `orchestrator.md` (auditor pe lot). **P25** `CLAUDE.md` flux + `GRESELI` 11 (research la EDUCAȚIONAL/MIXT). **P26** `orchestrator.md` pasul 2. **P28** `GRESELI` 11 (trimitere la «Echipa ca agenți separați»).
- **P29** `verificare.md` (caption: trimitere la `tone_of_voice.md`, 2 locuri). **P30, P31** `tone_of_voice.md`. **P32** `verificare.md` (fără «și când orchestratorul scrie singur»).
- **P35 a, c, d, e, f, g** `brand.md` (prețuri; postări fixate «propunere»; data 19–21.10), `content_strategy.md` (data), `hashtaguri.md` (trimitere), `CLAUDE.md` (arbore `hashtaguri.md` + 3 rânduri noi în «Loc unic»), `haine_folosite.md` (lista «Luate» scoasă).
- **B1** `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`, `CLAUDE.md` «Loc unic» (fișele fără formulare de experiențe).
- **B3** `verificator.md` (marcaj rămas = defect; aprobarea se recunoaște după Fișa de surse); `verificare.md` §0 și fișele evaluator/paznic/fapte erau deja aliniate prin decizia 3.
- **B4** PASUL 0 în `instagram_post_prompt.md`, `instagram_carousel_prompt.md`, `instagram_reels_prompt.md`.
- **B6** `instagram_carousel_prompt.md`, `agent-carusel.md`, `evaluator-romana.md` («informație nouă fără confirmare» → propusă marcat / scoasă / din `research`).
- **B7** `verificator-fapte.md` (NEVERIFICAT), `verificator-imagini.md` (NEVERIFICAT + «RETUȘ POSIBIL»), `corector-logica.md` (CLAR = GATA DE GENERAT), `evaluator-romana.md` (FLUENT/DE REPARAT).
- **B9** `evaluator-romana.md` (descriere: doar propozițiile problematice; test orb doar în etapa 1). **B10** descrierea și rd. «aplică executantul» (deja, decizia 19). **B11** carusel «de ce îl iau din nou».
- **B13** `paznic-reguli.md` (citește `log.md` + `tone_of_voice.md`; verifică nerepetarea pe idei). **B14** `CLAUDE.md` (12 din 14 fișe; excepția evaluatorului). **B15** scoase paragrafele «Imagini» din `verificator.md` și `corector-logica.md`; grep `knowledge/` doar la EXPERIENȚĂ/MIXT.
- **B16** ferestrele «2–3» → «7» în prompturile post/carusel/reels; `director_marketing.md` (comparare pe idei la plan + brief, rând nou în șablon). **B20** `instagram_stories_prompt.md` (bloc înlocuit, istoric șters). **B21** post/carusel/photo (caption, «Întrebare finală, dacă regula o cere», hashtag-uri). **B22** carusel (retuș întâi), `verificare.md` (verificatorul compară). **B23** `good_posts.md` la orice tip. **B25** obligatorii în șablonul brief. **B28** secțiunea ElevenLabs marcată «pentru ORCHESTRATOR». **B29 a, b, c** `prompts/README.md`, `/CLAUDE.md`, `content_agent/CLAUDE.md`. **B30** `bad_posts.md`. **B31** scoase «(326 rânduri)» și «380-385».

## Deja aplicate prin deciziile ei (nu refăcute)
P4, P6, P7, P8, P9, P13, P16, P17, P20, P21, P22, P24, P27, P33, P34; B2 (clauza din fișe poartă acum excepția permanentă, fără termen), B5, B8, B12, B17, B18, B19, B24, B26, B27, B32.

## Sărite / de notat
- **P35b** (obiectivul PR repetat în `brand.md` rd. 11 și 13): ștergerea cere alegerea textului păstrat; nu e pur mecanică.
- **P35h** (citat din profil în `preferinte.md:487`): `preferinte.md` e jurnal datat, nu se modifică retroactiv.
- **B2** (scurtarea clauzei «Dezvoltarea observațiilor» din fișe la două rânduri + trimitere): neaplicată; clauza a fost rescrisă la decizia 3 și rămâne lungă (~900 de caractere) în 8 fișe; de scurtat doar dacă vrea ea.
- **B10** (GRESELI 13/15 «rescrii»): verificat, textul e generic (cine scrie), nu schimbat.
- **Contradicție de notat:** `orchestrator.md` (EDUCAȚIONAL/MIXT: «`verificator-fapte` rulează doar la MIXT») vs decizia 7 (verificator-fapte intră în fluxul simplu); nealiniat, nu a fost cerut aici.
- Antetele/BLOCANT din `plan_continut.md`: neatinse (neclare, nu cerute explicit de P/B).
- `paznic-reguli.md` are punctul «5b» înaintea lui «5» (ordine de numerotare); neschimbat.
