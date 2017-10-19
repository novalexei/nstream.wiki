## Writing output stream with sink.

In order to write your own output stream with __nova::stream__ you'll need to write _sink_ class. The _sink__ class has the following requirements:

- It should have type definitions for character type and for category (which in this case is always _sink_):

```cpp
typedef sink                   category;
typedef /* character type */   char_type;
```

- It should implement the following methods:

```cpp
std::streamsize write(const char_type* s, std::streamsize n);
void flush();
```

Method _write_ will attempt to write _n_ characters from provided buffer _s_ and return the number of bytes successfully written.

Method _flush_ will flush the underlying stream or do nothing if the stream cannot be flushed.

### Example.

Let's write simple replacement for __std::ostringstream__

```cpp
#include <nova/io.h>

using namespace nova;

template<typename CharT>
class string_sink
{
public:
    typedef sink                          category;

    typedef CharT                         char_type;
    typedef std::basic_string<CharT>      string_type;
    typedef std::basic_string_view<CharT> string_view_type;

    string_sink() : _buffer{} {}
    explicit string_sink(string_type str) : _buffer{str} {}

    std::streamsize write(const CharT* s, std::streamsize n)
    {
        _buffer.append(s, n);
        return n;
    }
    void flush() { }

    string_view_type view() const { return string_view_type{_buffer}; }
private:
    string_type _buffer;
};
```

Looks self-explanatory so far? Let's use it.

```cpp
int main()
{
    outstream<string_sink<char>> out;
    out << 123 << ' ' << 456;
    out.flush();
    std::cout << out->view() << std::endl;
    return 0;
}
```

This is it.

### Buffering

By default __nova::ostream__ is unbuffered, but you can request buffering. Template class __nova::ostream__ accepts buffering info class as a second template argument. For example if we want to have 1Kb buffer we can create the object as follows:

```cpp
outstream<string_sink<char>, buffering<1024>> out;
```

__nova::stream__ also provides a number of predefined classes for buffering:

```cpp
outstream<string_sink<char>, buffer_1k> out;
```

Back to the [Tutorial](nstream-Tutorial)

Or to the next: [Writing input stream with source](Writing-input-stream-with-source)