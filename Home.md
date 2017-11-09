# Welcome to the C++ Coding Practice wiki!  


The following is a list of topics to study and a brief summary and important notes on each topic and list of good/useful questions.
(I wrote the list from Cracking the coding interview, also using the following references: 
[Cheat Sheet](https://gist.github.com/TSiege/cbb0507082bb18ff7e4b),
[Gainlo](http://blog.gainlo.co/index.php/2017/02/18/chapter-1-get-interview-google-complete-guide-google-interview-preparation/),
[Google TechDev](https://techdevguide.withgoogle.com/paths/foundational/))
We'll keep updating this wiki as we go through each topic.
## Data Structures
### _Arrays_

**Definition**  

Stores data elements based on a sequential, most commonly 0 based, index.

**Key points**  

Optimal for constant access to specific indices. Bad for finding specific elements.
Arrays can have constant size or they can dynamically resize.
If a dynamic array is full, it copies it's contents to a larger array. A good way to do this is to double the size when array is full, this way (it can be proved) that the amortized cost of insertion is still O(1).

**Big O efficiency**  

Index access: O(1)
Find an element: O(n)(If array is sorted, O(log n) with binary search)
Insertion: O(1) if at the end of the array, O(n) otherwise

**C++ Implementation notes**  

Arrays can be implemented either as fixed or dynamic sized arrays (e.g int a[10];) or we can use stl vectors.

#### Coding problems

List of coding problems for this topic (mostly from leetcode probably) + maybe some points on each question

**Warm up:**

[Degree of an array](https://leetcode.com/problems/degree-of-an-array/description/)


[Shortest unsorted continuous subarray](https://leetcode.com/problems/shortest-unsorted-continuous-subarray/description/) ([Our Code](https://github.com/BaharehMz/Cpp-Coding-Practice/tree/master/Arrays/shortest_unsorted_cont_subarray))


**Medium:**

**Hard:**


### _Hash tables_

#### C++ Implementation notes
Using C++ STL, we can use ordered or unordered map:
`unordered_map<int, int> my_map;`
Useful functions: insert, find, count

### _Strings_
### _Linked Lists_
### _Stacks_
### _Queues_
### _Trees (Includes binary trees)_
### _Heaps_
### _Graphs_

## Concepts & Algorithms
### _Bit Manipulation_
### _Recursive programming_
### _Dynamic programming_
### _Sort and search_
### _Tree & Graph algorithms_
### _Testing_


## Object Oriented Design
### _System Design & Scalability_

## C & C++ Must Knows

## Additional Topics

### _Red-Black Trees_
### _MapReduce_
