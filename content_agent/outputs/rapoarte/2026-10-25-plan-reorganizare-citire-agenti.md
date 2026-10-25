# Plan: reducerea încărcării de citire a agenților (propunere, 25.10 — NEAPROBAT, nimic aplicat)

Pornește de la măsurătoarea din 25.10 (fișa + fișiere menționate + 267 rânduri comune = 611–1454 de rânduri pe agent) și de la cele 3 direcții ale Andreei: 1) `CLAUDE.md` nu se mai citește întreg, 2) citire selectivă din `verificare.md` după rol, 3) fișele individuale rămân. Documentele comune rămân separate (varianta 4, amânată).

## 1. Fișiere create / modificate / eliminate

**Create:** niciunul (varianta recomandată). Alternativă: `content_agent/REGULI-CONTINUT.md` (extras din `CLAUDE.md` rândurile 45–72, ~28 rânduri lungi).
- **De ce nu recomand mutarea acum:** 16 fișiere trimit la «CLAUDE.md, Reguli de conținut» sau la «Selecția informațiilor» (`GRESELI-CARE-NU-SE-REPETA.md`, `verificare.md`, 6 prompturi din `prompts/`, `director_marketing.md`, `reguli_imagini.md`, `identitate_vizuala.md`, profilul strategic, fișele agenților). O mutare cere reparat toate trimiterile și deschide risc de reguli pierdute sau trimiteri rupte. Se poate face într-un al doilea pas, cu `auditor-reguli`, dacă primul pas nu ajunge.

**Modificate (15 fișe din `.claude/agents/`):**
- Linia de intrare: în loc de «`CLAUDE.md` integral», «`CLAUDE.md`, doar secțiunea „Reguli de conținut” (rândurile 45–72)» pentru agenții de conținut; `CLAUDE.md` integral doar la `director-marketing` (parțial), `auditor-reguli`.
- În secțiunea 4 (Intrările și ieșirile): lista exactă a fișierelor de citit (de bază, max. 5–6) și lista «de consultat doar la nevoie», cu secțiunile din `verificare.md` pe rol.

**Eliminate:** niciunul. `verificare.md`, `CLAUDE.md`, prompturile rămân neatinse.

## 2. Reguli mutate și noua lor locație
Nicio regulă nu se mută în varianta recomandată; se schimbă doar CE secțiune citește fiecare agent. Regulile din `CLAUDE.md` care nu sunt «Reguli de conținut» (Rutare, ACTION framework, Feedback, Protocol de modificare a regulilor, Loc unic, Structura proiectului, Roadmap) rămân acolo, citite doar de `auditor-reguli`, `director-marketing` (Rutare, Loc unic) și orchestrator.

## 3. Ce citește fiecare agent după reorganizare
Comune tuturor: `GRESELI-CARE-NU-SE-REPETA.md` (30) + `REGULI-COMUNE.md` (23). `CLAUDE.md` / «Reguli de conținut» = rândurile 45–72 (notat CC).

