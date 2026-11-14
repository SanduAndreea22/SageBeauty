# Audit PE LOT — regula «X vs Y» (Andreea, 14.10.2026)

**Verdict: CONFLICTE** (regula nouă e clară și câștigă; restul textelor nu au fost aliniate). **Niciun BLOCANT:** la toate conflictele de mai jos câștigă ce a spus Andreea acum (14.10), iar `CLAUDE.md` („Prioritate la conflict”, A13) cere ca textul vechi să fie actualizat când aplici o decizie nouă. Nu am modificat nimic.

Regula nouă (rezumat): «X vs Y» între două produse numite de ea = EDUCAȚIONAL; fără părerile ei decât la cerere; produsele pot apărea pe imagini; fără conflict anunțat.
Sursa/statutul: există (Andreea 14.10, „da” la textul propus; `preferinte.md` r.391; `CLAUDE.md` r.52; profil §8 r.52). Statut OK.

## Lista conflictelor

**1. «comparație de produse ale ei» = EXPERIENȚĂ vs «X vs Y» = EDUCAȚIONAL** — `content_agent/CLAUDE.md` r.47 vs r.52
- r.47: „**EXPERIENȚĂ** (recenzie, „dau note”, **comparație de produse ale ei**, rutină, culise…)”
- r.52: „Când Andreea cere o postare «X vs Y» despre două produse… tipul e **EDUCAȚIONAL**, nu mixt”.
- Rare Beauty și YSL sunt produse ale ei, deci aceeași cerere cade în ambele tipuri. Câștigă r.52 (Andreea 14.10, mai nouă și mai specifică).
- Corectură: la r.47 „comparație de produse ale ei, cu părerile ei (fără «X vs Y» educațional, punctul 6)”. Fișier: `CLAUDE.md`.

**2. Imagini la «X vs Y»: poză de referință DA vs NU, în aceeași secțiune** — `context/reguli_imagini.md` r.45 vs r.46
- r.45: „produsele pot apărea pe imagini (metoda §2B, poza ei reală ca referință)”.
- r.46 (imediat după): „fără poză de referință de produs. Produsele ei reale (și compararea cu poza lor) doar la EXPERIENȚĂ/MIXT.”
- Excepția e scrisă înaintea regulii generale, iar regula generală nu o menționează; un agent care citește r.46 ultimul exclude produsele. Câștigă r.45 (14.10).
- Corectură: r.46 începe cu „Altfel (fără excepția de mai sus):” și „(compararea cu poza lor) doar la EXPERIENȚĂ/MIXT **și la excepția «X vs Y»**”. Fișier: `reguli_imagini.md`.

**3. «La EDUCAȚIONAL imaginile sunt generice, fără marcă, fără produsele ei» repetat în 12 locuri, fără excepție** (câștigă regula nouă; ele spun azi opusul)
- `content_agent/verificare.md` r.100: „La EDUCATIONAL imaginile arata texturi, aplicare si obiecte generice, fara marca si fara produsele ei.”
- `content_agent/context/identitate_vizuala.md` r.62: „la EDUCATIONAL imaginile arata texturi, aplicare si obiecte generice, fara marca si fara produsele ei”.
- `content_agent/prompts/instagram_carousel_prompt.md` r.97: aceeași formulare.
- `.claude/agents/verificator-imagini.md` r.8: „la EDUCATIONAL imaginile sunt generice, fara marca si fara poza de referinta… nu compari cu poze reale si nu ceri produsele ei”. Efect practic: verificatorul n-ar verifica numele/numărul produselor la «X vs Y», exact unde ChatGPT greșește scrisul (`reguli_imagini.md` §3, §5).
- Cele 8 fișe, rândul „Imagini”: `agent-stories.md` r.23, `agent-poza.md` r.23, `corector-logica.md` r.66, `verificator.md` r.23, `director-marketing.md` r.26, `agent-carusel.md` r.23, `agent-reels.md` r.22, `agent-postare.md` r.26: „La EDUCATIONAL: fara poza de produs”.
- Plus `identitate_vizuala.md` r.62: blocul „produse reale… niciun cod/text inventat pe ambalaj” se aplică „doar la EXPERIENTA/MIXT”; la «X vs Y» produsele sunt reale, deci interdicția de coduri inventate ar rămâne fără acoperire (în `verificare.md` r.97 ea e necondiționată, deci acolo e în regulă).
- Corectură propusă (un singur loc, cum cere tabelul „Loc unic”, r.123): în fiecare dintre locurile de mai sus, adaugi la final „(exceptie: «X vs Y» intre produse numite de ea, `CLAUDE.md` punctul 6)”; la `verificator-imagini.md` r.8 și r.18 «X vs Y» se verifică ca la EXPERIENȚĂ/MIXT (produs cu produs, poza reală), dar fără părerile ei.

