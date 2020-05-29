# ramen_multipersistent
Base: [[class_ramen_object]]

ramen_mutlipersistent is renpy multi persistent store for ramen's game progress.

A chracter universe of the GAME_URI.

``` python
multipersistent = MultiPersistent('tacoen.itch.io')

mc.stat = ramen_multipersistent('stat')
mc.stat.vital = 9
```

* multipersistent equal MultiPersistent(GAME_URI)
* mc.stat.vital equal multipersistent.__dict__['stat']['vital']

### init

*Syntax and default parameters:*

``` python
obj = ramen_multipersistent(id=None,**kwargs)
```


### _get

*Syntax and default parameters:*

``` python
obj._get(key)
```


### _set

*Syntax and default parameters:*

``` python
obj._set(key,value)
```


Generated Time: 05/29/20 22:51:47

<small>Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]] -- This program contains free software under a number of licenses, including the MIT License and GNU Lesser General Public License. A complete list of software, including links to full source code, can be found {a=https://www.renpy.org/l/license}here{/a}.</small>