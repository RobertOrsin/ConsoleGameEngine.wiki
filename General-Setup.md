# General Setup

The following code represents the skeleton which is valid for each project.

```
using System;
using ConsoleGameEngine;

namespace YourNamespace
{
  class ClassName : GameConsole
  {
      public CGE_Button()
        : base(200, 120, "Fonts", fontwidth: 4, fontheight: 4)
      { }
      public override bool OnUserCreate()
      {
          //Load sprites, setup variables and whatever
          return true;
      }
      public override bool OnUserUpdate(TimeSpan elapsedTime)
      {
          //game loop, draw and evaluate inputs
          return true;
      }
  }
  
   internal class Program
   {
     static void Main(string[] args)
     {
         Console.OutputEncoding = System.Text.Encoding.GetEncoding(437);
    
         using (var f = new ClassName())
             f.Start();
     }
  }
}
```

Running this code gives you a console-window with 200 characters wide, and 120 characters tall. Each character is 4 wide and tall.

The following pages show how to fill OnUserCreate- and OnUserUpdate-Function to populate the screen.


# How to use the Sprite-Class



Define a Sprite-Object, initialise it in OnUserCreate and draw in OnUserUpdate.
```
Sprite yourSprite;

public override bool OnUserCreate()
  {
    sprite = new Sprite("Path to file.txt");
    return true;
  }

public override bool OnUserUpdate(TimeSpan fElapsedTime)
{
  DrawSprite(0,0,yourSprite);
  return true;
}
```
The sprite-format is used through out the library. Sprites are saved as textfiles, containing information about width, height and character and color for each pixel.

