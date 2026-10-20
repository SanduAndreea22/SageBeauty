# Verificare evaluator-romana — „Fondul care mi-a ieșit portocaliu” (16.10)

Fișiere citite integral: `.claude/agents/evaluator-romana.md`, `content_agent/GRESELI-CARE-NU-SE-REPETA.md`, `content_agent/context/limba_romana_beauty.md` (inclusiv „Verificarea ca editor nativ” și „Exemple concrete de raționament”). Din fișierul de conținut: doar „Texte pe imagini”, „Instagram”, „TikTok”, „Alt text”. Fără Fișa de surse, argument, tabele sau note (test orb). Pasul 0 nu se verifică în această etapă.

## PARTEA A — texte pe poze (editor nativ)

**Slide 1 (copertă):** „Fondul care mi-a ieșit portocaliu.” — firesc. Nimic de schimbat.

**Slide 2**
- „Era Clinique Even Better Refresh, nuanța CN 74 Beige.” → **„Era fondul Clinique Even Better Refresh, nuanța CN 74 Beige.”** Motiv: construcție eliptică, nu spune că „era” un fond de ten.
- „nu avea nicio legătură cu tenul meu” → **„nu semăna deloc cu tenul meu”**. Motiv: „nu avea nicio legătură cu” e calc/formulă rigidă, spontan se spune „nu semăna deloc”.
- „Pe pielea mea a ieșit portocaliu” — firesc.

**Slide 3**
- „Ce spune descrierea.” (dacă apare ca etichetă pe imagine) → **„Descrierea nuanței.”** sau eticheta se scoate; „descrierea” nu are încă un antecedent. Motiv: titlu de formular, construcție eliptică.
- „adică o nuanță de adâncime medie, cu subton rece-neutru” → **„adică o nuanță medie, cu subton rece spre neutru”**. Motiv: „de adâncime” e calc din engleză („depth”), nu se spune așa în română.
- „Poate n-a fost vorba de „cald” sau „rece”, ci de cât de închisă era nuanța.” → **„Poate nu subtonul (cald sau rece) a fost problema, ci cât de închisă era nuanța.”** Motiv: „cald/rece” fără „subton” nu se înțelege pentru cititoarea care nu știe contextul (cald/rece ce? tenul? fondul?). În propoziția de dinainte apare „subton rece-neutru”, deci legătura devine explicită.

**Slide 4**
- „nuanța 2 Fair Warm” + „la una Fair” → **„nuanța 2 Fair Warm (deschisă, cu subton cald)”** și **„De la o nuanță medie am trecut la una deschisă.”** Motiv: „Fair” rămâne neexplicat și „a trece la una Fair” e engleză nesocotită în frază românească; „Fair Warm” arată ca „cald” contra „rece” de la slide 3 fără nicio legătură. Traducerea numelui nu adaugă nimic despre ea.
- „Acum îmi merge.” → **„Acum mi se potrivește.”** Motiv: „îmi merge” (despre un produs) e ambiguu, calc din „it works for me”; ghidul recomandă „se potrivește”.

**Slide 5:** „Ce fond ți-a ieșit ție portocaliu?” — firesc.

## PARTEA B — caption IG, TikTok, alt text (test orb)

Parafraza mea: un fond Clinique a ieșit portocaliu pe pielea ei, apoi a trecut la un fond Rare Beauty care se potrivește. O întreabă pe cititoare ce fond i-a ieșit portocaliu.

**Caption IG**
- „Fondul Clinique Even Better Refresh CN 74 Beige mi-a ieșit portocaliu pe piele, iar după el am trecut la Rare Beauty 2 Fair Warm, care îmi merge 🤍” — **DUBIOASĂ** („Rare Beauty” fără „fondul”; „îmi merge”). Alternativă: „…iar după el am trecut la fondul Rare Beauty 2 Fair Warm, care mi se potrivește 🤍”.

**TikTok**
- Titlu „Fondul care mi-a ieșit portocaliu 🧡” — **NATURALĂ**.
- „Clinique CN 74 Beige mi-a ieșit portocaliu pe piele, iar Rare Beauty 2 Fair Warm îmi merge.” — **DUBIOASĂ** (mărci fără „fondul”; „îmi merge”). Alternativă: „Fondul Clinique CN 74 Beige mi-a ieșit portocaliu pe piele, iar Rare Beauty 2 Fair Warm mi se potrivește.”
- „Ție ce fond ți-a ieșit portocaliu?” — **NATURALĂ**.
- Linia „Sunet” — nota de lucru, nu text de public; nu evaluată.

**Alt text**
1. **NATURALĂ** (doar punctuația `.”.` la final e dublă; formă, nu fluență).
2. **NATURALĂ**.
3. **NATURALĂ** („poate problema a fost” e ușor oral, dar acceptabilă în alt text).
4. „…și că acum îi merge.” — **DUBIOASĂ**. Alternativă: „…și că acum i se potrivește.”
5. **NATURALĂ**.

## Verdict: **DE REPARAT**

Rescrieri (Partea A): slide 2 (2), slide 3 (3, dintre care una condiționată de etichetă), slide 4 (2). Partea B: „îmi merge” → „mi se potrivește” + „fondul” înaintea mărcii, în caption IG, TikTok și alt text 4.

## Reguli verificate
- ✓ Citire integrală a celor 3 fișiere (A12)
- ✓ Test orb respectat (fără Fișa de surse, note, knowledge)
- ✓ Rescriere doar la textele de pe poze (Partea A); la caption/TikTok/alt text doar test orb, fără rescriere obligatorie
- ✓ Sens păstrat; nimic adăugat despre ea (traducerea „Fair”→„deschisă” e a numelui nuanței, nu o experiență)
- ✓ Ce era firesc nu s-a schimbat
- ✓ Fără `[CITAT SITE]` în textele primite; „medium, cool-neutral” e între ghilimele ca citat de magazin, păstrat
- ✓ Fișierul de conținut nemodificat; fără git
- Pasul 0 (Fișa de surse): neverificat, aparține etapei 2
- Nu există conflict de reguli
