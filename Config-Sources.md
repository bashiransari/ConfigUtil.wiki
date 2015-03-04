ConfgiUtil uses IConfigSource as the source of configurations. There are 3 default implementations of IConfigSource:  

 * AppSettingsConfigSource
    this soruce uses appSettings section of app.config file as the config source

 * DictionaryConfigSource
    this course uses a Dictionary<string,string> as source for configs and you can inject the dictionary when you call LoadConfiguration() method.
    
      public class MyClass{
        public MyClass(){
           var configSource = new Dictionary<string,string>();
           //load dictionary keys and values from DB or file.
           this.LoadConfiguration(configSource);
        }
     }