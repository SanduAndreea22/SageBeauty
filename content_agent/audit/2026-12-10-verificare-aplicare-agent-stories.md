# Audit de reguli, pasul 5 (verificarea aplicării) + texte exacte rămase: `agent-stories` (agentul 5 din 14)

Data: 2026-12-10. Autor: `auditor-reguli`. Cererea: `content_agent/delegari/cereri/2026-12-10-auditor-reguli-agent-stories-verificare-si-texte.md` (citită integral, nemodificată). Cuvintele ei (10.12): «Ok pe recomandări, la toate 1–16. Î10: textul exact pentru identitate_vizuala.md îl scrie auditorul după răspuns. Aplică textele exacte.»
**Nu am modificat nicio regulă, fișă, prompt sau fișier din `outputs/`. Am scris doar acest raport.** Textele din Partea 2 sunt CIORNĂ, neaplicate; se aplică doar după aprobarea ei pe text exact (pasul 3 din protocol).

**VERDICT: CONFLICTE (mici, fără BLOCANT); VERIFICARE INCOMPLETĂ (nu dau CURAT).** Aplicarea din 10.12 este în mare parte fidelă raportului din 09.12 (secțiunea 1.1), dar am găsit 14 puncte de corectat (V1–V14), dintre care cele mai importante: V1 (15 trimiteri «prompt rd. N» din fișă duc acum la rânduri greșite, două sunt circulare), V6 (3b, punctul 35, contrazice răspunsul ei la Î10), V8–V9 (reziduuri vechi în fișiere comune: memento-ul și «fără text în imagine»). NEVERIFICAT: secțiunea 4.

## Partea 1 — Verificarea aplicării (pas 5)

### 1.1 Ce am verificat și rezultatul

**(1) Textele aplicate = textele din raport, cu abaterile mărturisite.**
- **F0–F8 (fișa):** identice cu raportul: tools `Read, Write, Edit, Grep` (rd. 4), descrierea (rd. 3), citirea de la rd. 7, §1 rd. 14, trimiterile din §2 (rd. 18–24), §3 scurt (rd. 27–37), §4 pachet (rd. 92–97), §5 rd. 102, §6 (rd. 108–115); memento-ul (vechiul rd. 102) șters (Î5). ✓
- **3b (40 de puncte):** 1–9, 13, 15–16, 18, 21–26, 28, 30–34, 36, 38–40 identice cu raportul. Puncte schimbate față de raport: 10, 11, 12, 14, 19, 20, 27, 29, 35, 37 (vezi mai jos). ✓ cu abaterile.
- **Abateri mărturisite, confirmate în text:** (a) rd. 22 din fișă: «(3b, punctele 8–18)» e înaintea punctului final, în afara parantezei «(… prompt de imagine 9:16 în română)»: acceptabil, nu e defect de sens. (b) marcajul `[DE CONFIRMAT]` scos de la 10, 11, 12, 19, 27, 29, 37 și înlocuit cu «Andreea, 10.12.2026» (rd. 54, 55, 56, 65, 73, 75, 87): confirmat. Rămâne la punctul 4 (rd. 46) și 35 (rd. 83), plus definiția din antetul 3b (rd. 40). Formulările adăugate de orchestrator: pct. 11 «emoji-ul din sticker-ul slider se numără în acel unu» (rd. 55); pct. 14 «„Fără text în imagine” înseamnă fără text ADĂUGAT în imagine; pe ambalaje doar scrisul din poza de referință» (rd. 58); pct. 37 «Memento-ul … nu se aplică la Stories, care nu au descriere; fără regulă nouă despre eticheta AI» (rd. 87); pct. 12 «confirmat la Stories: Andreea, 10.12.2026» (rd. 56). (c) memento F8: șters, confirmat. Referințele «(C2)», «(C4)», «(C8)», «(C9)», «(Î4)» etc.: scoase, confirmat (Grep pe `\(C\d+|Î\d+` în fișă: 0 rezultate; în prompt: 0).
- **Prompt P1–P10:** P1 (rd. 4), P2 (rd. 5), P3 (rd. 7), P4 (rd. 9), P5 (rd. 13), P6 (rd. 25–26 și 30), P7 (rd. 93), P8 (rd. 99), P9 (rd. 101), P10 (rd. 37 și 78): toate aplicate cu textul din raport. ✓ Atenție: promptul are acum 106 de rânduri (nu 117): blocurile înlocuite (P1, P3–P5, P7) au scurtat fișierul cu ~10–11 rânduri, deci numerotarea s-a mutat (vezi V1).
- **2.C (`orchestrator.md`, rd. 72):** bulletul `agent-stories` identic cu raportul, la locul cerut (după `agent-reels`). ✓
- Intrarea din `preferinte.md` rd. 1641–1646 există, cu aplicarea și lista «Nerezolvat» (corespunde Părții 2). ✓

