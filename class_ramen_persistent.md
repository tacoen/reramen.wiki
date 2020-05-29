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

Generated Time: 05/29/20 22:51:47

<small>Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]] -- This program contains free software under a number of licenses, including the MIT License and GNU Lesser General Public License. A complete list of software, including links to full source code, can be found {a=https://www.renpy.org/l/license}here{/a}.</small>