**4. Sursele permise: «listele de ingrediente date de ea» vs «doar cunoștințe generale / [F] din research; knowledge/ nu se citește»** — `CLAUDE.md` r.52 vs mai multe
- r.52: „Faptele vin din listele de ingrediente date de ea, din descrierile paginilor (marcate «conform mărcii») și din surse cu URL de la `research`.” Listele sunt salvate în `knowledge/produse_incercate.md` (`preferinte.md` r.381–385, `idei_in_asteptare.md` r.130).
- `CLAUDE.md` r.48 (pct. 2): „cunoștințe generale acceptate sau fapte cu sursă din `research`”; r.51 (pct. 5): `produse_incercate.md` „se citesc la EXPERIENȚĂ/MIXT, nu la EDUCAȚIONAL (decât dacă brief-ul le cere)”.
- `verificare.md` r.19: „informațiile sunt cunoștințe generale acceptate sau [F] cu sursă (`research`)”.
- `GRESELI` r.23 (reg. 17): „Educațional = … notele/părerile ei NU intră”; `director_marketing.md` r.13: „EDUCAȚIONAL: nu citi notele/părerile ei, ia faptele din research”; r.114: SURSE pentru EDUCATIONAL = „tema + obiectivul + cunostinte generale / [F] din `research`”; r.116 exemplul de fapte; `research.md` r.8: „raportul tau e sursa [F] pentru continutul EDUCATIONAL”.
- `tone_of_voice.md` r.69: „Specific și Detaliu concret doar cu fapte/cifre din `research` (cu sursă), **nu din `knowledge/`**” (la «X vs Y» faptele concrete vin tocmai din `knowledge/`).
- `.claude/agents/verificator-fapte.md` r.14: citește `produse_incercate.md` „DOAR la continut de tip EXPERIENTA/MIXT”, deci nu poate verifica listele la «X vs Y»; `idei_in_asteptare.md` r.130 cere totuși „`verificator-fapte` pe liste”.
- Câștigă r.52 (Andreea 14.10). Lipsesc: (a) precizarea că listele din `knowledge/` sunt o sursă permisă la EDUCAȚIONAL, separat de notele/părerile ei din același fișier; (b) eticheta «conform mărcii» nu există în legenda [F]/[H]/[R]/[LIPSA]/[O] (`director_marketing.md` r.59, `research.md`).
- Corectură: o frază în `CLAUDE.md` pct. 5 și pct. 6 („la «X vs Y» se citesc doar listele de ingrediente și descrierile din `produse_incercate.md`, nu notele/părerile ei”); aceeași excepție în `verificator-fapte.md` r.14, `verificare.md` r.19, `director_marketing.md` r.114/116 și `tone_of_voice.md` r.69.

**5. «fără produse» în checklistul educațional** — `verificare.md` r.19
- „**Nu apar notele/părerile ei (produse, note, păreri, „eu folosesc…”)** decât dacă brief-ul le cere explicit.” La «X vs Y» produsele sunt numite și apar pe imagini, fără brief care „cere” părerile. Cuvântul „produse” din paranteză citit literal interzice regula nouă. Câștigă r.52.
- Corectură: „(produse ca experiență a ei, note, păreri…)” + excepția punctului 6. Fișier: `verificare.md`.

