_This page aims to explain how you can use NEAT for your own godot projects, and
what you should watch out for, when using it._

# Basic project structure
The two folders you'll need from this repository are `/NEAT_code` and `/NEAT_usability`.
The `/demos` folder should provide examples of how NEAT can be used, but it contains
no code used in the library
(see
[this page](https://github.com/pastra98/NEAT_for_Godot/wiki/About-the-included-demos...)
for further explanations).

## NEAT_code
The most important folder is of course `/NEAT_code`, it contains everything that is
required to run the algorithm. How the algorithm works, and what each file (=class)
does is explained in detail in the page
[How does NEAT work?](https://github.com/pastra98/NEAT_for_Godot/wiki/How-does-NEAT-work%3F)

## NEAT_usability
Including `/NEAT_usability` is optional, but it provides three useful functions:
- A GUI that consists of a window that shows all currently active species and genomes,
along with a window that provides a graphical representation of neural networks. The
GUI scripts and scenes are stored in `/gui`, the only used gui-texture is found in
`/textures` and the fonts used are to be found in `/fonts`.
- `/standalone_scripts`, which will be discussed in [After training](#After-training).
- `/camera` provides a simple camera for zooming and panning a scene. Totally optional.

## Your own project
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

# How to make your players fit for NEAT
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

## some tips
- NEAT has a better chance of finding good network topologies if there are fewer 
inputs and outputs. Especially keeping the number of outputs an agent can perform
as low as possible seems to be very helpful.
- If you use a lot of inputs, experiment with `num_initial_links` in `params`. I
found that it keeping it at roughly half of your inputs works well, but try it out
yourself.
- Turn off collisions between your bodies while you're still training - provided 
that they all start at the same location (as do my landers and cars).
- Keep your agent body scenes as simple as possible, to allow training as many agents
as possible at the same time. E.g. by limiting the number of colliders.

_You can always reference the
[lander.gd](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/lunar_lander/Lander/lander.gd),
[car.gd](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/cars/car/car.gd) and
[xor_tester.gd](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/cars/car/car.gd)
scripts to see what an agent body should look like._

# How to train your agents
As mentioned before, you interact with NEAT using the GeneticAlgorithm class. The way
I have set up NEAT in all of the demos is to attach a script to the `TrainingScene`
that runs as a main script and initializes GeneticAlgorithm (abbreviated as ga).

Take a look at the main scenes of the 3 demos:
- [car_main](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/cars/car_main.gd)
- [lander_main](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/lunar_lander/lander_main.gd)
- [xor_main](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/xor/xor_main.gd)

They all follow a similar pattern, which I will lay down here.

## Initializing GeneticAlgorithm
Because GeneticAlgorithm is a registered class in the namespace, you can simply
make a new instance without providing a path to the script, using `GeneticAlgorithm.instance()`.
Here's the arguments you need to pass to it:

1. The number of inputs to the networks you wish to train (= size of array returned
   by `agent_body.sense()`)
2. The number of outputs the network should give (= size of the array given as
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
   The values stored in the json are the variable values in the `/NEAT_code/params.gd`
   source code. If you want to try different parameters, you can copy/rename this
   file and change the values there, instead of touching the source code. If you
   want to load params stored in a json, just provide the name of the config as an
   argument, without the `.json` extension.

## Placing the Agent bodies in the scene
Before the bodies can interact with the environment, they must of course be in the
scene tree. In all of my demos I have included a `place_bodies()` function in the main
script, that adds the bodies somewhere in the scene, e.g. `$Track/Start`. You also should
probably remove the old bodies once a new generation is started.

As stated before, the `Agent.gd` class uses the agent_body_path that you pass to the
GeneticAlgorithm to make instances of your agent body scene itself. Every generation
the GeneticAlgorithm generates as many agent body scenes as specified in
`Params.population_size`. After every generation you should call `ga.get_curr_bodies`
to get an array of all agent bodies, and place them in the scene.

## Letting the AI take control over your agents
The AI takes control over the body scene using the `Agent` class. The
`Agent.process_inputs()` method does the following:
1. Get the sensory information from the body by calling `body.sense()`
2. Feed the sensory information as inputs to the neural net using `network.update()`
3. Passing the networks output to `body.act()`

Every alive `Agent` receives a call to the `process_inputs()` method when
`ga.next_timestep()` is called (currently not multithreaded). I recommend calling
`next_timestep()` in fixed intervals, specifically during the `_physics_process()`
callback, and tracking the `delta` time, to update the agents once a fixed amount
of time is reached (e.g. every 0.5 seconds).

This covers almost everything that needs to be done to run the GeneticAlgorithm.
The last important step is starting a new generation.

## Starting a new generation
If you want to actually improve your agents, they must 'breed' every once in a while.
This is done using `ga.next_generation()`. Every time you feel like enough of the
current agents have demonstrated their skills, and are ready to be evaluated (or they
have already been evaluated because they have died), you should start a new generation.

I think I should emphasize here that the **agents don't really learn anything while
they are alive**. This differentiates genetic algorithms from most other kinds of
reinforcement learning. The only way to improve is through genetic mutations when
a new generation is birthed.

Therefore you have to decide when it's time to start a new generation. This decision
depends entirely on the way you have set up your training scene. Here are some examples
from my demos:
- The XOR demo is most straightforward: There are four cases that an XOR gate needs
  to solve: [(0,1), (1,0), (1,1), (0,0)]. After the
  [XorTester](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/xor/xor_tester/xor_tester.gd)
  body has computed an output for every case, the fitness is constituted of `4` minus
  the sum of errors. The death signal is then emitted, and once every agent has solved all cases
  (After four calls to `ga.next_timestep()`) the variable `ga.all_agents_dead` turns
  true. After that, a new generation is started.
- The lander demo also calls `next_generation()` once `ga.all_agents_dead` is true.
  This happens once every lander has either crashed or landed- to the GeneticAlgorithm
  it's all the same, the difference lies in the rewards received for either crashing or
  landing. It is ensured that every lander eventually touches down by limiting their fuel.
  But there is also a timer that runs out after a minute (by then, fuel is usually always
  depleted) that starts a new generation. The reason for this is that sometimes landers
  can get stuck without crashing, and this prevents testing a generation for all eternity.
- Lastly, the car demo runs solely on a fixed timer that get's increased every two
  generations or once the first car reaches a checkpoint. This is not ideal, as it
  tends to terminate generations prematurely, or keeps them running for way to long.
  The reason for using a fixed timer is that a lot of cars tend to just move back and
  forth without crashing or doing anything interesting. But because successful cars
  can use this time to drive as far as they can, they will procreate more in the next
  generation.

But again, this really depends on your own setup. I can imagine a last-man-standing
style training, or alternatively starting a new generation once a certain number of
agents have died. This could be achieved using something like
```
if (ga.curr_agents.size() / float(params.population_size)) <= 0.1:
   ga.next_generation()
   place_bodies(ga.get_curr_agents)
```
which uses the size of `curr_agents` to check if 90% of the population have died.

You will likely have to run training a couple of times to figure out all the edge
cases that keep a generation running for ever (I was surprised by how successful
agents are at exploiting the constraints of my training scene).

## Stopping the GeneticAlgorithm once you're done
This depends on when you consider your agents to be 'good enough', but you should
try different fitness functions, parameters, changes to your training scene before
calling it quits. Because all of this essentially depends on random numbers converging
to the right values, it is possible that the third run with the same setup suddenly
works out. If you have found a good setup, it is however almost always guaranteed to
evolve something that works after a varying number of generations every run.

You could implement a button that stops evolution once you're happy with the results
seen on screen (I may incorporate something like this in the GUI at a later point),
but all of my demos use a fitness threshold that must be reached. 

You can access the best agent using the `ga.curr_best` property. Provided it's fitness
has been evaluated (check for this right before starting a new generation) you can
get the fitness property of the agent like this: `ga.curr_best.fitness`. If it exceeds
your target fitness, you can stop calling `next_timestep()` or `next_generation()`
for example by introducing a `pause` boolean in the `_physics_process()` callback.

But what now? By default, none of your agents get saved to disk. How you can use
the evolved networks is covered in the next two sections.

## Saving agents
The `neuralnet.gd` class holds a method called `save_to_json(name: String)`. When
it is called with a name as an argument, it saves the networks configuration in json
format to `user://YourProjectName/network_configs`. This method is usually accessed
through the GUI, by clicking `Save Network` when inspecting a genome (more on that
later). You can of course also call `save_to_json` through code, by accessing the
network class through the agent class: `ga.curr_best.agent.network.save_to_json()`
(Note that `curr_best` is actually a `genome.gd` instance, of which a more detailed explanation can be found [here](https://github.com/pastra98/NEAT_for_Godot/wiki/How-does-NEAT-work%3F)).

An example of calling `save_to_json()` in code can be found in the main script of the
[xor demo](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/xor/xor_main.gd),
in the `end_xor_test()` function.

All saved networks should now be found as json in your `user` folder. On windows,
that is `C:\Users\YourName\AppData\Roaming\Godot\app_userdata\YourProject\network_configs`.
The [next section](#After-training) covers 'resurrecting' them.

## After training
This is where `/NEAT_usability/standalone_scripts/standalone_neuralnet.gd` comes
into play. The script does not use the `class_name` feature, so you have to load
it traditionally. After that, it provides 3 important methods:
- `get_saved_networks()` lists all jsons (without extensions) that are saved. Watch
  out if you have trained agents using a different number of inputs/outputs before,
  those are included in the list, but are of course not usable.
- `load_config(name: String)` loads a saved network (again, just use the name without
  the .json extension). The `standalone_network` instance will now function exactly
  like the network of the agent you saved before.
- `update(input_values: Array)` return an output for the given inputs. You will then
  have to pass this output to your body scenes (cars, spaceships...).

I wanted to give the user the flexibility to use evolved networks by just including
the .json files and `standalone_neuralnet.gd` in the project once training is finished.
Therefore the `Agent` class is not used in the final scene (in fact, it really is
not designed to be used directly by the user). But that's okay, because it is redundant
after training.

You will however have to emulate the `Agent.process_inputs()` method
somehow. Reminder, it's steps have already been described
[here](#-Letting-the-AI-take-control-over-your-agents). I have always used a tiny internal
class to couple the network with the body, see the `CarAgent` class at the bottom
of this
[file](https://github.com/pastra98/NEAT_for_Godot/blob/master/src/demos/cars/race_mode/car_race_main.gd).


One last important thing about using saved networks: make sure that you update the
network using the same time intervals that you used while calling `next_timestep()`
during training.

# How to use the GUI
While you're still training, and `use_gui` was set to true when instancing the GeneticAlgorithm,
you will see one important window: the SpeciesList.

It consists of two item lists, the right one selects a species when clicked, and the
left list then shows all the members of this species. It also provides further information
about the current state of evolution and the selected species, but that's about it.

Once you click a member of a species, a GenomeInspector window is opened, showing
an illustration of the agents network, and the option to save it to disk.

You can move and close both of these types of windows, but thats everything you can
do in the GUI for now. It is still pretty rough around the edges, and I definitely
plan on improving it, and perhaps adding more types of windows (visual statistics
would be nice).

_I hope I have covered everything you need to know to get started using NEAT, more
detailed information can be found in the other wiki pages. Feel free to ask me anything
if you have problems getting this to work, or if you want to share improvements to
the documentation._

_Paul Straberger, 2020_