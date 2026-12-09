# Audit de reguli, pasul 1 din protocol: propunere «editor de carusel» (agent + skill)

Data: 2026-12-07. Autor: `auditor-reguli`. Cererea: `content_agent/delegari/cereri/2026-12-07-auditor-reguli-editor-carusel.md` (citită integral, nemodificată).
Material de bază al Andreei: `content_agent/context/abordare-noua/11-editor-carusel-beauty-prompt-si-skill-07-12.md` («eu ti am dat cam ce as vrea»).

**VERDICT: CONFLICTE.** Două BLOCANT (public; pasul final obligatoriu), plus trei tensiuni rezolvate în ciornă, dar care cer decizia ei. **Verificare incompletă** (secțiunea 6): nu dau CURAT.
**Nu am modificat nicio regulă, nicio fișă, niciun plan și nimic în `.claude/` sau `outputs/`.** Am scris doar:
- `content_agent/audit/2026-12-07-propunere-editor-carusel.md` (acest raport);
- `content_agent/audit/propunere-editor-carusel/editor-carusel.agent.md` (ciorna fișei de agent);
- `content_agent/audit/propunere-editor-carusel/editor-carusel.SKILL.md` (ciorna skill-ului).

## 0. Pe scurt
1. Ciornele sunt construite pe textul ei: cele 6 puncte cu notă 1–5, pragurile TRAGE / APROAPE / NU TRAGE și formatul ei (verdict pe prima linie, maxim 2 lucruri bune, maxim 3 schimbări, doar rândurile de schimbat). Adăugirile echipei (copertă, punctul 7 «like / salvez / trimit», platforma, citirea orbă, nota 1–5 explicată) sunt marcate «adăugat de echipă».
2. **5 din cele 6 puncte ale ei se suprapun cu punctele 7–10 din cele 11 ale lui `auditor-copywriting`** (tabelul din 2.1). Ce nu face nimeni azi: coperta judecată ca imagine pentru oprirea din scroll, cititoarea cu 2 secunde, reacția «like / salvez / trimit».
3. Locul în lanț nu l-am ales (secțiunea 3). Până la analiza de după 13.12, regula ei din 07.12 («Lasam asa. Saptamana asta»; `preferinte.md` rd. 1575) face ca singura variantă fără schimbare de reguli să fie «doar la cererea ei» (cum s-a rulat pe Mi 9; `preferinte.md` rd. 1582).

## 1. Evidența citirii

**Citite integral:** cererea; `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00`; `REGULI-COMUNE.md`; `abordare-noua/11` (materialul ei); `abordare-noua/10`; `abordare-noua/09` (citit în plus: conține reguli pentru agenți din 07.12, relevante la diacritice și întrebări); `.claude/agents/auditor-reguli.md` (fișa mea); `.claude/agents/auditor-copywriting.md`; `.claude/skills/auditor-copywriting/SKILL.md`; `.claude/agents/verificator-imagini.md`; `.claude/agents/arbitru.md` (citit în plus: lista a ce rămâne la Andreea); `.claude/agents/agent-carusel.md` (în plus); `.claude/agents-retrase/editor.md` (în plus: există un «editor» retras la 13.11); `content_agent/orchestrator.md`; `content_agent/CLAUDE.md` (integral, cum cere fișa mea); `content_agent/prompts/instagram_carousel_prompt.md` (în plus); `content_agent/context/tone_of_voice.md`; `content_agent/context/reguli_imagini.md`.
**Citite parțial:** `content_agent/verificare.md`: rd. 1–80 și 156–217 (§0, §1, §2, §3, începutul §3b, §4, §5, §5b, §5b-IG, §5d, §6, «Imagini generate»); rd. 81–155 (corpul §3b, cele 11 puncte) NU le-am citit direct în `verificare.md`: am citit copia lor integrală din skill-ul `auditor-copywriting` (rd. 111–189), care spune că e copie; identitatea textului nu e confirmată rând cu rând. `content_agent/context/preferinte.md`: rd. 712–721, 794–799, 849–853, 1560–1583 (intrările 14.11 despre întrebare/public/TikTok și toate intrările din 06–07.12); restul doar prin `Grep` pe titluri (la nevoie, cum permite fișa). `abordare-noua/01`: doar `Grep` (rd. 3, 25, 32, 55, 59). `director-marketing.md`: doar `Grep` pe «hook», «întrebare», «CTA».
**Necitite (motiv):** `unelte.md`, `instagram_brand_strategy_profile.md`, `content_strategy.md`, `identitate_vizuala.md`, `limba_romana_beauty.md`, `brand.md`, `audience.md`, `abordare-noua/01–08` (în afară de `Grep`-ul de mai sus), restul fișelor din `.claude/agents/` și `.claude/skills/verificator-fapte/`, restul `prompts/`, `STARE.md`, `prompts/README.md`: nu au fost în lista cererii pentru acest pas (fișa mea le cere la un audit complet, nu la o comparație pe o propunere). `outputs/` nu l-am citit (regula 3.2 din fișa mea); de aceea nu am găsit raportul rulării pe Mi 9 și nu știu dacă există deja rapoarte `….editor.md` ale editorului retras.
**Concluzie:** verificare **incompletă** pentru un audit complet; pentru comparația cu regulile scrise despre carusele și lanț am citit sursele de bază (vezi secțiunea 6 pentru NEVERIFICAT).

