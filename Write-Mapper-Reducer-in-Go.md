One of the common request is to be able to write Go code for mappers and reducers. Many users like the syntax from Glow, which sends out the whole binary executable to the agents, and execute the functions via reflection.

However, it's very hard to do the same with Gleam and still maintain high performance. To write mapper or reducer in Go, we need to do it differently.

## How it works?

We need to write a separate Go program which contains the logic of mappers or reducers, and send it over. Gleam will invoke it similar to Pipe(), which can invoke any commands that support Unix pipes.

So [Mapper()](https://godoc.org/github.com/chrislusf/gleam/flow#Dataset.Mapper) and [ReducerBy()](https://godoc.org/github.com/chrislusf/gleam/flow#Dataset.ReducerBy) functions are added.

They can invoke functions similar to Pipe(), with the difference that the input and output are not just simple tab-separated values, but data encoded to []byte. This allows flexible data types that can be used by Go code.

## Let us write the code

### The mapper or reducer program

See this for the actual example. https://github.com/chrislusf/gleam/blob/master/examples/word_count_in_go/mr/mr.go

A simplified form is:
```
package main

import (
	"github.com/chrislusf/gleam/gio"
)

func main() {

	gio.RegisterMapper("skipComments", skipComments)
	gio.RegisterReducer("sum", reducerSum)

	gio.RunMapperReducer()
}

func skipComments(row []interface{}) error {
	line := string(row[0].([]byte))
	if strings.HasPrefix(line, "#") {
		return nil
	}
	gio.Emit(line)
	return nil
}

func reducerSum(x, y interface{}) (interface{}, error) {
	return x.(uint64) + y.(uint64), nil
}

```

### Executing the mapper program

When the mapper function is registered via ```RegisterMapper("mapperName", function)```, the logic within the function can be invoked via ```./the_executable mapperName```.

### Executing the reducer program

When the reducer function is registered via ```RegisterReducer("reducerName", function)```, the logic within the function can be invoked via ```./the_executable reducerName commaSeparatedKeyFieldIndexes```. The ```commaSeparatedKeyFieldIndexes``` is required to specify which fields are key fields.


### The driver program

The driver program mostly are the same. See https://github.com/chrislusf/gleam/blob/master/examples/word_count_in_go/word_count_in_go.go

```
	f := flow.New().
		TextFile("/etc/passwd").
		Pipe("tr 'A-Z' 'a-z'").
		Mapper("./mr/mr tokenize").    //invoke a mapper, "tokenize"
		Pipe("sort").
		Mapper("./mr/mr addOne").      //invoke another mapper, "addOne"
		ReducerBy("./mr/mr sum").      //invoke a reducer, "sum"
		Sort(flow.OrderBy(2, true)).
		Fprintf(os.Stdout, "%s %d\n")
```
To run in standalone mode, just a simple ```f.Run()``` will be enough.

If we need to run in distributed mode, we need to tell the driver to send the map reduce program over also.
```
		f.Run(
			distributed.Option().
				WithFile("./mr/mr"),
		)
```

That should be it.

