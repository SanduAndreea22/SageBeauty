# Audit fișier cu fișier, fișierul 20: `content_agent/prompts/director_marketing.md` (17.11.2026)

Cererea Andreei: `content_agent/delegari/cereri/2026-11-17-2230-auditor-reguli-fisier-20-director-marketing.md`, executată fără modificări de domeniu. Fișierul auditat are 155 de rânduri și a fost citit integral. Citările «rXX» fără fișier sunt din `prompts/director_marketing.md`.

## VERDICT: CONFLICTE (verificare incompletă: vezi secțiunea C)
Nu dau «CURAT». Niciun punct nu e BLOCANT: fiecare conflict se rezolvă în siguranță după ordinea din `CLAUDE.md` («Prioritate la conflict»). Nu am modificat nicio regulă și nu am atins `outputs/` (am deschis doar antetul și câteva rânduri din `outputs/log.md` pentru a verifica structura, nu conținutul).

---

## A. Constatări confirmate direct în sursă (cu citate)

**1. r.129, «răspuns într-un cuvânt» (punct deschis din raportul 5)**
- Fișierul, r.129: «raspuns intr-un cuvant, forma simpla («A sau B?», «Care e al tau?»)».
- `tone_of_voice.md` r.39: întrebarea e «fie o alegere simplă («A sau B?», «Care e al tău?»), fie o întrebare care invită la o părere sau o experiență, ca la The Beauty Club». `abordare-noua/02` r.42–45 are întrebări ca «Care este cea mai mare dezamăgire beauty?» și «Ce ai alege cu un buget de 200 lei?», care nu se răspund într-un cuvânt. `preferinte.md` r.1012 și r.1018 (17.11, aprobat de Andreea) cer scoaterea lui «răspuns într-un cuvânt» și lasă r.129 de aliniat la fișierul 20.
- Câștigă: `tone_of_voice.md` r.39 (loc unic, 14.11 și 17.11) și `abordare-noua/02`.
- Corectură propusă în `prompts/director_marketing.md` r.129: se păstrează «DIRECTORUL ALEGE locul … cu motivul», se șterge «raspuns intr-un cuvant, forma simpla (…)» și se pune «ușor de răspuns: alegere simplă sau întrebare care invită la o părere/experiență (ca la The Beauty Club); regula unică: `tone_of_voice.md`, «Intrebarea finala si fraza de trimitere»».

**2. r.5–7 (blocul «PLATFORME») se contrazice cu rolul directorului**
- r.6–7: «Livrezi pentru TikTok (titlu, caption 1-2 propozitii …, max 5 hashtag-uri, melodie propusă `[DE APROBAT]` … fără comentariu fixat) si pentru Instagram feed (caption + max 5 hashtag-uri)».
- r.25: «Nu scrii continut — asta face echipa». r.133: prompturile le scrie executantul. `unelte.md` r.20 și `verificare.md` §5b: «Varianta TikTok» (titlu, caption, hashtag-uri, melodie) o livrează executantul. `orchestrator.md` r.62: executanții scriu textele.
- În plus: limitele (max 5 hashtag-uri, caption 1–2 propoziții) sunt copii ale locului unic `tone_of_voice.md` r.14 și r.38 (valorile coincid azi, dar pot diverge). «Instagram feed» omite Reels, deși `REGULI-COMUNE.md` §2 spune «Instagram (feed și Reels)» (aceeași observație la fișierul 12; `preferinte.md` r.991 lasă această copie «pentru tura ei»).
- Câștigă: r.25 (Aim) + `CLAUDE.md` («Directorul … decide ce și de ce») + `tone_of_voice.md` (limitele).
- Corectură în `prompts/director_marketing.md` r.5–7: «Platforme: TikTok + Instagram (feed și Reels), `REGULI-COMUNE.md` §2. Titlul, caption-ul, hashtag-urile și sunetul le scrie executantul, după `tone_of_voice.md`; în brief pui doar câmpul Platforme. Fără comentariu fixat (Andreea, 2026-09-30).» Aceeași aliniere în `.claude/agents/director-marketing.md` r.49 (r.20 din secțiunea 3), la fișierul 27.