## 2. Suprapuneri și contradicții

### 2.1 Suprapunerea cu `auditor-copywriting` (confirmat în sursă)
| Punctul ei (`abordare-noua/11`, rd.) | Unde există deja | Ce aduce în plus editorul |
|---|---|---|
| 1 Primul slide (rd. 36) | Cele 11 puncte: 7 «primul slide atrage atenția», 9 «curiozitate», 4 «claritate» (skill auditor, rd. 152, 166, 131); `verificare.md` §2 «hook … se înțelege în <2 secunde» (rd. 43–45) | Coperta ca IMAGINE (nimeni nu o judecă pentru oprirea din scroll: `verificator-imagini` verifică doar fidelitatea față de poze, fișa lui rd. 12–19); cititoarea cu 2 secunde, TikTok întâi |
| 2 De ce dau mai departe (rd. 37) | Punctele 7, 9; `verificare.md` §3 «Re-hook» și «Retenție» (rd. 67, 71) | Marcarea slide-urilor unde ar ieși cineva |
| 3 O idee pe slide (rd. 38) | Punctul 8 «lizibilitate»; GRESELI 7 (rd. 13, fără limită de cuvinte) | nimic nou; fără număr, ca să nu se bată cu GRESELI 7 |
| 4 Ritm (rd. 39) | Punctul 7 «ordinea», «elimină repetițiile»; skill auditor 2.5(c), 4.5 | nimic nou |
| 5 Ultimul slide + pas (rd. 40) | Punctele 7 (ultimul slide), 10 «CTA»; `verificare.md` §2 «Rolul postării» (rd. 47); `tone_of_voice.md` rd. 39 | vezi conflictul B2 |
| 6 Sinceritate (rd. 41) | Punctul 5; GRESELI 6, 16; `verificator-fapte`; skill auditor 3.5 | nimic nou; editorul nu are surse (orb), deci doar semnalează |
| (adăugat) 7 like / salvez / trimit | Cel mai apropiat: punctul 9 «motiv real pentru a continua», 10 «CTA»; nu există punct pentru reacție | reacția cititoarei |
Consecință: risc de observații duble. Atenuări în ciornă: citire orbă (nu vede raportul auditorului), verdict consultativ, maxim 3 schimbări, citește pașii 6.4–6.6 din skill-ul auditorului (deciziile ei care nu se marchează). Rămâne o limită: deciziile ei din `preferinte.md` pe care editorul nu le citește (nu are voie la fișier mare) pot fi re-semnalate.

### 2.2 Conflictele (în ordinea importanței)

**B1. BLOCANT — CONFLICT REGULI: publicul «femei de 18-25 de ani» vs «femei 24–35 ani, din România».**
- A (materialul ei, 07.12): «Publicul este format din femei de 18-25 de ani pasionate de beauty» (`abordare-noua/11`, rd. 11) și «Public: femei 18-25 pasionate de beauty» (rd. 30); punctul 1: «Se potrivește unei fete de 18-25?» (rd. 36).
- B (în vigoare, Andreea 14.11): «Public prioritar: femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente» (`REGULI-COMUNE.md` rd. 21; `abordare-noua/01` rd. 25; `preferinte.md` rd. 795).
- Statut: A e în `abordare-noua/11`, dar acel fișier spune explicit «Nu e încă în lanțul agenților … NU a trecut prin protocol» (rd. 3), iar `00-CITESTE-ma.md` (rd. 3) numește direcție în vigoare doar 01–05 și 07; deci nu pot spune că «fișierul vechi se actualizează» (excepția 14.11). Ea n-a acoperit schimbarea publicului (nicio intrare în `preferinte.md`). Rămâne la ea.
- Ciorna: NU scrie nicio vârstă; trimite la `REGULI-COMUNE.md` §3 (loc unic). Dacă ea vrea 18–25, se schimbă `REGULI-COMUNE.md` §3, profilul §2 și `audience.md` prin protocol, nu doar skill-ul.
- Corectura propusă: decizia ei (A sau B) înainte de intrarea în lanț; până atunci editorul folosește §3.

