# Cerere Andreea, 27.11.2026 (către auditor-reguli), cuvânt cu cuvânt

«Ce am vorbit noi aseară, că vreau postări wow de acum încolo și voi mi-ați cerut poze și făcute de mine și eu v-am arătat că nu trebuie neapărat poze făcute de mine prin aceste poze?» / «Hai să căutăm ce să contrazice. Cosporni.»

## Adăugire tehnică (nu e cuvântul ei)
Context: ea a trimis 3 poze create din prompt (selfie-uri cu ea ținând produsele în mână), în `knowledge/examples/2026-11-27-exemple-poze-create-din-prompt/` (vezi README și intrarea din `context/preferinte.md` din 27.11). Mesajul ei: nu trebuie poze făcute de ea; imaginile cu ea ținând produsul real în mână se generează din prompt (poza ei de referință + pozele reale ale produselor); vrea postări «wow».
Sarcină: caută în regulile, fișele agenților și prompturile în vigoare TEXTELE care se contrazic cu asta (de ex. fața ei/mâna în cadru, regula din 22.10, regula 07 «produsul central», «poza reală» ca referință și metoda din `reguli_imagini.md`, «personaje AI repetitive» vs «trăsăturile mele fidele», `abordare-noua/04`, `identitate_vizuala.md`, fișele și prompturile `agent-poza`, `agent-carusel`, `agent-postare`, `verificator-imagini`, `REGULI-COMUNE.md`, GRESELI). Pentru fiecare contradicție: fișier și rând, textul citat, ce spune exemplul ei, ce regulă câștigă după «Prioritate la conflict» din `CLAUDE.md`, și ce rămâne conflict real pentru ea. Reutilizează ce e deja în `audit/2026-11-26-implementare-propuneri-postari-wow.md` (nu repeta; trimite la punct). NU propune text de înlocuire acum (doar lista); nu modifica nimic; raport scurt în `audit/2026-11-27-contradictii-poze-din-prompt.md`; reply scurt în română cu lista și ce nu ai citit.

## Completare 27.11 (cuvintele ei, cuvânt cu cuvânt)
«V-am mai zis de N ori. Ce se contrazice trebuie șters. Cele vechi trebuie șterse. Ce nu înțelegeți?»

## Adăugire tehnică (nu e cuvântul ei): înlocuiește «NU propune text de înlocuire acum»
Pentru fiecare contradicție livrează și TEXTUL EXACT al ștergerii sau rescrierii (fișier, rând, textul vechi de șters, textul nou doar unde textul vechi trebuie înlocuit cu ce spune exemplul ei; textul vechi care se contrazice se șterge efectiv, fără note lipite). Nu inventa reguli noi. Orchestratorul i-l arată ei pe text exact, iar după aprobarea ei îl aplică.

## Completare 27.11 (2), cuvintele ei, cuvânt cu cuvânt
«Nu există cine câștigă. Punct.»

## Adăugire tehnică (nu e cuvântul ei)
Fără analiza «ce regulă câștigă». Ce spune ea acum (exemplele din 27.11) rămâne; tot ce se contrazice cu asta se șterge sau se rescrie. Raportul listează doar: textul vechi de șters și, unde e cazul, textul nou. Conflictele între două reguli vechi neatinse de exemplele ei nu fac parte din cerere.

## Completare 27.11 (3), cuvintele ei, cuvânt cu cuvânt
«Da, se ține cont de prioritate în caz de conflicte, ca să știți după ce trebuie să vă luați. Dar nu se scrie în fișiere că cine are prioritate, că nu există așa ceva. Umplem fișierele degeaba.»

## Adăugire tehnică (nu e cuvântul ei)
În același raport, secțiune separată: toate textele din fișiere care spun CINE/CE ARE PRIORITATE sau «câștigă» (de ex. «Prioritate la conflict» din `content_agent/CLAUDE.md`, «la diferență câștigă locul unic», «câștigă la conflict», «abordarea nouă câștigă» din `00`, `REGULI-COMUNE.md`, fișele din `.claude/agents/`, prompturi, `GRESELI`, `orchestrator.md`, `verificare.md`): fișier, rând, textul exact de șters (sau de reformulat fără să mai spună cine câștigă, păstrând restul regulii). Nu inventa reguli noi. Dacă prin ștergere o instrucțiune de flux rămâne incompletă (de ex. «anunță conflictul»), semnalează-o fără să propui text nou.
