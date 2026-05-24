# Welcome to LuvUI

## Installation

To install LuvUI, you can use the following command in your terminal:

```bash
git clone https://github.com/tonmoy998/LuvUI.git && cd LuvUI
```

Project Structure

```bash
LuvUI
├── assets
├── conf.lua
├── example.txt
├── main.lua
├── README.md
├── ui
```

Open main.lua and Import the Library.

```lua
local UI = require("ui")
```

Starter Template for main.lua

```main.lua
local UI = require("ui")

function love.load()
 -- Load components
end

function love.update(dt)
 local mx, my = love.mouse.getPosition()
 UI.update(dt, mx, my)
end

function love.draw()
 UI.draw()
end

function love.mousepressed(x, y, button)
 UI.mousepressed(x, y, button)
end

function love.mousereleased(x, y, button)
 UI.mousereleased(x, y, button)
end

function love.keypressed(key, scancode, isrepeat)
 UI.keypressed(key)
end

function love.textinput(t)
 UI.textinput(t)
end
```

Now its time to create some UI elements. Inside the `*love.load()*` function. Paste the following code

```lua
function love.load()
   rect = UI.Rect({
  x = 100,
  y = 100,
  w = 200,
  h = 100,
  r = 10,
  z = 4,
  text = "4",
  variant = "danger",
  onClick = function()
   print("Rect clicked!")
  end,
 })
end
```

Congrats , you have now your first clickable Rectangle Element.
Core idea of that library is to create element by passing a table of properties to the constructor function of that element. In this case we are creating a rectangle element by calling `UI.Rect()` and passing a table of properties to it. The properties include position, size, color variant, text and an onClick callback function.

Example of Circle :

```lua
function love.load()
   cir = UI.Cir({
  x = 100,
  y = 400,
  r = 50,
  z = 10,
  size = 50,
  onClick = function()
   print("circle")
  end,
 })
  end
```

Similarly create a button with icon.Paste inside love.load() function.

```lua

 fontlg = love.graphics.newFont(35)
 btn = UI.Button({
  x = 100,
  y = 800,
  w = 230,
  r = 10,
  h = 110,
  icon = love.graphics.newImage("assets/white/accessible_forward/baseline-4x.png"),
  text = "Button",
  ip = 15,
  ia = "right",
  is = 70,
  iv = "info",
  variant = "surface",
  font = fontlg,
  onClick = function()
   print("Button Clicked")
  end,
 })
```

Check `example.txt` for more examples of different components and their properties. You can also check the `ui` folder for the source code of all the components. If you have any questions or need help, feel free to open an issue on the GitHub repository. Happy coding!
