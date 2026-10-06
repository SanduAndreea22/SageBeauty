# Audit de integritate înainte de prima postare pe arhitectura A–H (2026-10-06)

> **Doar citire.** Nu s-a modificat, șters, mutat sau rescris niciun fișier și niciun agent; nu s-a creat nicio regulă nouă (singurul fișier nou este acest raport). Ierarhia folosită: cea din `content_agent/CLAUDE.md` (1 Andreea acum · 2 `ai_system_manager.md` · 3 `reguli_imagini.md` · 4 profilul aprobat · 5 `CLAUDE.md` · 6 `preferinte.md`). „Cea mai nouă regulă” nu a fost tratată ca avantaj. Regulile care nu contrazic nimic aprobat nu sunt marcate.
>
> **Cum s-a făcut:** 3 treceri de citire (context/brand/strategie/vizual; reguli/proces/preferințe; agenți + șabloane), făcute de agentul G pe fișe, plus raportul G de pregătire. Numerele de rând vin din aceste treceri; am re-verificat eu prin grep doar citările esențiale (rutarea la director, fraza „nu contează că inventezi”, `verificare.md` L129–131, „una e personală” / „nu două personale la rând”) — ele se confirmă.
>
> **Ce NU s-a citit integral (deci nu pot declara verificarea completă):** fișele din `arhiva/agenti-vechi/` (doar front-matter), `knowledge/curs/*`, `2026-09-29-plan-crestere-instagram.md`, conținutul din `outputs/postari|reels|carusele` (lăsat deoparte la cererea ta), `preferinte.md` L1–182 în trecerea 3 (a fost citit integral în trecerea 2). Trecerea 3 a citit doar prin grep: `verificare.md`, `tone_of_voice.md`, `content_strategy.md`, `reguli_imagini.md`, `brand.md`, `plan_continut.md`, `unelte.md` (acestea au fost însă citite integral în trecerile 1–2).

---

# 1. FAPTE

## 1.1 Punctele tale (rezultat; numerotare proprie, nu cea din cerere)

