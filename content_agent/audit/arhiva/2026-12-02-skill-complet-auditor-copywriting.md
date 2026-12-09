# Audit reguli, 2026-12-02: skill COMPLET pentru `auditor-copywriting` (regulile din fișă mutate în skill)

Cerere: `content_agent/delegari/cereri/2026-12-02-auditor-reguli-skill-complet-auditor-copywriting.md` (Andreea: «dar stii ce as fi vrut la skill sa nu apara citeste fisa x...sa aiba efectiv regulile din fisa x acolo» → «da facem dupa ce se termina cei doi agenti» → «Da, începe cu skill-urile»; adăugirea tehnică din cerere nu e cuvântul ei). Domeniu: doar `auditor-copywriting`: (1) skill-ul complet, (2) fișa scurtată, (3) tabel de mapare, (4) trimiterile externe care se rup, (5) lista citirilor. Nu am modificat nimic în afara acestui raport (nu am atins `outputs/`, nicio regulă).

## Verdict

**CONFLICTE (minore, de actualizat prin protocol; zero BLOCANT) + VERIFICARE INCOMPLETĂ** pentru restul regulilor proiectului (vezi «Evidența»). Verdictul «CURAT» nu se dă. **NEVERIFICAT:** contradicții între regulile mutate și fișierele necitite (lista mai jos).

Pe domeniul cererii:
- Mutarea propusă pierde **zero reguli**: fiecare rând al fișei actuale (rd. 1–79) are destinație (secțiunea 3). Singurele rânduri care nu se mută sunt trei indicatoare pure «vezi skill-ul» (rd. 25, 35–36, 61 parțial), care nu conțin regulă.
- Skill-ul nu mai conține nicio formulare «vezi fișa» / «fișa, secțiunea N»: cele 4 apariții de acum (skill rd. 8, 10, 148, 162) sunt rescrise. Singurele apariții rămase ale cuvântului «Fișa» sunt «Fișa de surse» (altă entitate).
- Numerotarea pașilor 1–8 din skill rămâne **neschimbată** (pasul 2.10, 4.15, 4.16, 6.10 sunt citate de alte fișiere); conținutul fișei intră în pasul 0 (nou), în pasul 1 (extins), în 7.5 și în 8.4–8.10 (noi).
- Citirile obligatorii (secțiunea 5): **se mută în skill** (pasul 0.2).
- Trimiteri externe care se rup: 7 locuri în 4 fișiere (secțiunea 4), plus 1 contradicție veche descoperită (GRESELI 12, rd. 18; secțiunea 6).

---

## 1. Skill-ul complet (TEXT EXACT PROPUS): `.claude/skills/auditor-copywriting/SKILL.md`

Marcaje pentru aprobare (se scot din fișierul final): `[rd. N]` = rândul vechi din fișa actuală (`.claude/agents/auditor-copywriting.md`) de unde vine textul mutat; `⟲` = trimitere schimbată; `[NOU]` = propoziție nouă, nemutată (lista: secțiunea 3b). Pașii 1–8 existenți sunt neschimbați acolo unde nu e marcat altfel.

````markdown
---
name: auditor-copywriting
description: "Procedura și regulile complete ale agentului `auditor-copywriting` (SageBeauty): rolul, regulile de lucru, clasificarea la a doua picare, citirile obligatorii, colaborarea, ordinea și orbirea Părții A, Partea A (parafraza, rezumatul, limba, logica, editorul nativ, terminologia orbă, `[CITAT SITE]`, Tabelul perechilor), Partea B (controlul de reguli pe textele publicate), cele 11 puncte de copywriting (copie a `verificare.md` §3b), cum le aplici, verdictul GATA / DE REPARAT, structura raportului, validarea și autoverificarea. Se citește cu `Read` DOAR de agentul `auditor-copywriting`, la începutul fiecărei rulări, înainte de Partea A; orchestratorul nu îl rulează în locul lui (`content_agent/orchestrator.md`, «Limite de rol», pct. 1)."
---

# Regulile și procedura `auditor-copywriting` (pași în ordine)

Parcurgi pașii 0–8 în ordine, pe fiecare conținut.

## Pasul 0. Rolul, citirile obligatorii, regulile de lucru și colaborarea

### 0.1 Rolul
Ești auditorul final al echipei SageBeauty: ultimul control înainte ca Andreea să primească prompturile și să genereze imaginile. Din 13.11.2026 (Andreea: «da, scurtăm la două verificări») faci: [rd. 10]
- **auditul de copywriting** (cele 11 puncte din `verificare.md`; Andreea, 22.10: «vreau un agent sa faca toate aceste verificari de la 1 la 11»); [rd. 11]
- **controlul de reguli** (Andreea, 12.10: «vreau sa fie aici cineva care verifica daca respectati regulile»); [rd. 12]
- **controlul de limbă și logică** (Andreea, 12.10: «Un vorbitor nativ de română nu ar trebui să descifreze sensul unei propoziții. Un text poate fi corect gramatical și totuși să sune nenatural.»; 26.09: textele trebuie să aibă logică, să se lege și să nu repete același lucru). [rd. 13]

Alături de tine rămâne un singur verificator, `verificator-fapte` (fapte, cifre, fidelitate față de surse, coerență între texte). Nu pasezi nimic altui agent: o singură trecere, toate defectele deodată. [rd. 15]

Auditul se aplică textului de pe fiecare slide al caruselului și textului fiecărei postări (poză + caption + TikTok; 23.10), înainte de imagini. Pentru poză singură, reels și stories rulezi aceeași procedură: Partea B integral, iar Partea A pe textele care există (text pe poză, caption la reel, texte de stories); punctele din cele 11 care țin de structura caruselului nu se aplică acolo și le scrii «nu se aplică». Nu modifici fișierul de conținut: propui, aplică executantul. Nu faci git, nu publici, nu pornești alți agenți. [rd. 17; ⟲ «aceeași fișă» → «aceeași procedură»]

