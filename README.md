# Knapsack Genetic Algorithm

# Implementation
This implementation starts with modified starter code that was provided to us in the problem specification.
The main modifications were renaming of variables for clarity, moving the seed out as a function parameter,
and returning the generated population as a dataframe as opposed to a 2D array. My fitness metric adds
in a column called ’Fitness’ if it is not in the dataframe, loops through each individual in the population
and then through each gene in the individual. The fitness is then calculated as a summation of the values
of all the genes, and a running total of their weights is also kept track of. After every individual has been
processed, if the total weight is greater than the specified bag capacity, the fitness is set to 0. I did have
a custom flag that would deduct the weight of the product from the fitness, but determined it wasn’t a
substantial enough change for the fitness metric to pursue.

I then implemented roulette wheel and tournament selection. For roulette selection, the number of times
an individual should appear in the selection wheel is calculated as the floor of (Individual Fitness/Max Fitness) ∗
Population Size. The individual’s row ID is added that many times to a list, which is then shuffled and
selected from popsize times. The rows corresponding to the selected IDs are copied into a new dataframe
and is returned. For tournament selection, a random sample of rows of size tournament size is selected,
where a copy of the individual with the top fitness from that selection makes it into the final pool of parents.
Crossover makes sure all the fitnesses are calculated first, then selects the parents from the population
using either roulette or tournament selection. Each parent is selected randomly from the parent pool, then
combined using a random crossover point. These children are returned as a 2D array for simplicity in running
mutation, which takes a mutation rate with a default of 0.05. A number between 0 and 1 is selected from
a uniform distribution, and if it’s lower than the mutation rate, the child then moves on to be mutated.
Mutated genes are selected the same way.

Aggregate data (mean, standard deviation, etc.) is held inside a GA Result object to centralize calcu-
lations and simplify graph plots. The final genetic algorithm runs all of these operations together up until
the final generation, where population Pstop, the aggregation object that is updated throughout the process,
the best individual overall and the generation number of the best individual are all returned. The genetic
algorithm method also has an option to run with selection only, where no mutation or crossover occurs -
selected individuals are simply copied into the next generation.

# Compare to Greedy Search
I created a very simple greedy search algorithm that initializes all elements in an array called ”bag” with
the same length as the gene set to 0. It then takes the gene set dataframe we pulled from the config file,
adds a column called ’Ratio’ that is equal to the ’Value’ column divided by the ’Weight' column. Then, we
get the gene with the highest ratio, and mark its ratio cell with a -1 so that it won’t be visited again (it will
never be the highest value). If adding the item to the bag will not go past the capacity, the corresponding
element in ”bag” is set to a 1 and a running total of total weight and total value is updated. Once finished,
the number of active genes is calculated, and the bag, the total weight, total value and number of active
genes are returned

The results were a bit surprising and disappointing: using the gene set for configuration 1, it did a better
job than the genetic algorithm in terms of both total value and maximum weight and had a higher number
of active genes. For configuration 2, while we didn’t test them it in the trials for question 4, we did see
initially that the initial configuration population size and default values resulted in finding no solution at
all.

Sometimes the simplest solution is the best; the genetic algorithm took a long time to complete trials, particularly at higher population
sizes. The greedy algorithm was quicker, simpler, and in this case better. Additionally, much trial and
error could be required for some genetic algorithm hyperparameters in order to find a solution (such as with
configuration 2), let alone an optimal solution. While it is true that a greedy solution may only fall into a
local optima, and a genetic algorithm may find a better solution than that local optima, at least the greedy
algorithm is guaranteed to find an existing solution if there is one.
