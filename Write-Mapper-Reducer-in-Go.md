One of the common request is to be able to write Go code for mappers and reducers. Many users like the syntax from Glow, which sends out the whole binary executable to the agents, and executes the functions via reflection.

However, reflection is not very performant.

## How Gleam works?

Gleam will still send the driver binary to agents, which will invoke the mapper or reducer in the binary. To do this, the Gleam driver program will need to register the mapper or reducer first.

## Let us write the Driver program

The driver program mostly are the same. See the full working example here: https://github.com/chrislusf/gleam/blob/master/examples/word_count_in_go/word_count_in_go.go

```
	// when the program starts or in init(), register the mappers and reducers
	gio.RegisterMapper("tokenize", tokenize)  // the mapper reducer functions are defined later
	gio.RegisterMapper("addOne", addOne)
	gio.RegisterReducer("sum", sum)
	// Init() will determine whether the driver program will execute the mapper/reducer or not.
	gio.Init()

	f := flow.New().
		TextFile("/etc/passwd").
		Pipe("tr 'A-Z' 'a-z'").
		Mapper("tokenize").       // invoke the mapper called "tokenize"
		Pipe("sort").
		Mapper("addOne").         // invoke the mapper called "addOne"
		ReducerBy("sum").         // invoke the reducer called "sum"
		Sort(flow.OrderBy(2, true)).
		Fprintf(os.Stdout, "%s %d\n")
```
To run in standalone mode, just a simple ```f.Run()``` will be enough.

If we need to run in distributed mode, we need to tell the driver to send the map reduce program over also.
```
		f.Run(distributed.Option().WithDriverFile())
```

That should be it.

### Write the Mapper Reducer

When writing Mapper or Reducer, we do not have the luxury of strict type checking any more. It's a small cost to pay for a much higher performance.

```

func tokenize(row []interface{}) error {
	if len(row) == 0 {
		return nil
	}
	line := string(row[0].([]byte))

	if strings.HasPrefix(line, "#") {
		return nil
	}

	for _, s := range strings.Split(line, ":") {
		gio.Emit(s)
	}

	return nil
}

func addOne(row []interface{}) error {
	word := string(row[0].([]byte))

	gio.Emit(word, 1)

	return nil
}

func sum(x, y interface{}) (interface{}, error) {
	return x.(uint64) + y.(uint64), nil
}

```

The mapper and reducer function interface is defined here. https://godoc.org/github.com/chrislusf/gleam/gio#Mapper
