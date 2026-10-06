# Etapa 5 — Fluxul de lucru — DRAFT pentru aprobare (2026-10-06)

> **STATUS: APROBAT de Andreea la 2026-10-06:** fluxul în 11 etape cu cele 3 porți ale ei (aprobarea ideii, aprobarea conținutului verificat, aprobarea finală înainte de publicare); **nivel L1** (ea generează imaginile în ChatGPT, aprobă și publică manual; fără automatizare de publicare în această etapă). **Fără memento la 48h** (își gestionează singură capturile). Tipurile de cont (Instagram/TikTok) le verifică ea în aplicații și le comunică; nu schimbă nimic în setări pentru testare. Orice integrare externă = propunere separată, cu aprobare.
> Legendă: **[F]** fapt verificat în repo/conversație · **[O]** observat în surse publice (rezumate de căutare; **de verificat pe documentația oficială înainte de orice integrare**) · **[H]** ipoteză · **[P]** propunere. Niveluri de disponibilitate: **DISPONIBIL ACUM** · **NECESITĂ INTEGRARE** · **IDEE DE VALIDAT**.

## 1. Accesul real la platforme (ce știm și ce nu)
**Faptele cunoscute din repo [F]:** publicarea se face manual de Andreea; datele de performanță vin din capturi; asistentul nu are acces la conturi și nu vede imaginile generate până nu le primește.

