# [ossia.device]
[ossia.device] register itself on [loadbang( and [register( method call (after loading patch).
It search for child to register, looking at first on [ossia.model] and [ossia.param], then on [ossia.view] and [ossia.remote].
Then it calls `register_node()` on each object with root node as argument.
Then all object register itself on by one.

# [ossia.model]
# [ossia.param]
# [ossia.view]
# [ossia.remote]


