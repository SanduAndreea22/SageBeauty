# Verificare — carusel „Dau note” (Tested by Deea), 07.10, runda 1, hook V6

Verificator: independent. Sursă verificată: `2026-10-07-dau-note-tested-by-deea.md`. Brief: `outputs/arhiva/briefuri/2026-10-07-dau-note-tested-by-deea.md`. Reguli: `verificare.md` (§1, §2, §3, §4, §5b, §5b-IG), profil, `CLAUDE.md`, `tone_of_voice.md`, `reguli_imagini.md`. Cele 3 poze reale au fost deschise și comparate cu descrierile din prompturi.

## VERDICT: RESPINS (reparații mici, fără BLOCANT)

Fondul e curat: citatele sunt exacte, notele sunt corecte, nu apare nimic despre cum au ajuns produsele la ea, nu sunt prețuri, nu există reel, story sau Threads, caption-ul IG e o singură frază.

## Puncte picate

1. **Hook V6, tip și situație (`verificare.md` §2: „dintr-un tip din `tone_of_voice.md`” și „numește o situație reală a publicului, nu un subiect general”).**
   - Citat: „Trei produse de makeup, notate cu motiv.”, etichetat „Adresare directă / Specific”.
   - „Adresare directă” înseamnă că numești cui îi vorbești (ex.: „Pentru fetele cu ten mixt…”). V6 nu se adresează nimănui.
   - „Specific” înseamnă cifre sau perioade, iar aici apare doar „Trei”.
   - V6 e o etichetă de subiect, fără situație a publicului. Seamănă cu „5 sfaturi pentru ten”, pe care `tone_of_voice.md` o numește slabă.
   - Executantul și directorul admit singuri „fără tensiune”.
   - Rezolvarea e a directorului: fie îl reclasifică onest și acceptă abaterea, fie alege altă variantă. Nu mă pronunț eu pe alegere.
   - Încadrarea în log trebuie corectată oricum. Nu e repetare față de ultimele 2 din log (Detaliu concret, Contraintuitiv).

2. **Prompt slide 4 (Banana), contradicție internă (`reguli_imagini.md` §2B/§2C: „Păstrează EXACT… Schimbă DOAR fundalul”, aceeași suprafață pe 2–4).**
   - Citat: „aceeași poziție culcată în diagonală” împreună cu „fotografiat dintr-un unghi de aproximativ 45°, cu un perete bej-roz pudrat foarte estompat în spate”.
   - Cere să păstreze poziția exactă și, în același timp, să schimbe unghiul camerei.
   - Adaugă și un perete în spate, care nu apare pe slide 2–3. Asta rupe regula „aceeași suprafață” și interdicția „fără alte obiecte”.
   - Poza reală e un flat lay de sus, cu flaconul ușor înclinat, aproape vertical (~15°). Nu e „culcat”.

3. **Prompt slide 2 (PAWPAW), descriere inexactă față de poză (§2B: promptul se scrie din poza încărcată).**
   - Citat: „aceeași poziție în diagonală”.
   - În poză tubul e aproape vertical, înclinat ușor (~10°). Descrierea trebuie să reflecte asta, altfel ChatGPT poate roti tubul.
   - Aceeași reparație la „Compoziția: tubul în diagonală”.

4. **Slide 3, numărătoare greșită (§ cuvinte pe slide).**
   - „Ultima notă: 9,5 →” are 3 cuvinte, nu 4 (3 + 13 + 3 = 19, nu 20).
   - Eroare de formă, nu afectează ținta de 25–30 cuvinte.

5. **Rând Glow Diary, rămas deschis (`CLAUDE.md`: nu se promite ce nu există; brief: „Nu se promite o recenzie care nu există”).**
   - Citat: „Nota completă: Glow Diary (link în bio)”, hard-codat în promptul slide 5.
   - Rândul în sine e aprobat (`preferinte.md` 01.10, acțiunea 6).
   - Dar `produse_incercate.md` spune că recenziile preluate de pe Glow Diary sunt doar cele de skincare. Notele de makeup (Denona, Banana, PAWPAW) vin din slide-urile TikTok din 23.09.
   - Probabil notele acestor 3 produse NU sunt pe site.
   - Trebuie lămurit cu Andreea înainte de generarea imaginii 5. Dacă nu sunt, se aplică varianta din brief: „Toate notele mele: Glow Diary” sau se scoate rândul.
   - Nu e BLOCANT (nu e fapt despre produs, piele sau cifră), dar nu se generează slide 5 înainte.

6. **Evidență, log nesincronizat (`verificare.md` §6).**
   - Rândul din `outputs/log.md` spune „propus V1… alegerea = director”.
   - Alegerea e V6, deci rândul trebuie actualizat: hook V6 și tipul corectat după punctul 1.

## Observații (nu motive de respingere)

- **Retenție (§3, „context, nu obiectiv”).** Întrebarea nu apare pe copertă sau pe slide 2.
  - Brief-ul interzice text suplimentar pe copertă și nu cere întrebarea pe slide 2.
  - Abaterea nu e listată la „Abateri”. Se poate adăuga o linie.
