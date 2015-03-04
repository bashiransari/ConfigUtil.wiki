If you want to load some **properties values** from **app.config** or any other sources like a **Json string** stored in DB or file ConfigUtil will do it for you in best way.  
ConfigUtil can **convert property values form/to string** to load and store them in simple way.   
All you should do is to decorate you properties with **ConfigProp** attribute, you can specify default value and custom title for properties too, then you should call **this.LoadConfiguration()** method in class constructor any method.

    public class SplashScreen
    {
        [ConfigProp]
        public TimeSpan Delay { get; set; }

        [ConfigProp("My Splash Screen")]//specificity the default value (in case of absence of this property value in app config "My Splash Screen" value will be assigned)
        public string HeaderTitle { get; set; }

        [ConfigProp("ImagesCount",5)]//ImageCount is the key to load value from app.config and 5 is default value
        public string NumberOfImages { get; set; }
        
        public SplashScreen(){
           this.LoadConfiguration();//loads the configuration from app.config file (appSettings section)
        }
    }