| # | Punct | Rezultat |
|---|---|---|
| 1 | Skincare prioritate | Nicio fișă activă nu o pune primul (B, C corecte). **Rămân exemple/tipare skincare-first** în șabloane: `prompts/README.md` L1–3 (ser vitamina C), `instagram_carousel_prompt.md` L28–29, L137–140, `instagram_post_prompt.md` L88–91 („ten gras”); `content_strategy.md` L255 („categoriile *(liber)*” = sfat/mit). `audience.md` L24 „skincare și makeup” (ordine). |
| 2 | Personal 1 din 4–5 | **Încă prezent ca regulă fermă:** `content_strategy.md` L38 („una e personală”), L42 („nu două personale la rând”), L44; `brand.md` L26–27; `plan_continut.md` L35, L55 (80/20 rigid, fără „orientativ”); `preferinte.md` L50, L153 („măcar 1 pe săptămână”), L198. Profilul §1 și strategia §2 spun „orientativă”. |
| 3 | Număr fix de emoji | **Nicio regulă cu număr fix.** Toate spun „maxim 2–3” = plafon (corect cu „Da păstrăm limita”). Singura contradicție: tabelul §10 din profil (L67: „emoji natural, fără număr fix”) vs. §6/§11 (plafon) — în același fișier aprobat. |
| 4 | Fotografii reale cu ea | **Nicio fișă și niciun șablon nu le cere.** Fotografii reale de produse/lucruri apar ca imagine finală în `plan_continut.md` L63, L102, `content_strategy.md` L36, L247 și `preferinte.md` L31, L94, L110 — vezi 2.3. |
| 5 | Paletă fixă | **Încă tratată ca fixă/obligatorie:** `brand.md` L19, `identitate_vizuala.md` L5–8, L15 („obligatorii”), L41–48 (text alb/maro-roșcat, accent terracotta, tipografie „aceeași pe tot setul”), `instagram_carousel_prompt.md` L20–21, L87–89, `instagram_post_prompt.md` L24, `haine_folosite.md` L26 („paleta Vară Soft” ca fapt; `plan_continut.md` L40 o numește estimare AI). `identitate_vizuala.md` L39 și profilul §7 spun „direcție”. |
| 6 | 4–5 ca obligație | Corect în fișele active și în `content_strategy.md` L30, `brand.md` L31 („țintă”). **Rămân urme de obligație:** `director_marketing.md` L70 (4–5 „fix”), `content_strategy.md` L220–224 și L258 (structura de 5 roluri/săptămână), `preferinte.md` L71–72 („singura zi liberă = sâmbătă”, nu mai spune „joi liber”). |
| 7 | Reels/Stories automat | Fișele active: doar la cererea ta (corect). **Șabloanele propun automat:** „Pasul următor … Stories” în `instagram_photo_prompt.md` L141–142, `instagram_reels_prompt.md` L99–101, `instagram_stories_prompt.md` L121–123; `instagram_stories_prompt.md` L83–84 invocă „3–4 Stories/săptămână” dintr-o sursă care nu mai există (`content_strategy.md` L32: fără Story). `content_strategy.md` L25–28 („nu se sugerează niciodată”) e mai rigid decât profilul §8. |
| 8 | Publicare automată | **Nicio fișă/șablon/regulă nu o cere sau o permite.** Rămâne: `unelte.md` L16 atribuie „git (push pe main)” unui „agent”; `instagram_reels_prompt.md` L70–86 descrie generare ElevenLabs prin Chrome (integrare, deși orice integrare = propunere separată); `content_agent/CLAUDE.md` Roadmap L7 listează „publicare directă pe Instagram” ca viitor (neactivat). |
| 9 | Ipoteze ca fapte | Prezente: `content_strategy.md` L7–9, L23 („nu e interesată de beauty” ca fapt), L24 („Reels primesc mult mai mult reach”, fără sursă), L26–27 (motiv personal atribuit fără sursă), L92, L128–129 (concluzie dintr-o postare; strategia cere ≥2 repetări); `audience.md` L24, L28–37 (nemarcate [H]); `preferinte.md` L44 (cifră „4–11×” invalidată la L166, nemarcată), L59, L171 (concluzie dintr-un singur test); `tone_of_voice.md` L55 („Tenul gras nu duce lipsă de sebum…” = afirmație universală). **Eroare proprie:** în rapoartele mele (audit zonele 1–2 și draftul strategiei §1) intervalul de retenție e „27–43%”, corect „19–43%”; **necorectat încă** (așteaptă decizia ta). |
| 10 | Experiențe/date inventate | `content_agent/CLAUDE.md` L49–51, `verificare.md` L18, L25–27, `tone_of_voice.md` L25 și `preferinte.md` L36 permit fraze personale propuse de agent, marcate `[DE APROBAT]` („nu contează că inventezi dacă eu aprob”, 23.09). `ai_system_manager.md` §10 (L183–188) și Partea II-D (L290–291) și profilul §9/§12 spun că agenții nu inventează experiențe/opinii. Șabloanele mai permit „cunoștințe general acceptate” fără sursă (`instagram_carousel_prompt.md` L106, `instagram_stories_prompt.md` L80). Două convenții de marcaj coexistă: `[PAREREA MEA]` (carusel L108, postare L65, `tone_of_voice.md` L25) vs `[DE APROBAT]`. |
| 11 | Cele 3 porți | Nicio regulă nu le anulează explicit, dar **două rute le ocolesc în practică:** (a) `/CLAUDE.md` L17–22 și `content_agent/CLAUDE.md` L16–37 rutează direct pe șabloane / director fără B → poarta 1 → C; (b) `verificare.md` L129–131 („când se schimbă o regulă … repară-le”) = reparare autonomă a conținutului deja aprobat, nemarcată ca retrasă. |
| 12 | Arhitectura A–H | Aprobată și descrisă corect în `content_agent/CLAUDE.md` L101, `ai_system_manager.md`, fișele. **Coexistă cu fluxul vechi** în același fișier (L16–37, L74–76, L132 vs. L91, L101) și în alte fișiere (vezi 1.3). |
| 13 | Agenți care schimbă structura fără aprobare | Fișele active (A, G etc.) interzic. Riscuri: `director_marketing.md` L74 („salvezi planul ca draft” în `plan_continut.md`) dacă ar fi reactivat; `verificare.md` L129–131 (reparare autonomă); `unelte.md` L16 (push de „agent”); `ai-system-manager.md` L25 (commit/push) — fără clarificare dacă aprobarea unei schimbări acoperă și `git push`. |
| 14 | 3–5 h vs. durata totală | **Nicio confuzie găsită.** `preferinte.md` L191–192 și draftul de arhitectură L11 definesc corect (3–5 h = timpul tău cu sistemul, inclusiv ChatGPT). Fără clarificare: `preferinte.md` L190, `plan_continut.md` L14 (nu pomenește generarea imaginilor), `identitate_vizuala.md` L53–54 („nu fac eu nimic”), strategia §4 L38 („nu cunosc câte ore”), fișele A L62 și C L11. Nicio fișă nu spune ce include cele 3–5 h. |
| 15 | Alte contradicții | Vezi 1.2–1.5 și secțiunile 2–3. |

