# ramen_inventory
Base: [[class_ramen_object]]
### init

*Syntax and default parameters:*

``` python
obj = ramen_inventory(id=None,**kwargs)
```


### add

*Syntax and default parameters:*

``` python
obj.add(item)
```


### cart

*Syntax and default parameters:*

``` python
obj.cart(item,add=True)
```


### drop

*Syntax and default parameters:*

``` python
obj.drop(item_id)
```


### has

*Syntax and default parameters:*

``` python
obj.has(item_id)
```


### item

*Syntax and default parameters:*

``` python
obj.item(item_id,dict=False)
```


### sell

*Syntax and default parameters:*

``` python
obj.sell(item_id,use_ramen=False)
```


### transfer

*Syntax and default parameters:*

``` python
obj.transfer(item_id,dst_id)
```


### use

*Syntax and default parameters:*

``` python
obj.use(item_id,use_ramen=False)
```

Will return array:

| index | type | what |
| --- | --- | --- |
| 0 | string | item.name/text, None if empty |
| 1 | boolean | deduced |
| 2 | boolean | depleted |
| 3 | tuple | (what,value), False is no effect |

``` python
res = pocket.use('coke', True)

> ramen.res
> [ 'fakecola consumed', True, False, ('energy',3) ]
```

---

Generated Time: 05/30/20 17:58:57

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]