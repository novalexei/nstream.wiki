### Performance test

This is very quick and informal performance test of various string streams. In this test we write random integer into string using C++ output stream and read it back from that string with input stream and make sure that initial and resulting numbers are equal. The contestants:

- Standard _std::istringstream/std::ostringstream_
- __boost::iostreams__ with sink and source described in [boost::iostreams tutorial](http://www.boost.org/doc/libs/1_65_1/libs/iostreams/doc/index.html)
- __nova::stream__ with _in_buffer_provider_ and _out_buffer_provider_ described in sections "[Writing input stream with in_buffer_provider](Writing-input-stream-with-in_buffer_provider)" and "[Writing output stream with out_buffer_provider](Writing-output-stream-with-out_buffer_provider)" with minor change in _out_buffer_provider_ to implement small string optimization.

The results (with gcc 7.2):

| stream | Execution time (ms) | Compiled size delta in bytes (stripped) |
| --- | --- | --- |
| _std::stringstream_ | 6002 | 8224 |
| _boost::iostreams_ | 4567 | 24704 |
| _nova::stream_ | 3890 | 8272 |

Back to the [Tutorial](nstream-Tutorial)