## 1.2 Agenții activi (ce citesc / ce e potențial depășit / riscul unui output pe regulă veche)

- **A `ai-system-manager`** — citește CLAUDE.md, spec, profil, preferințe, reguli_imagini, verificare, log, plan, fișe. Nimic depășit în fișă. Risc mic: poate fi dus la `director_marketing.md` doar prin rutarea CLAUDE.md. Promite git/apeluri de agenți deși fișa nu are Bash/Agent (inert ca subagent; le face sesiunea principală).
- **B `research`** — citește profil, strategie, log. Fără probleme găsite. Risc foarte mic.
- **C `strategie-editorial`** — citește profil, strategie, `plan_continut.md`, log, rapoarte. Depășit prin `plan_continut.md`/`content_strategy.md` (piloni vechi, 4–5 „fix”, 80/20, `agent-carusel`/director). Risc mediu: alege hook-ul după `tone_of_voice.md` (~8–10 cuvinte) în loc de E1 (6–7); brieful nu are câmpurile pe care șabloanele de postare le cer din brief.
- **D `creare-continut`** — citește brief, profil, `tone_of_voice.md`, produse, `despre_mine`, log, preferințe + șabloanele photo/carusel/postare. **Risc mare:** șabloanele îi cer „Imagine: [prompt complet]” (carusel L118–124, postare L57 „nu livra doar caption-ul”, photo L119–124) deși fișa îi interzice promptul; poate lăsa `[PAREREA MEA]` în loc de `[DE APROBAT]`; șabloanele livrează un singur hook (postare L73), fără cele ≥5 variante.
- **E `continut-vizual`** — citește brief, conținut, `reguli_imagini.md`, `identitate_vizuala.md`, poze, produse, haine. Nu citește profilul, strategia și **niciun șablon** → nu primește regulile de prompt care există doar în șabloane (4K, 4:5, „o singură imagine, nu colaj”, pori vizibili: photo L69–90, carusel L85–102). Citește `identitate_vizuala.md` care are și „direcție” (L39) și „obligatorii” (L15, L41–48). Risc mediu.
- **F `qa-text`** — citește `verificare.md`, profil, `tone_of_voice.md`, `content_strategy.md`, preferințe, produse, `despre_mine`, `analiza_ten`. **Nu are `reguli_imagini.md` în lista de citire** deși verifică prompturile de imagine după el; poate respinge „două personale la rând” ca regulă (din `content_strategy.md`). Trimite raportul curat „coordonator → Andreea” fără avizul lui C (G readiness). Risc mic–mediu.
- **`verificator-imagini`** — citește `reguli_imagini.md` §2, 3, 5. Fără conflicte. Risc foarte mic.
- **G `auditor-reguli`** — nu are voie să citească `outputs/`, deci nu poate compara cu strategia aprobată (stă în `outputs/rapoarte/`). Momentul rulării e descris diferit: „după” (flux-draft L35, CLAUDE.md L100) vs „înainte” (CLAUDE.md L101, spec G).
- **H `analiza-crestere`** — fără reguli vechi. „log de performanță” (L13) ambiguu față de `outputs/log.md`. Grila „unde se pierde urmăritorul” din director nu a trecut la H/C.
- **`strategie-editorial` (C) cere `.imagini.md` la aviz**, dar acel fișier apare abia după poarta 2 (G readiness).