**6. Cerere de «conflict anunțat» vs «fără conflict anunțat»** — `CLAUDE.md` r.3 / r.56 / r.71 vs r.52
- r.3 și r.71: „ORICE conflict real se anunță Andreei”; r.52: „nu se anunță conflict de reguli”. Deoarece punctele 1–5 încă se bat între ele, un agent care urmează r.52 la literă ar tăcea despre conflicte reale; unul care urmează r.3 ar anunța exact ce ea a interzis (conflictul din `preferinte.md` r.387). Se rezolvă singur prin corecturile 1–5 (după ele nu mai există conflict real de anunțat). Până atunci: a se citi r.52 ca „nu anunți conflictul pe care l-a rezolvat ea (tip + imagini)”, nu ca „nu anunți conflicte noi”.
- Corectură: la r.52 „fără conflict anunțat *între tip și imagini* (decis de ea)”. Fișier: `CLAUDE.md`.

**7. Idei în așteptare: texte vechi rămase neactualizate** — `outputs/idei_in_asteptare.md`
- r.113–114: serie «X vs Y» între TIPURI de produs: „imagini generice, fără mărci; **dacă ea vrea comparația cu produsele ei, e alt tip (EXPERIENȚĂ/MIXT)**” — contrazice r.52 când produsele sunt numite (rămâne corect doar pentru comparația între tipuri, nu între produse numite).
- r.117: „**TIP: MIXT**” (MUP vs YSL) și r.124: „fără MUP/YSL pe imagini” — învechite; r.130 (DECIZIE 14.10: Rare Beauty vs YSL, „produsele pe imagini”) le înlocuiește, dar nu sunt marcate ca înlocuite și perechea s-a schimbat (MUP → Rare Beauty).
- Corectură: marcaj „[ÎNLOCUITĂ 14.10, vezi r.130 și `CLAUDE.md` pct. 6]” la r.117–128; la r.114 „…e alt tip, **doar** dacă produsele nu sunt numite de ea în cerere de tip «X vs Y»” sau „vezi pct. 6”. Fișier: `idei_in_asteptare.md`. Același tip de rămășiță în `preferinte.md` r.379 („MUP/YSL ies din imagini”): jurnal datat, deci rămâne, dar r.387 e intrarea mai nouă (câștigă).

**8. Profil: «comparații bazate pe experiența mea reală» vs «comparații educaționale»** — `instagram_brand_strategy_profile.md` r.16 vs r.52 (minor)
- r.16 (Andreea 06.10): publicul caută „comparații… bazate pe experiența mea reală”; r.52: comparații = educaționale, fără părerile ei decât la cerere. Nu e contradicție dură (r.52 spune „decât la cerere”), dar nu spune că comparațiile cu experiența ei rămân posibile ca EXPERIENȚĂ/MIXT. Profilul câștigă oricum; r.52 e deja formulat de ea. Corectură opțională: la r.52 „…(comparația cu părerile ei = EXPERIENȚĂ/MIXT, la cererea ei)”.

## Dubluri
**9. Regula nouă e scrisă integral în 4 locuri, deși tabelul „Loc unic” (`CLAUDE.md` r.127) spune că `reguli_imagini.md` §5b și profilul §8 „doar trimit aici”.** `reguli_imagini.md` r.45 repetă conținutul (§2B, poza reală, părerile ei) și profilul r.52 repetă „educaționale, fără părerile ei decât la cerere”. Pe lângă asta, `CLAUDE.md` r.123 (rând propriu) trimite la `reguli_imagini.md` pentru imagini, iar r.127 la `CLAUDE.md` pct. 6: două „locuri unice” pentru același lucru (imagini). Propunere: locul unic = `CLAUDE.md` pct. 6 (tip + surse + fapt că produsele apar pe imagini); `reguli_imagini.md` §5b păstrează doar „metoda §2B se aplică și aici” + trimitere; profilul păstrează doar „comparații «X vs Y»: vezi `CLAUDE.md` pct. 6”.

