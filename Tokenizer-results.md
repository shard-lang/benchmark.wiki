## Test conditions
* Release mode, full optimizations
* ArchLinux x86_64

### LSCPU
```
Architecture:          x86_64
CPU(s):                4
Thread(s) per core:    1
Model name:            AMD Phenom(tm) II X4 945 Processor
CPU max MHz:           3000.0000
CPU min MHz:           800.0000
L1d cache:             64K
L1i cache:             64K
L2 cache:              512K
L3 cache:              6144K
```

## Results
|Tokenizer version|Compiler|Compiler version|identifiers|integers|floats|floats_exp|strings|chars|others|
|---|---|---|---|---|---|---|---|---|---|
|0.1.0||||||||||
|655842a40c10d9c6|GCC|6.2.1|9164 ns|7648 ns|7909 ns|8438 ns|6441 ns|5439 ns|22538 ns|
|655842a40c10d9c6|Clang|3.8.1|7991 ns|6535 ns|7101 ns|7648 ns|5731 ns|4515 ns|19366 ns|