## 1.3 Rutare și agenți retrași
- `/CLAUDE.md` L17 și `content_agent/CLAUDE.md` L16–18, L132: „raport / plan nou / brief → `director_marketing.md`”; rutare automată pe „Agent 1–5” (L18–22 / L20–37). Același `content_agent/CLAUDE.md` spune la L91 și L101 că directorul și agenții vechi sunt retrași.
- `prompts/director_marketing.md` nu are nicio notă că e retras și conține reguli vechi: ritm 4–5 „fix” (L70), piloni Educație/Culise/Dovadă/Valori (L3–6, L53–54), aviz pe `.review/.logica/.fapte` (L21), „cel puțin un item «dau note»” ca regulă fixă.
- Mențiuni active ale agenților retrași: `brand.md` L25–28, L33; `content_strategy.md` L36, L40, L42, L174, L197, L217, L231; `tone_of_voice.md` L73 (directorul alege hook-ul; L3 „3 tipuri”); `plan_continut.md` L55, L91, L92, L221–222, L233–234, L251 (~19 apariții); `content_agent/CLAUDE.md` L99–100 (`verificator-fapte` listat ca „agent nou”; „citirea orchestratorului” lângă blocul retras, reluată activ în `verificare.md` L116).
- `flux-de-lucru-draft.md` (aprobat) păstrează în tabel rolurile vechi „Strategie & Analiză / Conținut / QA Text” (L24–35); doar L37 e actualizat. Pasul 4 spune că „Creare” produce prompturi de imagine (D), în loc de E.
- Fișele active nu trimit la agenții retrași.

## 1.4 Prompt de imagine, ideea, hook, formate (șabloane și fișiere de proces)
- **Cine scrie promptul de imagine:** `preferinte.md` L199 și fișele D/E = E; corpul șabloanelor photo/carusel/postare (și Stories L61–66, fără nota E) cere prompt de la executant; tabelul din `content_agent/CLAUDE.md` L24–27 și `flux-de-lucru-draft.md` L27 (pasul 4) la fel.
- **Cine compară imaginile cu poza reală:** `reguli_imagini.md` §5, `unelte.md` L22, `verificare.md` L135 = „orchestratorul”; `content_agent/CLAUDE.md` L100, `verificare.md` L122, flux pasul 7 = `verificator-imagini`.
- **Ideea:** poarta 1 (flux pasul 2, `research.md` L12, CLAUDE.md L102) vs. „ia următorul item din plan” (`content_agent/CLAUDE.md` L45–48) vs. „alege altă categorie” (L53–54, postare L65, reels L45) vs. subsolurile „dacă lipsește, alege-o singur” (photo L144, carusel L170, postare L113, reels L103) — contradictorii și în interiorul aceluiași șablon (corp: „nu alegi liber, întreab-o”).
- **Hook:** E1 (strategie §5) = titlu 6–7 cuvinte; `instagram_photo_prompt.md` L10 și `tone_of_voice.md` L79 = ~8–10. Trei liste diferite de criterii de alegere a hook-ului (`tone_of_voice.md` L73–74 spune încă „directorul alege”).
- **Format:** caruselul 6–10 slide-uri (`content_agent/CLAUDE.md` L27, carusel L38) vs. strategie §3 4–7; caption reel „3–5 propoziții” (reels L64) — decizia 06.10 acoperă doar carusel și postare; postarea cere întrebare separată + frază obligatorie de trimitere (`verificare.md` L40 vs. L102 „nu mai e obligatorie”); `verificare.md` L68 cere „greșit vs corect” la orice carusel; `instagram_carousel_prompt.md` L43–44 („înainte/după” sau „greșit/corect”) poate produce înainte/după fals cu imagini AI (profil §9; `instagram_photo_prompt.md` L12 îl restrânge).
- `instagram_photo_prompt.md` L100 („piele impecabilă”) contrazice L86–90 din același fișier. `instagram_stories_prompt.md` L11–15 contrazice L70–72.
- **Piloni:** `verificare.md` L43–49 și `preferinte.md` L117–119 folosesc cei 4 piloni vechi; strategia are A–E; maparea nu e în `verificare.md`.
- **Fotografii/imagini:** `reguli_imagini.md` L10–11 „Andreea nu face poze noi” vs. `verificare.md` L83–84 și `preferinte.md` L72 (cere pozele produselor) vs. L86; nu e definit ce se face pentru un produs fără poză în `knowledge/poze/`.
- **Ordinea de prioritate:** definită în `content_agent/CLAUDE.md` L41; `preferinte.md` L195 o dă fără profil, L200 cu profil. Nu acoperă `verificare.md`, `unelte.md`, `tone_of_voice.md`, `content_strategy.md` (în afară de profil > ele), `identitate_vizuala.md`, `plan_continut.md`, nici strategia 06.10.

