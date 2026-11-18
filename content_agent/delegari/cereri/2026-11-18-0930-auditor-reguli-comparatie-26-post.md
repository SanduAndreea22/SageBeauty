# Cerere către auditor-reguli (18.11.2026, 09:30)

## Cererea Andreei (cuvânt cu cuvânt, din conversație)
«Tu verifici din aceste fișiere ce este in contradicție cu abordarea noua.»
«Legat de contracții acum primul fisier e aliniat cu noua abordare...daca se contrazice cu alte fisiere se contrazice cu noua abordare si le luam pe rand oricum fișierele»
«Da» (răspuns la: «Urmează fișierul 26, `prompts/instagram_post_prompt.md`. Pornesc agentul?»)

Lista (salvată): `content_agent/audit/lista-comparatie-abordare-noua.md`, fișierul nr. 26. (Numerotarea din listă: 26 = `prompts/instagram_post_prompt.md`.)

## Adăugiri tehnice ale orchestratorului (separate de cerere)
- Execuți DOAR fișierul din listă cu nr. 26 (verifică numărul în `audit/lista-comparatie-abordare-noua.md`): `content_agent/prompts/instagram_post_prompt.md`. Te oprești după el.
- Referința: `content_agent/context/abordare-noua/00–06` (integral; în special `02`, `03`, `04`) și intrările din `content_agent/context/preferinte.md` datate 14.11.2026–18.11.2026; citește TOATE rândurile acelor intrări (de la prima intrare din 14.11, rd. ~708, până la sfârșitul fișierului), fără goluri. Fișierele 1–7, 9–21, 23, 24 și 25 sunt deja aliniate: folosește ca model de formulări rapoartele și corecturile de la `prompts/instagram_carousel_prompt.md` (`audit/comparatie-24-carusel.md`) și `prompts/instagram_photo_prompt.md` (`audit/comparatie-25-photo.md`), dar referința rămâne abordarea nouă și deciziile ei.
- Puncte de verificat în mod special (copii rămase, după fișierele 24–25): (a) «Andreea nu face poze»/«mereu prompt» (r.~59) și pozele reale făcute de ea (swatch-uri) în plan, aprobate; (b) hashtag-uri «2-3»/«3-5» (max 5, libere, cu legătură cu contul); (c) «Rolul agentului» fără domeniu; (d) Fișa de surse fără RUBRICA/STUDIO; (e) trimiteri vechi (E7, N2 etc.) și «răspuns într-un cuvânt»; (f) «ten gras» (r.~92, exemplu de cuvânt-cheie; semnalat deja de agentul 24); (g) stilul/lumina (după rubrică, `03`); (h) text pe imagini în română; produse reale la orice tip; fața ei; (i) reguli șterse la 17.11 (Valori, Culise, Ziua 3, Obiecții, Funcția de încredere, pilon) și câmpurile șterse din brief (Diagnostic, Rezultatul, Îndoiala); (j) registrul de haine; (k) hook 1–2 propoziții, întrebarea, caption, «Încheierea o singură acțiune»; (l) «categoriile (libere)» / categorie în loc de rubrică; (m) orice trimitere la planul din 29.09.
- Criteriul (Andreea): raportezi doar ce e în CONTRADICȚIE cu abordarea nouă (citat din referință, fișier și rând + citat din fișier, rând + textul propus). Diferențele dintre fișiere fără legătură cu abordarea nouă nu se raportează acum. Ce lipsește sau n-are acoperire în cuvintele ei (propus pentru ștergere), separat, scurt.
- Raport: `content_agent/audit/comparatie-26-post.md`, scurt; nu modifici nicio regulă, nu atingi `outputs/`. Rezumat final de max. 10 rânduri (câte contradicții, ce n-ai putut verifica).
