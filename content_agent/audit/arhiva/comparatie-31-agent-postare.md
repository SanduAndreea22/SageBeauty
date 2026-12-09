# Comparația 31: `.claude/agents/agent-postare.md` cu abordarea nouă (18.11.2026)

Cerere: `delegari/cereri/2026-11-18-1400-auditor-reguli-comparatie-31-agent-postare.md`. Criteriu (Andreea): doar contradicția cu abordarea nouă. Nu am modificat nicio regulă și n-am atins `outputs/`.

**Verdict: CONFLICTE (10 contradicții, nicio BLOCANT).** Câștigă în toate cazurile abordarea nouă și deciziile ei din 14.11+ (`abordare-noua/00` r.5; `CLAUDE.md`, «Prioritate la conflict»). Nu e vorba de două reguli la fel de noi, deci nu se anunță ca BLOCANT.

## Evidența citirii
- **Integral:** `agent-postare.md` (r.1–103); `GRESELI-CARE-NU-SE-REPETA.md`; `REGULI-COMUNE.md`; `abordare-noua/00`–`06`; `content_agent/CLAUDE.md`; `agent-carusel.md` (model de formulări).
- **Parțial:** `context/preferinte.md`, r.700–1145 (de la intrarea din 13.11 până la sfârșitul fișierului, adică toate intrările 14.11–18.11 de la r.708 încolo, fără goluri). Rândurile 1–699 nu le-am citit (anterioare cerinței).
- **Necitite:** `audit/comparatie-30-agent-carusel.md` și rapoartele 24–29 (am folosit direct `agent-carusel.md` ca model); `prompts/*`, `tone_of_voice.md`, `verificare.md` (în afara cererii; ce spun despre fișă am luat din intrările din `preferinte.md`, nu din fișierele în sine).
- **Verificare completă pentru domeniul cerut** (fișa 31 față de abordarea nouă + deciziile 14.11–18.11). Nu am verificat dacă textele din `preferinte.md` au fost aplicate corect în celelalte fișiere.

## A. Confirmate direct în sursă (contradicții)

**1. Formula «la diferență câștigă fișierul-sursă», fără excepție (k)**
- Fișă, r.7: «La diferență câștigă fișierul-sursă.»
- Referință: `abordare-noua/00`, r.5: «Unde un fișier vechi spune altceva decât acest folder […], câștigă acest folder»; `preferinte.md` r.1144 (comparația 30): excepția se aplică și celorlalte fișe.
- Câștigă: abordarea nouă. Corectură în `agent-postare.md`, r.7: «La diferență câștigă fișierul-sursă, cu excepția `abordare-noua/` și a deciziilor ei din 14.11+, care câștigă.» (ca în `agent-carusel.md` r.7).

**2. Lista de citit fără `abordare-noua/01`–`06` (l)**
- Fișă, r.7 și r.66–80: citește doar `00-CITESTE-ma.md`; `01`–`06` lipsesc din «Obligatoriu, integral».
- Referință: `abordare-noua/00`, r.3: «Se citesc înainte de orice conținut sau plan (directorul și toți agenții)»; `REGULI-COMUNE.md` r.3 și §4.
- Corectură: r.7, după `00-CITESTE-ma.md`: «(și 01–06 înainte de orice conținut sau plan)»; în lista de la r.67 adaugi `content_agent/context/abordare-noua/01-strategie-de-crestere.md` … `06-brief-seria-studio.md` (ca în `agent-carusel.md` r.79).

**3. «Mereu prompt pentru ChatGPT (Andreea nu face poze)» (a)**
- Fișă, r.52: «Mereu prompt pentru ChatGPT (Andreea nu face poze). […] Excepție: poza reală fără produs (loc/moment, ex. Kong) nu are prompt.»
- Referință: `preferinte.md` r.949 (15.11: poze reale făcute de ea, ex. swatch-uri, se postează când directorul le pune în plan și ea aprobă; `reguli_imagini.md` §1); r.1024 (17.11, fișierul 7: «Andreea nu face poze… fără excepție» înlocuit cu regula cu excepțiile poza reală fără produs și pozele noi făcute de ea); r.880 (primul swatch real făcut de ea).
- Corectură în r.52: «Fiecare imagine = prompt complet pentru ChatGPT. Excepții: poza reală fără produs (loc/moment, ex. Kong) și pozele noi făcute de ea (ex. swatch-uri), puse în plan de director și aprobate de ea (`reguli_imagini.md` §1); la acelea nu scrii prompt.» Șters «(Andreea nu face poze)».