**(2) Trimiterile «3b, punctul N».** Verificate toate (fișă rd. 18–24, 28–37; prompt rd. 5, 9, 13; interne 3b: pct. 8→17, 11→26, 18→8, 20→31, 26→11): toate duc la punctul potrivit. ✓ (3b, punctul 22 = terminologie; 30 = două interpretări; 34 = metoda/Canva/«ilustrație AI»; 19 = pasul 0; 21 = ce nu inventezi; 12 = sticker/quiz; 27 = nerepetare; 5 = rubrica; 6 = ce sunt Stories; 7 = sursa; 3 = platforme/titlul TikTok.) **Dar:** trimiterile din 3b la **rândurile promptului** («prompt rd. N») sunt vechi: V1.

**(3) Rămășițe de lectură în afara fișă/prompt/pachet.** Fișa: nicio instrucțiune de citit alt fișier (rd. 7 și 92–97 curate). Prompt: banner-ele P1–P5 înlocuite; rămân trei fraze care încă sună a «ia/verifică din repo»: V2 (rd. 106), V3 (rd. 64), V4 (rd. 48). Alte fișiere: `content_agent/CLAUDE.md` (rd. 33, 142, 192) și `unelte.md` (rd. 19) doar numesc agentul/promptul, nu dau listă de citit pentru el. `agent-postare`, `agent-poza`, `agent-reels`, `director-marketing` nu dau instrucțiuni de citire pentru `agent-stories` (Grep pe «Stories»): ✓.

**(4) Contradicții cu sursele și cu ceilalți patru agenți.**
- **«Format 4:5.» vs 9:16:** fără contradicție. `agent-postare` rd. 86 și `agent-poza` rd. 77 scriu «4:5 (feed; 9:16 doar la Stories/Reels)»; `verificare.md` rd. 162 la fel; 3b, punctul 14, spune explicit «9:16 (nu 4:5)»; `agent-poza` rd. 108 «Verifici punctual: 4:5» privește poza, nu Stories. ✓ (`agent-carusel` rd. 82/86 conține «4:5» în rânduri lungi pe care le-am văzut doar prin Grep: NEVERIFICAT contextul lor exact, dar postare și poză au aceeași formulă cu excepția pentru Stories.)
- **Nu e BLOCANT niciun conflict.** Cele de mai jos au un pol din decizia ei din 10.12 (fișierul vechi se actualizează, `GRESELI` rd. 3): V6, V8, V9.

**(5) `[DE CONFIRMAT]` doar unde trebuie.** Punctul 4 (diacritice la Stories): corect marcat, niciuna din Î1–16 nu l-a acoperit. Punctul 35: marcat din cauza propoziției «fără produse plutind», dar Î10 a acoperit-o: **marcajul trebuie scos** (V6). Punctele 10, 11, 12, 19, 27, 29, 37: scoase corect, fiecare are răspunsul ei (Î9b, Î6, Î2, Î9a, Î7, Î3, Î5). Nu mai e niciun alt marcaj în fișă (Grep). ✓ cu V6.

**(6) Referințe la conflicte (C/Î) în 3b:** niciuna (Grep: 0). ✓

### 1.2 Constatările V1–V14

