# Known Error

and how to workarround it

## Avoid object when its readed as Nonetype by savelog

When encounter reload error:

``` python
    $ action_shortcut({
        'storage':{
            'text':'Storage',
            'icon':'ico-archive',
            'action':[Show('inventory_ui',inv=storage)]
            },
        })
```

It's because `storage` object wasn't recorded at savelog, savelog shown NoneType.

It's only happened when config.develop = True.

### Work arround:

``` python

    screen inventory_storage():
	use inventory_ui(storage)
	
    $ action_shortcut({
        'storage':{
            'text':'Storage',
            'icon':'ico-archive',
            'action':[Show('inventory_storage')]
            },
        })
```

Generated Time: 05/29/20 22:51:47

<small>Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]] -- This program contains free software under a number of licenses, including the MIT License and GNU Lesser General Public License. A complete list of software, including links to full source code, can be found {a=https://www.renpy.org/l/license}here{/a}.</small>