# T5 — auditor-reguli, rerulare 3 (27.10.2026): verificare PUNCTUALĂ după reparații

Stare verificată: working tree (necomis). Lot: 27 de căi (lot.txt). Nu am modificat nicio regulă. Nu am folosit rapoartele de test anterioare. Fără git.

## VERDICT: CONFLICTE (1 mediu, 3 minore noi) + 1 punct NEREZOLVAT (P3). Niciun BLOCANT.
Verificare PUNCTUALĂ, nu audit general complet; nu declar «CURAT» pentru tot lotul (vezi «Limite / NEVERIFICAT»).

## 1. Starea punctelor cerute

| Punct | Stare | Pe scurt |
|---|---|---|
| P1 caption (auditor vs tone_of_voice) | REZOLVAT | auditor-copywriting:113 = tone_of_voice:35–36,38; fără contradicție cu hashtag/emoji/TikTok (rest minor: R1) |
| P2 «Textul îl scrie…» vs listele postare / verificare §3b | REZOLVAT | auditor:147 spune explicit că secțiunea de audit nu e pe lista lui agent-postare; lista (agent-postare:80) confirmă |
| P3 director: lista fără §2 vs «Output check» și bifa «La avizul…» | NEREZOLVAT | director-marketing:73 fără §2; :98 și prompts/director_marketing:131–132 cer §2 |
| P4 paznic r.12 (acum «secțiunile de pe lista ta») vs listă | REZOLVAT | paznic:12 și :69–70 coerente |
| P5 «Imagini generate» text vs listă | REZOLVAT (seturi identice) | 3 fișe o menționează și o au pe listă; observație O2 |
| P6 agent-reels «Citești» / «Citești și» / «La nevoie» | REZOLVAT | agent-reels:70, :75, :76 coerente |
| P7 «Termeni ai ei» în «Obligatorii» | FAPT: NU apare | nici prompts/director_marketing:90, nici director-marketing:38 |
| Cosmetic: numerotare paznic §6 | REZOLVAT | paznic:87–94 = 1…8 |
| Cosmetic: paranteza Rutare (excepția) | REZOLVAT parțial / NEVERIFICAT eticheta «C2» | paranteză echilibrată (CLAUDE.md:40–42); eticheta «C2» nu există în Rutare |
| B8 (paznic r.11/12) | REZOLVAT | marcată explicit «fără proveniență confirmată», păstrată, nu ștearsă |
| Contradicții NOI din diff-necomis-v3 | 1 medie (N1) + 3 minore (N2–N4) | vezi §3 |

## 2. Detalii per punct (FAPT = citat; IPOTEZĂ marcată)

### P1 — REZOLVAT
FAPT:
- `.claude/agents/auditor-copywriting.md:113`: «carusel cu text pe imagini = o frază (excepție: caruselul de recenzie de produs, `recenzie: da` în pachet = 2 propoziții, a doua spune ce primește; `tone_of_voice.md`, 14.10/16.10); postare cu o poză = 2–4 propoziții (excepție aprobată 01.10)».
- `content_agent/context/tone_of_voice.md:35`: «o singura fraza … Exceptie (Andreea, 14.10: «da») — caruselele de recenzie … DOUA propozitii … a doua spune ce primeste»; `:36`: «Postare cu o singura poza: 2-4 propozitii … (exceptie aprobata 2026-10-01)»; `:38`: «Caption TikTok: 1-2 propozitii».
- Aliniate: `agent-carusel.md:46`, `agent-poza.md:35` (2–4), `agent-postare.md:55` (TikTok 1–2), `verificare.md:59`, `instagram_carousel_prompt.md:129` și `:135`, `instagram_photo_prompt.md:127`, `orchestrator.md:39` (pachetul are `recenzie: da`, deci auditorul poate aplica excepția).
- Hashtag/emoji: IG max 5 / emoji 2–3 identic în agent-carusel:46, agent-postare:45, agent-reels:39, paznic:56; TikTok 3–5 în agent-carusel:66, agent-postare:55, paznic:56. Fără contradicție.

Rest minor (nu contradicție reală, locul unic câștigă):
- R1: `prompts/instagram_carousel_prompt.md:67` spune «caption-ul IG pentru carusele noi = o singură frază» fără excepția de recenzie; același fișier o are la `:129`. Corectură propusă (opțională): adaugă «(excepție recenzie, vezi tone_of_voice.md)» la :67.
- R2 (IPOTEZĂ, neacoperit nu contradictoriu): auditorul nu are regulă pentru lungimea caption-ului TikTok (1–2) și nici pentru «postare cu mai multe poze fără text» (tone_of_voice:36); lungimea TikTok o numără `paznic-reguli` regula 23. Nu e conflict.

