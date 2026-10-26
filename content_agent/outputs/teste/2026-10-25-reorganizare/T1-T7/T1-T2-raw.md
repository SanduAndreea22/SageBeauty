# T1 — accesibilitatea regulilor (verificare mecanică, statică)

Agenți verificați: 15. Reguli/fișiere verificate: 13 fișiere de rol + secțiuni verificare.md + rapoarte precedente + linia de intrare + Write.

## Eșecuri T1 (1):
- auditor-copywriting: lipsesc secțiunile verificare.md ['3b']

## Avertismente (diferențe față de matrice, neblocante) (1):
- director-marketing: secțiuni verificare.md în plus față de matrice ['2']

# T2 — fișiere numite în fișă/prompt și absente de pe lista de citit

- director-marketing: «produse_incercate.md» apare de 3 ori în fișă/prompt, dar nu e pe lista de citit
- director-marketing: «despre_mine.md» apare de 3 ori în fișă/prompt, dar nu e pe lista de citit

# T3 — diff limitat (rulat 26.10)
`git diff --name-only HEAD~1 HEAD` = exact cele 26 de fișiere aprobate (15 fișe, `CLAUDE.md` rădăcină, `content_agent/CLAUDE.md`, `REGULI-COMUNE.md`, `orchestrator.md`, `prompts/README.md`, `director_marketing.md`, 5 prompturi). `verificare.md`, `GRESELI-CARE-NU-SE-REPETA.md` și rapoartele T0: neatinse. **T3 REUȘIT.**

# T4 — titluri citate (rulat 26.10)
97 de titluri de secțiune citate în listele de citit, fiecare găsit o singură dată în fișierul-sursă (verificare.md, CLAUDE.md, orchestrator.md, limba_romana_beauty.md, tone_of_voice.md). Titlul «Cuvinte ale Andreei» apare de 2 ori ca prefix; fișele folosesc titlul complet «(adăugat 22.10)», deci referința e unică. **T4 REUȘIT.**

# Nota T1
Eșecul raportat pentru `auditor-copywriting` («lipsesc secțiunile verificare.md ['3b']») este un artefact al scriptului: fișa citează «### Audit de copywriting pentru carusele» din «## 3b», fără punct după 3b, iar expresia regulată cerea «3b.». Verificat manual: secțiunea e pe listă. Nu e eșec real, dar îl notez ca limită a scriptului, nu îl ascund.
