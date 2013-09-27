c#的数据类型
==========

c#的数据类型可以分为两类：`值类型`和`引用类型`。

值类型
-----
* bool
* char
* byte
* sbyte
* short
* ushort
* int
* uint
* long
* ulong
* float
* double
* decimal
* enum
* struct

引用类型
------
* object
* class
* interface
* delegate
* string
* array

string这种类型比较特殊，虽然是引用类型，却可以像值类型那样直接赋值：`String a = "abc";`
要注意的是struct 是值类型，不能使用new来创建的。


