# Switch library
This library provides facilities to substitute for old selective structures (i.e. if-else and switch-case).

## Functions
### `switch_case`
```cpp
template<typename _Tp, typename _Up, typename... _Vp>
auto
switch_case(_Tp&& __switch, _Up&& __default, _Vp&&... __case);
```
- *Effects*: Invokes function in a selective structure.
- *Requires*: Default and case functions should be *Invocable*.
- *Returns*: A value or `void`, depending on invoked function.
- *Throws*: Any exception thrown by invoked function.
- *Remarks*: Compare old selective structure and invocation of this function in the example below:
```cpp
std::size_t score;
std::cin >> score;

// Old selective structure
if (score >= 90) std::cout << 'A';
else if (score >= 80) std::cout << 'B';
else if (score >= 60) std::cout << 'C';
else std::cout << 'D';
std::cout << '\n';

// Invocation of this function
std::cout << pol::switch_case([] { return 'D'; },
    std::make_tuple(true, [] { return 'A'; }, [](auto&& v) { return v >= 90; }),
    std::make_tuple(true, [] { return 'B'; }, [](auto&& v) { return v >= 80; }),
    std::make_tuple(true, [] { return 'C'; }, [](auto&& v) { return v >= 60; }))
    << '\n';
```

### `one_of`
```cpp
template<typename _Tp, typename... _Up>
bool
one_of(_Tp&& __value, std::tuple<_Up...>&& __tuple);
```
- *Effects*: Checks whether a value is in a `std::tuple`.
- *Requires*: `_Tp` should be *EqualityComparable*.
- *Returns*: `true` if a value is in a `std::tuple`, `false` otherwise.
