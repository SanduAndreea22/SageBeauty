# Audit fișier cu fișier, nr. 14: `content_agent/context/brand.md`

Autor: `auditor-reguli`. Cerere citită integral: `content_agent/delegari/cereri/2026-11-16-0030-auditor-reguli-fisier-14-brand.md` (cuvintele Andreei: «Vreau sa stergi tot ce tine de vechea abordare», «Eu as scoate tot ce contrazice abordarea noua», «verifice fisierele unul cate unul», «in corelație cu noua abordare», «Mergem la brand ?»). Data sistemului la rulare: 15.11.2026; cererea e numită 16.11, iar ultimele intrări din `preferinte.md` sunt datate 16.11.

Domeniul: doar `brand.md` (82 de rânduri), comparat cu tot `content_agent/context/abordare-noua/` (00–06), care câștigă la conflict, cu `content_agent/CLAUDE.md`, `REGULI-COMUNE.md`, `GRESELI-CARE-NU-SE-REPETA.md` și `context/audience.md` (aplicat 16.11). N-am modificat nicio regulă, n-am citit conținutul din `outputs/`, n-am făcut git. Rapoartele anterioare nu sunt suprascrise.

Numerotare: rândurile sunt cele din `brand.md` (r.1–82), citit integral cu `Read`.

## VERDICT: CONFLICTE (0 BLOCANT) — fără verdictul CURAT; verificare incompletă (secțiunea C)

- **Poziționarea e cea veche.** r.38 are formularea dinainte de 14.11; `abordare-noua/01` r.8 dă alta. E punctul cel mai important: `brand.md` e pe lista de citit a opt fișe de agenți și a cinci prompturi.
- **Nu există nicio trimitere la abordarea nouă.** Fișierul nu pomenește rubricile, obiectivul din `01` §1 și nici `abordare-noua/`. Obiectivul (r.11–14) e scris de două ori, după profilul din 06.10.
- **Rămășițe de șters.** Bio-uri înlocuite (r.53, r.70, r.74, r.76–79), cifre de profil din 29.09 (r.54), adnotări despre agenți retrași și coduri de audit (r.26), BelleBox (r.10), DALL·E (r.16), «Locatie: nespecificat» (r.46–48).
- **BLOCANT:** niciunul. Toate punctele sunt fișier vechi față de abordarea nouă, copie față de locul unic sau fapt față de `knowledge/`.
- **Punctul deschis din raportul fișierului 15 (r.56–57): REZOLVAT.** Captura `knowledge/poze/profil-tiktok-2026-09-29.jpg` există și am deschis-o: @andreea.sandu22, «Andreea | beauty fără filtru», 914 urmăritori, 1.566 aprecieri. Rândul e corect.
- **NEVERIFICAT:** textul exact al bio-ului TikTok aprobat pe 01.10 (e într-un raport din `outputs/`, pe care nu-l citesc); cifrele și bio-ul IG de la r.53–55 (n-am găsit captura profilului IG); fișierele necitite din secțiunea C.

## A. Constatări

### Grupa 1 — confirmate direct în sursă

**1. r.38: poziționarea veche**
- `brand.md` r.36–38: «## Pozitionare» / «> "Nu recomand orbeste — spun sincer ce merita si ce nu, din experienta mea."»
- `abordare-noua/01` r.8: «Poziționare: **Beauty fără filtru. Testez machiaje și skincare și spun sincer ce merită.**»; r.64: «păstrează poziționarea BEAUTY FĂRĂ FILTRU și accentul pe opinii sincere, experiențe și teste reale».
- Rezultat: sensul e apropiat, dar formularea în vigoare e alta, iar «Beauty fără filtru» apare în `brand.md` doar ca nume afișat (r.52, r.56, r.61), nu ca poziționare. «Nu recomand orbeste» apare doar aici (grep).
- Câștigă: `abordare-noua/01` r.8 (`00` r.5; `CLAUDE.md` r.56).
- Corectură propusă, `brand.md` r.38: «> „Beauty fără filtru. Testez machiaje și skincare și spun sincer ce merită.” (Andreea, 14.11.2026; `context/abordare-noua/01-strategie-de-crestere.md`, sectiunea 1)»
- Copie de tratat separat: `knowledge/despre_mine.md` r.54 citează «"spun sincer ce merita si ce nu", `brand.md`»; fișierul nu e în registru.