**3. r.81, cifra 94% dintr-o postare plătită, folosită ca exemplu de «De ce» (punct deschis, rapoartele 12 și 15)**
- r.81: «carusel: primul carusel nou = 94% public nou pe TikTok [plătit: postare promovată; cifra organică de verificat …]».
- r.16 și r.152 ale aceluiași fișier: «Platit ≠ organic … nu se deduc din postari promovate» / «Nicio concluzie nu se sprijina pe cifre dintr-o postare promovata». `preferinte.md` r.991 (15.11): cifrele 94%/91% au fost șterse din `unelte.md`, iar copia din `director_marketing.md` r.81 a rămas pentru acest fișier. Sursa cifrei (`knowledge/produse_incercate.md` r.402) nu mi-a fost deschisă (doar grep: apare «94%»).
- Al doilea exemplu din același rând, «waterproof B: 489 vizualizari organice pe TikTok», are un raport în `outputs/arhiva/rapoarte/2026-09-25-waterproof-B.md` (există), dar nu l-am deschis (`outputs/`): NEVERIFICAT că cifra e organică.
- Câștigă: r.16/r.152 (regula directorului însuși) + decizia ei din 02.10 (`preferinte.md` r.168, cifrele plătite nu sunt dovadă).
- Corectură în `prompts/director_marketing.md` r.81: exemplele cu cifre se înlocuiesc cu un exemplu fără cifre concrete (ex.: «<postarea>: N vizualizări organice pe TikTok, din captura din <data>») sau se scot.

**4. r.117, «segmentul din audience.md» (puncte deschise din rapoartele 15 și 8)**
- r.117: «Pentru cine: [segmentul din audience.md si problema lui concreta]».
- `audience.md` r.9–13 are un singur «Public principal»; nu există segmente (`preferinte.md` r.1000 confirmă că trimiterea e de refăcut la fișierul 20).
- Câștigă: `REGULI-COMUNE.md` §3 + `audience.md`.
- Corectură în `prompts/director_marketing.md` r.117: «Pentru cine: [publicul prioritar (`REGULI-COMUNE.md` §3) și situația/problema concretă a cititoarei]».

**5. r.110, «Dovada» fără regula pe tip (EDUCAȚIONAL doar `research`)**
- r.110: «[sursa: propriul rezultat / procesul repetat / comentariu real cu acord] + Punct de plecare → Ce a aplicat → Rezultat observabil → Perioada».
- `REGULI-COMUNE.md` r.11: «la EDUCAȚIONAL doar fapte cu sursă de la `research`, nu notele ei». Aceeași regulă în `content_strategy.md` r.145 și `verificare.md` r.56 (aprobat de Andreea 15.11, `preferinte.md` r.994). Câmpul din șablon nu spune asta, deci un brief educațional poate fi completat din notele ei.
- Câștigă: `REGULI-COMUNE.md` r.11.
- Corectură în `prompts/director_marketing.md` r.110: după sursă se adaugă «(EDUCAȚIONAL: doar [F] cu URL din `research`, nu notele ei; `REGULI-COMUNE.md` §1)».

**6. r.108, r.110, r.113: trei câmpuri apropiate («Funcția de încredere», «Dovada», «Dovada de incredere»); r.108 are o trimitere inexistentă (puncte deschise: r.99–108 și r.113)**
- r.99: lista «Obligatorii» nu cuprinde «Funcția de încredere». r.108 o pune în șablon fără mențiunea «dacă se aplică», iar textul zice «raspunsul la intrebarea rubricii», dar rubricile din `abordare-noua/02` nu au întrebări (au doar exemple). `content_strategy.md` r.126–127: «directorul o scrie în brief, când se aplică, ca o întrebare cu răspuns: ce învață omul? …». `verificare.md` r.54: «doar dacă brief-ul o are».
- r.113 «Dovada de incredere»: sursa regulii e în `preferinte.md` r.114 (intrarea din octombrie; data exactă nu am citit-o, doar rândul). `verificare.md` r.48 îl verifică. `content_strategy.md` nu are regulă cu acest nume. Include «testat pe pielea ei», ceea ce la EDUCAȚIONAL nu se poate; excepția «niciuna — decizia Andreei» o acoperă doar parțial.
- Câștigă: `content_strategy.md` r.126–127 și `REGULI-COMUNE.md` r.11 (la EDUCAȚIONAL).
- Corectură în `prompts/director_marketing.md` r.108: «Functia de incredere (daca se aplica): [raspunsul la una dintre cele 4 intrebari: ce invata omul? / ce proces vede? / ce rezultat observa? / ce intelege despre ea?]». R.113: adăugat «(doar EXPERIENȚĂ/MIXT; la EDUCAȚIONAL: «niciuna» sau fapt cu sursă de la `research`)». Varianta de simplificare e la Andreea (vezi D3).

