<div align="center">

# Snake, with a bot that plays itself

The classic game in Python and Pygame. Play it yourself, or switch on autoplay and watch the bot find its way to the food with A\* search.

[![Play the browser version](https://img.shields.io/badge/Play%20the%20browser%20version-a84b00?style=for-the-badge)](https://anasarfeen123.github.io/arcade/)

<img src="img_1.png" width="520" alt="A game of Snake">

</div>

## Run it

You need Python 3.10 or newer.

```bash
git clone https://github.com/Anasarfeen123/snake.git
cd snake
pip install -r requirements.txt
python main.py
```

## Controls

| Key | Action |
|---|---|
| Arrow keys | Steer |
| <kbd>I</kbd> | Turn autoplay on or off |
| <kbd>V</kbd> | Show the bot's suggested path while you play |
| <kbd>O</kbd> / <kbd>P</kbd> | Faster / slower |
| <kbd>A</kbd> | Pause or resume |
| <kbd>R</kbd> | Restart |
| <kbd>Q</kbd> | Quit |

## How the bot thinks

- **A\* search** finds a short path to the food that avoids walls and the snake's own body.
- **Greedy search**, the simpler option, always steps closer to the food. It's quick, but can trap itself.
- **When there's no path**, it follows its own tail or makes a safe move until one opens up.

<p align="center">
  <img src="img_2.png" width="49%" alt="Snake in play">
  <img src="img_3.png" width="49%" alt="Snake in play">
</p>

## How it's organised

| File | What it does |
|---|---|
| `main.py` | Game loop and controls |
| `snake.py` | Movement, growth and collisions |
| `food.py` | Places food away from walls and the snake |
| `grid.py` | Draws the board and the bot's path |
| `algo.py` | The search algorithms |

## Ideas for later

- A bot that can fill the whole board, using a Hamiltonian cycle
- Saved high scores
- Sound effects
