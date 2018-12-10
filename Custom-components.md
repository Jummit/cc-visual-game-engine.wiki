You will have to create custom components to create your game.
Custom components allow you to create more complex game logic and visuals. They can receive user input, draw stuff on the screen and interact with other game entities.
After you put your custom component in the component folder they will be shown in the 'Choose a component' list.

Here is how to one step-by-step:
1. create the component folder (*/components*) if it doesn't exist yet.
2. create a new file called *yourComponentName.lua* and edit it
3. you can copy this template and modify it:
```lua
local template = {
  args = {
    var1 = 1,
    var2 = "a",
    var3 = {}
  },

  render = function(self)
  end,
  update = function(self, event, var1, var2, var3)
  end,
  editor = function(self, event, var1, var2, var3)
  end,
  editorRender = function(self)
  end,

  needs = {
    "foo"
  }
}
```
**render** is called in the editor and in game and is used to draw stuff

**update** is called in game and takes an event as arguments. Here you can process user input.

**editor** is called in the editor (duh) when this component is selected and receives user input. Here you can write a function that makes your component configurable.

**editorRender** is called in the editor and is used to draw guides or buttons or anything you want to show in the editor only.

4. Create a new game and add the component to an entity!