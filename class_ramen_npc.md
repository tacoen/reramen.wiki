# ramen_npc
Base: [[class_ramen_extendable]]

### create_sideimage

*Syntax and default parameters:*

``` python
obj.create_sideimage(img,temp_img,tag,cut=None)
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

### setup_phone

*Syntax and default parameters:*

``` python
obj.setup_phone(fordig=None,sideimg_dir=None)
```


---

Generated Time: 06/01/20 10:23:23

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]