# Comparația 27: `content_agent/prompts/instagram_reels_prompt.md` față de abordarea nouă

Cerere: `delegari/cereri/2026-11-18-1030-auditor-reguli-comparatie-27-reels.md`. Criteriu (Andreea): se raportează doar ce e în CONTRADICȚIE cu abordarea nouă. Nu am modificat nicio regulă și n-am atins `outputs/`. Model de formulări: `comparatie-24-carusel.md`, `comparatie-25-photo.md`, `comparatie-26-post.md`.

**Verdict: CONFLICTE** (5 puncte, niciun BLOCANT: în toate câștigă abordarea nouă sau o decizie datată a ei, fără conflict între două reguli la fel de noi). Verificare completă pentru fișierul 27 față de referință; limitările sunt la «Evidența citirii».

Aliniat deja (a, b, c, d): colaj ChatGPT 5×3 + video Gemini/CapCut ~10 s 9:16, fără filmare, fără avatar și fără voce generată (r.24, 39–49: `preferinte.md` r.793, r.883); Reels doar propuse de director sau la cererea ei (r.31); fără «Andreea nu face poze» / «mereu prompt» (grep); hashtag-uri max 5, libere, cu legătură cu contul (r.76; `preferinte.md` r.943, r.1012, r.1018).

## Contradicții (referința câștigă; fișierul se corectează)

**1. Fața ei obligatorie în fiecare reel (punctul h)**
- Fișier: r.39: «cu poza reala a produsului si poza ei de fata ca referinte»; r.47: «Fata: poza ei de referinta + blocul de fidelitate…»; r.60–61: «atasezi poza produsului si poza ta de fata»; r.71: «CONSISTENTA: [acelasi produs, aceeasi fata]»; r.78: «fata ei» în lista după grilă.
- Câștigă: `abordare-noua/04` r.12–13 («Trăsăturile mele rămân fidele și constante. Compozițiile, unghiurile, machiajul, expresiile și scenele pot varia, iar unele postări pot fi exclusiv despre produs»); `abordare-noua/01` r.44 (Reels: «produsul, textura, aplicarea sau rezultatul»); `preferinte.md` r.804 (14.11, J1–J3).
- Corectură: r.39 «… cu poza reală a produsului și, când scena o cere, poza ei de față ca referință»; r.47 «Față (când apare în reel): …»; r.60–61 «atașezi poza produsului și, dacă reelul are fața ta, poza ta de față»; r.71 «CONSISTENȚA: [același produs; aceeași față, dacă apare]»; r.78 «fața ei (dacă apare)». Un reel doar cu produsul/textura rămâne permis.

**2. Fișa de surse fără RUBRICA (punctul f)**
- Fișier: r.6: «scrii la începutul fișierului „Fișa de surse” (TIP / SURSE FOLOSITE cu rol / SURSE EXCLUSE)»; r.57: «FISA DE SURSE: TIP / SURSE FOLOSITE (cu rol) / SURSE EXCLUSE».
- Câștigă: `abordare-noua/00` r.7 și r.9 (rubrica = serie editorială, numele exacte; axă separată de tip și format); `preferinte.md` r.949 (rubrica fără brief: propusă de executant în Fișa de surse), r.1123, r.1126, r.1129 (aceeași corectură la 24, 25, 26); locul unic `content_agent/CLAUDE.md`, «Selecția informațiilor după tipul de conținut» (TIP / SURSE FOLOSITE / SURSE EXCLUSE / RUBRICA). STUDIO nu se adaugă (Studio e serie de carusele, `REGULI-COMUNE.md` §6).
- Corectură: r.6 «… (TIP / SURSE FOLOSITE cu rol / SURSE EXCLUSE / RUBRICA: din brief; fără brief, propusă de tine, una din cele 5 din `abordare-noua/02`)»; r.57 «… / SURSE EXCLUSE / RUBRICA».