**2. r.11–14: obiectivul scris de două ori, după profilul din 06.10, fără obiectivul din `01`**
- `brand.md` r.11: «**PR = obiectiv pe termen lung (Andreea, 2026-10-06; inlocuieste „SCOPUL contului” din 2026-10-02):** pachete PR de la branduri, in timp. Obiectivul curent (etapa de crestere) = comunitate relevanta + engagement real, conform `instagram_brand_strategy_profile.md`. …»; r.12: «**Obiectiv de lucru (profilul, 2026-10-06):** comunitate relevanta, nu doar numar de urmaritori; vizualizarile si retentia sunt context, nu obiectiv — continutul trebuie sa fie gandit sa opreasca scroll-ul si sa fie usor de distribuit/comentat, nu doar jurnal personal.»; r.13–14: «**Pachete PR (Andreea, 2026-09-30; din 2026-10-06 = obiectiv pe termen lung, nu scop principal):** … Regulile: `content_strategy.md` → „Pachete PR”.»
- `abordare-noua/01` r.6: «Dezvoltarea contului Instagram @andreea.sandu22 într-o pagină de beauty cu identitate proprie, comunitate activă și credibilitate în recomandările de produse.»; r.55: «Priorități: (1) vizualizări de la non-urmăritori; …». Profil r.22: «Indicatori principali, în ordinea priorității (Andreea, 14.11.2026; înlocuiește lista din 06.10): (1) vizualizări de la non-urmăritori; …»; r.23: «Indicatori de context (nu obiectiv principal): vizualizările totale și retenția.»
- Rezultat, trei lucruri:
  - r.11 și r.13–14 spun același lucru despre PR, cu aceeași trimitere, de două ori.
  - r.12 spune «vizualizarile … sunt context, nu obiectiv», fără să deosebească vizualizările de la non-urmăritori, care din 14.11 sunt prioritatea 1. Profilul a fost deja pus la zi; `brand.md` nu.
  - Adnotările «inlocuieste „SCOPUL contului”» și «din 2026-10-06 = …» explică reguli vechi (`preferinte.md` r.826: «texte vechi … se șterg sau se înlocuiesc, nu se explică»).
- Câștigă: `abordare-noua/01` §1 și §9; pentru indicatori, profilul §3 (deja aliniat).
- Corectură propusă, `brand.md` r.11–14 (patru rânduri devin două):
  «- **Obiectivul contului (Andreea, 14.11.2026; `context/abordare-noua/01-strategie-de-crestere.md`, sectiunea 1):** o pagina de beauty cu identitate proprie, comunitate activa si credibilitate in recomandarile de produse. Prioritatile de crestere si indicatorii: profilul strategic, sectiunea 3.
  - **Pachete PR = obiectiv pe termen lung (Andreea, 2026-10-06):** pachete PR de makeup de la branduri, in timp. PR nu e motivul fiecarei postari; nu se presupune ca exista colaborari sau produse PR. Regulile: `content_strategy.md` → „Pachete PR”.»
- Ce ar dispărea cu acest text (decizia ei, Grupa 4): «„Conversia” la ea = urmaritori + incredere si un cont pe care un brand vrea sa-l contacteze» (r.13–14) și «nu doar jurnal personal» (r.12).

**3. r.26 și r.29: adnotări despre agenți retrași și coduri de audit; trimitere la alt fișier decât locul unic; rubrica lipsește**
- `brand.md` r.26: «`agent-postare` le scrie (decizia Andreei 19–21.10 (`preferinte.md` 21.10): orchestratorul nu scrie textele; inlocuieste K4), trec prin fluxul simplu (verificator-fapte, auditor-copywriting; din 13.11.2026 `editor` și `paznic-reguli` sunt retrași) cu avizul directorului, ca orice postare (N5, 2026-10-13).»; r.29: «(Andreea, 13.10; exceptia permanenta 21-22.10: `CLAUDE.md`)».
- `preferinte.md` r.976 (fișierul 1): «adnotările despre reguli vechi și agenți retrași șterse»; r.826. `CLAUDE.md` r.128: «Experienta/recenzia propusa si aprobata (exceptie permanenta) | `REGULI-COMUNE.md`, sectiunea 1». `preferinte.md` r.814 (14.11): «Postările personale, inclusiv cele fără beauty, intră în Beauty Diaries, ocazional, fără procent fix; niciodată două la rând. … Aplicat în `content_strategy.md`, `director-marketing.md`, `brand.md`, `knowledge/profilul_meu.md`.»
- Rezultat:
  - «K4», «N5» și «`editor` și `paznic-reguli` sunt retrași» sunt istoric, nu regulă.
  - Excepția permanentă trimite la `CLAUDE.md`, care doar trimite mai departe; locul unic e `REGULI-COMUNE.md` §1.
  - `preferinte.md` r.814 spune că regula cu Beauty Diaries a fost aplicată în `brand.md`, dar fișierul nu conține «Beauty Diaries» (citit integral). r.25 spune doar «ocazional, vezi `content_strategy.md`».