**V1. (trimiteri rupte; fișier de actualizat) «prompt rd. N» din fișă duc la rânduri greșite.** În `.claude/agents/agent-stories.md` sunt 15 rânduri cu «prompt rd.» (46, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 65, 73, 87), toate cu numerotarea promptului de dinainte de P1–P7. Exemple: rd. 50 «(prompt rd. 25–27 …)» → rândurile 25–27 de azi sunt «Sursa ideii»; rd. 73 «prompt rd. 108» → promptul are 106 rânduri; rd. 59 «prompt rd. 12–14» și rd. 60 «prompt rd. 10» → azi sunt banner-ele care trimit înapoi la 3b, punctele 15–16 (trimitere circulară). Singura rămasă valabilă: «prompt rd. 5» (rd. 65). Promptul azi: Frame 1 rd. 37–43, Frame 2 rd. 44–46, Frame 3 rd. 47–48, fundal rd. 50–57, «Reguli» rd. 61–68, format rd. 70–89, «După livrare» rd. 95–101. **Corectura propusă (în `agent-stories.md`, doar înlocuiri de trimitere, fără schimb de sens; numerele nu se mai folosesc, locul unic rămâne titlul secțiunii din prompt):**
- rd. 46 (pct. 4) «(prompt rd. 63; …)» → «(prompt, «Ce generează», fundalul; …)»
- rd. 50 (pct. 6) «prompt rd. 25–27, fără dată în sursă» → «prompt, paragraful «Stories nu sunt conținut nou», fără dată în sursă»
- rd. 51 (pct. 7) «prompt rd. 29–41» → «prompt, «Sursa ideii — obligatoriu»»
- rd. 52 (pct. 8) «prompt rd. 47–53» → «prompt, «Ce generează», Frame 1»
- rd. 53 (pct. 9) «prompt rd. 54–56» → «prompt, «Ce generează», Frame 2»
- rd. 54 (pct. 10) «prompt rd. 57–59» → «prompt, «Ce generează», Frame 3»
- rd. 55 (pct. 11) «prompt rd. 61, 77» → «prompt, «Ce generează» (textul exact) și «Reguli» (emoji)»
- rd. 56 (pct. 12) «prompt rd. 74» → «prompt, «Reguli», «Variază sticker-ul»»; «prompt rd. 75–76» → «prompt, «Reguli», «Quiz doar cu răspuns sigur»»
- rd. 57 (pct. 13) «prompt rd. 71–73» → «prompt, «Reguli», «Când se postează»»
- rd. 58 (pct. 14) «prompt rd. 63–67» → «prompt, «Ce generează», fundalul»
- rd. 59 (pct. 15) «prompt rd. 12–14; `notite.md`» → «`notite.md`» (se scoate trimiterea la prompt, circulară)
- rd. 60 (pct. 16) «prompt rd. 10» → se scoate (circulară)
- rd. 65 (pct. 19) «prompt rd. 5» → «prompt, banner «PASUL 0»»
- rd. 73 (pct. 27) «prompt rd. 108» → «prompt, «După livrare»»
- rd. 87 (pct. 37) «prompt rd. 80–99» → «prompt, «Format de livrare» și «După livrare»»
Notă: la ceilalți patru agenți aplicați, Grep pe «prompt rd.» = 0 rezultate (numai `agent-stories` are problema).

**V2. (reziduu; prompt) «Continutul pentru care se fac Stories (daca lipseste, ia cel mai recent din log — vezi mai sus)»** (prompt rd. 106) vs 3b, punctul 7, și pachetul: sursa o numește orchestratorul, agentul nu alege din log. Același loc: prompt rd. 27–28 «marcheaza asta in raport» vs 3b pct. 7 «scrii în fișier «LIPSEȘTE DIN PACHET: conținutul sursă» și te oprești». **Corectura (în `prompts/instagram_stories_prompt.md`):** rd. 106 «(daca lipseste, ia cel mai recent din log — vezi mai sus)» → «(dacă lipsește, îl numește orchestratorul în pachet — vezi mai sus)»; rd. 27–28 «marcheaza asta in raport; orchestratorul o intreaba pentru ce vrea Stories — nu genera o idee de la zero» → «scrii în fișier «LIPSEȘTE DIN PACHET: conținutul sursă» și te oprești; orchestratorul o întreabă pentru ce vrea Stories; nu genera o idee de la zero».

**V3. (reziduu; prompt) «verifica in `log.md`»** (prompt rd. 64): agentul primește doar ultimele 7 rânduri și rândurile de Stories în pachet. **Corectura:** «**Variaza sticker-ul** — nu folosi acelasi tip (ex: sondaj) de trei ori la rand; verifica in `log.md`.» → «**Variază sticker-ul**: nu folosi același tip (ex.: sondaj) de trei ori la rând; compari cu rândurile din `log.md` din pachet (3b, punctul 12).»

**V4. (reziduu; prompt) «sticker de link/mention daca e cazul»** (prompt rd. 48) vs 3b, punctul 10 (doar dacă brief-ul numește ținta; Î9b). **Corectura:** «si sticker de link/mention daca e cazul» → «și sticker de link/mention doar dacă brief-ul numește ținta (3b, punctul 10)».

**V5. (fără conflict) Antetul 3b și F1** spun «`Glob` nu îl folosești», iar frontmatter-ul nu mai are `Glob`: redundanță inofensivă. Nu propun schimbare.

**V6. (fișier vechi de actualizat; decizia ei din 10.12, Î10) 3b, punctul 35, contrazice răspunsul ei.** `agent-stories.md` rd. 83: ««Fără produse plutind în aer» (`identitate_vizuala.md` pct. 5) e scris pentru feed: la fundalul de Stories `[DE CONFIRMAT]`.» vs Î10 («regulile vizuale 1, 5, 6 se aplică și fundalului de Stories», `preferinte.md` rd. 1643); regula 5 conține «Fără produse plutind în aer» (`identitate_vizuala.md` rd. 28–29). Nu e BLOCANT (pol din decizia ei). **Corectura (în `agent-stories.md`, punctul 35, două locuri):** (i) «`identitate_vizuala.md` pct. 1, 6, 8» → «`identitate_vizuala.md` pct. 1, 5, 6, 8»; (ii) ultima propoziție → ««Fără produse plutind în aer» (`identitate_vizuala.md` pct. 5) se aplică și fundalului de Stories (Andreea, 10.12.2026).» (marcajul `[DE CONFIRMAT]` dispare). Se aplică în același lot cu T1 (rândul din `identitate_vizuala.md`).

