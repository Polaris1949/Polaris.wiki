# Union find set library

## Header
```cpp
#include <polaris/ufset>
```

## Class template `basic_ufset`
### Synopsis
```cpp
template<typename _Tp>
class basic_ufset;
```

### Template parameters
- `_Tp` denotes a value type.

### TODO
- [ ] TODO

## Class `seq_ufset`
### Synopsis
```cpp
class seq_ufset;
```

### Type alias
```cpp
using value_type = std::size_t;
using size_type = std::size_t;
```

### Constructors
```cpp
seq_ufset() = default;
```
- *Effects*: Constructs an empty `seq_ufset`.

```cpp
explicit seq_ufset(size_type __ n);
```
- *Effects*: Constructs an empty `seq_ufset`, and initialize it with `__n` default elements.

### Destructor
```cpp
~seq_ufset() noexcept = default;
```
- *Effects*: Destroys a `seq_ufset`.

### Operations
```cpp
void init(size_type __ n);
```
- *Effects*: Initializes a `seq_ufset` with `__n` default elements.

```cpp
value_type& parent(const value_type& __ x);
const value_type& parent(const value_type& __ x) const;
```
- *Effects*: Gets parent value of `__x`.
- *Returns*: A parent value.

```cpp
size_type& rank(const value_type& __ x);
const value_type& rank(const value_type& __ x) const;
```
- *Effects*: Gets rank value of `__x`.
- *Returns*: A rank value.

```cpp
value_type& find(const value_type& __ x);
```
- *Effects*: Gets most ancient parent of `__x`.
- *Returns*: A ancestor value.

```cpp
bool merge(const value_type& __ x, const value_type& __ y);
```
- *Effects*: Merges two groups.
- *Returns*: `true` if merging takes place, `false` otherwise.

```cpp
bool is_brother(const value_type& __ x, const value_type& __ y);
```
- *Effects*: Checks whether two children are brothers.
- *Returns*: `true` if they are brothers, `false` otherwise.

## Class alias `ufset`
### Synopsis
```cpp
using ufset = seq_ufset;
```

### Example
```cpp
// Luogu P3367
#include <iostream>
#include <polaris/ufset>

pol::ufset u;

int main()
{
    std::size_t n, m, o, x, y;
    std::cin >> n >> m;
    u.init(n);

    for (std::size_t i{}; i < m; ++i)
    {
        std::cin >> o >> x >> y;
        --x; --y;
        if (o == 1) u.merge(x, y);
        else std::cout << (u.is_brother(x, y) ? 'Y' : 'N') << '\n';
    }

    return 0;
}
```
