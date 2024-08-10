This page will help you understand `Line` instances.
***

# Explanation
- Every line is its own [Component](), with different variables and functions.
- Edit text of line thru `GEditor.Lines[LINE_NUMBER].Frame.Box.Text`.

<br /><br />
# Line Instance <sub>[Component]()<sub>
To get line instance, you should use [Editor.Lines](https://github.com/gdr1461/GEditor/wiki/Editor-Instance#lines-table).

### Variables
***

## Frame: [GuiObject](https://create.roblox.com/docs/reference/engine/classes/GuiObject)
Line's visualisation in [Editor Frame](https://github.com/gdr1461/GEditor/wiki/Editor-Instance#frame-guiobject).

Contains:
1. Box: [TextBox](https://create.roblox.com/docs/reference/engine/classes/TextBox) <br />
Contains text of line. <br />
Change Property `Text` to change line's text. <br />

2. Count: [TextLabel](https://create.roblox.com/docs/reference/engine/classes/TextLabel) <br />
Line's current index visualisation.

## Text: [string](https://create.roblox.com/docs/luau/strings)
> [!IMPORTANT]
> This variable is read only, which means it won't change line's text.

Reference to the `Line.Frame.Box.Text`.

## PreviousCursor: [number](https://create.roblox.com/docs/luau/numbers)
> [!IMPORTANT]
> This variable is read only, which means it won't change line's CursorPosition.

Latest [CursorPosition](https://create.roblox.com/docs/reference/engine/classes/TextBox#CursorPosition) of line that is not equals to `-1`.

### Methods
***

## Refresh: (self: [Line Instance](https://github.com/gdr1461/GEditor/wiki/Line-Instance)) -> ()
> [!CAUTION]
> Shouldn't be used as it is being called every frame by [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance). <br /><br />

Refreshes all the data and visuals of line.

<br />

## Highlight: (self: [Line Instance](https://github.com/gdr1461/GEditor/wiki/Line-Instance)) -> ()
> [!CAUTION]
> Shouldn't be used as it is being called every frame by [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance). <br /><br />

Refreshes `Syntax Highlight` of line.

<br />

## GetIndex: (self: [Line Instance](https://github.com/gdr1461/GEditor/wiki/Line-Instance)) -> [number](https://create.roblox.com/docs/luau/numbers)
Will change as lines get added or removed. <br /><br />

Returns index of line in [Editor.Lines](https://github.com/gdr1461/GEditor/wiki/Editor-Instance#lines-table) table.

```luau
local Line = Editor.Lines[1]
print(Line:GetIndex()) --> 1
```

<br />

## GetCursor: (self: [Line Instance](https://github.com/gdr1461/GEditor/wiki/Line-Instance), Default: [bool](https://create.roblox.com/docs/luau/booleans)) -> [UDim2](https://create.roblox.com/docs/reference/engine/datatypes/UDim2) | [number](https://create.roblox.com/docs/luau/numbers)
`Scale` will always be zero. <br /><br />

Returns `UDim2` position of line's textbox [CursorPosition](https://create.roblox.com/docs/reference/engine/classes/TextBox#CursorPosition). <br />
If `Default` is set to `true`, will return default [CursorPosition](https://create.roblox.com/docs/reference/engine/classes/TextBox#CursorPosition).

```luau
print(Line:GetCursor()) -- UDim2
print(Line:GetCursor(true)) -- number
```

## GetTextFromCursor: (self: [Line Instance](https://github.com/gdr1461/GEditor/wiki/Line-Instance), GetBefore: [bool?](https://create.roblox.com/docs/luau/booleans)) -> [string](https://create.roblox.com/docs/luau/strings)

If `GetBefore` is set to `true`, will return text of the line before the `CursorPosition`, <br />
If it is set to `false`, will return text of the line after the `CursorPosition`. <br /><br />

### Examples
***
`|` - Position of the cursor.

`GetBefore` set to `true` example:
```luau
local Line = Editor.Lines[2] -- Text: Hello, w|orld!
print(Line:GetTextFromCursor(true)) -- Hello, w
```

`GetBefore` set to `false` example:
```luau
local Line = Editor.Lines[2] -- Text: Hello, w|orld!
print(Line:GetTextFromCursor()) -- orld!
```