**V7. (redactare, minor) 3b, punctul 19, rd. 65:** «(`studio_campanie.md` și `REGULI-COMUNE.md` §6 nu numesc Stories; Andreea, 10.12.2026)»: data stă lângă un fapt de verificare (că sursele nu numesc Stories), nu lângă decizia ei (oprirea). **Corectura:** «(`studio_campanie.md` și `REGULI-COMUNE.md` §6 nu numesc Stories; oprirea: Andreea, 10.12.2026)».

**V8. (reziduuri vechi; Î5 aprobată, fișiere comune, pentru lotul de la sfârșit)** Memento-ul «descrierea a apărut pe fiecare platformă» mai e cerut fără excepție în: `verificare.md` rd. 11 («§5d = "verifica dupa postare ca descrierea a aparut pe TikTok si pe Instagram"») și rd. 194; `orchestrator.md` rd. 33 («…și memento-ul „verifică dacă descrierea a apărut pe fiecare platformă” după postare»); `sablon-PENTRU-ANDREEA.md` rd. 14. Fișa Stories (pct. 37) spune deja că nu se aplică la Stories; fără excepție în sursele comune, un agent care le-ar citi ar vedea o contradicție, iar orchestratorul ar adăuga memento-ul la mesajul pentru Stories. Text exact: T6.

**V9. (reziduuri vechi; Î11 aprobată) «fără text în imagine» fără nuanța «adăugat»:** prompt rd. 56 («fara text scris in imagine»); `agent-stories.md` 3b, punctul 36, rd. 84 («fără text în imagine»); `verificator-imagini.md` rd. 33 («**Stories:** fundalul 9:16, fără text în imagine»); `unelte.md` rd. 19 («(fără text în imagine)»). Citit literal, un fundal «produs pe blat» pică la verificator, deși pct. 14 din 3b îl permite. Text exact: T5.

**V10. (reziduu; prompt) Exemplele din prompt sunt scrise fără diacritice** (rd. 38–41, 45, 48: «Ti se topeste fondul de ten pana la pranz?», «Waterproof rezista la orice?», «Cat de des te exfoliezi?», «Ce vrei sa demontam data viitoare?», «Raspunsul e in postarea de azi»), iar 3b, punctul 4, cere diacritice la textul de pe ecran și al sticker-elor (`[DE CONFIRMAT]`, încă neconfirmat). Exemplele sunt ce copiază agentul. Nu e BLOCANT. Text: T7 (opțional, de aprobat odată cu confirmarea punctului 4 sau independent: scrierea corectă a exemplelor nu contrazice nicio regulă).

**V11. (decizie care îi aparțin Andreei) Formulările scrise de orchestrator în 3b** la punctele 11 (propoziția despre emoji-ul slider), 14 (propoziția «ADĂUGAT»), 37 (memento + «fără regulă nouă») și 12 («confirmat la Stories») nu sunt din textele aprobate de ea (raportul nu avea text exact pentru ele; ea a spus «Aplică textele exacte»). Intrarea din `preferinte.md` rd. 1644 le declară. Corespund hotărârilor ei (Î6, Î11, Î5, Î2). **Recomandare:** le aprobă ea explicit odată cu Partea 2 (T2, T5, T6 repetă aceleași formulări ca să fie citate exact).

**V12. (verificare, OK) «Format 4:5.» la Stories:** vezi (4) mai sus. ✓

**V13. (verificare, OK) 3b, punctul 8 și C1 (sticker doar dacă brief-ul îl pune):** aliniat în prompt (rd. 37, 78); `content_agent/CLAUDE.md` rd. 33 spune deja «daca brief-ul il pune». ✓

**V14. (informativ, fișier de la sfârșit)** Fișele comune propuse în raportul din 09.12 (secțiunea 3: `REGULI-COMUNE.md` §4, `CLAUDE.md` rd. 7 și tabelul «Loc unic», GRESELI rd. 5) nu sunt încă aplicate, conform deciziei ei (Î16: la sfârșit). Nu e defect acum; până atunci `CLAUDE.md` rd. 7 și `REGULI-COMUNE.md` §4 încă nu menționează `agent-stories` la excepție (NEVERIFICAT dacă au fost aplicate între timp excepțiile celorlalți patru agenți: nu am citit acele locuri în această rulare).