## 1.5 Statut învechit / nemarcat
- **`preferinte.md`** nu are coloană de statut; intrări nemarcate ca înlocuite de decizii ulterioare: L31 (mix poze reale + AI), L40 (share Story obligatoriu), L42 (Threads), L44, L47–48, L50, L59, L60 (comentariu fixat), L71–72, L92 și L51–52 (director/agent-postare/verificator/corector), L94, L110, L117–119, L122/L161 (bio „fără sponsorizări” vs. L189 „fără colaborări plătite”), L172 (public fără Moldova vs. profil), L196 vs. L202 (testul paralel „valabil” vs. „închis”), L11 (prompt „complet” vs. `reguli_imagini.md` „scurt”).
- **`plan_continut.md`:** L29, L96, L114–115 (comentariu fixat; anulat doar pentru GoodieBox la L111); L52 (S1 „de făcut” deși publicat 30.09, L236), L53–55, L83 (planul „de aprobat” deși L22 spune APROBAT), L89 vs. L148 vs. L249 (două itemi pe Luni 05.10), L77–79 (capturi 48h pentru date trecute); E1 07.10 apare doar în L13/L15, nu ca item în tabele. Regula „ia primul item de făcut” ar alege deci S1, deja publicat. Calendarul de postări neimplementat nu mai e valabil (decizia ta), dar nu e marcat în fișier.
- **`outputs/log.md`:** GoodieBox 06.10 încă draft; rând „2026-10-08 (planificat Jo)” încă prezent. Sephora 05.10 e marcat publicat.
- **`content_strategy.md`** L150–151 (BelleBox „neaprobată”) vs. `plan_continut.md` L179 („ANULATĂ”).
- **`profil` (fișier-sursă aprobat):** L67 (emoji) vs. L3/L41/L62/L73; §12 (L79–80) „propuse, neactivate” deși fișierul e aprobat.
- **Intrări „aprobate în bloc” înainte de procesul din 06.10** („fă reguli din toate”, 30.09): `content_strategy.md` L168, L174, L180, L183, L217, L220, L225, L232, L241; `tone_of_voice.md` L72, L74, L75, L77 — rămân active cu acest statut.
- **Fără responsabil:** nimeni nu deține `outputs/log.md` și marcarea itemilor „făcut”; convențiile de nume `.vizual/.qa/.hook-ales/.aviz/.imagini` sunt definite doar în fișe.

## 1.6 Verificat și curat (fără problemă găsită)
Plafonul de 2–3 emoji; lipsa oricărei cereri de fotografii reale cu ea; lipsa oricărei publicări automate; fișele B și `verificator-imagini`; `reguli_imagini.md` (fără contradicții interne cu profilul); `ai_system_manager.md`, profilul și strategia nu se contrazic între ele în afara punctelor L67/§12 din profil; Canva/Threads apar doar ca interdicții; fișele active nu trimit la agenții retrași.

---

# 2. CONFLICTE (și regula aprobată care trebuie să prevaleze)

