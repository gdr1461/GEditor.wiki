This page will help you get started in using `GEditor`.
***

# Explanation
- GEditor creates `Frame` <sup> [GuiObject ](https://create.roblox.com/docs/reference/engine/classes/GuiObject) </sup>, that you can parent to [ScreenGui](https://create.roblox.com/docs/reference/engine/classes/ScreenGui).
- Frame can be resized, repositioned and recolored freely.
- Unlike Frame, [lines](https://github.com/gdr1461/GEditor/wiki/Line-Instance) needs to be edited thru [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance), specifically [Editor.Fonts](https://github.com/gdr1461/GEditor/wiki/Editor-Instance#fonts-table), [Editor.Sizes](https://github.com/gdr1461/GEditor/wiki/Editor-Instance#sizes-table), [Editor.Colors](https://github.com/gdr1461/GEditor/wiki/Editor-Instance#colors-table).

# Creating Editor
Creating editor is easy, all you need is 4 lines of code:
```luau
local GEditor = require(*GEDITOR PATH*)
local Editor = GEditor:Get("EDITOR_NAME")

local Gui = *SCREENGUI PATH*
Editor.Frame.Parent = Gui
```

For more info, you should visit [Editor Instance](https://github.com/gdr1461/GEditor/wiki/Editor-Instance) wiki page.