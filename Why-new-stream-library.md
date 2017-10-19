## Why new streams library?

[boost::streams](http://www.boost.org/doc/libs/1_65_1/libs/iostreams/doc/index.html) already exists and it is simple, well designed and proven. Why not to use it? Well it is exactly what I did when I needed to write my own custom stream. But after awhile I decided to write my own library and here is why:

- I couldn't write with __boost::iostreams__ what I wanted. Or to be more precise I could but not in the most efficient way. See "[Writing input stream with in_buffer_provider](Writing-input-stream-with-in_buffer_provider)" and "[Writing output stream with out_buffer_provider](Writing-output-stream-with-out_buffer_provider)" for more details.
- __boost::iostreams__ is large. It contains more than hundred files and is part of even bigger __boost__ libraries. Yes it has a lot of useful features and this it fine to use it when you're already using some other _boost_ libraries or you need a lot of those features. But what if all you need is to convert your in/out functions or buffers into C++ streams? Looks like an overkill to me.

Back to the [Tutorial](nstream-Tutorial)