| # | Conflict | Prevalează |
|---|---|---|
| C1 | Rutarea directă spre `director_marketing.md` și „Agent 1–5” în `/CLAUDE.md` L17–22 și `content_agent/CLAUDE.md` L16–37, L132 (nivel 5) vs. retragerea directorului + A–H + cele 3 porți. | Retragerea (decizia ta, nivel 1) + arhitectura A–H și spec (nivel 2). |
| C2 | Corpul șabloanelor photo/carusel/postare/Stories (și tabelul `content_agent/CLAUDE.md` L24–27, flux pasul 4) cere prompt de imagine de la executant vs. „E scrie promptul”. | Decizia 06.10 (E scrie; D doar textul). |
| C3 | „Alege-o singur” / „alege altă categorie” / „următorul item” (șabloane, `content_agent/CLAUDE.md` L45–54) vs. poarta 1 (ideea o aprobi tu). | Poarta 1 (flux aprobat 06.10). Contradicția există și între L45–48 și L53–54 ale aceluiași fișier (același nivel → oprire, vezi N3). |
| C4 | „Nu contează că inventezi dacă eu aprob” (`content_agent/CLAUDE.md` L49–51, `verificare.md` L18/L26, `tone_of_voice.md` L25, `preferinte.md` L36; nivel 5/6 sau fără nivel în ierarhie) vs. `ai_system_manager.md` §10 și II-D (nivel 2) și profilul §9 (nivel 4). | Specificația (nivel 2). Dar regula veche e tot decizia ta explicită → **nu o consider anulată fără decizia ta (N1); fluxul pentru fraze personale fără sursă rămâne oprit până decizi.** |
| C5 | Proporție personală rigidă și „nu două la rând” (`content_strategy.md` L38–44, `brand.md` L26–27, `plan_continut.md` L35/L55, `preferinte.md` L50, L153) vs. profil §1 / strategie §2 („orientativă”). | Profilul (nivel 4) pentru proporție. „Nu două personale la rând” și „măcar 1 pe săptămână” nu sunt tratate în profil → N2. |
| C6 | Ritm 4–5 „fix”/5 roluri/zi liberă sâmbătă (`director_marketing.md` L70, `content_strategy.md` L220–224, L258, `preferinte.md` L48, L71–72) vs. baza 3+1, minim 2, 4–5 țintă. | Profil + `preferinte.md` L190 (aprobat 06.10). |
| C7 | Paletă/identitate „obligatorii” (`identitate_vizuala.md` L5–8, L15, L41–48, `brand.md` L19, carusel L20–21, postare L24, `haine_folosite.md` L26) vs. „direcție” (profil §7; `identitate_vizuala.md` L39). | Profilul (nivel 4). |
| C8 | Reels/Stories propuse automat sau „nu se sugerează niciodată” (șabloane photo L141, reels L99, stories L121, L83; `content_strategy.md` L25–28; `preferinte.md` L179 „NU”) vs. profil §8–9 (doar la cererea ta; nu exclus definitiv; propunere argumentată + aprobare). | Profilul + `preferinte.md` L192. |
| C9 | Comentariu fixat (`plan_continut.md` L29, L96, L114–115; `preferinte.md` L47, L60) vs. profil §9 (fără comentarii fixate). | Profilul. |
| C10 | „Fiecare imagine = prompt ChatGPT, fără excepție” (`identitate_vizuala.md` L53–55) vs. poze reale ca imagine finală (`plan_continut.md` L63, L102; `content_strategy.md` L36, L247; `preferinte.md` L31, L94, L110) vs. `reguli_imagini.md` (imaginea postată = cea generată; poza reală doar referință). | `reguli_imagini.md` (nivel 3) pentru imaginile de produs. Pentru fotografii reale „de viață” (Kong, pijamale) regula nu e clară → N5. |
| C11 | Prompt „complet” (`preferinte.md` L11) vs. prompt „scurt”, fără prompturi lungi (`reguli_imagini.md` §2B/§6). | `reguli_imagini.md`. („Complet” în §4 = „nu editare”, nu „lung”; formularea rămâne ambiguă.) |
| C12 | `verificare.md` L129–131 (reparare autonomă a draft-urilor la schimbare de regulă) vs. poarta 2/3 și spec §13 (nicio schimbare fără aprobarea ta). | Specificația + porțile. |
| C13 | Fluxul vechi (director → agent-* → verificator → corector → aviz director) în `brand.md`, `content_strategy.md`, `tone_of_voice.md` L73, `plan_continut.md`, `verificare.md` L116 vs. A–H. | A–H + intrările 06.10 din `preferinte.md`. |
| C14 | Aviz: `qa-text` trimite raportul curat direct la „coordonator → Andreea”; `strategie-editorial` cere `.imagini.md` la aviz (apare după poarta 2). | Fluxul aprobat (C dă avizul strategic final înainte de poarta 2; imaginile se verifică după ce le generezi). |
| C15 | Cine compară imaginile cu poza reală („orchestratorul” vs `verificator-imagini`); momentul rulării lui G (înainte vs. după). | Nu există regulă aprobată care să aleagă → N6. |
| C16 | Ipoteze prezentate ca fapte (rând 9 de mai sus). | Spec I (ipotezele nu sunt fapte) + profilul §9. |
| C17 | Hook 6–7 cuvinte (E1) vs. ~8–10 (`instagram_photo_prompt.md` L10, `tone_of_voice.md` L79); 4–7 slide-uri vs. 6–10. | **Fără prioritate stabilită** (strategia nu apare în ierarhie) → N3. |
| C18 | Contradicții interne: `instagram_photo_prompt.md` L100 vs. L86–90; `instagram_stories_prompt.md` L11–15 vs. L70–72; `[PAREREA MEA]` vs. `[DE APROBAT]`; profil L67 vs. L41. | Pentru profil: L41 + „Da păstrăm limita”. Restul: intern, fără o regulă care să decidă. |

---

# 3. NECLARITĂȚI (au nevoie de decizia ta)