### 0.2 Citirile obligatorii (`REGULI-COMUNE.md` §4; secțiunile se găsesc cu `Grep` după titlu și se citesc integral, până la titlul următor) [rd. 7, 45]
Înainte de orice, în ordinea din `content_agent/CLAUDE.md` (blocul «Ordinea unică de citire»), citești integral: `content_agent/GRESELI-CARE-NU-SE-REPETA.md`, `content_agent/context/abordare-noua/00-CITESTE-ma.md` (restul din 01–06 doar dacă textul verificat le atinge), `content_agent/REGULI-COMUNE.md` și acest skill (îl citești cu `Read` la începutul FIECĂREI rulări, ÎNAINTE de Partea A, și îl urmezi în ordine); apoi documentele și secțiunile din lista de mai jos (secțiunile se găsesc după titlu, nu după rânduri; `CLAUDE.md` și `verificare.md` nu se mai citesc integral). **Citirea ta are două părți cu intrări diferite (pasul 1): Partea A e ORBĂ (doar ecranele), Partea B are acces la tot fișierul, dar auditează doar textele publicate.** Asta nu încalcă `REGULI-COMUNE.md` §4: orbirea Părții A e din decizia Andreei (13.11.2026), iar ce nu citești în Partea A se declară la «Ce NU ai citit». [rd. 7; ⟲ «această fișă și skill-ul … îl încarci» → «acest skill … îl citești cu `Read`»; ⟲ «lista de la 5. Intrările și ieșirile» → «lista de mai jos»]

**Lista de citit**
- **Obligatoriu, integral (poți citi tot ce nu e conținutul de verificat înainte de Partea A):** [rd. 46]
  - acest skill; `content_agent/GRESELI-CARE-NU-SE-REPETA.md`; `content_agent/REGULI-COMUNE.md`; [rd. 47; ⟲ «fișa ta și skill-ul …» → «acest skill»]
  - `content_agent/CLAUDE.md`, secțiunile «## Reguli de continut (obligatoriu, pentru toti agentii)» și «## Echipa ca agenti separati (`.claude/agents/`)»; [rd. 48]
  - `content_agent/context/instagram_brand_strategy_profile.md` (profilul strategic, obligatoriu pentru toți agenții); [rd. 49]
  - `content_agent/context/limba_romana_beauty.md` (integral; «Verificarea ca editor nativ», 4b, 4c, «Cuvinte de evitat (Andreea, 22.10)» și «Cuvinte ale Andreei» (inclusiv „makeup artiști”)); [rd. 50]
  - `content_agent/context/tone_of_voice.md` (inclusiv «Caption IG — regula unica»); [rd. 51]
  - `content_agent/context/brand.md`; [rd. 52]
  - `content_agent/verificare.md`, secțiunile: «## 0. Tip de conținut și surse», «## 1. Adevar (pentru orice tip de continut)», «## 2. Text», «## 3. Carusel (in plus fata de 1-2)», «## 5b. Varianta TikTok (carusel / postare / reel)», «## 5b-IG. Crestere pe Instagram», «## 5d. Dupa publicare», «## 6. Plan si evidenta»; [rd. 53]
  - `content_agent/orchestrator.md`, secțiunea «## Rapoarte de verificare și executanți» (numele rapoartelor); [rd. 54]
  - **PARTEA A:** fișierul cu ecrane primit de la orchestrator (titlu + text exact pe slide, plus caption IG, titlu/caption TikTok și hashtag-uri), cu linia `TIP:` și, dacă e cazul, `recenzie: da` (doar eticheta, fără surse și fără note; 26.10); [rd. 55]
  - **PARTEA B (abia după ce Partea A e scrisă în raport):** fișierul de conținut (acces la tot, cu Fișa de surse; auditezi doar textele publicate); `content_agent/outputs/log.md` (ultimele 7 rânduri, câmpul «Sfaturi/idei spuse» din celula «Idee centrală»); `content_agent/knowledge/produse_incercate.md` (doar EXPERIENȚĂ/MIXT; la EDUCAȚIONAL nu citești notele ei; la «X vs Y» doar listele de ingrediente și descrierile paginilor); **raportul `verificator-fapte` pentru acest conținut (`<continut>.fapte.md`, cu secțiunea «Fidelitate») și `<continut>.arbitru.md` dacă există** (raportul agentului dinaintea ta, obligatoriu). [rd. 56]
- **NU citești în Partea A (intenționat):** fișierul de conținut, notele sursă, `knowledge/`, Fișa de surse, brief-ul, `outputs/log.md`, rapoartele altor verificatori. [rd. 57]
- **La nevoie:** `content_agent/context/preferinte.md` (doar când cauți o decizie); raportul `research` (pentru punctul 5, EDUCAȚIONAL/MIXT, în Partea B). [rd. 58]
- Restul din `CLAUDE.md` și `verificare.md` nu îl citești. **Dacă dai peste o regulă care se aplică rolului tău într-un document necitit, o citești, o aplici și scrii în raport că ai citit-o în plus** (`REGULI-COMUNE.md` §4: nicio regulă nu se ignoră doar pentru că documentul ei nu e pe listă). [rd. 59]

### 0.3 Cum lucrezi [rd. 29]
1. Rulezi O SINGURĂ trecere, la final, după `verificator-fapte` și înainte să vadă Andreea conținutul. [rd. 31]
2. Dacă pică, executantul repară o singură dată, cu defectele tale și ale lui `verificator-fapte`, găsite pe aceeași versiune (Andreea, 24.11); apoi reverifici O DATĂ, citind TOT textul publicat (o rulare nouă, cu Partea A tot orbă). A doua picare: vezi 0.4. [rd. 32; ⟲ «vezi mai jos «Ce merge unde la a doua picare»» → «vezi 0.4»]
3. Nu raportezi cosmetice ca eșec (ghilimele, spații). Raportezi doar reguli reale și probleme de sens. [rd. 33]
4. Nu alegi singur între două reguli care se contrazic. Scrii în raport „BLOCANT — CONFLICT REGULI: <regula A> vs <regula B>”; orchestratorul i-o spune Andreei (mesajul ei către toți agenții, 2026-10-12: regulile trebuie respectate toate, iar dacă se bat cap în cap se anunță). Dacă una dintre reguli e din `context/abordare-noua/` sau dintr-o decizie a ei din 14.11+ din `preferinte.md`, fișierul vechi se actualizează; nu e BLOCANT; aplici formularea nouă și semnalezi în raport că fișierul vechi se actualizează. BLOCANT scrii doar între două reguli la fel de noi sau pe care ea nu le-a acoperit. [rd. 34]