**B2. BLOCANT — CONFLICT REGULI: «ultimul slide … spune clar ce să facă omul» (pas obligatoriu) vs «nu există un loc obligatoriu» / «un pas apare doar dacă brief-ul îl pune».**
- A (ea, 07.12): «Ultimul slide: da raspunsul promis si spune clar ce sa faca omul (salveaza, trimite unei prietene, comenteaza). Un singur pas.» (rd. 40); sarcina: «Hotaraste daca un om … face ce cer eu la final» (rd. 19).
- B (în vigoare): «nu există un loc obligatoriu pentru întrebare. Unde stă (copertă / prima linie de caption / ultimul slide / nicăieri) alege directorul de marketing la brief» (`tone_of_voice.md` rd. 39; decizia ei 14.11, `preferinte.md` rd. 717–718); «un pas de urmat apare doar dacă brief-ul îl pune («Ce produce»), iar atunci e o singură acțiune» (`verificare.md` rd. 47).
- Partea comună: «un singur pas» (A) = «o singură acțiune» (B); nu se bat.
- Ciorna: pasul se judecă după eticheta `PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri`; la «nicăieri» punctul 5(b) = «nu se aplică», fără să ceară un pas. Asta urmează regula în vigoare și acoperă observația 4 din cerere («pe ultimul slide SAU în caption»).
- Corectura propusă: ea spune dacă vrea ca fiecare carusel să aibă un pas (atunci se schimbă `tone_of_voice.md` rd. 39 și `verificare.md` rd. 47, prin protocol) sau dacă pasul rămâne după brief.

**T1. Tensiune (nu BLOCANT): «ultima verificare înainte să postez» vs `auditor-copywriting` = «ULTIMUL control».**
- A (ea): «tu esti ultima verificare inainte sa le postez» (`abordare-noua/11` rd. 11).
- B: «`auditor-copywriting` … (ULTIMUL control: …; LA FINAL, Andreea 23.10: rulează chiar înainte să-i spui că e gata)» (`GRESELI` rd. 17; la fel rd. 18; `CLAUDE.md` «Echipa ca agenti separati»; skill auditor 0.5 rd. 54).
- Apare doar la variantele A și C din secțiunea 3; nu apare la B și D. Decizia ei 23.10 e mai veche decât 07.12, dar 11 nu e în vigoare: lasă varianta ei de lanț să decidă.

**T2. Tensiune: un al treilea verificator vs «scurtăm la două verificări» (13.11).**
- B: «`auditor-copywriting` … (13.11, «da, scurtăm la două verificări»)» (`GRESELI` rd. 20; `GRESELI` rd. 17; `CLAUDE.md`); editorul vechi a fost retras pe motivul ăsta (`agents-retrase/editor.md` rd. 7).
- A: cererea ei din 07.12 («poti creezi tu un skill si agent … o verificare pe bune»). Mai nouă, deci textele vechi s-ar actualiza dacă aprobă lanțul; dar în 07.12 ea a spus și «eu as vrea sa mai simplificam» (`preferinte.md` rd. 1568). Decizia ei: trei verificări sau nu.

**T3. Tensiune: «maxim 3 schimbări» vs «fiecare listează TOATE defectele deodată».**
- A: «Maxim 3 schimbari» (`abordare-noua/11` rd. 24, 52).
- B: «Agenții rulează pe rând, fiecare listează TOATE defectele deodată» (`GRESELI` rd. 14).
- Ciorna: limita de 3 se aplică la sugestiile editoriale, cu o linie «Mai sunt N observații mai mici, nelistate»; defectele obiective intră mereu în cele 3 (skill 4.3). Dacă ea vrea ca editorul să nu ascundă nimic, se scoate limita.

