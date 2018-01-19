# Optimizations done
Definitions that we will use in this page.
* **N** <- Length of InputData
* **M** <- Size of Domain of InputData

All testing data was done on a data set of size 6000 [large.txt], with a search sequence of size 8. Unless stated otherwise, testing is done using closestSearch [Relatively slow algorithm in the worst case]

After 1000 iterations, average time per iteration is 17,851,062 ns

## Hash table vs BST
I initially started off using a hash table, but after profiling on a data sizes of various lengths, decided to switch to a Binary Search Tree instead. std::map vs std::unordered_map. The result, 

After 1000 iterations, average time per iteration is 13,386,245 ns
## Allocators
When I first started to preprocess the data, I ended up using unique_ptrs just to ensure that I didn't have to do any cleaning up after myself. But of course there is overhead to pay, so I switched it back to using Raw Pointers with a custom allocator.

Search time dropped to 10,340,365 ns per iteration.

Well, It's still not a good number, but what else can I do? After profiling the other 2 search algorithms, which were way faster at

~216 ns per iteration, it was clear that the algorithm itself needs some work.
# Optimizations considered
Before discussing about the issues in the algorithm, I'll talk about another potential optimization I've thought about. Now I didn't implement it, but mainly because I was trying to focus on the speed of the search algorithm itself, and not the speed of data pre-processing.
## Better Data pre-processing algorithm
Currently the Data pre-processing algorithm is **O(N^2)**. It can definitely be improved. I've read that it can be solved in **O(NLogN)**
## Node Culling
Currently Memory usage is **O(N^2)**. Well to be more precise it's **O(1/2N^2)**. We can optimize this by batching nodes which only have single children together. Take for example, A-B-C-D-E-F as 6 nodes, can become ABCDEF as 1 node, if none of them have more than 1 child.

## Change of Algorithm


