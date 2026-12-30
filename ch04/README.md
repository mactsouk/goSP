# Chapter 4: corrections to the memory leak examples

`leaksRef.go` and `leaksGoroutines.go` in this directory differ from the
listings printed in the book. As printed, both programs leak goroutines but
not the memory that the text says they leak. The versions here have been
corrected, so their output differs from the output shown in the book.

Thanks to [@rawtxt](https://github.com/rawtxt)
([issue #1](https://github.com/mactsouk/goSP/issues/1)) and Jarno Mielikäinen
for reporting these errors.

## Reading the output: `Alloc` and `TotalAlloc`

Both programs print two fields of `runtime.MemStats`:

- `Alloc` is the number of bytes of heap objects that are currently allocated.
  It goes down when the garbage collector frees objects.
- `TotalAlloc` is the cumulative number of bytes allocated since the program
  started. It never decreases, whether objects are freed or not.

A steadily growing `TotalAlloc` therefore says nothing about a memory leak.
The book is wrong where it presents it as evidence of one. The value to look
at is `Alloc`: memory is being retained when `Alloc` does not come back down
after a garbage collection.

## `leaksRef.go` (pages 143–145)

### The issue

The book says that "the goroutine closure captures the `data` parameter", which
keeps each 1 MB `Data` object alive. The printed code does not do that:

```go
func leakyFunction(data *Data) {
	ch := make(chan bool)
	go func() {
		ch <- true
	}()
}
```

The closure references `ch` only. As nothing references `data` after
`leakyFunction()` returns, the garbage collector is free to reclaim it. The
ten goroutines remain blocked forever, but the 10 MB of data is collected,
which is why the output in the book ends with `Alloc` at 0 MB:

```
Forcing 3 GC cycles to try to clean up...
Alloc = 0 MB, TotalAlloc = 10 MB, NumGC = 4
Alloc = 0 MB, TotalAlloc = 10 MB, NumGC = 5
Alloc = 0 MB, TotalAlloc = 10 MB, NumGC = 6
```

### The correction

The goroutine now uses `data` after the blocking send. This makes the closure
capture `data`, so every stuck goroutine keeps its `Data` object reachable:

```go
func leakyFunction(data *Data) {
	ch := make(chan bool)
	go func() {
		ch <- true
		_ = data.payload[0]
	}()
}
```

The forced garbage collection cycles can no longer reclaim the memory:

```
$ go run ch04/leaksRef.go
...
# of goroutines: 11 (should be 11: main + 10 stuck)

Forcing 3 GC cycles to try to clean up...
Alloc = 10 MB, TotalAlloc = 10 MB, NumGC = 3
Alloc = 10 MB, TotalAlloc = 10 MB, NumGC = 4
Alloc = 10 MB, TotalAlloc = 10 MB, NumGC = 5
```

## `leaksGoroutines.go` (pages 146–147)

### The issue

The book says that each goroutine "keeps the reference alive by reusing
`_ = data`", so that "the memory cannot be garbage collected". The printed
code is:

```go
data := make([]byte, 5*1024*1024)
for {
	_ = data // Keep reference alive
	time.Sleep(500 * time.Millisecond)
}
```

Assigning to the blank identifier is not a use of `data`. The compiler
considers the variable dead right after the allocation, so the garbage
collector reclaims each 5 MB slice even though its goroutine never exits. In
the output shown in the book, `Alloc` fluctuates between 0 MB and 10 MB while
only `TotalAlloc` and the number of goroutines grow. The statement that "the
program allocates around 250 MB that can never be reclaimed" does not hold for
that code.

### The correction

Each goroutine now reads and writes its slice on every iteration, which keeps
the slice alive:

```go
data := make([]byte, 5*1024*1024)
for {
	data[0] += 1 // Use the slice to keep the reference alive
	time.Sleep(500 * time.Millisecond)
}
```

`Alloc` now grows together with `TotalAlloc`:

```
$ go run ch04/leaksGoroutines.go
Alloc = 5 MB, TotalAlloc = 5 MB, NumGoroutine = 2
Alloc = 30 MB, TotalAlloc = 30 MB, NumGoroutine = 7
Alloc = 55 MB, TotalAlloc = 55 MB, NumGoroutine = 12
...
Alloc = 205 MB, TotalAlloc = 205 MB, NumGoroutine = 42
Alloc = 230 MB, TotalAlloc = 230 MB, NumGoroutine = 47
All goroutines launched–memory continues to grow.
```

## A note on these fixes

Whether an object is kept alive depends on the liveness analysis of the Go
compiler, which can change between releases. The corrected programs were
verified with Go 1.27. When a program must guarantee that a value stays
reachable up to a given point, the explicit way to say so is
[`runtime.KeepAlive()`](https://pkg.go.dev/runtime#KeepAlive).
