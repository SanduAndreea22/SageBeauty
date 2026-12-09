# Comparația 28: `content_agent/prompts/instagram_stories_prompt.md` față de abordarea nouă

Cerere: `delegari/cereri/2026-11-18-1130-auditor-reguli-comparatie-28-stories.md`. Criteriu (Andreea): se raportează doar ce e în CONTRADICȚIE cu abordarea nouă. Nu am modificat nicio regulă și n-am atins `outputs/`. Model de formulări: `comparatie-27-reels.md` și corecturile aplicate din `preferinte.md` r.1123–1132.

**Verdict: CONFLICTE** (3 puncte, toate minore; niciun BLOCANT: în toate câștigă abordarea nouă sau o decizie datată a ei, fără conflict între două reguli la fel de noi). Verificare completă pentru fișierul 28 față de referință; limitările sunt la «Evidența citirii».

Aliniat deja: Stories doar în plan (propuse de director) sau la cererea ei, dintr-un conținut deja generat (r.14, 17, 25–41, 78; `preferinte.md` r.849–850, r.901); «Beauty Stories» nu apare ca cerere de Stories; fără «Andreea nu face poze» / «mereu prompt» (grep); fără hashtag-uri (Stories); fără «răspuns într-un cuvânt», fără E7/N2/A4, fără Valori/Culise/Ziua 3/Obiecții/Diagnostic/Funcția de încredere/pilon (grep); rubrica în log = aceeași ca a sursei (r.109, `preferinte.md` r.937); fundal 9:16 fără text în imagine, textul și sticker-ul în Instagram (r.64–67; `unelte.md` r.19); nerepetarea pe tipul de sticker, nu pe «categorie» (r.22–23, 74).

## Contradicții (referința câștigă; fișierul se corectează)

**1. Fișa de surse fără RUBRICA (punctul e)**
- Fișier: r.5: «scrii la începutul fișierului „Fișa de surse” (TIP / SURSE FOLOSITE cu rol / SURSE EXCLUSE)».
- Câștigă: `abordare-noua/00` r.7 și r.9 (rubrica = serie editorială, cu numele exacte; axă separată de tip și format); `preferinte.md` r.949 (rubrica fără brief: propusă de executant în Fișa de surse), r.1123, r.1126, r.1129, r.1132 (aceeași corectură la 24–27); locul unic `content_agent/CLAUDE.md`, «Selecția informațiilor după tipul de conținut» (TIP / SURSE FOLOSITE / SURSE EXCLUSE / RUBRICA).
- Corectură (r.5): «… (TIP / SURSE FOLOSITE cu rol / SURSE EXCLUSE / RUBRICA: aceeași ca a conținutului sursă; vezi r.109)». La Stories rubrica nu se alege din nou: o moștenește de la sursă, cum spune deja fișierul la r.109.

**2. «O singură acțiune» necondiționată în structură (punctul d) — minoră**
- Fișier: r.10: «structura hook → valoare → re-hook → payoff → o singură acțiune».
- Câștigă: `preferinte.md` r.719 și r.844 (14.11: locul întrebării îl alege directorul, poate fi «nicăieri»), r.1012 și r.1093 (întrebarea: alegere simplă sau părere/experiență, locul la brief); aceeași corectură aplicată la 24, 26, 27 (r.1123, r.1129, r.1132); `abordare-noua/01` r.56 și r.52 (Story-uri interactive, «CTA-uri care invită la opinii și experiențe»: sticker-ul interactiv din frame 1 rămâne permis).
- Corectură (r.10): «… → payoff → încheiere firească; un pas de urmat (sticker-ul din frame 1) doar dacă brief-ul îl pune».
- Notă: r.13–14 («CTA = un pas simplu», «o alegere») NU contrazic, sunt în spiritul `abordare-noua/01` §8–9. Dacă pentru Stories sticker-ul interactiv e mereu cerut, decide ea (grupa decizii).

