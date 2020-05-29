# ramen_phonecall

### cb_dialing

*Syntax and default parameters:*

``` python
obj.cb_dialing(event,interact=False,**kwargs)
```

Provide callback function for `phone_dialing`.

### cb_hangup

*Syntax and default parameters:*

``` python
obj.cb_hangup(event,interact=False,**kwargs)
```

Provide callback function for `phone_hangup`.

### incoming

*Syntax and default parameters:*

``` python
obj.incoming(npc_id,what=None,type=label,prefix=False,side=oncall,transform=<ATL Transform 5a86f90 (u'game/ramen/000-common.rpy', 30)>)
```

See: phonecall.talk

``` python
$ phonecall.incoming('rita','chat','json')
```

### outcoming

*Syntax and default parameters:*

``` python
obj.outcoming(npc_id,what=None,type=label,prefix=False)
```

See: phonecall.talk

``` python
$ phonecall.outcoming('rita','chat')
```

### talk

*Syntax and default parameters:*

``` python
obj.talk(npc_id,what=None,type=label,prefix=False,side=oncall,transform=<ATL Transform 5a86f90 (u'game/ramen/000-common.rpy', 30)>)
```

``` python
$ phonecall.talk('rita','chat','json','01','oncall',ramen_lb)
```

### Keyword arguments:

| # | Key | Description |
| --- | --- | --- |
| 0 | npc_id | npc.id to talk with |
| 1 | what | json topic / label |
| 2 | type | json or label |
| 3 | prefix | topic id / label prefix |
| 4 | side | side image template |
| 5 | transform | atl to use by side image |

See: ramen_util.talk

Generated Time: 05/29/20 22:51:47

<small>Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]] -- This program contains free software under a number of licenses, including the MIT License and GNU Lesser General Public License. A complete list of software, including links to full source code, can be found {a=https://www.renpy.org/l/license}here{/a}.</small>