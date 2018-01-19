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

## Algorithm change
My Initial algorithm was too slow, so it was time to optimize. Here's the general way the initial algorithm worked.

````
int ClosestMatch(Node n,Sequence s)
{
  int numMatches = 0;
  Sequence s2 = {s[1],s[2],...s[n]};
  if n has child c that is s[0]
      numMatches = 1 + ClosestMatch(c,s2);
  
  numMatches = max(numMatches,ClosestMatch(n,s2));
  return numMatches;    
}
````
### Issues with this algorithm 
Recursive in nature, Recursion tree runs pretty deep. Each call to ClosestMatch has a binary search tree lookup, lots of indirection.

### Optimization via storing indexes.
On top of just creating a Node Tree to traverse, each node also stores the indices of where that node was found. e.g. If we are dealing with data A-B-C-A-E, the node tree may look like this
````
Root
    |-A-B-C-A-E
      |-E
    |-B
    |-C
    |-E

````

Now `Root->A` will store the indices where both A's were found, meaning that when I query the root node for A, I obtain the potential locations of A. I can then use the index, and Apply a simple window matching algorithm on it. For example

````
Sequence s = [A,E,F]
InputData g = [A,B,C,A,D,F]
[A,E,F]
[A,B,C,A,D,F]
[1,0,0,0,0,0] 1 match

      [A,E,F]
[A,B,C,A,D,F]
[0,0,0,1,0,1] 2 matches
````
So the algorithm ultimately becomes
````
int ClosestMatch(Node n,Sequence s)
{
  int numMatches = 0;
  Sequence s2 = {s[1],s[2],...s[n]};
  if n has child c that is s[0]
      for indices in c
         numMatches = CheckMatchingPattern(index,s)
  
  numMatches = max(numMatches,ClosestMatch(n,s2));
  return numMatches;    
}
````
Search time dropped to 210,906 ns per iteration.
At this point, although it is 1000 times the cost of a regular Sequence Search, given the fact that the scenario I am testing is meant to be the worst case for the closest search algorithm, I think I have optimized it to a usable level.

# Optimizations considered
I'll talk about potential optimizations I've thought about. I didn't implement it, but mainly because I was trying to focus on the speed of the search algorithm itself, and not the speed of data pre-processing.
## Better Data pre-processing algorithm
Currently the Data pre-processing algorithm is **O(N^2)**. It can definitely be improved. I've read that it can be solved in **O(NLogN)**
## Node Culling
Currently Memory usage is bounded by **O(N^2)**. Well to be more precise it's also bounded by **O(1/2N^2)**. We can optimize this by batching nodes which only have single children together. Take for example, A-B-C-D-E-F as 6 nodes, can become ABCDEF as 1 node, if none of them have more than 1 child.
## Less usage of std::vector
I pass sequences using vectors, and construct smaller sequences often in the code. I can probably save a few ns by having a wrapper class that has a index to the first element in the sequence, so that I can reuse the sequence without having to dynamically allocate more memory. That being said, I'm willing to not trade readability for it at the moment. 
## Early termination
There are potentially ways to terminate the search earlier by caching the distance from the root to each leaf node, but I did not do it in my implementation