**3. Lumina fundalului fără rubrică (punctul g) — minoră**
- Fișier: r.64–66: «cu un element vizual real (piele de aproape, produs pe blat, textura, mana care aplica … nu fundal gol), lumina naturala (temperatura dupa idee)».
- Câștigă: `abordare-noua/03` r.5–12 (direcție vizuală pe rubrici: cinematic la Beauty Stories, fundal curat și produs clar la The Honest Verdict, contrast la Beauty Face-Off, text puțin la The Beauty Club); `preferinte.md` r.1020 (17.11: lumina, atmosfera și culoarea după rubrică și paletă, implicit lumină naturală), r.1123 (carusel r.88–89), r.1126 (photo), r.1129 (post r.59); `preferinte.md` r.817 (paleta flexibilă, după idee).
- Corectură (r.64–66): «… lumina după rubrica conținutului sursă și brief (`abordare-noua/03`), implicit naturală (temperatura după idee) …». «nu fundal gol» poate rămâne ca regulă de spațiu pentru text/sticker, dar la rubricile cu «fundal curat» (The Honest Verdict) elementul real = produsul clar, nu textură obligatorie; formularea exactă o alege ea.

## Ce lipsește sau n-are acoperire în cuvintele ei (propus pentru decizie; nu contradicții)
- r.110 «Itemul Stories din plan se marcheaza „facut” ca orice item»: planul e pe pauză, în `plan_continut.md` e doar ghidul (`preferinte.md` r.1036). Ca la 27: «… doar dacă există plan activ». Decide ea.
- r.45 «2-3 frame-uri (nu mai mult)»: ea a scos numărul fix la slide-urile caruselului (`preferinte.md` r.718, r.720), nu la Stories; `unelte.md` r.19 și `CLAUDE.md` spun și ele 2–3. Neacoperit, nu contradicție. Decide ea dacă se ține.
- Fundalul generat: fișierul nu spune nimic despre produse reale cu poza lor de referință (`reguli_imagini.md` §5b, la orice tip), despre poza lipsă a unui produs, despre fața ei dacă apare (`abordare-noua/04` r.12–13) și despre registrul de haine (`preferinte.md` r.1030, imagini cu fața ei îmbrăcată). Liniile de trimitere se judecă la `agent-stories.md` (fișierul 34).
- r.12–13 («Story picant», «dovadă cu context», «problemă recognoscibilă») și r.9–15 vin din `knowledge/curs/notite.md`, lăsat neatins de ea (`preferinte.md` r.1045). «Dovada» a rămas (15.11, pe tipuri) și Stories nu adaugă fapte (r.40–41), deci fără conflict.
- r.17 (Stories nu livrează varianta TikTok): TikTok rămâne platformă (`preferinte.md` r.853, r.889), dar Stories sunt doar Instagram; nu e contradicție.

## Puncte verificate fără contradicție
- (a) Stories doar în plan sau la cererea explicită, din conținut existent: r.14, 17, 25–41, 78 (`REGULI-COMUNE.md` §2; `preferinte.md` r.850). «Beauty Stories» nu e cerere de Stories (`content_agent/CLAUDE.md`, «Rutare»; fișierul nu o confundă).
- (b) «Andreea nu face poze» / «mereu prompt»: nu apar (grep). Fundalul = distribuirea postării sau prompt de imagine (r.63–64), compatibil cu `identitate_vizuala.md`/`reguli_imagini.md` §1.
- (c) Hashtag-uri: niciunul în fișier (la Stories de regulă fără).
- (d) Hook: r.53 trimite la `tone_of_voice.md` (hook 1–2 propoziții, fără număr de cuvinte în fișier); fără «răspuns într-un cuvânt» (grep).
- (f) «Rolul agentului»: nu există în fișier (nu se aplică). Trimiteri vechi: nu apar E7, N2, A4 (grep); fișierele citate există (`knowledge/curs/notite.md`, `tone_of_voice.md`, `identitate_vizuala.md`, `verificare.md`).
- (h) Reguli și câmpuri șterse la 17.11: nu apar (grep).
- (i) «Categoria/unghiul»: nu apare; r.22–23 și r.74 sunt despre tipul de sticker; r.109 «aceeași rubrică ca sursa» aliniat.
- (k) Fundal 9:16 fără text în imagine: r.64–67 aliniat cu `unelte.md` r.19.
- (l) Marcarea în plan: vezi «lipsește», punctul 1.

