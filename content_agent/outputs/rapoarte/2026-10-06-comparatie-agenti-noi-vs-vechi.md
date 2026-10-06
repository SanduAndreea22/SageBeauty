# Comparație: agenții noi (A–H) vs agenții vechi — raport (2026-10-06)

> Cerut de Andreea: „Vreau să comparați agenții noi cu vechii agenți și vreau raport acum.” Surse citite integral: cele 9 fișe vechi din `arhiva/agenti-vechi/` + fișierele vechi de reguli (copii din commit `fbf7370`) + toate fișele din `.claude/agents/` + `audit-reguli-pierdute.md` (G). **FAPTE** = verificate în fișiere; **EVALUARE** = judecata mea; nimic nu e testat pe o postare reală cu agenții noi completați.

## 1. Cine ce înlocuiește

| Vechi | Nou | Ce s-a schimbat |
|---|---|---|
| `director-marketing` (Agent 0): rapoarte, plan, brief, alegea hook-ul, aviz final | **C** `strategie-editorial` (plan, brief, hook ales, aviz) + **H** `analiza-crestere` (rapoarte din capturi) + **B** `research` (idei, nou) + **A** coordonator (sesiunea principală) | Rolul unic s-a spart în 4. Câștig: roluri separate, verificări independente. Risc: predări între agenți, fără „creier” comun. |
| `agent-postare`, `agent-carusel` (scriau textul **și** promptul de imagine) | **D** `creare-continut` (doar text, în 2 pași: hook-uri → text) + **E** `continut-vizual` (doar prompturi) | Textul și imaginea au autori diferiți; F verifică potrivirea lor. |
| `agent-poza` (Agent 1) | **E** | Preluat integral în E + `reguli_imagini.md`. |
| `agent-reels`, `agent-stories` | secțiune în **D** (doar la cererea ta) | Păstrat ca text în fișa lui D. **G n-a citit șabloanele vechi de reels/stories → neverificat dacă s-a pierdut ceva.** |
| `verificator` + `corector-logica` + `verificator-fapte` (3 agenți, 3 rapoarte) | **F** `qa-text` (1 agent, 3 treceri + pas 0 brief) | Cea mai mare concentrare: 3 verificatori independenți → 1 agent cu 3 verdicte. |
| `verificator-imagini` | neschimbat | Identic. |
| `auditor-reguli` | **G**, neschimbat în esență | Identic. |
| orchestratorul (sesiunea principală, fără fișă) | **A** `ai-system-manager` (fișă proprie) | Rolul e acum scris. În practică îl joc tot eu. |

## 2. Diferențe structurale (FAPTE)

1. **Fișe vechi = învelișuri subțiri.** Agenții vechi (1,5–2 KB) doar trimiteau la `prompts/*.md`, `verificare.md`, `tone_of_voice.md` etc. — regulile reale erau în fișierele șterse la 06.10. **Fișele noi sunt autonome** (8–15 KB, regulile sunt în ele). Câștig: nu mai depind de fișiere externe. Cost: s-au pierdut reguli la mutare (vezi §3).
2. **Flux nou:** B → [Poarta 1: tu] → C brief → D pas 1 (≥5 hook-uri) → C alege hook-ul → D text → E prompturi → F QA → C aviz → Poarta 2 și 3 = echipa → tu generezi pozele și postezi. **Vechi:** director plan → brief → executant → verificator + corector (+fapte) → director aviz; tu aprobai 3 porți.
3. **Hook:** vechi = alegea directorul; nou = alege C (din ≥5 de la D). Hook-ul îl alege tot „cineva din echipă”, deci tu nu-l alegi în niciunul.
4. **Aprobări:** vechi = 3 porți la tine; nou = doar calendarul (Poarta 1).
5. **Evidență:** vechi = agenții scriau rândul în `log.md` la livrare; nou = **nimeni nu-l scria** (lacună, remediată azi: A scrie rândul la livrare).
6. **Verificarea brief-ului:** nici vechii agenți, nici cei noi n-o aveau. **Nouă azi:** C își verifică brief-ul, apoi F (pas 0).
7. **Testul în paralel** (vechi vs nou, `2026-10-06-test-paralel-agenti.md`): raportul are 29 de rânduri, **fără niciun rezultat consemnat**. Agenții vechi au fost retrași la cererea ta înainte să existe o comparație pe o postare reală.