**T4. Întrebări: «intrebi, nu presupui» vs GRESELI 5.**
- A: «Daca nu stii ceva despre carusel (produs, ton, scop), intrebi» (rd. 11; rd. 53).
- B: «Întrebările către ea le pune doar orchestratorul; agenții comunică prin fișiere» (`GRESELI` rd. 11); nu se pun întrebări de fapt.
- Ciorna: «LIPSEȘTE DIN PACHET» către orchestrator; punctul rămâne NEVERIFICAT, fără presupuneri (fără conflict).

**Alte potriviri cu regulile scrise (fără conflict, doar de știut):**
- Limită de cuvinte: «Marcheaza slide-urile cu prea multe cuvinte» (rd. 38) e compatibilă cu GRESELI 7 și `verificare.md` §3b pct. 8 doar fără număr (în ciornă: «nu pui limită de cuvinte»). Sfatul din `abordare-noua/10` «maxim 2-3 propoziții» s-ar bate cu GRESELI 7; nu e folosit.
- `abordare-noua/10` rd. 10 «Swipe ->» și rd. 31 «Dar asta nu e tot…» se bat cu GRESELI 10 (rd. 16: doar «→» sau nimic) și cu `verificare.md` rd. 71 (re-hook prin conținut, nu prin anunț). Nu sunt folosite în ciorne.
- Diacritice: materialul ei e scris fără diacritice; regula în vigoare cere diacritice corecte (`verificare.md` rd. 57). Ciornele au diacritice. `abordare-noua/09` («Romana, fara diacritice») nu e aprobat (`preferinte.md` rd. 1574–1575: săptămâna asta regulile existente).
- Imagini: coperta nu există înainte ca ea să genereze (`reguli_imagini.md` rd. 6: «Echipa nu generează și nu vede imaginea până nu i-o trimite Andreea»). Un editor care «judecă coperta» nu poate face asta în lanțul dinaintea imaginilor; ciorna cere nota provizorie și «NEVERIFICAT» (GRESELI 24, rd. 30). O schimbare de copertă după generare înseamnă imagine nouă + `verificator-imagini` din nou (`reguli_imagini.md` §4; GRESELI 23); ciorna îl avertizează pe editor să spună costul și să nu propună poza reală ca rezervă (rd. 40).
- Hook: directorul îl alege (`CLAUDE.md`, «Hook-ul»); `arbitru.md` rd. 32 lasă «hook ales de director» la Andreea. Ciorna: propunerile pentru slide 1 merg la director (aviz); la Studio, la `creative-director`. Nu e specificat nicăieri cine are ultimul cuvânt dacă editorul și directorul nu se potrivesc: aici, cât timp verdictul e consultativ, hotărăște directorul, cu motivul în fișier.
- Regula 22: rândurile noi de caption nu repetă imaginile; ciorna trimite la `tone_of_voice.md` («Caption IG — regula unica») fără să copieze cifre (loc unic respectat).
- Vocabular de verdicte: TRAGE / APROAPE / NU TRAGE sunt cuvinte noi, lângă GATA / DE REPARAT, BUN / DE REFACUT, CORECT / FIDEL. «TRAGE» nu e «gata» (ciorna, 0.3 pct. 6; propus și în `orchestrator.md`).
- Nume: raportul `<continut>.editor.md` a fost numele raportului editorului retras (`agents-retrase/editor.md` rd. 50). Nu știu dacă există rapoarte vechi (n-am citit `outputs/`). Alternativă: `<continut>.editor-carusel.md`.

## 3. (a) Unde s-ar potrivi în lanț (3 variante + «doar la cererea ei»; NU aleg)

| Variantă | Unde | Avantaj | Cost |
|---|---|---|---|
| **A** | După `auditor-copywriting` GATA, înainte să genereze ea imaginile | Judecă textul final; se potrivește cu «ultima verificare» a ei | Orice rând schimbat refac `verificator-fapte` + `auditor-copywriting` pe tot textul (încă o rundă); auditorul nu mai e ultimul în timp (T1); coperta nu există încă, deci nota de la slide 1 e mereu provizorie |
| **B** | Înainte de `verificator-fapte` (după aviz de hook și citirea orchestratorului) | Schimbările vin înainte de verificatori, deci nu refac nimic în plus; auditorul rămâne ultimul | Textul nu e încă verificat de fapte (editorul doar semnalează); un pas în plus în fluxul simplu (T2); coperta nu există, nota la slide 1 provizorie |
| **C** | După ce ea a trimis coperta, pe copertă (după `verificator-imagini`) | Singura variantă cu coperta reală: judecă exact ce vede cititoarea | O schimbare de copertă = imagine nouă + `verificator-imagini` din nou (GRESELI 23); schimbările din caption/titlu TikTok refac `verificator-fapte` + `auditor-copywriting`; ajunge târziu |
| **D** | Doar la cererea ei (cum a rulat pe Mi 9; `abordare-noua/11` rd. 3) | Zero schimbări în lanț; se potrivește cu «săptămâna 7–13.12 rămân regulile existente» (`preferinte.md` rd. 1575) | Nu prinde automat; rămâne ca „părere în plus”, cum spune antetul fișierului 11 |
Combinație posibilă (neevaluată): B pe text + C pe copertă; costurile se adună. Până la analiza de după 13.12, doar D e compatibilă cu decizia ei din 07.12.