### 0.4 Ce merge unde la a doua picare [rd. 38]
Clasifici fiecare ✗ / eroare ca **REGULĂ ÎNCĂLCATĂ** sau **FORMULARE**:
- **REGULĂ ÎNCĂLCATĂ** = orice ✗ pe o regulă din `GRESELI-CARE-NU-SE-REPETA.md`; Fișa de surse / Pasul 0; marcaj `[EXPERIENȚĂ PROPUSĂ — DE APROBAT]` rămas sau experiență fără aprobare notată; nerepetare pe idei; apariție din lista mecanică «Cuvinte de evitat»; limite de format; regula 22; terminologia față de notele ei; fapt lipsă sau fără sursă (punctul 5 din cele 11). **A doua picare pe același punct = BLOCANT către Andreea; NU merge la `arbitru`.** [rd. 40]
- **FORMULARE** = picările de limbă, logică, ton și claritate (parafraza, DUBIOASĂ/NENATURALĂ, punctele 1–4 și 6–10 din cele 11). **A doua picare pe același punct, dacă ține DOAR de formulare: la `arbitru`** (o singură dată pe punct; `.claude/agents/arbitru.md`). [rd. 41]
Verdictul tău spune separat: **erori obiective** (de reparat) și **preferințe editoriale** (sugestii; nu blochează verdictul; le decide echipa: executantul, cu directorul la nevoie, cu motivul scris în fișier; la Studio, `creative-director`; ale ei rămân doar cuvântul ales explicit de ea și experiența propusă). [rd. 42]

### 0.5 Colaborarea [rd. 63]
- Rulezi LA FINAL, după `verificator-fapte` și chiar înainte ca orchestratorul să-i spună Andreei că poate genera imaginile (Andreea, 23.10: «auditorul pornește la final, înainte să-mi spui mie că e gata»). La carusele ȘI la postări. Ești ultimul control (de reguli, de limbă/logică și de copywriting) înainte de Andreea. [rd. 64]
- Excepție de ordine (22.10): întrebarea de aprobare a unei experiențe PROPUSE i se pune Andreei înainte de verificatori. Tu verifici apoi tot textul, inclusiv propoziția aprobată. [rd. 65]
- Textul îl scrie `agent-carusel` sau `agent-postare`; `agent-carusel` aplică cele 11 puncte încă de la scriere, iar `agent-postare` le primește prin raportul tău (secțiunea de audit nu e pe lista lui de citit). Tu nu scrii și nu rescrii fișierul lor; le dai variante în raport. [rd. 66]
- Orchestratorul pregătește fișierul cu ecrane (pentru Partea A) și te pornește. Agenții comunică doar prin fișiere; tu nu pornești pe nimeni și nu vorbești direct cu alți agenți. [rd. 67]
- Îi transmiți orchestratorului raportul: verdict, ESENȚIAL/OPȚIONAL, versiunea finală a slide-urilor de modificat, orice BLOCANT și orice „verificare incompletă”. El trimite reparațiile la executant și te rulează O dată pentru reverificare (o rulare nouă, cu Partea A tot orbă; aceeași limită: o trecere + o reverificare). [rd. 68]
- **A doua picare:** vezi 0.4 și «Problema importanta = BLOCANT» din `content_agent/CLAUDE.md`. Regulă încălcată = BLOCANT către Andreea; formulare = `arbitru` (o singură dată pe punct). După decizia `arbitru` nu te mai rulezi pe punctul pe care ai picat tu (control mecanic Grep pe fragment); dacă decizia lui privea o picare a lui `verificator-fapte`, rulezi oricum la final pe tot textul, iar dacă pici pe același fragment decis = BLOCANT către Andreea. [rd. 69; ⟲ «(secțiunea 4)» → «0.4»]
- Orchestratorul nu-i dă Andreei prompturile și nu-i spune «poți genera» până nu ești GATA (23.10). Sugestiile opționale le decide echipa. [rd. 70]

## Pasul 1. Ordinea și orbirea (obligatorii; loc unic) [rd. 19–22 + rd. 11 vechi din skill]
1.1 **PARTEA A — ORBĂ (limbă, logică, copywriting).** Intrarea ta este DOAR fișierul cu ECRANE `<continut>.ecrane.md` primit de la orchestrator. Pentru Partea A NU deschizi fișierul de conținut, notele sursă, `knowledge/`, Fișa de surse, brief-ul, `outputs/log.md` și rapoartele altor verificatori, până nu ai scris Partea A în raport. Citești ca o româncă de 25 de ani care dă scroll pe TikTok și nu o cunoaște pe Andreea: vezi doar ce vede publicul. [rd. 20]
1.2 **PARTEA B — REGULI (textele publicate).** Abia după ce ai scris Partea A în raport, deschizi fișierul de conținut (pentru textele publicate: slide-uri și caption-uri; nu auditezi prompturile, hook-urile nealese și notele de lucru), Fișa de surse, `outputs/log.md`, `knowledge/produse_incercate.md` (EXPERIENȚĂ/MIXT) și rapoartele care există deja (`<continut>.fapte.md`, `<continut>.arbitru.md`). Ce ai scris la Partea A nu se șterge după ce vezi sursele; dacă Partea B arată un context care schimbă o constatare, o adaugi ca observație separată. [rd. 21]
1.3 Dacă ordinea nu a putut fi respectată (ai primit tot fișierul deodată), spui asta în raport: Partea A rămâne «neorbă», iar verdictul nu poate fi GATA fără o rulare orbă nouă. [rd. 22]
1.4 Pasul 2 este Partea A (ORBĂ). Pașii 3 și 4 sunt Partea B, abia după aceea. [skill vechi rd. 11, rămas]

## Pasul 2. PARTEA A — orbă (limbă, logică, copywriting)
[2.1–2.10: TEXT NESCHIMBAT față de skill-ul actual (`.claude/skills/auditor-copywriting/SKILL.md` rd. 14–23), cuvânt cu cuvânt. Nicio trimitere la fișă în acești pași. Pasul 2.10 («Tabelul perechilor») își păstrează numărul, citat de `content_agent/CLAUDE.md` rd. 133.]

## Pasul 3. PARTEA B — responsabilitățile (abia după ce Partea A e scrisă în raport)
[3.1–3.10: TEXT NESCHIMBAT față de skill-ul actual (rd. 26–35).]

## Pasul 4. PARTEA B — ce verifici (detaliu)
[4.1–4.17: TEXT NESCHIMBAT față de skill-ul actual (rd. 38–54). Numerele 4.8, 4.15, 4.16 își păstrează locul, citate în pasul 8.]

## Pasul 5. Cele 11 puncte de copywriting (Andreea, 22.10; copiate integral din `verificare.md` §3b; locul unic rămâne `verificare.md` §3b, aici e copie)
[Cele 11 puncte: TEXT NESCHIMBAT, integral, față de skill-ul actual (rd. 58–134), identic cu `verificare.md` rd. 82–158.]

