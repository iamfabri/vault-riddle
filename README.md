# 🔐 The Vault Riddle · O Enigma do Cofre

A classroom math game for projector use: students solve riddles, each answer becomes one digit of a vault code, and a 2D platformer replays every riddle step by step so students can compare their own reasoning with the solution.

Um jogo de matemática para a sala de aula, pensado para projetor: cada enigma resolvido vira um dígito do código do cofre, e um jogo 2D final mostra a resolução passo a passo para o aluno comparar com o que pensou.

## Play · Jogar

| Version | Audience | Link |
|---|---|---|
| 🇧🇷 Português | 3º ano do Ensino Fundamental I | `/pt/` |
| 🇺🇸 English | 6th and 7th grade (English class, with key words) | `/en/` |

After publishing on GitHub Pages: `https://<your-user>.github.io/vault-riddle/`

## Features

- 3 vaults, 11 riddles (addition, subtraction, multiplication, division, time, money, multi-step problems)
- Hints and interactive widgets for each riddle (backpack weight bar, group maker, bell and clock, shop, bug counter)
- Final 2D game: choose a character, collect coins, punch the crabs, vote on each answer and see the step-by-step solution
- Original chiptune-style music generated in the browser (Web Audio API), with sound effects
- Built-in timer for classroom pacing
- Christmas theme 🎄
- Ideas for characters and decorations were suggested by the students

## Run locally

No build step, no dependencies. Just a static site:

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Structure

```
index.html      language picker
pt/index.html   Portuguese version
en/index.html   English version
```

## Author

Fabrício (Fabri) · English teacher and software developer in training.

## Bugs e sugestões / Bugs and suggestions

Achou um erro ou tem uma ideia? [Abra uma issue](https://github.com/iamfabri/vault-riddle/issues/new) contando o que esperava e o que aconteceu.

Found a bug or have an idea? [Open an issue](https://github.com/iamfabri/vault-riddle/issues/new) and say what you expected and what happened.
