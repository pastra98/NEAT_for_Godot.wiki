_This page will be expanded as soon as I have conducted enough experiments to share
good tips. For now, I recommend reading the comments of the `params.gd` source file._

# Changing parameters
If you don't provide an argument for `custom_params_name` when initializing a new
`GeneticAlgorithm`, the parameters from the source code are used. I recommend going
to `user://YourProjectName/param_configs` and duplicating the `Default.json` file.

You can then rename this config, and change parameters there. Just make sure to load
them by providing the name of the config (without the .json extension) as an argument
to `GeneticAlgorithm.new()`.

# Parameters worth experimenting with
_This is just a list of settings that might be worth a look, please read the source
code for further information. I will append some tips and best practices once I
have collected more experience._
- `num_initial_links`: Increasing the number of initial links can sometimes help the neural networks converge quicker on a solution, e.g. in the car race scenario.
- `asex_prob`
- `prob_add_neuron`
- `prob_add_link`
- `prob_add_loop_link`
- `prob_add_direct_link`
- `prob_weight_mut`
- `prob_activation_mut`
- `chain_threshold`
- `w_range`
- `prob_weight_replaced`
- `weight_shift_deviation`
- `activation_shift_deviation`
- `enough_gens_to_change_things`
- `allowed_gens_no_improvement`
- `old_age`
- `curr_activation_func`

_Paul Straberger, 2020_