### P2 — REZOLVAT
FAPT:
- `auditor-copywriting.md:147`: «`agent-carusel` aplică cele 11 puncte încă de la scriere, iar `agent-postare` le primește prin raportul tău (secțiunea de audit nu e pe lista lui de citit).»
- `agent-postare.md:80`: lista are §0, §1, §2, §4, §5b, §5b-IG, §5d, «Imagini generate»; NU are «## 3b» / «### Audit de copywriting».
- `verificare.md:84`: «`agent-carusel` le respectă de la scriere»; `agent-carusel.md:44` și `:91` includ auditul. Consecvent. (Auditul se aplică și postărilor: verificare:84, auditor:14, orchestrator:10; agent-postare le primește prin raport.)

### P3 — NEREZOLVAT (exact ce a rămas)
FAPT:
1. `.claude/agents/director-marketing.md:73`: lista are «## 0. …», «## 1. Adevar …», «## 6. Plan si evidenta»; fără «## 2. Text».
2. `.claude/agents/director-marketing.md:98`: «Output check din prompt: la avizul de hook, conținutul respectă regulile pilonului din brief (`content_strategy.md`) și punctele din curs din `verificare.md` §2.»
3. `content_agent/prompts/director_marketing.md:131–132`: «La avizul de hook/idee: continutul respecta regulile pilonului din brief (`content_strategy.md`) si punctele din curs din `verificare.md` §2 (rolul postarii, incredere, educativ, culise, valori, dovada)».
4. Efect: la fiecare aviz directorul are de aplicat §2, dar fișa lui îi spune la `:75` «Restul din … `verificare.md` nu îl citești» și la `:96` «Dacă lipsește citirea a ceva ce se aplică, scrii „verificare incompletă”». Doar clauza generală «document necitit → o citești și scrii că ai citit-o în plus» (`:75`) acoperă lipsa; lista rămâne în dezacord cu propria verificare.
Regula care câștigă: nu e conflict între două reguli; e listă incompletă față de o verificare obligatorie (`REGULI-COMUNE.md` §4: lista = ce se citește integral).
Corectură propusă (de aprobat): în `.claude/agents/director-marketing.md:73` adaugă «## 2. Text» pe listă. Alternativ, restrânge `:98` și `prompts/director_marketing.md:131–132` la pilonii din `content_strategy.md` (Andreea decide care). Nu aplic.

### P4 — REZOLVAT
FAPT: `paznic-reguli.md:12`: «regulile din secțiunile `CLAUDE.md` și `verificare.md` de pe lista ta de citit». Lista `:62` (CLAUDE.md: «Reguli de continut», «Echipa ca agenti separati») și `:69` (verificare: §0, §1, §2, §5b, §5b-IG, §5d, §6) acoperă ce cer regulile 6–23 (rule 23 citează verificare §2 și §5b: ambele pe listă). Fără trimitere la o secțiune din afara listei.

### P5 — REZOLVAT (seturi identice)
FAPT (grep «imagini generate», insensibil la majuscule, în lot):
- Menționează în text: `agent-poza.md:97`; `agent-postare.md:98`; `verificator-imagini.md:42`.
- Au pe listă: `agent-poza.md:78`; `agent-postare.md:80`; `verificator-imagini.md:67`.
- Nicio fișă din lot nu o menționează în text fără s-o aibă pe listă. (`verificator-imagini.md` e în afara lotului, citat doar pentru comparație.)
- O2 (IPOTEZĂ, nu conflict): `agent-carusel.md` scrie prompturi de imagine și are §4 pe listă (`:91`), dar nu «Imagini generate»; textul fișei nu o menționează. Dacă Andreea vrea acoperire completă pentru prompturi, ar fi de adăugat acolo; altfel nu e dezacord.

### P6 — REZOLVAT
FAPT: `agent-reels.md:70` («La nevoie»: `knowledge/curs/notite.md`, «doar când cauți o formulă anume»); `:75` «Citești: lista de la începutul acestei secțiuni, nu o a doua listă»; `:76` «Citești și: `knowledge/` doar după tipul conținutului». Toate fișierele din vechiul rând «Citești» (profil, limba_romana, brand, audience, tone_of_voice, content_strategy, good_posts, log) sunt pe lista `:57–68`. `prompts/instagram_reels_prompt.md:12` citează notite.md doar ca «Sursa», fără obligație de citire. Același tipar rezolvat în `agent-stories.md:80` (toate fișierele vechiului rând sunt pe lista `:60–73`).

