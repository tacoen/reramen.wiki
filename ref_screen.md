
# Screen

### atm-def

File: plugins/atm/atm-def.rpy

 * atm_screen(dir)
 * atm_payment
 * atm_withdrawn
 * atm_takeout
 * atm_mainmenu
 * atm_face(dir)

### ingame-hud

File: plugins/hud/ingame-hud.rpy

 * hud()
 * hud_cash()
 * hud_time()
 * hud_bar()

### shortcut

File: plugins/hud/shortcut.rpy

 * shortcut(text, action, icon, reverse)

### inventory-screen

File: plugins/inventory/inventory-screen.rpy

 * inventory_storage()
 * inventory_hbox(what, value)
 * inventory_detail(inv, item, size, align)
 * inventory_grid(inv, size, align)

### shop-screen

File: plugins/inventory/shop-screen.rpy

 * shop_face(name, inv, size, align, background, counting)
 * shop_cartview(inv, name, size)
 * shop_detail(inv, item, size, align, counting)

### console

File: plugins/rds/console.rpy

 * _console

### etc

File: plugins/rds/etc.rpy

 * showimg(img)
 * rdsa_tools_icons()

### mdmaker

File: plugins/rds/mdmaker.rpy

 * rdsa_tools_md()

### plugins-index

File: plugins/rds/plugins-index.rpy

 * rdsa_tools_plugins()

### screen

File: plugins/rds/screen.rpy

 * ramen_dev_screen()
 * rds_win(obj, obj_type)
 * rds_getasset(obj_type, obj)
 * rds_dictparam(asset)
 * rds_side(obj_type)
 * rds_side_menuitem(t, obj_type)
 * rds_obj_child(obj_type)
 * rds_topbar(title)

### 200-scene-map

File: ramen/200-scene-map.rpy

 * scene_ezmap(buttons)
 * scene_baseimg(obj, scene_img)
 * scene_map()

### 300-plugins

File: ramen/300-plugins.rpy

 * ramen_episodes_menu()
 * ramen_episodes_detail(episode)

### money

File: smartphone/money/money.rpy

 * smphone_apps_money(var, page)

### sms

File: smartphone/msg/sms.rpy

 * smphone_apps_sms(var, page)
 * smphone_apps_sms_list(app, var, page)
 * smphone_apps_sms_reply(app, var, page)
 * smphone_apps_sms_view(app, var, page)

### news

File: smartphone/news/news.rpy

 * smphone_apps_news(var, page)

### relation_define

File: smartphone/relation/relation_define.rpy

 * smphone_apps_relation(var, page)

### smartphone

File: smartphone/smartphone.rpy

 * smphone_window()
 * smphone_ui()
 * smphone_launcher()
 * smphone_viewport(title, hcolor)

### taskme

File: smartphone/task/taskme.rpy

 * smphone_apps_task(var, page)

### about

File: theme/element/about.rpy

 * about()

### choice

File: theme/element/choice.rpy

 * choice(items)
 * vchoice(items)

### common

File: theme/element/common.rpy

 * skip_indicator()

### confirm

File: theme/element/confirm.rpy

 * confirm1(message, yes_action, no_action)

### files

File: theme/element/files.rpy

 * save()
 * load()
 * file_slots(title)

### help

File: theme/element/help.rpy

 * help()
 * keyboard_help()
 * mouse_help()
 * gamepad_help()

### history

File: theme/element/history.rpy

 * 2history()
 * history()

### input

File: theme/element/input.rpy

 * input(prompt)

### main-menu

File: theme/element/main-menu.rpy

 * main_menu()

### mobile

File: theme/element/mobile.rpy

 * quick_menu()

### modals

File: theme/element/modals.rpy

 * modal(screenname, **kwargs)
 * modal_display(**kwargs)
 * modal_input(**kwargs)

### navigation

File: theme/element/navigation.rpy

 * navigation()

### notify

File: theme/element/notify.rpy

 * notify(message)

### nvl

File: theme/element/nvl.rpy

 * nvl_dialogue(dialogue)

### preferences

File: theme/element/preferences.rpy

 * preferences()

### quickmenu

File: theme/element/quickmenu.rpy

 * quick_menu()
 * quick_menubar()

### say

File: theme/element/say.rpy

 * say(who, what)

### screens

File: theme/screens.rpy

 * show_image(img)
 * scene_overlay(imgs)

---

Generated Time: 06/25/20 22:35:01

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]