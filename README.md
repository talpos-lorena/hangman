# Hangman Solver - Individual Adaptiv

## Descriere
Acest proiect implementează un solver pentru jocul Hangman care:
- Ghicește cuvintele pe rând
- Literele sunt alese adaptiv, în funcție de probabilitatea apariției în pattern-ul necunoscut
- Literele speciale (`ă, â, î, ș, ț`) se ghicesc doar la final
- Funcționează complet offline, fără lexicon
- Total încercări pentru 100 de cuvinte: <1200

## Structură
- `/src` - codul sursă
- `/data` - fișier de test și generator de date
- `/results` - rezultate exemplu
- `/docs` - prezentare PPTX
- `README.md` - instrucțiuni și explicații
- `requirements.txt` - dependențe Python

## Instrucțiuni de rulare
1. Instalează Python 3.8+
2. Clonează repo:
   ```bash
   git clone https://github.com/utilizator/hangman_solver.git
   cd hangman_solver
