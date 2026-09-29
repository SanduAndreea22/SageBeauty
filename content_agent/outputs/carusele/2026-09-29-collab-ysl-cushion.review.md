# Review verificator: carusel C1 Collab YSL cushion (2026-09-29)

Fișier verificat: `outputs/carusele/2026-09-29-collab-ysl-cushion.md`
Contra: `verificare.md` (§1, §2, §3, §4, §5b, §5b-IG, §5d, §6), brief `outputs/briefuri/2026-09-29-collab-ysl-cushion.md`.
Surse de adevăr: `knowledge/collab/prietena-ysl-cushion.md` (Amelia, 7/10, acord CONFIRMAT, IG @_.amelias._28, TikTok @amelia.stanciu, `amelia-referinta-fata.jpg`) și `knowledge/produse_incercate.md`, secțiunea YSL (9/10).

## Verdict: RESPINS

Conținutul propriu-zis (citate, note, prompturi, Collab, fără preț) e în mare parte corect. Respingerea vine din faptul că fișierul i se contrazice Andreei în instrucțiuni (resturi de la înlocuirea placeholder-elor), din faptul că slide-ul 2 depășește limita testului aprobat și din faptul că verificarea internă conține afirmații false.

---

## Puncte picate (blocante)

### P1. Instrucțiuni vechi și contradictorii, rămase după completarea datelor Ameliei (§1 Adevăr, §6, brief „Pasul următor”)
Sursa spune că poza există (`knowledge/collab/amelia-referinta-fata.jpg`, verificat: fișierul e în repo), handle-urile sunt date și acordul e CONFIRMAT. Fișierul spune în continuare contrariul:
- r. 6: „**Blocaj:** slide-urile 1, 4, 6 și 7 nu se pot genera până nu trimiți `knowledge/collab/amelia-referinta-fata.jpg` (Amelia; decupeaza doar cercul).” Fals: poza e deja trimisă.
- r. 6: „Placeholder-ele `knowledge/collab/amelia-referinta-fata.jpg` (Amelia; decupeaza doar cercul) și **@_.amelias._28** sunt lăsate intenționat vizibile.” E o frază fără sens, rămasă de la un find-replace.
- r. 6: „Numele prietenei nu apare nicăieri.” Fals: r. 3 o numește pe Amelia (numele nu apare în textul publicabil, dar fraza e formulată absolut).
- r. 7: „`[DE CONFIRMAT cu Andreea]`: prietena e de acord…” Contrazice r. 3 („acordul … CONFIRMAT”) și sursa.
- r. 102: „**Pasul următor:** trimite-mi **poza de referință a prietenei** și **handle-ul ei (IG + TikTok)** … Slide-urile 2, 3 și 5 le poți genera de acum.” Andreea le-a trimis deja. Pasul următor e greșit.
- r. 119: „`[DE CONFIRMAT cu Andreea]`: acordul prietenei … handle-ul și poza ei.” Sunt deja confirmate.
- r. 134: „Rămân deschise … `[DE CONFIRMAT cu Andreea]` acordul prietenei; placeholder-ele poza Ameliei … și @_.amelias._28 (blochează slide-urile 1, 4, 6, 7).” Fals.
- Și rândul din `outputs/log.md` (r. 21) spune încă „asteapta poza de referinta si handle-ul prietenei (slide-urile 1, 4, 6, 7)”.
Regulă: livrarea nu poate conține afirmații false despre starea faptelor. Andreea ar primi un „blocaj” care nu există și o cerere pentru date pe care le-a dat deja.

### P2. Slide 2 depășește limita din testul aprobat (brief „Retenție”: „Slide 2 (max. ~25-30 de cuvinte)”; verificare.md §3 Retenție)
Textul de pe imagine, numărat: „De ce 9 și de ce 7:” (6) + „Eu, 9/10: „Finish-ul este luminos, dar nu pare gras.”” (9) + „Ea, 7/10: „…prefer o bază cu mai multă acoperire…”” (9) + „Părerile complete →” (2) + „Cu cine ești de acord: 9 sau 7?” (8) = **~34 de cuvinte**. Nota din fișier („*~30 de cuvinte*”) nu corespunde cu numărătoarea. E peste plafonul testului. Titlul „De ce 9 și de ce 7:” e redundant cu etichetele „Eu, 9/10” / „Ea, 7/10”.

