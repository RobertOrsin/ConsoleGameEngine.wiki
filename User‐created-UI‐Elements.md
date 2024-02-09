Frome the base elements, user-created UI-elements can be created. Much like with WPF. The aim is to get an object which is handled the same way as every other one (Create, Update, Draw).

Example here is the animation-preview of the SpriteEditor.

![running ninja](https://github.com/RobertOrsin/ConsoleGameEngine/blob/main/ReadMeRessources/running%20ninja.gif)

Define your new object-class in your inherhitted GameConsole-Class.

```
private class AnimationPreview
{
    public int x, y;
    private int spriteW, spriteH;

    short foregroundColor, backgroundColor;

    Button btn_Start, btn_Stop, btn_Forward, btn_Backwards;
    TextBox tb_SpriteW, tb_SpriteH, tb_FrameDelay, tb_FrameCount;

    public Sprite outputSprite;
    int frameCounter = 0;
    bool loop = false;

    TimeSpan frameDelay = new TimeSpan(0, 0, 0, 0, 0);
    DateTime lastUpdate = DateTime.Now;

    public AnimationPreview(int x, int y, int spriteW = 16, int spriteH = 16, short backgroundColor = (short)COLOR.FG_BLACK, short foregroundColor = (short)COLOR.FG_WHITE)
    {
        this.x = x;
        this.y = y;
        this.spriteW = spriteW;
        this.spriteH = spriteH;
        this.backgroundColor = backgroundColor;
        this.foregroundColor = foregroundColor;

        btn_Backwards = new Button(x + 1, y + spriteH + 2, "<", method: BtnBackwardsClick);
        btn_Start = new Button(x + 5, y + spriteH + 2, "»", method: BtnStartClick);
        btn_Stop = new Button(x + 9, y + spriteH + 2, "■", method: BtnStopClick);
        btn_Forward = new Button(x + 13, y + spriteH + 2, ">", method: BtnForwardClick);

        tb_SpriteW = new TextBox(x + spriteW + 3, y, 3, "Width");
        tb_SpriteH = new TextBox(x + spriteW + 3, y + 5, 3, "Height");
        tb_FrameDelay = new TextBox(x + spriteW + 3, y + 10, 3, "Delay", content:"100");
        tb_FrameCount = new TextBox(x + spriteW + 3, y + 15, 5 , "#Frms", content:"1");
    }

    public void UpdateMouseInput(MOUSE_EVENT_RECORD r)
    {
        btn_Backwards.Update(r);
        btn_Start.Update(r);
        btn_Stop.Update(r);
        btn_Forward.Update(r);

        tb_SpriteW.UpdateSelection(r);
        tb_SpriteH.UpdateSelection(r);
        tb_FrameDelay.UpdateSelection(r);
        tb_FrameCount.UpdateSelection(r);
    }
    public void UpdateKeyInput(KeyState[] KeyStates, TimeSpan elapsedTime, Sprite sprite)
    {
        if(tb_FrameDelay.content != "")
            frameDelay = new TimeSpan(0, 0, 0, 0, Convert.ToInt32(tb_FrameDelay.content));

        if (frameDelay < DateTime.Now - lastUpdate)
        {
            lastUpdate = DateTime.Now;
            frameCounter++;

            if(tb_FrameCount.content != "")
                if (frameCounter > Convert.ToInt32(tb_FrameCount.content))
                    frameCounter = 0;
        }
        tb_SpriteW.UpdateInput(KeyStates, elapsedTime);
        tb_SpriteH.UpdateInput(KeyStates, elapsedTime);
        tb_FrameDelay.UpdateInput(KeyStates, elapsedTime);
        tb_FrameCount.UpdateInput(KeyStates, elapsedTime);

        BuildSprite(sprite);
    }

    private void BuildSprite(Sprite sprite)
    {
        short color = (short)((foregroundColor << 4) + backgroundColor);
        outputSprite = new Sprite(8 + spriteW, 8 + spriteH);

        #region frame around spriteFrame
        //corners
        outputSprite.SetPixel(0, 0, '┌', color);
        outputSprite.SetPixel(spriteW + 1, 0, '┐', color);
        outputSprite.SetPixel(0, spriteH + 1, '└', color);
        outputSprite.SetPixel(spriteW + 1, spriteH + 1, '┘', color);

        for(int i = 0; i < spriteW; i++)
        {
            //horizontal lines
            outputSprite.SetPixel(1 + i, 0, '─', color);
            outputSprite.SetPixel(1 + i, spriteH + 1, '─', color);
            for (int j = 0; j < spriteH; j++)
            {
                //vertical lines
                outputSprite.SetPixel(0, 1 + j, '│', color);
                outputSprite.SetPixel(spriteW + 1, 1 + j, '│', color);
            }
        }
        #endregion

        #region UI-Elements
        outputSprite.AddSpriteToSprite(1, spriteH + 2, btn_Backwards.outputSprite);
        outputSprite.AddSpriteToSprite(5, spriteH + 2, btn_Start.outputSprite);
        outputSprite.AddSpriteToSprite(9, spriteH + 2, btn_Stop.outputSprite);
        outputSprite.AddSpriteToSprite(13, spriteH + 2, btn_Forward.outputSprite);

        outputSprite.AddSpriteToSprite(spriteW + 3, 0, tb_SpriteW.outputSprite);
        outputSprite.AddSpriteToSprite(spriteW + 3, 5, tb_SpriteH.outputSprite);
        outputSprite.AddSpriteToSprite(spriteW + 3, 10, tb_FrameDelay.outputSprite);
        outputSprite.AddSpriteToSprite(spriteW + 3, 15, tb_FrameCount.outputSprite);
        #endregion

        #region animationFrame
        outputSprite.AddSpriteToSprite(1, 1, sprite.ReturnPartialSprite(frameCounter * spriteW, 0, spriteW, spriteH));

        #endregion
    }
    #region BtnClicks
    private bool BtnBackwardsClick()
    {
        frameCounter--;

        if (frameCounter < 0)
            frameCounter = Convert.ToInt32(tb_FrameCount.content) - 1;
        return true;
    }
    private bool BtnStartClick()
    {
        loop = true;
        return true;
    }
    private bool BtnForwardClick()
    {
        frameCounter++;

        if (frameCounter > Convert.ToInt32(tb_FrameCount.content))
            frameCounter = 0;

        return true;
    }
    private bool BtnStopClick()
    {
        loop = false;
        return true;
    }
    #endregion
}
```