## 4. (b) Fișierele care s-ar schimba dacă intră în lanț (nimic aplicat)

**Comune, orice variantă (inclusiv D):**
1. NOU `.claude/agents/editor-carusel.md` = `propunere-editor-carusel/editor-carusel.agent.md`, fără cuvântul «CIORNĂ» din `description`.
2. NOU `.claude/skills/editor-carusel/SKILL.md` = `propunere-editor-carusel/editor-carusel.SKILL.md`, fără «CIORNĂ» și «neaprobată, neaplicată» din `description`.
3. `content_agent/CLAUDE.md`, «Rutare — obligatoriu», după fraza cu seria «Studio»: «**Editor de carusel (Andreea, 07.12.2026): «editor de carusel» / «verifică caruselul ca editor» / «trage sau nu trage» → agentul `editor-carusel`, cu cererea ei nemodificată, pe un carusel cu text pe imagini care are fișierul `…ecrane.md`; pentru postare, reel, stories și poză singură nu se folosește.**»
4. `content_agent/CLAUDE.md`, «Echipa ca agenti separati», primul paragraf, după `auditor-copywriting (…)`: «`editor-carusel` (din <data aprobării>, cerut de Andreea 07.12.2026: citește caruselul orb, ca o cititoare care derulează feed-ul, TikTok Photo Mode întâi, apoi Instagram; 7 puncte cu notă 1–5, verdict TRAGE / APROAPE / NU TRAGE; judecă și coperta când există; propune rânduri noi, nu le aplică; consultativ; regulile: `.claude/skills/editor-carusel/SKILL.md`).»
5. `content_agent/CLAUDE.md`, tabelul «Loc unic pentru reguli repetate», rând nou: «| Editorul de carusel (punctele, notele, verdictul, pachetul orb, ce nu face) | `.claude/skills/editor-carusel/SKILL.md` și fișa `.claude/agents/editor-carusel.md` (secțiunea 3); `CLAUDE.md` («Echipa ca agenti separati») doar îl rezumă |».
6. `content_agent/orchestrator.md`, «Rapoarte de verificare și executanți», bullet nou: «**Editorul de carusel (<data>):** primește DOAR (1) `<conținut>.ecrane.md`, (2) linia `TIP:` (și `recenzie: da`, dacă e cazul), (3) linia `PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri` (doar eticheta, copiată din brief), (4) coperta, dacă ea a trimis-o; nicio notă, nicio Fișă de surse, niciun brief. Raport: `<conținut>.editor.md` în `outputs/<tip>/_verificari/` (un singur raport, suprascris la reverificare). Verdictul lui (TRAGE / APROAPE / NU TRAGE) e consultativ și nu înlocuiește GATA al lui `auditor-copywriting`; nu spui «gata» pe baza lui.»
7. `content_agent/context/preferinte.md`: intrare datată (protocol, pasul 6; o face orchestratorul); `content_agent/context/abordare-noua/11-…md`: antetul «Nu e încă în lanțul agenților» se actualizează după aprobare (o face orchestratorul).

**Doar dacă ea decide B1 / B2:** B1 → `REGULI-COMUNE.md` §3, profilul strategic §2, `context/audience.md` (text exact: după decizia ei). B2 (dacă vrea pas obligatoriu) → `tone_of_voice.md` rd. 39 și `verificare.md` rd. 47 (text exact: după decizia ei).

