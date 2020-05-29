# ramen_npc
Base: [[class_ramen_extendable]]

### create_sideimage

*Syntax and default parameters:*

``` python
obj.create_sideimage(img,temp_img,tag,cut=phone-)
```


### define_byfile

*Syntax and default parameters:*

``` python
obj.define_byfile()
```


### init

*Syntax and default parameters:*

``` python
obj.init(id=None,**kwargs)
```


### reinit

*Syntax and default parameters:*

``` python
obj.reinit()
```


### relation

*Syntax and default parameters:*

``` python
obj.relation(what=None,point=None)
```

Set/get npc relation stat to main character

``` python
mia.relation('love',10)
mia.relation('obedience',3)

>mia.relation()
{'love':10,'obedience':3}

```

### relation_dict

*Syntax and default parameters:*

``` python
obj.relation_dict(**kwargs)
```

Set npc relation to main character using keyword arguments

```python
mia.relation_dict(like=8,hate=3)

>mia.relation()
{'love':10,'obedience':3,'like':8,'hate':3}

```

### set_phonenum

*Syntax and default parameters:*

``` python
obj.set_phonenum(fordig=None)
```


Generated Time: 05/29/20 22:51:47

<small>Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]] -- This program contains free software under a number of licenses, including the MIT License and GNU Lesser General Public License. A complete list of software, including links to full source code, can be found {a=https://www.renpy.org/l/license}here{/a}.</small>