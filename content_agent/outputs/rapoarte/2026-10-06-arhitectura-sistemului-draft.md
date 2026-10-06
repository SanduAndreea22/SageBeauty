# Etapa 4 — Arhitectura sistemului multi-agent — DRAFT pentru aprobare (2026-10-06)

> **REVIZUIT 06.10 (decizia Andreei): „câte un agent pe literă” A–H, în locul arhitecturii unite din 5 agenți** — vezi `context/ai_system_manager.md` și `CLAUDE.md`. Documentul de mai jos rămâne ca istoric al analizei (funcțiile reunite se justifică doar pentru varianta aprobată inițial).
> **STATUS (inițial): DRAFT / PROPUNERE.** Nu s-a creat, modificat sau eliminat niciun agent. Nimic nu se implementează fără „Aprob" (ANALIZĂ → PROPUNERE → APROBARE → IMPLEMENTARE → TESTARE → RAPORTARE). Bază: profil aprobat, strategie aprobată (06.10), regula că ipotezele nu sunt fapte.
> Legendă: **[F]** fapt verificat în repo/conversație · **[H]** ipoteză · **[P]** propunere.

## 1. Situația de plecare **[F]**
- **11 agenți** în `.claude/agents/`: director, 5 executanți pe format (carusel, postare, poză, reels, stories), `verificator`, `corector-logica`, `verificator-fapte`, `verificator-imagini`, `auditor-reguli` (ultimii 3, creați 04.10, **neîncercați în practică**; două rulări au picat din cauza limitei săptămânale de API la 06.10).
- Un flux per postare: brief director → executant → verificator → corector → verificator-fapte → aviz director = **~6 apeluri de agent**, plus runde de refăcut.
- Probleme dovedite în sesiunile de până acum: reguli contradictorii între fișiere (rezolvate 04.10), imagini cu etichete greșite pe care verificarea nu le prinsese înainte să vadă Andreea, și afirmații de „bun/curat" fără verificare. **Cauza principală a orelor pierdute nu a fost numărul de agenți**, ci regulile contradictorii și lipsa verificării imaginilor față de poza reală.
- Resursa Andreei: **~3–5 ore/săptămână de lucru împreună cu asistentul** (clarificare 06.10: postările le face asistentul; ea le publică și discută subiectele; nu crede că durează atât). Partea ei: discuția de subiecte, aprobări, generarea imaginilor în ChatGPT, publicarea, capturile la 48h. Durata reală nu e măsurată încă. **Argumentele pentru consolidare nu stau pe timpul ei**, ci pe reguli duplicate, apeluri de agent/limita de utilizare și predări între agenți.
- **[F] Limită tehnică:** nu avem acces la API-uri Instagram/TikTok; datele vin din capturi. Agenții nu văd imaginile generate până nu le trimite ea.

