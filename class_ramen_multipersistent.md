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


### save

*Syntax and default parameters:*

``` python
obj.save()
```


---

Generated Time: 06/25/20 22:35:00

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]