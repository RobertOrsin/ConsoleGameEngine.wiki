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


# Sprite-Class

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


# Animation-Class

the animation-class contains different approaches.

Initialising an animation-object leaves you with these options:

* init with List --> Paths for each frame stored in .txt
* init with List --> loaded sprites, containing each frame
* init with Sprite --> large sprite containing all animation-frames
* init with string --> Path to large txt-file, containg all animation-frames

If initialised with Sprite or string, it is required to add width and height of a single frame.

Make sure that all frames are the same width and height, or you end up like Diddy:

![Animation with different Framesizes](https://github.com/RobertOrsin/ConsoleGameEngine/blob/main/ReadMeRessources/fuckingframes.gif)

Also every call needs a TimeSpan for the frames delay.

Update the sprite and draw its outputed frame.
```
  animation yourAnimation;

  public override bool OnUserCreate()
  {
      yourAnimation = new animation("yourAnimationSpriteSheet.txt", new TimeSpan(0, 0, 0, 0, 100), 64, 64);
  
      return true;
  }

  public override bool OnUserUpdate(TimeSpan elapsedTime)
  {
     yourAnimation.Update();

     DrawSprite(0, 0, yourAnimation.outputSprite);

     return true;
  }
```

# GameObject-Class

TBC

# Keyboard-Input

TBC

# Mouse-Input

TBC

# static Textwriter-Class

TBC

# Button-Class

TBC

# Pop-Up-Class

TBC

# TextBox-Class

TBC

# ListBox-Class

TBC