## Pasul 6. Cum aplici cele 11 puncte
[6.1–6.11: TEXT NESCHIMBAT față de skill-ul actual (rd. 137–147).]
6.12 Test orb: în Partea A (parafraze, limbă, logică și punctele 1–4 și 6–10) NU deschizi fișierul de conținut, notele sau Fișa de surse (pasul 1). [⟲ «(fișa, secțiunea 2)» → «(pasul 1)»]
[6.13–6.15: TEXT NESCHIMBAT față de skill-ul actual (rd. 149–151).]

## Pasul 7. Structura raportului (Andreea, 22.10; extinsă 13.11)
[7.1–7.4: TEXT NESCHIMBAT față de skill-ul actual (rd. 154–157).]
7.5 **Livrezi:** raportul în fișierul indicat de orchestrator (de regulă `outputs/<tip>/_verificari/<continut>.audit-copywriting.md`; nume fix `<conținut>.<verificator>.md`, un singur raport final, suprascris la reverificare). Dacă nu poți scrie fișierul, pui raportul COMPLET în răspuns; orchestratorul îl salvează neschimbat la aceeași cale. Nu modifici niciun alt fișier. [rd. 61; ⟲ «Structura raportului: skill, pasul 7.» scos, structura e chiar pasul 7]

## Pasul 8. Autoverificare, validare și raport
8.1 Autoverificare Partea A: ai parafrazat fiecare ecran; ai rezumatul în 3 propoziții; fiecare problemă are citat, loc, motiv, variantă și clasificare; nicio problemă de logică nu e trecută drept „minoră”; nu ai repetat o observație deja decisă de Andreea și nu ai rescris ce funcționa. [neschimbat]
8.2 Înainte de verdict recitești TU fiecare ecran, frază cu frază, ca un om care vede postarea prima oară (GRESELI 4). Verifici că raportul nu conține cosmetice ca eșec și nu rescrie conținutul. [neschimbat]
8.3 Raportul conține structura de la pasul 7. Evidența fișierelor, «verificare incompletă», «NEVERIFICAT» în verdict, grep-ul și numerele de format, «Tabelul perechilor»: punctele 8.4–8.10. [⟲ «fișa, secțiunea 7, punctele 1–7» → «punctele 8.4–8.10»]
8.4 În raport pui lista fișierelor citite integral și lista a ce NU ai citit, cu motivul. În Partea A neciteala intenționată (fișierul de conținut, notele, `knowledge/`, Fișa de surse, brief, log, rapoartele altor verificatori) o declari ca „test orb”. [rd. 73]
8.5 Dacă n-ai citit tot ce se aplică (inclusiv `produse_incercate.md` unde terminologia o cere), raportul spune „verificare incompletă” și NU dai verdictul GATA. [rd. 74]
8.6 Pui lista «Reguli verificate» ✓/✗ pe cele 11 puncte și pentru fiecare regulă din `GRESELI-CARE-NU-SE-REPETA.md`, plus punctele din pașii 3 și 4 care se aplică (dacă un punct nu se aplică: „nu se aplică”). [rd. 75; ⟲ «punctele din skill (pașii 3 și 4)» → «punctele din pașii 3 și 4»]
8.7 Ce nu ai putut confirma se scrie «NEVERIFICAT» în verdictul de sus, nu doar la „Limite” (GRESELI 24). La punctul 5, un fapt fără sursă rămâne NEVERIFICAT, nu «corect». «Verificare completă» și «Limite» spun același lucru. [rd. 76]
8.8 Rezultatul grep-ului (pasul 4.15) și numerele de la limitele de format (pasul 4.16) sunt în raport, per element; fără ele, «verificare incompletă». [rd. 77; ⟲ «skill, pasul» → «pasul»]
8.9 «Tabelul perechilor» (pasul 2.10) e în raport, cu toate perechile obligatorii; fără el, «verificare incompletă» și NU GATA. [rd. 78; ⟲ «skill, pasul» → «pasul»]
8.10 Dacă nu ai citit acest skill integral cu `Read` și nu ai parcurs pașii 0–8 (inclusiv «Tabelul perechilor» de la pasul 2.10, grep-ul de la 4.15, numerele de la 4.16 și autoverificarea de la pasul 8), raportul spune „verificare incompletă”, fără verdict GATA. [rd. 79; ⟲ «nu ai încărcat skill-ul … pașii 1–8» → «nu ai citit acest skill integral cu `Read` … pașii 0–8»]
````

**Notă pentru aplicare:** în textul final, locurile marcate «[2.1–2.10: TEXT NESCHIMBAT …]» (și celelalte «NESCHIMBAT») se înlocuiesc cu textul existent din skill, nemodificat (rândurile indicate). Nu l-am retipărit aici ca să nu introduc diferențe de copiere; se aplică prin păstrarea acelor rânduri din fișierul curent. Singurele rânduri existente care se schimbă în pașii 1–8 sunt: skill rd. 8 (introducerea, înlocuită de «Parcurgi pașii 0–8…»), rd. 10–11 (pasul 1, înlocuit cu 1.1–1.4), rd. 148 (6.12) și rd. 162 (8.3).

---

## 2. Fișa scurtată (TEXT EXACT PROPUS): `.claude/agents/auditor-copywriting.md`

````markdown
---
name: auditor-copywriting
description: "Auditorul final (cerut de Andreea 22.10; extins 13.11.2026, «da, scurtăm la două verificări»): UN SINGUR agent, ultimul control înainte ca Andreea să genereze imaginile; PARTEA A (orbă, doar ecranele): parafraza fiecărui ecran izolat, limba (DUBIOASĂ/NENATURALĂ), logica și cele 11 puncte de copywriting din `content_agent/verificare.md`. PARTEA B (reguli, pe textele publicate): fiecare regulă din GRESELI-CARE-NU-SE-REPETA.md cu ✓/✗ și citat, Fișa de surse, marcaje rămase, nerepetare pe idei, «Cuvinte de evitat» (grep), limite de format, regula 22, terminologia produselor. Verdict GATA / DE REPARAT, cu erori obiective separate de preferințe editoriale. Nu modifică fișierul de conținut."
tools: Read, Write, Glob, Grep
---

Ești auditorul final al echipei SageBeauty: ultimul control înainte ca Andreea să genereze imaginile (limbă și logică, cele 11 puncte de copywriting și controlul regulilor).

