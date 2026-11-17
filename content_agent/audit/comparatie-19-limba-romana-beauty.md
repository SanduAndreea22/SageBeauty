# Comparația 19: `context/limba_romana_beauty.md` vs abordarea nouă (18.11.2026)

Cerere: `delegari/cereri/2026-11-18-1030-auditor-reguli-comparatie-19-limba-romana-beauty.md`. Domeniu: doar fișierul 19. Nu am modificat nicio regulă și n-am atins `outputs/`.

**Verdict: CONFLICTE: 0 contradicții confirmate.** Un punct pentru decizia Andreei (exemplul cu «tenul meu gras»). Verificarea e completă pe domeniul cerut (vezi evidența).

## 1. Evidența fișierelor citite
- **Integral:** `context/limba_romana_beauty.md` (rd. 1–83); `context/abordare-noua/00`, `01`, `02`, `03`, `04`, `05`, `06`; `context/preferinte.md` rd. 700–1103 (de la 13.11 până la sfârșit; intrarea din 14.11 începe la rd. 708; fișierul are 1103 rânduri); cererea; `audit/lista-comparatie-abordare-noua.md` (doar rândul 19, găsit prin grep).
- **Parțial:** `REGULI-COMUNE.md`: doar titlurile secțiunilor (grep), ca să confirm că trimiterile §1 și §6 din fișier există. `content_agent/CLAUDE.md`: primit în context, citit integral.
- **Necitite, cu motiv:** fișa `auditor-reguli.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `REGULI-COMUNE.md` (corp), restul `context/`, `prompts/`, `.claude/agents/`: în afara domeniului cererii (Andreea: fișierul 19, atât; criteriul: contradicția cu abordarea nouă). Rândurile 1–699 din `preferinte.md` nu fac parte din referință (cerere). Copiile din `instagram_carousel_prompt.md` r.29 și `agent-carusel.md` r.40 nu le-am deschis: cererea spune doar să le semnalez.
- Limită: **NEVERIFICAT** ce spun rândurile 1–699 din `preferinte.md` despre limbă; nu se aplică criteriului (doar abordarea nouă + 14–17.11).

## 2. Constatări

### A. Confirmate direct în sursă: contradicții cu abordarea nouă
**Niciuna.** Punctele cerute:

| Punct | Rezultat |
|---|---|
| (a) «Andreea nu face poze» / «mereu prompt» | Nu apare nicio formulare în fișier (grep «poz/prompt»: doar «prompturile» la rd. 11, momentul verificării). Nicio contradicție. |
| (b) «Rolul agentului» / domeniu | Rd. 48 are domeniul (EXPERIENȚĂ, MIXT, postări personale; nu EDUCAȚIONAL; Studio → `REGULI-COMUNE.md` §6, titlul există). Aliniat cu `preferinte.md` rd. 1039. Copiile `instagram_carousel_prompt.md` r.29 și `agent-carusel.md` r.40: **semnalate, nejudecate** (cum cere cererea). |
| (c) «Cuvinte de evitat» | Rd. 82: «✗ la auditor (Partea B, regulă încălcată)»; rd. 83 la fel; aliniat cu rd. 1039. Nicio DUBIOASĂ rămasă la aceste cuvinte (rd. 82 spune explicit «fără clasificarea DUBIOASĂ» în Partea A). |
| (d) «recumpăr» / «se blenduiește» | «recumpăr» a ieșit din tabel. Mai apare o singură dată, rd. 54, în exemplul unei concluzii care NU se trage din ea («îl recumpăr pentru că se potrivește perfect…»): nu e interdicție a cuvântului, deci nu contrazice cuvântul ei din `02` (05 The Beauty Club: «ai recumpăra»). «se blenduiește»: păstrat ca cuvânt al ei (rd. 16, 40, 44, 73). Aliniat. |
| (e) Text pe imagini în română; verificare ca editor nativ | Fișierul nu spune în ce limbă e textul de pe imagini și nu cere engleza. Rd. 8–18 (editor nativ, doar textele de pe poze, o trecere, `auditor-copywriting` Partea A) nu intră în contradicție cu decizia din 17.11 (rd. 1021: text pe imagini în română). Aliniat. |
| (f) Exemplele | Rd. 27 (tabel de calcuri) se declară «exemple, nu reguli confirmate»; rd. 59 «modele de raționament, nu șabloane». Rămân exemple, ca în rd. 1039. Aliniat. |
| (g) Ton / hook / întrebare | Fișierul nu are reguli despre hook sau întrebare (grep «hook/întreb»: fără rezultate). Nu există ce să contrazică (1–2 propoziții, alegere simplă sau părere/experiență sunt în `tone_of_voice.md`, rd. 1011). |
| (h) Ten gras / deshidratat | «ten gras, dar deshidratat»: **absent**. «Pe tenul meu gras»: rd. 62–63, în exemplul 1. Vezi D, punctul 1. |
| (i) Rubrici / piloni / Culise / Valori | Nicio mențiune (grep «pilon/Culise/Valori/rubric»: zero rezultate). Nicio contradicție. |

Alte platforme/instrumente oprite (Threads, Story, Canva): zero mențiuni.

### B. Neconfirmate
- Nimic de raportat. (Nu am putut compara cu rd. 1–699 din `preferinte.md`; nu face parte din referință.)

### C. Ipoteze
- Rd. 17, punctul 4c(a) spune «fără titluri-notiță», fără să trimită la excepția din rd. 83 (Andreea, 15.11: titlurile-etichetă se acceptă). Rd. 83 acoperă excepția în același fișier, deci nu e contradicție. Dacă vrei coerență locală: adăugarea unui «(excepție: rd. 83)» la 4c(a). **Propunere opțională, nu cerută.**

### D. Decizii care îi aparțin Andreei
1. **Exemplul 1, rd. 62–63** («Pe tenul meu gras…»; «Mai natural: Pe tenul meu gras, fondul de ten nu se crapă…»). Referință: `preferinte.md` rd. 1009 (16.11): «În conținut tenul ei se numește «ten mixt (variază între uscat, gras și sensibil)»». Pe de altă parte, rd. 1018 (17.11): exemplele cu «ten gras» din `tone_of_voice.md` rămân («E ok asa exemple. Ca sunt exemple») și rd. 1039 (17.11) a păstrat exact acest exemplu 1 («model de raționament»). Fiind deja decis de ea pentru exemple, **nu îl raportez ca contradicție**. Dacă vrea totuși ca varianta «Mai natural» să nu mai spună «gras», textul propus ar fi «Pe tenul meu, fondul de ten nu se crapă…» (rd. 63; rd. 62 e citat din nota ei, rămâne).

## 3. Ce n-are acoperire în cuvintele ei (propus pentru ștergere, scurt)
Nimic care să contrazică abordarea nouă; propun ștergere doar dacă vrea ea:
- Tabelul de calcuri, rd. 27–37: declarat explicit «exemple observate de agenți, nu reguli confirmate». Fără sursă datată de la ea. Aprobat să rămână la 17.11 (rd. 1039).
Restul fișierului are sursă datată de la ea (12.10, 14.10, 17.10, 21–22.10, 15.11).

## 4. Reguli verificate
- Contradicții cu `abordare-noua/00–06`: ✓ (zero)
- Contradicții cu `preferinte.md` 14–17.11: ✓ (zero; un punct de decizie la D.1)
- Puncte (a)–(i) din cerere: ✓ toate parcurse
- Trimiteri rupte (`REGULI-COMUNE.md` §1, §6; GRESELI 5, 15, 16, 24): ✓ pentru §1 și §6 (titluri confirmate); GRESELI neverificat (în afara domeniului)
- Nu am modificat nicio regulă; nu am atins `outputs/`; am scris doar în `audit/`: ✓
- Nu se aplică: Pasul 0, ordinea de prioritate la conflict (nu există conflict), BLOCANT (niciun conflict între reguli la fel de noi).