### P3. Verificarea internă conține afirmații false (§ intro verificare.md: „Verificare: ✅ toate punctele” trebuie să fie adevărat)
- r. 124: „hook Specific + contrast, o propoziție de 9 cuvinte”. „Același fond de ten YSL: eu îi dau 9, ea 7.” are **11 cuvinte** (cu cifrele) sau 9 fără cifre. Hook-ul în sine e acceptabil (e exact direcția din brief, ~8-10), dar numărătoarea e raportată greșit.
- r. 126: „slide 2 … ~30 de cuvinte”. Vezi P2.
- r. 134: „✅ toate punctele” cu P1 și P2 picate.

---

## Puncte minore (de reparat odată cu cele de mai sus, nu blocante singure)

- **m1. Citat trunchiat fără „…” (brief „Regula citatelor”: se scurtează doar cu „…”).** Slide 2 și r. 111: „„Finish-ul este luminos, dar nu pare gras.”” Originalul continuă cu „, iar aspectul este foarte fin și elegant.” S-a pus punct în loc de virgulă și nu există „…”. Sensul nu se schimbă, dar forma încalcă regula declarată. Corect: „„Finish-ul este luminos, dar nu pare gras…””.
- **m2. Diacritice în textul pentru Andreea:** „decupeaza” (r. 6 și tabelul r. 20-26, de 6 ori), „dupa intrebare” (r. 83). Pe imagini diacriticele sunt corecte.
- **m3. Risc practic TikTok, comentariul fixat (r. 79):** are ~400 de caractere. Din câte știu, comentariile TikTok sunt limitate la ~150 de caractere. Dacă e așa, comentariul nu se poate posta, iar rândul obligatoriu §5b-IG („Toate notele mele sunt pe IG, fixate sus: andreea.sandu22”, ~57 de caractere) riscă să fie tăiat. De verificat limita. Dacă se confirmă, comentariul trebuie redus (ex. doar notele + rândul obligatoriu). Nu e regulă scrisă în verificare.md, dar ar strica publicarea.
- **m4. Slide 4 are un bloc de ~45 de cuvinte de citat pe imagine**, iar slide 3 are ~25. „Maximum o treime” e cerut în prompt, dar la 4:5 un citat atât de lung iese probabil ilizibil sau deformat în ChatGPT. De luat în calcul varianta Canva sau scurtarea (tot cu „…”).
- **m5. Abatere de la brief, justificată:** slide 4 e cadru mediu, profil 3/4, nu prim-plan. Justificarea (ca să nu fie două prim-planuri la rând) e validă și fața rămâne vizibilă. OK, dar directorul trebuie să accepte explicit abaterea.
- **m6. Ambele femei sunt blonde** (Andreea: `profil_frumusete.md`; Amelia: blondă conform sursei). Riscul de amestecare a fețelor e mai mare. Promptul îl tratează corect („nu le amesteca și nu le face să semene între ele”, ordinea pozelor), iar instrucțiunea finală cere verificarea pe fiecare imagine. OK.

---

## Puncte trecute

