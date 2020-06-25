# ramen_util

### arrayize

*Syntax and default parameters:*

``` python
obj.arrayize(array,length,default=None)
```


### capcap

*Syntax and default parameters:*

``` python
obj.capcap(title)
```


### character

*Syntax and default parameters:*

``` python
obj.character(id,name=None,**kwargs)
```

Define character

### create_items

*Syntax and default parameters:*

``` python
obj.create_items(key,**kwargs)
```


### cycle

*Syntax and default parameters:*

``` python
obj.cycle(current,array)
```


### ezfile

*Syntax and default parameters:*

``` python
obj.ezfile(file,nonevalue=None,ext=(u'.webp', u'.png', u'.jpg'))
```

Get [file] within [ext] selection or return nonevalue

``` python
obj.ezfile( "some/body", Color("#999"))
```

* Search for `some/body` ('.webp', '.png', '.jpg')
* if `some/body` not loadable, return Color("#999")
* by default extension to search is `pe.ext_img`

#### File Extension:

* pe.ext_img = ('.webp', '.png', '.jpg')
* pe.ext_txt = ('.json', '.txt')
* pe.ext_snd = ('.ogg', '.mp3', '.wav')

### ezfind

*Syntax and default parameters:*

``` python
obj.ezfind(file,ext=image,path=None)
```

``` python
ramu.ezfind('theme_song','sound')
```

Search for 'theme_song' ('.ogg', '.mp3', '.wav') in sortorder:
* path
* pe.title_path
* pe.theme_path+'audio/'
* pe.audio_path

``` python
ramu.ezfind('game','image')
```

Search for 'game' ('.webp', '.png', '.jpg') in sortorder:
* path
* pe.title_path
* pe.theme_path+'gui/'
* pe.image_path

### file_info

*Syntax and default parameters:*

``` python
obj.file_info(file)
```

Get and extract the file information of the file as dict.

``` python:
    info = ramu.file_info("e:/yourproject/game/npc/girls_of_90/alpha/lucy smile.webp")
```

* info.file = lucy smile.webp
* info.name = lucy smile
* info.ext = png
* info.dir = npc/girl_of_90
* info.path = alpha

Note: `dir` and `path` doesn't had trailing slash.

### file_write

*Syntax and default parameters:*

``` python
obj.file_write(file,sts)
```


### files

*Syntax and default parameters:*

``` python
obj.files(dir=False,key=False,ext=False)
```

Return file list from `persisten.files`

``` python
    file = ramu.files(['gui','img'],'bar','png')
```

* return files inside 'gui/' and 'img/' which has 'bar' in filename(including his path), and end with 'png'
* ramen's framework work best with namespaces in mind.

### gain

*Syntax and default parameters:*

``` python
obj.gain(m,src,ret=False)
```


### getdir

*Syntax and default parameters:*

``` python
obj.getdir()
```


### globalcheck

*Syntax and default parameters:*

``` python
obj.globalcheck(what)
```

Check where if [what] is in globals. Sometimes [what] retrieve from multipersistent, this to check whenever [what] came from this game or not.

### hline

*Syntax and default parameters:*

``` python
obj.hline(size,color=#fff)
```


### img_hover

*Syntax and default parameters:*

``` python
obj.img_hover(img,hover_color=None,size=(100, 100))
```


### imgexpo

*Syntax and default parameters:*

``` python
obj.imgexpo(tag=None,what=size)
```


### invertColor

*Syntax and default parameters:*

``` python
obj.invertColor(hexColor)
```


### json_file

*Syntax and default parameters:*

``` python
obj.json_file(file)
```


### json_write

*Syntax and default parameters:*

``` python
obj.json_write(file,data)
```


### kdict

*Syntax and default parameters:*

``` python
obj.kdict(**kwargs)
```


### label_callback

*Syntax and default parameters:*

``` python
obj.label_callback(name,abnormal)
```


### limits

*Syntax and default parameters:*

``` python
obj.limits(value)
```


### makeobj

*Syntax and default parameters:*

``` python
obj.makeobj(args,**kwargs)
```


### menuof

*Syntax and default parameters:*

``` python
obj.menuof(label,screen=choice,exitword=Done,void=None,**condition)
```


### mouse

*Syntax and default parameters:*

``` python
obj.mouse()
```

Get Mouse pos, return (x,y)

### nice_cash

*Syntax and default parameters:*

``` python
obj.nice_cash(n)
```


### nicenaming

*Syntax and default parameters:*

``` python
obj.nicenaming(name,prefix,suffix)
```


### npc

*Syntax and default parameters:*

``` python
obj.npc(npc_id,what)
```


### pay

*Syntax and default parameters:*

``` python
obj.pay(m,src,ret=False)
```


### random_color

*Syntax and default parameters:*

``` python
obj.random_color(lo=0,hi=255)
```

Return random hex Color

### random_files

*Syntax and default parameters:*

``` python
obj.random_files(dir=False,key=False,ext=(u'.webp', u'.png', u'.jpg'))
```


### random_int

*Syntax and default parameters:*

``` python
obj.random_int(min=0,max=100)
```


### random_of

*Syntax and default parameters:*

``` python
obj.random_of(array)
```


### safestr

*Syntax and default parameters:*

``` python
obj.safestr(name)
```


### select

*Syntax and default parameters:*

``` python
obj.select(key,list)
```


### sfx

*Syntax and default parameters:*

``` python
obj.sfx(file,path=None,channel=sound,**kwargs)
```


### shuffle

*Syntax and default parameters:*

``` python
obj.shuffle(array)
```


### talk

*Syntax and default parameters:*

``` python
obj.talk(**kwargs)
```

Let npc and mc do a chat.

### Keyword arguments:

| # | Key | Description |
| --- | --- | --- |
| 0 | npc_id | npc.id to talk with |
| 1 | what | json topic / label |
| 2 | type | json or label |
| 3 | prefix | topic id / label prefix |

#### Using Label

``` python
$ ramu.talk(npc_id='rita',what='chat',type='label')
```

Make a phone talk using label (fallback):

* `if exist` rita_chat
* `if exist` chat

``` python

label rita:
    ...
    label .onphone_chat:
        rita "Let's chat!"
        mc "Ok!"
        return

```

#### Using Json file

``` python
$ ramu.talk(npc_id='rita',what='conversation1',type='json')
```

* file chat.json must on rita npc's path,
* `rita.json` must return that file
* if no prefix suplied, the line will be randomize
* In pairing. First Sayer is NPC, followed by MC. '' are muted.

``` chat.json

{
    "1": ["[mc_name]? Hello", "Yes, [rita.name].",  "See ya!", "Ok." ],
    "2": ["What?", "Uh Nothing!" ],
    "3": ["Hello","", "Say something...","","No?" ],
}

```

you can validate the JSON on : https://jsonlint.com/

### trait

*Syntax and default parameters:*

``` python
obj.trait(which,value)
```


### uid

*Syntax and default parameters:*

``` python
obj.uid()
```

Return Next Unique id for object creations.

---

Generated Time: 06/25/20 22:35:01

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]