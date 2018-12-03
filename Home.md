# C++ Algorithms & Data Structures

[![C++ Standards](https://github.com/pskrunner14/cpp-algs/blob/master/extra/cpp_status.svg)](https://github.com/pskrunner14/cpp-algs/wiki) [![Build Status](https://travis-ci.org/pskrunner14/cpp-algs.svg?branch=master)](https://travis-ci.org/pskrunner14/cpp-algs) [![Codacy Badge](https://api.codacy.com/project/badge/Grade/daf097a7fe524ddcaeb8dc005755cdb4)](https://www.codacy.com/app/pskrunner14/cpp-practice?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=pskrunner14/cpp-practice&amp;utm_campaign=Badge_Grade)

These are C++ implementations of various algorithms and data structures optimized and modularized for peak performance and extensibility. This project includes support for C++11 std and can currently only be built on Linux.

**[See Wiki for more details](https://github.com/pskrunner14/cpp-algs/wiki)**

## Getting Started

You need to have any recent C++ compiler with C++11 support installed on your system along with a few pre-requisites:

* [Boost](https://www.boost.org/) (libboost)
* [CMAKE](https://cmake.org/)

The following commands will get you through the installation of the dependencies:

```bash
sudo apt-get install libboost-all-dev
sudo add-apt-repository ppa:george-edison55/cmake-3.x
sudo apt-get update
sudo apt-get install cmake
```

Once you're done with the above installation, you can build the project using CMAKE:

```bash
git clone https://github.com/pskrunner14/cpp-algs.git
cd cpp-algs/
./install.sh
```

## Packages

### Algorithms Library

* Sorting
    * [Bubble Sort](https://github.com/pskrunner14/cpp-algs/wiki#bubble-sort)
    * [Selection Sort](https://github.com/pskrunner14/cpp-algs/wiki#selection-sort)
    * [Insertion Sort](https://github.com/pskrunner14/cpp-algs/wiki#insertion-sort)
    * [Shell Sort](https://github.com/pskrunner14/cpp-algs/wiki#shell-sort)
    * [Merge Sort](https://github.com/pskrunner14/cpp-algs/wiki#merge-sort)
    * [Quick Sort](https://github.com/pskrunner14/cpp-algs/wiki#quick-sort)
    * [Heap Sort](https://github.com/pskrunner14/cpp-algs/wiki#heap-sort)

* Searching
    * [Linear Search](https://github.com/pskrunner14/cpp-algs/wiki#linear-search)
    * [Binary Search](https://github.com/pskrunner14/cpp-algs/wiki#binary-search)
    * [Ternary Search](https://github.com/pskrunner14/cpp-algs/wiki#ternary-search)

* Miscellaneous
    * [Matrix Multiplication](https://github.com/pskrunner14/cpp-algs/wiki#matrix-multiplication)
    * [Matrix Chain Multiplication](https://github.com/pskrunner14/cpp-algs/wiki#matrix-chain-multiplication)

### Data Structures Library

* Basic
    * [Stack](https://github.com/pskrunner14/cpp-algs/wiki#stack)
    * [Queue](https://github.com/pskrunner14/cpp-algs/wiki#queue)
    * [Deque](https://github.com/pskrunner14/cpp-algs/wiki#deque)
    * [Vector](https://github.com/pskrunner14/cpp-algs/wiki#vector)

* Linked List
    * [Singly Linked List](https://github.com/pskrunner14/cpp-algs/wiki#singly-linked-list)
    * [Doubly Linked List](https://github.com/pskrunner14/cpp-algs/wiki#doubly-linked-list)
    * [Circular Singly Linked List](https://github.com/pskrunner14/cpp-algs/wiki#circular-singly-linked-list)
    * [Circular Doubly Linked List](https://github.com/pskrunner14/cpp-algs/cpp_algs/data_structures/circular_doubly_linked_list.hpp)

* Tree
    * [Tree](https://github.com/pskrunner14/cpp-algs/wiki#tree)
    * [Binary Search Tree](https://github.com/pskrunner14/cpp-algs/wiki#binary-search-tree)
    * [Trie](https://github.com/pskrunner14/cpp-algs/wiki#trie)

* Miscellaneous
    * [Hashmap](https://github.com/pskrunner14/cpp-algs/wiki#hashmap)

## Documentation

### Basic Usage

```
// simply include a single header file
#include <cpp_algs.hpp>

// ...

// al namespace for algorithms
std::vector<int> v = {541, 12, 56, 62, 1234, 656547, 123, 1}
al::quickSort<int>(v);

// ...

// ds namespace for data structures
ds::Trie t;
t.insertWord("hello");
t.insertWord("world");
```

## References

* [Introduction to Algorithms](https://mitpress.mit.edu/books/introduction-algorithms-third-edition)
* [Algs4 Algorithms Library](https://algs4.cs.princeton.edu/home/)
* [Stanford CS Education Library](http://cslibrary.stanford.edu/)

## License

This project is distributed under the [MIT License](https://opensource.org/licenses/MIT), see [LICENSE](./LICENSE) for more information.