- Câștigă: `preferinte.md` r.814 și r.826; `CLAUDE.md` «Loc unic».
- Corectură propusă, `brand.md` r.24–26 (de la «Actualizat» până la «(N5, 2026-10-13).»): «**Si postarile personale le face echipa** (Andreea, 2026-09-29): directorul le pune in plan, ocazional, in rubrica Beauty Diaries (regulile: `content_strategy.md`, «Ritm si mix de continut»), `agent-postare` le scrie si trec prin fluxul simplu, cu avizul directorului, ca orice postare.»
- Corectură propusă, `brand.md` r.29: «`CLAUDE.md`» → «`REGULI-COMUNE.md`, sectiunea 1».

**4. r.10: BelleBox ca sursă curentă de produse**
- `brand.md` r.10: «produsele vin din cutii de abonament (Goodiebox, BelleBox) si din cumparaturi proprii (Sephora etc.)».
- `knowledge/despre_mine.md` r.107–110: «## Cutii de abonament (Andreea, 2026-09-29)» / «**BelleBox: a renuntat la cutia din octombrie** (nu o mai primeste).» / «**GoodieBox:** a primit cutia **Welcome**, **urmeaza inca 2 cutii** si **calendarul GoodieBox**.» `knowledge/profilul_meu.md` r.17: «**Din octombrie:** fără BelleBox».
- Rezultat: `brand.md` prezintă la timpul prezent o cutie la care ea a renunțat. Nu ține de abordarea nouă, dar e un fapt din `knowledge/` contrazis (`REGULI-COMUNE.md` r.7: «dacă există deja un fapt în `knowledge/`, nu îl contrazici»).
- Câștigă: `knowledge/despre_mine.md` r.109 (spus de ea, 29.09).
- Corectură propusă, `brand.md` r.10: «produsele vin din cutii de abonament si din cumparaturi proprii (Sephora etc.); care cutii, acum: `knowledge/despre_mine.md`, «Cutii de abonament»».

**5. r.15–17: lista de instrumente, copie divergentă față de `unelte.md`**
- `brand.md` r.16: «Poze: generare AI cu ChatGPT / DALL·E.»
- `unelte.md` r.9: «Genereaza imaginile | ChatGPT (generator de imagine) | Andreea»; r.18: «Video pentru reels din colaj | Gemini sau CapCut AI»; r.15: «pozele reale făcute de ea (ex. swatch-uri) se postează doar dacă directorul le pune în plan și ea aprobă». `reguli_imagini.md` r.10–11 (poze reale fără produs; poze noi făcute de ea).
- Rezultat: «DALL·E» apare doar în `brand.md` (grep). Lista nu are Gemini/CapCut AI și nici excepțiile pozelor reale. r.17 (Reels) e corect și aliniat la 14.11.
- Câștigă: `unelte.md` (litera I din harta ACTION, `CLAUDE.md` r.83) și `reguli_imagini.md` §1.
- Corectură propusă, `brand.md` r.15–17: «- **Instrumente folosite:** `unelte.md` (loc unic). Pe scurt: imaginile le genereaza Andreea in ChatGPT, din prompturile echipei; Reels-urile sunt generate cu AI din colajul de storyboard, cu produsul real si fata ei ca referinta; nu filmeaza nimic (Andreea, 14.11).»
- Atenție: `content_strategy.md` r.23 trimite la `brand.md` pentru «fara filmare reala»; fraza rămâne în textul propus.