## Evidența citirii
**Integral:** `prompts/instagram_stories_prompt.md` (r.1–117); `GRESELI-CARE-NU-SE-REPETA.md` (r.1–30); `abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`; `REGULI-COMUNE.md` (r.1–45); cererea (r.1–15); `audit/comparatie-27-reels.md` (model); `content_agent/CLAUDE.md` (din contextul sesiunii, integral).
**Parțial:** `context/preferinte.md` r.700–1135 (de la intrarea din 13.11 la r.700, înainte de prima din 14.11 de la r.708, până la sfârșitul fișierului; fără goluri); r.1–699 necitite (mai vechi de 14.11), în afară de r.1–3. `unelte.md`: doar rândurile cu «Stories» (grep: r.19, r.25). `tone_of_voice.md`: doar rândurile găsite prin grep (r.33, 39, 52, 79, 96; r.39 și r.79 «Omitted long matching line», necitite pe larg). `audit/lista-comparatie-abordare-noua.md`: doar rândurile 36 și 42 (grep).
**Necitite:** `reguli_imagini.md`, `identitate_vizuala.md`, `verificare.md`, `orchestrator.md`, profilul strategic, `.claude/agents/` (inclusiv `agent-stories.md`), restul `prompts/`, `knowledge/curs/notite.md` (doar verificat că există): cererea limitează domeniul la fișierul 28 față de abordarea nouă. NEVERIFICAT: dacă `agent-stories.md` repetă aceleași formulări (Fișa fără RUBRICA, «o singură acțiune», lumina); citatele din `tone_of_voice.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `verificare.md` vin din `preferinte.md` și din rapoartele 24–27, nu din citire directă. Nu am citit `preferinte.md` r.4–699 (decizii mai vechi de 14.11, deci nu pot suprascrie abordarea nouă).

## Grupe de constatări
- **Confirmate direct în sursă:** 1, 2, 3 (citate verificate în fișier și în referință).
- **Neconfirmate:** că `agent-stories.md` repetă aceleași formulări; textul exact din `tone_of_voice.md`, `reguli_imagini.md`, `identitate_vizuala.md` (necitite direct).
- **Ipoteze:** 2 (că «o singură acțiune» e o rămășiță a structurii generale din curs și nu o cerință specifică Stories); 3 (că «lumina naturală» e doar implicit, nu obligatoriu, fiind formulat fără «implicit»).
- **Decizii care îi aparțin Andreei:** dacă sticker-ul interactiv din frame 1 rămâne mereu obligatoriu; numărul de frame-uri (2–3); marcarea itemului din plan; trimiterile la poza lipsă, fața ei și registrul de haine (la `agent-stories.md`); cât din «nu fundal gol» se păstrează la rubricile cu fundal curat.

## Reguli verificate
✓ Stories doar în plan sau la cererea ei, din conținut existent · ✓ «Beauty Stories» nu e cerere de Stories · ✓ fără «Andreea nu face poze» / «mereu prompt» · ✓ fără hashtag-uri · ✓ hook fără număr de cuvinte, fără «într-un cuvânt» · ✓ fără E7/N2/A4 · ✓ fără reguli șterse la 17.11 · ✓ rubrica în log = a sursei · ✓ fără «categoria/unghiul» · ✓ fundal 9:16 fără text în imagine · ✗ Fișa de surse fără RUBRICA, r.5 (pct. 1) · ✗ «o singură acțiune», r.10 (pct. 2, minoră) · ✗ lumina fără rubrică, r.64–66 (pct. 3, minoră) · nu se aplică: «Rolul agentului», Studio, text pe imagini, «Dau note», hashtag-uri.

Scris doar în `content_agent/audit/`; nicio regulă modificată; `outputs/` neatins.
