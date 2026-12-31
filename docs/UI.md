# Game UI

A UI document is a JSON file in `assets/ui`, for example a menu, a screen or the HUD. The UI designer edits it: a
double-click in the Content Browser opens it. Its preview is drawn by the game's renderer.

## The sample

`samples/UiShowcase` has a start menu, settings with tabs, an inventory and a HUD. Open
`samples\UiShowcase\UiShowcase.izanamiproject` in the editor and press Play.

- `ui/main_menu.json`: buttons that open other screens without code, an animation that plays when the menu opens, and a
  background that fills every window
- `ui/settings.json`: tabs, a combo box, a check box, a slider and key names inside a text
- `ui/inventory.json`: a grid that creates one slot per item, details of the selected item, a menu on right click
- `ui/widgets/slot.ui.json`: the slot, a reusable widget with parameters
- `ui/hud.json`: the health bar and a message with an animation
- `ui/styles/showcase.theme.json`: colors, brushes and text styles of all screens
- `scripts/showcase.lua`: items, health and settings, about 150 lines

## Screens

`Izanami.ui_show_screen("ui/main_menu.json")` shows a document as a screen, `Izanami.ui_close_screen()` closes it. The
HUD is the document in **Project Settings** under **Default HUD**. These keys of a document control what happens while
it is shown:

- `interactive`: the document receives the pointer, the keyboard and the gamepad
- `pausesSimulation`: the game stands still (default: true)
- `overHud`: the HUD stays visible behind the screen
- `viewport`: how the document scales with the window

## Actions

A widget can react to its events without code. The key `on` lists the actions per event:

```
{ "name": "settings", "kind": "button", "text": "Settings",
  "on": { "click": "show:ui/settings.json" } }
```

- `show:<document>`, `back`, `close`, `quit`: change the screen or end the game
- `level:<scene>`, `restart`: open a level or restart the current one
- `set:<name>=<value>`, `toggle:<name>`: change a UI value
- `page:<switcher>=<page>`, `popup:<name>`: show a page or open a popup
- `play:<animation>`, `reverse:<animation>`, `stop:<animation>`, `sound:<file>`: play an animation or a sound
- `message:<text>`: send a text to the game

A list such as `["set:ready=true", "play:glow"]` runs several actions in order.

## Values from the game

A widget shows a value of the game by its name. The game sets it:

```
Izanami.ui_value("player.health", 0.4)         -- a bar with "value": "player.health"
Izanami.ui_text("player.message", "Saved")     -- a text with "value": "player.message"
Izanami.ui_flag("settings.vsync", true)        -- a check box, or "visibleBinding"
```

A binding can also read a property directly, without a script: `@pawn:HealthComponent.health/maxHealth` fills a bar
with the health of the player's pawn. The designer offers the available properties in a list.

## Lists

A node with `"container": "list"` creates one widget per item. `entry` names the widget, `columns` makes a grid. The
fields of an item are available as `item.<field>`:

```
Izanami.ui_list("items", {
    { id = "potion", name = "Healing potion", count = 3, icon = "assets/textures/ui/potion.png" },
}, "ui/inventory.json")
```

With `"selection": "single"` the list remembers the selected item. Other widgets show its fields as
`items.selected.<field>`, and `items.hasSelection` is true while something is selected.
`Izanami.ui_list_selection("items")` returns the ids.

## Events in Lua

```
function OnUiEvent(self, kind, widget, value, text)
    if kind == "message" then          -- text: the text of the action
    elseif kind == "valueChanged" then -- value: slider 0 to 1, or index of the combo box
    elseif kind == "toggled" then      -- value: 1 or 0
    end
end
```

A Blueprint has the same events in the category **UI**.

## Text

- `textStyle` uses a style of the theme.
- `overflow: ellipsis` and `maxLines` shorten a text that does not fit.
- With `richText` a text can contain tags: `<color=#f2b35e>gold</color>`, `<style=accent>…</style>`, `<size=30>…</size>`,
  `<icon=assets/textures/ui/gem.png>` and `<input=Jump>`, which shows the key or gamepad button of an action.

## Limits

- One local player uses the UI with a gamepad. The right stick does not scroll.
- Tags work in Text widgets only, not in the labels of buttons.
- A popup cannot show fields of the list item it was opened from. Its actions can use them: `message:drop {item.id}`.
