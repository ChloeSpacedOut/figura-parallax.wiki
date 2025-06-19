# ParallaxAPI
## newBackground()
`<parallaxAPI>.newBackground(string ID, Texture texture, number rotateAmount, number moveAmount, number offset, number uvScale, number scale) → Returns parallaxBackground`

Creates a new parallax background.

```lua
local myBackground = parallax.newBackground("background",textures["model.Texture"],50,0,5,0.5,100)
```
## newModel()
`<parallaxAPI>.newModel(string ID, ModelPart model, number rotateAmount, number moveAmount, number offset) → Returns parallaxModel`

Creates a new parallax background.

```lua
local myModel = parallax.addModel("model",models.model.root,10,0,100)
```
# ParallaxBackground
## update()
`<parallaxBackground>:update() → Returns parallaxBackground`

Updates the background sprite, applying texture, offset, scale, etc.

```lua
myBackground:update()
```
## remove()
`<parallaxBackground>:remove() → Returns nil`

Removes the background.

```lua
myBackground:remove()
```
## texture
`Texture`
The background's texture. Accepts `nil`.
## rotateAmount
`number`
The background's rotation factor. How much it rotates from the mouse. Updates automatically. Default is `20`.
## moveAmount
`number`
The background's movement factor. How much it moves from the mouse.  Updates automatically. Default is `0`.
## offset
`number`
The background's offset away from the screen. Default is `5`.
## uvScale
`number`
The background's UV size. Independent of scale. Default is `1`.
## scale
`number`
The background's total size. Independent of UV. Default is `1000`.
# ParallaxModel
## remove()
`<parallaxModel>:remove() → Returns nil`

Removes the model.

```lua
myModel:remove()
```
## rotateAmount
`number`
The model's rotation factor. How much it rotates from the mouse. Default is `20`.
## moveAmount
`number`
The model's movement factor. How much in moves from the mouse. Default is `0`.
## offset
`number`
The model's offset away from the screen. Default is `100`.