## 3. Ce s-a pierdut la mutare și ce am readus azi

Auditul lui G (27 de puncte, `2026-10-06-audit-reguli-pierdute.md`): substanța de conținut (voce, hook-uri, caruzel, caption, fapte, imagini) a ajuns aproape integral în fișe; **pierderea mare = logica și claritatea** (F avea 3 din cele 8 puncte ale corectorului).

Readus azi (commit pe branch): logica corectorului în F; pas 0 pentru brief în F; date/zile/status în F; condițiile per tip de hook, fără majuscule strigate, melodie aleasă de agent, fraza de trimitere/Glow Diary în D; brief verificat de C înainte de trimitere + „De evitat” + criterii extinse de alegere a hook-ului; rând în log la livrare în A; „de ce a mers” în H; **format de livrare după modelul tău în E**.

## 4. Câștiguri față de vechi (EVALUARE)
- Separarea text / imagine / verificare: textul nu mai e „verificat” de cel care l-a scris.
- Pas 1 de hook-uri înainte de text: hook-ul nu mai e scris la final, retușat.
- B (research) și H (analiză) nu existau.
- Reguli în fișe, nu în fișiere împrăștiate.
- Tu aprobi doar calendarul.

## 5. Riscuri față de vechi (EVALUARE, cu dovezi de azi)
1. **F e un singur agent pentru 3 verificări** (înainte 3 agenți independenți). Un agent poate obosi/uniformiza; compensat parțial de verdicte separate.
2. **Agenții noi nu au memorie și nu comunică între ei**: azi C a scris două brief-uri în paralel și **amândouă au ales aceeași haină** (verde smarald); am corectat manual. Cine ține registrul comun? Acum — eu, ca A.
3. **Brief vechi depășit** (Banana 07.10: „nu scrie concealer până răspunde Andreea”, deși ai răspuns pe 06.10): agenții preiau ce găsesc în brief fără să reverifice `produse_incercate.md`.
4. **G n-a verificat reels/stories** și nici `ai_system_manager.md`/`knowledge/curs/*`: acoperire incompletă pe aceste zone.
5. **Complexitate:** 9 agenți + 2 pași în D = mai multe predări; fiecare predare = loc de nepotrivire (text ↔ imagine ↔ QA).

## 6. Ce NU știu / ce nu e testat
- Nicio postare reală n-a trecut prin lanțul nou **complet** (B→…→aviz) cu agenții **completați azi**. Postarea Banana (07.10) a trecut prin lanț **înainte** de completare.
- Nu am comparat output-ul vechi cu cel nou pe aceeași postare (testul în paralel n-a rulat).
- Nu pot spune dacă agenții noi sunt „mai buni” — doar ce regulă are fiecare și ce lipsea.

## 7. Recomandări (propuneri, nu aplicate)
1. Înainte de prima postare nouă: **un test pe Banana (07.10)** — F rulează noul pas 0 + noua logică pe brief și conținut existente; compar cu rapoartele vechi. Cost mic, dă prima dovadă reală.
2. **Registru comun între agenți** (haine, melodii, hook-uri folosite): A îl actualizează la fiecare brief, ca să nu se dubleze (problema de azi).
3. **G completează auditul** cu reels/stories și `ai_system_manager.md`.
4. Nu reînviem agenții vechi: roluri acoperite, reguli reintroduse; revenim doar dacă testul de la pct. 1 arată o lipsă.
