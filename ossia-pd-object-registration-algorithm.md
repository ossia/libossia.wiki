# [ossia.device]
[ossia.device] register itself on [loadbang( and [register( method call (after loading patch).
It search for child to register, looking at first on `[ossia.model]` and `[ossia.param]`, then on `[ossia.view]` and `[ossia.remote]`.
Then it calls `register_node()` on each object with root node as argument.
Then all objects register one by one.

# [ossia.model]

[ossia.model] registers itself when object is created (when opening the patcher or when adding a new object instance). It could also be registered by another object (for instance `ossia.device` or `ossia.model`).

When registering itself, it first look for a parent node to register to with [`obj_register<t_model>(x)` function](#`obj_register(T* x)`-function).
If another object trigs the registration, it passes a node to register to via `register_node(node)` method.

Before creating a new node, we first unregister all child (found with `find_child_to_register()`) then we look for child to register with `find_child_to_register()` (see below) and register them.

When removing an `[ossia.model]` instance, the corresponding `ossia::net::node_base` is deleted, and thus, the `onRemoveCallback()` is called. Each child attached to this node are unregistered and putted in quarantine. Ex-children are registered again **AFTER** the node deletion.

# [ossia.param]

# [ossia.view]

# [ossia.remote]

# `obj_register(T* x)` function
This function search for an `ossia.device` or `ossia.client` instance. If there is no device, registration abord, because everything rely on a root object that defines a device. Then it looks for a parent `ossia.model` or `ossia.view` instance. If there is one, take its node pointer, if not, take the root device node. Then fire caller's `register_node(node)` method to register object to this node.

# `find_child_to_register()` function
This function looks for potential childs to register. It looks for ossia.model/ossia.view and ossia.param/ossia.remote and return a vector of object to register.
