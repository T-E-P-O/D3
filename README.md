# Deliverable D3 — Trento Energy Portfolio Optimizer (TEPO)

Repository ufficiale del **Deliverable D3** (*Report Finale*) per il progetto **TEPO** (*Trento Energy Portfolio Optimizer*), sviluppato nell'ambito dell'insegnamento di **Ingegneria del Software** (A.A. 2026/2027) presso l'**Università degli Studi di Trento** in cooperazione con l'iniziativa *"100 progetti per il Comune di Trento"*.

- **Codice sorgente del software:** [https://github.com/T-E-P-O/TEPO](https://github.com/T-E-P-O/TEPO)
- **Deliverable D1 (Requisiti):** [https://github.com/T-E-P-O/D1](https://github.com/T-E-P-O/D1)
- **Deliverable D2 (Sviluppo e Architettura):** [https://github.com/T-E-P-O/D2](https://github.com/T-E-P-O/D2)
- **Demo online (Render):** [https://tepo.onrender.com](https://tepo.onrender.com)
- **Release corrente:** [v1.4](https://github.com/T-E-P-O/D3/releases/tag/v1.4) (PDF `TEPO-D3_v1.4.pdf` tra gli asset)
- **Video della challenge:** [https://github.com/T-E-P-O/challenge-video](https://github.com/T-E-P-O/challenge-video)
- **Team di sviluppo (Gruppo T14):**
  - Mirco Negri
  - Gabriele Duca
  - Riccardo Scheda

---

## Contenuto del Deliverable

Il Report Finale documenta l'organizzazione e l'esito complessivo del lavoro del gruppo:

1. **Organizzazione del lavoro** (`sections/01_Organizzazione_Lavoro.tex`): sprint, suddivisione per ruolo/competenze, interazioni e strumenti.
2. **Ruoli e attività** (`sections/02_Ruoli_Attivita.tex`): ruolo e principali attività di ciascun componente.
3. **Carico e distribuzione del lavoro** (`sections/03_Carico_Distribuzione.tex`): stima delle ore/persona per deliverable e commento sugli squilibri.
4. **Criticità** (`sections/04_Criticita.tex`): problemi principali del progetto e come sono stati risolti.
5. **Autovalutazione** (`sections/05_Autovalutazione.tex`): giudizio sul lavoro di gruppo e autovalutazione per ciascun membro.
6. **Video e business plan** (`sections/06_Video_BusinessPlan.tex`): video per la challenge, video demo per l'esame e sintesi del modello economico B2G.

---

## Compilazione locale e Overleaf

### Compilazione locale (LaTeX)
Per compilare il documento PDF a partire dai sorgenti:

```bash
# Tramite tectonic (consigliato, compila autonomamente scaricando i pacchetti)
tectonic D3_main.tex

# Oppure tramite latexmk
latexmk -pdf D3_main.tex

# Oppure tramite pdflatex
pdflatex D3_main.tex
pdflatex D3_main.tex
```

### Sincronizzazione con Overleaf
Il repository è predisposto per l'importazione diretta o la sincronizzazione Git con [Overleaf](https://www.overleaf.com):
- Master file: `D3_main.tex`
- Compilatore: `pdfLaTeX`
