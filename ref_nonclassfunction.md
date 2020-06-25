# Non Class Function

## Event
File: `ramen/200-events.rpy`

  Return event from `ramen.events` by their id.

---

## Plugin
File: `ramen/300-plugins.rpy`

  Load plugins-information

---

## action_shortcut
File: `plugins/hud/shortcut.rpy`

  Forget imagemap, use shortcut!

``` python
$ action_shortcut ({
    'Enter Motel':{'icon':'log-in','action':Jump('lovemotel.inside')},
    'Town Map':{'icon':'ico-map','action':Call('townmap')}
})
```

---

## collector
File: `plugins/rds/_define.rpy`

---

## door
File: `test/e1/test.rpy`

---

## font_uitag
File: `theme/function.rpy`

---

## ico
File: `theme/icons/icons.rpy`

  Translate Ramen Icon Webfont, see demo.html in the 'theme\icons' for the list

---

## icon_tag
File: `theme/icons/icons.rpy`

  put icons as renpy text_tag

``` python
e " {icon=alert} Warning "
```

---

## inv_resnotify
File: `plugins/inventory/inventory-screen.rpy`

---

## item
File: `ramen/200-item.rpy`

  Return item from `ramen.items` by their id.

---

## labeloc
File: `plugins/inventory/inventory-screen.rpy`

---

## modal_display
File: `theme/element/modals.rpy`

  show `modal_display` screen with keyword arguments.

``` python
    $ modal_display(text='show me some text', title='Information',showtitle=True,align=(0.5,0.5)):
```

---

## modal_input
File: `theme/element/modals.rpy`

  call `modal_input` screen with keyword arguments.

``` python
$ res = modal_input(prompt="Your name",default=mc.name,size=(380,150),padding=(16,16,16,32))
e "Hi! [res]."
```

Accepted argument:

* default = 'string'
* prompt = 'string'
* size = (w,h)
* padding = (l,t,r,b)
* align = (xpos,ypos)
* title = 'string'
* showtitle = False
* closebutton = True

---

## notify_ico
File: `theme/element/notify.rpy`

  Notify with icon

``` python:
    $ notify_icon('You see notification with icon','logo-ramen')
    $ renpy.notify("You see renpy default notification.")
```

---

## ramen_plugins_build
File: `ramen/300-plugins.rpy`

---

## rtextformat
File: `plugins/rds/_define.rpy`

---

## scene_map
File: `ramen/200-scene-map.rpy`

---

## showimg
File: `plugins/rds/etc.rpy`

---

---

Generated Time: 06/25/20 22:35:01

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]