ConfigUtil uses IStringParser implementations to convert many types to/from string.
Theere is 5 default StringParse implmentations. You can also create you own implementation of IStringParser and register your implementation in ConfigUtil too.

* **ColorStringParser**
    * convert colors from/to string, it can use 2 types of color:  
     1) Color names :'red', 'green', 'blue', ...  
     2) Color codes(RGB and ARGB): '#FF00CC00', '#00FFBB'


* **EnumStringParser**
    * convert enums from/to string


* **ListStringParser**
    * convert generic lists from/to string, it uses "," as default separator in lists of course you can change it too.


* **ConvertibleStringParser**
    * Boolean
    * Byte
    * Char
    * DateTime
    * Decimal
    * Double
    * Short
    * Int32
    * Int64
    * SByte
    * Single
    * String
    * Object
    * UInt16
    * UInt32
    * UInt64