**Variantă A (după auditor):**
- `CLAUDE.md`, «Echipa ca agenti separati», lanțul: după paragraful `auditor-copywriting` (…), înainte de «→ Andreea genereaza imaginile»: «→ (la carusele) **`editor-carusel`** (orb, consultativ), pe aceeași versiune GATA; dacă echipa aplică un rând propus, `verificator-fapte` și `auditor-copywriting` reverifică tot textul publicat, o singură dată».
- `GRESELI-CARE-NU-SE-REPETA.md` pct. 11, în paranteza `auditor-copywriting` … «ULTIMUL control»: «ULTIMUL control de reguli, limbă și logică»; apoi după «→ Andreea generează»: precedat de «→ (la carusele) `editor-carusel` (consultativ)»; pct. 12 și 14: se adaugă «(07.12: la carusele rulează apoi `editor-carusel`, consultativ)».
- `orchestrator.md` pct. 3c: după «chiar înainte să-i spui Andreei că poate genera imaginile» adaugă «(la carusele, urmat de `editor-carusel`, consultativ)».
- `.claude/skills/auditor-copywriting/SKILL.md` rd. 54 (0.5): «Ești ultimul control (de reguli, de limbă/logică și de copywriting) înainte de Andreea» → «… înainte de Andreea (la carusele, după tine poate rula `editor-carusel`, orb și consultativ; nu îți schimbă verdictul)»; la fel în `description`-ul `.claude/agents/auditor-copywriting.md` («Auditorul final … ultimul control»).
- `verificare.md` §6: rând nou «- [ ] **`editor-carusel`** (la carusele, consultativ) a dat verdictul, iar sugestiile au fost decise de echipă, cu motivul scris în fișier».
- `.claude/agents/agent-carusel.md` §4 «La reparație/revizie»: adaugă «raportul `…editor.md`, dacă există»; §5 «Ordinea»: după «→ `auditor-copywriting`» adaugă «→ (la carusele) `editor-carusel`».
**Variantă B (înainte de `verificator-fapte`):**
- `CLAUDE.md`, lanțul: după «→ il **citeste el ca un om care vede postarea prima oara**» și înainte de «→ **`verificator-fapte`**»: «→ (la carusele) **`editor-carusel`** (orb, consultativ); executantul aplică ce hotărăște echipa, o singură dată, înainte de verificatori».
- `GRESELI` pct. 11: «citești tu → (la carusele) `editor-carusel` (consultativ) → `verificator-fapte` → `auditor-copywriting`»; pct. 14: «(07.12: + `editor-carusel`, consultativ, înaintea lor)».
- `orchestrator.md` «Ce face» pct. 2: după «orchestratorul îl citește ca un cititor nou și notează ce a constatat» adaugă «apoi, la carusele, `editor-carusel`».
- `verificare.md` §6 și `agent-carusel.md` ca la A (ordinea: după citirea orchestratorului).
**Variantă C (pe copertă, după imagini):**
- `CLAUDE.md`, «Dupa ce Andreea genereaza imaginile»: după «ruleaza `verificator-imagini` … si transmite verdictul lui» adaugă «; la carusele, `editor-carusel` judecă apoi coperta generată împreună cu titlul și caption-urile (consultativ; o schimbare de copertă cere imagine nouă și `verificator-imagini` din nou)».
- `orchestrator.md` «Fluxul simplu: cine ce face», rândul «După ce Andreea trimite imaginile»: aceeași adăugire.
- `reguli_imagini.md` §5: nicio schimbare de reguli; editorul nu confirmă litere.
**Variantă D (doar la cererea ei):** doar punctele comune 1–7.
**Dacă verdictul devine BLOCANT (ea decide):** `.claude/agents/arbitru.md` §2 (lista picărilor) și `CLAUDE.md` «Problema importanta = BLOCANT» ar trebui să spună unde merge a doua picare a editorului; acum editorul nu e pe nicio listă.

