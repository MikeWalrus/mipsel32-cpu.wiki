[Icarus Verilog](http://iverilog.icarus.com/home) 是可用于 Verilog 仿真的自由软件，gEDA 项目的一个成员，安装和使用都比较简单.
Icarus Verilog 由两个程序构成，编译器 `iverilog` 和解释器 `vvp` ，仿真时只需要用 `iverilog` 将 Verilog 语言文件编译成可以被 `vvp` 执行的中间形式文本文件：

    iverilog example.v -o a.out
    ./a.out

或者

    vvp a.out

当使用 Verilog 的 system task `$dumpvars` 来存储仿真波形时，可以在 `vvp` 的命令行参数中指定波形文件的格式.
默认的波形格式为 Verilog 的标准格式 Value Change Dump（VCD）.
VCD 是描述波形的文本格式，所以生成的文件格式较大，读写较慢.
另一个选择是 lxt2 格式（在 vvp 命令中加入 `-lxt2` 参数），其好处是数据以二进制格式存储，文件小、读写速度快.
而且使用 lxt2 可以递增地保存数据，即不需等待仿真全部结束就可以查看已经生成的部分波形.