## Partea 2 — Texte exacte de propus (NEAPLICATE; se aplică doar după aprobarea ei)

Numerele de rând sunt cele de azi (10.12.2026). Fiecare text: fișier, rând, vechi → nou.

### T1. Î10: rândul pentru `context/identitate_vizuala.md`, după rd. 8
Se adaugă, ca rând nou imediat după rd. 8 (rămâne în blocul citat, cu «>» în față):
«> Stories (Andreea, 10.12.2026): regulile 1 (aproape, nu de departe), 5 (lumină naturală, nu de reclamă; fără produse plutind în aer) și 6 (realism) se aplică și fundalului de Stories; lumina după rubrica conținutului sursă (`abordare-noua/03`), implicit naturală.»
Observații: (a) data corectă e **10.12.2026** (răspunsul ei), nu 09.12 din ciorna raportului. (b) După răspunsul ei, 3b, punctul 35, **pierde** `[DE CONFIRMAT]` (V6, textul exact acolo). (c) Aliniere cu rd. 5–7 din același fișier, care spun «pentru tot conținutul de feed»: noul rând le extinde la Stories; nu se schimbă rd. 5–7. (d) Rd. 8 în sine («regula 5 … privesc feedul») are acordul greșit («regula 5 … privesc»), dar nu fac parte din cererea ei; nu propun schimbare.

### T2. Î6: exemplele cu doi emoji pe frame (prompt rd. 40 și 45; azi nu mai sunt rd. 50 și 55)
Citite strict, cele două exemple au un singur emoji fiecare; apar doi emoji pe frame doar dacă textul de pe ecran mai are unul la frame 1 sau dacă frame 2 are slider. De aceea textul de mai jos spune explicit regula și rescrie exemplele.
- `prompts/instagram_stories_prompt.md` rd. 40: «   - **Slider emoji**: pentru o reactie de intensitate ("Cat de des te exfoliezi?" 🧴)» → «   - **Slider emoji**: pentru o reacție de intensitate ("Cât de des te exfoliezi?", slider cu 🧴); emoji-ul slider-ului e singurul emoji al frame-ului, deci textul de pe ecran rămâne fără emoji»
- rd. 45 (în Frame 2): «unde e ("Raspunsul e in postarea de azi 👇")» → «unde e ("Răspunsul e în postarea de azi 👇"; singurul emoji al frame-ului: dacă frame-ul are slider, 👇 se scoate)»
- rd. 67: «Maxim 1 emoji pe frame.» → «Maxim 1 emoji pe frame (emoji-ul din sticker-ul slider se numără în acel unu).»
3b, punctul 11, rămâne cum e aplicat (identic ca sens). 

### T3. Î8a: fără 5 variante de hook la Stories; «hook: <tip>» în log
- **`agent-stories.md`, 3b, punctul 17 (rd. 61):** după «(`tone_of_voice.md`, «Hook-uri», care numește «primul frame de Story»; Andreea, 17.11.2026):» se inserează: «hook-ul vine din brief (tipul, iar formularea dacă brief-ul o dă); fără brief îl alegi tu și scrii tipul în fișier, la linia «FRAME 1 — HOOK: <tip>»; la Stories nu propui 5 variante și nu aștepți avizul directorului (Andreea, 10.12.2026). Textul hook-ului:» apoi continuă «una, cel mult două propoziții scurte, …». Iar propoziția «Tipul de hook e diferit de ultimele 2 din log.» → «Tipul de hook e diferit de ultimele 2 din log (câmpul «hook: <tip>» din rândurile din pachet; un rând fără «hook:» = NEVERIFICAT pentru acea comparație, scris în linia `Verificare:`; nu cauți în repo).» (Partea cu NEVERIFICAT e propunerea mea: cele două rânduri vechi de Stories din log, rd. 12 și 16, nu au hook.)
- **`agent-stories.md`, 3b, punctul 38 (rd. 88):** vezi T4 (același punct).
- **`prompts/instagram_stories_prompt.md` rd. 43:** «   Textul de deasupra sticker-ului respecta regulile de hook din `tone_of_voice.md`.» → «   Textul de deasupra sticker-ului respectă regulile de hook din `tone_of_voice.md`. Hook-ul vine din brief; fără brief îl alegi tu și scrii tipul la «FRAME 1 — HOOK: [tipul]»; fără 5 variante și fără aviz de director (Andreea, 10.12.2026; 3b, punctele 17 și 38).»
- **Rândul din log (prompt rd. 98–99 și `agent-stories.md` rd. 106):** «ideea centrala + tipul de sticker, calea fisierului» → «ideea centrala + tipul de sticker + «hook: <tip>», calea fisierului»; la fișă (rd. 106): «ideea centrală + tipul de sticker; calea» → «ideea centrală + tipul de sticker + «hook: <tip>»; calea».
- **`orchestrator.md`, rd. 32 (instrucțiunea pentru log):** după «…(din brief; fără brief, cea propusă de executant în Fișa de surse; la Studio, de `creative-director`, `REGULI-COMUNE.md` §6))» se adaugă: «La rândul de Stories, celula «Idee centrală» poartă și «hook: <tip>», lângă tipul de sticker, copiat din linia «FRAME 1 — HOOK» a fișierului (Andreea, 10.12.2026).»
- `orchestrator.md` rd. 72 (pachetul) rămâne: «tipul de hook al ultimelor 2» se citește acum din «hook: <tip>».

