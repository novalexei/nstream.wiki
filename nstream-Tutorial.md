## nova::stream Tutorial

Writing C++ input/output streams with __nova::stream__ is as easy as writing your own _sink_ or _source_ class with simple interface and providing it as a template argument to _stream_. The idea is very similar to the one in [boost::iostreams](http://www.boost.org/doc/libs/1_65_1/libs/iostreams/doc/index.html). If you're already familiar with __boost::iostreams__ and want to know why I wrote __nova::stream__ and how is it different, see ["Why new stream library"](Why-new-stream-library) section.

- [Writing input stream with source](Writing-input-stream-with-source)
- [Writing output stream with sink](Writing-output-stream-with-sink)
- [Writing input stream with in_buffer_provider](Writing-input-stream-with-in_buffer_provider)
- [Writing output stream with out_buffer_provider](Writing-output-stream-with-out_buffer_provider)
- [Input-output with shared devices](Input-output-with-shared-devices)

Appendices:

- [Why new stream library](Why-new-stream-library)
- [Performance](nstream-Performance)