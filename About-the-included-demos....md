_Even though the intention of this project is to provide a library to be used by
other projects, I have included three demos to show what NEAT can accomplish, and
to serve as an example of how to use the library. I also want to mention that the
quality of the code in the demos is admittedly lower than the code found in the
`/NEAT_code` folder- because I wanted to finally release something._

# Running the demos
The default main scene as soon as you open `project.gd` is a canvas scene that
serves as a launcher to all other demos. Just hit `f5` once the project is loaded,
and you should be good to go.

## If your run into performance issues
The performance of running the demos mostly depends on the number of active agents
every generation. You can change that number by opening the respective
params file, e.g. `src/demos/cars/car_params.json` and changing the value of
`population_size`. Further information about the parameters can be found in the
`src/NEAT_code/params.gd` source code or the
[wiki page](https://github.com/pastra98/NEAT_for_Godot/wiki/Finding-the-right-parameters).

# The cars demo
The first demo that I created to test NEAT's performance. Here you watch NEAT evolve
successful car steering on one of three different tracks. You can save the network
configurations of successful cars, and load them again in the racing mode.

## Racing mode
To demonstrate using saved Network configurations, I have included a racing mode,
where you can race previously saved cars. The cars can be trained on any one of the
available tracks, and then loaded into a different track for the race. The first
thing you will notice, is that the cars will drive much faster than while training.
This is actually the real speed they drive at during training as well, it is just
slowed down immensely during training, because the cpu is busy driving so many cars
all at the same time.

Because the trained cars tend to zoom away from the start much faster than the player,
I have positioned the camera such that a view of the whole track is offered.

# The lunar lander demo
Inspired by space-taxi style games where the player has to use impulses from thrusters
to steer the spaceship safely to it's destination with a soft touchdown. Initially
I wanted to give landers the ability to rotate as well, akin to ataris lunar lander
game. But so far I was unable to evolve landers that understood the concept of pointing
in the direction they wanted to go, then firing the main thruster to go there and
later cancel out the velocity again.

Thus I resorted to not even provide the landers with information about their current
rotation, they are dropped facing the right way, and firing the thrusters does not
rotate the lander.

They must nevertheless land on terrain that is not too steep, and accomplish this
at very low speeds to avoid crashing. After a while the landers receive a random
sideways impulse that should be canceled out to land successfully. Later on the
location where the landers are dropped also changes. If a lander lands successfully,
a flag is planted there for the duration of the current generation.

Unlike the cars demo, it is currently not possible to play as the lander itself.
I have included a controller script that lets the player control a lander using
WASD, however I have not yet implemented a dedicated mode like the racing mode.

# The XOR demo
Perhaps the least exciting to watch, this demo serves mostly as a benchmark to compare
this implementation of NEAT to others. Running it displays the currently fittest network
of every generation, and it terminates once a fitness threshold of `3.999` is reached.

There are four cases that an XOR gate needs to solve: `[(0,1), (1,0), (1,1), (0,0)]`.
After the agent has computed an output for every case, the fitness is constituted of
`4` minus the sum of errors.

_This page is still pretty WIP, let me know if anything here has confused you (:_

_Paul Straberger, 2020_