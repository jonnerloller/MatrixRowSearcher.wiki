# Making CS100 level mistakes
Recently encountered a bug where the standard c++ library would not link properly.
Spent 30 odd minutes trying to solve the problem, when I realized I had made the amateur mistake of using gcc instead of g++.

There's an interesting question that can be asked though, Why was I allowed to compile? Or is there only 1 gcc compiler, and does g++ secretly just add more command line options to link more libraries? 
That seems to be the case. [GCC Documentation](https://gcc.gnu.org/onlinedocs/gcc/Invoking-G_002b_002b.html)

# Hash table of Hash tables
The algorithm to solve the problem I initially thought works, but is O(n) in the worst case. Initially I thought to index the numbers by the number in the sequence, but if there are many patterns that start with the same prefix, 
e.g a b a c a d a e a f a g , then node traversal to resolve the remaining still is bounded by O(N), the length of the row.
However if we can make the node traversal O(1), then the algorithm becomes bounded by O(M), the length of the pattern. substring search algorithms generally use an array to do this since they know that their domain is limited to ascii characters, but since we may be working on the domain of integers, will have to use a hash table

# Should probably write a zip wrapper
Was initially going to take in an encrypted zip file as input, but the zlib documentation was a little bit of a pain to read. In retrospect, should have investigated earlier. Now I'm thinking I should write a nice c++ wrapper over it. I heard that one already exists, but yeah I think I'll try my hand at that next.