**6. r.19: stilul vizual și paleta, a treia copie, fără rubrici și fără regula de recunoaștere**
- `brand.md` r.19: «**Stil vizual poze:** mix, ales in functie de idee (vezi logica din `prompts/instagram_photo_prompt.md`), nu un stil fix. Paleta de culori e flexibila — roz pudrat/nude cald, terracotta, alb/neutru minimalist sau culori mai indraznete, dupa ce se potriveste ideii — nu o singura paleta fixa; …»
- `abordare-noua/04` r.6–7: «Aici aș avea grijă să nu transformăm fiecare postare într-un design diferit. Vreau ca cineva să recunoască o postare de-a noastră înainte să citească numele contului.» `abordare-noua/03` r.5–12 (direcție vizuală pe rubrici) și r.13–18 (paleta de testat: antracit, ivory, gri rece, roz pudrat, teracotă). `identitate_vizuala.md` r.36 (regula 8) și r.45.
- Rezultat: nu e text-contra-text (paleta flexibilă e confirmată, `preferinte.md` r.817). Dar «mix … nu un stil fix», citit singur, merge împotriva lui `04`; lista de culori e alta decât cea din `identitate_vizuala.md` r.45 și din `03`; direcția pe rubrici lipsește.
- Câștigă: `abordare-noua/03` și `04`; loc unic `identitate_vizuala.md`.
- Corectură propusă, `brand.md` r.19: «- **Stil vizual:** `identitate_vizuala.md` (loc unic; regula 8: postarea se recunoaste din ce ramane constant; paleta e flexibila, aleasa dupa idee) si directia pe rubrici din `context/abordare-noua/03-directie-vizuala-pe-rubrici.md`.»

**7. r.42: «nu ai … preturi in continut», mai strict decât regula în vigoare**
- `brand.md` r.42: «Nu vinzi produse sau servicii — nu ai CTA de cumparare, oferte sau preturi in continut (preturi: GRESELI 7 + `content_strategy.md`: pretul se spune doar daca il da ea).»
- `GRESELI` r.13: «Fără prețuri pe imagini.» `preferinte.md` r.907 (15.11): «Prețurile/bugetele apar doar dacă le-a dat ea; directorul decide per brief dacă intră în text, nu pe imagine». `abordare-noua/02` r.18: «Merită sau nu prețul?»; r.44: «Ce ai alege cu un buget de 200 lei?»
- Rezultat: prima jumătate a rândului interzice prețurile, paranteza le permite condiționat. Regula în vigoare e cea din paranteză.
- Câștigă: `preferinte.md` r.907, GRESELI 7.
- Corectură propusă, `brand.md` r.42: «- Nu vinzi produse sau servicii — nu ai CTA de cumparare si nici oferte. Preturile apar doar daca le-a dat ea, niciodata pe imagini (GRESELI 7; `content_strategy.md`).»

**8. r.46–48: «Locatie: nespecificat — nu e relevant»**
- `brand.md` r.48: «Nespecificat — nu e relevant pentru continut deocamdata.»
- `abordare-noua/01` r.25: «Public prioritar: **femei 24–35 ani, din România**»; r.55: «(2) femei interesate de beauty din România». `REGULI-COMUNE.md` r.21.
- Rezultat: din 14.11 țara contează pentru conținut.
- Câștigă: `abordare-noua/01` r.25.
- Corectură propusă: secțiunea r.46–48 se șterge (publicul și țara au locul unic în `REGULI-COMUNE.md` §3) sau devine un rând: «Romania (publicul prioritar: `REGULI-COMUNE.md`, sectiunea 3).» Alegerea e a ei (Grupa 4).

**9. r.50–55: «Bio IG actual» e bio-ul înlocuit; cifre de profil din 29.09**
- `brand.md` r.53–54: «Bio IG actual: „pasionata de machiaj, mereu in cautare de ce merita cu adevarat / 🤍 makeup, fara filtru” … 19 postari, 850 urmaritori, 106 urmariri.»
- `brand.md` r.61–67: «bio **actualizat 2026-09-30** (varianta B …): Testez machiaj și skincare și îți spun sincer ce merită 💄 …». `abordare-noua/01` r.13: «840 urmăritori. 48 de postări.» `preferinte.md` r.405 (15.10): «bio-ul Instagram rămâne neschimbat (cu «📩 PR: DM»)».
- Rezultat: același fișier are două bio-uri de Instagram, iar cel numit «actual» e cel vechi. Cifrele de profil sunt depășite de cele din `01` §2.
- Câștigă: r.61–67 (bio-ul aprobat) și `abordare-noua/01` §2 (cifrele).
- Corectură propusă, `brand.md` r.50–55: titlul devine «## Profil Instagram si TikTok»; r.52 rămâne; r.53–54 se înlocuiesc cu «- Bio: vezi «Bio nou» mai jos. Cifrele contului (doar ca date): `context/abordare-noua/01-strategie-de-crestere.md`, sectiunea 2.»; r.55 (reperele) rămâne sau cade după decizia de la pct. 10.

