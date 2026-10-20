# Audit PE LOT — regula „verificare ca editor nativ” (Andreea, 15.10.2026)

Rezultat: **CONFLICTE** (5 probleme mici/medii; niciun conflict dur între două reguli ale Andreei; 0 trimiteri rupte). Nimic modificat de mine.

Lot: `content_agent/context/limba_romana_beauty.md` (secțiunea nouă, r.8–14), `.claude/agents/evaluator-romana.md` (r.3, r.26), `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (regula 13, r.19), `content_agent/context/preferinte.md` (ultima intrare, r.361).

## Probleme

### 1. Regula 5 (texte de pe site) — statut neclar și sferă prea îngustă (MEDIU; de confirmat de Andreea)
- `limba_romana_beauty.md:14`: „Dacă textul e **citat nemodificat de pe site-ul ei** (capturi), nu se rescrie în imagine: formulările nefirești se semnalează și decide ea…”
- `preferinte.md:361`: „Completare a orchestratorului: textele citate nemodificat de pe site-ul ei nu se rescriu în imagine…” — adică punctul 5 vine de la orchestrator, nu din cuvintele Andreei, dar secțiunea poartă antetul „(Andreea, 2026-10-15)” (`limba_romana_beauty.md:8`). Statut: neaprobat explicit (verif. pct. 7 din fișa mea).
- Sferă: „(capturi)” acoperă doar capturile. Dar `knowledge/despre_mine.md:48`: „Se pot cita in postari (sunt cuvintele ei, publice pe site)”, iar `plan_continut.md:15` (Jo 15.10) citează text din `despre_mine.md` („Mi-am făcut propriul jurnal de beauty. Nu iau bani ca să spun că-mi place.”) și îl numește „textele confirmate de tine pe 29.09, «se pot cita»”. Un text citat scris direct pe slide (nu captură) nu e clar dacă intră sub punctul 5 sau sub punctul 1 („nu păstrezi o formulare doar pentru că e inteligibilă”, r.10).
- Câștigă: Andreea acum (15.10) › restul, dar ea nu a spus nimic despre textele de pe site, deci nu pot decide eu între „rescrie” și „păstrează cuvintele ei confirmate”. Orchestratorul i-o spune în același mesaj.
- Corectură propusă: (a) orchestratorul îi cere confirmarea punctului 5 și notează în `preferinte.md`; (b) în `limba_romana_beauty.md:14`: „(capturi sau fraze preluate din `despre_mine.md` / de pe Glow Diary, «se pot cita»)”.

### 2. Evaluatorul orb nu poate aplica regula 5 (REGULĂ IMPOSIBILĂ / lipsă de mecanism, MEDIU)
- `evaluator-romana.md:13`: „Primesti DOAR textele de verificat… nu citesti notele sursa sau `knowledge/`”; r.15: nu citește nici Fișa de surse. Deci nu poate ști ce text e citat de pe site, iar fișa lui nu menționează regula 5. Rezultat probabil: propune rescrieri pentru texte citate, iar orchestratorul trebuie să le recunoască singur.
- Nici `orchestrator.md` nu are rândul „textele citate de pe site se marchează și nu se rescriu”.
- Corectură propusă: orchestratorul marchează în textul dat evaluatorului fragmentele citate (ex. `[CITAT SITE]`), iar `evaluator-romana.md` (r.26) primește o propoziție: „fragmentele `[CITAT SITE]` nu se rescriu; dacă nu sună firesc, le semnalezi separat”. Loc: `evaluator-romana.md` + `orchestrator.md` (secțiunea „Fluxul simplu”).

### 3. Caption-uri deja aprobate și „reverifici draft-urile” vs regula nouă (MEDIU)
- `limba_romana_beauty.md:8`: se aplică „textelor de pe poze și caption-urilor”, fără excepție.
- `tone_of_voice.md:40`: „Caption-urile deja aprobate raman neschimbate.”; `verificare.md:55`: „Caption-urile deja aprobate pentru 02.10, 03.10 și 05.10 rămân neschimbate”; `preferinte.md:154`: „«astea le lăsăm așa că sunt deja aprobate»”.
- `verificare.md:145`: „Cand se schimba o regula… treci prin aceasta lista toate randurile din log cu Status draft si repara-le” — adică draft-urile (inclusiv cele cu formulări aprobate explicit, ex. `preferinte.md:111`, :113, :129) ar trebui rescrise.
- Câștigă (A13, `CLAUDE.md:55`): decizia recentă a Andreei se aplică peste textele mai vechi, dar „nu bate o decizie și mai nouă”; aici nu e mai nouă, e doar mai generală, iar aprobările vechi sunt pe texte anume. Conflict real de domeniu, neprecizat de ea.
- Corectură propusă: o propoziție de sferă în `limba_romana_beauty.md:8`: „Se aplică textelor noi și draft-urilor; textele și caption-urile deja aprobate explicit de Andreea (vezi `tone_of_voice.md`, «Caption IG») nu se rescriu, doar se semnalează”. Necesită acordul ei.

### 4. „Nu explici” vs „spui de ce” + „nu adaugi nimic despre ea” vs „dezvolți” (MIC, formulări)
- `GRESELI…:19`: „nu explici interpretări, rescrii” și `limba_romana_beauty.md:6`: „Nu explici cum poate fi interpretată o propoziție”; `evaluator-romana.md:25`: „(MINIM, fara explicatii despre cum poate fi interpretata o propozitie)” — vs `limba_romana_beauty.md:11` și `evaluator-romana.md:26`: „+ un motiv scurt… de ce suna nefiresc”. Nu e contradicție strictă (motivul de nefiresc ≠ interpretare), dar cine citește repede poate înțelege opus. Câștigă regula nouă (15.10), pentru motivul scurt.
- `GRESELI…:19` („nu adaugi nimic despre ea”) și `limba_romana_beauty.md:12` („Nu adaugi experiențe, verdicte sau afirmații despre ea”) sunt mai largi decât `GRESELI…:22` (16) și `limba_romana_beauty.md:41`, care permit „concluzii care rezultă firesc” din observațiile ei. Câștigă regula 16 (locul unic al limitelor, `CLAUDE.md:61`) pentru etapa de scriere; regula nouă e valabilă doar la etapa de verificare/rescriere.
- Același loc: `evaluator-romana.md:28`: „Nu verifici gramatica sau logica” vs titlul regulii nouă „nu doar gramatical” — clar prin context (naturalețe, nu gramatică), dar merită o jumătate de propoziție.
- Corectură propusă: în `limba_romana_beauty.md:11` adaugi „(motivul nefirescului, nu o explicație a interpretărilor)”; în :12 adaugi „la verificare/rescriere, în plus față de limitele din GRESELI 16”; GRESELI 13 doar trimite, fără să repete conținutul.

### 5. Dublă formulare a aceleiași reguli în 3–4 locuri (MIC)
- Aceeași regulă e scrisă în `limba_romana_beauty.md:8–14`, `GRESELI…:19` (rezumat în paranteză), `evaluator-romana.md:26` și `preferinte.md:361`; nu apare în tabelul „Loc unic” din `CLAUDE.md:112–126`. Propun loc unic = `limba_romana_beauty.md` (secțiunea „Verificarea ca editor nativ”); GRESELI și evaluatorul doar trimit (GRESELI 13 are deja trimiterea, dar și rezumatul). Rând nou în tabelul din `CLAUDE.md`.
- Mic: `corector-logica.md:32` (punctul 8 „Romana naturala: suna a prietena… nu a traducere”) dă o a doua procedură pentru aceeași sarcină (fără motiv scurt, fără regula 5). Propun: „fluența o verifică `evaluator-romana`; aici doar diacritice” (conform GRESELI 14).

## Ce am verificat și e în regulă
- **Trimiteri:** GRESELI 13 → „Verificarea ca editor nativ” există (`limba_romana_beauty.md:8`); `evaluator-romana.md:26` → același loc, există. Nicio trimitere ruptă.
- „Nu rescrie conținutul” din alte fișe: `paznic-reguli.md:3`, `corector-logica.md:52`, `verificator.md:3` privesc rolul lor, nu evaluatorul; fără conflict. Evaluatorul „propune, nu modifică” (`evaluator-romana.md:3`, :28) este coerent cu regula (rescrierile le aplică orchestratorul).
- „Nu ghici sensul” (`limba_romana_beauty.md:20`): compatibil, regula nouă păstrează sensul (r.12) și nu cere ghicirea; dacă rescrierea ar cere alegere între două sensuri, rămâne `[SENS NECLAR]`.
- „Dezvolți, nu copiezi” (GRESELI 16): compatibil (vezi pct. 4, doar formulare).
- „Fidelitate = ideea, nu cuvintele” (`verificare.md:25`, `preferinte.md:261`): compatibil; reformulările sunt permise.
- „Păstrezi sensul și contextul” (GRESELI 15) și „Ce e deja firesc nu se schimbă” (r.13 / `evaluator-romana.md:26`): aliniate.
- `preferinte.md:361`: are dată, sursă (cuvintele ei citate) și „APROBATĂ”; excepție: punctul 5 (pct. 1 de mai sus). Dată: intrarea e 2026-10-15, iar sesiunea e 2026-10-14 (probabil data ei; neverificat).
- `instagram_carousel_prompt.md:29` trimite la `limba_romana_beauty.md` integral, deci acoperă secțiunea nouă; nu conține „păstrează formularea ei” sau „nu schimba textul”.
- `orchestrator.md`, `CLAUDE.md`: nicio regulă care interzice rescrierea textelor pe slide; `CLAUDE.md:134` descrie evaluatorul fără contradicție.

## Reguli verificate (✓ / ✗)
- Contradicții cu „nu rescrie conținutul”: ✓ (nu intră în conflict, vezi mai sus)
- „Nu schimba textele citate de pe site” / „se pot cita”: ✗ (pct. 1, 2)
- „Păstrezi formularea ei” (formulări aprobate, caption-uri aprobate): ✗ (pct. 3)
- „Nu ghici sensul”: ✓
- „Dezvolți, nu copiezi” (16): ✓ cu observație (pct. 4)
- „Nu explici interpretări” (13) vs „spui de ce”: ✓ cu observație (pct. 4)
- Dubluri: ✗ (pct. 5)
- Trimiteri rupte: ✓ (niciuna)
- Surse și statut: ✗ doar pentru punctul 5 (pct. 1)
- Reguli imposibile: ✗ (pct. 2)
- Aceeași sarcină, instrucțiuni diferite (evaluator vs corector pct. 8): ✗ mic (pct. 5)
- BLOCANT: niciun conflict dur; pct. 1 și 3 se anunță Andreei (confirmare de sferă), nu opresc singure fluxul.

## Fișiere citite integral
`GRESELI-CARE-NU-SE-REPETA.md`, `.claude/agents/auditor-reguli.md`, `content_agent/CLAUDE.md`, `content_agent/verificare.md`, `content_agent/context/limba_romana_beauty.md`, `.claude/agents/evaluator-romana.md`, `content_agent/context/preferinte.md` (r.1–362, în 3 bucăți), `content_agent/orchestrator.md`, `.claude/agents/corector-logica.md`, `.claude/agents/paznic-reguli.md`, `content_agent/prompts/instagram_carousel_prompt.md`, `content_agent/context/tone_of_voice.md`.
Citite parțial (grep/rânduri țintă): `plan_continut.md` r.13–16, `knowledge/despre_mine.md` (grep). Grep pe tot `content_agent/` (fără `outputs/`) și `.claude/agents/` după „nu rescrie/formularea ei/citat/site/nemodificat/aprobat”.
NU citite: restul fișelor din `.claude/agents/`, `profil strategic`, `reguli_imagini.md`, `identitate_vizuala.md`, `content_strategy.md`, `unelte.md`, celelalte prompturi, `knowledge/` (în afară de grep) și `outputs/` — în afara lotului cerut (caut doar contradicții cu regula nouă); pentru un audit complet (la 2 săptămâni) nu rămân acoperite. Verdictul de mai sus e valabil doar pentru acest lot.
