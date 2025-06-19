# Setup
First add `parallaxAPI.lua` into your avatar.
You can download `parallaxAPI.lua` [in the parallax discord post](LINK NEEDED) or [here on GitHub](https://github.com/ChloeSpacedOut/figura-parallax/archive/refs/heads/main.zip)

Next, require parallaxAPI inside your script. Doing so should look like this:
```lua
local parallax = require("parallaxAPI")
```
If parallaxAPI is in a folder, make sure to specify that. E.g. `require('myFolder.parallaxAPI')`. Now you can access the parallax api and use its functions!

# Backgrounds
Parallax lets you create a custom background inside your wardrobe and permissions UI.
## Creating
To make a background, use the function `newBackground()`.The function is fomatted as:

`<parallaxAPI>.newBackground(string ID, Texture texture, number rotateAmount, number moveAmount, number offset, number uvScale, number scale) → Returns parallaxBackground`
For example:
```lua
local myBackground = parallax.newBackground("background",textures["model.Texture"],50,0,5,0.5,100)
```
`newBackground()` will accept nil values for everything except the ID, and will use default values.
## Editing
Once a background is created, it can be edited by accessing `parallaxBackground`. `parallaxBackground` is returned when running `newBackground`, so the easiest method is to just create a local variable from the output. Alternatively, you can access all backgrounds through the `parallax.backgrounds` table.

Once you have `parallaxBackground`, you can edit the its variables and run its functions.
IMORTANT NOTE: after changing variables, you must run `update()` or no changes will be made to the background sprite. This does not apply to `rotateAmount` or `moveAmount`.

For example:
```lua
local myBackground = parallax.newBackground("background",textures["model.Texture"])
myBackground.offset = 10
myBackground.uvScale = 0.5
myBackground.scale = 100
myBackground:update()
```
## Removing
To remove a background, simply use the `remove()` function. For example:
```lua
local myBackground = parallax.newBackground("background",textures["model.Texture"])
myBackground:remove()
```

# Models
Parallax also lets you customise the model used in your wardrobe and permissions UI, adding parallax. You do so by creating a parallax model
## Creating
To make a parallax model, use the function `newModel()`. The function is formatted as:

`<parallaxAPI>.newModel(string ID, ModelPart model, number rotateAmount, number moveAmount, number offset) → Returns parallaxModel`
For example:
```lua
local myModel = parallax.addModel("model",models.model.root,10,0,100)
```
`newModel()` will accept nil values for everything except the ID and model part, and will use default values.

## Editing
Like `parallaxBackground`, parallax models can be edited by accessing `parallaxModel`. `parallaxModel` is returned from `newModel()`, but you can also access all models through the `parallax.models` table.

Once you have `parallaxModel`, you can edit the its variables and run its functions.
Unlike `parallaxBackground`, there is no `update()` function. You can simply edit the variables. For example:
```lua
local myModel = parallax.addModel("model",models.model.root)
myModel.rotateAmount = 30
myModel.moveAmount = 5
myModel.offset = 100
-- there is NO update function needed here
```
## Removing
To remove a parallax model, simply use the `remove()` function. For example:
```lua
local myModel = parallax.newModel("model",models.model.root)
myModel:remove()
```

