# Audit pe LOT — GRESELI 18–22 (Andreea, 15–16.10.2026)

Auditor: `auditor-reguli`. Nu am modificat nicio regulă. Verdict: **CONFLICTE** (2 de anunțat Andreei, 7 reguli vechi care spun opusul lui GRESELI 22, 6 neclarități/dubluri mici). **Verificare incompletă** pentru un eventual „CURAT”: vezi „Citit / necitit”.

Lot auditat: `GRESELI-CARE-NU-SE-REPETA.md` (r.24–28), `context/tone_of_voice.md` (r.40), `verificare.md` (r.112), `context/preferinte.md` (r.415–421), `outputs/carusele/2026-10-16-fondul-portocaliu.md` (doar captions/titlu, ca să văd cum se aplică regula; conținutul nu l-am verificat).

## A. De anunțat Andreei (nu se rezolvă în siguranță după ordinea de prioritate)

**1. BLOCANT — CONFLICT REGULI: întrebarea finală în caption/TikTok (E7, N2, C7) vs GRESELI 22.**
- GRESELI 22 (`GRESELI…md:28`): „Caption-ul și descrierea nu repetă textul de pe imagini… aduc altceva (întrebarea, contextul, motivul de salvat)”; `tone_of_voice.md:40`: „nici textul copertei, nici un rezumat al slide-urilor (cine a văzut caruselul nu primește nimic nou)”.
- Opus: `tone_of_voice.md:35` „fraza din caption poate fi chiar întrebarea finală”; `:38` „Caption TikTok: 1-2 propoziții; întrebarea finală INTRĂ în ele”; `:39`; `CLAUDE.md:120`; `instagram_carousel_prompt.md:127,133`; `instagram_post_prompt.md:92`; `plan_continut.md:25`. Întrebarea finală stă pe ultimul slide, deci caption-ul care o conține repetă un text de pe imagine.
- Exemplu real în lot: `2026-10-16-fondul-portocaliu.md` r.31 (slide 5: „Ce fond ți-a ieșit ție portocaliu?”) vs r.39 (caption TikTok: „Ție ce fond ți-a ieșit portocaliu?”). Aproape identice.
- Prioritate: ambele sunt ale ei. 22 e mai nouă (16.10), dar ea însăși numește „întrebarea” ca ce aduce caption-ul, deci textul ei se poate citi în ambele sensuri. Nu aleg eu.
- Corectură propusă (după ce decide ea): (a) întrebarea finală poate apărea în caption/TikTok, dar nu textul copertei și nu rezumatul slide-urilor → o propoziție de precizare în `tone_of_voice.md:40`; sau (b) caption-ul nu repetă nici întrebarea → se schimbă `tone_of_voice.md:35,38,39`, `CLAUDE.md:120`, cele 2 prompturi, `plan_continut.md:25` și captionul TikTok din fișierul fond portocaliu.

**2. BLOCANT — CONFLICT REGULI: excepția „carusel de recenzie, 2 propoziții” (14.10) vs GRESELI 22.**
- `tone_of_voice.md:35` + `context/hashtaguri.md:17-20` (exemplul ei): a doua propoziție „spune ce primește (ce-i place, cum arată, dacă l-ar recumpăra)”, adică anunță ce se vede pe slide-uri. 22: „nici un rezumat al slide-urilor”.
- Prioritate: 22 e mai nouă, dar excepția are exemplul scris de ea, iar 22 nu o menționează. Nu se alege singur.
- Corectură propusă: ea spune dacă excepția rămâne. Dacă rămâne, o propoziție în `tone_of_voice.md:40`: „excepție: recenzia (r.35)”. Dacă nu, se scoate a doua propoziție din r.35 și din `hashtaguri.md:20`.

## B. Reguli vechi care spun opusul lui GRESELI 22 (câștigă 22 + `tone_of_voice.md:40` + `verificare.md:112`: mai noi, aprobate de ea 16.10, și ea a aprobat explicit înlocuirea; textul vechi se actualizează după CLAUDE.md r.56/A13, fără întrebare nouă)

**3. Titlu TikTok = hook, în două prompturi.**
- `instagram_carousel_prompt.md:132`: „Titlu: [hook-ul, max ~60 caractere, poate avea 1 emoji]”.
- `instagram_post_prompt.md:91`: același rând.
- Contra: `verificare.md:112` „titlu = scurt, într-o formulare diferită de coperta”; `tone_of_voice.md:40`.
- Corectură: „Titlu: [formulare scurtă, DIFERITĂ de coperta/poza, max ~60 caractere, poate avea 1 emoji]”, în ambele fișiere.

