# Paznic-reguli: „Fondul care mi-a ieșit portocaliu” (carusel Vi 16.10, Experiment 1)

## VERDICT: RESPECTAT (o singură trecere). Fără ✗, fără BLOCANT, fără CONFLICT REGULI.

## Fișiere citite integral
`.claude/agents/paznic-reguli.md`, `GRESELI-CARE-NU-SE-REPETA.md`, `CLAUDE.md`, `verificare.md`, `orchestrator.md`, `outputs/carusele/2026-10-16-fondul-portocaliu.md`, rapoartele `.director.md`, `.evaluator-romana.REVERIFICARE.md`, `.corector-logica.md` (prima trecere + reverificare), `context/tone_of_voice.md`, `context/hashtaguri.md`, `context/haine_folosite.md`, `context/reguli_imagini.md`, `knowledge/produse_incercate.md` (l. 244–283), `outputs/log.md` (l. 20–39), `context/plan_continut.md` (doar rândurile Vi 16.10/măsurări, prin grep). Nu am citit: `.evaluator-romana.md` (prima trecere; contează reverificarea), `limba_romana_beauty.md` (fluența e la evaluator), restul `knowledge/`. Pentru ce se aplică la această verificare, e completă.

## GRESELI-CARE-NU-SE-REPETA.md
1. Logică pentru un om: ✓ (fir: greșeala → descrierea magazinului → „poate” cât de închisă → ce am luat → întrebare; „Așa că” din slide 3 decurge din „deci nu cald”).
2. Prietenă care povestește: ✓
3. Regulă aplicată mecanic: ✓ (caption cu două produse: vezi mai jos, nu e listă)
4. Recitit frază cu frază: ✓ (director + evaluator + corector + eu)
5. Fără întrebări de fapt către Andreea: ✓ (nici în fișier, nici în mesaj)
6. Experiențe doar EXPERIENȚĂ, fără fapte/cifre/prețuri inventate: ✓ („portocaliu”, „nicio legătură cu tenul” = l. 248; „îl folosesc și acum”, „îmi merge” = l. 252/254; „medium, cool-neutral” = l. 249, scris „un magazin online descrie”)
7. Fără prețuri pe imagini: ✓ (niciun preț în texte/prompturi)
8. O singură trecere: ✓ (evaluator + o reverificare, corector + o reverificare)
9. Nu porni agenți degeaba: ✓
10. Fără „Urmează…”: ✓
11. Flux simplu: ✓ (6 hook-uri, director a ales V1; evaluator, corector, paznic)
12. Paznic înainte de Andreea, inclusiv mesajul: ✓ (mesajul verificat mai jos)
13. Română naturală: ✓ (evaluator: texte de pe poze FIREȘTI)
14. Etapă de fluență separată: ✓
15. Sens și context păstrate: ✓
16. Dezvolți, nu copiezi (3 limite): ✓ („poate” păstrează ipoteza ca ipoteză, l. 254 „ipoteza, nu certitudine”; niciun motiv de cumpărare/experiență nouă; subtonul ei nu e afirmat)
17. Fișa de surse: ✓ TIP EXPERIENȚĂ, surse cu rol (nota ei = sursa principală; descrierea magazinului = singurul fapt extern, marcat), surse excluse listate (preț/notă/cât a folosit Clinique, YSL/MUP/Estée, subton, „fond cald”). Nu se combină surse fără rol.

