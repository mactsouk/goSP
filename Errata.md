# Errata

Known errors in **Practical Systems Programming in Go**. Page numbers refer to
the printed page numbers of the first printing.

If you find an error that is not listed here, please open an
[issue](https://github.com/mactsouk/goSP/issues) with the page number.

Thanks to Jarno Mielikäinen for reporting the errors listed below, and to
[@rawtxt](https://github.com/rawtxt) for reporting the `ch04/leaksRef.go`
errors in [issue #1](https://github.com/mactsouk/goSP/issues/1).

## Chapter 1

**Page 28** — `ch01/functions.go`. The listing does not match the output on
page 29. The statement should read:

```go
fmt.Printf("Rectangle → Area: %.2f, Perimeter: %.2f\n", area, perimeter)
```

**Page 30** — "The program defines a higher-order function called
`Fibonacci()`" should read "called `fibonacci()`", as in the listing.

## Chapter 2

**Page 76** — "The slice initialization uses both named field syntax for the
struct type definition and a mix of named and positional initialization for the
individual elements" is wrong. All three elements of the `people` slice use
positional initialization only.

## Chapter 4

The two programs below have been corrected in this repository. See
[ch04/README.md](ch04/README.md) for details.

**Pages 143–145** — `ch04/leaksRef.go`. The goroutine in `leakyFunction()` does
not reference `data`, so the closure does not capture it and the `Data` objects
are garbage collected. This is why `Alloc` drops to 0 MB after the forced
garbage collection cycles. The program leaks ten goroutines, but not the 10 MB
that the text describes.

In addition, `TotalAlloc` remaining at 10 MB proves nothing about retained
memory, because `TotalAlloc` is cumulative and never decreases. The metric to
look at is `Alloc`.

For the goroutine to keep the data alive, it has to use it after the blocking
send:

```go
func leakyFunction(data *Data) {
	ch := make(chan bool)
	go func() {
		ch <- true
		_ = data.payload[0]
	}()
}
```

With this change, `Alloc` remains at 10 MB after the three forced garbage
collection cycles.

**Pages 146–147** — `ch04/leaksGoroutines.go`. The `_ = data` statement does
not keep the slice alive: the compiler considers `data` dead after its
allocation, so the garbage collector reclaims each 5 MB slice. This is why
`Alloc` fluctuates between 0 MB and 10 MB in the printed output. The statements
"the memory cannot be garbage collected" and "the program allocates around 250
MB that can never be reclaimed" do not hold for the code as printed, which
leaks goroutines only.

To retain the memory, the goroutine has to actually use the slice:

```go
for {
	data[0] += 1 // Keep reference alive
	time.Sleep(500 * time.Millisecond)
}
```

With this change, `Alloc` grows in step with `TotalAlloc` and reaches 230 MB by
the last line of output.

## Chapter 5

**Page 193** — "which must be created beforehand, such as `cpu.prof`" should
read "such as `mem.prof`", as the sentence is about the heap profile.

**Page 217** — "at only 295 milliseconds per operation" should read
"295 microseconds" (295,479 ns/op).

## Chapter 12

**Page 436** — "1,000,00 euros" should read "1,000,000 euros".

## Chapter 14

**Page 514** — Figure 14.1 and the paragraph that follows it. The nodes
labeled `i` and `iden` in the figure are meant to be `l` and `lden`. However,
the tree is not a valid radix tree either way, because the children of a node
cannot share a first character. As `golf` and `golden` share the prefix `gol`,
and `galaxy`, `game`, and `gamma` share the prefix `ga`, the correct tree is:

```
""
└── g
    ├── o                 (go)
    │   ├── ne            (gone)
    │   ├── od            (good)
    │   ├── d             (god)
    │   ├── pher          (gopher)
    │   └── l
    │       ├── f         (golf)
    │       └── den       (golden)
    └── a
        ├── laxy          (galaxy)
        └── m
            ├── e         (game)
            └── ma        (gamma)
```

The `o` node is also a terminal node, because `go` is one of the words.