- **N1.** Mai este valabilă permisiunea din 23.09 „nu contează că inventezi dacă eu aprob” (agentul propune o formulare personală marcată `[DE APROBAT]`)? Sau agenții propun doar formulări ale unor fapte furnizate de tine? (Decide conținutul fișelor D și F, `verificare.md`, șabloanelor și convenția `[PAREREA MEA]` vs `[DE APROBAT]`.)
- **N2.** „Nu două personale la rând” și „măcar 1 postare pe săptămână cu o poză + 2–4 propoziții” (reconfirmată 06.10 la `preferinte.md` L198) sunt reguli ferme, doar formate disponibile, sau depășite de „minim 2 postări” și pilonul E fără țintă?
- **N3.** „Următorul item din plan” înseamnă idee deja aprobată la poarta 1, sau cere aprobare separată per postare? Ce face agentul când lipsește un fapt (`content_agent/CLAUDE.md` L53: „alege altă categorie”)? Și: strategia 06.10 are loc în ierarhie pentru E1 (6–7 cuvinte) și 4–7 slide-uri, sau câștigă `tone_of_voice.md`/șabloanele?
- **N4.** Unde se situează în ierarhie `verificare.md`, `unelte.md`, `tone_of_voice.md`, `content_strategy.md`, `brand.md`, `audience.md`, `identitate_vizuala.md`, `plan_continut.md` și strategia 06.10? Planul din 29.09 (blocul „INSTAGRAM — CREȘTERE”, cuvinte-cheie „ten gras”, „frază de trimitere obligatorie”) rămâne activ după strategia 06.10? (Neciti de auditor.)
- **N5.** Sunt permise fotografii reale (Kong, pijamale, produse, capturi) ca imagine finală postată, sau doar imagini generate? Ce înseamnă „imagine reală pe fiecare slide” (`content_agent/CLAUDE.md` L27, `verificare.md` L65): fotografie reală sau imagine realistă? Și: poate echipa cere poza de referință a unui produs nou fără să încalce „Andreea nu face poze noi”?
- **N6.** Cine compară imaginile generate cu poza reală (sesiunea principală sau `verificator-imagini`) și când rulează G (înainte de aplicarea unei modificări sau după)?
- **N7.** Grila directorului („unde se pierde urmăritorul”, auditul pe piloni, „creștere vs brand”) trece la C/H sau se abandonează?
- **N8.** Ce includ „3–5 ore” în fișele agenților (A L62, C L11)? Și cum se măsoară timpul tău la evaluarea din 15.10 (strategia §4 L38 și §10 încă cer „ore realiste”)?
- **N9.** Caption-ul la Reels: rămân „3–5 propoziții” sau se aliniază la regula din 06.10 (care acoperă doar carusel și postare)?
- **N10.** La „tot pachetul” se rulează fluxul A–H cu cele 3 porți, sau rutarea directă pe șabloane (ambele sunt descrise în același fișier)?
- **N11.** Aprobarea unei schimbări de regulă include și `git push`, sau cere „Aprob” separat? Rămâne `git push pe main` permis „agentului” (`unelte.md` L16)?
- **N12.** „Poza să nu pară generată de AI” (`instagram_photo_prompt.md` L86) se referă doar la realismul pielii, sau și la transparența față de public?
- **N13.** Rămâne activ blocul „Citirea orchestratorului” (`content_agent/CLAUDE.md` L99, `verificare.md` L116) în A–H, și cine e „orchestratorul” (sesiunea principală = A)?
- **N14.** Statutul intrărilor aprobate „în bloc” (30.09, „fă reguli din toate”): rămân active ca atare sau le re-confirmi pe rând? Statutul §12 din profil („propuse, neactivate”): a fost inclus în „Aprob fișierul”? Care text rămâne la emoji (L67 vs L41)?
- **N15.** Ce se face cu itemii din plan/log care țin de calendarul neimplementat și cu GoodieBox 06.10 (încă draft; testul QA a dat RESPINS): îi anulăm ca „neimplementați” sau îi vrei în continuare? (Postările deja publicate nu se corectează, cum ai cerut.)
- **N16.** Corectez intervalul de retenție din rapoartele mele (27–43% → 19–43%)? Se referă la rapoarte/strategie, nu la conținut postat, dar nu am corectat nimic fără decizia ta.
- **N17.** Obiectivul „creștere (mai mulți urmăritori)” din `brand.md` L12 vs. obiectivul PR din profil §3 (fără țintă numerică): se păstrează ambele? Și pragurile de repetare diferite: `haine_folosite.md` L29 (2 postări) vs. `content_strategy.md` L262 (2–3).

