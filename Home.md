# Configuration
## Via XML
```
<attr name="search_version" format="enum">
    <enum name="toolbar" value="1000" />
    <enum name="menu_item" value="1001" />
</attr>
<attr name="search_version_margins" format="enum">
    <enum name="toolbar_small" value="2000" />
    <enum name="toolbar_big" value="2001" />
    <enum name="menu_item" value="2002" />
</attr>
<attr name="search_theme" format="enum">
    <enum name="light" value="3000" />
    <enum name="dark" value="3001" />
    <enum name="play_store" value="3002" />
</attr>
<attr name="search_height" format="dimension" />
<attr name="search_navigation_icon" format="integer" />
<attr name="search_icon_color" format="color" />
<attr name="search_background_color" format="color" />
<attr name="search_text_color" format="color" />
<attr name="search_text_highlight_color" format="color" />
<attr name="search_text_size" format="dimension" />
<attr name="search_text_style" format="enum">
    <enum name="normal" value="0" />
    <enum name="bold" value="1" />
    <enum name="italic" value="2" />
    <enum name="bold_italic" value="3" />
</attr>
<attr name="search_hint" format="string" />
<attr name="search_hint_color" format="color" />
<attr name="search_voice" format="boolean" />
<attr name="search_voice_text" format="string" />
<attr name="search_animation_duration" format="integer" />
<attr name="search_shadow" format="boolean" />
<attr name="search_shadow_color" format="boolean" />
<attr name="search_elevation" format="dimension" />
<attr name="search_clear_on_open" format="boolean" />
<attr name="search_clear_on_close" format="boolean" />
<attr name="search_hide_on_keyboard_close" format="boolean" />
<attr name="search_cursor_drawable" format="integer" />
```
## Programmatically
Format:  
`<fun name>([<default value>]);`  
Or:  
`<fun name>([<(0th) default value>] | <1st possible value> | ... | <nth possible value>);`

setCustomHeight([0] height);

setVersion([VERSION_TOOLBAR] | VERSION_MENU_ITEM | VERSION_MARGINS_TOOLBAR_SMALL | VERSION_MARGINS_TOOLBAR_BIG | VERSION_MARGINS_MENU_ITEM);

setVersionMargins([VERSION_MARGINS_TOOLBAR_SMALL] );

setTheme([THEME_LIGHT] | THEME_DARK | THEME_PLAY_STORE);

setNavigationIcon([0]);

setIconColor([0]);

setBackgroundColor([0]);

setTextColor([0]);

setTextHighlightColor([0]);

setTextSize([0]);

setTextStyle([0]);

setHint([null (todo check this)]);

setHintColor([0]);

setVoice([true]);

setVoiceText([null (todo check this)]);

setAnimationDuration([SearchView.mAnimationDuration]);

setShadow([true]);

setShadowColor([0]);

setElevation([0]);

setShouldClearOnOpen([false]);

setShouldClearOnClose([true]);

setShouldHideOnKeyboardClose([true]);

setCursorDrawable([0]);

setArrowOnly([false]);