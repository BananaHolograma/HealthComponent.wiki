Incorporate this component as a child node in the location where you intend to implement life and damage mechanics. Simply define the initial values you wish to assign to this component.

![health-component-add](https://github.com/GodotParadise/HealthComponent/blob/main/images/health-component-child-node_add.png)
- - -
![health-component-added](https://github.com/GodotParadise/HealthComponent/blob/main/images/health-component-child-node.png)

# _Ready()
When this component becomes ready in the scene tree, a series of steps are carried out:

1. Ensure that the current health does not exceed the maximum health.
2. Set up the health regeneration timer.
3. Set up the invulnerability timer.
4. If the health regeneration per second exceeds zero, activate health regeneration.
5. Establish a connection to its own `health_changed` signal. Whenever the health changes, this signal is triggered. If health regeneration is enabled, it is also triggered, and if the current health reaches zero, a `died` signal is emitted.
6. Establish a connection to its own `died` signal. Once this signal is emitted, the built-in timers within the component are halted.
