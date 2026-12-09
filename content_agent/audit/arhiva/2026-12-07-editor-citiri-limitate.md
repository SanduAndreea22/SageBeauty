# Audit de reguli, pasul 1 din protocol: `editor-carusel` citește doar fișa, skill-ul și pachetul (cu imaginile)

Data: 2026-12-07. Autor: `auditor-reguli`. Cererea: `content_agent/delegari/cereri/2026-12-07-auditor-reguli-editor-citeste-doar-fisa.md` (citită integral, nemodificată). Cuvintele ei (07.12): «agent agent ar trebui sa citeasca doar fisa cu promptul si skill lui atat» și «si bineinteles pozele sau fiserul din canva».
**Nu am modificat nicio regulă, fișă, plan, nimic din `.claude/` sau `outputs/`. Am scris doar acest raport.** Textele de mai jos sunt CIORNĂ, neaplicată: se aplică doar după pasul 3 (aprobarea ei pe text exact). Toate modificările sunt date vechi → nou pe TEXT, nu pe număr de rând (rândurile se mută când intră și schimbările din `audit/2026-12-07-pas-final-carusele.md`).

**VERDICT: CONFLICTE, fără BLOCANT.** Două conflicte reale cu fișiere vechi, ambele acoperite de decizia ei din 07.12 (fișierul vechi se actualizează, excepția din 14.11): ordinea de citire a tuturor agenților (secțiunea 3, K1) și «Canva (nicăieri)» din `reguli_imagini.md` §6 (K2). **Verificare incompletă** (secțiunea 6): nu dau CURAT.

## 0. Pe scurt
1. Azi editorul are de citit 9 surse (fișă rd. 7 și 15–16; skill rd. 15–23). Din ele îi trebuie ~14 fapte; le-am scris (secțiunea 2.B, blocul «0.2b») cu sursă și dată, ca skill-ul să stea singur.
2. Lista de citit devine: fișa, skill-ul și pachetul (ecrane, TIP, pas final, **toate paginile-imagine**). Nimic altceva, nici cu `Grep`/`Glob`.
3. Imaginile: toate paginile ca imagini. La copertă judecă oprirea din scroll; la restul, lizibilitatea pe telefon și ritmul vizual. Nu confirmă litere, diacritice, produse sau fața (rămân la `verificator-imagini`). Nu adaug un al 8-lea punct: judecata vizuală intră în punctele 1, 3 și 4, deci pragurile verdictului rămân neschimbate.
4. Cele trei observații din raportul de rulare sunt rezolvate (secțiunea 2.C). `CLAUDE.md` deja în context: problema dispare, fiindcă fișa nu mai cere citirea lui.
5. Riscul de dublă sursă există (blocul 0.2b e COPIE a unor reguli); propun rând în tabelul «Loc unic» din `CLAUDE.md` și comparație la pasul 5 (secțiunea 2.D).
6. În `orchestrator.md` NU există niciun rând pentru editor (am căutat «editor-carusel»: 0 rezultate; cele două potriviri pentru «editor» sunt «editor nativ»). Textul propus: secțiunea 4.
7. Compunere cu raportul pas final: schimbările mele ating aceleași rânduri ca S18 (skill rd. 34, fișă rd. 33); dau textul combinat (secțiunea 2.E).

## 1. Ce citește editorul azi și ce informație îi trebuie din fiecare sursă

Citirile de azi: fișă rd. 7 (GRESELI, `00`, `REGULI-COMUNE.md`, fișa, skill-ul), rd. 15–16 (lista din skill pasul 0.2) și skill rd. 15–23 (pasul 0.2: aceleași + `CLAUDE.md` două secțiuni, profil, `tone_of_voice.md`, `verificare.md` §2/§3/§5b, `reguli_imagini.md` §1/§5, `auditor-copywriting` 6.4–6.6). Raportul de rulare (`…produse-recumparate.editor.md` rd. 53, 57) arată că a citit parțial, pe rânduri, și că `CLAUDE.md` i-a venit din context.

| Sursa citită azi | Ce informație concretă îi trebuie, ca să lucreze fără s-o citească | Unde intră în blocul 0.2b (2.B) |
|---|---|---|
| `GRESELI-CARE-NU-SE-REPETA.md` (integral) | 4 (recitește ca om nou: e deja în skill 6.6); 5 (nu pune întrebări: deja în fișă 3.8); 6 și 16 (nu inventează; nu schimbă sensul); 7 (fără limită de cuvinte, fără prețuri pe imagini, o treime = țintă); 10 (fără «Urmează…»); 22 (caption/descriere nu repetă imaginile; titlul TikTok diferit); 24 (ce nu vede = NEVERIFICAT). Restul (1–3, 8–9, 11–15, 17–21, 23) nu e treaba lui | pct. 4, 6, 8, 12 |
| `00-CITESTE-ma.md` | Nimic: direcția 01–07 (rubrici, public, vizual) nu o aplică el; publicul vine din §3 | — |
| `REGULI-COMUNE.md` (integral) | §1 (lista «niciodată inventat»); §2 (platforme, fără comentariu fixat); §3 (public); §5 (cuvinte de categorie); §6 (fals-defecte la Studio). §4 (citire) nu-l mai privește, înlocuit de excepție (secțiunea 3) | pct. 1, 2, 8, 10 |
| `CLAUDE.md`, «Reguli de continut» | Ce înseamnă EXPERIENȚĂ / EDUCAȚIONAL / MIXT / STUDIO pentru rândurile pe care le propune (la EDUCAȚIONAL nu intră experiența ei). Fișa de surse nu o vede, deci nu-l privește | pct. 9 |
| `CLAUDE.md`, «Echipa ca agenti separati» | Doar: executantul aplică, directorul alege hook-ul, un rând schimbat reface `verificator-fapte` și `auditor-copywriting`. Sunt deja în skill 5.1 și 5.3; fișa 3.5–3.6 | nu e nevoie de bloc |
| `instagram_brand_strategy_profile.md` | Tonul (sincer, personal, «tu»), ce nu vrea (reclamă, corporatist, before/after senzaționalist, afirmații medicale, catalog de produse), «nu presupune colaborări/PR» (§2, §3, §6, §9) | pct. 14 |
| `tone_of_voice.md` | «Hook-uri»: ce e un hook și condițiile lui; «Caption IG — regula unică»: ce nu repetă, excepția recenziei (fără cifrele de lungime, emoji, hashtag: le verifică auditorul); «Întrebarea finală»: un pas, locul îl dă brief-ul; «Hook-uri la EDUCAȚIONAL» | pct. 3, 4, 5, 9 |
| `verificare.md` §2 | Hook = situație reală, înțeles în sub 2 secunde, hook și ultimul rând promit același lucru; «Rolul postării» (un singur pas); diacritice corecte | pct. 3, 5, 13 |
| `verificare.md` §3 | Firul; retenție (fără «Urmează…», slide 2 = răspuns util); re-hook prin conținut; compoziții diferite (13.10.2026) | pct. 6, 7 |
| `verificare.md` §5b | Titlu TikTok diferit de copertă; caption TikTok scurt (cifrele rămân la auditor) | pct. 4 |
| `reguli_imagini.md` §1, §5 | Echipa nu vede imaginea până nu o trimite ea; literele le confirmă `verificator-imagini`. Plus §2C (aceeași suprafață pe set), §4/§6 (fără poză reală ca rezervă, fără «variante», fără prompturi) | pct. 6, 12 |
| `auditor-copywriting`, 6.4–6.6 | Trei decizii ale ei care nu se marchează (titluri-etichetă, «se blenduiește», «makeup artiști», «fond») | pct. 11 |