## Trimiteri rupte
Niciuna găsită în fișierele atinse (`CLAUDE.md` „Selecția informațiilor”, punctul 6; `reguli_imagini.md` §5b; profil §8 există; `outputs/rapoarte/2026-10-14-research-*.md` citate în `idei_in_asteptare.md` r.124/130 nu le-am verificat, pentru că `outputs/` e în afara sferei).

## Verificat și fără conflict
- Hook-uri la EDUCAȚIONAL (`tone_of_voice.md` r.69): lista permisă (Identificare, Curiozitate, Mit contrazis, Adresare directă etc.) merge la «X vs Y»; interzisele (Confesiv, „Ce n-aș mai cumpăra”, „Adevărul despre X”, Transformare) sunt exact cele care ar aduce părerea ei. ✓ (singura problemă: Specific/Detaliu concret, la pct. 4).
- «comparații» ca tip în profil §1/§8, `audience.md` r.31, `content_strategy.md` r.23/r.169: subiect/format, nu tip de sursă; nicio contradicție. ✓
- «Forma» din brief (Demonstrație/Răspuns; Analiză = MIXT): `director_marketing.md` r.109, nu atinge «X vs Y». ✓
- `GRESELI` 6, 16, 17 (nu inventezi fapte despre produse; opinii doar la EXPERIENȚĂ/MIXT; educațional fără părerile ei): compatibile cu pct. 6. ✓
- Fața ei (A7): neatinsă de regula nouă. ✓
- `orchestrator.md` r.22 (`research` la EDUCAȚIONAL; `verificator-fapte` doar la MIXT sau la cererea ei) vs `idei_in_asteptare.md` r.130 („la comanda ei: `verificator-fapte` pe liste”): compatibile (la cererea ei). ✓
- `plan_continut.md` r.17 (Sa 17.10 blush: „fără mărci”, „EXCLUSE: produsele tale”): e educațional pur pe TIPUL de produs, nu «X vs Y» între produse numite; nicio contradicție. ✓

## Reguli verificate
| Regulă | Rezultat |
|---|---|
| Contradicții (nou vs vechi) | ✗ (1–5, 7) |
| Reguli învechite | ✗ (7; `preferinte.md` r.379) |
| Ordinea de prioritate | ✓ aplicată: Andreea 14.10 câștigă peste tot |
| Dubluri | ✗ (9) |
| Trimiteri rupte | ✓ |
| Reguli imposibile | ✓ (nimic cerut peste ce poate echipa) |
| Sursă și statut | ✓ (Andreea 14.10, „da”) |
| Aceeași sarcină, instrucțiuni diferite (imagini la educațional) | ✗ (3 vs `CLAUDE.md` pct. 6) |
| BLOCANT | niciunul |

## Fișiere citite integral
`GRESELI-CARE-NU-SE-REPETA.md`, `.claude/agents/auditor-reguli.md`, `content_agent/CLAUDE.md`, `context/reguli_imagini.md`, `context/instagram_brand_strategy_profile.md`, `verificare.md`, `orchestrator.md`, `prompts/instagram_carousel_prompt.md`, `prompts/director_marketing.md`, `.claude/agents/director-marketing.md`, `.claude/agents/verificator-imagini.md`, `context/preferinte.md` (392 rânduri, în 2 bucăți), `outputs/idei_in_asteptare.md`.

## Ce NU am citit integral (căutare cu grep, nu citire completă)
`unelte.md`, `context/tone_of_voice.md` (am citit r.20–31 și r.66–71), `context/identitate_vizuala.md` (r.55–76), `context/content_strategy.md`, `context/plan_continut.md` (r.15–22), `brand.md`, `audience.md`, `limba_romana_beauty.md`, restul fișelor din `.claude/agents/` (doar rândurile găsite prin grep), celelalte 4 prompturi. Sfera cererii era „doar regula nouă vs restul”, nu auditul complet; pentru un audit general, **verificare incompletă**.
