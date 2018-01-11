# Making CS100 level mistakes
Recently encountered a bug where the standard c++ library would not link properly.
Spent 30 odd minutes trying to solve the problem, when I realized I had made the amateur mistake of using gcc instead of g++.

There's an interesting question that can be asked though, Why was I allowed to compile? Or is there only 1 gcc compiler, and does g++ secretly just add more command line options to link more libraries? 
That seems to be the case. [GCC Documentation](https://gcc.gnu.org/onlinedocs/gcc/Invoking-G_002b_002b.html)
