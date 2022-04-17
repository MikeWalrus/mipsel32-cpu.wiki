与软件开发使用调试器调试类似，仿真过程中发现代码无法通过 testbench 中的测试时，需要通过查看波形来找到代码中的错误.

[GTK Wave](http://gtkwave.sourceforge.net/) 是使用广泛的波形查看软件，和 Icarus Verilog 一样，也是 gEDA 项目的一个自由软件.
GTK Wave 支持各种波形文件格式，包括 VCD 和 lxt2，可以直接打开 Icarus Verilog 或者其他仿真软件生成的波形文件.
使用时，在模块层次中单击要选择的模块，再在选择信号的窗口中通过双击或拖拽将要查看的信号的波形添加到查看区域.

## 较实用的功能
1. 选中多个信号按 `g` 对信号进行分组，便于查看相关的信号. 双击组名可以收起该组信号.

![gtkwave_1_1](https://user-images.githubusercontent.com/70618504/163715159-ecfaa963-6980-429a-9447-7a284dcb5b89.jpg)

![gtkwave_1](https://user-images.githubusercontent.com/70618504/163715155-70ccc86c-b651-4aaa-8501-7a52a7d4044d.jpg)

2. 在右键菜单中更改信号的波形颜色. 这使得重要的信号突出显示，便于调试时确定重要的事件.

![gtkwave_2](https://user-images.githubusercontent.com/70618504/163715170-60a5a72d-e19b-49ad-a64e-fe9f68240c75.jpg)


3. 选中信号后，用菜单中的 Markers->Find Next Edge 可以找到某个信号下一个变化的时刻.
