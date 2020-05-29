# Ramen StoreModule

## ramen.dev

False - To disable developer mode

## ramen.objects

ramen's object listed here used by developer-mode

## ramen.uidnumber

Used to created un-id ramen's object

## ramen.items

Created ItemObject stored here

## ramen.seed 

Gametime's seed store point

## ramen.last_label

last label stored here 

## ramen.labeloc

Label location?

``` python
ramen.labeloc['microwave']=['kitchen','merry_kitchen']

>if ramen.last_label in ramen.labelloc['microwave']:
>	print 'microwave is here'

```

microwave avaliable in at `kitchen` and `merry_kitchen` label

## ramen.cart

Used by inventory/shop cart

## ramen.res = res

Used by inventory notify screen

Generated Time: 05/29/20 22:51:47

<small>Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]] -- This program contains free software under a number of licenses, including the MIT License and GNU Lesser General Public License. A complete list of software, including links to full source code, can be found {a=https://www.renpy.org/l/license}here{/a}.</small>