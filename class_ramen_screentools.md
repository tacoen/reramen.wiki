# ramen_screentools

### hide

*Syntax and default parameters:*

``` python
obj.hide(whats)
```


### notify

*Syntax and default parameters:*

``` python
obj.notify(msg,icon=circle-check)
```


### overlay

*Syntax and default parameters:*

``` python
obj.overlay(imgs)
```

add overlays image to layer 'master'

``` python
    rascr.overlay([
        [rstreet.overlay['vadd'],(0.0,0.0),(120,220)],
        [rstreet.overlay['car'],(0.0,1.0),(20,20)],
        ['flat/overlay/car.webp',(0.0,1.0),(60,620)],

    ])
```

### story_skiper

*Syntax and default parameters:*

``` python
obj.story_skiper(label,text=Skip)
```


---

Generated Time: 06/25/20 22:35:01

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]