Concluzie: din 9 surse, ce trebuie să știe încape în ~14 rânduri. Nimic din ce are nevoie nu cere să-și deschidă el vreun fișier.

## 2. Textul exact propus (vechi → nou)

### 2.A Fișa `.claude/agents/editor-carusel.md`

**F1. rd. 3 (`description`).**
Vechi: «Judecă și coperta (imaginea), când există. Citire ORBĂ: doar fișierul `…ecrane.md` și coperta.»
Nou: «Judecă imaginile caruselului, toate paginile, când există (coperta pentru oprirea din scroll; restul pentru lizibilitate pe telefon și ritm vizual). Citire ORBĂ și limitată: doar fișa lui, skill-ul lui și pachetul (fișierul `…ecrane.md`, liniile TIP și pas final, imaginile).»

**F2. rd. 7 (primul paragraf).**
Vechi: «Citește întâi, integral: content_agent/GRESELI-CARE-NU-SE-REPETA.md, content_agent/context/abordare-noua/00-CITESTE-ma.md, content_agent/REGULI-COMUNE.md și această fișă. Apoi citești integral, cu `Read`, `.claude/skills/editor-carusel/SKILL.md` și îl urmezi pas cu pas. Regulile, cele 7 puncte, verdictul, formatul răspunsului, citirile și validarea sunt în skill. Orchestratorul nu rulează skill-ul în locul tău.»
Nou: «Citești DOAR trei lucruri: această fișă, `.claude/skills/editor-carusel/SKILL.md` (integral, cu `Read`; îl urmezi pas cu pas) și pachetul pe care ți-l dă orchestratorul (secțiunea 4), inclusiv imaginile (Andreea, 07.12.2026: «agent agent ar trebui sa citeasca doar fisa cu promptul si skill lui atat» și «si bineinteles pozele sau fiserul din canva»). Nu deschizi alt fișier din repo și nu cauți în repo cu `Grep` sau `Glob`; `Write` îl folosești doar pentru raport. Faptele din regulile echipei de care ai nevoie sunt copiate în skill, la «0.2b Faptele de care ai nevoie», cu sursa și data lor. Regulile, cele 7 puncte, verdictul, formatul răspunsului și validarea sunt în skill. Orchestratorul nu rulează skill-ul în locul tău.»

**F3. rd. 14–17 (secțiunea 2, «Ordinea de citire»), înlocuită întreagă.**
Nou:
«## 2. Ordinea de citire
1. Această fișă și `.claude/skills/editor-carusel/SKILL.md`, integral.
2. Pachetul tău (secțiunea 4): `<conținut>.ecrane.md`, liniile TIP și pas final, apoi imaginile, toate paginile, în ordinea slide-urilor, deschise cu `Read` ca imagini.
3. Nimic altceva. Trimiterile la alte fișiere din fișă și din skill arată de unde vine un fapt scris acolo; nu sunt lecturi pentru tine.
4. Ce ai în context fără să-l fi deschis tu (de ex. `CLAUDE.md`, pus de sistem) nu e o lectură a ta: în raport îl treci la «în context, nedeschis», nu la «citit integral». Regulile tale sunt cele din fișă și skill. Dacă o regulă din context se bate cu fișa sau cu skill-ul, nu alegi singur: scrii «BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>».
5. Dacă ți se pare că lipsește o regulă pentru ce judeci, o scrii în raport la «LIPSEȘTE DIN PACHET / REGULĂ NEACOPERITĂ»; nu o cauți în repo.»

**F4. rd. 12 (1.3).**
Vechi: «Publicul: cel din `REGULI-COMUNE.md` §3.»
Nou: «Publicul: cel de la skill, «0.2b Faptele de care ai nevoie», punctul 1.»

**F5. rd. 22 (3.3).**
Vechi: «Nu verifici imaginile față de pozele reale și nu confirmi litere sau diacritice pe imagine (le face `verificator-imagini`, cu decupaje mărite; GRESELI 23–24). Despre copertă judeci doar ce vede o cititoare în 2 secunde.»
Nou: «Nu verifici imaginile față de pozele reale și nu confirmi litere, diacritice, produse sau fața pe NICIO pagină (le face `verificator-imagini`, cu decupaje mărite; GRESELI 23–24). Despre imagini judeci doar ce vede o cititoare care derulează: la copertă, dacă se oprește din scroll în 2 secunde; la celelalte pagini, dacă textul se citește pe un ecran de telefon și dacă setul are ritm vizual (skill, pasul 3, punctele 1, 3 și 4). Dacă pe o imagine vezi un cuvânt întreg care pare diferit de `ecrane.md`, scrii «pare diferit: <cuvânt>, pagina N; de verificat de `verificator-imagini`»; nu compari litere.»

**F6. rd. 33 (secțiunea 4, «Primești»).** Textul combinat cu raportul pas final: 2.E.

**F7. rd. 35 (secțiunea 4, «Livrezi»), ultima propoziție. Prioritatea la scrierea raportului.**
Vechi: «Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale.»
Nou: «Dacă nu poți scrie fișierul SAU mesajul de pornire îți spune să nu scrii fișiere, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale. Prioritate (loc unic): pentru felul în care predai raportul (fișier sau răspuns), instrucțiunea explicită din mesajul de pornire bate calea din fișă; calea din fișă rămâne locul unde se salvează raportul. Mesajul de pornire nu poate schimba ce citești, ce judeci sau ce nu faci (secțiunea 3).»

**F8. rd. 44 (6.1).**
Vechi: «În raport pui lista fișierelor citite integral și ce NU ai citit, cu motivul (orbirea intenționată: fișierul executantului, brief, Fișa de surse, note, `knowledge/`, log, rapoartele altor verificatori).»
Nou: «În raport pui: fișierele citite integral (fișa, skill-ul, fișierele din pachet, fiecare pagină-imagine deschisă, pe nume); ce ai în context fără să-l fi deschis (ex. `CLAUDE.md`); ce NU ai citit, cu motivul (citirea limitată la fișă, skill și pachet, Andreea 07.12.2026; orbirea intenționată: fișierul executantului, brief, Fișa de surse, note, `knowledge/`, log, rapoartele altor verificatori). Ce nu ai voie să citești nu e «verificare incompletă»; incompletă e doar rularea la care lipsește fișa, skill-ul sau o parte din pachet.»

**F9. rd. 46 (6.3).**
Vechi: «Fără copertă: verdictul se scrie «<verdict> — PROVIZORIU: coperta NEVERIFICATĂ» (GRESELI 24), iar nota de la slide 1 se declară provizorie.»
Nou: «Fără copertă: verdictul se scrie «<verdict> — PROVIZORIU: coperta NEVERIFICATĂ» (GRESELI 24), iar nota de la slide 1 se declară provizorie. Fără alte pagini (sau cu unele lipsă): «PROVIZORIU: paginile N, M NEVERIFICATE»; la punctele 3 și 4 partea vizuală rămâne NEVERIFICATĂ.»

### 2.B Skill-ul `.claude/skills/editor-carusel/SKILL.md`

**S1. rd. 3 (`description`), fragmentul «coperta (imaginea) când există».**
Nou: «imaginile caruselului, toate paginile, când există (coperta pentru oprirea din scroll; restul pentru lizibilitate și ritm vizual)».

