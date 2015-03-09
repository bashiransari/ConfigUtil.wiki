If you want to load some **properties values** from **app.config** or any other sources like a **Json string** stored in DB or file ConfigUtil will do it for you in best way.  
ConfigUtil can **convert property values form/to string** to load and store them in simple way.   

 **Installation using nuget:**  
 Install-Package ConfigUtil

All you should do is to decorate you properties with **ConfigProp** attribute, you can specify default value and custom title for properties too, then you should call **this.LoadConfiguration()** method in class constructor any method.

    public class ImageSlider
    {
        [ConfigProp]
        public string OverlayText { get; set; }

        [ConfigProp(true)]//default value is true (in case of absence of this property value in app config true will be assigned)
        public bool ShowOverlayText { get; set; }

        [ConfigProp(5)]
        public int ImageCount { get; set; }

        [ConfigProp("Red")]
        public Color BgColor { get; set; }

        [ConfigProp("10,10,10,10,10")]
        public List<int> ImagesDelay { get; set; }

        [ConfigProp]
        public DateTime CreateDate { get; set; }

        [ConfigProp(Name = "Delay")]//Delay is the key to load value from app.config
        public TimeSpan TransitionDelay { get; set; }

 
        public ImageSlider(){
           this.LoadConfiguration();//loads the configuration from app.config file (appSettings section)
        }
     
        public void SaveConfig(){
           this.LoadConfiguration();//Writes properties values to the app.config file (appSettings section)
        }

        public void SaveDefaultConfig(){
           this.SaveDefaultConfiguration();//Writes properties default values to the app.config file (appSettings section)
        }
    }


 * You can use other sources instead of app.config too, [[click here to see Config Sources|Config-Sources]]    
 * ConfigUtil supports most of common data types, to see list of supported data types [[click here|Supported-Datatypes]]