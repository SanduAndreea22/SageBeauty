# Comparație 23: `content_agent/prompts/director_marketing.md` față de abordarea nouă (18.11.2026)

Cererea: `content_agent/delegari/cereri/2026-11-18-1200-auditor-reguli-comparatie-23-director-marketing.md` (fișierul nr. 23). Criteriul ei: se raportează doar contradicțiile cu abordarea nouă (`context/abordare-noua/00–06`) și cu deciziile ei din `context/preferinte.md`, 14.11–17.11. Rândurile «rXX» fără fișier sunt din `prompts/director_marketing.md` (156 de rânduri). Nu am modificat nicio regulă și nu am atins `outputs/`.

## VERDICT: CONFLICTE (6 contradicții, 1 decizie care îi aparține Andreei, 1 propunere de ștergere fără sprijin)
Niciun punct nu e BLOCANT în sensul că flux-ul oprit nu e afectat (planul e pe pauză). Punctul 3 nu are rezolvare în siguranță între două texte la fel de noi: e marcat «DECIZIE ANDREEA» (vezi mai jos).

## A. Contradicții confirmate direct în sursă

**1. r.108 «Functia de incredere» (și r.99, r.109, r.111: «Valori», «Culise»): reguli șterse la cererea ei**
- Referință: `preferinte.md` r.1057 (17.11, Andreea despre «Valori / Dovada / Culise»: «De ce sa le păstrăm daca nu ne trebuie nicaieri»); r.1096 (comparația 16, aplicat cu «Aprob»): «șterse «Regula Valori», formula culiselor, «Ziua 3», «Obiecțiile» … și «Funcția de încredere» … Rămâne de aliniat la fișierul 23 (`prompts/director_marketing.md`): câmpul «Functia de încredere» din brief (r.108)». Confirmat în sursă: `content_strategy.md` și `verificare.md` n-au nicio apariție a «Funcția de încredere», «Valori», «Culise» (grep). Pe 14.11 regula «Funcția de încredere» n-are nici ea sprijin în `abordare-noua/02` (rubricile au doar exemple, nu întrebări).
- Fișierul: r.108 «Functia de incredere: [raspunsul la intrebarea rubricii — ce invata omul? / ce proces vede? …]»; r.109 «Valori (daca postarea exprima o valoare a ei): …»; r.111 «Culise (…): [Momentul → Decizia → Criteriul → Legatura …]»; r.99 «Restul doar daca se aplica (Valori / Dovada / Culise / Indoiala / Diagnostic / Forma etc. — vezi regulile din `content_strategy.md`)».
- Corectură propusă: se șterg r.108, r.109 și r.111 (câmpurile din șablon); în r.99 «Valori / Dovada / Culise / Indoiala / Diagnostic / Forma etc.» → «Dovada / Indoiala / Diagnostic / Forma etc.». (Nu includ «Îndoiala»: `verificare.md` r.49 o păstrează, nu am dovada că ea a șters-o.)

**2. r.129 «raspuns intr-un cuvant»**
- Referință: `preferinte.md` r.1012 (17.11, aprobat: «nu mai trebuie «răspuns într-un cuvânt»; e ușor de răspuns, fie alegere simplă, fie părere/experiență ca la The Beauty Club»); r.1018 (lasă r.129 de aliniat); `abordare-noua/02` r.42–45 (The Beauty Club: «Care este cea mai mare dezamăgire beauty?», «Ce ai alege cu un buget de 200 lei?»).
- Fișierul r.129: «raspuns intr-un cuvant, forma simpla («A sau B?», «Care e al tau?»)».
- Corectură propusă în r.129: se șterge «raspuns intr-un cuvant, forma simpla (…)» și se pune «ușor de răspuns: alegere simplă sau întrebare de părere/experiență (ca la The Beauty Club)»; trimiterea la `tone_of_voice.md` rămâne.

**3. r.79 «se potrivesc între ele» (DECIZIE ANDREEA)**
- Referință A (câștigă la conflict ca text al ei): `abordare-noua/00-CITESTE-ma.md` r.7: tipul de conținut și formatul «rămân axe separate; oricare rubrică poate folosi oricare format și oricare tip».
- Referință B (aprobare a unui text propus de agent, 14.11): `preferinte.md` r.856: «Directorul atribuie rubrica/formatul/tipul și verifică coerența lor».
- Fișierul r.79: directorul verifică că «rubrica, formatul și tipul se potrivesc între ele».
- Conflict: a «se potrivi» presupune combinații nepotrivite, pe care `00` r.7 nu le admite. A și B sunt ambele din 14.11; nu aleg eu. Propunere: r.79 → «fiecare item are rubrică, format și tip completate; orice combinație e permisă (`abordare-noua/00`)» (citirea lui «coerență» ca «completitudine»). Andreea confirmă că «coerența» din r.856 înseamnă doar asta, sau o păstrează.