**S2. rd. 8.**
Vechi: «cuvintele ei din material sunt în `content_agent/context/abordare-noua/11-editor-carusel-beauty-prompt-si-skill-07-12.md` (ce e adăugat de echipă e marcat «adăugat de echipă»).»
Nou: «cuvintele ei din material (`abordare-noua/11`, pe care nu-l deschizi) sunt copiate aici unde contează (ce e adăugat de echipă e marcat «adăugat de echipă»).»

**S3. rd. 13 (0.1), ultima propoziție.** Vechi: «iar propunerile pentru copertă merg la `creative-director`.» Nou: «iar propunerile pentru copertă și pentru imagini merg la `creative-director`.» (Compatibil cu S18: «Rd. 13 rămâne» privește altă parte a rândului.)

**S4. rd. 15–23 (0.2), înlocuit întreg.**
Nou: «### 0.2 Citirile (Andreea, 07.12.2026: «agent agent ar trebui sa citeasca doar fisa cu promptul si skill lui atat» și «si bineinteles pozele sau fiserul din canva»)
Citești DOAR: fișa ta, acest skill (integral, cu `Read`, la începutul fiecărei rulări) și pachetul din pasul 1, inclusiv imaginile. Nu deschizi alt fișier din repo, nici cu `Grep` sau `Glob`. Faptele de care ai nevoie din regulile echipei sunt la 0.2b, cu sursa și data lor. Trimiterile din acest skill la alte fișiere (`tone_of_voice.md`, `verificare.md`, `REGULI-COMUNE.md`, GRESELI etc.) arată de unde vine un fapt; nu sunt lecturi. Ce ai în context fără să-l fi deschis (ex. `CLAUDE.md`) nu e o lectură a ta și nu îți dă reguli în plus. Dacă ceva din ce judeci nu e acoperit de 0.2b, scrii la «LIPSEȘTE DIN PACHET / REGULĂ NEACOPERITĂ»; nu cauți în repo.»

**S5. NOU, imediat după 0.2: blocul «0.2b».**
«### 0.2b Faptele de care ai nevoie (COPIE a regulilor echipei; locul unic al fiecărei reguli e sursa citată, nu acest bloc)
Dacă o sursă se schimbă, blocul se actualizează în același lot de modificări (`CLAUDE.md`, «Loc unic pentru reguli repetate»). Dacă ce vezi în pachet se bate cu un rând de aici, nu alegi singur: scrii «BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>».
1. **Publicul:** femei 24–35 ani, din România, interesate de beauty și cumpărături inteligente; publicul actual al contului nu e cel ideal, judeci pentru cel prioritar (Andreea, 14.11.2026; `REGULI-COMUNE.md` §3).
2. **Platforme:** TikTok (Photo Mode) și Instagram (feed); fără Threads; fără comentariu fixat pe TikTok; trimiterea la Instagram doar în bio și caption (`REGULI-COMUNE.md` §2; decizia din 27.09.2026). Tu citești TikTok întâi, apoi Instagram (fișa, aprobată 07.12.2026).
3. **Hook** = rândul de pe copertă (una, cel mult două propoziții scurte) care o face pe cititoare să se oprească: o situație în care publicul se recunoaște, adevărată și livrată în carusel; se înțelege în mai puțin de 2 secunde, fără context; fără clickbait, fără promisiuni nerealiste, fără majuscule strigate sau presiune, fără introduceri de tip «Salut fetelor» (`tone_of_voice.md`, «Hook-uri»; Andreea, 30.09.2026 și 17.11.2026; `verificare.md` §2). Hook-ul și ultimul rând promit același lucru.
4. **Caption** = textul de sub postare (Instagram) și titlul + textul de pe TikTok. Nu repetă textul de pe imagini (nici coperta, nici un rezumat al slide-urilor) și aduce altceva: contextul sau motivul de salvat (Andreea, 16.10.2026, GRESELI 22; `tone_of_voice.md`, «Caption IG — regula unică»). Excepție: caruselul de recenzie de produs (`recenzie: da`): două propoziții, a doua spune ce primește (Andreea, 14.10.2026, confirmat 17.11.2026). Titlul TikTok e o formulare scurtă, diferită de copertă. Lungimea, hashtag-urile și emoji le verifică `auditor-copywriting`: tu nu le numeri; un rând nou de caption înlocuiește o frază cu o frază, fără propoziții, hashtag-uri sau emoji în plus.
5. **Pas final** = o singură acțiune cerută cititoarei (a salva, a trimite unei prietene, a comenta, a răspunde la întrebare), într-un singur loc: ultimul slide SAU caption; locul îl dă linia din pachet; cum judeci: pasul 3, punctul 5 (`verificare.md` §2, «Rolul postării»; `tone_of_voice.md`, «Întrebarea finală»; Andreea, 30.09.2026 și 14.11.2026).
6. **Pe imagini:** fără «Urmează…» / «în slide-ul următor» (doar «→» sau nimic; Andreea, 11.10.2026, GRESELI 10); fără prețuri pe imagini și fără limită de cuvinte pe slide; o treime din imagine e țintă, nu limită (GRESELI 7, `identitate_vizuala.md` pct. 4, 22.10.2026); aceeași suprafață/fundal pe toate slide-urile, compozițiile variază (`reguli_imagini.md` §2C; `verificare.md` §3, 13.10.2026).
7. **Slide 2 dă un răspuns util complet; interesul vine din conținut, nu din anunțuri scrise pe imagine** (Andreea, 11.10.2026; `verificare.md` §3, «Retenție»).
8. **Nu se inventează niciodată, nici de tine în rândurile noi:** prețuri; produse; ce conține produsul (ingrediente, formulă, beneficii); cifre și rezultate măsurate; afirmații medicale; păreri ale altor persoane. Nu adaugi experiențe ale ei care nu sunt în text (Andreea, 12–13.10 și 21–22.10.2026; `REGULI-COMUNE.md` §1; GRESELI 6, 16). Folosești exact numele de produs și cuvintele de categorie din textul primit; nu pui un cuvânt de categorie nou (`REGULI-COMUNE.md` §5, Andreea 25.10.2026).
9. **Tipul (linia TIP):** la EDUCAȚIONAL nu propui rânduri cu experiența ei sau cu «eu / la mine» și nu propui hook-uri de tip Confesiv, Transformare, «Ce n-aș mai cumpăra / ce aș face diferit», «Dacă ar trebui să încep de la zero» (`tone_of_voice.md`, «Hook-uri la EDUCAȚIONAL»; `CLAUDE.md`, «Reguli de conținut» pct. 2; Andreea, 13.10.2026). La EXPERIENȚĂ / MIXT păstrezi vocea din text, fără experiențe noi.
10. **La TIP: STUDIO** nu raportezi ca defecte: «ultimul slide = acțiune», «slide 2 = răspuns util complet», «hook = situație reală» (`REGULI-COMUNE.md` §6, Andreea 12.11.2026).
11. **Decizii ale ei care nu se marchează:** titlurile-etichetă cu un substantiv urmate de explicație («SPF-ul.», «Primerul.», «Sebumul.») sunt acceptate (Andreea, 15.11.2026); «se blenduiește» și «makeup artiști» sunt alegerile ei; «fond» pentru «fond de ten» e curent (`auditor-copywriting`, pașii 6.4–6.6; pentru ultimele trei, data nu apare în sursă).
12. **Ce nu vezi = NEVERIFICAT, niciodată «bun»** (Andreea, 16.10.2026, GRESELI 24). Echipa nu vede imaginea până nu o trimite Andreea (`reguli_imagini.md` §1). Literele de pe imagine le confirmă `verificator-imagini` (GRESELI 23). Poza reală nu se propune ca rezervă, nu se propun «variante» de imagine, nu se scriu prompturi (`reguli_imagini.md` §4, §6; Andreea, 04.10.2026).
13. **Diacritice corecte** în rândurile noi (`verificare.md` §2).
14. **Ton și contul:** sincer, entuziast, personal, natural, prietenos; cu «tu»; fără ton de reclamă sau corporatist; contul nu vinde nimic; nu presupui colaborări sau produse PR dacă ea nu le-a spus; fără before/after senzaționalist; fără afirmații medicale (profilul strategic §3, §6, §9; Andreea, 06.10.2026; afirmațiile medicale: 22.10.2026).»

