# Planul de îmbunătățire a proiectului SageBeauty (ordine de execuție propusă)

> **Salvat 24.11.2026, la cererea Andreei** («Salvează 5. Planul de îmbunătățire»). Sursa: `audit/arhiva/2026-11-24-analiza-proiect-imbunatatiri.md`, §5 (`auditor-reguli`). **E o propunere, nu o comandă de execuție:** nimic din el nu se implementează fără aprobarea ei, iar fiecare modificare de regulă trece prin protocolul din `CLAUDE.md` (text exact, aprobare, aplicare). Deciziile D1–D8 sunt în raportul sursă, §6.
>
> **Stare:** Faza 1, punctul A1 pornit la cererea ei (24.11: «Hai sa începem o luam cu A1 ?»): `auditor-reguli` pregătește textele exacte (`audit/arhiva/2026-11-24-a1-texte-exacte-lot.md`). Restul fazelor: neîncepute.

| Faza | Ce intră | De la ea | Se aplică prin |
|---|---|---|---|
| 0 (fără modificări) | Ea răspunde la deciziile din §6 (D1–D8). Nimic nu se implementează înainte. | D1–D8 | — |
| 1 (cost mic, impact mare) | A1 (lot de închidere a restanței, inclusiv K1–K9), A5 (poartă la pornirea agenților), B7 (cine salvează raportul), A2 (registru de decizii) | aprobarea textelor exacte | protocol, apoi eu rulez pe lot (pasul 5) |
| 2 (unelte) | A3 (control mecanic scriptat), B5 (lint de reguli), apoi A4 (format cu blocuri) și B2 (fișierul «ACUM») | aprobarea unui folder `scripts/` și a formatului | `unelte.md` + `orchestrator.md`, apoi test pe un item |
| 3 (organizare) | B1 (panou de stare), B3 (registru de produse), A6 (dubluri fișă↔prompt), B4 (ghid vizual), B6 (arhivare `audit/`) | aprobare pe fișier (mutări), decizii vizuale | protocol + aprobare explicită pe fișier |
| 4 (explorare) | C1, C2, C3, C4 | fiecare separat | test pe un singur item înainte de generalizare |