### T4. Î8b: `verificator-fapte` la Stories doar la quiz cu cunoaștere generală sau frază la persoana I
- **`agent-stories.md`, 3b, punctul 38 (rd. 88):** «lucrezi pe rând, după agentul care a făcut conținutul sursă; înainte ca Andreea să vadă ceva, orchestratorul rulează `auditor-copywriting` (controlul de reguli, ultimul pe text); …» → «lucrezi pe rând, după agentul care a făcut conținutul sursă; la Stories nu există pasul de 5 variante de hook și nici avizul directorului (hook-ul vine din brief, punctul 17); după tine, `verificator-fapte` rulează doar dacă setul are un quiz cu cunoaștere generală (notat [O] în Fișă) sau o frază la persoana I (lista din fișier nu e goală), altfel urmează direct `auditor-copywriting` (Andreea, 10.12.2026); înainte ca Andreea să vadă ceva, orchestratorul rulează `auditor-copywriting` (controlul de reguli, ultimul pe text); …» (restul punctului neschimbat).
- **`orchestrator.md`, rd. 26 (pasul 3c):** după «La poză singură, reels și stories, același `auditor-copywriting` face controlul de reguli.» se adaugă: «La Stories (Andreea, 10.12.2026), `verificator-fapte` rulează doar când fișierul are un quiz cu cunoaștere generală (notat [O] în Fișă) sau o frază la persoana I (lista frazelor nu e goală); altfel urmează direct `auditor-copywriting`.»
- NEVERIFICAT ce ar verifica `verificator-fapte` pe un set de Stories (skill-ul lui nu numește Stories; nu l-am citit în această rulare).

### T5. Î11: «fără text ADĂUGAT în imagine»
- **`prompts/instagram_stories_prompt.md` rd. 56–57 (azi, în loc de «rd. 66–67»):** «… cu spatiu liber mare in centru pentru text si sticker — fara text scris in imagine\n  (textul si sticker-ul se pun direct in Instagram). O singura imagine, nu colaj.» → «… cu spatiu liber mare in centru pentru text si sticker — fără text ADĂUGAT în imagine; pe ambalaje doar scrisul din poza de referință\n  (textul si sticker-ul se pun direct in Instagram). O singura imagine, nu colaj.»
- **`.claude/agents/verificator-imagini.md` rd. 33 (lotul de la sfârșit):** «**Stories:** fundalul 9:16, fără text în imagine.» → «**Stories:** fundalul 9:16, fără text ADĂUGAT în imagine; pe ambalaje doar scrisul din poza de referință (Andreea, 10.12.2026).»
- **`agent-stories.md`, 3b, punctul 36 (rd. 84):** «…fața ei dacă apare, fără text în imagine; la fundal nu ai litere de confirmat.» → «…fața ei dacă apare, fără text adăugat în imagine (pe ambalaje doar scrisul din poza de referință); la fundal nu ai litere de confirmat.»
- **`unelte.md` rd. 19 (lotul de la sfârșit):** «(fără text în imagine)» → «(fără text adăugat în imagine; pe ambalaje doar scrisul din poza de referință)».
- 3b, punctul 14 rămâne cum e aplicat (identic ca sens).

