将镜像加载到某地址：
```
restore ./linux.itb binary 0x86000000
```

读取ELF中的符号并重定位到某地址：
```
add-symbol-file u-boot 地址
```