**10. r.70, r.74, r.76–82: texte înlocuite, păstrate cu explicație; linkul din bio de trei ori**
- `brand.md` r.70: «*(Versiunea anterioară, 29.09: „…cu banii mei…” / „Fără sponsorizări, doar păreri reale”.)*»; r.74: «**Repere Instagram:** ~~Note · Despre mine · Cutii · Glow Diary~~ — **propunere: inlocuite de 3 postari fixate** …; postarile fixate: inca nedecise (`preferinte.md`).»; r.76–79: «## Biografie (aleasa de Andreea, 2026-09-25) — inlocuita de bio-ul de mai sus … Poate fi folosita si pe Instagram.»; r.81–82: «**Link in bio (aprobat 2026-09-29):** …».
- `preferinte.md` r.826: «texte vechi … se șterg sau se înlocuiesc, nu se explică». r.405 (15.10): «Postările fixate: încă nedecise». Linkul e deja la r.18 («Link permanent in bio») și r.67.
- Rezultat: o versiune anterioară, un text tăiat și o secțiune întreagă «înlocuită» stau într-un fișier activ. Fraza «Poate fi folosita si pe Instagram» (r.79) contrazice bio-ul aprobat de la r.61–67. r.74 ține deschisă o propunere din 29.09.
- Câștigă: `preferinte.md` r.826; bio-ul aprobat (r.61–73).
- Corectură propusă:
  - r.70 se șterge.
  - r.76–79 se șterg.
  - r.81–82 se șterg, iar la r.18, după «Link permanent in bio.», se adaugă: «E site-ul ei personal, nu un magazin — nu contrazice „nu vinzi nimic”.»
  - r.74 devine «- **Postari fixate pe profil:** inca nedecise (`preferinte.md`, 15.10).» sau se șterge (Grupa 4).

**11. r.56–57 (punctul deschis din raportul fișierului 15): confirmat, fără corectură**
- `brand.md` r.56–57: «TikTok: **@andreea.sandu22** …; la 29.09: 914 urmaritori, 1.566 aprecieri. … Captura: `knowledge/poze/profil-tiktok-2026-09-29.jpg`.»
- Captura (deschisă cu `Read`): «Andreea | beauty fără filtru», «@andreea.sandu22», «17 Urmărește · 914 Urmăritori · 1.566 Aprecieri».
- Rezultat: trimiterea e bună, cifrele se potrivesc. Sunt date din 29.09, nu țintă (`REGULI-COMUNE.md` §3).
- În captură, bio-ul TikTok era «Machiaj, drumuri și gânduri 💄 Viața mea, fără filtru» (cel de la r.78), adică cel dinaintea bio-ului aprobat în aceeași zi.

### Rânduri comparate fără nepotrivire (✓)
- r.3 «nu vinde nimic … cont personal» ✓ `CLAUDE.md` r.13–14; `01` r.10 («publicație personală de beauty»), r.64 («nu transforma pagina într-un catalog de produse»); `audience.md` r.3.
- r.7 «makeup pe primul loc, skincare pe locul doi» ✓ profil r.6; `01` r.8; `audience.md` r.11.
- r.8 tenul ✓ `knowledge/profilul_meu.md` r.31; `knowledge/analiza_ten.md` există (`Glob`).
- r.9 «pareri sincere, din experienta mea reala» ✓ `01` r.8, r.10.
- r.10 «nu am colaborari platite … nesponsorizate» ✓ `audience.md` r.17; `content_strategy.md` r.135; profil r.20.
- r.17 Reels ✓ `prompts/instagram_reels_prompt.md` r.46; `preferinte.md` r.793.
- r.18 Glow Diary ✓ `knowledge/profilul_meu.md` r.13; `knowledge/produse_incercate.md` r.21; `01` r.30.
- r.27 «directorul vine cu 2-3 idei, iar orchestratorul o intreaba „care idee?”» ✓ GRESELI 5; `content_strategy.md` r.19.
- r.28–29 «poza reala fara produs … `reguli_imagini.md` §1» ✓ `reguli_imagini.md` r.10; «experientele noi … nu intra fara aprobarea ei» ✓ `REGULI-COMUNE.md` §1.
- r.31–34 ritmul e țintă, nu obligație ✓ `content_strategy.md` r.11 («Ritm» există); `01` r.64.
- r.43–44 «before/after senzationalist», «reclama agresiva» ✓ profil r.59–62; `audience.md` r.23–24. Excepția de vizual a seriei Studio e în `REGULI-COMUNE.md` §6: nu e conflict.
- r.52, r.61 nume afișat «Andreea | beauty fără filtru» ✓ `01` r.1.
- r.63 bio «Testez machiaj și skincare și îți spun sincer ce merită» ✓ `01` r.8.
- Trimiteri: `content_strategy.md` „Pachete PR” (r.99) și «Ritm» (r.11), `identitate_vizuala.md`, `prompts/instagram_photo_prompt.md` (logica stilului, r.60–69), `reguli_imagini.md` §1, `knowledge/analiza_ten.md`, `knowledge/produse_incercate.md`, `knowledge/despre_mine.md`, captura TikTok: toate există ✓.
- Grep în `brand.md` pe Threads, Canva, comentariu fixat, piloni, 80/20, avatar, ElevenLabs: 0 ✓.
- Rubrici confundate cu formate: nu e cazul ✓ (fișierul nu pomenește rubricile deloc; vezi Grupa 3).

