# Polaris library

## General
This is a C++ library. It is based on C++11. It contains a lot of tools for OI.

## Library introduction
### Segment tree library
You can use this library by `#include <polaris/segment_tree>`

#### Constructors
1. `segment_tree<...> s;` creates a null segment tree.
2. `segment_tree<...> s(l, r, v);` where v is a `vector` creates a segment tree with the value of `v` from range [`l`, `r`).

#### Destructor
Delete the segment_tree.

#### Managing operations
1. `s.construct(l, r, v)` where `v` is a `vector` creates a segment tree with the value of `v` from range [`l`, `r`).
2. `s.destroy()` deletes the segment tree.

#### Data member operations
1. `s.root()` returns the pointer of root.
2. `s.infinite()` returns the value of infinite value.
3. `s.data_functor()` returns the data functor.
4. `s.begin()` returns the beginning of the range of the segment tree.
5. `s.end()` returns the end of the range of the segment tree.
6. **Note:** The range of the segment tree is like `[l, r)`.

#### Node operations
1. `s.push_up(c)` updates the value of node `c` using the value of its left child and right child.
2. `s.push_down(c, m)` pushes the mark of node `c` onto its left child and right child using mark function `m`.

#### Data structure operations
1. `s.search(l, r, m)` where `m` is a mark function searches the value defined by data functor in range [`l`, `r`).
2. `s.modify(p, x, f, m)` where `f` is a modify function and `m` is a mark function updates the value at position `p` using `f(c, x)` where `c` is the current node.
3. `s.modify(l, r, x, f, m)` where `f` is a modify function and `m` is a mark function updates the value in range [`l`, `r`) `p` using `f(c, x)` where `c` is the current node.
