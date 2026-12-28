# TSP with a Genetic Algorithm

A Python notebook that looks for short routes in the Traveling Salesman Problem (TSP) with a genetic algorithm. The dataset is included: 500 cities, given as (x, y) points.

## How it works

1. **Start:** build a population of random routes.
2. **Selection:** roulette wheel, so shorter routes have a higher chance of being picked.
3. **Crossover:** PMX (partially mapped crossover). Every child still visits each city exactly once.
4. **Mutation:** inversion, which reverses a random part of the route.
5. **Tracking:** the best distance of each generation is printed and plotted.

## Run it

```bash
pip install matplotlib notebook
jupyter notebook GeneticAlgorithm.ipynb
```

To try other settings, change `population_size` and `generations` in the last code cell.

## Example result

With 100 routes and 10 generations (seed 42), the best distance goes from 195,947 to 194,052. The gain is small: the notebook shows how the algorithm works and isn't tuned to find the best route.

## Files

- `GeneticAlgorithm.ipynb`: the code, with notes in Persian
- `GeneticAlgorithm.html`: the same notebook, exported for reading in a browser
