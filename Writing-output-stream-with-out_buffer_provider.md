## Writing output stream with out_buffer_provider

The same reasoning we discussed in [the previous section](Writing-input-stream-with-in_buffer_provider) could also be applied to output streams. Can we just give a buffer to our output stream so that it could write into it directly bypassing unnecessary copying and additional buffering? Yes, we can! And this time it will be _out_buffer_provider_:

- It should have type definitions for character type and for category (which in this case is always _out_buffer_provider_):

```cpp
typedef out_buffer_provider    category;
typedef /* character type */   char_type;
```

- It should implement the following methods:

```cpp
std::pair<char_type*, std::size_t> get_out_buffer();
void flush(std::size_t size);
```

Method _get_out_buffer_ returns _std::pair_ containing buffer for the stream buffer to use and number of characters available for the stream to use. If this method returns ```{nullptr, 0}``` it means that no more characters can be written into the output buffer.

Note that in C++17 this method can also return ```std::tuple<char_type*, std::size_t>``` or ```struct {char_type*, std::size_t}```

Method _flush_ is called when the stream is either flushed or closed. As the argument it receives the number of characters starting from the beginning of the buffer returned by the last call to _get_out_buffer_ was written be the stream so far.

### Example
Output buffer provider might be a bit tricky to write because it needs to take care of the buffer grouth and keep track of the current written size. Let's write simple dynamically allocated buffer.

```cpp
template<typename CharT>
class buffer_sink
{
public:
    typedef CharT                         char_type;
    typedef std::basic_string_view<CharT> string_view_type;
    typedef out_buffer_provider           category;

    explicit buffer_sink(std::size_t initial_capacity = 16) :
            _buffer{new char_type[initial_capacity]}, _size{0}, _capacity{initial_capacity} {}

    ~buffer_sink() { delete[] _buffer; }

    std::pair<char_type*, std::size_t> get_out_buffer()
    {
        if (_provided_up_to < _capacity)
        {
            _size = _provided_up_to;
            _provided_up_to = _capacity;
            return {_buffer + _size, _capacity - _size};
        }
        char_type* old_buf = _buffer;
        std::size_t old_capacity = _capacity;
        _capacity *= 2;
        _buffer = new char_type[_capacity];
        std::copy(old_buf, old_buf+old_capacity, _buffer);
        delete[] old_buf;
        _size = _provided_up_to;
        _provided_up_to = _capacity;
        return {_buffer + old_capacity, _capacity - old_capacity};
    }

    void flush(int size) { _size += size; }

    string_view_type view() const { return string_view_type{_buffer, _size}; }
private:
    char_type* _buffer;
    std::size_t _size;
    std::size_t _capacity;
    std::size_t _provided_up_to = 0;
};
```

Some small string optimization can be used here, but for the demonstration purpose this one will work just fine. This buffer provider can be used as usual:

```cpp
int main()
{
    outstream<buffer_sink<char>> out;
    out << 123 << ' ' << 456;
    out.flush();
    std::cout << out->view() << std::endl;
    return 0;
}
```

Back to the [Tutorial](nstream-Tutorial)

Or to the next: [Input-output with shared devices](Input-output-with-shared-devices)