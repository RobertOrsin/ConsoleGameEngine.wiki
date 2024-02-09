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