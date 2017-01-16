One of the common request is to be able to write Go code for mappers and reducers. Many users like the syntax from Glow, which sends out the whole binary executable to the agents, and executes the functions via reflection.

However, it's not very performant.

## How Gleam works?

We will write a separate Go program which contains the logic of mappers or reducers, and send it to agents. Gleam will invoke it directly.

We will use [Mapper()](https://godoc.org/github.com/chrislusf/gleam/flow#Dataset.Mapper) and [ReducerBy()](https://godoc.org/github.com/chrislusf/gleam/flow#Dataset.ReducerBy) functions to invoke the Go binaries.

These functions are similar to Pipe(), except that the input and output are not simple tab-separated values, but data encoded to []byte. This allows flexible data types that can be used by Go code.

## Let us write the code

### Write the Mapper Reducer program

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

The mapper and reducer function interface is defined here. https://godoc.org/github.com/chrislusf/gleam/gio#Mapper

You can write as many mapper or reducers as you want. Or you can put them into multiple programs. 

### How the mapper logic is invoked?

When the mapper function is registered via ```RegisterMapper("mapperName", function)```, the logic within the function can be invoked via ```./the_executable mapperName```.

### How the reducer logic is invoked?

When the reducer function is registered via ```RegisterReducer("reducerName", function)```, the logic within the function can be invoked via ```./the_executable reducerName commaSeparatedKeyFieldIndexes```. The extra ```commaSeparatedKeyFieldIndexes``` is required to specify which fields are key fields.


### Write the Driver program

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