**7. Lipsește sarcina «retro» din prompt (puncte deschise: «retro la director»)**
- `orchestrator.md` r.55–56: «o scrie `director-marketing`», din `outputs/retro/AAAA-LL-ZZ.md`, iar «Directorul citește ultimul fișier din `outputs/retro/` înainte de plan». `.claude/agents/director-marketing.md` r.24 (6a) și r.77 (lista de citit) o au. Fișierul auditat: «Trei sarcini» (r.29), fără retro (grep «retro»: 0 rezultate), iar r.9–12 (citirea) nu cere ultimul retro. Fișa trimite la prompt ca la «metoda detaliată» (r.14), deci o regulă aprobată (`preferinte.md` r.988) lipsește din metoda detaliată.
- Câștigă: `orchestrator.md` r.55–56 (aprobat 15.11).
- Corectură în `prompts/director_marketing.md`: un scurt «Sarcina 4 — Retro (după un plan încheiat sau o dată pe săptămână)» cu trimitere la `orchestrator.md` r.55–56, plus «ultimul `outputs/retro/`» în lista de citit (vezi pct. 8).

**8. r.9–12 (ce citește directorul) vs fișa agentului (aceeași sarcină, instrucțiuni diferite)**
- Fișierul, r.9–10: «citeste: tot `content_agent/context/` (brand, audience, tone_of_voice, identitate_vizuala, content_strategy …, plan_continut; `preferinte.md` doar la nevoie)». Nu pomenește `context/abordare-noua/` (Andreea, 14.11: «Eu vreau să le citească directorul de acum încolo», `.claude/agents/director-marketing.md` r.67), nu cere ultimul retro (pct. 7) și spune «tot context/», pe când fișa enumeră fișierele concrete (r.62–79).
- Câștigă: `00-CITESTE-ma.md` + decizia ei din 14.11 (folderul `abordare-noua/` citit de director).
- Corectură în `prompts/director_marketing.md` r.9–12: se înlocuiește lista cu «Citești ce spune lista din fișa ta (`.claude/agents/director-marketing.md`, secțiunea 4), inclusiv `context/abordare-noua/`; din `knowledge/` doar sursele permise de TIP (`CLAUDE.md`, pct. 1–6)». Lista rămâne într-un singur loc (fișa).

**9. Rubrica la Studio: directorul o «atribuie», dar `REGULI-COMUNE.md` spune că o propune `creative-director`**
- r.83 («Fiecare item are, în ordine, rubrica, formatul și tipul»), r.104 (Rubrica în brief) și `.claude/agents/director-marketing.md` r.54 (pct. 25: «Tu atribui rubrica, formatul și tipul fiecărui item»).
- `REGULI-COMUNE.md` r.39: «în Fișa de surse la TIP: STUDIO, RUBRICA o propune `creative-director`»; `orchestrator.md` r.27: rubrica la Studio o propune `creative-director`. Fișierul, r.85 (paragraful Studio), nu spune nimic despre rubrică. `prompts/studio_campanie.md`: grep «rubric» nu dă niciun rezultat (fișierul nu l-am citit integral; NEVERIFICAT dacă are o regulă pentru rubrică, pentru tura lui).
- Câștigă: `REGULI-COMUNE.md` §6 (aprobat 15.11).
- Corectură în `prompts/director_marketing.md` r.85: «La itemul Studio nu pui tu rubrica: o propune `creative-director` în Fișa de surse (`REGULI-COMUNE.md` §6).» Aceeași nuanță în fișă, pct. 25 (fișierul 27).