**S6. rd. 34 (1.1, punctul 4).** Textul combinat: 2.E.

**S7. rd. 35 (1.2).** Vechi: «Citești ca o româncă din publicul din `REGULI-COMUNE.md` §3, care dă scroll și nu o cunoaște pe Andreea.» Nou: «Citești ca o româncă din publicul de la 0.2b, punctul 1, care dă scroll și nu o cunoaște pe Andreea.»

**S8. rd. 37 (1.4).** Se adaugă după ultima propoziție: «Fără celelalte pagini (sau cu unele lipsă): spui care lipsesc; la punctele 3 și 4 judeci doar textul din `ecrane.md` pentru ele, partea vizuală e NEVERIFICATĂ, iar verdictul se scrie «<verdict> — PROVIZORIU: paginile N, M NEVERIFICATE». Cu coperta văzută, dar fără celelalte pagini, nota de la punctul 1 nu e provizorie. Dacă primești doar un link sau un id de design Canva, nu poți deschide designul: scrii «LIPSEȘTE DIN PACHET: PNG-urile, câte unul pe pagină».»

**S9. NOU, 1.5.** «1.5 Imaginile nu înlocuiesc textul: `ecrane.md` rămâne textul exact. Dacă pe o imagine vezi un cuvânt întreg care pare diferit de `ecrane.md`, scrii într-o linie «pare diferit: <cuvânt>, pagina N; de verificat de `verificator-imagini`». Nu compari litere, diacritice, produse sau fața (GRESELI 23–24). Nu poți simula exact un telefon: «se citește pe telefon» e o estimare, scrie-o ca atare.»

**S10. rd. 41 (2.2) și rd. 42 (2.3).** În 2.3, după «citești slide-urile în ordine, fiecare singur»: «(textul din `ecrane.md` împreună cu imaginea lui)».

**S11. rd. 47 (pasul 3, punctul 1).**
Vechi: «Se potrivește publicului din `REGULI-COMUNE.md` §3? **Coperta (adăugat de echipă):** când imaginea există, judeci și imaginea: titlul se citește pe ea pe un telefon, ochiul are un singur loc unde să se uite, imaginea susține promisiunea din titlu și nu o contrazice. Nu judeci fidelitatea produselor și nu confirmi litere (`verificator-imagini`; fișa, secțiunea 3, pct. 3). Titlul TikTok trebuie să fie într-o formulare diferită de copertă (GRESELI 22). Fără copertă: nota e PROVIZORIE (1.4).»
Nou: «Se potrivește publicului de la 0.2b, punctul 1? **Coperta (adăugat de echipă):** când imaginea există, judeci și imaginea: titlul se citește pe ea pe un telefon, ochiul are un singur loc unde să se uite, imaginea susține promisiunea din titlu și nu o contrazice. Nu judeci fidelitatea produselor și nu confirmi litere (`verificator-imagini`; fișa, secțiunea 3, pct. 3). **Titlul TikTok (și începutul caption-ului) îl citești lângă copertă, cum apar în feed:** dacă spun aproape același lucru în aceleași cuvinte, o scrii ca observație la acest punct («în feed, cititoarea vede de două ori același rând»). Regula GRESELI 22 ca ✓/✗ o verifică `auditor-copywriting`, nu tu: nu o treci în «Reguli verificate» și nu o numeri în cele 3 schimbări decât dacă scade oprirea din scroll. Fără copertă: nota e PROVIZORIE (1.4).»

**S12. rd. 51 (punctul 3), la sfârșit.** Adaugă: «**Pe imagini (adăugat de echipă):** textul se citește pe un ecran de telefon (mărime, contrast cu fundalul, nu se pierde peste fața sau produsele din poză); marchezi pagina și ce nu se citește confortabil. Nu confirmi litere. Aici judeci ce se vede; lungimea textului ca text o judecă `auditor-copywriting`, înainte de imagini.» Și înlocuiește «(GRESELI 7; `verificare.md` §3b, punctul 8)» cu «(0.2b, punctul 6)».

**S13. rd. 53 (punctul 4), la sfârșit.** Adaugă: «**Ritm vizual (adăugat de echipă):** paginile se citesc ca un set (aceeași suprafață/fundal, 0.2b punctul 6), dar compozițiile variază; marchezi două pagini aproape identice la rând sau o pagină în care ochiul nu știe unde să se uite. Nu ceri alt stil, nu ceri «variante» și nu scrii prompturi; spui doar ce nu merge, pe pagina N.»

**S14. rd. 87–91 (5.2, 5.3, 5.4), trimiterile.** 5.2: «(`REGULI-COMUNE.md` §1; GRESELI 6, 16)» → «(0.2b, punctul 8)»; «(`REGULI-COMUNE.md` §5)» → «(0.2b, punctul 8)»; «(deciziile din `auditor-copywriting`, 6.4–6.6)» → «(0.2b, punctul 11)». 5.3: «după `tone_of_voice.md`, «Hook-uri» (situație pe care … presiune)» → «după 0.2b, punctul 3 (și punctul 9 la EDUCAȚIONAL)». 5.4: «exact după `tone_of_voice.md` («Caption IG — regula unica»), fără cifre copiate aici; titlul TikTok diferit de copertă (GRESELI 22)» → «după 0.2b, punctul 4 (fără cifre copiate aici)». Scop: un singur loc în skill pentru fiecare fapt.

**S15. rd. 90 (5.5). Costul unei schimbări de text de pe imagine.**
Vechi: «Un rând nou care schimbă textul de pe copertă cere o imagine nouă și o nouă verificare de imagini dacă imaginea e deja generată: spui asta într-o jumătate de propoziție, ca să știe echipa costul.»
Nou: «Un rând nou care schimbă textul de pe o imagine (copertă sau altă pagină) cere o imagine nouă (generată de Andreea sau reexportată din Canva) și o nouă verificare de imagini, dacă imaginea există deja: spui asta într-o jumătate de propoziție, ca să știe echipa costul.» (Raportul de rulare, schimbarea 1, spune deja «Canva trebuie reexportat»; skill-ul de azi vorbește doar de «generată».)

**S16. Pasul 4.2, punctul 7 (Evidența).** După «fișierele citite integral;» adaugă «paginile-imagine deschise, pe nume; ce ai în context fără să-l fi deschis;».

