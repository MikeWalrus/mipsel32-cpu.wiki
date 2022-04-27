在`cpu132_gettrace/run_vivado`下用vivado执行：
```tcl
open_project ./cpu132_gettrace/cpu132_gettrace.xpr

set_property -dict [list CONFIG.Coe_File {../../../../soft/func_lab9/obj/inst_ram.coe}] [get_ips inst_ram]

launch_simulation

run all
```
如果工程是新的，可能还要生成IP.

`getips`, `create_ip_run`, `launch_runs`