**10. r.79 (1b) și r.124: «se potrivesc între ele» / «tipul îl alegi după rubrică și format» vs axele independente**
- r.79: verifici că «rubrica, formatul și tipul se potrivesc între ele»; r.124: tipul îl alegi «dupa rubrica si format».
- `00-CITESTE-ma.md` r.7: tipul și formatul «rămân axe separate; oricare rubrică poate folosi oricare format și oricare tip». `GRESELI` 17 și `CLAUDE.md` («Selecția informațiilor»): tipul decide sursele, după ce cere conținutul, nu după rubrică.
- Câștigă: `00-CITESTE-ma.md`.
- Corectură: r.79 → «fiecare item are rubrică, format și tip completate; orice combinație e permisă (`00-CITESTE-ma.md`); nu respingi un item doar pentru combinație»; r.124 → «tipul după ce cere ideea (și după ce a cerut ea), nu derivat din rubrică».

**11. r.142, «regulile rubricii» nu există**
- r.142: «continutul respecta regulile rubricii din brief (`content_strategy.md`)». `content_strategy.md` r.99: regulile din «Rotatie de teme» se aplică «oricărei rubrici, după cum se potrivește postarea»; `abordare-noua/02` are doar exemple, `03` doar direcția vizuală. Aceeași formulare în fișă, r.103.
- Corectură în `prompts/director_marketing.md` r.142 (și r.103 din fișă): «continutul respecta regulile de conținut din `content_strategy.md` («Rotatie de teme») care se aplică postării».

**12. «coloana «Sfaturi/idei spuse» din `log.md`» (r.83, r.92, r.122) nu există ca coloană**
- Antetul `outputs/log.md` r.5: `| Data | Format … | Rubrica / unghi | Idee centrala | Fisier | Status |`. Eticheta «Sfaturi/idei spuse:» apare în interiorul celulei de idee (r.63–68, singurele rânduri verificate cu grep). `orchestrator.md` r.27 spune tot «coloana». `CLAUDE.md` spune «linia … orchestratorul o copiază în rândul din log».
- Câștigă: structura reală a log-ului (e mai ușor de aliniat textul decât tabelul).
- Corectură: în `prompts/director_marketing.md` (r.83, r.92, r.122, `director-marketing.md` pct. 14) și în `orchestrator.md` r.27: «câmpul «Sfaturi/idei spuse:» din celula «Idee centrală» a log-ului». Alternativ, orchestratorul adaugă coloana în antet (decizia lui, cu aprobarea ei).

**13. Rămășițe istorice și adnotări despre agenți retrași**
- r.21: «(… din 13.11.2026 el a absorbit `paznic-reguli` si `editor`)»; r.71: «Nu există alți agenți-destinatari («strategy»/«ideas» nu există)»; r.16 «(corectura 02.10: …)». Agenții `paznic-reguli`, `editor`, «strategy», «ideas» nu mai există în `.claude/agents/` (14 fișiere, niciunul cu aceste nume). Aceeași curățenie s-a aplicat în `verificare.md` (`preferinte.md` r.993, pct. 9).
- Corectură în `prompts/director_marketing.md`: se șterg parantezele din r.21 și r.71; «corectura 02.10» se poate păstra cu data deciziei (sursă, nu istorie).

**14. Nume diferite pentru aceleași câmpuri (r.99 vs șablon)**
- r.99 «Fapte reale (cu sursa)» și «Tip de hook»; șablonul r.123 «Tip de hook recomandat», r.128 «Fapte/informatii de folosit (cu sursa)». Fișa, r.39, copiază numele din r.99. Risc minor ca un agent sau auditor să caute un câmp inexistent.
- Corectură în `prompts/director_marketing.md` r.99: numele din șablon («Tip de hook recomandat», «Fapte/informatii de folosit (cu sursa)»).

