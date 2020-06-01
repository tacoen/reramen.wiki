# ramen_persistent
Base: [[class_ramen_object]]

Ramen_persistent is renpy persistent store for ramen's game enviroment.

``` python
pe = ramen_persistent('env')
pe.font = 'dejavu.ttf'
```
* pe.font equal persistent.ramen['env']['font']

### init

*Syntax and default parameters:*

``` python
obj = ramen_persistent(id=None,**kwargs)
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

Only Set if ramen.dev is True

---

Generated Time: 06/01/20 10:23:23

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]