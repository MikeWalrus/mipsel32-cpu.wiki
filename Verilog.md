# 硬件描述语言 Verilog
使用 Verilog 时，有几个需要注意的问题.

## 区分可综合的语句和不可综合的语句.
虽然 Verilog 与软件开发使用的各种编程语言类似，有表达式、变量和赋值等概念，但是它通常并不是用来产生可以执行的程序的，而是作为仿真工具或者综合工具的输入完成硬件的开发.
仿真工具和和综合工具可以接受的 Verilog 语言的子集是不同的，一些 Verilog 语言结构是用来在仿真时提供变化的信号，另一些既可以在仿真中使用也可以经过综合、实现成为真正的电路.
明显不能综合的 Verilog 的例子有 `initial` 语句、用 `#` 表示的延时等.
其他的例如 `$clog2` 这种数学函数可以用于计算端口的位数，但是用在给变量赋值的表达式中可能就不能综合.
`always` 块中可以使用循环，但循环的次数要在综合时能够得出，判断条件中与变量比较的必须是常量表达式.
一段语句是否可以综合，直觉上可以根据能否在“编译时”简单地推出对应的电路来判断，实际编写代码时，可以依靠工具给出的提示来找到不能综合的片段.

## 区分时序逻辑和组合逻辑
Verilog 的数据分为 net 和 variable 类型，使用方式不一样，对应的硬件结构也不一样，但是不是完全对应组合逻辑和时序逻辑.
net 数据类型表示的是连接，不储存值，只能“赋值”一次，表示将信号连接起来.
variable 数据类型表示的是存储数据的变量，可以在 `always` 中多次赋值，
组合逻辑可以用 `reg` 也可以用 `wire` 实现，涉及到不同条件的有不同优先级时用 `reg` 和 `always` 中的 `if` 结构写，代码比较容易阅读，而不涉及优先级时使用 `wire` 和 `assign` 语句实现更为简单.
时序逻辑只能使用变量.
`always` 结构需要注意的是，组合逻辑的 sensitivity list 不要出现边沿触发的关键字 `posedge` (`negedge`)，要包括有关的所有信号；时序逻辑的 sensitivity list 一般就是 `posedge clk` .（见[FPGA designs with Verilog](https://verilogguide.readthedocs.io/en/latest/index.html)）
不要混用上升沿和下降沿（参考[Stack Exchange](https://electronics.stackexchange.com/questions/39709/using-both-edges-of-a-clock)），或者引入其他信号来实现异步清零，因为 FPGA 的触发器一般不支持.
时序逻辑的赋值应该全部使用非阻塞赋值，组合逻辑的赋值全部使用阻塞赋值，这样做可以简化编写代码的思路和避免仿真与最后的电路产生不同的结果.

## 其他
使用参数而不是宏来使模块参数化.（见[该文章](https://www.researchgate.net/publication/228902957_New_Verilog-2001_Techniques_for_Creating_Parameterized_Models_or_Down_Withdefine_and_Death_of_a_defparam)） 模块定义时可以声明参数，在实例化的时候可以覆盖模块定义中的默认值，达到改变参数的目的.
端口宽度定义时可以使用参数来统一重复出现的端口宽度，或者表达宽度之间的数量关系.
参数还可以用于在 `generate` 语句（ `generate` 关键词可以省略）中有条件地使用模块中的逻辑，代替不必要的宏和 `` `ifdef ``.

如果不清楚 Verilog 的某个具体语法，可以查阅 [Verilog 标准](https://ieeexplore.ieee.org/document/1620780/).

如果没有思路，可以参考<http://fpgacpu.ca/fpga/index.html>.