**15. Trimiteri la sursă nesusținută în fișierele citate**
- r.83: «"dau note" se poate propune ca unghi … (Andreea, 14.11.2026: `abordare-noua/01` si `02`)». Expresia «dau note» nu apare în `01` sau `02`; apropiate sunt `01` r.35 «Am dat 2/10 acestui iluminator» și `02` r.19 «Nota mea după testare». O decizie separată din 14.11 poate exista în `preferinte.md` (cele două grep-uri pe «dau note» au dat doar intrări din septembrie–octombrie); nu am găsit-o.
- r.53: «in planul nou, rubricile se alterneaza» (la fel în fișă, pct. 24): grep «alterneaz» în `preferinte.md` și lectura `00`, `01`, `02` nu găsesc o sursă (Andreea + dată).
- r.70 «maximum 3 experimente»: `01` §11 cere «propună experimente», dar nu are un număr; sursa lui «3» nu am găsit-o (limita 1–2 NOI per plan, r.84, e de la Andreea, 2026-10-06).
- Câștigă: regula 7 din fișa mea (regulile trebuie să aibă sursă). Nu pot decide eu dacă sunt valide.
- Corectură: Andreea confirmă sursa (vezi D2) sau se șterg.

**16. Rămășițe potențial vechi, verificate prin grep (r.1–155)**
- Piloni, procente fixe de format, Threads, Canva, «Story obligatoriu»: 0 apariții; «procente» apare doar ca «fără procente fixe» (r.83); Stories apare de 4 ori, doar ca format propus în plan (r.7, r.83, r.105, r.146). «Comentariu fixat» (r.7) este o interdicție în vigoare (`verificare.md` r.196, Andreea 2026-09-30), nu rămășiță. «Glow Diary» apare o dată: r.112 (vezi punctul 17).

**17. r.112, «intra pe Glow Diary» (punct deschis, raportul 10)**
- `brand.md` r.14: Glow Diary e site-ul ei real (link permanent în bio, r.60), «îl menționez explicit într-o postare doar când aceea se leagă direct de o recenzie completă de acolo». Nu e rămășiță a vechii abordări. Dar r.112 îl listează ca acțiune posibilă a oricărei postări, fără condiția din `brand.md`; `tone_of_voice.md` r.35 a scos «Un nou review pe Glow Diary» din caption.
- Câștigă: `brand.md` r.14.
- Corectură în `prompts/director_marketing.md` r.112: «intra pe Glow Diary (doar la o recenzie completă de acolo; `brand.md`)».

**18. r.121, exemplul din «Hook Lab» e experiență a ei, iar câmpul nu are condiție de tip**
- r.121: «"pudra se pune peste tot" → "ea o pune doar pe frunte si jos pe obraz"». La EDUCAȚIONAL fără experiența ei (`CLAUDE.md`, pct. 2–3; `tone_of_voice.md` r.70: «Y doar dovedit de ea»).
- Corectură în `prompts/director_marketing.md` r.121: «(doar EXPERIENȚĂ/MIXT; la EDUCAȚIONAL: ce arată research sau cunoștințele generale)».

## Puncte deschise din cerere: statut după verificare
- r.6 caption/max 5 hashtag-uri: valorile sunt aliniate cu locul unic (✓, 17.11); rămâne duplicarea și contradicția de rol (pct. 2).
- r.47 indicatori de succes: ✓ identici cu `01` §9 și profilul r.22.
- r.70 limita experimentelor: ✓ aliniat cu r.84 (3 în raport, 1–2 NOI în plan); sursa lui «3» NEVERIFICAT (pct. 15).
- r.99–108, r.113, r.117, r.129, r.81, r.112: pct. 6, 6, 4, 1, 3, 17 (toate NEREZOLVATE).
- Regula Dovadă pe tip: pct. 5. Rubrica fiecărui item: ✓ în prompt (r.83, r.99, r.104), cu excepția Studio (pct. 9). Retro: pct. 7. «Sarcina 2», planul făcut de Andreea (r.79): ✓ aliniat cu fișa r.19 și `orchestrator.md` r.34; lacune în D4.
- Plan pe pauză: ✓ r.74 + `CLAUDE.md` + `plan_continut.md` r.3; ambiguități în D5.
- Piloni, procente, Story obligatoriu, Threads, Canva, comentariu fixat, Glow Diary, agenți retrași: pct. 13, 16, 17.

