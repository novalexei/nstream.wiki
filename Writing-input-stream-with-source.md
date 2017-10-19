## Writing input stream with source.

In order to write your own intput stream with __nova::stream__ you'll need to write _source_ class. The _source_ class has the following requirements:

- It should have type definitions for character type and for category (which in this case is always _source_):

```cpp
typedef source                 category;
typedef /* character type */   char_type;
```

- It should implement the following method:

```cpp
std::streamsize read(char_type* s, std::streamsize n);
```

Method _read_ reads from the underlying stream into buffer _s_ up to _n_ characters and returns the actual number of characters read.

### Example

Let's write simple replacement for __std::istringstream__

```cpp
#include <nova/io.h>

using namespace nova;

template<typename CharT>
class string_ref_source
{
public:
    typedef source                   category;
    typedef CharT                    char_type;
    typedef std::basic_string<CharT> string_type;

    explicit string_ref_source(const string_type& str) : _buffer{str} {}

    std::streamsize read(char_type* s, std::streamsize n)
    {
        if (ptr >= _buffer.size()) return 0;
        std::streamsize toWrite = n < _buffer.size() - ptr ? n : _buffer.size() - ptr;
        std::copy(_buffer.data()+ptr, _buffer.data()+ptr+toWrite, s);
        ptr += toWrite;
        return toWrite;
    }
private:
    const string_type& _buffer;
    typename string_type::size_type ptr = 0;
};
```

And here is how it can be used:

```cpp
int main()
{
    std::string s{"123 456"};
    instream<string_ref_source<char>> in{s};
    int i1, i2;
    in >> i1 >> i2;
    std::cout << i1 << " " << i2 << std::endl;
    return 0;
}
```

### Buffering

By default __nova::instream__ is unbuffered, but you can request buffering. Template class __nova::instream__ accepts buffering info class as a second template argument. For example if we want to have 1Kb buffer we can create the object as follows:

```cpp
instream<string_ref_source<char>, buffering<1024>> in{s};
```

or

```cpp
instream<string_ref_source<char>, buffer_1k> in{s};
```

Back to the [Tutorial](nstream-Tutorial)

Or to the next: [Writing output stream with sink](Writing-output-stream-with-sink)