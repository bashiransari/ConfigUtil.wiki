ConfigUtil uses IStringParser implementations to convert many types to/from string.
Theere is 5 default StringParse implmentations. You can also create you own implementation of IStringParser and register your implementation in ConfigUtil too.

* **ColorStringParser**
    * convert colors from/to string


* **EnumStringParser**
    * convert enums from/to string


* **ListStringParser**
    * convert generic lists from/to string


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