- **§1 Adevăr / citate:** toate citatele verificate cuvânt cu cuvânt contra surselor (slide 3, 4, 5, 6, comentariul fixat). Scurtările cu „…” nu schimbă sensul. La slide 4 lipsesc „Finish-ul este plăcut și luminos” și „Pentru cine vrea… foarte reușit”, dar partea pozitivă despre finish revine pe slide 5, deci nu e distorsionare. Nicio frază nouă pusă în gura Ameliei. Nu se scrie nimic despre tenul ei. Nu se afirmă control de sebum, durată sau acoperire.
- **Preț:** nicio cifră, nicio comparație și niciun „merită banii”. Apare doar „prețul este destul de mare raportat la ceea ce oferă”, între ghilimele, ca părerea ei (decizia din brief).
- **§2:** hook de o propoziție, tip Specific + contrast, diferit de ultimele 2 din log. Un singur mesaj. Caption IG are 5 propoziții. Emoji: 2 în caption IG. Hashtag-uri: 5 IG, 5 TikTok. Fără clișee și fără ton de reclamă. Diacritice corecte pe toate textele de pe imagini.
- **§3 Fir / retenție:** coperta anunță două note, cuvântul-fir „notă” e folosit consecvent, rezumatul are titlu (slide 6), întrebarea „Cu cine ești de acord: 9 sau 7?” apare pe slide 2, 7, în caption IG și în caption TikTok. Re-hook pe slide 5 (schimbarea „un lucru” → „două lucruri” e justificată și corectă). Motivul de swipe de pe slide 2 e livrat pe 3 și 4. Coperta are fețele amândurora.
- **§3/§4 Imagini:** 7 prompturi ChatGPT complete, fără `[POZA MEA]`. „O singură imagine, nu colaj”, 4:5, realism, piele reală. „Nu schimba trăsăturile” apare la toate prompturile cu fețe, iar la cele cu amândouă și „nu le amesteca”. Compoziții diferite la rând. Un singur split. Produsul real (capac + etichetă LN1, ambele poze există în `knowledge/poze/`), cu interdicția explicită a altor coduri sau texte, plus interdicția de text în interior la cushion-ul deschis. Hainele diferă de log. Machiajul Andreei e fără eyeliner.
- **§5b TikTok:** titlu = hook, caption de 2 propoziții, 5 hashtag-uri, tip de sunet (nu melodie).
- **§5b-IG:** prima frază are cuvinte-cheie reale (fond de ten cushion, YSL Skin Affair Soft Glow, LN1). Omiterea „ten gras” e justificată. Fraza de trimitere e la final și marcată `[DE APROBAT]`. Alt text pentru toate cele 7 slide-uri. Rândul „Toate notele mele sunt pe IG, fixate sus: andreea.sandu22” apare doar în comentariul fixat TikTok (nu pe copertă, nu în caption). Prioritatea IG pentru coperta cu fețe e menționată.
- **Collab:** IG → „Invită un colaborator” @_.amelias._28, cu nota că trebuie să accepte. TikTok → mențiune @amelia.stanciu. Handle-urile sunt corecte pe fiecare platformă, nu inversate.
- **§5d:** amintirea post-publicare există. **§6:** rândul din log e cu Status draft (dar textul lui e învechit, vezi P1).

---

## Fraze la persoana I (și afirmații despre Andreea / Amelia), cu sursa

| Fraza | Unde | Sursă |
|---|---|---|
| „eu îi dau 9, ea 7” | copertă, titlu TikTok | 9/10 `produse_incercate.md` (YSL); 7/10 `collab/prietena-ysl-cushion.md` |
| „Eu, 9/10: „Finish-ul este luminos, dar nu pare gras.”” | slide 2 | `produse_incercate.md`, citat (trunchiat fără „…”, vezi m1) |
| „Nota mea: 9/10” + citat | slide 3 | `produse_incercate.md`, citat exact scurtat cu „…” |
| „avem aceeași părere” + „arată superb” (eu), „luminos” (eu) | slide 5 | ambele citate (brief, faptul 4) |
| „ce caut eu” + „…machiajul să arate mai sofisticat, fără să pară încărcat” | slide 6 | `produse_incercate.md`, citat |
| „Am dat 9/10 fondului de ten cushion…” | caption IG | `produse_incercate.md` |
| „Pentru mine, finish-ul este luminos, dar nu pare gras” | caption IG | parafrază fidelă a citatului ei |
| „Eu, 9/10: „Finish-ul … fin și elegant.”” | comentariu fixat TikTok | `produse_incercate.md`, citat exact |
| „Toate notele mele sunt pe IG, fixate sus: andreea.sandu22” | comentariu fixat TikTok | rând impus de planul aprobat 2026-09-29 (§5b-IG) |
| „Trimite-i-o prietenei cu care nu ești niciodată de acord la machiaj.” | caption IG | **[DE APROBAT]**, propusă de brief (marcată corect în fișier) |
| Amelia: „Nota ei: 7/10” + citat; „…prefer o bază cu mai multă acoperire…”; „ce caută ea”; „ea preferă o bază cu mai multă acoperire” | slide 2, 4, 6, caption | `collab/prietena-ysl-cushion.md`, citat exact / parafrază fidelă |

Nicio frază la persoana I fără sursă, în afară de fraza de trimitere (marcată `[DE APROBAT]`).

---

## Ce trebuie reparat ca să treacă (fără rescriere de către verificator)
1. P1: șterge sau actualizează r. 6, 7, 102, 119, 134 (și rândul din log) conform stării reale: poza, handle-urile și acordul există, deci nu mai e niciun blocaj și toate cele 7 slide-uri se pot genera.
2. P2: slide 2 sub ~30 de cuvinte (ex. fără titlul redundant) și nota de număr actualizată.
3. P3: numerele din verificarea internă corectate.
4. m1-m3 de preferat în aceeași rundă.