### Grupa 2 — neconfirmate
- **r.71–73, bio-ul TikTok:** `preferinte.md` r.163 (01.10) spune că ea a aprobat «bio TikTok „Seria + notele: IG andreea.sandu22”»; `brand.md` r.73 are «IG: andreea.sandu22». Textul exact propus e în `outputs/rapoarte/2026-10-01-plan-crestere-instagram-femei.md`, necitit. Nu pot spune dacă r.73 a rămas în urmă. NEVERIFICAT.
- **r.71 «link-urile nu sunt inca disponibile pe TikTok»:** fără dată; nu pot confirma că mai e valabil.
- **r.53–55 (bio IG vechi, 19 postări, 850 urmăritori, 106 urmăriri, reperele):** n-am găsit captura profilului IG din 29.09 (necăutată în afara `knowledge/poze/profil-tiktok*`). NEVERIFICAT.
- **r.8 «Ten mixt — variaza intre uscat, gras si sensibil»** alături de «ten gras, dar deshidratat» (analiza): ambele în același rând, fără dată la prima. `profilul_meu.md` r.31 și `content_strategy.md` r.100 («ten gras/mixt») nu lămuresc care e formularea de folosit. `knowledge/analiza_ten.md` necitit.
- **`preferinte.md` r.883 («Aliniate la 14.11: … `brand.md`»):** nu pot vedea ce anume s-a schimbat atunci (nu fac git).

### Grupa 3 — ipoteze
- Fișierul nu pomenește cele cinci rubrici. Nu e contradicție (rubricile au locul lor în `abordare-noua/02`, iar `00` e citit de toți), dar cererea ei de audit complet cere ca fiecare agent să primească aceleași informații de bază. Un rând de trimitere ar ajunge.
- r.3 «Continutul e despre experienta, parerea si stilul Andreei» poate fi citit ca excluzând EDUCAȚIONALUL (fără părerile ei) și seria Studio (povești imaginare). Probabil e doar descriere generală.
- r.12 «nu doar jurnal personal» față de rubrica 04 Beauty Diaries: probabil compatibile.
- r.10 «nu am colaborari platite» față de `01` r.56 («colaborări cu micro-creatoare de beauty»): lucruri diferite (neplătite), dar cuvântul e același.
- Titlul «Brand — SageBeauty»: `01` numește contul «@andreea.sandu22 («Beauty fără filtru»)». «SageBeauty» e numele proiectului în toate fișierele; nu-l tratez ca defect.
- `01` r.10 («Nu vrem un cont care publică doar fotografii frumoase cu produse») și r.64 («nu transforma pagina într-un catalog de produse») s-ar potrivi la «Ce NU esti / ce eviti»; acolo lipsesc.

### Grupa 4 — decizii care aparțin Andreei
1. **Pct. 1:** poziționarea de la r.38 se înlocuiește cu fraza ei din 14.11 (propus) sau rămân amândouă.
2. **Pct. 2:** dacă «„Conversia” la ea = urmaritori + incredere și un cont pe care un brand vrea să-l contacteze» și «nu doar jurnal personal» rămân sau cad.
3. **Pct. 8:** secțiunea «Locatie» se șterge sau devine «Romania».
4. **Pct. 10:** reperele și cele 3 postări fixate (propunere din 29.09, nedecisă din 15.10): se închide sau rămâne un rând «inca nedecise».
5. **Bio-ul TikTok (Grupa 2):** care e textul în vigoare al rândului doi.
6. **Grupa 3:** dacă vrea un rând de trimitere la rubrici și cele două «nu vrem» din `01` la «Ce NU esti».
7. **Textele exacte de aprobat înainte de aplicare (protocol):** pct. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10.

