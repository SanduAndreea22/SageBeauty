# Cerere către auditor-reguli (18.11.2026, 00:40)

## Cererea Andreei (cuvânt cu cuvânt, din conversație)
«Da, dar înainte te rog salvează această listă si da i agentului si mai spune-i asa. Tu verifici din aceste fișiere ce este in contradicție cu abordarea noua.»
«Facem pe rand trimite mi ce trebuie auditat si comparat cu abordarea noua»
«Da, te rog» (răspuns la: «Urmează fișierul 2, `/CLAUDE.md` din rădăcină. Pornesc agentul?»)

Lista (salvată): `content_agent/audit/lista-comparatie-abordare-noua.md`, fișierul nr. 2.

## Adăugiri tehnice ale orchestratorului (separate de cerere)
- Execuți DOAR fișierul nr. 2 din listă: `/CLAUDE.md` (rădăcina repo-ului). Te oprești după el.
- Referința: `content_agent/context/abordare-noua/00–06` (citite integral) și intrările din `content_agent/context/preferinte.md` datate 14.11.2026–17.11.2026 (inclusiv cele din 17.11 de la sfârșitul fișierului). Nicio listă intermediară; compari direct.
- Ce raportezi: ce e în contradicție cu referința: citat din referință (fișier, rând) + citat din fișier (rând) + textul propus. Ce lipsește sau n-are acoperire în cuvintele ei, separat, scurt. Verifică și dacă trimiterile spre `content_agent/CLAUDE.md` sunt corecte după modificările lui de azi.
- Raport: `content_agent/audit/comparatie-02-CLAUDE-radacina.md`, scurt; nu modifici nicio regulă, nu atingi `outputs/`. Rezumat final de max. 10 rânduri (câte contradicții, ce n-ai putut verifica).