**S17. Pasul 6.**
- 6.1 vechi: «Ai citit skill-ul integral și lista din 0.2? Dacă nu, «verificare incompletă» și fără verdict.» Nou: «Ai citit fișa, skill-ul integral și pachetul, inclusiv toate paginile-imagine? Dacă lipsește fișa, skill-ul sau o parte din pachet, «verificare incompletă» și fără verdict (paginile lipsă: 1.4).»
- 6.3 vechi: «Coperta: ai judecat-o (și spui ce ai văzut) sau ai scris explicit «PROVIZORIU: coperta NEVERIFICATĂ»? N-ai confirmat nicio literă sau vreun produs din imagine.» Nou: «Imaginile: ai judecat coperta (și spui ce ai văzut) și celelalte pagini (lizibilitate, ritm) sau ai scris explicit care pagini sunt NEVERIFICATE? N-ai confirmat nicio literă, niciun produs și nicio față din imagini.»
- 6.7: adaugă «Dacă nu poți scrie fișierul sau mesajul de pornire spune să nu scrii, raportul complet e răspunsul tău (fișa, secțiunea 4).»

### 2.C Observațiile din raportul de rulare, rezolvate
1. **`CLAUDE.md` deja în context** (raport rd. 53): cu lista «doar fișa, skill-ul, pachetul» problema dispare, fiindcă fișa nu-l mai cere. Rămâne faptul că sistemul îl pune în context; F3 pct. 4 și S4 spun ce face agentul (nu-l raportează ca «citit», nu preia reguli din el, conflict = BLOCANT).
2. **Scrierea raportului: fișier vs regula rulării** (rd. 54): F7. Prioritatea e a mesajului de pornire, doar pentru felul predării. De unde vine «regula rulării» (mesajul orchestratorului sau o constrângere a mediului) nu pot confirma: NEVERIFICAT. `orchestrator.md` rd. 64 spune deja «Dacă un agent nu poate scrie fișierul, își dă raportul COMPLET în răspuns»; dacă vrei aceeași formulare pentru toți agenții, în același rând «nu poate scrie» → «nu poate sau nu are voie să scrie». Pentru editor, F7 e suficient.
3. **Granița titlu TikTok / GRESELI 22** (rd. 56): S11. Editorul îl vede ca o cititoare (două rânduri la fel în feed), nu ca regulă ✓/✗. Verificarea regulii rămâne la `auditor-copywriting` (skill-ul lui, 4.16: «titlul TikTok diferit de copertă»; `verificare.md` §5b). Ce aplică el din GRESELI 22 e la rândurile LUI noi (0.2b pct. 4). Dacă ea vrea ca editorul să nu pomenească deloc titlul TikTok, se scoate propoziția din S11 (decizia ei).
4. **Citiri parțiale pe rânduri** (rd. 57): dispar, fiindcă nu mai citește nimic în afară de fișă, skill și pachet.

### 2.D Dubla sursă: risc și cum rămâne actualizabil
- **Riscul (confirmat):** blocul 0.2b repetă fapte din `REGULI-COMUNE.md` §1–§3, §5–§6, `tone_of_voice.md`, `verificare.md`, `reguli_imagini.md`, GRESELI 6/7/10/16/22/24 și profil. `CLAUDE.md`, «Loc unic pentru reguli repetate», le dă un loc unic fiecăreia; blocul ar fi o a doua sursă care poate rămâne în urmă. Cea mai expusă e vârsta publicului: în `preferinte.md` rd. 1586 stă «Agentul și skill-ul nu scriu nicio vârstă (trimit la §3)»; cererea de acum o înlătură (un pointer la §3 nu poate fi urmat de un agent care nu citește §3), deci intrarea rămâne de actualizat după aprobare (orchestrator).
- **Cum rămâne actualizabil (propunere):**
  1. Antetul blocului spune «COPIE» și fiecare fapt are sursa și data lui (S5).
  2. Rând nou în tabelul «Loc unic» din `CLAUDE.md`, după rândul «Tabelul perechilor de ecrane» (după rd. 135), modelat pe rândul «Cele 11 puncte de copywriting (copiate și în skill-ul …)» (rd. 134):
     «| Faptele din regulile echipei copiate în skill-ul `editor-carusel` (blocul «0.2b Faptele de care ai nevoie»; agentul nu citește sursele, Andreea 07.12.2026) | Sursa fiecărui fapt, scrisă în bloc (`REGULI-COMUNE.md` §1, §2, §3, §5, §6; `tone_of_voice.md`; `verificare.md` §2, §3; `reguli_imagini.md` §1, §2C, §4; GRESELI 6, 7, 10, 16, 22, 24; profilul strategic); skill-ul e copie; la schimbarea unei surse listate, blocul se actualizează în același lot, iar `auditor-reguli` îl compară cu sursele la pasul 5 al protocolului |»
  3. La pasul 1 al fiecărui protocol care atinge una dintre aceste surse, `auditor-reguli` verifică dacă blocul 0.2b trebuie atins și îl pune în lista fișierelor atinse.
  4. După aplicare, rularea mea (pasul 5) compară blocul rând cu rând cu sursele și scrie în raport data comparației; abia atunci blocul poate purta mențiunea «verificat față de surse la <data>». Nu o scriu acum, fiindcă nu e încă adevărată.
- **Alternativă respinsă:** blocul în pachet (orchestratorul îl lipește la fiecare rulare). Mută duplicatul în `orchestrator.md`, iar Andreea a cerut doar fișă, skill și intrări.
- **Verificat în sursă:** nu am copiat în bloc nicio cifră a unei reguli (hashtag-uri, emoji, număr de propoziții), tocmai ca să nu existe cifre care să se desincronizeze; cele de format le verifică `auditor-copywriting`, nu editorul (fișa, 3.4).

### 2.E Compunerea cu `audit/2026-12-07-pas-final-carusele.md` (S18; neaplicat, decizia ei D7 încă deschisă)
S18 schimbă eticheta (punctul 3 din pachet) și rândurile 34, 57, 74, 98 din skill și 33 din fișă. Schimbările mele ating rd. 34 / 33 în punctul (4), nu în (3). Cele două se compun astfel (aplicare pe text):
- **Dacă S18 NU se aprobă (eticheta rămâne `PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri`):**
  - **Skill rd. 34 (1.1), nou:** «1.1 Intrarea ta e DOAR: (1) fișierul `<conținut>.ecrane.md` (titlul și textul exact de pe fiecare slide, caption IG, titlu și caption TikTok, hashtag-uri); (2) linia `TIP:` și, dacă e cazul, `recenzie: da`; (3) linia `PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri` (doar eticheta, fără brief și fără motiv); (4) imaginile caruselului, TOATE paginile, câte un fișier în ordinea slide-urilor (slide 1 = coperta), cu calea exactă a fiecăruia: pozele generate de Andreea (copiate de orchestrator lângă conținut) sau exportul PNG din Canva, câte un PNG pe pagină (ex. `canva-slide1.png … canva-slideN.png`); le deschizi cu `Read`, pe rând, ca imagini.»
  - **Fișă rd. 33 (secțiunea 4):** la fel, cu «(doar eticheta, fără brief)».
- **Dacă S18 se aprobă:** punctul (3) devine «(3) linia `PAS FINAL: ultimul slide / caption` (doar eticheta locului, fără brief și fără motiv)»; punctul (4) rămâne ca mai sus. Restul schimbărilor S18 (rd. 57, 74, 98; fișă rd. 33 pentru etichetă) nu se ating cu ale mele.
- **Blocul 0.2b, punctul 5** e scris fără «nicăieri» și fără «obligatoriu», ca să fie valabil în ambele cazuri: «locul îl dă linia din pachet; cum judeci: pasul 3, punctul 5». Nu pre-decide D3, D4, D5 din raportul pas final (număr de întrebări, caption de o frază, variația acțiunii): am scos intenționat «numărul întrebărilor nu e limitat» (14.11) din bloc.
- **Alt punct de atenție:** S18 și ciorna mea schimbă amândouă fișiere aprobate de ea azi (`preferinte.md` rd. 1585); fiecare cere aprobarea ei pe text. Ordinea aplicării nu contează dacă se aplică pe text.