**3. «O singură acțiune» necondiționată la final (punctul e/k)**
- Fișier: r.11: «structura hook → valoare → re-hook → payoff → o singură acțiune».
- Câștigă: `preferinte.md` r.994 (15.11, pct. 7: finalul încheie firesc, acțiunea doar dacă o pune brief-ul), r.719 și r.844 (14.11: locul întrebării îl alege directorul, poate fi «nicăieri»), r.1123 și r.1129 (aceeași corectură la 24 și 26); `verificare.md` r.71 (după referințele din 26).
- Corectură (r.11): «… → payoff → încheiere firească; un pas de urmat doar dacă brief-ul îl pune».

**4. Nerepetarea pe «categorie», nu pe unghi (punctul k)**
- Fișier: r.18: «ca sa nu repeti categoria/unghiul, nici ideea sau sfatul din ultimele 7 postari».
- Câștigă: `preferinte.md` r.1096 (17.11: nerepetarea pe UNGHI, rubrica poate reveni; `content_agent/CLAUDE.md`), r.1129 (aceeași corectură la 26, r.23); `abordare-noua/00` r.7 (rubrica = serie recurentă).
- Corectură (r.18): «ca sa nu repeti unghiul (rubrica poate reveni), nici ideea sau sfatul din ultimele 7 postari».

**5. «Scriptul… adaptate la ritm vorbit» într-un reel fără voce (punctul a) — minoră**
- Fișier: r.20–22: «Scrii scriptul de la zero… preia vocabularul si expresiile caracteristice, adaptate la ritm vorbit».
- Câștigă: `preferinte.md` r.793 (14.11: Reels generate cu AI, fără avatar ElevenLabs), r.883 (15.11: «reels fără voiceover» în `tone_of_voice.md`); fișierul însuși, r.46 («fara voce generata»). Reelul nu are script vorbit; se scriu prompturi, caption și hashtag-uri.
- Corectură (r.20–22): «Scrii caption-ul pe baza `tone_of_voice.md` — nu ai nevoie de exemple vechi ca să suni natural. Dacă `good_posts.md` are exemple reale de-ale ei, poți prelua vocabularul și expresiile caracteristice, dar nu e o condiție.» (scos «scriptul», «ritm vorbit»).

## Ce lipsește sau n-are acoperire în cuvintele ei (propus pentru decizie; nu contradicții)
- Titlul r.1 «(Instagram)»: Reels se postează și pe TikTok (`preferinte.md` r.889, `unelte.md`); fișierul nu spune nimic despre varianta TikTok a caption-ului (1–2 propoziții, `tone_of_voice.md`). Lipsă.
- Muzica/melodia propusă marcată `[DE APROBAT]`: câmpul AUDIO (r.73) nu spune ce intră (fără voce generată; sunet/muzică). Lipsă, fără contradicție; decide ea ce vrea la AUDIO.
- Poza lipsă a unui produs real din lista ei (`reguli_imagini.md` §5b) și registrul de haine (`haine_folosite.md`, de aplicat oricărei imagini cu fața ei îmbrăcată, inclusiv reels, `preferinte.md` r.1030): neapărute în fișier (r.60 doar «atasezi poza produsului»). Lipsă, nu contradicție; liniile de trimitere se judecă la `agent-reels.md`.
- r.95 «marcheaza itemul … "facut" acolo» din `plan_continut.md`: acum doar ghidul de pauză + planuri draft (`preferinte.md` r.1036); neconfirmat dacă mai e un plan activ de marcat. Decide ea.
- Etichetele «K1, 2026-10-13» (r.52) și «A8, 2026-10-13» (r.102): decizii datate din r.1–699 de `preferinte.md`, necitite; nu sunt reguli șterse. NEVERIFICAT dacă au referent.