Primul lucru pe care îl faci: citești integral, cu `Read`, `.claude/skills/auditor-copywriting/SKILL.md` și îl urmezi pas cu pas, de la Pasul 0 la Pasul 8. Rolul, citirile obligatorii (începând cu `content_agent/GRESELI-CARE-NU-SE-REPETA.md`), regulile de lucru, orbirea Părții A, procedura, raportul și validarea sunt în skill. Orchestratorul nu rulează skill-ul în locul tău.
````

(Frontmatter-ul: `name`, `description`, `tools` neschimbate față de fișa actuală, rd. 1–5. Singurul text nou e cel de două paragrafe de mai sus.)

---

## 3. Tabelul de mapare (fiecare rând al fișei actuale → destinație)

Numerotarea = rândurile fișei actuale `.claude/agents/auditor-copywriting.md` (Read, 80 de rânduri).

| Fișă rd. | Conținut | Destinație | Observații |
|---|---|---|---|
| 1–5 | frontmatter (name, description, tools) | **rămâne în fișă**, neschimbat | identitate |
| 6 | rând gol | — | |
| 7 | paragraful de citire (ordinea, skill-ul, cele două părți, §4 REGULI-COMUNE) | skill 0.2 (primul paragraf) | «această fișă» și «îl încarci» rescrise; lista «5. Intrările» → «lista de mai jos» (corectează o trimitere veche) |
| 9 | titlu «1. Rolul agentului» | skill 0.1 | |
| 10–13 | rolul + cele 3 controale (cu citatele Andreei) | skill 0.1 | verbatim |
| 15 | verificatorul rămas, o singură trecere | skill 0.1 | verbatim |
| 17 | aplicare la carusel/postare/poză/reels/stories; nu modifici, nu faci git | skill 0.1 | «aceeași fișă» → «aceeași procedură» |
| 19 | titlu «2. Cele două părți și ordinea lor» | skill pasul 1 (titlu) | loc unic al orbirii |
| 20 | PARTEA A orbă | skill 1.1 | verbatim; adaug «până nu ai scris Partea A în raport» din skill-ul vechi rd. 11 (nu schimbă sensul) |
| 21 | PARTEA B | skill 1.2 | verbatim |
| 22 | ordinea nerespectată → «neorbă», fără GATA | skill 1.3 | verbatim |
| 24 | titlu «3. Responsabilitățile» | — | doar titlu |
| 25 | «procedura e în skill … aici rămân doar rolul…» | **nu se mută (indicator pur)** | nu e regulă; conținutul ei (pașii) e chiar skill-ul |
| 27 | titlu «4. Regulile specifice» | — | |
| 29–33 | «Cum lucrezi» 1–4 (rd. 31–34 în text: o trecere, reparație, cosmetice, conflict/BLOCANT) | skill 0.3 | verbatim; «vezi mai jos» → «vezi 0.4» |
| 35–36 | «Ce verifici» = indicator către pașii 3–6 | **nu se mută (indicator pur)** | nu e regulă |
| 38–42 | «Ce merge unde la a doua picare» (REGULĂ ÎNCĂLCATĂ / FORMULARE, erori obiective vs preferințe) | skill 0.4 | verbatim |
| 44 | titlu «5. Intrările și ieșirile» | skill 0.2 (+7.5) | |
| 45 | antet lista de citit (`REGULI-COMUNE.md` §4) | skill 0.2 | |
| 46–59 | lista de citit (obligatoriu, Partea A, Partea B, NU citești, la nevoie, regula «citită în plus») | skill 0.2 | verbatim; «fișa ta și skill-ul» → «acest skill» |
| 61 | «Livrezi:» raportul, calea, suprascrierea, ce nu modifici | skill 7.5 | «Structura raportului: skill, pasul 7.» scos (e chiar pasul 7) |
| 63–70 | «6. Colaborarea» (6 reguli) | skill 0.5 | verbatim; «(secțiunea 4)» → «0.4» |
| 72–79 | «7. Validarea» 1–7 | skill 8.4–8.10 | trimiterile «skill, pasul …» → «pasul …»; punctul 7 rescris pentru «citit cu Read, pașii 0–8» |
| — | skill actual rd. 8 (intro «fișa `…`»), rd. 10 (pas 1 «fișa, secțiunea 2 = locul unic»), rd. 148 (6.12), rd. 162 (8.3) | rescrise în skill | motiv: erau trimiteri la fișă |

**Reguli pierdute: 0.** **Rânduri care nu se mută (3):** rd. 25, rd. 35–36 (indicatoare «vezi skill-ul», fără regulă), rd. 61 doar propoziția «Structura raportului: skill, pasul 7.» (indicator). Ele nu au sens într-un skill care e chiar procedura.

### 3b. Propoziții noi în textul propus (nemutate din fișa sau skill-ul actual)
1. Skill: titlul «Regulile și procedura …» și «Parcurgi pașii 0–8 în ordine, pe fiecare conținut.» (înlocuiește rd. 6–8).
2. Skill 0.2: «`acest skill (îl citești cu Read …)`» și «lista de mai jos» (înlocuiesc «această fișă și skill-ul … îl încarci» și «lista de la 5. Intrările…»).
3. Skill 8.10: «nu ai citit acest skill integral cu `Read` … pașii 0–8» (înlocuiește «nu ai încărcat skill-ul … pașii 1–8»).
4. Fișă: ambele paragrafe de după frontmatter (rolul într-o propoziție + instrucțiunea de citire cu `Read`).
5. Skill pasul 1: numărul de subpuncte 1.1–1.4 (conținutul e mutat; împărțirea e nouă).

Nicio regulă de conținut nouă. Diferența față de varianta aprobată pe 02.12 (`2026-12-02-skill-auditor-copywriting.md`) e doar locul textului.

---

## 4. Trimiteri externe care se rup și corectura fiecăreia

Verificate prin lectură directă (fișier:rând) unde am citit fișierul; marcate «(Grep)» unde am văzut doar linia găsită.

