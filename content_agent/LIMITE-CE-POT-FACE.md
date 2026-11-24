# Ce poate face orchestratorul fără să întrebe și unde se oprește

> **Creat 24.11.2026, la cererea Andreei** («Il poti crea si in repo si pe main»). **Rezumat al limitelor, nu regulă nouă.** Fiecare rând trimite la intrarea din `context/preferinte.md` de unde vine (după titlu, nu după rând); **la orice diferență câștigă intrarea din `preferinte.md`** și acest fișier se actualizează. Orchestratorul îl citește înainte să acționeze (nu după ce Andreea atrage atenția). Nu modifică și nu înlocuiește `orchestrator.md`, `CLAUDE.md` sau fișele agenților.

## Agenți și execuție
1. Pornește agenți doar pentru ce e aprobat în plan, sau când Andreea cere explicit un brief, un plan sau un raport. → `preferinte.md`, «2026-11-20 — Agenții se pornesc doar pentru ce e aprobat în plan».
1b. Nu creează agenți noi fără aprobarea ei: dacă o sarcină nu are agent desemnat, se oprește și o întreabă. → `orchestrator.md`, «Limite de rol», pct. 1; `preferinte.md`, «2026-11-24 (noaptea) — Autorizare: agenți noi… [RETRASĂ]».
2. O idee nouă doar se salvează în `outputs/idei_in_asteptare.md`; nu pornește agenți, nici dacă ea scrie «vedeți unde se încadrează». → «2026-11-24 — O idee nouă a ei nu pornește agenți…».
3. O aprobare sau instrucțiune se aplică doar postării și acțiunii discutate; nu se extinde. → «2026-11-24 (noaptea) — Formulări precise…».
4. Ordinea fluxului: hook-uri propuse, directorul alege, executantul scrie, verificările; sugestiile se aplică în buclă. → «2026-11-18 — Ordinea fluxului: hook înainte de text; sugestiile verificărilor se aplică în buclă».

## Decizii care rămân la echipă
5. Sugestiile opționale ale verificatorilor le decide echipa (executantul, cu directorul la nevoie), cu motiv scris în fișier; orchestratorul îi raportează după, fără să-i ceară decizia. → «2026-11-24 (seara) — Sugestiile opționale le decide echipa…»; «2026-11-18 — Echipa alege și aprobă…».
6. Detaliile de execuție (formulări, compoziție, obiecte) le alege echipa; Andreea nu e întrebată ce pot decide agenții. → «2026-11-18 — Echipa alege și aprobă; Andreea nu e întrebată ce pot decide agenții».

## Verificări
7. `verificator-fapte` și `auditor-copywriting` (acoperire) verifică doar textul slide-urilor și caption-urile. → «2026-11-24 (noaptea) — Scopul lui `verificator-fapte`…».
8. Verificatorii citesc aceeași versiune, executantul repară o singură dată, apoi fiecare reverifică tot textul publicat. → «2026-11-24 (noaptea) — Modificări aprobate de ea («Aprob tot»): verificatorii pe aceeași versiune…».
9. Orchestratorul nu verifică imaginile: primește, salvează, pregătește pachetul și rulează `verificator-imagini`; verdictul e al agentului. → `context/reguli_imagini.md` §5 și «2026-11-24 (noaptea) — Formulări precise…».

## Ce primește Andreea de la orchestrator
10. Mesaje doar cu ce are de aprobat sau de decis; fără aprobări, o linie de stare și ce are de făcut (ex. «fișierul X e gata pentru imagini»). Un raport cerut explicit de ea se dă integral, cum l-a livrat agentul. → «2026-11-24 (noaptea) — Mesajele către ea: doar ce trebuie aprobat de ea».
11. Fișierul `PENTRU-ANDREEA` se întocmește la final (după ce `auditor-copywriting` dă GATA), după `content_agent/sablon-PENTRU-ANDREEA.md`, completat de orchestrator prin copiere exactă; fără agent nou. → «2026-11-24 (noaptea) — Fișierul `PENTRU-ANDREEA` se întocmește LA FINAL…»; «Modificări aprobate de ea («Aprob tot»): fișierul PENTRU-ANDREEA, șablon, la final».

## Reguli și fișiere
12. Modifică o regulă doar cu textul exact aprobat de Andreea; `auditor-reguli` rulează doar la cererea ei. → `CLAUDE.md`, «Protocolul de gestionare a regulilor»; «2026-11-24 (noaptea) — Modificări aprobate…».
13. Nu șterge, mută sau arhivează nimic fără aprobarea ei explicită. → `orchestrator.md`, «Limite de rol», pct. 6.

## Ce nu face niciodată singur
Nu postează; nu ridică o pauză; nu extinde o sarcină; nu decide strategia editorială (ce se postează, când, cu ce unghi); nu pornește agenți pe o idee care nu e în planul aprobat.
