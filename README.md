# Maze Mates

Maze Mates is an interactive, browser-based demonstration of a genetic algorithm learning to solve a maze. Hundreds of tiny route guesses compete each round; the guesses that get closer to the finish influence the next generation.

## Live demo

Try it here: [Maze Mates](https://furyengi.is-a.dev/maze-genetic-algorithm/)

## Run it

No installation is required. Open `index.html` directly in a browser, or serve the folder locally:

```powershell
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## What to do

1. Select **Start learning** to run the experiment.
2. Watch the pink line for the best route found so far.
3. Try **New maze**, change the speed, mutation rate, or population, and see how the team adapts.

## How it works

Each explorer has a genome: a list of up, right, down, and left moves. Every round:

- Each genome is simulated through the maze and scored by how close it gets to the finish.
- The strongest explorers are retained (elitism).
- Parents are selected with tournament selection.
- Their move lists are mixed through one-point crossover.
- Random mutation introduces fresh moves and prevents the team from getting stuck.

The page is intentionally dependency-free. The full interface, maze generator, canvas renderer, and genetic algorithm live in `index.html`.

## Project structure

```text
maze-genetic-algorithm/
├── index.html   # UI, maze generation, simulation, and genetic algorithm
└── README.md    # Project guide
```

## Technical notes

- Maze construction uses depth-first backtracking, followed by braiding to reduce dead ends.
- Distance-to-goal is calculated with breadth-first search.
- Fitness combines route progress and a reward for reaching the finish quickly.
- Canvas rendering visualizes the current leading route, population endpoints, and progress history.

Have fun experimenting with evolution in fast-forward.
