```
using RCall, CSV
R"library(taltal)"
highofficer = rcopy(R"highofficer")
CSV.write("highofficer.csv", highofficer)
```

```
using TranscodingStreams, CodecZlib
data = read("highofficer.csv")
stream = TranscodingStream(GzipCompressor(), data)
f = open("highofficer.csv.gz", "w")
b = read(stream)
write(f, b)
close(f)
close(stream)
```