# CPP-ALGS Wiki

[![C++ Standards](https://github.com/pskrunner14/cpp-algs/blob/master/extra/cpp_status.svg)](https://github.com/pskrunner14/cpp-algs/wiki) [![Under Development](https://github.com/pskrunner14/cpp-algs/blob/master/extra/under-development.svg)](https://github.com/pskrunner14/cpp-algs/wiki) [![Build Status](https://travis-ci.org/pskrunner14/cpp-algs.svg?branch=master)](https://travis-ci.org/pskrunner14/cpp-algs) [![Codacy Badge](https://api.codacy.com/project/badge/Grade/daf097a7fe524ddcaeb8dc005755cdb4)](https://www.codacy.com/app/pskrunner14/cpp-practice?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=pskrunner14/cpp-practice&amp;utm_campaign=Badge_Grade)

These are C++ implementations of various algorithms and data structures optimized and modularized for peak performance and extensibility. This project includes support for C++11 std and can currently only be built on Linux.

## Getting Started

You need to have any recent C++ compiler with C++11 support and [CMAKE](https://cmake.org/) installed on your system.

```bash
git clone https://github.com/pskrunner14/cpp-algs.git
cd cpp-algs/
./install.sh
```

## Packages

### Algorithms Library

* Sorting
    * [Bubble Sort](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/sorting/bubble_sort.hpp)
    * [Selection Sort](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/sorting/selection_sort.hpp)
    * [Insertion Sort](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/sorting/insertion_sort.hpp)
    * [Shell Sort](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/sorting/shell_sort.hpp)
    * [Merge Sort](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/sorting/merge_sort.hpp)
    * [Quick Sort](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/sorting/quick_sort.hpp)
    * [Heap Sort](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/sorting/heap_sort.hpp)

* Searching
    * [Linear Search](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/searching/linear_search.hpp)
    * [Binary Search](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/searching/binary_search.hpp)
    * [Ternary Search](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/searching/ternary_search.hpp)

* Miscellaneous
    * [Matrix Multiplication](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/misc/matrix_mul.hpp)
    * [Matrix Chain Multiplication](https://github.com/pskrunner14/cpp-algs/cpp_algs/algorithms/misc/chain_matrix_mul.hpp)

### Data Structures Library

* Basic
    * [Stack](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/stack.hpp)
    * [Queue](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/queue.hpp)
    * [Deque](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/deque.hpp)
    * [Vector](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/vector.hpp)

* Linked List
    * [Singly Linked List](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/singly_linked_list.hpp)
    * [Doubly Linked List](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/doubly_linked_list.hpp)
    * [Circular Singly Linked List](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/circular_singly_linked_list.hpp)
    * [Circular Doubly Linked List](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/circular_doubly_linked_list.hpp)

* Tree
    * [Tree](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/tree.hpp)
    * [Binary Search Tree](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/binary_search_tree.hpp)
    * [Trie](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/trie.hpp)

* Miscellaneous
    * [Hashmap](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/hashmap.hpp)

## Documentation

### Basic Usage

```
#include <iostream>
using namespace std;

// simply include a single header file
#include "cpp_algs.hpp"

int main() {
    int size = 6;
    int *array = new int[6]{1, 6, 0, 7, 3, 9};

    // 'al' namespace for algorithms
    al::bubbleSort<int>(array, size);

    // 'ds' namespace for data structures
    ds::Trie t;
    t.insertWord("hello");
}
```

#### Bubble Sort

```
al::bubbleSort<int>(array, size);
```