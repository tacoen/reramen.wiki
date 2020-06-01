# Ramen

Renpy According Me, a modular approach.
It is renpy framework to help you creating of visual novel game.

* [[Function/Class|index]]
* [[Ramen Framework|info-ramen]] and [[Store Module|info-storemodule]]

## Modular Approach

In Chapter I/Main Game

``` python

    place = ramen_scene('place')
	rina = ramen_npc('rina')

```

Function, Scene, and npc pose/sprite added in Chapter II

``` python

    register_plugins(
        type='episodes',
        title="Extending Demo",
        build=True,
    )

	place.extend
	rina.extend()
	
```

### Note

All markdown files were generated from inside the project (semi-live documentaion).
