## Why new streams library?

[boost::iostreams](http://www.boost.org/doc/libs/1_65_1/libs/iostreams/doc/index.html) already exists and it is simple, well designed and proven. Why not to use it? Well it is exactly what I did when I needed to write my own custom stream. But after awhile I decided to write my own framework and here is why:

- I couldn't write with __boost::iostreams__ what I wanted. Or, to be more precise, I could but not in the most efficient way. See "[Writing input stream with in_buffer_provider](Writing-input-stream-with-in_buffer_provider)" and "[Writing output stream with out_buffer_provider](Writing-output-stream-with-out_buffer_provider)" for more details.
- __boost::iostreams__ is large. It contains more than hundred files and is part of even bigger __boost__ libraries. Yes it has a lot of useful features and this is fine to use it when you're already using other _boost_ libraries or you need a lot of those features. But what if all you need is to convert your in/out functions or buffers into C++ streams? Looks like an overkill to me.

So how is __nova::stream__ different from __boost::iostreams__?

- __nova::stream__ is a single include file and has no dependencies;
- __nova::stream__ doesn't support a lot of features supported by __boost::iostreams__. Important not supported features include: _filters_ and _iostream_ (though __nova::stream__ supports devices shared between input and output streams - see ["Input-output with shared devices"](Input-output-with-shared-devices))
- __nova::stream__ can provide buffers directly to streams which under some circumstances might improve performance and memory usage (see ["Performance comparison"](nstream-Performance)).

Back to the [Tutorial](nstream-Tutorial)