## 5. (e) Observații la skill-ul ei, doar ce se bate cu regulile scrise
1. Public 18–25 (rd. 11, 30, 36) vs 24–35 → B1.
2. «Ultimul slide … spune clar ce să facă omul» (rd. 40) → B2.
3. «ultima verificare» (rd. 11) → T1. «Instagram» ca singură platformă (rd. 11) vs `REGULI-COMUNE.md` rd. 18 «TikTok + Instagram» (și direcția ei din 07.12 «ne bazam doar pe tiktok», neaplicată, sens neprecizat: `preferinte.md` rd. 1572). Ciorna: TikTok întâi, apoi Instagram, fără să excludă IG.
4. «Maxim 3 schimbari» (rd. 24, 52) → T3.
5. «intrebi» (rd. 11, 53) → T4.
6. «Daca o afirmatie nu are sursa, o semnalezi» (rd. 41): un editor orb nu are surse; poate semnala doar ce SUNĂ inventat, nu ce «nu are sursă». Ciorna: «DE VERIFICAT DE `verificator-fapte`» (observația 6 din cerere).
7. «Marcheaza slide-urile cu prea multe cuvinte» (rd. 38): cere precizarea «fără număr» (GRESELI 7).
8. Pragurile verdictului (rd. 43–47) sunt scrise pe 6 puncte; cu punctul 7 adăugat media se schimbă. Decizia ei: media pe 7 (ciorna) sau pe 6 cu punctul 7 separat.
9. Nota 1–5 nu are explicație în materialul ei; ciorna adaugă ancore (5 = nu schimbi nimic … 1 = nu funcționează), marcate «adăugat de echipă».
10. Verdict pozitiv «TRAGE» fără copertă văzută ar încălca GRESELI 24 (rd. 30); ciorna scrie «PROVIZORIU: coperta NEVERIFICATĂ».
11. Cifrele din ghidurile PDF și sfaturile din `abordare-noua/10` nu sunt folosite ca temei (nesursate: `abordare-noua/10` rd. 3; `preferinte.md` rd. 1579).
12. Fraza «ai 2 secunde la primul slide» (rd. 33) coincide cu regula existentă din `verificare.md` rd. 43–45; nu e conflict.

## 6. (d) Ce nu am putut verifica (NEVERIFICAT)
- **NEVERIFICAT** că textul din `verificare.md` rd. 81–155 (§3b) e identic cu copia din skill-ul `auditor-copywriting` (am citit doar copia).
- **NEVERIFICAT** dacă alte fișiere necitite (de ex. `prompts/README.md`, `sablon-PENTRU-ANDREEA.md`, `studio_campanie.md`, `director_marketing.md`) listează agenții sau lanțul și ar cere aceeași modificare; `Grep` arată că `auditor-copywriting` apare și în `studio_campanie.md` (4), `director_marketing.md` (1), `sablon-PENTRU-ANDREEA.md` (1), `limba_romana_beauty.md` (4), `beauty-editorial-strategy-v2.0.md` (5) și în fișele celorlalți executanți; la variantele A–C aceste locuri trebuie verificate (nu le-am citit).
- **NEVERIFICAT** dacă există rapoarte `….editor.md` ale editorului retras în `outputs/…/_verificari/` (nu citesc `outputs/`) și unde e raportul rulării pe Mi 9 (nu l-am găsit cu `Glob` pe `*mi-9*` în `carusele/_verificari/`; poate are alt nume).
- **NEVERIFICAT** că platforma încarcă un skill din `.claude/skills/editor-carusel/SKILL.md` cu doar `name` și `description` (cum au celelalte două) și că fișa poate cere skill-ul cu `Read`; am copiat tiparul `auditor-copywriting`.
- **NEVERIFICAT** în practică: ciornele nu au fost rulate pe un carusel real (nu am rulat agenți și nu am citit `outputs/`).
- **NEVERIFICAT** că `Read` poate citi imaginea copertei în mediul editorului (fișele celorlalți agenți cu aceleași `tools` presupun că da).
- Nu am verificat conținutul vreunui carusel (rolul meu: reguli).

