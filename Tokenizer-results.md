## Test conditions
* Release mode, -O3

### Setup 1

* ArchLinux x86_64
* lscpu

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

### Setup 2

* ArchLinux x86_64
* lscpu

```
Architecture:          x86_64
CPU(s):                2
Thread(s) per core:    1
Model name:            Intel(R) Core(TM)2 Duo CPU T5470
CPU max MHz:           1600.0000
CPU min MHz:           800.0000
L1d cache:             32K
L1i cache:             32K
L2 cache:              2048K
```

## Results
|Tokenizer version|Setup|Compiler|identifiers|integers|floats|floats_exp|strings|chars|others|
|---|---|---|---|---|---|---|---|---|---|---|
|b16d16a3c624caf7|1|GCC 6.2.1|930 ns|4364 ns|6707 ns|7000 ns|486 ns|471 ns|1615 ns|
|655842a40c10d9c6|1|GCC 6.2.1|902 ns|572 ns|804 ns|1008 ns|485 ns|474 ns|1632 ns|
|50e2063bd6a86f6b|1|GCC 6.2.1|863 ns|550 ns|777 ns|1011 ns|461 ns|463 ns|1484 ns|

## Notes

* b16d16a3c624caf7 - First version
* 655842a40c10d9c6 - Removed stream for parsing numbers
* 50e2063bd6a86f6b - Iterator functions made inline