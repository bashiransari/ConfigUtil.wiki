ConfgiUtil uses IConfigSource as the source of configurations. There are 3 default implementations of IConfigSource:  

 * AppSettingsConfigSource   
    this soruce uses appSettings section of app.config file as the config source

 * DictionaryConfigSource  
    this source uses a Dictionary<string,string> as source for configs and you can inject the dictionary when you call LoadConfiguration() method.  


        public class MyClass{
          //Config properties

          public MyClass(){
             var configSource = new Dictionary<string,string>();
             //load dictionary keys and values from DB or file.
             this.LoadConfiguration(configSource);
          }
        }

 * JsonConfigSource
    this source uses a Json string as source for configs.

        public class MyClass{
          //Config properties

          public MyClass(){
	      string configSource=
              @"{
		ShowImages:'True',                        
		ImagesCount:'4',
		ImagesDelay:'10,10,15,20',
                CreateDate:'2014/1/2 15:10:20',
                TransitionDelay:'00:00:10',
                BgColor:'#FF00CC',
             }";
             //load Json keys and values from DB or file.
             this.LoadConfiguration(configSource);
          }
        }