### P7 — FAPT (doar notat)
«Termeni ai ei» NU apare în lista «Obligatorii»: `prompts/director_marketing.md:90` («Obligatorii: Obiectiv, Pilon, Tip, Ce produce, Pentru cine, Mesaj principal, Tip de hook, Idei/sfaturi…, Fapte reale…, Intrebarea de final, Imagine, Platforme, TIP DE CONTINUT, SURSE FOLOSITE/EXCLUSE»); `director-marketing.md:38` (regula 10, aceeași listă). Apare în șablon la `prompts/director_marketing.md:116` («doar EXPERIENTA/MIXT; la EDUCATIONAL nu se pune») și în fișă la `:30`, `:80`, `:102` («doar EXPERIENȚĂ/MIXT»). Câmpul e deci condiționat de tip, în afara listei «Obligatorii».

### Cosmetice
- paznic §6: `paznic-reguli.md:87–94` numerotate 1–8 continuu. REZOLVAT.
- Rutare: `content_agent/CLAUDE.md:40–42`: paranteza «(postarea … generat; excepție, 22.10: … deci ordinea e postare → poză)» e deschisă și închisă corect; urmează «Daca cererea e ambigua (ex: …)». Etichetă «C2»: nu există în «Rutare» (singurul «C2» din fișier e la `:49`, alt subiect). NEVERIFICAT ce paranteză viza «excepția C2»; verificare punctuală: să-mi spună orchestratorul rândul/diff-ul exact.

### B8 — marcată explicit, nu ștearsă
FAPT: `paznic-reguli.md:27` (regula 11 din §2): «*(Regulă fără proveniență confirmată: apare prima dată în commit-ul 600b4c3, 25.10; nicio sursă literală datată de-a Andreei găsită. Se păstrează provizoriu, până la verificarea în istoric.)*»; `:45` (regula 12 din §3): «*(Fără proveniență confirmată, vezi punctul 11 din secțiunea 2; provizoriu.)*». Ambele reguli sunt încă în text. Pointerul «punctul 11 din secțiunea 2» există (`:27`).
Verificat de mine: căutarea frazei («pe ce versiune» / «versiunea verificatorilor») în `content_agent/**/*.md` nu dă nicio sursă în afara rapoartelor de test (nefolosite). NEVERIFICAT: afirmația «commit 600b4c3, 25.10» (nu fac git); verificare punctuală: `git log -S "pe ce versiune a rulat fiecare verificator"` de către orchestrator.

## 3. Contradicții NOI introduse de diff-necomis-v3 (între fișierele lotului)

### N1 — MEDIE: excepția «nu mai trece prin paznic și nici prin auditor» (copie dublă, parțial fără sursă, nepropagată)
FAPT:
- Adăugată în v3 la `GRESELI-CARE-NU-SE-REPETA.md:18` (regula 12) și `orchestrator.md:10` (3c), același text: «textul schimbat DOAR cu sugestiile alese de ea din raportul auditorului nu mai trece prin paznic și nici prin auditor; orchestratorul face un control mecanic (Grep) …».
- Sursa literală găsită: `context/preferinte.md:534`: «NU mai rulez auditorul a doua oară» — doar auditorul. Partea «nici prin paznic» și «control mecanic (Grep)» nu are intrare datată găsită de mine în `preferinte.md` (căutat: «mecanic», «paznic», «Grep», `:505–544`; neciti: rândurile lungi omise de grep, vezi Limite).
- Reguli care cer opusul pe același caz: `orchestrator.md:16` («Nu spune „gata” înainte de `paznic-reguli`»); `paznic-reguli.md:14` («ultimul control de reguli înainte ca orchestratorul să-i dea Andreei conținutul»); `content_agent/CLAUDE.md:143` (spune doar că auditorul nu se mai rulează; paznicul rămâne «ultimul control»). `GRESELI:18` însuși începe cu «Inainte sa-i dai Andreei orice, rulezi `paznic-reguli`»; excepția îl restrânge, dar `orchestrator.md:16`, `paznic:14` și CLAUDE.md:143 nu o reflectă.
- Regula care câștigă (ordinea): Andreea acum › profil › reguli_imagini › CLAUDE.md › preferinte; excepția nu are sursă literală pentru paznic, iar preferinte:534 (Andreea) acoperă doar auditorul. Nu pot alege eu: dacă «și paznic» nu e confirmat de ea, GRESELI:18 și orchestrator:10 merg dincolo de decizia ei.
- Marcaj: CONFLICT / sursă neclară, NU BLOCANT (nu oprește un flux în curs). Dacă orchestratorul o aplică la un conținut real înainte de confirmare, devine BLOCANT.
Corectură propusă (de aprobat de Andreea): (a) confirmă dacă excepția include paznicul și controlul Grep; (b) dacă da: un singur loc (de ex. `orchestrator.md:10`), iar `GRESELI:18` doar trimite acolo; adaugă o linie în `preferinte.md` cu data/citatul; propagă în `paznic-reguli.md:14`/`:84`, `orchestrator.md:16` și `CLAUDE.md:143`; (c) dacă nu: scoate «nu mai trece prin paznic și» și partea cu Grep din ambele locuri, lasă doar auditorul.

