* {}初始化是最常用的初始化，它阻止收缩转换（narrowing conversions），并可以免除C++中一些奇怪的语法
```
double x, y, z;
...
int sum1{x+y+z}; //error! sum of doubles may not be expressible as int
int sum2(x+y+z); //okay
int sum3 = x+y+z; // ditto
```