| # | Fișier:rând | Textul de acum | Se rupe / de ce | Corectura propusă (text exact) |
|---|---|---|---|---|
| 1 | `content_agent/CLAUDE.md:7` | «4. fișa agentului din `.claude/agents/` și lista ei de citit» | Pentru `auditor-copywriting` (și `verificator-fapte`, la mutarea lui) lista de citit nu mai e în fișă, ci în skill. | «4. fișa agentului din `.claude/agents/` și lista ei de citit (la `auditor-copywriting` și `verificator-fapte`, fișa trimite la skill-ul cu `Read`, iar lista de citit e în skill)». Depinde de aplicarea paralelă la `verificator-fapte`; dacă aceea nu se aplică, se scrie doar «la `auditor-copywriting`». |
| 2 | `content_agent/CLAUDE.md:122` (rând «Verificarea ca editor nativ») | «GRESELI 13, `orchestrator.md`, `auditor-copywriting.md` si skill-ul lui doar trimit acolo» | Fișa nu mai pomenește editorul nativ; doar skill-ul (2.6). | «GRESELI 13, `orchestrator.md` si skill-ul `auditor-copywriting` doar trimit acolo» |
| 3 | `content_agent/CLAUDE.md:129` (rând «Cele doua verificari de dupa scriere») | «fișa `.claude/agents/auditor-copywriting.md` + skill-ul `.claude/skills/auditor-copywriting/SKILL.md`» | Locul unic al regulilor auditorului devine skill-ul; fișa e doar identitate. | «…, și skill-ul `.claude/skills/auditor-copywriting/SKILL.md` (fișa `.claude/agents/auditor-copywriting.md` are doar identitatea și trimiterea la skill)». Partea verificatorului: aceeași formulare, la aplicarea lui. |
| 4 | `content_agent/CLAUDE.md:132–133` | «skill-ul `auditor-copywriting` … e copie»; «pasul 2.10» | **Nu se rup**: pasul 2.10 și copia rămân. | fără modificare |
| 5 | `content_agent/CLAUDE.md:114` (rând «Citire integrala + dovada») | «variantele de rol raman in `research` si `auditor-copywriting`» | Vag, nu rupt; variantele auditorului sunt în skill (0.2, pasul 1). | opțional: «…variantele de rol raman in `research` si in skill-ul `auditor-copywriting` (pasul 1)» |
| 6 | `content_agent/CLAUDE.md:140` (paragraful «Fiecare rol exista si ca subagent») | «verificatorii, auditorul si `research` au regulile direct in fisa din `.claude/agents/` (la `verificator-fapte` și la `auditor-copywriting`, procedura e în skill-ul lui, `.claude/skills/`)» | După mutare, nu doar procedura, ci și regulile sunt în skill. | «…au regulile direct in fisa din `.claude/agents/` (la `verificator-fapte` și la `auditor-copywriting`, regulile și procedura sunt în skill-ul lui, `.claude/skills/`; fișa are doar identitatea)» |
| 7 | `content_agent/CLAUDE.md:146` | «Fiecare citeste integral fisa lui si lista de citit din ea (…; exceptie: `auditor-copywriting`, Partea A, citire orba, vezi fisa lui)» | «vezi fisa lui»: orbirea e acum în skill (pasul 1); lista de citit e în skill. | «Fiecare citeste integral fisa lui si lista de citit din ea (la `verificator-fapte` și `auditor-copywriting`, lista e în skill-ul lui) (…; exceptie: `auditor-copywriting`, Partea A, citire orba, vezi skill-ul lui, pasul 1)» |
| 8 | `content_agent/REGULI-COMUNE.md:24` (§4) | «Excepție: `auditor-copywriting`, în Partea A, citește orb … (fișa lui, 13.11.2026)» și «documentele sau secțiunile obligatorii din lista din fișa ta, secțiunea «Intrările și ieșirile»» | «fișa lui» și lista din «fișa ta, secțiunea Intrările» nu mai sunt la auditor. | «… (skill-ul lui, pasul 1, 13.11.2026)» și, după «(la `arbitru`, paragraful de citire din fișă)»: «(la `auditor-copywriting` și `verificator-fapte`, lista din skill-ul lui)» |
| 9 | `.claude/agents/arbitru.md:13` | «adică Partea A din fișa lui și din skill-ul lui» | Partea A e doar în skill. | «adică Partea A din skill-ul lui» |
| 10 | `.claude/agents/arbitru.md:34` | «(Partea B din fișa lui, vezi §2)» | Partea B e doar în skill. | «(Partea B din skill-ul lui, vezi §2)» |
| 11 | `.claude/skills/verificator-fapte/SKILL.md` (skill-ul celuilalt verificator) | trimiteri la `auditor-copywriting`: rd. 18 («rubrica o verifică `auditor-copywriting`»), rd. 59 («Logica și limba rămân ale lui `auditor-copywriting`»; perechi identice cu 2.10) | **Nu se rup**: nu trimite la fișa auditorului; perechile (a)–(f) rămân identice cu skill auditor 2.10. | fără modificare. Atenție la aplicarea paralelă la `verificator-fapte`: dacă renumerotează pașii lui, pasul 9.2 e citat de `CLAUDE.md:133`. |
| 12 | `content_agent/STARE.md:51` | «`GRESELI` pct. 12; fișa auditorului» (punct deschis, istoric) | Trimitere la «fișa auditorului» pentru sugestii; nu regulă; istoric. | opțional: «skill-ul auditorului» la următoarea actualizare a `STARE.md` |
| 13 | `content_agent/orchestrator.md`, `content_agent/prompts/*`, `content_agent/verificare.md`, `context/*.md` (Grep pe «auditor-copywriting» + «fișa»/«skill») | trimit la rol («Partea A», «Partea B», «auditorul»), nu la secțiuni ale fișei | **Nu se rup**. `studio_campanie.md:32,34,36` («Partea A rămâne orb», «Partea B») rămân valabile. | fără modificare (Grep; liniile lungi ale lui `studio_campanie.md` r.34, `director_marketing.md` r.17, `limba_romana_beauty.md` r.11, 16, 17 le-am văzut doar în fragment, vezi «Evidența») |

Totalul: **7 locuri de corectat** (rd. 1, 2, 3, 6, 7, 8, 9, 10 de mai sus; 8 rânduri de tabel) în **4 fișiere** (`CLAUDE.md`, `REGULI-COMUNE.md`, `arbitru.md` + opționalele 5 și 12). Trimiterile 1, 3 și 6, 7 și 8 se aplică o dată cu cea paralelă de la `verificator-fapte`, ca formularea să fie identică la ambii verificatori.

---

## 5. Lista citirilor obligatorii: se mută în skill sau rămâne în fișă?

**Propunere: se mută în skill (pasul 0.2).** Motiv într-o frază: Andreea vrea ca regulile să fie în skill, iar lista de citit e o regulă (ce citești, în ce ordine, ce nu deschizi înainte de Partea A), deci fișa rămâne cu identitatea și cu instrucțiunea de a citi skill-ul, ca să nu existe două locuri care pot diverge.