## 3. Conflicte

**K1. (nu BLOCANT; fișierele vechi se actualizează) Ordinea unică de citire și «citire integrală» vs «doar fișa și skill-ul».**
- A (vechi): «**Ordinea unică de citire** … 1. `GRESELI-CARE-NU-SE-REPETA.md` → 2. `context/abordare-noua/00-CITESTE-ma.md` (… citit de toți agenții …) → 3. `REGULI-COMUNE.md` (… citit de toți agenții) → 4. fișa agentului … ceilalți agenți citesc doar secțiunile din fișa lor: «Reguli de continut» și «Echipa ca agenti separati» → 5. profilul strategic» (`content_agent/CLAUDE.md` rd. 7); «Citește asta PRIMA, înainte de orice alt fișier» (`GRESELI-CARE-NU-SE-REPETA.md` rd. 5); «Reguli comune — citite de TOȚI agenții» (`REGULI-COMUNE.md` rd. 1) și §4: «Înainte să lucrezi citești INTEGRAL … propria fișă, GRESELI, `00-CITESTE-ma.md` … acest fișier ȘI documentele sau secțiunile obligatorii din lista din fișa ta» + «Condiție obligatorie: nicio regulă nu se ignoră doar pentru că documentul în care se află nu e pe lista ta» + «dacă n-ai citit tot ce se aplică, raportul spune «verificare incompletă» și NU dai verdictul final» (`REGULI-COMUNE.md` rd. 24); rândul din tabel «Citire integrala + dovada … fisele trimit acolo» (`CLAUDE.md` rd. 114).
- B (nou, Andreea 07.12): «agent agent ar trebui sa citeasca doar fisa cu promptul si skill lui atat» + «si bineinteles pozele sau fiserul din canva» (`preferinte.md` rd. 1587–1588, intrare confirmată de orchestrator).
- **Statut:** B e din 07.12, deci mai nouă decât toate rândurile A (GRESELI 11–12.10; `REGULI-COMUNE.md` §4 rescris 25.10; ordinea unică 26.10). Excepția din 14.11 («dacă o regulă din oricare fișier spune altceva decât … o decizie a ei din 14.11 încoace din `context/preferinte.md`, fișierul vechi se actualizează», GRESELI rd. 3) se aplică: **nu e BLOCANT**; fișierele vechi se actualizează după aprobarea textului ei (pasul 3).
- **«Ultima regulă a ei» despre «fiecare să citească ce are nevoie» (`preferinte.md` rd. 1568, 07.12): acoperă parțial.** Rd. 1568 spune «eu as vrea sa mai simplificam dar vedem cand» și «ca fiecare sa citeasca ce are nevoie», iar intrarea notează «Neaplicat; se face la cererea ei, prin protocolul». Deci e un principiu cu «vedem când», nu o decizie de aplicat tuturor agenților. Pentru **editor**, decizia e explicit rd. 1587–1588 (07.12): doar fișa, skill-ul și imaginile. Concluzie: excepția se scrie **doar pentru `editor-carusel`** și nu se extinde la alți agenți. Extinderea generală așteaptă cererea ei.
- **Unde se scrie excepția (text exact):**
  1. `content_agent/REGULI-COMUNE.md` §4 (rd. 24), după propoziția care se termină «… textul slide-urilor și caption-urile.» (excepția lui `auditor-copywriting`), se adaugă:
     «**Excepție: `editor-carusel`** (Andreea, 07.12.2026: «agent agent ar trebui sa citeasca doar fisa cu promptul si skill lui atat» și «si bineinteles pozele sau fiserul din canva»; `preferinte.md`, 07.12) citește DOAR fișa lui, skill-ul lui și pachetul orb (fișierul de ecrane, liniile TIP și pas final, imaginile caruselului, toate paginile); nu citește `GRESELI-CARE-NU-SE-REPETA.md`, `00-CITESTE-ma.md`, acest fișier sau `CLAUDE.md`. Faptele de care are nevoie sunt copiate în skill-ul lui («0.2b Faptele de care ai nevoie»), cu sursa și data lor. La el, «verificare incompletă» înseamnă doar că lipsește fișa, skill-ul sau o parte din pachet, iar condiția «nicio regulă nu se ignoră» se aplică regulilor din fișă și skill. Excepția nu se extinde la alți agenți.»
  2. `content_agent/CLAUDE.md` rd. 7 (blocul «Ordinea unică de citire»), la sfârșitul blocului, după propoziția cu `STARE.md`:
     «**Excepție: `editor-carusel` citește doar fișa, skill-ul și pachetul lui, cu imaginile (Andreea, 07.12.2026); `REGULI-COMUNE.md` §4.**»
  3. `content_agent/GRESELI-CARE-NU-SE-REPETA.md` rd. 5, după «Citește asta PRIMA, înainte de orice alt fișier.»:
     «(Excepție: `editor-carusel`, ale cărui reguli din acest fișier sunt copiate în skill-ul lui; `REGULI-COMUNE.md` §4.)»
     Rd. 5 nu e un citat al ei, dar GRESELI e fișierul pe care-l citește întâi orice agent și pe care îl citează ea; propun să ceară aprobarea explicită, ca orice atingere a lui.
  4. Opțional, `REGULI-COMUNE.md` rd. 3 (intro «Ordinea de citire»): după «vezi secțiunea 4» adaugă «(excepție `editor-carusel`: secțiunea 4)». Dacă nu se pune, rd. 24 acoperă oricum.
  5. `CLAUDE.md` rd. 114 (rândul «Citire integrala + dovada» din tabel): «… variantele de rol raman in `research` si in skill-ul `auditor-copywriting` (pasul 1)» → adaugă «și la `editor-carusel` (fișa lui, secțiunea 2)».
- **Efect colateral de știut:** `CLAUDE.md` rd. 7 și `REGULI-COMUNE.md` §4 spun că rolul meu (`auditor-reguli`) și orchestratorul citesc `CLAUDE.md` integral; neschimbat.
- **Cum afectează «Reguli verificate» ✓/✗:** editorul nu va avea cum să bifeze reguli din GRESELI pe care nu le citește; lista lui din skill (pasul 3 și 5) acoperă punctele lui. Dacă rularea cere de la el «Reguli verificate» în sensul `REGULI-COMUNE.md` §4 (toate regulile relevante), nu poate; excepția de mai sus spune că lista lui e doar a celor 7 puncte și a regulilor din pasul 5 (fișa, 6.4).

