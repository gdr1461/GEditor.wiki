This page will help you understand `Editor` instances.
***

# Explanation
- `Editor Instance` can be created thru `GEditor:Get(CUSTOM_NAME)`.
- If editor with that name already exists, it will return existing one.

<br /><br />
# Editor Instance
To get Editor Instance, you should use [GEditor:Get()]().

### Variables
***

## Frame: [GuiObject](https://create.roblox.com/docs/reference/engine/classes/GuiObject)
Script Editor frame.
<br /><br />
## Name: [string](https://create.roblox.com/docs/luau/strings)
> [!IMPORTANT]
> This variable is read only, which means it won't change name of `Editor` itself.

Reference to the editor key in `GEditor.__Editors`.
<br /><br />
## ConstLineCount: [number](https://create.roblox.com/docs/luau/numbers)
> [!IMPORTANT]
> This variable is read only, changing this variable will result in bugs.

Count of the lines that will only grow as new lines getting created.
<br /><br />
## Captured: [bool](https://create.roblox.com/docs/luau/booleans)
> [!IMPORTANT]
> This variable is read only, changing this variable will result in bugs.

Identifies if player is captured into script editor or not.
<br /><br />
## Lines: [table](https://create.roblox.com/docs/luau/tables)

Contains every existing [line instance](https://github.com/gdr1461/GEditor/wiki/Line-Instance) at the moment.

<br /><br />
### Customization
***
`Editor Instance` can be customized:
<br />

## Fonts: [table](https://create.roblox.com/docs/luau/tables)
- LineBox: Font of the [line textbox](https://github.com/gdr1461/GEditor/wiki/Line-Instance#frame-guiobject).
- LineNumber: Font of the line [count visualisation](https://github.com/gdr1461/GEditor/wiki/Line-Instance#frame-guiobject).
<br /><br />
## Colors: [table](https://create.roblox.com/docs/luau/tables)
- Line: Color of the [line frame](https://github.com/gdr1461/GEditor/wiki/Line-Instance#frame-guiobject).
- LineNumber: Color of the line [count visualisation](https://github.com/gdr1461/GEditor/wiki/Line-Instance#frame-guiobject).
- LineBox:<br />
1. Text: Color of the [line textbox](https://github.com/gdr1461/GEditor/wiki/Line-Instance#frame-guiobject) text.
2. Placeholder: Color of the [line textbox](https://github.com/gdr1461/GEditor/wiki/Line-Instance#frame-guiobject) placeholder text.
<br /><br />
## Sizes: [table](https://create.roblox.com/docs/luau/tables)
- Line [UDim2](https://create.roblox.com/docs/reference/engine/datatypes/UDim2): Size of each line.
- LineBox [number](https://create.roblox.com/docs/luau/numbers): Size of line textbox textsize.
- CursorOffset [Vector2](https://create.roblox.com/docs/reference/engine/datatypes/Vector2): Scrolling offset of the script editor.
<br /><br />
## Padding: [UDim](https://create.roblox.com/docs/reference/engine/datatypes/UDim)
Distance between each line.

<br /><br />
### Default line texts
***
You can set default text and lines by `LineTexts` variable. <br /><br />
Template:

```luau
local Editor = GEditor:Get("Test")
Editor.Frame.Parent = Gui

Editor.LineTexts = {
  [1] = {
    Text = `print("Hello world!")`,
    Placeholder = ""
  },

  [2] = {
    Text = `-- Foo bar`,
    Placeholder = ""
  },

  [3] = {
    Text = ``,
    Placeholder = "..Script here.."
  },
}

Editor:DefaultText()
```
![image](https://github.com/user-attachments/assets/e0f1230c-4963-489b-b76e-0542d4cfe19f)


<br /><br />
### Methods
***

## Capture: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> ()
Captures player into script editor.

<br />

## UnCapture: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> ()
Frees player into script editor.

<br />

## GetText: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> [string](https://create.roblox.com/docs/luau/strings)
Returns text from all of the lines.

<br />

## Clear: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> [string](https://create.roblox.com/docs/luau/strings)
Cleares all lines and returns text from all of the lines.

<br />

## Remove: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> ()
Removes Editor Instance.

<br />

## GetLineCount: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> [number](https://create.roblox.com/docs/luau/numbers)
Returns count of all existing lines at the moment.

<br />

## GetCursorPosition: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> [UDim2](https://create.roblox.com/docs/reference/engine/datatypes/UDim2)
Returns cursor position in `UDim2` if player is focused on any line of script editor.

<br />

## ChangeLine: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> ()
> [!NOTE]
> Use at your own risk. <br /><br />

If player is focused on any of the line's textboxes, player will be transfered to the `CurrentLine + ToAdd` line.

<br />

## CreateLine: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance), FromLine: [number](https://create.roblox.com/docs/luau/numbers)?) -> [Line Instance](https://github.com/gdr1461/GEditor/wiki/Line-Instance)
Creates new line instance. <br />
If `FromLine` is specified, will create new line from that index. <br />
If `FromLine` is NOT specified, will create new line as the last one.

<br />

## RemoveLine: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance), Line: [number](https://create.roblox.com/docs/luau/numbers)?) -> ()
Removes existing line instance. <br />
If `Line` is not specified, will remove last line.

<br />

## DefaultText: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> ()
Updates all of the lines to the [LineTexts]().

<br />

## Refresh: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> ()
> [!CAUTION]
> Shouldn't be used as it is being called every frame. <br /><br />

Refreshes all the data and visuals of script editor.

<br />

## UpdateScroll: (self: [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance)) -> ()
> [!CAUTION]
> Shouldn't be used as it can break script editor. <br /><br />

Changes Y offset of `CanvasPosition` to the line that player is focused at.

<br />