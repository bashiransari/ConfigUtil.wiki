If you have a costume datatype and you want to write you own string converter you can implement IStringParser interface, of course its better to use BaseStringParser abstract class instead.

     public abstract class BaseStringParser: IStringParser
     {
         public abstract bool CanParseToType(Type type);//indicated that the implementation can parse the input type or not
         public abstract object Parse(string value, Type type);//convert string to specific object
         public virtual string ToString(object value, Type type);//if the default .ToString() method dose not do the right string conversion you should override this function, otherwise do not override this function 
     }

here is EnumStringParser implementation as sample:

     public class EnumStringParser : BaseStringParser
     {
         #region BaseStringParser Methods
         public override bool CanParseToType(Type type)
         {
             return type.IsEnum;
         }

         public override object Parse(string value, Type type)
         {
             return Enum.Parse(type, value);
         }

         #endregion
     }

Then you should register your implementation to string parser list.  

        ConfigUtil.StringParser.RegisterParser(new MyCustomePrser());