## 2. Analiza pe funcții: agent separat sau nu?
| Funcție | Verdict | Justificare **[H]** (cu dovada) |
|---|---|---|
| Research și identificarea subiectelor | **Nu agent permanent** — funcție a agentului de Strategie, la cerere | Cercetarea publică făcută azi a avut randament mic (surse agregatoare, acces blocat) și nu se repetă zilnic; un agent permanent ar consuma apeluri fără rezultat |
| Strategie și calendar editorial | **Agent** (Strategie & Analiză) | Dovadă: directorul actual a făcut planuri, brief-uri și rapoarte utile; are nevoie de aceleași date ca analiza |
| Analiza performanței | **Aceeași persoană ca Strategia** (mod „Analiză") | Aceleași intrări (capturi, log, profil), același consumator (planul); la ~8–10 postări pe lună un agent separat n-are volum care să-l justifice |
| Crearea conținutului | **Un singur agent de Conținut** (carusel/postare/poză/stories/reels ca șabloane) | 5 fișe separate repetă aceleași reguli (voce, hook, fapte); reels și stories sunt oprite din decizia ta |
| Briefuri vizuale și design | **Funcție în agentul de Conținut** (prompturi după `reguli_imagini.md`) | Nu există design de produs separat; promptul de imagine e parte din livrabil |
| Verificarea informațiilor și controlul calității | **2 agenți: QA Text + QA Imagini** | Independența față de cel care scrie contează; verificarea imaginilor are alt input (imagini + poze reale) și alt moment (după ce generezi tu) |
| Integritatea regulilor | **Agent la cerere** (nu în flux) | Contradicțiile au costat ore reale; verificarea rulează după fiecare schimbare aprobată |
| Coordonare | **Coordonator** (rolul de AI System Manager, în sesiune, nu un fișier agent) | Păstrează imaginea de ansamblu, aprobările și raportarea |

**Arhitectura MVP propusă: 5 agenți + coordonator** (în loc de 11).

## 3. Agenții propuși

### 3.1 Strategie & Analiză (înlocuiește: director-marketing; absoarbe research și analiza)
1. **Scop:** planul și brief-urile pe strategia aprobată; analiza la 48h, 15.10, ~29.10; cercetare publică la cerere.
2. **Intrări:** profilul aprobat, strategia, `plan_continut.md`, `log.md`, capturile ei, rapoartele existente.
3. **Instrumente/acces:** Read/Write/Edit/Glob/Grep pe repo; WebSearch doar pentru cercetare **aprobată**; fără git, fără publicare, fără acces la conturi.
4. **Instrucțiuni/limite:** FAPTE / IPOTEZE / RECOMANDĂRI; platit ≠ organic; nicio concluzie sub 2 repetări; un singur test pe rând; nu decide și nu aplică reguli; nu scrie conținutul.
5. **Rezultat:** brief scurt per postare; raport de 48h; rezumate 15.10 și ~29.10; propuneri de plan (draft).
6. **Comunicare:** scrie fișiere în `outputs/briefuri/` și `outputs/rapoarte/`; coordonatorul le relaiază.
7. **Criterii de calitate:** fiecare cifră are captura-sursă; nicio recomandare fără test; recomandările rămân marcate propuneri; zero concluzii pe date promovate.
8. **Cere intervenția ta:** orice schimbare de piloni/frecvență/reguli; alegerea postării personale; cercetare web nouă; când lipsesc capturile; când datele sunt contradictorii.

### 3.2 Conținut (înlocuiește: agent-carusel, agent-postare, agent-poza, agent-stories, agent-reels)
1. **Scop:** scrie postarea (text pe imagini, caption, varianta TikTok, alt text) și promptul de imagine, pe brief.
2. **Intrări:** brief, profil, `tone_of_voice.md`, `produse_incercate.md`, `reguli_imagini.md`, `log.md`, pozele reale de referință.
3. **Instrumente/acces:** Read/Write/Edit/Glob/Grep; **fără web** (faptele vin din `knowledge/` sau de la ea); fără git/publicare.
4. **Instrucțiuni/limite:** nimic inventat; `[DE APROBAT]` pe propunerile personale; produse primite PR marcate; fără afirmații medicale; ≥5 variante de hook doar la postările noi de tip test; formatele reels/stories doar la cererea ta.
5. **Rezultat:** fișier în `outputs/carusele|postari|poze/` + prompturi de imagine gata de lipit.
6. **Comunicare:** primește brief-ul, livrează fișierul către QA Text.
7. **Criterii:** respingeri la QA pe fapte inventate = 0; număr de runde ≤ 2; ore ale tale pe verificare (auto-raportate).
8. **Cere intervenția ta:** când lipsește un fapt personal; când produsul nu e în `produse_incercate.md`; când brief-ul se bate cu o regulă.

### 3.3 QA Text (înlocuiește: verificator, corector-logica, verificator-fapte)
1. **Scop:** verifică independent un conținut înainte să-l vezi tu: reguli/format, fapte și cifre, logică și claritate.
2. **Intrări:** fișierul de conținut, brief-ul, `verificare.md`, `knowledge/`, `preferinte.md`.
3. **Instrumente/acces:** Read/Write/Glob/Grep; scrie doar raportul; nu editează conținutul.
4. **Instrucțiuni/limite:** **3 treceri separate cu verdict propriu** (REGULI: APROBAT/RESPINS · FAPTE: CORECT/GREȘIT · LOGICĂ: CLAR/NECLAR), fiecare cu citat și sursă; nu validează „pentru că a trecut deja"; nu declară verificat ce n-a putut citi.
5. **Rezultat:** un singur raport `<nume>.qa.md` cu cele 3 verdicte.
6. **Comunicare:** raportul merge la Conținut (corecturi) sau, dacă e curat, la tine.
7. **Criterii:** erori găsite de tine după QA = 0 (indicator principal); false respingeri raportate de tine; timp.
8. **Cere intervenția ta:** fapt de aprobat; conflict de reguli; același punct picat de 2 ori.

### 3.4 QA Imagini (păstrat: verificator-imagini)
1. **Scop:** compară imaginea generată de tine cu poza reală și cu textul din conținut.
2. **Intrări:** imaginile generate (copiate în repo), pozele reale, textul slide-urilor.
3. **Instrumente/acces:** Read (inclusiv imagini), Write pentru raport.
4. **Instrucțiuni/limite:** 2 trepte (scris mare / nume / număr = trebuie exact; scris mic = listat, decizi tu); nu spune „bun" fără să fi citit ambele imagini; nu propune poza reală ca rezervă.
5. **Rezultat:** `<nume>.imagini.md` cu BUN / DE REFĂCUT per slide + linia de corectat.
6. **Comunicare:** către coordonator, apoi către tine.
7. **Criterii:** greșeli de scris mare găsite de tine după verificare = 0.
8. **Cere intervenția ta:** când o imagine nu poate fi comparată; fața (judecata îți aparține).

### 3.5 Integritatea regulilor (păstrat: auditor-reguli)
1. **Scop:** găsește contradicții, reguli învechite și dubluri în fișierele de reguli.
2. **Intrări:** `CLAUDE.md`, `verificare.md`, `unelte.md`, `context/*`, `prompts/*`, `.claude/agents/*`; nu `outputs/`.
3. **Instrumente/acces:** Read/Write (doar raportul).
4. **Instrucțiuni/limite:** raportează, nu modifică; nu adaugă reguli la final de fișier; nu presupune că ultima regulă scrisă câștigă; nu declară verificare completă dacă n-a citit tot.
5. **Rezultat:** raport CURAT / CONFLICTE cu citat, fișier și regula care câștigă după ordinea de prioritate.
6. **Comunicare:** către coordonator.
7. **Criterii:** conflicte descoperite de tine înainte de audit = 0 după o schimbare aprobată.
8. **Cere intervenția ta:** orice conflict nerezolvabil din ordinea de prioritate.

### 3.6 Coordonator (AI System Manager — rol în sesiune)
Menține imaginea de ansamblu, rulează fluxul, copiază imaginile, relaiază rapoartele, raportează ce necesită decizia ta. Nu are drept să schimbe agenți, reguli, fluxuri sau să publice fără „Aprob".

## 4. Ce se schimbă față de azi (și de ce) **[P]**
- **Apeluri pe postare:** de la ~6 la ~3 (Conținut, QA Text, + QA Imagini după generare), fără brief nou pentru postările de rutină. *Estimare din numărul de apeluri, nu din costuri măsurate.*
- **Riscul fuziunii:** QA Text unificat ar putea fi mai superficial decât 3 verificatori. **Atenuare:** 3 treceri cu verdict separat și criterii verificabile; **test în paralel** (vezi §5): dacă QA Text ratează ce prindea lanțul vechi, se separă la loc.
- **Ce NU adăugăm:** niciun agent de cercetare permanent, niciun agent de analiză separat (revizuim dacă volumul crește sau avem acces la date), nicio integrare cu API-urile și nicio publicare automată.

## 5. Testare înainte de a elimina ceva **[P]**
1. După aprobare, se creează noii agenți **fără a șterge** pe cei vechi.
2. **Test în paralel pe 2–3 postări reale:** lanțul vechi vs. noul, aceleași intrări; se compară problemele găsite, timpul, numărul de apeluri.
3. Decizie a ta pe rezultate: păstrăm, ajustăm sau revenim; vechii agenți se retrag doar după aprobarea ta.
4. Indicatori: erori găsite de tine după QA; runde de refăcut; ore ale tale; conflicte de reguli; apeluri pe postare.

## 6. Ce nu știu / ce lipsește
- Costul real pe apel și limita de utilizare (limita săptămânală a fost atinsă o dată).
- Dacă și cum se pot automatiza capturile din TikTok/Instagram (se verifică în Etapa 5); fără acces la API acum.
- Dacă agenții noi (neîncercați încă) funcționează bine în practică.

## 7. De decis (Andreea)
1. Aprobi arhitectura MVP cu **5 agenți + coordonator**?
2. Aprobi **testul în paralel** pe 2–3 postări înainte de a retrage agenții vechi?
3. Păstrăm **reels și stories** doar ca șabloane în agentul de Conținut, la cererea ta?