**K2. (nu BLOCANT; fișier vechi de actualizat) «Canva (nicăieri)» vs fișierul din Canva ca intrare.**
- A: «## 6. Ce NU se mai face — Canva (nicăieri).» (`reguli_imagini.md` rd. 60).
- B: «Direcție de încercat (nu regulă): imaginile caruselelor … se fac în Canva din pozele reale trimise de ea» (`preferinte.md` rd. 1583, 07.12) și «si bineinteles pozele sau fiserul din canva» (rd. 1588).
- **Statut:** B e din 07.12 și e decizie a ei (test), deci se aplică excepția din 14.11: fișierul vechi se actualizează, fără BLOCANT. **Atenție:** rd. 1583 spune explicit «Neaplicat în `reguli_imagini.md`, fișe sau lanț»; până se actualizează, `reguli_imagini.md` §6 contrazice intrarea editorului.
- **Fișier de actualizat:** `reguli_imagini.md` §6 (rd. 60): «Canva (nicăieri).» → «Canva (nicăieri), cu excepția testului aprobat de Andreea la 07.12.2026: imaginile unui carusel făcute în Canva din pozele ei reale (`preferinte.md`, 07.12); exportul PNG, câte unul pe pagină, se verifică la fel (§5).» Textul exact decide ea. Notă: ea a spus și «lasa asa..ca nu se observa sedica» (rd. 1584) pentru ş/ţ din test; regula ș/ț cu virgulă rămâne în fișe, iar editorul oricum nu confirmă litere.

**K3. (de știut, nu BLOCANT) Tensiune cu `preferinte.md` rd. 1586 și `STARE.md` rd. 17.** «Agentul și skill-ul nu scriu nicio vârstă (trimit la §3)» vs blocul 0.2b punctul 1 care scrie «24–35 ani». Nu e conflict de regulă (valoarea e cea din §3), e o descriere a proiectării care se schimbă prin cererea ei de acum; vezi 2.D. Orchestratorul notează la pasul 6.

**Compuneri verificate (fără conflict):**
- Cu `audit/2026-12-07-propunere-editor-carusel.md`: B1 (public) rezolvat de ea (rd. 1586); T1/T2 (locul în lanț, a treia verificare) nu sunt atinse de schimbarea mea; editorul rămâne consultativ.
- Cu `audit/2026-12-07-pas-final-carusele.md`: 2.E.
- Cu `verificator-imagini` (fișa lui nu am citit-o în acest audit; din raportul precedent: verifică fidelitatea față de pozele reale, rd. 12–19): ce adaug (lizibilitate, ritm vizual, oprire din scroll) nu e în fișa lui, după raportul precedent. NEVERIFICAT direct de mine.
- Cu `auditor-copywriting` (punctul 8 «Lizibilitate și compatibilitate cu designul», `verificare.md` rd. 127–132): auditorul judecă textul ca text, înainte de imagini; editorul judecă ce se vede pe imagine. Granița e scrisă în S12.
- GRESELI 5 (fără întrebări către ea): ✓ (F3, «LIPSEȘTE DIN PACHET»). GRESELI 24: ✓ (F9, S8). GRESELI 23: ✓ (nu confirmă litere).

## 4. `orchestrator.md`: pachetul orb și imaginile

**Ce există azi:** nimic pentru editor. În `orchestrator.md` nu apare «editor-carusel» (am căutat; singurele «editor» sunt «editor nativ», rd. 23 și 26). Bullet-ul propus în `audit/2026-12-07-propunere-editor-carusel.md` (secțiunea 4, punctul 6) nu a fost aplicat și are eticheta veche, fără imagini.

**Text propus:** bullet NOU în «Rapoarte de verificare și executanți», imediat după «Pachetul auditorului» (rd. 66):

«- **Pachetul editorului de carusel (Andreea, 07.12.2026; `editor-carusel` citește doar fișa, skill-ul și pachetul, inclusiv imaginile):** primește DOAR (1) `<conținut>.ecrane.md`; (2) linia `TIP:` (și `recenzie: da`, dacă e cazul); (3) linia pasului final (doar eticheta locului, copiată din brief, fără brief și fără motiv; forma exactă după decizia ei: azi `PAS FINAL CERUT DE BRIEF: ultimul slide / caption / nicăieri`, iar dacă se aprobă raportul `audit/2026-12-07-pas-final-carusele.md`: `PAS FINAL: ultimul slide / caption`); (4) imaginile caruselului, TOATE paginile, ca fișiere separate, în ordinea slide-urilor (slide 1 = coperta), cu calea exactă a fiecăruia în mesaj: pozele generate de Andreea, copiate lângă conținut, sau exportul PNG din Canva, câte un PNG pe pagină (`outputs/carusele/imagini-canva/<conținut>/canva-slideN.png`). Un link sau un id de design Canva nu ajunge: agentul are doar `Read`, `Write`, `Glob`, `Grep`. Nicio notă, nicio Fișă de surse, niciun brief, niciun alt fișier; mesajul de pornire nu adaugă listă de citit și nu cere citirea de reguli (cererea ei ajunge nemodificată, «Limite de rol», pct. 2). Imaginile intră în pachet abia după ce Andreea le-a trimis sau după ce exportul din Canva există (`reguli_imagini.md` §1: echipa nu vede imaginea înainte); fără ele pachetul spune «imagini: lipsesc», iar raportul iese PROVIZORIU. Raport: `<conținut>.editor.md` în `outputs/<tip>/_verificari/` (un singur raport, suprascris la reverificare). Dacă agentul nu poate scrie fișierul sau i s-a cerut să nu scrie, își dă raportul complet în răspuns, iar tu îl salvezi neschimbat (rd. 64). Verdictul lui (TRAGE / APROAPE / NU TRAGE) e consultativ și nu înlocuiește GATA al lui `auditor-copywriting`; nu spui «gata» pe baza lui.»

**De știut:** (a) cine exportă PNG-urile din Canva și dacă exportul intră la «pregătirea mecanică a materialului» (`orchestrator.md`, «Limite de rol», pct. 2) nu am găsit scris; fișierele existente (`canva-slide1.png … slide4.png`) nu au sufixul `.derivat`. NEVERIFICAT; decizia ei sau a orchestratorului, notată în jurnal. (b) Lanțul din `CLAUDE.md` («Echipa ca agenti separati», «Rutare», «Loc unic») nu îl pomenește pe editor; rândurile propuse în raportul din 07.12 rămân de aplicat (cu eticheta nouă), separat de această cerere.

## 5. Decizii care îi aparțin Andreei
1. Aprobarea textului exact din 2.A, 2.B, 3 (K1, K2), 4 (pasul 3 al protocolului).
2. Blocul 0.2b: acceptă o COPIE a regulilor în skill (cu vârsta 24–35 scrisă, contrar intrării 1586) și rândul din tabelul «Loc unic» (2.D)?
3. Prioritatea la scrierea raportului: mesajul de pornire bate fișa, doar pentru predare (F7), sau altă regulă?
4. Granița titlului TikTok: observație de cititoare la editor, regula ✓/✗ la auditor (S11), sau editorul nu-l mai pomenește deloc?
5. «Ritm vizual» și «pare diferit: <cuvânt>» (S9, S12, S13): adăugiri ale echipei, nu cuvintele ei; le păstrează?
6. Actualizarea lui `reguli_imagini.md` §6 pentru testul Canva (K2).
7. Ordinea față de raportul pas final (S18) și momentul (D6 de acolo).
8. Excepția de citire rămâne doar pentru `editor-carusel` (recomandat) sau o extinde la alți agenți (atunci alt protocol, alt raport).
9. Cine exportă PNG-urile din Canva și cum se numesc (`orchestrator.md`).

## 6. Evidența citirii și ce NU am putut verifica