## B. Ordinea de prioritate pe punct (`CLAUDE.md`, «Prioritate la conflict»)
| Pct | Câștigă | Temei |
|---|---|---|
| 1 | `abordare-noua/01` r.8 | Andreea 14.11; `00` r.5 |
| 2 | `abordare-noua/01` §1, §9; profil §3 | Andreea 14.11; profilul e deja aliniat |
| 3 | `preferinte.md` r.814, r.826; `REGULI-COMUNE.md` §1 | Andreea 14.11; loc unic |
| 4 | `knowledge/despre_mine.md` r.109 | fapt spus de ea (29.09); `REGULI-COMUNE.md` r.7 |
| 5 | `unelte.md`; `reguli_imagini.md` §1 | loc unic |
| 6 | `abordare-noua/03`, `04`; `identitate_vizuala.md` | Andreea 14.11; loc unic |
| 7 | `preferinte.md` r.907; GRESELI 7 | Andreea 15.11 |
| 8 | `abordare-noua/01` r.25; `REGULI-COMUNE.md` §3 | Andreea 14.11; loc unic |
| 9 | `brand.md` r.61–67; `abordare-noua/01` §2 | bio aprobat 30.09, reconfirmat 15.10; cifrele ei din 14.11 |
| 10 | `preferinte.md` r.826 | Andreea 14.11 |
| 11 | fără conflict | captura confirmă rândul |

Niciun punct nu e conflict între două reguli la fel de noi ale ei; de aceea niciun BLOCANT.

## C. Fișiere citite

**Integral (cu `Read`, de la primul la ultimul rând):**
- `content_agent/context/brand.md` r.1–82; cererea r.1–37.
- `content_agent/GRESELI-CARE-NU-SE-REPETA.md` r.1–30; `content_agent/REGULI-COMUNE.md` r.1–45; `content_agent/CLAUDE.md` r.1–213.
- `content_agent/context/abordare-noua/` 00 (r.1–13), 01 (r.1–64), 02 (r.1–49), 03 (r.1–19), 04 (r.1–13), 05 (r.1–11), 06 (r.1–18).
- `content_agent/context/audience.md` r.1–24; `content_agent/context/instagram_brand_strategy_profile.md` r.1–69; `content_agent/context/identitate_vizuala.md` r.1–76; `content_agent/unelte.md` r.1–29; `content_agent/knowledge/profilul_meu.md` r.1–113.
- `content_agent/audit/fisier-15-audience.md` r.1–154; `content_agent/audit/00-registru-fisier-cu-fisier.md` r.1–56; `content_agent/audit/00-cererea-andreei-full-project-audit.md` r.1–140.
- Imaginea `content_agent/knowledge/poze/profil-tiktok-2026-09-29.jpg`.
- `/CLAUDE.md` din rădăcină și fișa mea: primite integral în mesajul de pornire.

**Parțial (intervale exacte):**
- `content_agent/context/preferinte.md`: r.158–164, r.780–839, r.876–1003 (`Read`); r.43–125, r.405 doar liniile găsite prin grep. Restul necitit (fișier «la nevoie»).
- `content_agent/context/content_strategy.md`: r.9–23, r.96–123 (`Read`); titlurile și liniile cu «personal», «Pachete PR», «Ritm» prin grep.
- `content_agent/context/reguli_imagini.md`: r.1–13 (`Read`); titlurile de secțiune prin grep.
- `content_agent/knowledge/despre_mine.md`: r.50–55, r.104–110.
- `content_agent/prompts/instagram_photo_prompt.md`: doar liniile cu «stil» (grep, primele 25).
- Grep (doar liniile potrivite): «brand.md» în `content_agent/*.md`, `context/`, `prompts/`, `.claude/agents/`, `knowledge/*.md` și rapoartele `audit/fisier-*`; «DALL», «Nu recomand orbeste», «BelleBox», «ten mixt» în aceleași locuri.
- `Glob`: `abordare-noua/`, `audit/`, `knowledge/*.md`, `knowledge/poze/profil-tiktok*`.

**Necitite (motiv):** `orchestrator.md`, `verificare.md`, `STARE.md`, `context/tone_of_voice.md`, `limba_romana_beauty.md`, `hashtaguri.md`, `haine_folosite.md`, `plan_continut.md`, tot `prompts/` și tot `.claude/agents/` (doar grep), rapoartele `audit/fisier-01`, `02`, `03`, `04`, `10`, `11`, `12` (doar grep pe «brand.md»), `knowledge/analiza_ten.md`, `produse_incercate.md`, `profil_frumusete.md`, `outputs/` (fișa mea interzice citirea conținutului făcut). Motiv: cererea e pe un singur fișier, comparat cu `abordare-noua/` și cu locurile unice. Lista obligatorie din fișa mea nu e citită integral, deci **verificare incompletă**: nu dau CURAT. Declar completă doar comparația `brand.md` cu `abordare-noua/` (00–06), GRESELI, REGULI-COMUNE, `content_agent/CLAUDE.md`, `audience.md`, profilul strategic, `identitate_vizuala.md` și `unelte.md`.

