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
|655842a40c10d9c6|GCC|6.2.1|902 ns|572 ns|804 ns|1008 ns|485 ns|474 ns|1632 ns|
|50e2063bd6a86f6b|GCC|6.2.1|863 ns|550 ns|777 ns|1011 ns|461 ns|463 ns|1484 ns|