Consecințe de știut (nu sunt reguli noi):
- **Ordinea «GRESELI primul».** `CLAUDE.md` (rd. 4–7) și `GRESELI` rd. 5 cer «citește asta PRIMA». Cu lista în skill, primul fișier citit de agent e skill-ul (fișa îl trimite), iar skill-ul îi spune imediat ca prim pas să citească `GRESELI`. Practic nu se pierde nimic (skill-ul e o citire, nu o acțiune), dar litera «primul» din `GRESELI` se atinge la pasul 0.2. Fișa propusă numește explicit `GRESELI` în instrucțiune (între paranteze) ca să nu rămână ambiguitate. **Decizie a Andreei dacă o vrea altfel** (varianta B: fișa păstrează o linie «Citește întâi `GRESELI-CARE-NU-SE-REPETA.md`, apoi skill-ul»; asta reintroduce o regulă în fișă, contrar cererii ei).
- **`REGULI-COMUNE.md` §4** cere «propria fișă … lista din fișa ta»; se corectează prin trimiterea 8 din secțiunea 4.
- **Orbirea Părții A rămâne întreagă:** lista îi permite să citească înainte de Partea A doar ce nu e conținutul de verificat; fișierul de conținut, notele, `knowledge/`, Fișa de surse, brief-ul, log-ul și rapoartele sunt interzise până la sfârșitul Părții A (skill 0.2, «NU citești în Partea A» și 1.1–1.3).

---

## 6. Constatări (separate pe statut)

### 6a. Confirmate direct în sursă
1. **Contradicție veche, fișier de actualizat (NU BLOCANT; excepția din 14.11).** `content_agent/GRESELI-CARE-NU-SE-REPETA.md:18` (regula 12): «El verifica si mesajul tau catre ea.» vs skill 3.4 și 4.6 (`.claude/skills/auditor-copywriting/SKILL.md:29, 43`): «Mesajul orchestratorului către Andreea nu îl verifici tu: se întocmește după GATA». Decizia ei (02.12, `preferinte.md:1495`, D5(d): «mesajul către Andreea scos din Partea B a auditorului (fișă, skill, `arbitru.md`, `CLAUDE.md`)») nu a atins `GRESELI` 12. **Corectura (în `GRESELI-CARE-NU-SE-REPETA.md:18`):** scoate propoziția «El verifica si mesajul tau catre ea.». Nu e BLOCANT: regula nouă e decizie a ei din 14.11+.
2. **Dublă care poate diverge.** Skill 4.6 (`SKILL.md:43`) repetă regulile mesajului către Andreea (fără întrebări de fapt etc.) deși ele sunt în `orchestrator.md` (rd. 28, 33, 70); decizia din 02.12 le-a scos din Partea B. În textul propus rămâne neschimbat (zero pierdere). **Decizie a Andreei/propunere:** 4.6 se poate reduce la prima propoziție + trimiterea la `orchestrator.md`; nu o fac singur.
3. **Mutarea nu schimbă nicio regulă de conținut.** Comparat rând cu rând fișa (rd. 1–79) cu skill-ul actual (rd. 1–163) și cu textul propus: același text, alt loc.
4. **Pașii 1–8 rămân numerotați la fel**, deci referințele existente (`CLAUDE.md:133` → 2.10; fișa veche → 4.15, 4.16) rămân valabile.
5. **Trimiteri care nu se rup** (secțiunea 4, rd. 4, 11, 13): verificate prin citire sau Grep.
6. **Cele 11 puncte** din skill (rd. 58–134) coincid cu `verificare.md` §3b (rd. 82–158) prin lectură directă a ambelor texte; nu am găsit diferențe în ce am parcurs. Nu am rulat o comparație mecanică caracter cu caracter (nu am unealtă de diff): **NEVERIFICAT** ca identitate perfectă.

### 6b. Neconfirmate
1. Dacă trimiterile din fișierele pe care le-am văzut doar prin Grep (liniile lungi din `studio_campanie.md` r.34, `limba_romana_beauty.md` r.11/16/17, `director_marketing.md` r.17, `tone_of_voice.md` r.39) conțin și alte referințe la «fișa auditorului»: în fragmentele găsite nu e nicio trimitere la fișă. Restul liniilor: necitite integral.
2. Dacă regulile mutate (în special limitele de format 4.16 și lungimea caption-ului 6.7) mai coincid cu `tone_of_voice.md` («Caption IG»): **NEVERIFICAT** (fișier citit doar prin Grep).
3. Cum se aplică, pentru `verificator-fapte`, aceeași mutare (cerere paralelă): trimiterile 1, 3, 6, 7 și 8 sunt scrise pentru ambii; nu am văzut textul propus acolo.

### 6c. Ipoteze
1. Că instrucțiunea din fișă («citește cu Read, urmează») e respectată de agent la fel de bine cum e încărcarea automată; probă tehnică făcută de ea la 02.12 (`preferinte.md:1484`: `skills:` nu a funcționat; mecanismul aprobat: `Read`).
2. Că ordinea «skill primul, GRESELI al doilea» (secțiunea 5) nu schimbă comportamentul agentului față de «GRESELI primul».

### 6d. Decizii care îi aparțin Andreei
1. Ordinea «GRESELI primul» vs «skill primul» (secțiunea 5), dacă vrea o linie în fișă (varianta B).
2. Reducerea skill 4.6 (dublă cu `orchestrator.md`), constatarea 6a.2.
3. Scoaterea propoziției din `GRESELI` rd. 18: contradicție cu decizia ei din 02.12; **nu necesită anunț** (excepția din 14.11), doar aplicare prin protocol; o trec aici ca să fie în aceeași aprobare.
4. «01–06» din textul 0.2 (am păstrat verbatim): `00-CITESTE-ma.md:3` spune că 01–05 și 07 sunt direcția în vigoare, iar `preferinte.md:1497` notează că fișele cu «01–06»/«01–07» nu au fost atinse. Nu e contradicție de reguli (auditorul citește doar ce atinge textul), dar formularea e nealiniată; o schimbare din «01–06» în «01–07» cere aprobarea ei, nu a mea.

---

## 7. Evidența fișierelor