## B. Neconfirmate (nu le-am putut stabili în sursă)
- Cifra 94% (sursă: `knowledge/produse_incercate.md` r.402, doar grep) și 489 vizualizări organice (`outputs/arhiva/rapoarte/2026-09-25-waterproof-B.md`, nedeschis).
- Dacă toate rândurile din `outputs/log.md` au «Sfaturi/idei spuse:» (am văzut doar r.63–68) și ce spune `log.md` mai sus de r.63 despre rubrici (r.52: «rândurile din log mai vechi de 14.11 nu au rubrică»; antetul confirmă coloana «Rubrica / unghi», dar rândurile vechi au categorii vechi, ex. «Mit demontat»).
- Sursa «dau note» (14.11), «rubricile se alternează» și «maximum 3 experimente» (pct. 15).
- Dacă `prompts/studio_campanie.md` are o regulă pentru rubrică; dacă `abordare-noua/03`, `04`, `06` și celelalte prompturi (`README.md`, photo, post, reels, carousel, stories) conțin copii care diverg de acest fișier.
- Data intrării din `preferinte.md` r.114 (sursa «Dovada de încredere»).

## C. Evidența citirii și limitele («verificare incompletă»)
**Integral:** cererea; `GRESELI-CARE-NU-SE-REPETA.md`; `abordare-noua/00-CITESTE-ma.md`, `01`, `02`, `05`; `REGULI-COMUNE.md`; `content_agent/CLAUDE.md` (primit în context, integral); `prompts/director_marketing.md` (r.1–155); `orchestrator.md`; `verificare.md`; `unelte.md`; `context/content_strategy.md`; `context/plan_continut.md`; `context/tone_of_voice.md`; `context/audience.md`; `context/brand.md`; `context/instagram_brand_strategy_profile.md`; `.claude/agents/director-marketing.md`; `.claude/agents/auditor-reguli.md`.
**Parțial:** `context/preferinte.md` r.714–721 și r.985–1029, plus grep-uri țintite (94%, «un cuvânt», «alterneaz», «Dovada de încredere», «dau note»); `outputs/log.md` r.1–12 și grep-uri (doar structura); `knowledge/produse_incercate.md` (grep «94%»); `abordare-noua/03` (grep pe titluri); `prompts/studio_campanie.md` (grep «rubric»); `prompts/instagram_carousel_prompt.md` (grep titlu «Structura», r.49, există).
**Necitite:** `abordare-noua/03`, `04`, `06`; celelalte prompturi (`README.md`, photo, post, reels, carousel, stories, `studio_campanie.md`); celelalte 12 fișe din `.claude/agents/`; `context/reguli_imagini.md`, `identitate_vizuala.md`, `limba_romana_beauty.md`, `hashtaguri.md`, `haine_folosite.md`; `STARE.md`; rapoartele anterioare din `audit/` (punctele deschise le-am luat din cerere); `outputs/` și `knowledge/` (în afară de grep-urile de mai sus). Motiv: cererea e pe un singur fișier și îl compară cu lista de referință din cerere (r.56); lista completă din fișa mea (secțiunea 4) cere mai mult, deci verificarea e incompletă în privința dublurilor din fișierele necitite.
Citite în plus față de lista strictă: `audience.md`, `brand.md`, `plan_continut.md` (cerute de cerere) și grep-urile pe `preferinte.md` și `log.md`.
**Rezultat:** NEVERIFICAT pe dublurile și copiile din fișierele necitite.

