# Segment tree library
You can use it by `#include <polaris/segment_tree>`.

## Class template `segment_tree_node`
### Synopsis
```cpp
template<typename _Tp, typename _MarkT>
class segment_tree_node;
```

### Template parameters
- `_Tp` denotes a value type.
- `_MarkT` denotes a mark type.

### Type aliases
```cpp
using value_type = _Tp;
using mark_type = _MarkT;
using node_type = segment_tree_node<_Tp, _MarkT>;
using size_type = std::size_t;
```

## Class specialization `segment_tree_node<_Tp, void>`
### Synopsis
```cpp
template<typename _Tp>
class segment_tree_node<_Tp, void>;
```

## Class template `segment_tree`

### Constructors
```cpp
segment_tree();
```
- *Effects*: Constructs an empty `segment_tree`.

```cpp
template<typename _Seq>
segment_tree(size_type __begin, size_type __end, const _Seq& __data);
```
- *Effects*: Constructs a `segment_tree` with the value of `__data` from range `[l, r)`.
- *Requires*: `_Seq` should be *Sequence*.

### Destructor
```cpp
~segment_tree() noexcept;
```
- *Effects*: Destroys a `segment_tree`.
- *Throws*: Nothing.

### Managing operations
```cpp
template<typename _Seq>
tree_type& construct(size_type __begin, size_type __end, const _Seq& __data);
```
- *Effects*: Constructs a `segment_tree` with the value of `__data` from range `[l, r)`.
- *Requires*: `_Seq` should be *Sequence*.
- *Returns*: `*this`.
- *Remarks*: Original data (if any) would be destroyed.

```cpp
tree_type& destroy();
```
- *Effects*: Destroys all the data in a `segment_tree`.
- *Returns*: `*this`.

### Data member operations
```cpp
node_type*& root();
const node_type*& root() const;
```
- *Effects*: Gets root pointer.
- *Returns*: A root pointer (const) reference.

```cpp
value_type& infinite();
const value_type& infinite() const;
```
- *Effects*: Gets infinite value representation.
- *Returns*: A infinite value (const) reference.

```cpp
const data_func& data_functor() const;
```
- *Effects*: Gets data calculating functor.
- *Returns*: A data calculating functor const reference.
- *Remarks*: You cannot modify it, or the data structure becomes invalid.

```cpp
size_type begin() const;
```
- *Effects*: Gets beginning boundary of range of a `segment_tree`.
- *Returns*: A beginning boundary.
- *Remarks*: The range of a `segment_tree` is like `[l, r)`.

```cpp
size_type end() const;
```
- *Effects*: Gets end boundary of range of a `segment_tree`.
- *Returns*: A end boundary.
- *Remarks*: The range of a `segment_tree` is like `[l, r)`.

### Node operations
1. `s.push_up(c)` updates the value of node `c` using the value of its left child and right child.
2. `s.push_down(c, m)` pushes the mark of node `c` onto its left child and right child using mark function `m`.

### Data structure operations
1. `s.search(l, r, m)` where `m` is a mark function searches the value defined by data functor in range [`l`, `r`).
2. `s.modify(p, x, f, m)` where `f` is a modify function and `m` is a mark function updates the value at position `p` using `f(c, x)` where `c` is the current node.
3. `s.modify(l, r, x, f, m)` where `f` is a modify function and `m` is a mark function updates the value in range [`l`, `r`) `p` using `f(c, x)` where `c` is the current node.
