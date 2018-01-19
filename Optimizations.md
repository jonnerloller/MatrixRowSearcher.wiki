# Optimizations done
Definitions that we will use in this page.
* **N** <- Length of InputData
* **M** <- Size of Domain of InputData

All testing data was done on a data set of size 6000 [large.txt] Unless stated otherwise, testing is done using closestSearch [Relatively slow algorithm in the worst case]

After 1000 iterations, average time per iteration is 17,851,062 ns

## Hash table vs BST
I initially started off using a hash table, but after profiling on a data sizes of various lengths, decided to switch to a Binary Search Tree instead. std::map vs std::unordered_map. The result, 

After 1000 iterations, average time per iteration is 13,386,245 ns
## Allocators
When I first started to preprocess the data, I ended up using unique_ptrs just to ensure that I didn't have to do any cleaning up after myself. But of course there is overhead to pay, so I switched it back to using Raw Pointers with a custom allocator.

Search time dropped to 10,340,365 ns per iteration.

# Optimizations considered
## Change of Algorithm

## Node Culling