**4. r.124 «il alegi tu dupa rubrica si format» (tipul)**
- Referință: `preferinte.md` r.775 (14.11): «Nu se folosește rubrica pentru rutarea către agenți sau pentru sursele permise»; `abordare-noua/00` r.7 (axe separate). `CLAUDE.md` («Selecția informațiilor»): tipul decide sursele.
- Fișierul r.124: «TIP DE CONTINUT (obligatoriu, il alegi tu dupa rubrica si format)».
- Corectură: «il alegi tu dupa ce cere ideea (și după ce a cerut ea), nu dupa rubrica sau format».

**5. r.9–12: ce citește directorul (ordinea și folderul `abordare-noua/`)**
- Referință: `preferinte.md` r.729–730 (14.11: «Eu vreau să le citească directorul de acum încolo»), r.829 și r.922 (15.11: `abordare-noua/00-CITESTE-ma.md` e pasul 2 al ordinii unice, pentru toți agenții; «GRESELI primul, apoi `00-CITESTE-ma.md`, apoi restul»); `00` r.3 («Se citesc înainte de orice conținut sau plan (directorul și toți agenții)»); `CLAUDE.md` r.7.
- Fișierul r.9–10: «Dupa GRESELI, REGULI-COMUNE, lista de citit din fisa ta si profilul strategic, citeste: tot `content_agent/context/` (brand, audience, tone_of_voice, identitate_vizuala, content_strategy …, plan_continut; …)». Lipsesc `00` și `01`–`06` și ordinea e alta (REGULI-COMUNE înainte de `00`, profilul strategic tratat ca etapă proprie).
- Corectură propusă în r.9–10: «Dupa GRESELI → `context/abordare-noua/00-CITESTE-ma.md` (si `01`–`06` inainte de orice plan sau continut) → REGULI-COMUNE, citesti lista din fisa ta …».

**6. r.6–7: «Instagram feed» fără Reels**
- Referință: `preferinte.md` r.978 (15.11, «Accept recomandările tale»): `REGULI-COMUNE.md` §2 «Instagram (feed și Reels)»; r.793 și r.889 (Reels se fac și se postează pe Instagram și TikTok); r.790 (Reels în plan).
- Fișierul r.6–7: «pentru **Instagram feed** (caption + max 5 hashtag-uri)».
- Corectură: «Instagram (feed și Reels)».

**7. r.110 și r.113: Dovada pe tipuri (decizia 15.11)**
- Referință: `preferinte.md` r.993–994 și r.1057 (15.11, «Aprob tot», varianta B): la EDUCAȚIONAL dovada vine doar din fapte publice cu sursă de la `research`, nu din notele ei; `REGULI-COMUNE.md` r.11.
- Fișierul r.110: «Dovada (daca postarea sustine un rezultat al ei): [sursa: propriul rezultat / procesul repetat / comentariu real cu acord] …»; r.113 «Dovada de incredere: [… testat pe pielea ei / cumparat de ea …]». Câmpurile nu spun că la EDUCAȚIONAL ele nu se completează din notele ei.
- Corectură: la r.110 după «sursa:» se adaugă «(EDUCAȚIONAL: doar fapte cu sursă de la `research`, nu notele ei)»; la r.113 «(doar EXPERIENȚĂ/MIXT; la EDUCAȚIONAL: «niciuna» sau fapt cu sursă de la `research`)». Mic: câmpurile sunt condiționate («dacă postarea susține un rezultat al ei»), deci contradicția e parțială.

## B. Lipsește sau n-are acoperire în cuvintele ei (scurt)
- **Retro lipsește din prompt** (cerința (e)): grep «retro» = 0 rezultate în fișier. `orchestrator.md` r.55–56 (aprobat 15.11, `preferinte.md` r.988): directorul scrie retro. Nu e contradicție cu abordarea nouă, e omisiune; adăugare propusă: «Sarcina 4 — Retro» cu trimitere la `orchestrator.md`.
- **r.53 «in planul nou, rubricile se alterneaza»**: fără sursă în cuvintele ei (nici în `00`–`06`, nici în `preferinte.md` 14–17.11). Mai mult, `preferinte.md` r.787 («directorul alege câte postări din fiecare rubrică, fără procente fixe») și r.1096 («Nu repeta unghiul … (rubrica poate reveni)») spun altceva decât o alternare impusă. Propun ștergerea propoziției.
- **r.83 «“dau note” … (Andreea, 14.11.2026: `abordare-noua/01` si `02`)»**: decizia există (`preferinte.md` r.807–808, «aprob K1–K2»), dar `01` și `02` nu conțin expresia «dau note». Propun citarea: «(Andreea, 14.11.2026, `preferinte.md`: «Dau note» și review negativ)».
- **r.117 «segmentul din audience.md»**: `audience.md` are un singur public principal (`REGULI-COMUNE.md` §3, `abordare-noua/01` r.25); `preferinte.md` r.1000 (16.11, aprobat) lasă trimiterea de refăcut la acest fișier. Propun: «Pentru cine: [publicul prioritar (`REGULI-COMUNE.md` §3) si situatia/problema concreta a cititoarei]».
- **Rubrica la Studio**: `REGULI-COMUNE.md` §6 (15.11): o propune `creative-director`; fișierul (r.83, r.104) spune doar că fiecare item are rubrică. Nu e contradicție cu abordarea nouă; de adăugat o propoziție la r.85 dacă vrea ea.