**4. `tone_of_voice.md:43` titlul secțiunii: „Hook-uri (prima linie din caption / coperta caruselului / primul frame de Story)”** (și `:45` „Primul rand decide daca cineva se opreste din scroll”). Contra: `:40` (hook-ul rămâne pe copertă). Preferinte r.419 o numește deja „de înlocuit”, dar titlul nu a fost schimbat. Corectură: „Hook-uri (coperta caruselului / textul de pe poză / primul frame de Story)”.

**5. Postarea cu o poză: caption începe cu hook-ul.**
- `instagram_post_prompt.md:56-58`: „Prima propozitie e hook-ul… singurul rand vizibil în feed”; `:82` „[Caption — incepe cu hook-ul]”; `:11-15` structura caption-ului „hook → valoare → re-hook…”.
- Împreună cu `instagram_photo_prompt.md:16` „Text pe poză = hook-ul ales”: textul de pe poză și prima propoziție din caption ar fi același hook. Contra: GRESELI 22.
- Corectură: caption-ul postării cu o poză începe cu o propoziție care trezește curiozitatea în alte cuvinte decât textul de pe poză; hook-ul rămâne pe poză. Actualizare `instagram_post_prompt.md` r.11-15, 56-58, 82.

**6. `instagram_reels_prompt.md:70`: „CAPTION: … începe cu hook”.** Hook-ul reelului e rostit și pus pe ecran în primele 2 s (r.46-48). Neclar dacă GRESELI 22 („imagini”) acoperă și video. De clarificat într-o frază (Andreea) sau aliniat cu 22 (reelul se face doar la cererea ei).

**7. `verificare.md:35`: „Primul rand / coperta e un hook de o singura propozitie”.** „Primul rând” poate fi citit ca prima linie din caption. Corectură: „Coperta (primul slide / textul de pe poză)”.

**8. `instagram_photo_prompt.md:128-132` (text scurt pentru descriere, 2-4 propoziții):** nu spune că descrierea nu repetă textul de pe poză (r.16). 22 acoperă explicit „descrierea”. Corectură: o propoziție de trimitere la `tone_of_voice.md:40`.

**9. Cuvinte-cheie în prima frază vs 22.** `verificare.md:117`, `instagram_carousel_prompt.md:137`, `instagram_post_prompt.md:96`: prima frază din caption are cuvintele pe care le caută publicul („ten gras”, produsele). Nu e conflict dur (se pot spune cu alte cuvinte decât coperta), dar în lot: caption-ul IG din `2026-10-16-fondul-portocaliu.md` r.34 („Dacă ți s-a întâmplat și ție, uite cum am ajuns la nuanța care mi se potrivește”) nu are „fond de ten”/produs (doar „nuanța”). Regula 22 împinge spre caption fără cuvintele copertei, regula cuvintelor-cheie cere cuvinte din subiect. Propunere: o frază de lămurire în `tone_of_voice.md:40` (cuvintele-cheie pot fi repetate; propoziția întreagă nu).

## C. Statut, surse, dubluri, trimiteri

**10. Caption-urile aprobate: excepție doar în jurnal.**
- `preferinte.md:419`: „Caption-urile aprobate înainte de 16.10 rămân neschimbate (cu excepția postărilor nepostate)”.
- `tone_of_voice.md:41`: „Caption-urile deja aprobate rămân neschimbate” (fără excepție); `verificare.md:55`: „02.10, 03.10 și 05.10 rămân neschimbate”.
- `verificare.md:145` cere reverificarea tuturor draft-urilor din log la schimbarea unei reguli.
- Fără excepția „nepostate” în locul unic, un agent poate lăsa draft-urile vechi neschimbate. Corectură: `tone_of_voice.md:41` = „Caption-urile din 02.10, 03.10 și 05.10 și cele deja postate rămân; draft-urile nepostate se refac după regula de mai sus”. Eu n-am verificat log-ul sau draft-urile (outputs); le trece orchestratorul prin `verificare.md:145`.

