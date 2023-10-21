# Multiple health bars
To achieve this mechanic you can simple add multiple health components as childs on the target node and create a basic chain responsibility logic using the died signal. This is a very basic example and we recommend that you adapt it to your needs if they are a little more complex, we just want to give you a basic idea.

```py
@onready var health_component = $HealthComponent as GodotParadiseHealthComponent
@onready var health_component2 = $HealthComponent2 as GodotParadiseHealthComponent
@onready var health_component3 = $HealthComponent3 as GodotParadiseHealthComponent

var life_bars := [health_component, health_component2, health_component3]

func _ready():
	life_bars.back().died.connect(on_life_bar_consumed)
	
func on_life_bar_consumed():
	var last_life_bar = life_bars.pop_back()

	## Continue the logic...
```