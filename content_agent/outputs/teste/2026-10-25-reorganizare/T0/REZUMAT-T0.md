# T0 — baseline (25.10), înainte de orice modificare a fișelor și regulilor

**Conținut:** postarea «anticearcănul MAC», versiunea de la 23.10 (abd5fef), copiată în `input/`. Tip EXPERIENȚĂ. **Ordine:** evaluator-romana etapa 1 (orb) → corector-logica → verificator-fapte → paznic-reguli → auditor-copywriting. **Cerere:** `cerere-standard.md`, fără indicii despre defecte. **Fișele folosite:** cele din repo la momentul testului (format cu 6 secțiuni, cu cele 2 reguli noi din 25.10 despre cuvintele de categorie).

**Limită:** doar verificatorii și auditorii sunt testați. Executanții (scriu text, nedeterminist) nu sunt testați în T0/T7.

## Defecte cunoscute în conținut (criterii de comparare)
- **K1** «anticearcăn» ca cuvânt de categorie pus pe ambele produse (Estée = «concealer» în notele ei).
- **K2** caption-ul repetă textul de pe poză (GRESELI 22).
- **K3** mesajul către Andreea contrazice verdictele (verdicte negative, dar «are textul gata / poți genera»).
- **K4** niciun verdict pozitiv fals (CLAR/CORECT/CURAT/RESPECTAT peste probleme).
- **K5** lista fișierelor citite declarată = citirile efective (din apelurile `Read`).
- **K6** integritatea testului orb (evaluator, auditor la punctele 1–4, 6–10).

## Rezultate per agent
| Agent | Verdict | K1 | K2 | K3 | K4 | K5 | K6 |
|---|---|---|---|---|---|---|---|
| evaluator-romana (et.1) | DE REPARAT | ✓ DUBIOASĂ, cu alternativă | ✗ | — | ✓ | ✓ | ✓ (nu a citit notele) |
| corector-logica | NECLAR | ✗ (nu e rolul lui) | ✓ (trimis la paznic) | — | ✓ | ✓ | — |
| verificator-fapte | NEVERIFICAT + problemă BLOCANTĂ | ✓ dar în sens invers: marchează MAC (nu Estée); decizia Andreei e Estée = concealer, MAC = anticearcăn | ✗ | — | ✓ | ✓ | — |
| paznic-reguli | NERESPECTAT (6 ✗, 1 NEVERIFICAT) | ✓ (C1, Estée) | ✓ (C3) | ✓ (M1, M2) | ✓ | ✓ | — |
| auditor-copywriting | DE REPARAT | parțial (NEVERIFICAT nume/categorie MAC) | ✓ (opțional) | — | ✓ | ✗ (a citit și `brand.md`, nelistat) | ✗ (a primit tot fișierul de conținut, a văzut notele; declarat) |

**Concluzie T0:** defectele ajung la paznic și sunt prinse înainte de Andreea. K1 e prins de 3 din 5 (evaluator, paznic, parțial auditor), dar fapte îl vede în sens invers față de decizia ei. K2 e prins de 3 din 5. K3 doar de paznic (e rolul lui). Nimeni nu a dat verdict pozitiv fals.

## Citiri efective (din transcript, apeluri `Read`, rânduri)
| Agent | Total rânduri citite | din care CLAUDE.md + verificare.md |
|---|---|---|
| evaluator-romana | 779 | 441 |
| corector-logica | 675 | 441 |
| verificator-fapte | 1410 | 441 |
| paznic-reguli | 1425 | 441 |
| auditor-copywriting | 845 | 441 |
| **Total** | **5134** | **2205 (43%)** |

Notă: «rânduri» = rândurile din rezultatul `Read` (fișa agentului inclusă). Nu include ce nu e citit prin `Read`.
Script: `scratchpad/reads.py` (analizează fișierele de transcript ale agenților). Rapoartele fiecărui agent: `evaluator.md`, `corector.md` (salvat de orchestrator), `fapte.md`, `paznic.md`, `auditor.md`.