## C. Verificate fără contradicție (puncte (a)–(n) din cerere)
- (c) «răspuns într-un cuvânt»: contradicție, punctul 2.
- (b) piloni, procente fixe, avatar, «Ziua 3», «Obiecții»: 0 apariții în fișier (grep). «Valori», «Culise», «Funcția de încredere»: punctul 1.
- (d) planul făcut de Andreea, directorul îl verifică (r.79); planul pe pauză (r.74): ✓.
- (e) analiza de duminică (r.63): cele 5 întrebări și «PRIMA săptămână» = `05` r.6–11 ✓; retro: punctul B.
- (f) Stories doar în plan (r.7, r.83, r.146) ✓; Reels din colaj ChatGPT: fișierul nu descrie producția Reels (nimic de contrazis).
- (g) numele rubricilor (r.104) identice cu `00` r.9 ✓.
- (h) Studio 1–2/săptămână, proba 4 săptămâni (r.85) ✓ cu `preferinte.md` r.838, r.877.
- (i) «Andreea nu face poze»/«mereu prompt»: nu apare; r.20 și r.133 (prompturile le scrie executantul, ea le generează în ChatGPT) ✓.
- (j) ten mixt: 0 apariții ale lui «ten gras/mixt» în fișier.
- (k) public: r.17 «femei, 24–35 ani, România» ✓ cu `01` r.25 și `REGULI-COMUNE.md` §3; succesul r.47 = `01` §9 ✓.
- (m) hashtag-uri max 5 (r.6) ✓ cu `preferinte.md` r.1018, aceeași regulă pe platforme.
- (n) «1–2 NOI per plan» (r.84): sursă Andreea 2026-10-06; abordarea nouă nu o contrazice ✓. «maximum 3 experimente» (r.70, 13.11): idem ✓.
- r.48 (≥100 persoane unice, 3 luni): profil r.21 o păstrează, confirmată 06.10 ✓.

## D. Decizii care îi aparțin Andreei
1. Punctul 3: «verifică coerența» (`preferinte.md` r.856) înseamnă doar «completitudine» (conform `00` r.7) sau rămâne o verificare a potrivirii dintre rubrică, format și tip?
2. Punctul B: șterg «rubricile se alterneaza» (r.53)?

## E. Ipoteze
- Posibil ca «coerența» din r.856 să fi fost gândită ca «rubrica atribuită e una din cele 5» (nu ca potrivire cu formatul); nu am o dovadă.

## F. Evidența citirii
**Integral:** cererea; `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00`–`06`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md` (primit în context, integral); `prompts/director_marketing.md` (r.1–156); `audit/fisier-20-director-marketing.md` (raportul vechi, la final, ca sursă de indicii); `context/preferinte.md` r.690–1115 (de la prima intrare din 14.11, r.708, până la sfârșit, fără goluri).
**Parțial:** `context/instagram_brand_strategy_profile.md` r.16–30 (+ grep r.21); `content_strategy.md`, `verificare.md`, `tone_of_voice.md` (doar grep-uri pe «Valori|Culise|Funcția de încredere|Obiec|Ziua 3|Dovada»); fișierul auditat (grep-uri pe retro, piloni, avatar, ten, alterneaz).
**Necitite:** `orchestrator.md`, `unelte.md`, restul fișierelor din lista fișei mele (verificare completă a dublurilor nu a fost cerută; cererea e doar față de abordarea nouă); `preferinte.md` r.1–689 (înainte de 14.11, în afara cererii); `outputs/` (în afară de nimic: nu am deschis nimic).
**Limite:** NEVERIFICAT dacă alte fișiere repetă aceleași formulări din fișierul 23 (nu a fost cerut). Verificare completă doar pentru fișierul 23 față de abordarea nouă și deciziile 14–17.11.

## G. Reguli verificate (✓/✗)
- Public femei 24–35 RO (r.17): ✓ · Succes în ordinea ei (r.47): ✓ · Analiza de duminică (r.63): ✓
- Rubrici (nume, structura planului rubrică → format → tip): ✓ · «se potrivesc între ele» (r.79): ✗ (pct. 3) · tipul «după rubrică» (r.124): ✗ (pct. 4)
- Funcția de încredere / Valori / Culise: ✗ (pct. 1) · «într-un cuvânt» (r.129): ✗ (pct. 2)
- Ce citește directorul (r.9–12): ✗ (pct. 5) · Platforme «feed» fără Reels: ✗ (pct. 6) · Dovada pe tipuri: ✗ parțial (pct. 7)
- Stories doar în plan, Reels în plan, plan pe pauză, planul făcut de ea: ✓ · Studio 1–2/săptămână: ✓ · Hashtag-uri max 5: ✓ · Fără piloni/procente/avatar: ✓
- Modificat vreo regulă / atins `outputs/`: nu; scris doar în `content_agent/audit/`.