## CLAUDE.md / verificare.md (punctele aplicabile)
- §0 Fișa de surse: ✓
- Hook: o propoziție, din tabelul de tipuri (Detaliu concret, faptul „portocaliu” e confirmat în `produse_incercate.md`), diferit de ultimele 2 (Glow Diary 15.10 = Confesiv; primer 13/14.10 = educațional): ✓; hook și slide 5 promit același lucru: ✓
- O singură acțiune (răspunde la întrebare): ✓; întrebarea doar pe slide 5 (și în TikTok, unde intră în cele 2 propoziții): ✓
- Haine: bluza verde-mentă pastel nu apare în registru înainte; e trecută pe 16.10 în `haine_folosite.md`; verde smarald 13.10 și verde-salvie 28.09 sunt alte culori: ✓
- Ideea nu repetă o postare recentă: ✓ („Prea scump” = obiecția de preț; aici = greșeala de nuanță; „Cum alegi nuanța” 24.09 e alt unghi, codurile excluse)
- Caption IG: o frază, 5 hashtag-uri, 1 emoji: ✓. Hashtag-urile nu sunt din seturile `hashtaguri.md`, dar acelea sunt „alegeri de pornire”, nu obligație: ✓
- **Conflict real între §2 „fără liste de produse/nuanțe în caption” și §5b-IG „cuvinte-cheie, la EXPERIENȚĂ și produsele ei”? NU.** Caption-ul e o singură frază narativă cu două nume de produs (povestea: cu Clinique mi-a ieșit portocaliu, apoi Rare Beauty), nu o enumerare; ambele reguli se respectă simultan. Nu se anunță conflict. (Notă: aceleași nume + coduri apar oricum pe slide-uri și în alt text; dacă Andreea vrea caption fără coduri, e simplificare, nu cerință.)
- TikTok: titlu = hook scurt cu 1 emoji; caption 2 propoziții cu întrebarea înăuntru; 4 hashtag-uri; melodie propusă marcată `[DE APROBAT]`; **fără comentariu fixat**: ✓. „Banana Pancakes” – Jack Johnson: căutat în tot `content_agent` (log, carusele, arhivă, briefuri): apare doar în acest fișier. Folosite până acum: Golden, Sunday Best, Siempre me quedará, Put Your Records On, Good Days, Dreams, Pink + White, Golden Hour (primer), Sunday Morning (Glow Diary 15.10). Nefolosită: ✓
- Alt text pe toate 5: ✓. Dovadă reverificare evaluator: cele două retușuri sunt aplicate (caption TikTok cu „fondul Rare Beauty…”; alt text 2 refăcut: „…a ieșit portocaliu pe pielea ei, o culoare care nu semăna deloc cu tenul ei”, fără virgula ruptă). Alt text 2 are formularea oricum sănătoasă; evaluatorul nu a mai recitit această variantă exactă (cosmetic, nu defect).
- „Fond cald” despre Clinique: nu apare ✓ („deci nu cald” e o concluzie din descrierea magazinului). Subtonul ei: nu e afirmat ✓.
- Fără „ilustrație AI” / fără Canva / fără Threads-Story: ✓
- Prompturi: „o singură imagine, nu colaj”, 4:5, realism, „nu schimba trăsăturile” cu fața (1 și 5), diacritice cu virgulă, interdicție text/cod/mărci, aceeași suprafață și lumină pe 2–4: ✓
- Imagini 2–4 generice fără mărci (EXPERIENȚĂ; `verificare.md` §4 „niciun produs cosmetic generic fără brand; lipsește unul → alt unghi”): ✓ ca „alt unghi”: sunt dungi de textură, fără ambalaj. Notă (nu defect): pentru Rare Beauty există poză reală a fondului în repo (`knowledge/poze/glow/2026-09-30-glow-produse-01.jpg`, sticla mare din stânga), dar nu pentru Clinique, iar fișierul declară alegerea; regula nu o cere.
- Sens: imaginea 2 și 3 nu se mai contrazic (aceeași dungă, fără portocaliu); nimic folosit înainte să fie prezentat; fără afirmații fără legătură cu produsul: ✓. Observație minoră: promptul 2 spune „aceeași dungă ca în imaginea 3”, dar fiecare imagine e conversație nouă, deci ChatGPT nu o vede; nu strică (culoarea e descrisă oricum), nu o raportez ca defect.
- Fișiere: un singur fișier de conținut actual; rapoartele în `_verificari/`: ✓

## Mesajul către Andreea
- Întrebări de fapt: niciuna ✓. Cere doar generarea (imaginile 1 și 5, conversații noi, cu poza de referință), și precizează că 2–4 sunt generice ✓.
- Scurt, fără istoricul verdictelor, cu memento-ul „verifică dacă descrierea a apărut pe fiecare platformă” ✓ (orchestrator.md §7).
- Nu pretinde verificări nefăcute; „gata” se trimite DUPĂ acest verdict ✓.
- Melodia e prezentată ca propunere ✓.
- Sugestie (nu defect): `CLAUDE.md` („Citirea orchestratorului”) cere ca constatările lui de la citire să intre „pe scurt” în mesaj; mesajul propus nu are niciuna. Dacă le are, o frază e suficientă (ex. ce a constatat la citire: firul se leagă, hook și final promit același lucru).

## Conflicte de reguli
Niciunul. Niciun BLOCANT.
