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

Some objects, like player and enemy-characters do have more then one animation. To account for that, the GameObject-Class is used.

Simmilar to the Animation-Class, but with the ability to switch between different animations.

```
GameObject playerCharacter;
Sprite spriteSheet;

public override bool OnUserCreate()
{
    spriteSheet = new Sprite("animationsheet.txt");
    playerCharacter = new GameObject(spriteSheet, 32, 32, new TimeSpan(0, 0, 0, 0, 100), new List<int> {13, 8, 10, 10, 10, 6, 4, 7 });
    return true;
}
       
public override bool OnUserUpdate(TimeSpan elapsedTime)
{
    if (GetKeyState(ConsoleKey.A).Released)
        playerCharacter.DecAnimationIndex();
    
    if (GetKeyState(ConsoleKey.D).Released)
        playerCharacter.IncAnimationIndex();

    playerCharacter.Update();

    Clear();
    DrawSprite(100, 58, playerCharacter.outputSprite);

    return true;
}
```
On creation of the GameObject, define width and height of a single sprite, the TimeSpan between frames and the number of frames per animation.
Each animation must be in one row.

# Keyboard-Input

Keyboard inputs a tracked each loop of OnUserUpdate-Function. To access the state of a key:

```
if (GetKeyState(ConsoleKey.A).Released)
    //Code here what happens on Keyboard-Key "A"
```

Each key can have these states:
* Released
* Pressed
* Held
* None of the above

# Mouse-Input

The mouseinput is tracked in an extra task. To access mouse-event, add a function to its event-handler. In this function do updates on Objects and track what you need.

```
IntPtr inHandle;
delegate void MyDelegate();

int cursorX = 0, cursorY = 0;
bool leftMousebuttonClicked = false, mouseWheelClicked = false, rightMousebuttonClicked = false;

public override bool OnUserCreate()
{
    inHandle = NativeMethods.GetStdHandle(NativeMethods.STD_INPUT_HANDLE);
    uint mode = 0;
    NativeMethods.GetConsoleMode(inHandle, ref mode);
    mode &= ~NativeMethods.ENABLE_QUICK_EDIT_MODE; //disable
    mode |= NativeMethods.ENABLE_WINDOW_INPUT; //enable (if you want)
    mode |= NativeMethods.ENABLE_MOUSE_INPUT; //enable
    NativeMethods.SetConsoleMode(inHandle, mode);

    ConsoleListener.MouseEvent += ConsoleListener_MouseEvent;

    ConsoleListener.Start();

    return true;
}

private void ConsoleListener_MouseEvent(MOUSE_EVENT_RECORD r)
{
    cursorX = r.dwMousePosition.X;
    cursorY = r.dwMousePosition.Y;

    leftMousebuttonClicked = r.dwButtonState == MOUSE_EVENT_RECORD.FROM_LEFT_1ST_BUTTON_PRESSED;
    mouseWheelClicked = r.dwButtonState == MOUSE_EVENT_RECORD.FROM_LEFT_2ND_BUTTON_PRESSED;
    rightMousebuttonClicked = r.dwButtonState == MOUSE_EVENT_RECORD.RIGHTMOST_BUTTON_PRESSED;
}
```

# static Textwriter-Class

In "High-Rez"-Applications the normal consoleoutput is too small. To display text the static TextWriter-Class can be used to render a sprite and display this instead.

```
public override bool OnUserCreate()
{
    TextWriter.LoadFont("fontsheet.txt", 7 , 9);
    return true;
}

public override bool OnUserUpdate(TimeSpan elapsedTime)
{
    Clear();

    DrawSprite(0, 0, TextWriter.GenerateTextSprite("Size: 1", TextWriter.Textalignment.Left, 1, backgroundColor: (short)COLOR.FG_YELLOW, foregroundColor: (short)COLOR.FG_RED));

    return true;
}
```
The sprite (text) can be left, right or mid-centered. Fontsize can be scaled up.

For static texts it is recomended to prerender the sprites in OnUserCreate and just draw the sprites, when needed.

# Button-Class

Together with mouse-input, buttons are a good controll-item (who would have thought?!).

Buttons can be used in two modes (simple and not simple). Simple renders the buttons with normal consoleoutput. "Not simple" utilizes the TextWriter-class.
To switch between modes use a string or Sprite-object during creation.

```
IntPtr inHandle;
delegate void MyDelegate();

Button button;

public override bool OnUserCreate()
{
    inHandle = NativeMethods.GetStdHandle(NativeMethods.STD_INPUT_HANDLE);
    uint mode = 0;
    NativeMethods.GetConsoleMode(inHandle, ref mode);
    mode &= ~NativeMethods.ENABLE_QUICK_EDIT_MODE; //disable
    mode |= NativeMethods.ENABLE_WINDOW_INPUT; //enable (if you want)
    mode |= NativeMethods.ENABLE_MOUSE_INPUT; //enable
    NativeMethods.SetConsoleMode(inHandle, mode);

    ConsoleListener.MouseEvent += ConsoleListener_MouseEvent;

    ConsoleListener.Start();

    TextWriter.LoadFont("fontsheet.txt", 7, 9);

    button = new Button(40, 40, TextWriter.GenerateTextSprite("Click me!", TextWriter.Textalignment.Left, 1), feedbackSprite: TextWriter.GenerateTextSprite("Click me!", TextWriter.Textalignment.Left, 1, backgroundColor: 0, foregroundColor:15));
    button.OnButtonClicked(ButtonClicked);

    return true;
}
public override bool OnUserUpdate(TimeSpan elapsedTime)
{
    Clear();

    DrawSprite(button.x, button.y, button.outputSprite);

    return true;
}

private void ConsoleListener_MouseEvent(MOUSE_EVENT_RECORD r)
{
    button.Update(r);
}
```

The feedback-sprite is optional. In case of simple mode the colors are reversed as a feedback. When drawing the outputsprite, use the x and y-values defined on creation to not mess up the mouse-event.

# Pop-Up-Class

TBC

# TextBox-Class

TBC

# ListBox-Class

TBC