**11. Statut neclar: captions fond portocaliu „de confirmat de ea”.** `preferinte.md:421`: „adaptate… de confirmat de ea; ea a răspuns doar «Aprob regulile»”. Dar GRESELI 5 („Formularea o decide echipa”) și `preferinte.md` 11.10 DELEGARE spun că echipa decide captions fără aprobarea ei, iar GRESELI 20 interzice să mai ceri confirmare. Deci „de confirmat” nu are sens, ori e o excepție nepusă. Corectură: schimbat în „decis de echipă, delegat 11.10”, în `preferinte.md` (intrare nouă, nu rescrisă).

**12. GRESELI 18 vs GRESELI 5.** 5 are listă închisă de excepții la „întrebări de fapt”; 18 presupune că ea poate fi rugată de o captură/cifră (după căutare), dar „captură/cifră” nu e în lista din 5. `unelte.md:25` spune că echipa nu vede statisticile, deci cererea de capturi e necesară. Corectură: la 5, adăugat „capturi/cifre care lipsesc cu adevărat după căutarea din regula 18”.

**13. GRESELI 20 vs rolul `preferinte.md`.** 20: „Ce a răspuns… în `context/preferinte.md` e primit; nu o mai întrebi”. Dar `preferinte.md:19`, `CLAUDE.md` (arbore) și clauza din fișele agenților: jurnalul NU se citește la fiecare cerere. Nimeni nu e instruit să-l caute înainte de o întrebare. Regula 18 enumeră unde cauți (log, arhiva/rapoarte, rapoarte, capturi), fără `preferinte.md`. Corectură: în 18 sau 20 „înainte să întrebi, cauți și în `preferinte.md` (Grep)”; clauza „doar când cauți de unde vine o decizie” rămâne valabilă pentru agenți.

**14. GRESELI 21 (scurt întâi) vs `orchestrator.md:10`.** 21: „Răspunsul începe cu ce a cerut”; `orchestrator.md:10`: conflictele de reguli se anunță „la începutul mesajului”, sub titlul „CONFLICT DE REGULI”. Un conflict schimbă o decizie (21 permite detaliile atunci), dar ordinea „primul rând” nu e stabilită. Corectură: o frază în `orchestrator.md:10`: „primul paragraf = ce a cerut ea, pe scurt; imediat după, secțiunea CONFLICT DE REGULI”, sau invers. Alege ea ordinea.

**15. Loc unic (`CLAUDE.md:113-129`).** GRESELI 22 se declară legat de `tone_of_voice.md` („locul unic”), dar tabelul nu are rând pentru regula nouă, iar rândul 120 „Caption TikTok (1-2 propoziții…)” nu pomenește titlul. GRESELI 22, `verificare.md:112` și `preferinte.md:419` repetă regula (3 copii care pot diverge). Corectură: rând nou: „Caption/descriere nu repetă textul de pe imagini; titlu TikTok diferit de coperta → `context/tone_of_voice.md` («Caption IG», r.40); GRESELI 22 și `verificare.md:112` doar trimit”. Se aplică prin protocol (pas 7 aprobare).

**16. Trimitere vagă în GRESELI 18:** „capturile salvate” nu au o locație definită în `CLAUDE.md` (arborele). Căile `outputs/log.md`, `outputs/arhiva/rapoarte/`, `outputs/rapoarte/` există (verificat cu Glob). Corectură: numit folderul sau „căutare prin Grep după nume de fișier/dată”.

**17. `.claude/agents/verificator-fapte.md:20`: „acelasi fapt apare identic în slide-uri, caption IG, varianta TikTok…”.** „Identic” poate împinge spre caption copiat de pe slide, contra 22. Corectură: „același fapt, fără contradicții (nu același text)”. Mic.

**18. GRESELI 19 vs rutare (`CLAUDE.md:43`):** 19 = mesaj ambiguu între afirmație și întrebare se ia ca afirmație; rutarea cere „întreab-o” când cererea e ambiguă. Domenii diferite (mesaj vs. tip de conținut). Nu e conflict; o notă de o frază ar preveni confuzia. Mic.

## D. Ce am găsit în regulă

