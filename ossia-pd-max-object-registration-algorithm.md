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

When adding a new `ossia.remote` in the patcher, it will look for a node to register to.
If it a a global address as argument, it will look it such a device exists (either local or remote device), if yes, it will look for the node and register to it. If the node doesn't exists it registers to device's `on_parameter_created()` callback and will register to the parameter once it's created. Then it is disconnected from the callback and connects to `on_parameter_removed()` callback instead.

If it uses some pattern matching in name. It connects to relevant device, if there is no, a new device will trigger a new registration process on it. And it connects to `on_paramter_created()` callback and connect to matching nodes upon creation.

If it uses relative or absolute address, it will look for the parent ossia.remote/ossia.device and look in that device. For relative address it should build the path to parent by iterating through all parent `ossia.model/view`.

When opening a patcher, `ossia.remote` doesn't register itself : it waits for top most parent patcher that have not been loadbanged yet to trigger a registration process.

When adding an `ossia.model` or `ossia.view`, it should register all children `ossia.remote` with relative address because their path might have changed.