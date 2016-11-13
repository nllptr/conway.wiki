This page is just here to keep benchmarks results somewhere. It is probably a good idea to move to pointers, as this will make it easier to make the Next function only update areas that have been changed.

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