
# Styles

| file | list |
| ---- | ---- |
| plugins/atm/atm-def.rpy | atm is default<br>atm_frame<br>atm_hbox<br>atm_vbox<br>atm_text is ramen_gui<br>atm_button is gui_button<br>atm_button_text is atm_text<br>atm_onright is atm_button<br>atm_onright_text is atm_button_text |
| plugins/hud/ingame-hud.rpy | hud_stat_text is ramen_gui<br>hud_stat_bar is bar<br>hud_stat_bar_vital is hud_stat_bar<br>hud_stat_bar_energy is hud_stat_bar<br>hud_stat_bar_hygiene is hud_stat_bar |
| plugins/hud/shortcut.rpy | shortcut_icon is ramen_icon<br>shortcut_icon_text is ramen_icon_text<br>shortcut_button is button<br>shortcut_button_text is ramen_gui |
| plugins/inventory/inventory-screen.rpy | inventory_detail_text<br>inventory_detail_label_text<br>inventory_action_button is button<br>inventory_action_button_text is ramen_gui |
| plugins/inventory/shop-screen.rpy | shop_text<br>shop_detail_text<br>inventory_detail_text<br>inventory_detail_label_text<br>shop_action_button is inventory_action_button<br>shop_action_button_text is inventory_action_button_text |
| plugins/rds/console.rpy | _console is _default<br>_console_backdrop<br>_console_vscrollbar is _vscrollbar<br>_console_text is _default<br>_console_input is _default<br>_console_prompt is _console_text<br>_console_input_text is _console_text<br>_console_history is _default<br>_console_history_item is _default<br>_console_command is _default<br>_console_command_text is _console_text<br>_console_result is _default<br>_console_result_text is _console_text<br>_console_error_text is _console_text<br>_console_trace is _default<br>_console_trace_text is _default<br>_console_trace_var is _console_trace_text<br>_console_trace_value is _console_trace_text |
| ramen/300-plugins.rpy | episode_detail_text |
| smartphone/msg/sms.rpy | sms_text is ramen_tex<br>sms_button is button<br>sms_button_text is sms_text<br>sms_reply_button is sms_button<br>sms_reply_button_text is sms_button_text<br>sms_label_text is ramen_tex<br>sms_reply_label<br>sms_reply_label_text is ramen_tex |
| theme/element/about.rpy | theme_credit is default<br>theme_credit_text<br>about_text is ramen_gui<br>about_title<br>about_label is ramen_label<br>about_label_text is ramen_label_text |
| theme/element/choice.rpy | vchoice_button is ramen_button_medium<br>vchoice_button_text is ramen_button_medium_text |
| theme/element/common.rpy | skip_frame is empty<br>skip_text is ramen_gui<br>skip_triangle is ramen_icon_text |
| theme/element/files.rpy | page_label is ramen_label<br>page_label_text is ramen_label_text<br>page_button_text is ramen_gui<br>page_label<br>page_label_text<br>page_button<br>page_button_text is ramen_gui<br>page_arrow is ramen_icon<br>page_arrow_text is ramen_icon_text<br>slot_button<br>slot_button_text is ramen_gui<br>slot_time_text is slot_button_text<br>slot_name_text is slot_button_text |
| theme/element/game-menu.rpy | 'menu_close_button'<br>game_menu_frame<br>game_menu_content_frame<br>game_menu_viewport<br>game_menu_vscrollbar<br>game_menu_label<br>game_menu_label_text<br>game_menu_outer_frame is empty<br>game_menu_navigation_frame is empty<br>game_menu_content_frame is empty<br>game_menu_viewport is gui_viewport<br>game_menu_side is gui_side<br>game_menu_scrollbar is gui_vscrollbar<br>game_menu_label is ramen_label<br>game_menu_label_text is ramen_label_text<br>return_button is navigation_button<br>return_button_text is navigation_button_text<br>game_menu_outer_frame<br>game_menu_navigation_frame |
| theme/element/help.rpy | help_button is button<br>help_button_text is button_text<br>help_label is ramen_label<br>help_label_text is ramen_gui<br>help_text is ramen_gui |
| theme/element/history.rpy | 'history_name'<br>history_hbox<br>history_name is ramen_label<br>history_name_text is ramen_label_text<br>history_text is ramen_tex |
| theme/element/input.rpy | input_prompt<br>input |
| theme/element/main-menu.rpy | 'menu_start_button'<br>main_menu_frame is empty<br>main_menu_vbox is vbox<br>main_menu_text is ramen_gui<br>main_menu_version is main_menu_text<br>main_menu_frame<br>main_menu_title<br>version<br>main_menu_version |
| theme/element/mobile.rpy | pref_vbox<br>window<br>radio_button<br>check_button<br>nvl_window<br>main_menu_frame<br>game_menu_outer_frame<br>game_menu_navigation_frame<br>game_menu_content_frame<br>pref_vbox<br>bar<br>vbar<br>scrollbar<br>vscrollbar<br>slider<br>vslider<br>slider_pref_vbox<br>slider_pref_slider |
| theme/element/modals.rpy | style['modal_button_text'].color).tint(.7)<br>style['modal_button_text'].color).shade(.7)<br>style['modal_frame'].xmaximum,<br>style['modal_frame'].ymaximum)<br>style['modal_frame'].right_padding<br>modal_input |
| theme/element/navigation.rpy | navigation_frame is frame<br>navigation_icon is ramen_icon_text<br>navigation_button is button<br>navigation_button_text is ramen_gui |
| theme/element/notify.rpy | notify_frame is frame<br>notify_text is ramen_gui |
| theme/element/nvl.rpy | nvl_window is default<br>nvl_entry is default<br>nvl_label is say_label<br>nvl_dialogue is say_dialogue<br>nvl_button is button<br>nvl_button_text is button_text<br>nvl_window<br>nvl_entry<br>nvl_label<br>nvl_dialogue<br>nvl_thought<br>nvl_button<br>nvl_button_text |
| theme/element/preferences.rpy | sound_test is button<br>pref_label is ramen_label<br>pref_label_text is ramen_label_text<br>radio_label is pref_label<br>radio_label_text is pref_label_text<br>check_label is pref_label<br>check_label_text is pref_label_text<br>slider_label is pref_label<br>slider_label_text is pref_label_text<br>slider_slider is ramen_slider<br>radio_button_text is ramen_gui<br>slider_button_text is radio_button_text<br>check_button_text is radio_button_text<br>mute_all_button is check_button<br>mute_all_button_text is check_button_text<br>sound_test_text is ramen_icon_text<br>slider_hbox |
| theme/element/quickmenu.rpy | quickmenu is default<br>quickmenu_button is button<br>quickmenu_button_text is ramen_icon_text |
| theme/element/say.rpy | window is default<br>namebox is default<br>namebox_label is say_label<br>window<br>namebox<br>say_label<br>say_dialogue<br>say_thought is say_dialogue |
| theme/theme-define.rpy | style['ramen_button_text'].color).opacity(.7)<br>style['ramen_button_text'].color).opacity(1)<br>style['ramen_button_text'].color).opacity(.7)<br>style['ramen_button_text'].color).opacity(.2) |


---

Generated Time: 06/25/20 22:35:01

<small>Note This files created using ramen-dev makedoc() from working ramen ren'py project, same references may become a non existent.</small>

Made with [[Ren'Py 7.3.5.606|https://www.renpy.org/]]