### T6. Î5: «nu se aplică la Stories» pentru memento (lotul de la sfârșit)
- **`verificare.md` rd. 194 (§5d):** «- [ ] In livrare, la final: "Verifica dupa postare ca descrierea a aparut pe fiecare platforma."» → «- [ ] In livrare, la final: "Verifica dupa postare ca descrierea a aparut pe fiecare platforma." Nu se aplică la Stories, care nu au descriere (Andreea, 10.12.2026).»
- **`verificare.md` rd. 11:** «§5d = "verifica dupa postare ca descrierea a aparut pe TikTok si pe Instagram".» → «§5d = "verifica dupa postare ca descrierea a aparut pe TikTok si pe Instagram" (nu la Stories; Andreea, 10.12.2026).»
- **`orchestrator.md` rd. 33:** «…și memento-ul „verifică dacă descrierea a apărut pe fiecare platformă” după postare.» → «…și memento-ul „verifică dacă descrierea a apărut pe fiecare platformă” după postare (nu la Stories, care nu au descriere; Andreea, 10.12.2026).»
- **`sablon-PENTRU-ANDREEA.md` rd. 5 (comentariul):** se adaugă la sfârșit: «Pentru Stories se scoate propoziția despre descriere din «Ce ai de făcut», punctul 3 (Stories nu au descriere; Andreea, 10.12.2026).»
- Nu se adaugă nicio regulă despre eticheta AI (hotărâre ei, 09–10.12).

### T7. (extra, opțional) Exemplele din prompt cu diacritice (V10)
`prompts/instagram_stories_prompt.md`: rd. 38 «"Ti se topeste fondul de ten pana la pranz?" — Da, zilnic / Rar» → «"Ți se topește fondul de ten până la prânz?" — Da, zilnic / Rar»; rd. 39 «"Waterproof rezista la orice?" — Mit / Adevar» → «"Waterproof rezistă la orice?" — Mit / Adevăr»; rd. 41 «"Ce vrei sa demontam data viitoare?"» → «"Ce vrei să demontăm data viitoare?"» (rd. 40 și 45 sunt în T2). Se aplică doar dacă ea aprobă; punctul 4 din 3b rămâne `[DE CONFIRMAT]` până decide.

### T8. (corecturile V1–V4, V6, V7) — textele exacte sunt scrise în V1–V4, V6 și V7 mai sus.

## 3. Constatările, pe grupe
**Confirmate direct în sursă:** textele aplicate = raportul (fișă rd. 3–115; prompt rd. 4–101; `orchestrator.md` rd. 72); abaterile (a)–(c) ale orchestratorului; lipsa referințelor C/Î (Grep); marcajele rămase la rd. 40, 46, 83; V1 (15 rânduri cu «prompt rd.», prompt de 106 rânduri), V2 (prompt rd. 27–28, 106), V3 (rd. 64), V4 (rd. 48), V6 (fișă rd. 83; `identitate_vizuala.md` rd. 28–29; `preferinte.md` rd. 1643), V8 (`verificare.md` rd. 11, 194; `orchestrator.md` rd. 33; sablon rd. 14), V9 (prompt rd. 56; fișă rd. 84; `verificator-imagini.md` rd. 33; `unelte.md` rd. 19), V10 (prompt rd. 38–48), consistența «4:5 vs 9:16» (`agent-postare` rd. 86, `agent-poza` rd. 77, `verificare.md` rd. 162). Faptul că log-ul are 2 rânduri de Stories fără hook (rd. 12, 16, din raportul de ieri; Grep azi: 5 apariții «stories», rd. 12 și 16 confirmate).
**Neconfirmate:** (1) acoperirea completă a regulilor de care are nevoie agentul (nu l-am rulat); (2) ce cere `verificator-fapte` la Stories (T4); (3) dacă excepțiile celorlalți patru agenți au fost deja scrise în `REGULI-COMUNE.md` §4 / `CLAUDE.md` rd. 7 (V14); (4) contextul exact al «4:5» din `agent-carusel` rd. 82/86; (5) 3b față de `limba_romana_beauty.md`, `brand.md`, `audience.md`, `abordare-noua/03`–`04`, `reguli_imagini.md`, `tone_of_voice.md`, `content_strategy.md` (citite în raportul de ieri, azi nedeschise: nu am re-verificat sursele fiecărui punct).
**Ipoteze:** (1) Corectura V1 prin titluri de secțiune e mai stabilă decât numerele de rând (la fel cum fac ceilalți patru agenți, care nu au «prompt rd.»); (2) la T2 interpretarea strictă a regulii (un singur emoji pe frame, emoji-ul slider numărat) este cea hotărâtă de ea la Î6; (3) formularea «lumina după rubrica conținutului sursă, implicit naturală» din T1 combină Î10 cu prompt rd. 56 și 3b, punctul 14, nu e citat din ea.
**Decizii care îi aparțin Andreei:** aprobarea textelor T1–T8; confirmarea formulărilor orchestratorului din 3b (V11); dacă punctul 4 (diacritice la Stories) devine regulă fermă; dacă T7 (exemplele cu diacritice) se aplică independent; momentul pentru fișierele comune (V8, V9, V14: «la sfârșit»).