- Sursă și dată: GRESELI 18–21 (15.10), 22 (16.10) au sursă; `preferinte.md:415` (18–21 aprobate cu „da”), `:419` și `:421` (22 + conflictul anunțat, „Aprob regulile”) ✓.
- `tone_of_voice.md:40` ↔ `verificare.md:112` ↔ GRESELI 22 spun același lucru despre titlul TikTok ✓.
- Trimiterea din GRESELI 22 la „Caption IG — regula unică” există (`tone_of_voice.md:33`) ✓.
- Prompturile de stories/reels și fișele din `.claude/agents/` nu repetă „titlu = hook”; `paznic-reguli.md` verifică orice regulă din GRESELI, deci prinde 22 ✓.
- Fișierul `2026-10-16-fondul-portocaliu.md` urmează 22 la titlul TikTok („Nuanța de fond care nu mi s-a potrivit 🧡” ≠ coperta) și la IG (nu copiază coperta); hashtag-uri 5/4, emoji 1+1 ✓ (doar aplicarea regulilor, nu verificare de conținut).
- `orchestrator.md` nu mai conține „Prioritate…”; nu apar în lot Threads, Story, Canva sau comentariu fixat ca reguli active ✓.

## Ordinea de prioritate (rezumat)
Andreea acum › profil › `reguli_imagini.md` › `CLAUDE.md` › `preferinte.md` cea mai nouă. Profilul (`instagram_brand_strategy_profile.md`) nu conține reguli despre caption/titlu (grep), deci nu intervine. Punctele 3-8 se rezolvă după prioritate (22 câștigă); 1-2 nu, de aceea BLOCANT. Fluxul afectat: orice carusel/postare nou cu varianta TikTok. Un conținut deja scris poate continua doar dacă ea alege la punctul 1.

## Citit / necitit
**Citit integral:** `GRESELI-CARE-NU-SE-REPETA.md`; `content_agent/CLAUDE.md`; `verificare.md`; `unelte.md`; `orchestrator.md`; `context/tone_of_voice.md`; `context/preferinte.md` (r.1-422, în 4 bucăți); `context/hashtaguri.md`; `prompts/instagram_carousel_prompt.md`, `instagram_post_prompt.md`, `director_marketing.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md`, `README.md`, `instagram_photo_prompt.md` (r.1-148, integral); `/CLAUDE.md` din rădăcină (primit în context); `.claude/agents/`: toate cele 14 (`agent-carusel`, `agent-postare`, `agent-poza`, `agent-reels`, `agent-stories`, `director-marketing`, `paznic-reguli`, `verificator`, `corector-logica`, `verificator-fapte`, `evaluator-romana`, `auditor-reguli`, `research`, `verificator-imagini`); `outputs/carusele/2026-10-16-fondul-portocaliu.md` (fișier din lot).

**Citit parțial (Grep, doar pe caption/titlu/hook):** `context/content_strategy.md`, `plan_continut.md`, `identitate_vizuala.md`, `brand.md`, `audience.md`, `limba_romana_beauty.md`, `reguli_imagini.md`, `instagram_brand_strategy_profile.md`, `knowledge/examples/*`. Nu am găsit reguli despre caption/titlu care să contrazică 22, dar n-am citit tot textul lor.

**Necitit:** `context/haine_folosite.md`, `knowledge/` (produse, analiza tenului, profil etc.: nu se aplică lotului), `knowledge/curs/*`, restul din `outputs/` (log, rapoarte, carusele vechi: regula auditorului interzice verificarea conținutului; au apărut doar în rezultatele de Grep, nu le-am evaluat). Nu am verificat dacă draft-urile din log au caption copiat sau titlu = hook (de făcut de orchestrator, `verificare.md:145`).

Consecință: pentru „CURAT” pe lot n-am citit tot, deci raportul spune „verificare incompletă”; conflictele de mai sus sunt reale indiferent de asta.

## Reguli verificate (✓ = fără conflict, ✗ = vezi punctul)
- Contradicții în lot: ✗ (1, 2, 12, 13, 14)
- Reguli vechi rămase care spun opusul: ✗ (3, 4, 5, 6, 7, 8, 10)
- Ordinea de prioritate aplicată: ✓ (3-8 rezolvate; 1-2 BLOCANT)
- Dubluri care pot diverge: ✗ (15; 17)
- Trimiteri rupte: ✓ la 22→tone_of_voice; ✗ minor la 16
- Reguli imposibile: ✓ nu s-a găsit (18 cere căutare, posibilă cu Grep/Glob)
- Sursă și statut: ✓ la 18-22; ✗ la 11 (statut „de confirmat”)
- Modificare propusă: nu se aplică
- Aceeași sarcină, instrucțiuni diferite (titlu TikTok, început de caption): ✗ (3, 5)
- Conflict important/BLOCANT marcat: da (1, 2)