- **Slide 2 și 3.** Ambele sunt flat lay de sus pe aceeași suprafață, cu produsul jos. Diferă doar prin diagonală/vertical și mărire. Compoziția e la limita regulii „nu același tip de două ori la rând”.
- **Slide 3.** Paleta ocupă „două treimi din înălțime, jos” plus text în treimea de sus. Risc de atingere a textului.
- **Alt text 2–4.** Spune „deasupra scrie… citatul ei: [citat complet]”, dar pe imagine citatul e scurtat cu „…”. Brief-ul permite citatul complet în alt text. Doar formularea e inexactă: mai bine „citatul ei, pe imagine scurtat”.
- **Copertă, paletă pusă în picioare pe latura scurtă, sprijinită de un bloc.** Scrisul „NATASHA DENONA” se rotește și se poate deforma. Riscul e asumat de executant (abaterea 5).
- **Poza Denona.** „NATASHA DENONA” e tăiat la margine în poza reală (ultimul A). Promptul cere „exact”. De urmărit la comparația imaginilor (§5).

## Puncte trecute

- **Adevăr.**
  - Notele 10, 10, 9,5 corespund cu `produse_incercate.md`.
  - Cele 3 citate sunt cuvânt cu cuvânt, cu „…” doar la omisiuni.
  - Nu există „recumpăr”, „cel mai bun”, preț, comparație, efecte noi sau „makeup artist”.
  - Nu apar cumpărat, primit, BelleBox sau PR.
  - Banana nu e numită concealer.
  - Tubul PAWPAW nu e numit roz sau somon în text. „PINK” apare doar în numele de pe tub.
- **Poze reale vs descrieri.**
  - Denona: 5 nuanțe în ordine corectă (auriu sclipici, muștar mat, șampanie sclipici, bronz sclipici, mov-maro mat).
  - Banana: sticlă mată crem-bej, capac argintiu, texte corecte.
  - PAWPAW: corai-portocaliu, bandă neagră, „fragrance free and vegan”.
- **Hook.** V6 are 7 cuvinte și o singură propoziție, identic pe copertă, în titlul TikTok și în alt text 1. Sunt 6 variante. „Tested by Deea” e sigiliu mic. Coperta nu are alt text.
- **Fir și retenție.**
  - Cuvântul „notă/note” apare peste tot.
  - Slide 2 dă o notă 10 cu motiv, plus un swipe adevărat („Încă o notă de 10 →”, slide 3 = 10/10).
  - Re-hook-ul „Ultima notă: 9,5 →” e adevărat.
  - Slide 4 duce la întrebare.
  - Test copertă + slide 5: se înțelege.
  - Scutirile de structură (5 slide-uri, fără split, fără rezumat) vin din brief și sunt declarate.
- **Haine.** Tricoul jerseu gri-albăstrui e nou ca articol plus culoare și e adăugat în registru. Fundalul e nou.
- **Prompturi.** Au „o singură imagine, nu colaj”, 4:5, realism, bloc de fidelitate a feței pe 1 și 5, interdicția de coduri sau texte inventate pe ambalaj, text ≤ 1/3, diacritice cu virguliță, conversație nouă pe imagine, fără Canva și fără poză reală ca rezervă. Metoda A pe copertă și B pe 2–4.
- **Caption IG.** O frază, 5 hashtag-uri, fără emoji, cuvinte-cheie reale („makeup”, „note”, „Tested by Deea”), fără listă de produse.
- **TikTok.** Titlu = hook, caption 2 propoziții (a doua e întrebarea), 5 hashtag-uri, „Dreams” – Fleetwood Mac `[DE APROBAT]` (melodie reală, absentă din lista folosită, alternativă sunet original), fără comentariu fixat.
- **IG creștere.** Alt text pe toate 5 imaginile, fără „ilustrație AI”. Fraza de trimitere e propusă separat și recomandată omisă, corect.
- **Platforme.** Fără reel, story sau Threads.
- **Verificare după postare.** Amintirea e prezentă.

## Fraze la persoana I / afirmații despre Andreea

| Frază | Sursă |
|---|---|
| „Preferatul meu! Hidratează extraordinar, lasă buzele moi și catifelate… Îl folosesc zilnic și chiar face diferența.” | `produse_incercate.md`, rând Dr. PAWPAW (verbatim, cu omisiune marcată) |
| „Una dintre paletele mele preferate! Pigmentare excelentă, culori superbe, se blenduiește foarte ușor…” | rând Natasha Denona (verbatim) |
| „Un produs excelent! Luminează sub ochi, are o textură foarte cremoasă și se aplică ușor. Îmi place mult efectul natural…” | rând Rodial Banana (verbatim) |
| Notele 10 / 10 / 9,5 | aceleași rânduri |
| „Trusa mea”, „nota și motivul meu” (caption TikTok) | brief („produse din trusa ei”) și citatele; formularea propusă = `[DE APROBAT]` |
| „Seria Tested by Deea” (sigiliu) | numele aprobat 04.10; **sigiliul pe copertă = [DE APROBAT]** |

Formulări noi fără sursă în `knowledge/`, toate marcate `[DE APROBAT]` în livrabil:
- hook V6 (ales de director), plus celelalte variante;
- „Care dintre cele 3 ți-ar plăcea să îl încerci?”;
- swipe-urile „Încă o notă de 10 →”, „Ultima notă: 9,5 →”, „O întrebare pentru tine →”;
- caption IG și caption TikTok;
- melodia;
- fraza de trimitere (recomandată omisă).

Rândul „Nota completă: Glow Diary (link în bio)” = aprobat 01.10, dar `[DE CONFIRMAT]` că notele există pe site (punctul 5).

Nicio frază la persoana I nemarcată și fără sursă.

## BLOCANT
Niciunul. Nu există conflict de reguli și nici fapt lipsă despre produs, piele sau cifre.

## Pas următor
Executantul repară punctele 2, 3, 4 și 6, iar directorul decide la punctul 1. Andreea confirmă punctul 5 înainte de generarea slide-ului 5. Apoi re-verificare, corector-logică și verificator-fapte.
