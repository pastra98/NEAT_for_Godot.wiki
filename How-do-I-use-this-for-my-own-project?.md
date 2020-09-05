This page aims to explain how you can use NEAT for your own godot projects, and
what you should watch out for, when using it.

## Basic project structure
The two folders you'll need from this repository are `/NEAT_code` and `/NEAT_usability`.
The `/demos` folder should provide examples of how NEAT can be used, but it contains
no code used in the library
(see
[this page](https://github.com/pastra98/NEAT_for_Godot/wiki/About-the-included-demos...)
for further explanations).

### NEAT_code
The most important folder is of course `/NEAT_code`, it contains everything that is
required to run the algorithm. How the algorithm works, and what each file (=class)
does is explained in detail in the page
[How does NEAT work?](https://github.com/pastra98/NEAT_for_Godot/wiki/How-does-NEAT-work%3F)

### NEAT_usability
Including `/NEAT_usability` is optional, but it provides three useful functions:
- A GUI that consists of a window that shows all currently active species and genomes,
along with a window that provides a graphical representation of neural networks. The
GUI scripts and scenes are stored in `/gui`, the only used gui-texture is found in
`/textures` and the fonts used are to be found in `/fonts`.
- `/standalone_scripts`, which will be discussed in [After training](#After-training).
- `/camera` provides a simple camera for zooming and panning a scene.

### Your own project
With that out of the way, how should you structure your project to include NEAT?

Whichever scene you choose to run NEAT in (I always chose the main scene), it should
be a scene specifically for training NEAT. After you have included the `/NEAT_code`
and/or `NEAT_usability` folders in your resources, you should have a few new classes
in your namespace, because I appended the `class_name` property to every script in
the code folder. A restart of the godot editor is sometimes required for them to
show up.

The only class you will interact with, is the `GeneticAlgorithm` class, which is
stored in the `NEAT_code/ga.gd` file. How it is initialized and used, will be discussed in
[How to train your agents](#How-to-train-your-agents). The `GeneticAlgorithm` instance
should be a child of your chosen training scene. If GUI is enabled, it will also
create a `gui` child, which further has every open window as a child.

The entities you intend to 'AI' with NEAT must be scenes, but this again is explained in
[the next section](#How-to-make-your-players-fit-for-NEAT). They must however be in the
scene tree somewhere, and you should be able to add/remove them easily. In my demo
projects I always placed these entities as children of an easily accessible node.

Lastly, and this is very important- NEAT uses three autoload singletons:
- [params](https://github.com/pastra98/NEAT_for_Godot/wiki/Finding-the-right-parameters):
stores the algorithms parameters
- innovations: a class that is used by several other classes to make the algorithm work,
see the [detailed explanation](https://github.com/pastra98/NEAT_for_Godot/wiki/How-does-NEAT-work%3F)
here.
- utils: provides functionality used throughout the project, most importantly several
randomization functions that generate a new seed every time they are called.

Just add these three singletons in `ProjectSettings->Autoload`, tick the singleton box,
godot will generate uppercase names based on the filenames- leave it like that.

As mentioned before, you can always take a look at the demos, but here is an
illustration of what your scene hierarchy may look like:
```
root
|--- Innovations
|--- Params
|--- Utils
|
|--- TrainingScene
     |-- ga
     |   |-- gui
     |      |-- SpeciesList
     |   
     |-- Level
         |-- StartPosition
             |-- Player1
             |-- Player2
             |-- ...
```

## How to make your players fit for NEAT
From now on I'll be referring to the entity you mean to put intelligence into as
the 'agent body' because this is how I call it in the code. I'm not just calling it
'agent' because that is it's own class, specifically the class that actually connects the
body with the brain.

The agent body then is the thing that acts in your world, it's the car that races around
the track, the bird that flaps, the spaceship that shoots...

The aforementioned 'agent' class automatically generates these agent body instances,
and an array containing all bodies can be attained by calling the `get_curr_bodies()`
on your GeneticAlgorithm instance.

These agent bodies must be scenes, because they are instanced using `instance()`
as can be seen in the `agent.gd` class. It is of course possible to change this,
but I assume that most people will use scenes anyways.

Your bodies must have a script attached that contains these methods:
- `sense() -> Array`: The information you want to feed your network with. 
Must return an array of numbers, for example the distances to the walls of a track,
or the angle required to shoot an enemy... Just make sure that the numbers are not
too big, somewhere inbetween -5 to +5 should probably work fine, but try different
things.
- `act(network_output) -> void`: This uses the networks output to act in the world.
The most obvious way to implement this, is to use the outputs as thresholds for
performing certain actions, eg. if `network_output[0] > 0.5: jump()`. The outputs
range according to your chosen activation_function in the
[params](https://github.com/pastra98/NEAT_for_Godot/wiki/Finding-the-right-parameters).
Sigmoid activation for example gives outputs [0 , 1], tanh [-1 , 1].
- `get_fitness() -> int/float`: Fitness is a measure of how well your agents performed,
and it must always be a positive number (zero is fine). Some examples: _asteroids shot,
time survived, distance driven..._ The more granular your fitness evaluation is, the
better your chances of evolving functioning agents will be. Fitness is evaluated once
a generation is over, so you may want to track it as a variable in your agent body.

The other requirement to agent bodies is that they must emit a simple `death` signal
if they die or have reached a certain goal. For example the lander demo uses landers
that emit a `death` signal if they land successfully or if they crash. What matters
is that as soon as this signal is emitted, the `get_fitness()` function is called.
You don't have to connect this signal yourself, this is managed by the agent class.

One last thing, I have implemented a 'highlighter' script, that draws a circle around
your bodies. This currently only works in 2D, so if you're using this for a 3D game,
you can turn the highlighter off in the 
[params](https://github.com/pastra98/NEAT_for_Godot/wiki/Finding-the-right-parameters)
class.

### some tips
- NEAT has a better chance of finding good network topologies if there are fewer 
inputs and outputs. Especially keeping the number of outputs an agent can perform
as low as possible seems to be very helpful.
- If you use a lot of inputs, experiment with `num_initial_links` in `params`. I
found that it keeping it at roughly half of your inputs works well, but try it out
yourself.
- Turn off collisions between your bodies while you're still training - provided 
that they all start at the same location (as do my landers and cars).
- Keep your agent body scenes as simple as possible, to allow training as many agents
as possible at the same time. E.g. by limiting the number of colliders for example.

_You can always reference the
[lander.gd](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/lunar_lander/Lander/lander.gd),
[car.gd](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/cars/car/car.gd) and
[xor_tester.gd](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/cars/car/car.gd)
scripts to see what an agent body should look like._

## How to train your agents
As mentioned before, you interact with NEAT using the GeneticAlgorithm class. The way
I have set up NEAT in all of the demos is to attach a script to the `TrainingScene`
that runs as a main script and initializes GeneticAlgorithm (abbreviated as ga).

Take a look at the main scenes of the 3 demos:
- [car_main](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/cars/car_main.gd)
- [lander_main](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/lunar_lander/lander_main.gd)
- [xor_main](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/xor/xor_main.gd)

They all follow a similar pattern, which I will lay down here.

### Initializing GeneticAlgorithm
Because GeneticAlgorithm is a registered class in the namespace, you can simply
make a new instance without providing a path to the script with `GeneticAlgorithm.instance()`.
Here's the arguments you need to pass to it:

1. The number of inputs to the networks you wish to train (= size of array returned
   by `agent_body.sense()`)
2. The number of outputs the network will give (= size of the array given as
   an argument to `agent_body.act()`).
3. The path to your `agent_body` scene.
4. If a gui node should be instanced. Set this to false if you don't include `NEAT_usability`
   in your projects resources.
5. custom_params_name (can be omitted). Set this to the (string) name of your params file.
   Params is the singleton class that holds configurable parameters used by all the
   scripts in `/NEAT_code`, detailed info about them can be found
   [here](https://github.com/pastra98/NEAT_for_Godot/wiki/Finding-the-right-parameters).
   As soon as you have initialized GeneticAlgorithm once, a json file called
   `Default.json` can be found in your `user://YourProjectName/param_configs` folder.
   The values stored in the json are the ones that are the variable values in the
   `/NEAT_code/params.gd` source code. If you want to try different parameters, you
   can copy/rename this file and change the values there, instead of touching the
   source code. If you want to load params stored in a json, just provide the name
   of the config as an argument, without the `.json` extension.

### Placing the Agent bodies in the scene
### Letting the AI take control over your agents
(ga.next_timestep())
### Starting a new generation
### Stopping the GeneticAlgorithm once you're done

## How to use the GUI

## After training