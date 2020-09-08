_Explains how NEAT works conceptually_

# About NEAT
NEAT stands for **N**euro **E**volution of **A**ugmenting **T**opologies, and was
conceived in 2002 by Kenneth O. Stanley. NEAT was always considered to be applicable
to video games, in fact Ken Stanley released the game
[N.E.R.O](http://nn.cs.utexas.edu/NERO/about.html) in 2003 to demonstrate NEAT's
capabilities when used in games. In more recent years the youtuber
[CodeBullet](https://www.youtube.com/channel/UC0e3QhIYukixgh5VVpKHH9Q) has shown
what can be accomplished using NEAT, and I figured that the time was ripe for a
NEAT release on the Godot Game engine.

If you want to learn more about the details of NEAT conception, check out Ken Stanley's
[website](https://www.cs.ucf.edu/~kstanley/neat.html).

## Why genetic algorithms?
NEAT is efficient at finding simple neural network topologies consisting of a few
dozen connections, not 1000s of connections as it is currently possible in
classification networks trained with gradient descent. This means that the possible
solution space is small enough for a genetic algorithm to converge on good solutions.

Using a genetic algorithm leverages the power of natural selection, emulated inside
a computer. It is generally easier to implement than other kinds of reinforcement
learning, and it is easy to train many agents at the same time.

# NEAT under the hood
## NEAT Network topologies
NEAT topologies are as simple as possible. The reason for this stems from the fact
that network topologies start out extremely minimally. What I mean by this, is that
the set of input neurons just has a few direct connections to output neurons in the
first generation (depends on `Params.num_initial_connections`), no hidden neurons:
```
+-+                       +-+
+-+-----------------------+-+
                             
+-+                       +-+
+-+                   ----+-+
               ------/       
+-+    -------/           +-+
+-+---/                   +-+
                             
+-+                          
+-+                          
```
As you can see, the second and fourth neurons on the left side don't even have a connection
to an output. In the first generation a set of random neural networks is generated,
every one of which looks like the illustration above, but with different connections.

NEAT networks work much the same like other neural networks:
- Inputs are fed directly into the input neurons (=first layer), without activation
- All other neurons use an
  [activation function](https://en.wikipedia.org/wiki/Activation_function)
  to 'squish' input values into a certain range
- Every link between neurons carries a weight that is multiplied with the output
  of the input neuron before being fed to the receiving neuron.

Apart from having less connections, NEAT networks differ in these ways:
- Individual neurons don't have a bias value, they can receive a bias by being connected
  to the bias neuron (Neuron 4 of the first layer in this illustration)
- If `Params.is_runtype_active` is true (default), networks flush inputs every timestep
  from one neuron layer to the next one. This means that input values do not reach the
  outputs of the network until the network has been updated often enough to have passed
  the inputs through every neuron. Therefore the current outputs are based on
  previous inputs, which works well on continuos control problems.
- NEAT's evolving topologies further allow:
  - 'Looping' links that recursively feed their output back to themselves
  - links that feed inputs back to previous layers

Let's get to what powers NEATs ability to improve over time: genes and mutations.

## Genomes
Neural networks are coded through genomes. You can think of the neural network that
agents use to 'think' as the phenotype of a genome. Genomes consist of two different
types of genes:
- Neurons
- Links

The genome then is the set of all genes that are used to describe a neural net. 

## Mutations
Every time a new genome gets 'born' (more on that [here](#-Breeding-and-Species)),
it receives some mutations to it's neural network. There are basically four different
types of mutations in NEAT, and they happen based on probabilities (that can be
changed in the `Params` class).

### Split link
The mutation that enables hidden neurons. A link (exception: looping links) is selected
to be split. A new hidden neuron is inserted between the two neurons, and the connection
is restored by connecting 2 links between the new neuron and the old one. The weights
are chosen such that the values passed through the new neuron get changed as little
as possible.
```
+-+                       +-+
+-+-----------------------+-+
                             
+-+                       +-+
+-+                   ----+-+
             +-+-----/       
+-+    ------+-+          +-+
+-+---/                   +-+
                             
+-+                          
+-+                          
```

### Add link
This mutation connects any two neurons with each other, the only exception being
that it doesn't connect to an input or bias neuron as receiving neuron.
```
+-+                       +-+
+-+-----------------------+-+
                             
+-+                       +-+
+-+---\               ----+-+
       ------+-+-----/       
+-+    ------+-+          +-+
+-+---/                   +-+
                             
+-+                          
+-+                          
```
In my version of NEAT, `add_link` is split into two three versions: `add_link`,
`add_loop_link` and `add_direct_link`.

### Change weight
Randomly changes the weights of some connections, either by nudging them slightly
or completely replacing them.

### Change neuron activation curve
Randomly changes the activation curve of the neurons. This stretches or shrinks
the curve of a `tanh` or `sigmoid` function. See the activation function definitions
in the `neuralnet.gd` class.

## Tracking Innovations
One important detail that differentiates NEAT from other genetic algorithms, is
that it enables comparing networks of different topologies. This is done through
'historic markings' as Ken Stanley puts it. They are also referred to as 'innovations',
which is how I named them in the code.

Innovations are basically just links. Every unique connection that has been generated
through mutations corresponds to an innovation_id. An innovation consists of the
id's of the neurons it connects, and a unique number. Innovations are therefore
shared by many genomes in the population, if they connect the same neurons.

But how to check if a connection between two neurons corresponds to the same neurons
in a different genome? After all, just like links, neurons are formed through
mutations...

My implementation of Neat also tracks new neurons. Every time a new neuron is generated
through splitting a link, a database of all previous mutations is referenced to check
if that link has been split before. If this link has never before been split in another
genome, a new neuron id is returned by the database. The id is simply incremented
with every new neuron, just like the link innovation id's.

So if the same link is split in a different genome, the new neuron shares it's id
with the original neuron in the first genome that had this mutation. Because all
neuron id's correspond to the same neurons in all genomes, innovations can be defined
as connections between neurons id's.

Links between the same neurons will share an innovation id among many different
genomes, but they can still differ in their weights. Same story with the neuron
genes, they share an id, but can still differ in their activation curve modifier.

In summary, the topology of a network can be described using innovation ids, because
innovations correspond to the same links in the whole population. This makes it easy to
compare different genomes, which is necessary for categorizing genomes into species.

## Breeding and Species
### Fitness sharing
NEAT, along with other genetic algorithms use a technique called fitness sharing.
This means that when it comes to deciding how many offspring each genome receives,
it is not the raw fitness of the individual that counts, but rather the performance
of all genomes that are similar to one another. The opposite would be to rank every
genome based on fitness, and only letting the top 50% reproduce, or something similar
to that.

So why put genomes into species? The overarching goal here is to promote diversity.
If a genome develops some mutations that are novel and may eventually lead to a
breakthrough in fitness, it is likely that it will not be very fit in the first
generation. This is because it usually takes some time until a good configuration
of weights is found, and new innovations tend to be disadvantageous in the first
few generations (_I'm not trying to make any statements about actual evolution
here, I know too little about it_)...

### Measuring 'sameness' to make speciation possible
By comparing the innovations and differences in weights between two genomes, it
is possible to calculate a 'compatibility score' based on their similarity.
This is done by the method `get_compatibility_score()` in the `genome.gd` class.
The lower the score, the more compatible two genomes are (_perhaps I should have
named it a bit less confusing..._). The `Params` class specifies how exactly these
differences are weighted, e.g. are differences in topology more important than
differences in weights? The `Params` class also has a property called
`species_boundary` that defines a threshold below which two genomes can be considered
to be members of the same species.

It is not the case that every possible pairing of genomes gets compared, instead
a 'representative' is chosen for every species (either based on fitness, or randomly,
this can be set in `Params`).

### Deciding the genomic makeup of the next generation
Having placed every genome into a species, an average fitness is calculated for every
species. This average fitness further gets weighted based on the age of the species.
New species receive a small fitness boost, while old ones get a slight handicap -
again with the goal of promoting diversity. Species that don't improve over many
generations eventually perish (all of these parameters are exposed via the `Params`
class).

The next generation of genomes will depend on the amount of offspring alloted to
each species. The method responsible for that is found in the `Species` class,
`calculate_offspring_amount()`. It divides it's own fitness (which again
is just the average of its members), by the total of all average species fitnesses.
It therefore expresses the share of fitness that this species contributed to the
overall population. This share then gets multiplied by the population size, which
finally gives us the exact number of offspring this species will spawn in the next
generation.

Finally we arrive at the main part of the `GeneticAlgorithm.next_generation()`
method. The function loops through every species, and asks it to provide offspring
offspring for the next generation. The `Species` class has 3 methods that all return
a new genome:
- `elite_spawn()` returns an exact clone of the species most successful genome. This
  method gets called only once per generation.
- `mate_spawn()` returns a genome that is the result of crossing-over two different
  genomes within the same species. Two genomes are picked to mate, and using the
  `Genome.crossover()` method they may exchange some genes.
- `asex_spawn()` returns the clone of a member of the species. Once the `elite_spawn()`
  has happened, random chance decides if the species returns a genome that is the
  result of crossing-over or if the new genome will be a clone of a single member.

Every new genome except for the 'elite clone' will receive mutations via `Genome.mutate()`.

If all species produce more offspring than `Params.population_size`, the loop stops,
and the remaining species go extinct (they are of course ranked based on fitness before
entering the loop).

If the opposite is the case, and the existing species don't provide enough offspring,
the `GeneticAlgorithm.make_hybrids()` function is called, which mates the leaders
of different species to bring more diversity into the population.

# The classes of NEAT_for_Godot
This is meant to be a very short overview of the different classes found in the
`/NEAT_code` folder. I have appended further descriptions at the top of the source
files.

### `agent.gd`
Agents are what connect neural networks to the 'agent bodies', i.e. the actors
in the environment. They take sensory information from the actors, pass it to the
neural networks, and return the networks output back to the actors for them to make
decisions. This couples the neural network generated by the algorithm with the
actor, leaving the programmer to only worry about writing a `sense()` and `act()`
method for their actors.

### `ga.gd`
The class responsible for running the show. `GeneticAlgorithm` creates the initial
population and all the generations that follow. It is the only class that is actively
used by the programmer when implementing NEAT.

### `genome.gd`
The Genome Class encodes the neurons and links that make up a neural network.
It provides the functionality to mutate itself, make a copy of itself, and it has
a method to be combined with another genome.

### `innovations.gd`
Keeps a record of all innovations and neurons.

### `links.gd`
The gene coding for links.

### `neuralnet.gd`
The 'phenotype' described by the genome class. It takes input values and returns
outputs via the `update()` method.

### `neurons.gd`
The gene coding for neurons.

### `params.gd`
The Params exposes a lot of parameters that can tweak how NEAT will run.

### `species.gd`
The species class tracks all of it's members and is used to provide new genomes
to the `GeneticAlgorithm` class.

### `utils.gd`
Utils just stores a bunch of utility functions.

_Thats it for now, let me know if you have any questions._

_Paul Straberger, 2020._