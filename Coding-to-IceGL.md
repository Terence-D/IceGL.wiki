[Image](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Image.html)
==============
The [Image](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Image.html) control is the simplest, most basic Control.  It's designed to simply display a portion of a [GLTexture](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/GLTexture.html) to the screen.  You'll need to first have a Texture to draw from by instantiating a [GLTexture](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/GLTexture.html).

At minimum, you'll have to specify the dimensions of the image and set the texture ID to the created texture.  The below code could be placed in your [GLScreen](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/GLScreen.html) constructor:
    
    GLTexture myTexture = new GLTexture(context, "image.jpg", 32, 256, 256); //256x256 image, divided into 32px sized "tiles"
    Image myImage = new Image(this);
    myImage.setTextureID(myTexture.getTextureID());
    myImage.setWidth(2); //set how wide the image will appear on the screen, in grid units 
    myImage.setHeight(2); //set how high the image will appear on the screen, in grid units 
    myImage.setBottom(0); //set the image at the bottom of the screen
    myImage.setLeft(0); //set the image at the left side of the screen
    myImage.setTexturePosition(0, 0); //set where in the texture we start drawing from
    myImage.setTextureOffset(1, 1); //determine how much of the texture we are using to draw.  1 indicates the entire texture

[Label](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Label.html)
=====
A [Label](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Label.html) simply displays text to the screen.  You can specify Size, Color, and Justification.  Optionally you can specify a specific font for the label to appear different then the default font.ttf.

    Label myLabel = new Label(this);
    myLabel.setFontSize(24); 
    myLabel.setColor(GLColor.Red);
    myLabel.setText("Hello World!");
    myLabel.setBottom(5); //set the image at the bottom of the screen
    //the three settings below will ensure the text is centered
    myLabel.setTextJustification(CENTER_JUSTIFY);
    myLabel.setLeft(0); 
    myLabe.setWidth(ScreenConfiguration.getHorizontalTiles());

[Textbox](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Textbox.html)
==========
Similar to a [Label](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Label.html), this control will also allow the user to change the text by tapping on the displayed text.  An Android System dialog will appear and allow text input via the native Android OS (Onscreen Keyboard, Physical Keyboard, Voice, etc).  Text is Underlined to differentiate from a [Label](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Label.html).
[Button](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/Button.html)
=====
A button will listen for Touch events (via [[OnTouchListener|http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/OnTouchListener.html]]) and perform whatever action you specify in the listener, for example:

    myButton.onTouchListener = new OnTouchListener()
    {
    @Override
    public boolean onTouch(MotionEvent event)
    {
            if (event.getAction() == MotionEvent.ACTION_UP)
            {
                activity.changeScreen(new anotherScreen(activity));
                return true;
            } else
                return false;
            }
    };

[Checked Button](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/CheckedButton.html)
=============
A Checked Button looks and behaves similar to a regular Button, however on pressed it retains it's state.  State is toggled by tapping on the button, and retrieved via [getStatus](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/CheckedButton.html#getStatus()).
Grids
====
By default, positioning and sizing of Controls on the screen are done via a 12 x 12 grid to ensure it looks similar on any screen size.  You can adjust (and retrieve) the tile count via the [ScreenConfiguration](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/ScreenConfiguration.html) class methods:
* [getHorizontalTiles](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/ScreenConfiguration.html#getHorizontalTiles())
* [getVerticalTiles](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/ScreenConfiguration.html#getVerticalTiles())
* [setHorizontalTiles](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/ScreenConfiguration.html#setHorizontalTiles(int))
* [setVerticalTiles](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/ScreenConfiguration.html#setVerticalTiles(int))

Changing Screens
==============
Moving between screens is handled via the [changeScreen](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/GLActivity.html#changeScreen(ca.coffeeshopstudio.icegl.gl.GLScreen)) method in the screens parent activity.  

      activity.changeScreen(new anotherScreen(activity));