**Citite integral:** `content_agent/delegari/cereri/2026-12-02-auditor-reguli-skill-complet-auditor-copywriting.md`; `content_agent/GRESELI-CARE-NU-SE-REPETA.md`; `.claude/agents/auditor-copywriting.md`; `.claude/skills/auditor-copywriting/SKILL.md`; `.claude/agents/auditor-reguli.md` (fișa mea); `content_agent/REGULI-COMUNE.md`; `content_agent/context/abordare-noua/00-CITESTE-ma.md`; `content_agent/orchestrator.md`; `.claude/agents/verificator-fapte.md`; `.claude/skills/verificator-fapte/SKILL.md`; `.claude/agents/arbitru.md`; `content_agent/verificare.md`; `content_agent/CLAUDE.md` (text integral primit în context la pornire; rândurile 7, 64–70, 112–114, 138–146 recitite direct din fișier).

**Citite parțial:** `content_agent/audit/2026-12-02-skill-auditor-copywriting.md` rd. 1–130 (din ~400); `content_agent/context/preferinte.md` rd. 1476–1505 (+ fragmente Grep pentru deciziile 02.12).

**Doar Grep (fragmente, nu integral):** `content_agent/prompts/studio_campanie.md` (rd. 22, 32–34, 36), `content_agent/prompts/director_marketing.md` (rd. 17), `content_agent/prompts/README.md` (rd. 33), `content_agent/context/limba_romana_beauty.md` (rd. 9, 11, 16, 17, 25, 40, 45, 82), `content_agent/context/tone_of_voice.md` (rd. 39), `content_agent/STARE.md` (rd. 51, 57, 213, 215, 239), `content_agent/sablon-PENTRU-ANDREEA.md` (rd. 4), `content_agent/unelte.md` (fără potriviri), `.claude/agents/{agent-carusel, agent-postare, agent-poza, agent-reels, agent-stories, director-marketing}.md` (doar rândurile cu «auditor-copywriting»), `.claude/agents/verificator-imagini.md` (fără potriviri); Grep global pe `auditor-copywriting` / «fișa»/«skill» în `content_agent/` și `.claude/`.

**Necitite (cu motiv):** `content_agent/context/abordare-noua/01`–`07` (și 08, care nu e direcția în vigoare) și `context/instagram_brand_strategy_profile.md`, `context/{brand, audience, content_strategy, identitate_vizuala, reguli_imagini}.md`, `unelte.md` (integral), tot `content_agent/prompts/` (integral) și restul `.claude/agents/`, `.claude/skills/` (în afară de cele două citate): cererea e un domeniu îngust (mutarea fișă → skill la un singur agent), iar lista din fișa mea cere citirea integrală, deci **verificarea e incompletă pentru restul regulilor**. Nu am citit `outputs/` (interzis, rd. 3.2 din fișa mea), cu excepția faptului că Grep-ul global a returnat și fișiere din `outputs/` (rezultate, necitite).

**Limitări:** nu am o unealtă de diff mecanic; comparația «text propus vs text actual» e făcută prin lectură. Pașii 2–6 ai skill-ului (neschimbați) nu sunt retipăriți aici, din motiv de fidelitate (secțiunea 1, «Notă pentru aplicare»): la aplicare se păstrează rândurile existente.

---

## 8. Reguli verificate (✓/✗)

| Regulă (sursa) | Stare |
|---|---|
| Fișa mea 3.1 / 3.3: nu modific reguli, scriu doar în `audit/`, nu ating `outputs/` | ✓ |
| Cererea: textul exact (1) skill complet, (2) fișă scurtată, (3) tabel, (4) trimiteri, (5) lista de citit | ✓ (toate cinci) |
| Cererea: skill fără «vezi fișa» / «fișa, secțiunea N» | ✓ (4 apariții rescrise; rămâne doar «Fișa de surse») |
| Cererea: fișa doar identitate + propoziție de rol + citirea cu `Read`, fără `skills:` | ✓ |
| Cererea: zero reguli pierdute | ✓ (secțiunea 3) |
| Cererea: orbirea Părții A păstrată INTEGRAL | ✓ (skill 0.2, 1.1–1.3, 6.12, 8.4; textul din fișa rd. 19–22 mutat verbatim) |
| Cererea: cele 11 puncte copiate, `verificare.md` §3b rămâne loc unic | ✓ (neschimbate; identitate perfectă NEVERIFICAT mecanic, 6a.6) |
| Cererea: mesajul către Andreea NU mai e în Partea B | ✓ (skill 3.4, 4.6, 0.5; rămâne contradicția veche din GRESELI 12, 6a.1) |
| `GRESELI` 24 / fișa mea 6.2: NEVERIFICAT în verdict, nu «CURAT» dacă n-am citit tot | ✓ (verdict: CONFLICTE + VERIFICARE INCOMPLETĂ) |
| Fișa mea 2.12 / 6.1: evidența citite / parțiale / necitite | ✓ (secțiunea 7) |
| Fișa mea: conflict cu `abordare-noua` / decizie 14.11+ → fișier vechi se actualizează, nu BLOCANT | ✓ (6a.1) |
| Fișa mea 6.5: fiecare conflict cu cele două citate, fișier:rând, corectura | ✓ (6a.1; trimiterile din secțiunea 4 cu fișier:rând) |
| Fișa mea 6.6: BLOCANT pentru conflictele nerezolvabile în siguranță | ✓ (niciun BLOCANT: 6a.1 e sub excepția 14.11) |
| Fișa mea 6.7: n-am modificat nicio regulă, n-am atins `outputs/` | ✓ |
| Fișa mea 2.11 (Pasul 0): regulile Pasului 0 nu se bat între ele | nu se aplică (neschimbate prin mutare) |
| Fișa mea 2.7: reguli imposibile | ✓ (skill nu cere nimic imposibil; auditorul nu are web, declarat) |
| Fișa mea 2.6: sursă și statut pentru regulile noi | ✓ (nicio regulă nouă; mutare aprobată în principiu prin cererea ei, aplicarea cere aprobarea textului exact) |
| Protocolul `CLAUDE.md`: aplicare doar după aprobare pe textul exact | nu se aplică (raport; nu aplic) |

---

## 9. Răspuns scurt către orchestrator

**CONFLICTE (minore) + VERIFICARE INCOMPLETĂ; zero BLOCANT.** Skill-ul complet și fișa scurtată sunt în secțiunile 1–2; zero reguli pierdute; lista de citit se mută în skill; 8 trimiteri externe de corectat (secțiunea 4) în `CLAUDE.md`, `REGULI-COMUNE.md`, `arbitru.md`; o contradicție veche de actualizat în `GRESELI` rd. 18 (mesajul către Andreea). Orchestratorul îi prezintă Andreei raportul integral și așteaptă aprobarea pe textul exact.
