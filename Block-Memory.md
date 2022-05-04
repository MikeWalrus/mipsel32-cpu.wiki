有多种方法能够使 Vivado 综合出 BRAM 构成的同步 RAM 模块，例如：
1. 调用 IP 库中的 Block Memory Generator 来生成所需要的内存单元.
2. 在 ram 模块的 Verilog 代码中给存储数据的  reg  变量加上 `(* RAM_STYLE="BLOCK" *)` 的标记.
3. 使用 Xilinx Parameterized Macros （可以在 Vivado 的 Tools \rightarrow Language Template 看到）.
