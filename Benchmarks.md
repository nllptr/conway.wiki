This page is just here to keep benchmarks results somewhere. The Next function should be called more often, so there is some performance gain. Probably not worth the effort at this stage though. Lesson learned; don't optimize until you have to.

### Initial results, right after benchmarks were added.

| Benchmark | N | Time/op |
| :--- | ---: | ---: |
| BenchmarkNew-4 | 5000 | 301723 ns/op |
| BenchmarkNext-4 | 50 | 28370579 ns/op |

### After switching to pointer parameters.
| Benchmark | N | Time/op |
| :--- | ---: | ---: |
| BenchmarkNew-4 | 5000 | 309565 ns/op |
| BenchmarkNext-4 | 50 | 26360790 ns/op |