## 4. Evidența citirii
**Citite integral cu `Read`:** cererea; `content_agent/GRESELI-CARE-NU-SE-REPETA.md` (rd. 1–30); `content_agent/REGULI-COMUNE.md` (rd. 1–45); `content_agent/audit/2026-12-09-agent-stories-fisa-skill-pachet.md` (rd. 1–167 și 168–331); `.claude/agents/agent-stories.md` (rd. 1–115); `content_agent/prompts/instagram_stories_prompt.md` (rd. 1–106); `content_agent/orchestrator.md` (rd. 1–76); `content_agent/context/identitate_vizuala.md` (rd. 1–75); `content_agent/context/abordare-noua/00-CITESTE-ma.md` (rd. 1–14).
**În context, nedeschis cu `Read`:** `content_agent/CLAUDE.md` (integral, dat de sistem), `/CLAUDE.md` din rădăcină, fișa mea (`auditor-reguli`, în mesajul de pornire).
**Citite parțial (intervale exacte):** `content_agent/context/preferinte.md` rd. 1636–1645 (intrarea din 10.12) + `Grep` pe «agent-stories|instagram_stories_prompt»; `content_agent/verificare.md` rd. 174–199 + `Grep` pe titluri/«Stories|5d|descrierea a ap»; `.claude/agents/verificator-imagini.md` rd. 28–35 + `Grep`; `content_agent/sablon-PENTRU-ANDREEA.md` rd. 1–29; `Grep` (fără lectură integrală) pe `content_agent/unelte.md`, `context/tone_of_voice.md` (rd. 3 și 52), `outputs/log.md` (rd. 5, 12, 15, 16; rd. 209 omis ca prea lung), `.claude/agents/*` («Stories», «4:5», «descrierea a ap», «prompt rd.»).
**Necitite (motiv):** `content_agent/orchestrator.md` e citit integral, dar nu am citit: `abordare-noua/01`–`07` (verificarea aplicării nu le atinge; raportul de ieri le-a citit parțial), `verificare.md` rd. 1–173 și 200–end, `unelte.md`, profilul strategic, `reguli_imagini.md`, `tone_of_voice.md`, `limba_romana_beauty.md`, `content_strategy.md`, `brand.md`, `audience.md`, `.claude/skills/*`, celelalte fișe din `.claude/agents/` (doar Grep), celelalte prompturi din `prompts/`, `STARE.md`, `knowledge/`, `outputs/` (interzis rolului; am aflat doar din `log.md` că rândurile de Stories nu au hook). Lista de citit obligatorie din fișa mea nu a fost citită integral: **verificare incompletă**, limitată la lotul `agent-stories` și la fișierele numite mai sus; de aceea nu dau CURAT.
**Nu am modificat nicio regulă și nu am atins `outputs/`; am scris doar acest raport în `content_agent/audit/`.** Raportul din 09.12 nu a fost suprascris.

## 5. Reguli verificate (✓ / ✗ / nu se aplică)
- Fișa mea §3 pct. 1, 3, 10 (nu modific reguli; scriu doar în `audit/`; fără git): ✓. Pct. 2 (nu citesc conținut din `outputs/`): ✓. Pct. 4 (domeniul din cererea ei, doar `agent-stories` + textele cerute): ✓. Pct. 5, 9 (citate, fișier:rând, corectură, fișier): ✓. Pct. 6–7 (BLOCANT): ✓ (niciunul; V6, V8, V9 au un pol din decizia ei din 10.12). Pct. 8: nu se aplică. Pct. 11 (pasul 5 al protocolului): ✓. Pct. 12 (evidență, grupe): ✓.
- Fișa mea §6 pct. 1–4 (evidența, NEVERIFICAT în verdict, fără CURAT la lectură incompletă): ✓ (secțiunea 4). Pct. 5 (fiecare conflict cu citate, fișier:rând, corectură): ✓ pentru V1–V9; V10–V14 au citate și corectură în text. Pct. 7: ✓. Pct. 8 (rularea după aplicare, statut pe punct): nu se aplică ca atare (acesta e raportul cerut de cererea ei: statutul punctelor raportului din 09.12 e în 1.1: aplicate corect F0–F8, 3b, P1–P10, 2.C, cu abaterile V1–V11).
- GRESELI 24: ✓ (ce nu am putut citi/confirma e scris NEVERIFICAT mai sus).
- «Format 4:5.» vs 9:16: ✓ fără contradicție.
- `[DE CONFIRMAT]` doar unde trebuie: ✗ la punctul 35 (V6); ✓ la punctul 4.
- Trimiteri «3b, punctul N»: ✓. Trimiteri «prompt rd. N»: ✗ (V1).
- Referințe C/Î scoase din 3b: ✓.