## D. Reguli verificate (✓ / ✗)
- Contradicții: ✗ pct. 1 (poziționarea), pct. 4 (BelleBox), pct. 7 (prețuri, în același rând), pct. 9 (două bio-uri IG în același fișier), pct. 10 (r.79 «poate fi folosita si pe Instagram» vs r.61–67)
- Reguli învechite: ✗ pct. 2 (obiectivul și «vizualizarile … nu obiectiv»), pct. 3 (agenți retrași, K4, N5), pct. 5 (DALL·E), pct. 8 (locația), pct. 9 (cifre din 29.09), pct. 10 (versiuni anterioare, text tăiat)
- Ordinea de prioritate indicată pe fiecare punct: ✓ (tabela B)
- Dubluri care pot diverge: ✗ pct. 2 (PR de două ori în același fișier), pct. 5 (instrumentele față de `unelte.md`), pct. 6 (paleta, a treia copie), pct. 10 (linkul din bio de trei ori)
- Trimiteri rupte: ✓ (toate fișierele și secțiunile citate există); ✗ pct. 3 doar ca trimitere la un fișier care nu e locul unic (`CLAUDE.md` în loc de `REGULI-COMUNE.md` §1)
- Reguli imposibile: ✓ (fișierul nu cere nimic ce echipa nu poate face)
- Sursă și statut: ✓ pentru rândurile datate; NEVERIFICAT r.71–73 (bio TikTok), r.53–55 (captura IG), r.8 («ten mixt» fără dată)
- Aceeași sarcină, instrucțiuni diferite: ✓ după corectura de la pct. 3 (pașii postării personale sunt aceiași ca în `content_strategy.md` r.15–19; diferă doar adnotările)
- Pasul 0 (tip → surse): nu se aplică (fișierul nu conține reguli de tip sau de surse)
- Aliniere la `abordare-noua/`: ✗ `01` (pct. 1, 2, 8, 9); ✗ `02` prin `preferinte.md` r.814 (pct. 3) și prin exemplele cu preț (pct. 7); ✗ `03`, `04` (pct. 6); `05`: nu se aplică; `06`: ✓ (r.16 din `06` citează corect «contul nu vinde nimic»)
- Rubrici separate de formate: ✓ (nicio confuzie; rubricile lipsesc cu totul, Grupa 3)
- Punctul deschis din raportul fișierului 15 (r.56–57): ✓ confirmat pe captură (pct. 11)
- BLOCANT marcat: ✓ (niciun conflict nerezolvabil în siguranță)
- Nu am modificat reguli; nu am citit și nu am atins `outputs/`; am scris doar în `content_agent/audit/`: ✓

## E. Pentru orchestrator
CONFLICTE, **0 BLOCANT**, 10 puncte de corectat și 1 confirmat. Verificare completă doar pentru comparația descrisă la sfârșitul secțiunii C; NEVERIFICAT: fișierele necitite, bio-ul TikTok din 01.10, captura profilului IG.

- Cel mai important: pct. 1 (poziționarea) și pct. 2 (obiectivul).
- Decizii ale ei: Grupa 4, punctele 1–6. Texte exacte de aprobat: pct. 1–10.
- Înainte de pct. 10 și de Grupa 2: verifică în `outputs/rapoarte/2026-10-01-plan-crestere-instagram-femei.md` textul bio-ului TikTok aprobat pe 01.10 (eu nu citesc `outputs/`).
- Pentru alte fișiere: `knowledge/despre_mine.md` r.54 (citează poziționarea veche din `brand.md`; nu e în registru); `content_strategy.md` r.17 (aceeași adnotare «inlocuieste K4», fișierul 8) și r.23 (trimite la `brand.md` pentru Reels: rămâne valabil cu textul de la pct. 5); `preferinte.md` r.814 spune «aplicat în `brand.md`», dar rubrica nu e în fișier (se rezolvă cu pct. 3).
- După aplicare: grep în afara `outputs/` pe «Nu recomand orbeste», «DALL», «SCOPUL contului», «paznic-reguli», «inlocuieste K4», apoi rulez pe lotul atins.
