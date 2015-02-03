* Create a new Android Studio project, make sure you target API 15 or higher
* Choose to add a blank activity, accept other options as required
* You will need to supply your own TTF Font file for text - many free ones are available online, but please check that the license matches your needs!  name the font `font.ttf` and place it in your assets folder
* The AAR you built in the Installation section can now be copied into your Android app `lib` folder
* To have it picked up by your application, add the following to your apps build.gradle file, modify the app-debug name as required.  the repositories section goes under the android header:

        repositories {
            flatDir {
                dirs 'libs'
            }
        }

        dependencies {
            compile(name:'app-debug', ext:'aar')
        }
* You can now open up the Activity you will be using, and modify it to inherit from [GLActivity](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/GLActivity.html).  You also need to add a line in `onCreate()` to change to the first [GLScreen](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/GLScreen.html) you want the user to see in your application.  An example is below:

        public class MainActivity extends GLActivity
        {
            @Override
            protected void onCreate(Bundle savedInstanceState) {
                super.onCreate(savedInstanceState);
                changeScreen (new WelcomeScreen(this));
            }
        }
* The last step is to create a new class, this time inherited from [GLScreen](http://terence-d.github.io/IceGL/apidoc/ca/coffeeshopstudio/icegl/gl/GLScreen.html).  A very basic example that will show text on the screen is below:
    
        public class WelcomeScreen extends GLScreen
        {
            public WelcomeScreen(final GLActivity activity)
            {
                super(activity);
     
                Label title = new Label(this);
                title.setBottom(11);
                title.setLeft(0);
                title.setWidth(ScreenConfiguration.getHorizontalTiles());
                title.setTextJustification(Label.CENTER_JUSTIFY);
                title.setFontSize(64);
                title.setColor(GLColor.Blue);
                title.setText("Hello World");
            }
        }

Congratulations, you have the beginnings of a functional GUI built with OpenGL ES 2.0 for your new game or application!  Continue on to [[Coding to IceGL|Coding-to-IceGL]]
