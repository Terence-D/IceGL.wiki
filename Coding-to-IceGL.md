Image Controls
==============
The Image control is the simplest, most basic control.  It's designed to simply display a portion of a Texture atlas to the screen.  You'll need to first have a Texture to draw from by instantiating a `GLTexture`:

    GLTexture(Context context, java.lang.String atlasName, float spriteSize, float targetWidth, float targetHeight)

At minimum, you'll have to specify the dimensions of the image and set the texture ID to the created texture.  The below code could be placed in your GLScreen's constructor:
    
    GLTexture myTexture = new GLTexture(context, "image.jpg", 32, 256, 256); //256x256 image, divided into 32px sized "tiles"
    Image myImage = new Image(this);
    myImage.setTextureID(myTexture.getTextureID());
    myImage.setWidth(2); //set how wide the image will appear on the screen, in grid units 
    myImage.setHeight(2); //set how high the image will appear on the screen, in grid units 
    myImage.setBottom(0); //set the image at the bottom of the screen
    myImage.setLeft(0); //set the image at the left side of the screen
    myImage.setTexturePosition(0, 0); //set where in the texture we start drawing from
    myImage.setTextureOffset(1, 1); //determine how much of the texture we are using to draw.  1 indicates the entire texture

Label
=====
Labels display text messages on the screen.  You can specify Size, Color, and Justification.  Optionally you can specify a specific font for the label to appear different then the default font.ttf.

    Label myLabel = new Label(this);
    myLabel.setFontSize(24); 
    myLabel.setColor(GLColor.Red);
    myLabel.setText("Hello World!");
    myLabel.setBottom(5); //set the image at the bottom of the screen
    //the three settings below will ensure the text is centered
    myLabel.setTextJustification(CENTER_JUSTIFY);
    myLabel.setLeft(0); 
    myLabe.setWidth(ScreenConfiguration.getHorizontalTiles());

Text Entry
==========
Similar to a Label, this control will also allow the user to change the text by tapping on the Text.  An Android System dialog will appear and allow text input via the native Android OS (Onscreen Keyboard, Physical Keyboard, Voice, etc).  Text is Underlined to differentiate from Label.
Buttons
======
A button will listen for Touch events (via [[OnTouchListener|http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/controls/OnTouchListener.html]]) and perform whatever action you specify.
Checked Buttons
=============
Grids
====
Events
=====
Changing Screens
==============