### N2 — MINORĂ: «Termeni ai ei» / terminologie «doar EXPERIENȚĂ/MIXT» vs EDUCAȚIONAL cu «Experiența ei = DA»
FAPT: `prompts/director_marketing.md:116` «doar EXPERIENTA/MIXT; la EDUCATIONAL nu se pune» și `:117` «Experienta ei in continut: [NU | DA, ceruta explicit de Andreea …]»; `content_agent/CLAUDE.md:49` (pct. 3): experiența ei intră într-un educațional doar dacă o cere explicit; `REGULI-COMUNE.md:26`: la EDUCAȚIONAL «notele ei nu se citesc … nu există termen al ei de păstrat»; `verificator-fapte.md:28`, `paznic-reguli.md:19`: comparare de categorie «La EXPERIENȚĂ/MIXT».
IPOTEZĂ: un educațional unde ea cere explicit exemple din produsele ei folosește notele, dar niciun text nu spune dacă termenii ei se păstrează și se verifică. Lacună, nu contradicție. Corectură propusă (opțională): în `REGULI-COMUNE.md:26` adaugă «sau educațional cu experiența ei cerută explicit (CLAUDE.md pct. 3): se tratează ca MIXT».

### N3 — MINORĂ: ordinea «poză → postare» rămâne în copii fără excepția 22.10
FAPT: `CLAUDE.md` (rădăcină) `:23` și `prompts/README.md` (~`:41–42`) dau ordinea fără excepție; locul unic e `content_agent/CLAUDE.md:40–42` (cu excepție) și `agent-poza.md:92`. Tabelul «Loc unic» spune că rădăcina și README «doar trimit aici», deci câștigă locul unic. Nu e conflict real; opțional, adaugă «(excepție: vezi Rutare)» în cele două copii.

### N4 — MINORĂ/PRE-EXISTENTĂ: cine scrie promptul de imagine la «poza singură cu text scurt»
FAPT: `agent-postare.md:13` «Promptul de poză îl scrii tot tu», `:19` («O postare fără imagine nu e livrabil») și `:94` («Promptul de poză al postării îl scrii tu (regula 19), nu pornești alt agent») vs `agent-postare.md:54` (regula 21): «`agent-poza` scrie doar promptul imaginii și descrierea»; `agent-poza.md:12`,`:33`: primește textul de la `agent-postare`. Excepția nou adăugată în v3 (`CLAUDE.md:42`, `agent-poza.md:92`: ordinea postare → poză) presupune că `agent-poza` rulează după și scrie promptul, deci atinge exact acest punct. Nu e introdusă de v3 (există în `prompts/instagram_post_prompt.md:62`, aceeași linie cu ambele), dar v3 o face operativă. Marcaj: ambiguitate, nu BLOCANT. Corectură propusă: în `agent-postare.md:19`/`:94` adaugă «(excepție: poza singură cu text scurt, regula 21)».