## 7. Constatările, pe grupe
**Confirmate direct în sursă:** B1 (rd. citate), B2 (rd. citate), T1–T4 (rd. citate), suprapunerea din 2.1, existența editorului retras la 13.11 (`agents-retrase/editor.md` rd. 7), faptul că `abordare-noua/11` și `/10` și `/09` nu sunt în vigoare (antete rd. 3), lipsa verdictului «editor» din orice listă a lui `arbitru.md` (rd. 13, 31), regula «echipa nu vede imaginea până nu i-o trimite ea» (`reguli_imagini.md` rd. 6), decizia ei 07.12 «Lasam asa. Saptamana asta» (`preferinte.md` rd. 1575), rularea unică pe Mi 9, «verdict APROAPE, 3,3» (`preferinte.md` rd. 1582).
**Neconfirmate:** vezi secțiunea 6.
**Ipoteze (marcate ca atare):** (1) «18-25» din materialul ei poate fi o copie dintr-un șablon generic, nu o schimbare voită a publicului; nu o pot confirma. (2) Prin «ultima verificare» ea poate înțelege «ultima înainte să postez eu», nu «după auditor». (3) Observațiile duble cu auditorul vor fi mai rare dacă editorul rămâne orb și consultativ; nu e testat.
**Decizii care îi aparțin Andreei:** (1) publicul: 18–25 sau 24–35 (B1); (2) pas final obligatoriu sau după brief (B2); (3) locul în lanț: A / B / C / D / combinație; (4) trei verificări în loc de «două» (T2); (5) consultativ sau cu efect de BLOCANT (dacă blocant: și `arbitru.md`); (6) media pe 7 puncte sau pe 6 + punctul 7 separat; (7) maxim 3 schimbări sau toate (T3); (8) nume: agent/skill `editor-carusel` (convenția repo: numele skill = numele agentului) sau numele ei `verificare-carusel-beauty`; sufixul raportului `.editor.md` sau `.editor-carusel.md`; (9) când: după analiza de după 13.12 (`preferinte.md` rd. 1575) sau acum; (10) cine are ultimul cuvânt între editor și directorul de hook (ciorna: directorul).

## 8. Reguli verificate (✓ / ✗ / nu se aplică)
- GRESELI 1–4 (logică, ton, sens, recitire): ✓ ciornele sunt fraze întregi; nu am verificat conținut.
- GRESELI 5 (întrebări): ✓ în ciornă (T4); materialul ei ✗ (rd. 11, 53) → adaptat.
- GRESELI 6 / REGULI-COMUNE §1 (nimic inventat; dezvoltarea observațiilor nu se aplică fișei mele): ✓ ciornele interzic invenții.
- GRESELI 7 (fără limită de cuvinte): ✓ ciornă; ✓ materialul ei doar dacă fără număr.
- GRESELI 8 (toate defectele deodată): ✗ cu «maxim 3» → T3, rezolvat parțial în ciornă.
- GRESELI 10 (fără «Urmează…»): ✓ ciornă (skill 5.3).
- GRESELI 11 / 12 (lanț, auditor ultimul): ✗ la variantele A și C (T1); ✓ la B și D.
- GRESELI 14 («două verificări»): ✗ cu o a treia verificare (T2).
- GRESELI 22 (caption nu repetă imaginile): ✓ ciornă (skill 5.4, punctul 1).
- GRESELI 23–24 (imagini mărite; NEVERIFICAT ≠ bun): ✓ ciornă (copertă provizorie; nu confirmă litere).
- `REGULI-COMUNE.md` §2 (platforme): ✓ TikTok întâi, apoi IG; nu exclude IG.
- `REGULI-COMUNE.md` §3 (public): ✗ materialul ei (B1); ✓ ciornă (trimite la §3).
- `REGULI-COMUNE.md` §4 (citire + dovadă, «Reguli verificate»): ✓ în ciornă (fișă §6; skill 4.2 pct. 7).
- `REGULI-COMUNE.md` §5 (terminologie): ✓ ciornă (nu pune cuvinte de categorie noi).
- `REGULI-COMUNE.md` §6 (Studio): ✓ ciornă (pasul final nu se aplică; copertă la `creative-director`).
- `tone_of_voice.md` («Caption IG», «Hook-uri», întrebarea): ✓ ciornă trimite fără să copieze cifre; B2 ✗ pentru pasul obligatoriu.
- `verificare.md` §2 (Rolul postării, diacritice), §3, §5b: ✓ ciornă; B2 ✗ materialul ei.
- `reguli_imagini.md` §1, §4, §5, §6: ✓ ciornă (nu propune poza reală/variante, nu confirmă litere).
- `orchestrator.md` «Limite de rol» pct. 1, 9, 11: ✓ (editorul pornit doar de orchestrator; sugestiile le decide echipa).
- Pasul 0 (Fișa de surse): nu se aplică (editorul nu citește Fișa).
- Loc unic (dubluri): ✓ ciornele trimit la `tone_of_voice.md` și `REGULI-COMUNE.md` pentru cifre; lista «Ce NU faci» e doar în fișă (secțiunea 3), nu și în skill.
- Regula 14.11 (fișierul vechi se actualizează fără anunț): aplicată la T2 (nu BLOCANT); NU aplicabilă la B1/B2 (materialul ei nu e în vigoare).
- Nu am modificat nicio regulă și nu am atins `outputs/` sau `.claude/`: ✓.