**4. Fișa de surse fără RUBRICA (c)**
- Fișă, r.16: «Fișa de surse […] (tip / surse folosite cu rol / surse excluse)».
- Referință: `preferinte.md` r.949 (15.11: «Rubrica fără brief: propusă de executant în Fișa de surse»), r.943 pct. 4; `abordare-noua/00` r.7–9 (rubrica spune ce serie e postarea).
- Corectură în r.16: «…surse excluse / RUBRICA: din brief; fără brief, propusă de tine, una din cele 5 din `abordare-noua/02`.»

**5. «Îndoiala din brief» (h)**
- Fișă, r.44: «Dovada de încredere și îndoiala din brief primesc loc în text.»
- Referință: `preferinte.md` r.1119–1120 (17.11, «Ok, le stergem»): câmpul «Indoiala» a fost șters din șablonul brief-ului, din `verificare.md` și din `director-marketing.md`.
- Corectură în r.44: «Dovada de încredere din brief primește loc în text (la EDUCAȚIONAL doar fapt cu sursă de la `research`).»

**6. «O singură acțiune» obligatorie la încheiere (j)**
- Fișă, r.44: «hook → valoare → re-hook → payoff → o singură acțiune (cea din „Ce produce” din brief)». Rândul 45 adaugă: «Nu adaugi alte cereri peste ea.»
- Referință: `preferinte.md` r.993 (17.11, fișierul 10: «încheierea firească, acțiunea doar dacă o pune brief-ul»), r.1126 (comparația 26: aceeași regulă la `instagram_post_prompt.md` r.11–13).
- Corectură în r.44: «…→ payoff → încheiere firească (concluzie, verdict sau întrebare, după brief). Un pas de urmat apare doar dacă brieful îl pune; atunci e o singură acțiune.»

**7. Structura educațională obligatorie, inclusiv la comparații**
- Fișă, r.44: «La conținut educațional: Problemă → Cauză → Pas → Limită, o singură problemă precisă.»
- Referință: `abordare-noua/02` r.47–49 (completare: «cream vs powder … e educațional»); `preferinte.md` r.1096 (17.11: structura Problema → Cauza → Pasul → Limita nu e obligatorie la comparații) și r.1129 (aplicat în `instagram_post_prompt.md`).
- Corectură în r.44: «La conținut educațional: Problemă → Cauză → Pas → Limită; la comparații structura o dă comparația (nu e obligatorie).»

**8. Întrebarea: «specifică situației, nu „ce părere aveți?”» și «întrebarea finală» (j)**
- Fișă, r.45: «Întrebarea finală e specifică situației, nu „ce părere aveți?”.»
- Referință: `preferinte.md` r.1012 (17.11: întrebarea e ușor de răspuns; poate fi alegere simplă sau părere/experiență, ca la The Beauty Club) și r.1093 (comparația 15: formularea «nu „ce părere aveți?”» scoasă din `tone_of_voice.md`); r.718–719 și 849 (locul îl alege directorul la brief).
- Corectură în r.45: «Întrebarea (locul îl alege brief-ul) e ușor de răspuns: alegere simplă sau întrebare de părere/experiență (ca la The Beauty Club). Nu adaugi alte cereri peste ea.»

**9. Hook = «prima propoziție» (n)**
- Fișă, r.18: «prima propoziție din caption e hook-ul»; r.43: «Prima propoziție e hook-ul […]. Singurul rând vizibil înainte de „…mai mult”».
- Referință: `preferinte.md` r.1012 (17.11, pct. 3 varianta B): «Hook-ul: una, cel mult două propoziții scurte».
- Corectură: r.18 și r.43: «Hook-ul e una, cel mult două propoziții scurte, la începutul caption-ului […]».

**10. Planul: frontmatter și «coloana „Brief” din `plan_continut.md`» (m)**
- Fișă, r.3 (frontmatter): «pentru un item din plan, pornind de la brief-ul directorului»; r.10: «pentru un item din plan»; r.17: «Citești brieful directorului (coloana „Brief” din `plan_continut.md`)».
- Referință: `preferinte.md` r.745 (14.11, planul pe pauză: doar ce cere ea explicit); r.1035 (17.11: în `plan_continut.md` a rămas doar ghidul de pauză, planurile sunt arhivate; deci nu există coloană «Brief»).
- Corectură: frontmatter «…pornind de la brief sau de la ideea ei.» (ca în `agent-carusel.md`); r.10 «pentru un item din plan, când există brief, sau pentru ideea ei»; r.17 «Citești brieful directorului (`outputs/briefuri/`) sau ideea dată de Andreea».
- La r.88 («marcarea itemului „făcut” în plan»): adaugi «dacă există plan activ» (ca la `preferinte.md` r.1132, r.1138).