Alte modificări din v3 verificate fără contradicție nouă:
- GRESELI:11, `orchestrator.md:12`, `prompts/README.md:45`: aceeași adăugare «(+ excepția din limba_romana_beauty 4c(d) …)»; textul 4c(d) există (`limba_romana_beauty.md:15`) și spune același lucru (2–3 rânduri, doar la dezacord). Lista excepțiilor e identică în cele trei locuri.
- `orchestrator.md:37`: rapoartele auditor-copywriting în `outputs/<tip>/_verificari/`; `auditor-reguli` în `outputs/rapoarte/` (conform fișei mele). Coerent cu `auditor-copywriting.md:137`.
- `verificator-fapte.md:28,:39,:40` vs `REGULI-COMUNE.md:26`, `paznic-reguli.md:19`: aliniate pe «EXPERIENȚĂ/MIXT»; coerența între texte (REGULI-COMUNE:32) rămâne la toate tipurile.
- `content_agent/CLAUDE.md:7` (banner): ordinea cu fișa agentului la pasul 3; fișele (`Citește întâi, integral: GRESELI, REGULI-COMUNE și această fișă`) sunt coerente. Profilul `instagram_brand_strategy_profile.md:50` («poze individuale cu text scurt») nu intră în conflict cu excepția de ordine.
- `agent-stories.md:80` și `agent-reels.md:75`: pointeri la lista proprie; nicio pierdere (vezi P6).

## 4. Fișiere citite și limite

Citite integral (în starea actuală): `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md` (integral, din contextul sesiunii + `:36–45`); `verificare.md`; `orchestrator.md`; `diff-necomis-v3.patch`; `.claude/agents/`: `auditor-copywriting.md`, `agent-postare.md`, `director-marketing.md`, `paznic-reguli.md`, `agent-reels.md`, `agent-poza.md`; `prompts/director_marketing.md`.
Citite parțial (secțiuni/intervale): `verificator-fapte.md` (`:1–60`); `agent-stories.md` (`:50–99`); `agent-carusel.md` (`:60–116`); `tone_of_voice.md` (`:25–95`, secțiunile «Caption IG» și «Hook-uri»); `instagram_carousel_prompt.md` (`:1–70`); `instagram_post_prompt.md` (`:1–70`); `instagram_reels_prompt.md` (`:1–30`); `limba_romana_beauty.md` (doar `:15`, 4c(d)); `preferinte.md` (`:505–544`, plus grep); `instagram_brand_strategy_profile.md` (doar grep pe «poză singură/text scurt/auditor/paznic/întreb/caption», rezultat: `:50`).
Doar grep (fără citire): `README.md` (grep întrebări, `:45`), `CLAUDE.md` rădăcină (din contextul sesiunii, `:23`), `agent-stories.md` `:1–49`, `agent-carusel.md` `:1–59`, `verificator-fapte.md` `:60+`, `instagram_stories_prompt.md`, `instagram_photo_prompt.md` (doar linii găsite prin grep), `corector-logica.md`, `evaluator-romana.md`, `research.md`, `verificator-imagini.md`, `verificator.md`, `auditor-reguli.md` (fișa mea, citită la start).

NEVERIFICAT (și de ce, cu verificarea care l-ar rezolva):
1. Sursa literală a părții «nici prin paznic / control Grep» (N1): n-am citit rândurile lungi omise de grep din `preferinte.md` (de ex. `:301,321,331–353` etc.). Verificare: citit `preferinte.md` pe bucăți și grep după «23.10» + «paznic».
2. Eticheta «C2» din «Rutare»: nu o găsesc în text.
3. «commit 600b4c3, 25.10» (B8): fără git.
4. Contradicții v3 cu fișierele necitite integral din lot (stories prompt, photo prompt, restul `agent-stories`/`agent-carusel`/`verificator-fapte`, `unelte.md`, `context/*` în afară de ce e menționat): căutate doar prin grep pe temele v3 (caption, hashtag, «Imagini generate», «Termeni ai ei», «notite.md», ordine poză/postare, listă de întrebări). Verificare: citire integrală a acestor fișiere pe lot.
Din cauza punctelor 1 și 4 nu dau verdict «CURAT» pentru lot.

## 5. Reguli verificate (✓/✗)
- ✓ Nu am modificat nicio regulă; nu am atins `outputs/` în afară de acest raport (cerut explicit de orchestrator).
- ✓ P1, P2, P4, P5, P6, cosmetic numerotare, B8: rezolvate (citate mai sus).
- ✗ P3: nerezolvat (director-marketing:73 vs :98 / prompt:131–132).
- ✗ N1: conflict/sursă neclară (mediu).
- ✓/nu se aplică: Q1–Q5 (nu le reiau, cerere explicită).
- ✓ Fiecare problemă are citate, fișier:rând, regula care câștigă (sau «nu pot alege»), corectura propusă.
- ✓ Niciun conflict nerezolvabil în siguranță nu este lăsat nemarcat: N1 marcat «NU BLOCANT, devine BLOCANT la aplicare înainte de confirmare».