---

# NU MODIFICA ÎNCĂ

Lista exactă a ceea ce ar trebui corectat **după deciziile tale** (nimic nu a fost atins; fiecare corecție cere propunere → aprobarea ta → aplicare → verificare).

**Agenți (`.claude/agents/`)**
1. `creare-continut` (D) — intrări/limite depind de șabloane contradictorii (C2, C3, C4, hook).
2. `continut-vizual` (E) — lipsesc din intrări șabloanele/regulile de prompt, profilul; citește `identitate_vizuala.md`.
3. `qa-text` (F) — lipsește `reguli_imagini.md` din „Citești”; ruta de raport care sare peste avizul lui C; nu are punctele din profil §9 (prețuri nefurnizate, promisiuni medicale etc.).
4. `strategie-editorial` (C) — condiția `.imagini.md` la aviz; brief fără câmpurile cerute de șabloane; hook 6–7 vs 8–10.
5. `auditor-reguli` (G) — nu poate citi strategia din `outputs/`; moment de rulare inconsecvent.
6. `analiza-crestere` (H) — doar clarificare („log de performanță”, grila directorului).
7. `ai-system-manager` (A) — doar clarificări (N11, N8); probabil nicio schimbare.
- Fără modificări necesare: `research` (B), `verificator-imagini`.

**Fișiere de rutare și proces**
8. `/CLAUDE.md` (rădăcină) L9–22 — rutare directă spre director/Agent 1–5.
9. `content_agent/CLAUDE.md` — L16–18, L20–37, L27, L45–54, L74–76, L99–100, L106–148 (arbore: nu listează profilul, spec, `haine_folosite.md`, `arhiva/`; încă listează director ca „Agent 0”), Roadmap L7.
10. `content_agent/verificare.md` — L11 vs L92, L18/L25–27, L40 vs L102, L43–49, L68, L83–86, L116, L129–131, lipsa punctelor profil §9.
11. `content_agent/unelte.md` — L9 (diacritice), L16 (git), L22 (cine compară).
12. `content_agent/context/preferinte.md` — marcaje de statut pe liniile din 1.5; L11 vs `reguli_imagini.md`; L195 vs L200; L153/L198 (de decis).
13. `content_agent/context/reguli_imagini.md` — L10–11 vs poza de referință nouă; L21 (lumină/culoare fixe sau exemplu?); L37–41 (cine verifică).
14. `outputs/rapoarte/2026-10-06-flux-de-lucru-draft.md` — tabel L24–35 (roluri vechi, pasul 4), L35 (momentul G).

**Șabloane (`prompts/`)**
15. `instagram_photo_prompt.md`, `instagram_carousel_prompt.md`, `instagram_post_prompt.md`, `instagram_reels_prompt.md`, `instagram_stories_prompt.md` — conform F3–F11 de mai sus.
16. `director_marketing.md` — retras dar neetichetat, cu reguli vechi.
17. `prompts/README.md` — exemple skincare-first.

**Fișiere de context**
18. `context/content_strategy.md` — L7–9, L23–28, L36–44, L92, L128–129, L150–151, L165–166, L174, L197, L217, L220–224, L231, L247, L255, L258.
19. `context/plan_continut.md` — L13–15, L29, L35, L52–55, L77–79, L83, L89, L91–96, L111–115, L148, L221–222, L233–234, L249, L251.
20. `context/identitate_vizuala.md` — L5–8, L15, L41–49, L53–55.
21. `context/brand.md` — L12, L19, L25–28, L33.
22. `context/tone_of_voice.md` — L3, L25, L55, L58, L73, L79.
23. `context/audience.md` — L24, L28–37.
24. `context/haine_folosite.md` — L26.
25. `context/instagram_brand_strategy_profile.md` — doar L67 și §12, după decizia ta (fișier aprobat).
26. `outputs/log.md` — rândul GoodieBox 06.10 și „2026-10-08 (planificat Jo)”, după N15.
27. Rapoartele mele cu intervalul „27–43%” (audit zonele 1–2, draftul strategiei §1), după N16.

**Nu se ating:** `ai_system_manager.md`, strategia 06.10 (aprobată ca direcție), fișele din `arhiva/agenti-vechi/`, `outputs/postari|reels|carusele`.