## B. Fără acoperire în cuvintele ei (propus pentru ștergere, scurt)
- r.12 «(decizia Andreei, 2026-10-21 […]; înlocuiește K4 din 2026-10-13)», r.13 «(F4, 2026-10-13)», r.43 «(A15)»: coduri și adnotări istorice, fără corespondent în abordarea nouă; Andreea a aprobat ștergerea unor adnotări similare la fișierele 1, 3, 5, 10, 29 (`preferinte.md` r.976, 982, 1018, 1141). Propun: șterse, regulile rămân.
- r.93 «din 13.11.2026 înlocuiește `editor` și `paznic-reguli`»: adnotare despre agenți retrași (aceeași decizie, r.982, r.1141). Propun: șters.
- r.57 «Nu livrezi „Varianta Threads”»: Threads e exclus (`REGULI-COMUNE.md` §2); `preferinte.md` r.847 (14.11) a șters mențiunile «Nu mai livrezi Threads» din prompturi. Propun: «Stories doar dacă itemul din plan sau Andreea le cere», fără Threads.

## C. Neconfirmate / de completat (nu sunt contradicții, nu le-am raportat ca atare)
- Registrul de haine (f): fișa listează `haine_folosite.md` la «La nevoie» (r.81), dar nu are regula. Model: `agent-carusel.md` r.57: «Haina (articol ȘI culoare) din imaginile cu fața ei nu se repetă: `context/haine_folosite.md`; o înscrie orchestratorul la livrarea draftului; nu se aplică la seria Studio.» Decizie 17.11 (`preferinte.md` r.1030). Propus de adăugat.
- Studio (c): fișa nu spune că la TIP: STUDIO `agent-postare` nu se folosește (`REGULI-COMUNE.md` §6 r.41 nu îl numește; la Studio scrie `agent-carusel`). Propus: o propoziție în Pasul 0 sau în Colaborare.

## D. Ipoteze
- r.11 «Poza e vedeta postării»: poate intra în tensiune cu `abordare-noua/01` r.10 («Nu vrem un cont care publică doar fotografii frumoase cu produse») și r.64 («nu transforma pagina într-un catalog de produse»). Nu e o contradicție directă; rămâne ipoteză.

## E. Decizii care îi aparțin Andreei
- r.30 și r.81: «`produse_incercate.md` doar la EXPERIENȚĂ/MIXT; la EDUCAȚIONAL nu citești notele ei». Față de comparațiile educaționale din rubrica Beauty Face-Off (`abordare-noua/02` r.47–49), fișa nu permite citirea listelor de ingrediente și a pozelor (`CLAUDE.md`, tipul 6, «X vs Y», 14.10, și `preferinte.md` r.1126: în prompturile photo/post, la EDUCAȚIONAL se consultă din `produse_incercate.md` doar lista și pozele). Aceasta e diferență între fișiere, nu contradicție cu abordarea nouă. Rămâne la ea dacă fișa preia excepția «X vs Y».

## Reguli verificate
- (a) «Andreea nu face poze»/«mereu prompt» ✗ (nr. 3)
- (b) «Rolul agentului» cu domeniu ✓ (r.34 și r.47 spun deja «EXPERIENȚĂ/MIXT»; r.102 lista goală la EDUCAȚIONAL)
- (c) Fișa de surse cu RUBRICA/STUDIO ✗ (nr. 4; Studio la C)
- (d) hashtag-uri max 5, libere ✓ (r.45, r.46, r.55)
- (e) trimiteri vechi (E7, N2, A4), «răspuns într-un cuvânt» ✓ (nu apar); K4/F4/A15 la B
- (f) registrul de haine: nu există regula (C)
- (g) «ten gras» ✓ (nu apare)
- (h) reguli șterse la 17.11 (Valori, Culise, Ziua 3, Obiecții, Funcția de încredere, pilon, Diagnostic, Rezultatul): ✓ nu apar; ✗ Îndoiala (nr. 5)
- (i) «categoria/unghiul» ✓ (nu apare «categorie»; r.39 vorbește despre idee și sfat)
- (j) încheiere ✗ (nr. 6); întrebare ✗ (nr. 8); stil/lumină după rubrică: fișa nu le stabilește, deci nu contrazice; fața ei ✓ (r.53); text pe imagini în română: nu apare, nu contrazice; poza singură cu text scurt, textul îl scrie `agent-postare` ✓ (r.21)
- (k) formula câștigă fișierul-sursă ✗ (nr. 1)
- (l) lista de citit fără `01`–`06` ✗ (nr. 2)
- (m) planul pe pauză ✓ (r.37 și r.57 corecte); frontmatter și r.17 ✗ (nr. 10); adnotări agenți retrași la B
- (n) hook 1–2 propoziții ✗ (nr. 9)
- Public (femei 24–35, `REGULI-COMUNE.md` §3), platforme (TikTok + Instagram, Reels), Stories doar în plan, fața ei fidelă, poza produselor reale la EDUCAȚIONAL: ✓
- Am scris doar în `content_agent/audit/`; nicio regulă modificată, `outputs/` neatins.
