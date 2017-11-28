# Using keyword

'using' keyword is not allowed for third party libraries (std, boost, fc, etc).

### Right:
```cpp
void foo(cosnt std::string& str) {}
```
### Wrong:
```cpp
using std::string
void function(const string& str) {}
```