| Agent | Fișiere de bază (integral) | Doar secțiunile / la nevoie |
|---|---|---|
| agent-postare | comune, CC, `instagram_post_prompt.md`, `tone_of_voice.md`, `limba_romana_beauty.md` | `instagram_photo_prompt.md` (la promptul de poză), `reguli_imagini.md`, `verificare.md` §0, 1, 2, 4, 5b, 5b-IG; `knowledge/` după tipul conținutului |
| agent-carusel | comune, CC, `instagram_carousel_prompt.md`, `limba_romana_beauty.md`, `tone_of_voice.md` | `verificare.md` §0–3b, `reguli_imagini.md`, `identitate_vizuala.md`; `knowledge/` după tip |
| agent-poza | comune, CC, `instagram_photo_prompt.md`, `reguli_imagini.md` | `verificare.md` §4, `identitate_vizuala.md`, `haine_folosite.md` |
| agent-reels | comune, CC, `instagram_reels_prompt.md`, `tone_of_voice.md` | `verificare.md` §5 |
| agent-stories | comune, CC, `instagram_stories_prompt.md`, `tone_of_voice.md` | `verificare.md` §5 |
| director-marketing | comune, CC, `director_marketing.md`, `content_strategy.md`, profilul strategic | `CLAUDE.md` «Rutare» și «Loc unic»; `outputs/log.md`, `plan_continut.md`, rapoarte; `preferinte.md` doar când caută o decizie |
| evaluator-romana (orb, etapa 1) | comune, `limba_romana_beauty.md` | `tone_of_voice.md`; la etapa 2 + CC și Fișa de surse |
| corector-logica | comune, CC, `limba_romana_beauty.md` (4c) | `verificare.md` §0, §2 (logica), §3 la carusele |
| verificator-fapte | comune, CC, `verificare.md` §0–1 | `knowledge/produse_incercate.md` (rânduri țintite + nume/categorii), `research` |
| verificator | comune, CC, `tone_of_voice.md` | `verificare.md` doar §0, §1, §2 + secțiunea tipului (§3 / §4 / §5) + §5b + §6 |
| verificator-imagini | comune, `reguli_imagini.md` | `verificare.md` §4 și «Imagini generate»; pozele reale |
| paznic-reguli | comune, CC | `verificare.md` §0–2, §5b, §6; `limba_romana_beauty.md` «Cuvinte de evitat»; `tone_of_voice.md` «Caption IG»; `knowledge/produse_incercate.md` la EXPERIENȚĂ/MIXT |
| auditor-copywriting | comune, `verificare.md` §3b (cele 11 puncte), `limba_romana_beauty.md` (4b, 4c, «Cuvinte de evitat»), `tone_of_voice.md` | CC doar «Selecția informațiilor» pentru Pasul 0 |
| auditor-reguli | comune, `CLAUDE.md` integral, `orchestrator.md`, fișierele lotului | `verificare.md` antet |
| research | comune, CC | brief-ul directorului; `director_marketing.md` doar ce privește research |

Estimare de reducere: `CLAUDE.md` 214 → 28 rânduri la 13 din 15 agenți (−186 fiecare); `verificare.md` 225 → 40–90 rânduri la verificatori (−135…−185). Verificatorul de top coboară de la ~1454 la ~1000 de rânduri-lungi, iar executanții cu ~190.

## 4. Verificarea înainte și după (propusă)
1. **Înainte:** pentru fiecare regulă din `CLAUDE.md` rândurile 3–72 se notează ce agenți o aplică; se verifică, cu `grep`, trimiterile la «CLAUDE.md» din cele 15 fișe și din prompturi (care citesc acum tot fișierul și vor citi doar secțiunea).
2. **După:** `auditor-reguli` rulează pe lot (cele 15 fișe + fișierele atinse): caută reguli obligatorii care nu mai ajung la niciun agent, trimiteri rupte, contradicții.
3. **Test de suficiență:** pentru fiecare agent, lista regulilor obligatorii din «Regulile specifice» e comparată cu lista celor din secțiunile pe care le va citi.
4. **Măsurare după:** numărul de rânduri de citit pe agent și, în următoarele 3 postări, câte NERESPECTAT dă paznicul (să nu crească).

## 5. Ordine de implementare propusă
1. Planul (acesta), aprobat de Andreea.
2. Pasul 1: modificarea liniei de intrare și a secțiunii 4 în cele 15 fișe, cu listele de mai sus. Fără alte fișiere atinse.
3. Verificare: `auditor-reguli` pe lot.
4. Dacă încă e prea mult: Pasul 2 (extragerea `REGULI-CONTINUT.md`) cu reparat trimiterile.

## 6. Decizii deschise pentru Andreea (nerezolvate de agenți)
Vezi lista din mesajul de 25.10: 11 vs 5 puncte la audit, definiția «curat» la auditor, titluri-etichetă, `preferinte.md` la auditor-reguli, cine scrie promptul de poză în pachet, linia «Termeni ai ei» în brief.
