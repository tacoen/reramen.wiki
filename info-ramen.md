# Ramen Framework 

Ren'Py According Me. a [[Ren'Py|https://www.renpy.org/]] framework for visual novel base game creations.

As a framework Ramen utilize and organize Ren'Py persistent data and Store Variable in a concept to make the game more faster and smaller savegame size.

## Persistent data
	
Ref: https://www.renpy.org/doc/html/persistent.html

* Persistent data should only store variables (quality comparison)!
* All persistent data was keep in `config.save_directory`. While not None; ramen will not define it, until you delete your persistent data on your *Launcher*. If you had tons of variables, the define process will be skipped
if it already being defined earlier from the past run. To force it to be defined everything the game run use `ramen.dev=True`.
* This idea came when I debug the huge Ren'Py's savegame files, and find many unchanged variables. It's came clear to me that savegame files should only store game progres and some settings; not the game or interface definitions.

### Enviroment (pe)

All persistent data for Ramen's enviroment store in `pe`, So it's a good store point like:

``` python
pe = ramen_persistent('env')
pe.time_word = ['Midnight','Morning','Noon','Evening','Night']

def time_word(n):
	return pe.time_word[n]
	
n = 2
n += 1
time_word(n)
```

* ['Midnight','Morning','Noon','Evening','Night'] willl be defined in persistent data
* `n` when changed will be store in savegame if you save it. 

### GUI Theme (pt)

``` python
pt = ramen_persistent('theme')
pt.nav_background="#112"
pt.font_text=pe.theme_path+'fonts/WorkSans-Regular.ttf'
```

* As you see, we seperated theme data and enviroment data store, so we could adjust a theme.
* This separations give an options to make and ship a new theme.
	
## MultiPersistent

Ren'Py persistent data including Multi Persistent data that keep inside `config.save_directory` using
the given `domain/uri` address.

``` python
mc = ramen_multipersistent('mc')
mc.money = 102
mc.money += 898
```

* mc.money will be the same in other games that being released using the same `domain/uri`

Its a best store point for **character progress** and/or **univers enviroment** for yours games if you need a multi episode release, like "chapter 1, chapter 2" etc.

## Store Variable

Store variables may be changed at any time. If a store variable is changed after the game has started, it will be be saved and loaded by the save system, and rolled-back when rollback occurs.

* For store variables that control its function:  https://www.renpy.org/doc/html/store_variables.html

### ramen

Ramen store its function and control under `ramen`

``` python
ramen.objects = {}    
ramen.items=object()
ramen.seed = datetime.timedelta(0, 0)

```

### character

I would like set character as a persistent data but a persistent data must support equality comparison. So use `character` storemodule instead.

``` python
define character.sysd =Character('',window_background="#0000",what_xalign=0.5)

label start:
    sysd "Made with Ren'Py [renpy.version_only]"
```

* `npc` and `player` use character store module


Generated Time: 05/29/20 22:51:47

<small>Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]] -- This program contains free software under a number of licenses, including the MIT License and GNU Lesser General Public License. A complete list of software, including links to full source code, can be found {a=https://www.renpy.org/l/license}here{/a}.</small>