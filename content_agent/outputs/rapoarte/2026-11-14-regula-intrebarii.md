# Regula întrebării + regula numărului de slide-uri (14.11.2026)

## Fișiere atinse (doar texte active)
- `context/tone_of_voice.md` (r.30, 35, 36, 38, 39, 41)
- `prompts/director_marketing.md` (r.6, câmpul «Intrebarea de final» din șablon; câmp nou «Numar de slide-uri»)
- `prompts/instagram_carousel_prompt.md` («Structura» = loc unic pentru numărul de slide-uri; punctele 4 și 5; Retenție; Firul; șablon)
- `prompts/instagram_post_prompt.md` (punctul 2, șablon, TikTok)
- `prompts/studio_campanie.md` (doar «3–5 slide-uri» și titlul punctului 6 despre panoramă)
- `verificare.md` (r.60, 71–73; scoasă excepția 14.11; adăugat «numărul de slide-uri corespunde brief-ului și fiecare slide spune ceva»)
- `CLAUDE.md` (content_agent: tabelul de rutare, locul unic, citirea orchestratorului)
- `GRESELI-CARE-NU-SE-REPETA.md` (pct. 22)
- `.claude/agents/`: `agent-carusel.md`, `agent-postare.md`, `auditor-copywriting.md`, `director-marketing.md`
- `context/preferinte.md` (intrare nouă la sfârșit)

## Referințe rămase (intenționat)
- `verificare.md` r.76 («ultimul slide spune următorul pas») și r.130: nu cer întrebare, lăsate.
- `verificator-fapte.md` r.19 («numărul de slide-uri… corespunde conținutului»): coerența cifrelor, nu o regulă de număr; lăsat.
- Cifre de slide-uri în `context/plan_continut.md`, `context/instagram_brand_strategy_profile.md` (exemple de concurență), `knowledge/examples/`, `STARE.md`, `outputs/`, intrări vechi din `preferinte.md`: istoric/conținut, neatinse.
- `prompts/studio_campanie.md` r.79: panorama de 3 panouri (mecanică, nu regulă de număr de slide-uri).

## Verificare prin Grep
Fără rezultate active pentru: «întrebare pe ULTIMUL slide», «niciodată pe copertă/slide 2», «intrebarea apare si pe coperta», «4-8 / 4–8 slide-uri», «6+ slide-uri», «4-5 slide-uri», «cât cere ideea».

## Ce NU am citit / verificat
- Nu am citit integral fiecare fișier modificat, ci liniile indicate de Grep; fișe neverificate: `.claude/agents/verificator-fapte.md` (în afară de r.19), `auditor-reguli.md`, `arbitru.md`, `research.md`, `agent-reels.md`, `agent-stories.md`, `orchestrator.md`, `REGULI-COMUNE.md`, `content_strategy.md` (r.125 «întrebarea» fără loc, lăsat).
- Nu am rulat `auditor-reguli` (interzis agenții).
- Fișiere cu linii lungi omise la prima citire (`REGULI-COMUNE.md` r.42, `preferinte.md` r.263/335/341) nu au fost citite integral.
- `outputs/planuri/2026-11-16_11-22-ciorna-plan.md` (menționat de excepția ștearsă) nu a fost deschis; poate conține trimiteri la excepție.
