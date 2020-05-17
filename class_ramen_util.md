# ramen_util

### character

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.character(id,name=None,**kwargs)
```

Define character

### cycle

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.cycle(current,array)
```


### ezfile

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.ezfile(file,ext=(u'.webp', u'.png', u'.jpg'))
```


### ezfile2

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.ezfile2(file,default=<Color #00001199>,ext=(u'.webp', u'.png', u'.jpg'))
```


### file_info

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.file_info(file)
```

Get and extract the file information of the file as dict.

``` python:
    info = ramu.file_info("e:/yourproject/game/npc/girls_of_90/alpha/lucy smile.png")
```

* info.file = lucy smile.png
* info.name = lucy smile
* info.ext = png
* info.dir = npc/girl_of_90
* info.path = alpha

Note: `dir` and `path` doesn't had trailing slash.

### file_write

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.file_write(file,sts)
```


### files

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.files(dir=False,key=False,ext=False)
```

Return file list from `persisten.files`

``` python
    file = ramu.files(['gui','img'],'bar','png')
```

* return files inside 'gui/' and 'img/' which has 'bar' in filename(including his path), and end with 'png'
* ramen's framework work best with namespaces in mind.

### getdir

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.getdir()
```


### hline

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.hline(size,color=#fff)
```


### img_hover

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.img_hover(img,hover_color=None,size=(100, 100))
```


### invertColor

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.invertColor(hexColor)
```


### json_file

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.json_file(file)
```


### json_write

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.json_write(file,data)
```


### labelcallback

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.labelcallback(name,abnormal)
```


### limits

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.limits(value)
```


### makeobj

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.makeobj(args,**kwargs)
```


### mouse

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.mouse()
```

Get Mouse pos, return (x,y)

### nice_cash

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.nice_cash(n)
```


### nicenaming

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.nicenaming(name,prefix,suffix)
```


### npc

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.npc(npc_id,what)
```


### random_color

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.random_color(lo=0,hi=255)
```

Return random hex Color

### random_int

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.random_int(min=0,max=100)
```


### random_of

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.random_of(array)
```


### safestr

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.safestr(name)
```


### sfx

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.sfx(file,path=None,ext=(u'.ogg', u'.mp3', u'.wav'),**kwargs)
```


### talk

<span style='color:red'>**Syntax and default parameters:**</span>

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
$ ramu.talk('rita','chat','label','phone')
```

Make a phone talk using label (fallback):

* `if exist` rita.phone_chat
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
$ ramu.talk('rita','chat','json')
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

### uid

<span style='color:red'>**Syntax and default parameters:**</span>

``` python
obj.uid()
```

Return Next Unique id for object creations.

---

(*) Generated by ramen_documentation with developer options enable