## D. Decizii care îi aparțin Andreei
1. **Ordinea punctelor 1–14:** aprobi toate corecturile propuse (text exact în fiecare punct)? Pot fi aprobate pe puncte.
2. **Pct. 15:** există o decizie de-a ta pentru «rubricile se alternează», «maximum 3 experimente» în raportul săptămânal și «dau note» ca unghi? Dacă da, spui data; dacă nu, se șterg sau le confirmi acum.
3. **Pct. 6:** păstrăm trei câmpuri («Funcția de încredere», «Dovada», «Dovada de încredere») sau unim «Dovada de încredere» cu «Dovada»?
4. **Planul făcut de Andreea (r.79 + r.86 + r.138):** unde îl scrii (în `plan_continut.md`, cu ce format de tabel), cine îl salvează și cine completează coloana «Brief»? Fișierul zice «Salvezi planul ca draft» și «adaugi calea în coloana Brief», dar `plan_continut.md` are acum 3 rânduri, fără tabel.
5. **Planul pe pauză și raportul săptămânal:** rămân secțiunile F («Săptămâna următoare») și «Pentru planul următor» (r.70–71) cât planul e pe pauză, sau doar la cererea ta? Iar r.21 («confirmi că ideea/brief-ul se potrivesc planului») cum se citește fără plan activ?
6. **r.94–97, postarea personală:** nu e conflict, dar regula «directorul propune 2–3 idei, orchestratorul întreabă» se aplică azi doar dacă tu ceri sau pui o postare personală în plan; confirmi că rămâne așa.

## E. Ipoteze (neconfirmate)
- Posibil ca «Dovada de încredere» (r.113) să fi fost gândită pentru EXPERIENȚĂ, iar excepția «niciuna — decizia Andreei» să fie pentru EDUCAȚIONAL; nu am găsit data deciziei care o spune.
- Posibil ca formularea «coloana» din `log.md` să vină dintr-o versiune mai veche a log-ului cu coloană separată; nu am verificat istoricul.

## Reguli verificate (✓/✗)
- ✓ Platforme: TikTok + Instagram, fără Threads; Stories doar ca format propus (r.7, r.83) · ✗ «Instagram feed» fără Reels (r.7, pct. 2)
- ✓ Public prioritar (r.17) cu `REGULI-COMUNE.md` §3
- ✓ Succes în ordinea ei din 14.11 (r.47) · ✓ Analiza de duminică (r.63) = cele 5 întrebări din `05`
- ✓ Rubricile: nume exacte (r.104), structura planului (r.83) · ✗ Studio (pct. 9) · ✗ «se potrivesc» (pct. 10)
- ✓ Pasul 0 (r.3, r.124–125) fără conflict cu `CLAUDE.md`, punctele 1–7 · ✓ STUDIO inclus la tipuri
- ✓ Ritm 4/săptămână, tintă (r.83) · ✓ Reels/Stories în plan (r.83, r.146) · ✓ plan pe pauză (r.74)
- ✓ Platit ≠ organic ca regulă (r.16, r.152) · ✗ exemplul din r.81 (pct. 3)
- ✓ Hashtag-uri max 5 și caption TikTok 1–2 propoziții (valorile) · ✗ duplicare și rol (pct. 2)
- ✗ Întrebarea de final «într-un cuvânt» (pct. 1)
- ✗ Dovadă pe tip (pct. 5) · ✗ Funcția/Dovada de încredere (pct. 6) · ✗ «segmentul din audience.md» (pct. 4)
- ✗ Retro (pct. 7) · ✗ Lista de citit (pct. 8) · ✗ «regulile rubricii» (pct. 11) · ✗ «coloana» din log (pct. 12)
- ✓ Fără piloni, procente, Canva, Threads, Story obligatoriu · ✗ adnotări retrase (pct. 13)
- ✓ Nerepetare pe idei, ultimele 7 (r.83, r.92, r.122) · ✓ Aviz hook (r.21) compatibil cu `CLAUDE.md` · ✓ Experiențe propuse (r.150) cu `REGULI-COMUNE.md` §1 · ✓ Postare personală (r.94–97) cu `content_strategy.md` r.15–18 · ✓ Numărul de slide-uri (r.130) trimite la locul unic · ✓ Termeni ai ei (r.126) cu `REGULI-COMUNE.md` §5 · ✓ Imagini: fără prompturi (r.20, r.133)
- Sursă și statut: ✗ pct. 15 (3 reguli fără sursă găsită)
- Pasul 0 (tip → surse) fără conflict intern: ✓ (cu pct. 5, 10)
- Nu am modificat nicio regulă și nu am atins `outputs/` (conținut): ✓ (scris doar în `content_agent/audit/`)