**Citite integral cu `Read`:** cererea; `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00-CITESTE-ma.md`; `REGULI-COMUNE.md`; `.claude/agents/editor-carusel.md`; `.claude/skills/editor-carusel/SKILL.md`; `outputs/carusele/_verificari/2026-12-09-produse-recumparate.editor.md` (raportul de rulare, cerut de caller); `audit/2026-12-07-pas-final-carusele.md`; `audit/2026-12-07-propunere-editor-carusel.md`; `context/tone_of_voice.md`; `context/reguli_imagini.md`; `context/instagram_brand_strategy_profile.md`; `orchestrator.md`.
**Date în context, nedeschise cu `Read`:** `content_agent/CLAUDE.md` (textul integral mi-a fost dat în context; numerele de rând vin din `Grep`); `/CLAUDE.md` din rădăcină; fișa mea.
**Citite parțial:** `verificare.md` rd. 37–76 (§2 și §3 integral), 77–160 (§3b integral), 181–185 (§5b); restul (§0–§1, §4, §5, §5b-IG, §5d, §6) necitit. `context/preferinte.md` rd. 1564–1588 (+ `Grep` pe «editor|07.12|citeasc|ce are nevoie», rezultatele lungi omise nu le-am parcurs). `auditor-copywriting/SKILL.md`: doar rd. 195–197 (6.4–6.6, prin `Grep`). `STARE.md`: doar rd. 17 (prin `Grep`).
**Necitite (motiv):** `unelte.md`; restul fișelor din `.claude/agents/` (inclusiv `verificator-imagini.md`, `auditor-copywriting.md`, `agent-carusel.md`, `director-marketing.md`); celelalte skill-uri; tot `prompts/`; `context/identitate_vizuala.md` (pct. 4 citat prin `GRESELI` 7), `content_strategy.md`, `limba_romana_beauty.md`; `abordare-noua/01–11` (inclusiv `11`, materialul ei: citatele din el vin din rapoartele anterioare); restul `preferinte.md`; jurnalul delegărilor; celelalte cereri. Motiv: cererea a dat o listă țintită; fișa mea cere citirea integrală la un audit complet, nu la o comparație pe o schimbare propusă (`REGULI-COMUNE.md` §4: ce nu s-a citit se declară).
**`outputs/`:** n-am citit conținut de carusel. Am citit doar raportul de rulare al editorului, cerut explicit de caller, și am listat cu `Glob` numele celor 4 PNG-uri din `outputs/carusele/imagini-canva/2026-12-09-produse-recumparate/`; **imaginile nu le-am deschis** (nu sunt în sarcina mea).

**NEVERIFICAT:**
1. Că editorul poate deschide PNG-urile cu `Read` în mediul lui pentru **toate** paginile: raportul de rulare confirmă doar coperta («Am putut citi imaginea cu `Read`», rd. 45, 51).
2. Cum arată un text «lizibil pe telefon» pentru un agent care nu poate simula ecranul (de aici S9: estimare declarată).
3. De unde vine instrucțiunea «nu scrie fișiere» din rularea lui (mesaj de pornire sau constrângere de mediu): raportul spune doar «regula rulării mele».
4. Datele unor fapte din 0.2b: nu au dată în sursă GRESELI 7 (prețuri pe imagini; fișierul e datat 11.10.2026), `reguli_imagini.md` §1 și §2C, `verificare.md` §3 «Compoziții…» are 13.10.2026 dar «Slide 2 răspuns util» are doar 11.10.2026 în text, «se blenduiește»/«makeup artiști»/«fond» (6.5–6.6) fără dată, profilul §3/§6/§9 (06.10.2026; «catalog de produse» 14.11.2026). În bloc le-am scris cu data pe care o au în sursă sau fără dată.
5. Că blocul 0.2b acoperă TOT ce făcea editorul cu cele 9 citiri: am comparat cu skill-ul și cu cele 4 rapoarte anterioare, dar nu am rulat editorul cu fișa nouă. Prima rulare după aplicare = test.
6. Dacă alte fișiere (în afara celor grepuite) cer ca editorul să citească ceva: `Grep` pe «editor-carusel» în `content_agent/*.md` dă 13 fișiere (rapoarte, cereri, `STARE.md`, `preferinte.md`, jurnal, ciornele din `audit/`); `.claude/` și `prompts/` nu le-am grepuit pe acest cuvânt. NEVERIFICAT că nu mai există un loc din `.claude/` care trimite editorul la citiri.
7. Ce face `verificator-imagini` exact (fișa necitită în acest audit).

## 7. Constatările, pe grupe
**Confirmate direct în sursă:** lista citirilor de azi (fișă rd. 7, 15–16; skill rd. 15–23); textul K1 (`CLAUDE.md` rd. 7; `GRESELI` rd. 3, 5; `REGULI-COMUNE.md` rd. 1, 3, 24; `CLAUDE.md` rd. 114); intrările 1568, 1583, 1586, 1587, 1588 din `preferinte.md`; «Canva (nicăieri)» (`reguli_imagini.md` rd. 60); absența editorului din `orchestrator.md`; observațiile din raportul de rulare (rd. 53–57); rândurile atinse și de S18; faptele din 0.2b (fiecare cu sursă citită de mine, cu excepțiile din secțiunea 6, punctul 4).
**Neconfirmate:** secțiunea 6, punctele 1–7.
**Ipoteze:** (1) cele 14 puncte din 0.2b ajung ca editorul să judece la fel ca azi, cu citirile; plauzibil, netestat. (2) «fișierul din Canva» = exportul PNG pe pagină (notă de coordonare din cerere; agentul n-are cum să deschidă un design). (3) Un singur pachet cu imagini nu schimbă orbirea: imaginile conțin același text ca `ecrane.md`, deci nu aduc surse.
**Decizii ale Andreei:** secțiunea 5.

## 8. Reguli verificate (✓ / ✗ / nu se aplică)
- GRESELI 1–4: ✓ (textele propuse sunt propoziții întregi; nu verific conținut de carusel).
- GRESELI 5: ✓. GRESELI 6, 16 / `REGULI-COMUNE.md` §1: ✓ (nu inventez; «dezvoltarea observațiilor» nu se aplică fișei mele).
- GRESELI 7: ✓ (fără limite de cuvinte în ciornă). GRESELI 10: ✓.
- GRESELI 11–12, 14 (lanț, «două verificări»): neatinse; locul în lanț rămâne nedecis (`preferinte.md` rd. 1585).
- GRESELI 22: ✓ cu delimitarea editor / auditor (S11). GRESELI 23–24: ✓ (NEVERIFICAT scris în secțiunea 6).
- `REGULI-COMUNE.md` §2: ✓. §3: ✓ (24–35). §4: ✗ pentru «integral» la acest audit (secțiunea 6) și pentru regula generală în raport cu editorul: conflict K1, acoperit de 07.12. §5: ✓ (S5 pct. 8). §6: ✓ (S5 pct. 10, S3).
- `CLAUDE.md`, «Loc unic»: ✗ fără rândul propus în 2.D (dublă sursă nedeclarată); ✓ cu el. Protocol: pasul 1 = acest raport; pașii 2–6 ai orchestratorului; nu am aplicat nimic: ✓.
- `reguli_imagini.md` §1, §4, §5, §6: §6 în conflict cu intrarea Canva (K2); restul ✓.
- `orchestrator.md`, «Limite de rol» pct. 2 (cererea nemodificată), pct. 11 (sugestiile le decide echipa): ✓ în bullet-ul propus.
- Pasul 0 (Fișa de surse): nu se aplică (editorul nu o vede).
- Nu am modificat nicio regulă, nu am atins `outputs/` (doar citit raportul cerut și listat un folder), nu am atins `.claude/`; am scris doar în `content_agent/audit/`: ✓.