## Puncte verificate fără contradicție
- (d) Hook: r.45 «primele 2 secunde» (fără număr de cuvinte); r.75 «incepe cu hook»; fără întrebare obligatorie și fără «răspuns într-un cuvânt» (grep).
- (f) «Rolul agentului»: r.50 are domeniul («doar la EXPERIENTA/MIXT»). STUDIO nu se aplică.
- (g) Trimiteri vechi: nu apar E7, N2, A4, «într-un cuvânt» (grep). Fișierele citate (modelele r.4, `knowledge/curs/notite.md`) există.
- (h) Text pe imagini: colajul e «fara text pe cadre»; produse reale la orice tip (r.47); stil vizual liber în Prompt B (r.70), fără lumină/paletă fixă.
- (i) Valori, Culise, Ziua 3, Obiecții, Funcția de încredere, pilon, Diagnostic, Rezultatul, Îndoiala: nu apar (grep).
- (l) Platforme: fără Threads/Story/Canva/comentariu fixat (grep). Pauza planului (r.30, r.100) și rubrica în log (r.95): aliniate (`preferinte.md` r.874, r.937).

## Evidența citirii
**Integral:** `prompts/instagram_reels_prompt.md` (r.1–102); `GRESELI-CARE-NU-SE-REPETA.md` (r.1–30); `abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`; `REGULI-COMUNE.md` (r.1–45); cererea (r.1–15); `audit/comparatie-26-post.md`, `comparatie-25-photo.md` (model); `content_agent/CLAUDE.md` (din contextul sesiunii).
**Parțial:** `context/preferinte.md` r.700–1129 (de la intrarea din 13.11 la r.700, înainte de prima din 14.11 de la r.708, până la sfârșitul fișierului; fără goluri); r.1–699 necitite (mai vechi de 14.11). `comparatie-24-carusel.md`: nu l-am citit; formulările le-am luat din 25 și 26 și din `preferinte.md` r.1123.
**Necitite:** `tone_of_voice.md`, `reguli_imagini.md`, `identitate_vizuala.md`, `verificare.md`, `unelte.md`, `orchestrator.md`, profilul strategic, `.claude/agents/` (inclusiv `agent-reels.md`), restul `prompts/`, `audit/lista-comparatie-abordare-noua.md`: cererea limitează domeniul la fișierul 27 față de abordarea nouă. NEVERIFICAT: dacă `agent-reels.md` conține aceleași copii (față obligatorie, «ritm vorbit», categoria/unghiul); citatele din `tone_of_voice.md`, `verificare.md`, `unelte.md` vin din `preferinte.md` și din rapoartele 25–26, nu din citire directă.

## Grupe de constatări
- **Confirmate direct în sursă:** 1, 2, 3, 4, 5 (citate verificate în fișier și în referință).
- **Neconfirmate:** referentul etichetelor K1/A8; că `agent-reels.md` repetă aceleași formulări; textul exact din `tone_of_voice.md` (nu citit direct).
- **Ipoteze:** 1 (că «poza ei de față» în fiecare reel e o obligație și nu doar un exemplu; textul spune «cu … poza ei de fata ca referinte», fără condiție); 5 (că «ritm vorbit» e rămășiță a avatarului).
- **Decizii care îi aparțin Andreei:** TikTok în fișier, câmpul AUDIO/muzică, marcarea itemului din `plan_continut.md`, trimiterile la poza lipsă și la registrul de haine.

## Reguli verificate
✓ colaj + video AI fără filmare/avatar/voce · ✓ Reels doar în plan sau la cererea ei · ✓ fără «mereu prompt» · ✓ hashtag-uri max 5, libere · ✓ hook fără număr de cuvinte, fără întrebare obligatorie · ✓ rolul agentului cu domeniu · ✓ fără E7/N2/A4/«într-un cuvânt» · ✓ fără reguli șterse la 17.11 · ✓ platforme (fără Threads/Story/Canva) · ✓ pauza planului · ✓ rubrica în log · ✗ față obligatorie, r.39/47/60/71/78 (pct. 1) · ✗ Fișa de surse r.6, r.57 (pct. 2) · ✗ «o singură acțiune» r.11 (pct. 3) · ✗ «categoria/unghiul» r.18 (pct. 4) · ✗ «scriptul/ritm vorbit» r.20–22 (pct. 5, minoră) · nu se aplică: Studio, text pe imagini (colaj fără text), «Dau note».

Scris doar în `content_agent/audit/`; nicio regulă modificată; `outputs/` neatins.