**Instagram [O]:**
- API-ul de publicare cere cont profesional (Business sau Creator) și permisiuni aprobate prin App Review (`instagram_business_basic`, `instagram_business_content_publish`); media trebuie să fie pe un URL public, doar JPEG; limită 100 de postări prin API / 24h; caruselele cu până la 10 elemente se pot publica; conturi personale nu se pot automatiza ([documentația Meta](https://developers.facebook.com/docs/instagram-platform/content-publishing)).
- Statisticile postării (reach, likes, comentarii, distribuiri, salvări) există în API pentru conturi profesionale; scope-ul de insights cere App Review (zeci de zile, după surse), plus pagină Facebook legată ([Meta Insights](https://developers.facebook.com/docs/instagram-platform/insights)).

**TikTok [O]:**
- Postarea prin API suportă și poze (photo post), dar un client **neauditat** poate posta doar în mod privat (SELF_ONLY) și cu cont privat; publicarea publică cere audit (aplicație, demo video) ([TikTok for Developers](https://developers.tiktok.com/doc/content-sharing-guidelines)).
- API-ul de analytics cere cont Creator/Business și aprobare; date doar ale contului autentificat, limitate în istoric ([rezumat surse](https://ttcalculator.net/guides/growth/tiktok-analytics-api-creators/)).

**De aflat de la Andreea [lipsă]:** ce tip de cont e Instagramul (Personal / Creator / Business) și dacă are pagină Facebook legată; ce tip de cont e TikTok-ul. **Concluzie [H]:** automatizarea publicării pe TikTok nu e realistă acum (audit); pe Instagram depinde de tipul contului și de App Review. Nu o recomand oricum acum.

## 2. Fluxul (cu cine face ce, ce iese, unde te oprește)
Flux per postare; **P** = pas al tău; **C** = coordonator; agenții din arhitectura aprobată (în test paralel).

| # | Etapă | Cine | Intrare | Rezultat | Poartă / oprire | Disponibilitate |
|---|---|---|---|---|---|---|
| 1 | **Cercetare** | Strategie & Analiză (la cerere) | întrebare + surse publice aprobate | raport FAPTE/IPOTEZE/RECOMANDĂRI | **P aprobă** orice cercetare web nouă; ipotezele rămân ipoteze | DISPONIBIL ACUM (web limitat; vezi §5) |
| 2 | **Selectarea ideii** | **P + C** (discuție) | strategia, piloni, log, rapoarte, ideile în așteptare | o idee/pilon/test (E1→E2→E3) | **P decide ideea**; asistentul propune, nu alege singur | DISPONIBIL ACUM |
| 3 | **Planificare** | Strategie & Analiză | ideea aprobată | brief scurt (+ item în plan) | oprire dacă lipsesc fapte sau se bate cu o regulă | DISPONIBIL ACUM |
| 4 | **Creare** | Conținut | brief + profil + `produse_incercate.md` | text pe slide-uri, caption, TikTok, alt text, prompturi de imagine | oprire dacă lipsește un fapt personal (`[DE APROBAT]`) | DISPONIBIL ACUM |
| 5 | **Verificare text** | QA Text | conținutul | raport `.qa.md` (REGULI / FAPTE / LOGICĂ) | RESPINS → înapoi la Conținut; a 2-a respingere pe același punct → **te întreb** | DISPONIBIL ACUM (în test paralel) |
| 6 | **Aprobare conținut** | **P** | textul + prompturile verificate | „Aprob" / corecturi | **fără „Aprob" nu merge mai departe** | DISPONIBIL ACUM |
| 7 | **Imagini** | **P** (ChatGPT) → **QA Imagini** | prompturile + pozele reale | imagini generate + raport BUN / DE REFĂCUT | scris mare greșit → refac cu linia „exact"; nimic „bun" fără comparație | DISPONIBIL ACUM |
| 8 | **Aprobare finală** | **P** | text + imagini verificate | „Aprob de postat" | poarta finală | DISPONIBIL ACUM |
| 9 | **Publicare** | **P (manual)** | pachetul aprobat | postare live; „am postat" către C | **doar tu publici**; verifici descrierea pe ambele platforme | **manual**; auto-publicare = NECESITĂ INTEGRARE, nerecomandată acum |
| 10 | **Analiză la 48h** | Strategie & Analiză | 4 capturi (vizualizări+retenție, public, interacțiuni, surse+urmăritori) | rând în `log.md` + raport scurt | lipsesc capturi → nu trag concluzii | DISPONIBIL ACUM; citire prin API = NECESITĂ INTEGRARE |
| 11 | **Îmbunătățire** | Strategie & Analiză → **P** | seria de rapoarte, rezultate test | propuneri (ce continuăm / schimbăm / oprim) | nicio schimbare de piloni/frecvență/reguli fără **Aprob** | DISPONIBIL ACUM; evaluări 15.10 și ~29.10 |
| — | **Integritatea regulilor** | Integritatea regulilor (la cerere) | fișierele de reguli | CURAT / CONFLICTE | după orice schimbare aprobată de regulă | DISPONIBIL ACUM |

**Completare aprobată 06.10 (după retragerea directorului):** după pasul 4 (creare), **C alege hook-ul** dintre cele ≥5 variante ale lui D; după pasul 5 (verificare), **C dă avizul strategic final** înainte de poarta 2. QA verifică doar corectitudinea.

**Reguli de oprire pentru toți agenții:** problemă gravă (fapt inventat, produs nepotrivit, conflict de reguli nerezolvabil, lipsă de date) → agentul **oprește etapa și raportează**, nu continuă și nu „repară pe ascuns". Niciun agent nu își acordă permisiuni noi.

## 3. Ritm de lucru (propunere; fără durate inventate)
- **Discuție de subiecte** (tu + eu): alegem ideea/ideile pentru săptămână, în limita bazei 3+1 (minim 2).
- **Pe fiecare postare:** pașii 3–8 se pregătesc fără tine până la „Aprob conținut"; tu intervii la 6, 7 (generarea imaginilor), 8 și 9.
- **La 48h:** tu trimiți cele 4 capturi; eu fac rândul în `log.md` și raportul.
- **15.10 și ~29.10:** rezumat pe FAPTE / IPOTEZE / RECOMANDĂRI; discuție; abia apoi eventuale schimbări.
- **Timpul tău real** (discuție + imagini + publicare + capturi) se notează pe postare pentru 2 săptămâni, ca să vedem cât ia în realitate.

## 4. Nivelurile de automatizare (nu ne grăbim)
| Nivel | Ce înseamnă | Stare |
|---|---|---|
| **L0 — manual** | tu faci tot în afara textului și analizei | e baza acum |
| **L1 — asistat** | asistentul pregătește, verifică, citește capturile și actualizează `log.md`; tu publici | **ținta acestei etape** |
| **L2 — citire automată** (read-only) | analytics prin API, fără să posteze nimic | NECESITĂ INTEGRARE; doar dacă cont/permisiuni permit și dacă aprobi |
| **L3 — publicare automată** | sistemul postează | **nu acum**; doar după decizie explicită |

**Condiții propuse pentru a trece de la L1 la L2 (decide Andreea):** fluxul L1 rulat stabil pe câteva săptămâni; zero erori găsite de tine după QA în ultimele postări; tipul contului și permisiunile verificate pe documentația oficială; o evaluare a riscului (credențiale, costuri, acces). **L3 are alt prag:** o decizie explicită a ta, operațiune cu operațiune, și un mod „previzualizare + aprobare" înainte de orice publicare.

## 5. Limite și riscuri
- Conținutul publicat nu se verifică în aplicație; `5d` („descrierea a apărut pe fiecare platformă") rămâne la tine.
- Asistentul nu vede imaginile generate și nu are acces la conturi.
- Cercetarea web e limitată (căutare orientată spre SUA, unele site-uri blocate); rezultatele sunt ipoteze.
- Orice instrument terț de programare cere acces la conturi: **nu se recomandă fără evaluare de securitate și aprobarea ta**. Fără credențiale în repo.
- Limita de utilizare a fost atinsă o dată (06.10); fluxul trebuie să rămână ușor în apeluri.

## 6. Idei de validat (nu sunt activate)
- **Memento de 48h:** o programare care îți amintește să trimiți capturile (mecanisme de programare există în mediu, dar nu știu dacă un memento ajunge la tine în afara sesiunii; se testează cu un singur memento, doar cu aprobarea ta).
- **Citire automată a capturilor** (extragerea cifrelor din imagini în `log.md`): disponibil deja, în sesiune, fără integrare.

## 7. De decis (Andreea)
1. Aprobi fluxul în 11 etape, cu cele 3 porți ale tale (idee, conținut verificat, aprobare finală) și **publicare manuală**?
2. Aprobi ca nivelul de automatizare să rămână **L1** deocamdată, cu L2/L3 doar la propunere separată?
3. Poți să-mi spui ce tip de cont ai pe Instagram (Personal / Creator / Business), dacă ai pagină Facebook legată, și ce tip de cont e TikTok-ul? (Setări → Cont. Doar informație; nu schimbi nimic.)
4. Vrei să testăm un memento de 48h, sau nu?
